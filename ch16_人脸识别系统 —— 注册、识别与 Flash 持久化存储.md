# 第十九章：人脸识别系统 —— 注册、识别与 Flash 持久化存储

> **学习目标**：理解 CameraWebServer-2/ 中比"找到脸"更进一步的能力——"认出是谁"，以及这个能力所需的硬件门槛、算法原理和持久化存储机制。
>
> **先修要求**：已完成第十七章（基础设施）和第十八章（检测管线）的学习。

---

## 19.0 从第一性原理出发：检测回答"在哪"，识别回答"是谁"

在第十七章和第十八章，我们深入了人脸**检测**——在画面中找到人脸的位置并画框。但找到脸之后，自然引出下一个问题：**这张脸是谁的？**

```
第一性原理推导：

检测（Detection）回答了三个问题：
  ① 有没有人脸？
  ② 有几张？
  ③ 每张脸在哪里？(x1,y1,x2,y2)

识别（Recognition）回答了两个新问题：
  ④ 这张脸属于谁？(ID)
  ⑤ 你有多确定？(相似度分数)

从"在哪"到"是谁"，是一个从"空间定位"到"语义理解"的跃迁。

空间定位（检测）：
  输入：一张图像的像素阵列
  输出：像素坐标系中的矩形框坐标
  本质：纯几何问题——在空间中找一个形状

语义理解（识别）：
  输入：一张已知位置的人脸像素
  输出：一个身份标签 + 置信度
  本质：分类问题——把高维像素数据映射到低维身份标签
        但多了一个硬约束：必须记住"以前见过的人"——需要持久化存储
```

这就是本章要解决的问题：如何让 ESP32 **记住**一个人脸，并在下次见到时**认出来**？

---

## 19.1 检测和识别的本质区别

在进入代码之前，必须先把两个容易混淆的概念区分清楚。它们是两个**完全不同的问题**：

```
人脸检测（Face Detection）：
  问题："画面里有没有人脸？如果有，在哪里？"
  输入：一张完整图像的像素阵列
  输出：一组矩形框坐标 [x1,y1,x2,y2] + 每个框的置信度分数 [0.0, 1.0]
  回答的是："有"还是"没有"、"在哪里"
  模型类型：目标检测网络（分类 + 回归）

人脸识别（Face Recognition）：
  问题："这张脸是谁的？"
  输入：一张已经知道"这里有人脸"的图像 + 人脸框内的像素
  输出：一个整数 ID（如 3） + 相似度分数（如 0.95）
  回答的是："是谁"还是"不认识"
  模型类型：特征提取网络（映射 + 比对）
```

在代码中的位置关系也有明确的先后顺序：

```
检测 = 第一步（先找到脸）
  → 使用 HumanFaceDetectMSR01 + HumanFaceDetectMNP01
  → 需要 PSRAM（存模型权重）
  → 任何有 PSRAM 的 ESP32 都能做

识别 = 第二步（再认出是谁）
  → 使用 FaceRecognition112V1S8
  → 需要 PSRAM + ESP32-S3（需要 SIMD 加速）
  → 检测是识别的前提条件：没找到脸就无从谈认出

代码调用链（stream_handler 路径 B 中）：
  s1.infer() → s2.infer() → 检测结果出来了
       ↓
  if (results.size() > 0 && recognition_enabled) {
       run_face_recognition(&rfb, &results);    // 检测之后才做识别
  }
  draw_face_boxes(&rfb, &results, face_id);      // 根据识别结果决定框颜色
```

### 为什么识别需要 ESP32-S3？

第十七章已经提过 SIMD 加速。这里从**算法计算量**的角度深化理解：

```
识别器的核心操作：向量相似度计算

一张对齐后的人脸图像 → 识别神经网络推理 → 112 维特征向量（112 个 float32）

  当前人脸向量： v_curr = [0.12, -0.34, 0.78, ..., 0.05]
  已注册 ID1 向量：v_1    = [0.15, -0.31, 0.80, ..., 0.02]
  已注册 ID2 向量：v_2    = [-0.45, 0.67, -0.12, ..., 0.88]
  ...
  已注册 ID7 向量：v_7    = [...]

计算 v_curr 与每个已注册向量的余弦相似度：
  cos(v_curr, v_N) = (v_curr · v_N) / (|v_curr| × |v_N|)
  其中 v_curr · v_N = sum(v_curr[i] × v_N[i])   ← 112 次乘法 + 111 次加法

每次识别要做 N 次向量点积（N = 已注册人数，最多 7）
最多需要：7 × (112 乘法 + 111 加法) = 784 次乘法 + 777 次加法

ESP32 (Xtensa LX6)：逐条执行，约 1561 条指令
ESP32-S3 (Xtensa LX7 + SIMD)：一次处理 4 个乘加 → 约 400 条指令
  加速比 ≈ 4 倍（单核对比）+ 内存带宽等其他优化 → 综合加速 ≈ 30 倍

时间表现：
  ESP32（无 SIMD）：识别 ≈ 15 秒/帧 → 完全不可用
  ESP32-S3（有 SIMD）：识别 ≈ 500 毫秒/帧 → 基本可用
```

**15 秒等一张脸的结果**——这在视频流场景下意味着 300 帧的延迟。用户看到的是"15 秒前"的识别结果，这完全没有实用价值。所以设计师做了一个清晰的决定：**非 S3 芯片，编译时直接禁用识别功能**。不是"慢"，是"不能等"。

> **RTOS 知识点（对应 RTOS_Esp32/第十二节《多核系统与任务固定》）**：
> 不同硬件能力的差异直接决定了功能的可行性。在 RTOS 的设计哲学中，**任务可行性分析**是第一步——先问"硬件能跑吗？"，再问"怎么跑？"。15 秒的识别延迟对视频流是不可接受的，所以 `#if CONFIG_IDF_TARGET_ESP32S3` 在编译期就排除非 S3 芯片的识别代码。这和第 393 行的 `fb->width > 400` 降级策略是同样的哲学——**不做无意义的尝试**。

---

## 19.2 run_face_recognition() 函数详解（app_httpd.cpp:254-277）

这是整个人脸识别系统的核心函数，只有 23 行，但浓缩了**注册**和**识别**两种模式。

### 19.2.1 代码全文

```cpp
// app_httpd.cpp:254-277
#if CONFIG_ESP_FACE_RECOGNITION_ENABLED
static int run_face_recognition(fb_data_t *fb, std::list<dl::detect::result_t> *results)
{
    std::vector<int> landmarks = results->front().keypoint;    // ① 取第一个人脸的关键点
    int id = -1;

    Tensor<uint8_t> tensor;                                    // ② 创建 Tensor 对象
    tensor.set_element((uint8_t *)fb->data)                    //    指向帧缓冲像素
          .set_shape({fb->height, fb->width, 3})               //    形状：高×宽×3
          .set_auto_free(false);                               //    不自动释放（不拥有内存）

    int enrolled_count = recognizer.get_enrolled_id_num();     // ③ 已注册人数

    if (enrolled_count < FACE_ID_SAVE_NUMBER && is_enrolling) {
        id = recognizer.enroll_id(tensor, landmarks, "", true);// ④ 注册模式
        log_i("Enrolled ID: %d", id);
        rgb_printf(fb, FACE_COLOR_CYAN, "ID[%u]", id);        //    青色：新ID
    }

    face_info_t recognize = recognizer.recognize(tensor, landmarks); // ⑤ 识别模式
    if (recognize.id >= 0) {
        rgb_printf(fb, FACE_COLOR_GREEN, "ID[%u]: %.2f",       //    绿色：认识
                   recognize.id, recognize.similarity);
    } else {
        rgb_print(fb, FACE_COLOR_RED, "Intruder Alert!");      //    红色：陌生人
    }
    return recognize.id;
}
#endif
```

### 19.2.2 逐行讲解

**① `results->front().keypoint`（第 256 行）**

```cpp
std::vector<int> landmarks = results->front().keypoint;
```

`results` 是检测结果列表——可能包含 0 个、1 个或多个人脸。代码只取 `front()`——**第一个人脸**。

```
为什么只取第一个人脸？

这不是 bug，而是简化设计决策：
  - 识别需要消耗 500ms（网络推理 + 向量比对）
  - 如果画面中有 5 个人脸，全做识别需要 5 × 500ms = 2500ms
  - 2500ms = 50 帧的延迟 → 用户体验崩坏
  - 只识别第一个人脸 → 延迟可控

这个决策体现了嵌入式设计的"够用就好"原则——
不是不能做多人识别，只是在当前硬件上做不值得。
```

`keypoint` 数组包含 10 个整数，两两一组对应 5 个面部关键点：

```
keypoint[0,1] → 左眼中心 (x, y)
keypoint[2,3] → 嘴角左侧 (x, y)
keypoint[4,5] → 鼻尖     (x, y)
keypoint[6,7] → 右眼中心 (x, y)
keypoint[8,9] → 嘴角右侧 (x, y)
```

这些关键点是从 MNP 模型（两级检测器的第二级）输出的。它们用于**人脸对齐**——将任意角度的人脸旋转、缩放、平移到标准位置。对齐后的图像再送入识别网络，这样同一个人的不同角度照片才能得到相似的向量。

**② Tensor 对象的共享内存设计（第 259-260 行）——需要深入理解**

```cpp
Tensor<uint8_t> tensor;
tensor.set_element((uint8_t *)fb->data)    // 指向帧缓冲的已有数据
      .set_shape({fb->height, fb->width, 3}) // 图像形状
      .set_auto_free(false);                 // ★ 关键设计
```

这里有一个非常微妙的嵌入式 C++ 设计决策。Tensor 是 ESP-DL 库的数据容器类——它需要一块内存来存放图像数据（高度 × 宽度 × 3 通道）。通常 Tensor 会 `malloc` 一块内存并在析构时自动 `free`。

但在这里，Tensor **不分配新内存**——它直接指向帧缓冲中已有的像素数据。

```
物理内存布局：

PSRAM（4MB）
  ┌─────────────────────────────────┐
  │ 帧缓冲 fb->data                  │ ← 摄像头驱动管理
  │ 240 × 240 × 2 = 115,200 字节    │    (RGB565 格式)
  │                                 │
  │ ↑ tensor.set_element             │
  │   直接指向这里，零拷贝             │
  │                                 │
  │ 当 tensor.set_auto_free(false)   │
  │ 时，tensor 析构不会调用 free     │
  │ 来释放这片内存                   │
  └─────────────────────────────────┘

如果 set_auto_free(true)（默认值）：
  tensor 析构时 → free(fb->data)  ← 释放帧缓冲！
  然后 capture_handler/stream_handler 再调用
  esp_camera_fb_return(fb) → 再次 free(fb->data)  ← 双重释放！
  → 堆损坏 → 随机崩溃 → 最难调的 bug
```

这就是**资源所有权契约**的核心：每一块内存只有一个明确的拥有者。帧缓冲的拥有者是摄像头驱动（通过 `esp_camera_fb_get/return` 管理），Tensor 只是临时借用者——借用者不能释放不属于自己的内存。

> 这个设计在第十八章的"帧缓冲多种释放路径"分析中是同一原则的延续——嵌入式系统中，搞清楚"谁拥有这块内存、谁负责释放"是防止内存 bug 的最基本纪律。

**③ `get_enrolled_id_num()`（第 262 行）**

```cpp
int enrolled_count = recognizer.get_enrolled_id_num();
```

返回当前已注册的人数（范围 0-7）。这个值用于判断注册模式中是否还有空位。如果 `enrolled_count >= 7`，即使注册模式开着，也不会执行注册。

**④ 注册模式：enroll_id()（第 264-268 行）**

```cpp
if (enrolled_count < FACE_ID_SAVE_NUMBER && is_enrolling) {
    id = recognizer.enroll_id(tensor, landmarks, "", true);
```

注册只在**两个条件同时满足**时才执行：

```
条件 1：enrolled_count < 7（还有空位）
  → 如果 7 个位置都满了，不再注册新人
  → 需要先清除旧数据（擦除 Flash fr 分区）才能注册新人

条件 2：is_enrolling == 1（注册模式开关打开）
  → 用户通过 Web 界面点击了 "Enroll" 按钮
  → is_enrolling 是一个翻转开关（toggle），奇数次=开，偶数次=关
```

`enroll_id()` 的四个参数：
- `tensor`：包含人脸像素的图像（共享帧缓冲数据）
- `landmarks`：5 个关键点（用于人脸对齐：旋转、缩放、平移）
- `""`：标签名（空字符串 = 不命名）
- `true`：自动分配 ID（系统自动选择 1-7 中最小未使用的编号）

**注册的内部流程**（发生在识别器库代码中）：

```
enroll_id() 内部步骤：
  ① 用 landmarks 做仿射变换 → 将人脸对齐到标准位置
     (眼睛水平对齐、鼻尖居中、缩放到固定大小)
  ② 裁剪对齐后的人脸 → 112×112 像素 RGB
  ③ 送入识别神经网络 → 推理 → 输出 112 维 float32 特征向量
  ④ 将特征向量存入 RAM 索引表（内存中，用于快速比对）
  ⑤ 自动触发 Flash 写入 → 持久化到 "fr" 分区
  ⑥ 返回分配的新 ID 号（如 3）
```

注册成功后，画面顶部出现青色文字 "ID[3]"——告知用户注册成功、分配的编号是 3。

**⑤ 识别模式：recognize()（第 270-275 行）**

```cpp
face_info_t recognize = recognizer.recognize(tensor, landmarks);
if (recognize.id >= 0) {
    rgb_printf(fb, FACE_COLOR_GREEN, "ID[%u]: %.2f",
               recognize.id, recognize.similarity);
} else {
    rgb_print(fb, FACE_COLOR_RED, "Intruder Alert!");
}
return recognize.id;
```

`recognize()` **每次调用都会执行**——不管注册开关有没有打开。返回的 `face_info_t` 结构体包含：

```cpp
struct face_info_t {
    int id;             // 匹配到的 ID（1-7）或 -1（陌生人）
    float similarity;   // 余弦相似度（0.0 到 1.0）
};
```

识别逻辑：

```
recognize() 内部步骤：
  ① 用 landmarks 对齐人脸 → 112×112 RGB
  ② 送入识别神经网络 → 112 维特征向量 v_curr
  ③ 遍历注册库中每个向量 v_k：
       计算 cos(v_curr, v_k) = 余弦相似度
  ④ 找到最大的相似度 max_sim 及其对应的 ID
  ⑤ 如果 max_sim > 阈值（约 0.7）→ 返回该 ID
     否则 → 返回 -1

显示逻辑：
  recognize.id >= 0 → 绿色 "ID[3]: 0.95"（认识的人）
  recognize.id < 0  → 红色 "Intruder Alert!"（陌生人）
```

**注意**：即使 `enrolled_count == 0`（一个都没注册），`recognize()` 仍然会被调用——与空数据库比对，必然返回 `id = -1`，显示红色警告。这不是 bug，而是设计上的简洁实现——不额外增加"是否有人注册过"的判断分支。

### 19.2.3 完整的函数调用流程

```
run_face_recognition(fb, results)
      │
      ├─ ① 取第一个检测结果的 keypoint (5个点 → 10个整数)
      │
      ├─ ② 构造 Tensor（共享 fb->data，零拷贝，借用不释放）
      │
      ├─ ③ 查询已注册人数 enrolled_count
      │
      ├─ ④ 如果 enrolled_count < 7 且 is_enrolling？
      │     YES → enroll_id() → 对齐 → 推理 → 存 RAM → 写 Flash → 青色 "ID[3]"
      │     NO  → 跳过注册步骤
      │
      └─ ⑤ 无论如何都做识别
           recognize() → 对齐 → 推理 → 提取向量 → 与注册库比对
            ├─ 最高相似度 > 阈值 → id >= 0 → 绿色 "ID[3]: 0.95"
            └─ 最高相似度 < 阈值 → id < 0 → 红色 "Intruder Alert!"
```

> **RTOS 知识点（对应 RTOS_Esp32/第四节《FreeRTOS 内存管理》+ 第六节《互斥锁与任务同步》）**：
>
> `tensor.set_auto_free(false)` 是嵌入式系统中**资源所有权契约**的经典案例。在 RTOS 多任务环境中，帧缓冲是共享资源——摄像头 ISR 生产、handler 消费、Tensor 借用。所有权契约规定：
> - **拥有者**：摄像头驱动（通过 `fb_count` 配置管理）
> - **归还方式**：`esp_camera_fb_return(fb)`
> - **借用者**：Tensor 对象（`set_auto_free(false)`）
>
> 如果 Tensor 违反契约（设为 `true` 导致析构时 `free(fb->data)`），驱动再调用 `return(fb)` 就形成 double-free——这是 RTOS 系统中最难追踪的 bug，因为崩溃发生在"另一时刻"（延迟崩溃），而非违反契约的瞬间。

---

## 19.3 注册流程（Enrollment）—— 用户操作与系统响应

人脸识别不是自动的——需要用户主动"教"系统认识人。下面从用户视角和系统视角分别看完整的注册过程。

### 19.3.1 用户操作流程

```
┌─────────────────────────────────────────────────────────────┐
│ 第 1 步：打开浏览器，访问 http://192.168.x.x                 │
│          → 看到摄像头实时画面                                │
│                                                             │
│ 第 2 步：在摄像头画面前方露出人脸（已经被检测到）            │
│          确认 Web 界面打开了 "Face Detect" 开关             │
│          → 画面中出现黄色人脸框                              │
│                                                             │
│ 第 3 步：在 Web 界面点击 "Enroll" 按钮                       │
│          → 浏览器发送 GET /control?var=face_enroll          │
│          → cmd_handler 执行 is_enrolling = !is_enrolling    │
│          → 注册模式开启（第一次点击）                         │
│                                                             │
│ 第 4 步：正对摄像头，保持人脸清晰、无明显角度偏移             │
│          对于当前帧：                                        │
│          → MSR 粗检 + MNP 精检 → 定位人脸 + 5 个关键点      │
│          → run_face_recognition() 被调用                     │
│          → enroll_id(tensor, landmarks, "", true)            │
│          → 对齐 → 推理 → 存储 → 青色 "ID[1]" 出现            │
│          → 注册成功！                                        │
│                                                             │
│ 第 5 步：再次点击 "Enroll" 按钮 → 退出注册模式               │
│          现在切换到第二个人 → 重复步骤 3-5                   │
│          → 获得 ID[2]                                       │
│                                                             │
│ ... 重复直到注册完所有人（最多 7 人）                        │
└─────────────────────────────────────────────────────────────┘
```

### 19.3.2 系统状态变化（注册时的全局变量联动）

```
时间线 →

初始状态：
  detection_enabled  = 0
  recognition_enabled = 0
  is_enrolling       = 0

用户点击 "Face Detect" ON →
  cmd_handler: detection_enabled = 1
  status_handler 返回: "face_detect": 1

用户点击 "Enroll"（第1次）→
  cmd_handler: is_enrolling = 1
  status_handler 返回: "face_enroll": 1

当前帧检测到人脸 →
  run_face_recognition() 中：
    enrolled_count = 0 (< 7 ✓)
    is_enrolling = 1 (✓)
    → enroll_id() 执行 → ID 1 注册成功
    enrolled_count 变为 1
    画面显示青色 "ID[1]"

用户点击 "Enroll"（第2次）→
  cmd_handler: is_enrolling = 0
  注册模式关闭
  recognize() 继续运行 → 识别为 ID 1 → 绿色 "ID[1]: 0.95"
```

### 19.3.3 为什么注册时显示青色文字？

注册成功后显示 `"ID[3]"` 有两个作用：
1. **反馈**：确认注册操作已执行（用户知道"系统记住了我"）
2. **编号告知**：让用户知道分配的编号——以后识别时会用这个编号显示

---

## 19.4 识别流程（Recognition）—— 幕后发生了什么

识别在每一帧检测到人脸后自动运行（当 `recognition_enabled == 1` 时）。

### 19.4.1 每帧的完整识别数据流

```
每帧的识别流程（发生在 stream_handler 的路径 B 中）：
┌────────────────────────────────────────────────────────────┐
│ ① MSR 全图扫描 → 在缩小后的图像上快速找到候选区域         │
│       ↓                                                    │
│ ② MNP 逐个候选精检 → 确认是否人脸 + 5个关键点坐标         │
│       ↓                                                    │
│ ③ results->front() → 取第一个人脸（只识别一个）           │
│       ↓                                                    │
│ ④ run_face_recognition(fb, &results)                       │
│       │                                                    │
│       ├─ Tensor 构造：共享帧缓冲，零拷贝                    │
│       ├─ landmarks = keypoint (5个点)                      │
│       ├─ ① 人脸对齐：仿射变换（旋转/缩放/平移）            │
│       ├─ ② 裁剪：裁出 112×112 对齐后的人脸                │
│       ├─ ③ 推理：识别网络 → 112维特征向量 v_curr          │
│       └─ ④ 比对：v_curr 与注册库中每个 v_k 的余弦距离     │
│                    ├─ max_similarity > 阈值 → 返回该 ID     │
│                    └─ max_similarity < 阈值 → 返回 -1      │
│       ↓                                                    │
│ ⑤ 根据返回的 face_id 决定框颜色 + 显示文字                  │
│    face_id > 0   → 绿色框 + "ID[3]: 0.95"                 │
│    face_id < 0   → 红色框 + "Intruder Alert!"             │
│    face_id == 0  → 黄色框（纯检测，没做识别）               │
└────────────────────────────────────────────────────────────┘
```

### 19.4.2 为什么人脸对齐（用关键点）如此重要？

```
没有对齐的识别（会失败）：

摄像头拍到的人脸可能是各个角度：
  向左偏 20°    向上偏 15°    离镜头太近（大）    离镜头太远（小）

如果直接裁出人脸区域送入识别网络：
  → 偏左 20° 的人脸和正对的人脸 → 像素全然不同
  → 尽管是"同一个人"，识别网络会提取完全不同的特征向量
  → 余弦相似度 < 阈值 → 认不出来
  → 假阴性（False Negative）——认识的人被拒绝

有关键点对齐的识别（正确）：

通过 5 个关键点（双眼、鼻尖、嘴角两侧）的位置：
  ① 计算偏转角度（以两眼连线为基准）→ 旋转图像使眼睛水平
  ② 计算缩放比例（以眼睛间距为基准）→ 缩放到标准大小
  ③ 计算平移量（以鼻尖为基准）→ 平移使鼻尖到标准位置

经过仿射变换后：
  → 同一人的不同角度照片 → 对齐后的人脸区域高度相似
  → 提取到的特征向量接近一致
  → 余弦相似度 > 阈值 → 认出！

这就是为什么只有 TWO_STAGE 模式才支持识别——
单级 MSR 不输出 keypoint，无法做对齐。
MSR 只管"找到脸"，MNP 才同时给出"脸是什么姿态"。
```

---

## 19.5 S8 量化 vs S16 量化：嵌入式 AI 的永恒取舍

在第十七章我们见到了 `#define QUANT_TYPE 0`。现在从**实际运行效果**角度完整对比：

| 维度 | S8 量化（`QUANT_TYPE=0`，默认） | S16 量化（`QUANT_TYPE=1`） |
|------|-------------------------------|--------------------------|
| **每权重精度** | 8-bit（256 个离散值） | 16-bit（65536 个离散值） |
| **模型体积** | ≈ 112KB | ≈ 224KB（2 倍） |
| **固件总体积** | 正常（≈ 1.5MB） | 很大（≈ 2.0MB） |
| **识别单次耗时** | 快（≈ 500ms） | 慢（≈ 2000ms，4 倍） |
| **stream 稳定性** | 稳定，正常推流 | **可能重启**——PSRAM 不足或 CPU 超载 |
| **识别精度** | 较高（日常够用） | 更高（接近浮点精度） |
| **适用场景** | 实时视频流识别 | 离线静态拍照精细比对 |

**代码注释的直白警告**（app_httpd.cpp 第 56 行附近）：

```cpp
#define QUANT_TYPE 0 // if set to 1 => very large firmware,
                     //              very slow,
                     //              reboots when streaming...
```

每句注释都对应一个具体的技术后果：

```
"very large firmware"：
  S16 权重是 S8 的两倍（16 位 vs 8 位）
  → 识别模型从 ≈112KB 膨胀到 ≈224KB
  → 且模型权重嵌入固件 → 固件体积增加约 500KB
  → 可能超过板子的固件分区大小 → 编译不过

"very slow"：
  int16 乘加 ≈ int8 乘加的两倍时间
  → 识别耗时从 500ms 升到 2000ms
  → stream 帧率从 18fps 降到可能 5fps 以下

"reboots when streaming"：
  S16 推理时占用更多 PSRAM（中间激活值也翻倍）
  → 加上帧缓冲、检测模型、WiFi 栈的内存占用
  → 可能触发 malloc 失败 → 未处理的 NULL → 访问 0x00000000
  → CPU 异常 → 看门狗复位
```

**这个权衡体现的工程原则**：

```
嵌入式 AI 的核心困境：
  精度、速度、稳定性 —— 三者最多选两个

  S8 量化：放弃最高精度 → 保证速度和稳定性 ✓
  S16 量化：追求最高精度 → 牺牲速度和稳定性

  设计师选 S8 为默认，不是因为 S8 "更准"（实际上 S16 更准），
  而是因为 S8 "能保证系统稳定运行"。

嵌入式系统第一信条：
  稳定性 > 速度 > 精度
  一个能稳定运行的 90% 准确率系统，
  远好于一个会死机的 95% 准确率系统。
```

---

## 19.6 Flash 分区初始化 —— 断电后还能记住"谁是谁"（app_httpd.cpp:1355-1360）

这是识别系统的最后一块拼图——**持久化**。如果每次断电就清零已注册的人脸数据，那就不能叫"认识"，只能叫"短暂见过"。

### 19.6.1 代码全文

```cpp
// app_httpd.cpp:1355-1360
#if CONFIG_ESP_FACE_RECOGNITION_ENABLED
    recognizer.set_partition(ESP_PARTITION_TYPE_DATA,
                             ESP_PARTITION_SUBTYPE_ANY,
                             "fr");
    // 参数含义：
    //   ESP_PARTITION_TYPE_DATA  → 数据分区（非固件代码，独立存储）
    //   ESP_PARTITION_SUBTYPE_ANY → 任意子类型
    //   "fr"                      → 分区标签（Face Recognition）

    recognizer.set_ids_from_flash();
    // 启动时从 Flash 恢复之前注册的所有人脸特征向量
    // 如果从未注册（分区为空），返回空列表，不影响正常运行
#endif
```

### 19.6.2 初始化时机

这两个调用在 `startCameraServer()` 中执行，位于 HTTP 服务器启动 **之前**：

```
startCameraServer() 中的执行顺序：
  ├── httpd_config_t config = HTTPD_DEFAULT_CONFIG()
  ├── 定义所有 URI handler 结构体
  ├── ra_filter_init(&ra_filter, 20)
  │
  ├── ★ 识别器 Flash 初始化（第 1355-1360 行）
  │     ├─ set_partition(...)  → 找到或创建 "fr" 分区
  │     └─ set_ids_from_flash() → 加载已注册人脸到 RAM 索引
  │
  ├── httpd_start(&camera_httpd, &config)
  ├── 注册所有 URI handler（cmd/status/capture/stream 等）
  └── httpd_start(&stream_httpd, ...)
```

**为什么在 HTTP 服务器启动前初始化？**

因为 `cmd_handler` 的第一帧处理就可能需要识别——如果 `recognition_enabled` 在启动时预设为 1，`startCameraServer` 返回后第一帧到达时就需要已加载的注册库。提前初始化保证了**数据在需要时已经就绪**。

### 19.6.3 Flash 分区鸟瞰图

ESP32 的 4MB Flash 芯片被划分为多个独立分区：

```
ESP32-S3-EYE Flash 布局（简化版）：
┌─────────────────────────────────────┐  地址 0x000000
│  Bootloader（启动代码）              │   ≈ 32KB
├─────────────────────────────────────┤
│  Partition Table（分区表）           │   ≈ 4KB
├─────────────────────────────────────┤
│  NVS（WiFi 凭据等系统配置）           │   ≈ 24KB
├─────────────────────────────────────┤
│  Factory App / OTA_0（主固件）       │   ≈ 2MB
├─────────────────────────────────────┤
│  OTA_1（固件更新用备份分区）          │   ≈ 1.5MB
├─────────────────────────────────────┤
│  fr 分区 ★                          │   ≈ 4KB     ← 独立的！
│    ├── 索引头（ID 列表、校验和等）     │      ↑
│    ├── ID 1: 特征向量 [112×4=448B]   │      ↑
│    ├── ID 2: 特征向量                │      ↑
│    ├── ...                          │      ↑
│    └── ID 7: 特征向量                │      ↑
└─────────────────────────────────────┘  地址 0x400000
```

### 19.6.4 为什么 fr 必须是独立分区？

```
如果人脸数据放在固件分区（Factory App 分区）中：
  → 每次 OTA 更新固件 → 整个分区被擦除重写
  → 已注册的人脸特征向量 → 全部丢失
  → 用户需要重新注册所有人 → 体验极差

有了独立分区：
  → OTA 固件更新 → 只更新 Factory App / OTA_1 分区
  → fr 分区完全不动 → 人脸数据完好无损
  → 用户可以继续使用之前注册的人脸

容量规划：
  7 个 ID × 448 字节/特征向量 = 3136 字节
  加上索引头（ID 列表、校验和、时间戳等）≈ 800 字节
  总计 ≈ 4KB
  → 正好对齐一个 Flash 扇区（4KB 对齐是 ESP32 Flash 的基本单位）
```

### 19.6.5 如果 fr 分区不存在怎么办？

在 Arduino IDE 中编译时，需要在 `Tools → Partition Scheme` 中选择带自定义数据分区的方案（如 "Huge APP + fat partitions" 或自定义 CSV 分区表）。

如果分区表中没有标签为 "fr" 的分区：
- `set_partition()` 会失败（返回错误）
- 识别功能**仍然可以工作**——注册和识别都在 RAM 中进行
- 但**断电后数据丢失**——因为没有 Flash 持久化
- 每次上电后需要重新注册所有人

> **RTOS 知识点（对应 RTOS_Esp32/第四节《FreeRTOS 内存管理——切蛋糕的艺术》+ 第二节《环境搭建与第一个任务》）**：
>
> Flash 分区表是 RTOS 系统**初始化阶段**就确定的。Bootloader 读取分区表 → 建立分区映射 → FreeRTOS 调度器启动 → 应用程序通过 `esp_partition` API 访问各分区。`set_partition()` 和 `set_ids_from_flash()` 体现了嵌入式系统中**非易失存储**的标准模式：
> - RAM 中的数据：快（纳秒级访问），但断电丢失
> - Flash 中的数据：慢（毫秒级写入），但断电保留
> - RTOS 的设计模式：**启动时从 Flash 恢复 → 运行时在 RAM 中操作 → 写入时同步到 Flash**
>
> Flash 写入操作本身是原子保护的——ESP-IDF 的 Flash API 会自动禁用中断，防止写入过程中被任务切换打断导致数据损坏。

---

## 19.7 [实验] 验证 Flash 持久化——断电后的人脸记忆

### 实验目的

验证 Flash 的 fr 分区确实能在断电后保留人脸数据。

### 第 1 步：注册人脸并记录

1. 打开 CameraWebServer-2/，连接摄像头
2. 开启 Face Detect 和 Face Recognize
3. 点击 Enroll，正对摄像头 → 注册成功 → 记下分配的 ID（如 ID[1]）
4. 确认识别正常：每次正对摄像头，看到绿色 "ID[1]: 0.xx"
5. 拔掉 ESP32 电源线

### 第 2 步：断电验证

1. 等待 10 秒（确保电容完全放电）
2. 重新给 ESP32 上电
3. 打开浏览器连接摄像头
4. 开启 Face Detect 和 Face Recognize
5. 正对摄像头 → 是否看到绿色 "ID[1]: 0.xx"？

### 第 3 步：分析

| 场景 | 预期结果 | 原因 |
|------|---------|------|
| 有 fr 分区 | 断电后仍能识别 | Flash 持久化生效 |
| 无 fr 分区 | 断电后显示红色 "Intruder Alert!" | 数据只在 RAM 中，已丢失 |
| 换了不同的人 | 应该是 ID[1] 的人 → 绿色；换别人 → 红色 | 验证"不同人不同向量" |

### 第 4 步：多人注册 + 轮换测试

1. 注册 ID[1]：你自己
2. 注册 ID[2]：另一个人
3. 让两个人轮流出现在摄像头前
4. 观察画面顶部的 ID 标签是否自动切换

---

## 19.8 RTOS 知识点汇总

本章展示了从"检测"到"识别"的完整进化，每一步都与 RTOS 的资源管理哲学紧密相关：

| 代码位置 | 代码逻辑 | RTOS 概念 | 对应的 RTOS_Esp32 教程 | 为什么重要 |
|---------|---------|----------|---------------------|----------|
| `app:260` | `tensor.set_auto_free(false)` 共享帧缓冲 | **资源所有权契约**——借用者不能释放不归自己所有的资源 | 第四节《内存管理》+第六节《互斥锁与任务同步》 | 违反契约→double-free→崩溃。RTOS 多任务环境中必须明确"谁拥有什么" |
| `app:264-268` | `enroll_id()` 自动写入 Flash | **非易失存储**——掉电不丢 vs 掉电丢失 | 第四节《内存管理》 | RAM 快但挥发性，Flash 慢但持久——嵌入式系统的根本权衡 |
| `app:270-275` | `recognize()` 每帧都执行 | **持续计算负载**——长任务的固定开销 | 第十二节《多核系统与任务固定》 | 500ms 识别耗时影响帧率；需要 SIMD 加速才能满足实时性 |
| `app:1355-1360` | `set_partition("fr")` + `set_ids_from_flash()` | **初始化顺序**——先恢复持久数据再启动服务 | 第二节《环境搭建与第一个任务》 | RTOS 初始化顺序决定功能可用性——数据必须在消费者启动前就绪 |
| `app:256` | `landmarks` 关键点对齐 | **数据预处理**——规范化原始输入 | 第九节《中断服务程序与临界区保护》 | 类比 ISR 中的数据格式化：不规范的输入 → 标准化 → 上层处理 |
| `app:56` | `QUANT_TYPE 0` 选 S8 | **资源受限下的三择二**——精度/速度/稳定性三选二 | 第十二节 | 嵌入式 AI 困境：稳定性是底线，在此之上追求速度和精度 |

### 本章的核心洞察

人脸识别是检测的"升级版"，但不是简单的"多了几行代码"。它引入了三个全新的系统级挑战：

```
① Flash 持久化（分区管理）：
    问题："断电后还记得谁是谁吗？"
    解决：独立 fr 分区，固件更新不丢失人脸数据
    代价：需要正确配置分区表，4KB Flash 扇区

② 关键点对齐（需要 TWO_STAGE）：
    问题："歪着拍的同一张脸，能认出是同一个人吗？"
    解决：5 个关键点做仿射变换 → 人脸标准化
    代价：MNP 模型必须启用，不能退到单级 MSR

③ 量化精度权衡（S8 vs S16）：
    问题："多精确才算够？"
    解决：S8 量化——够用的精度 + 可接受的速度 + 稳定的系统
    代价：精度略低于 S16，但稳定性和速度显著优于 S16
```

这三个挑战的背后是同一件事：**嵌入式系统的资源限制迫使每一步都要做取舍**。RAM 够不够同时放帧缓冲和识别模型？Flash 分区够不够放 7 个人的特征向量？识别速度够不够跟得上视频流帧率？

RTOS 思想的精髓就在于：在有限的物理资源下，通过精心的资源管理和状态设计，让系统稳定地完成看似不可能完成的任务。CameraWebServer-2/ 的人脸识别子系统就是这个思想的最佳注脚。

---

## 进入下一章之前，确认你理解以下四个问题：

1. **`enroll_id()` 和 `recognize()` 在同一个函数中都被调用——它们的执行顺序是什么？如果用户没开注册模式，注册代码会执行吗？**
   > `enroll_id()` 在前（如果条件满足），`recognize()` 在后（无论条件是否满足）。如果 `is_enrolling == 0`，注册的 `if` 条件不满足，`enroll_id()` 不执行——但并不影响后面的 `recognize()` 依然执行。

2. **为什么 `tensor.set_auto_free(false)` 是关键设计？如果设为 `true` 会发生什么？**
   > Tensor 析构时会 `free(fb->data)`——释放摄像头驱动的帧缓冲。之后 handler 再调用 `esp_camera_fb_return(fb)` 形成 double-free → 堆损坏 → 随机崩溃（延迟触发，极难调试）。这个设计体现了"借用不释放"的资源所有权契约。

3. **Flash 的 `fr` 分区存放的是什么数据？为什么需要独立分区而不是存在固件分区里？**
   > 存放 7 个人的 112 维 float32 特征向量（每人 448 字节）+ 索引头，总计约 4KB。独立分区意味着 OTA 固件更新不会擦除人脸数据——用户可以随意升级固件而无需重新注册人脸。

4. **如果用户的板子是普通 ESP32（非 S3），但装了 PSRAM，可以做人脸检测吗？可以做人脸识别吗？**
   > 可以做人脸检测（PSRAM 足够加载检测模型权重）。不能做人脸识别——因为 `#if CONFIG_IDF_TARGET_ESP32S3` 在编译时直接排除了所有识别相关代码。这不是"慢到不想用"，而是物理上 ESP32 没有 SIMD，15 秒/帧的延迟没有实用价值，直接在编译时砍掉。

---

*第二十章预告：我们将进入 CameraWebServer-2/ 的"控制中枢"——`cmd_handler` 和 `status_handler` 中 AI 相关的控制命令和状态反馈，以及整个 AI 子系统对 RTOS 双核系统的性能影响分析。这是第五阶段的收尾章节，将前面四章的知识串联成一个完整的系统视角。*
