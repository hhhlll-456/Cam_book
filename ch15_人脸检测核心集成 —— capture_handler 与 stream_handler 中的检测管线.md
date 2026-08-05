# 第十八章：人脸检测核心集成 —— capture_handler 与 stream_handler 中的检测管线

> **学习目标**：理解 CameraWebServer-2/ 如何在"拍照"和"视频流"两个核心功能中嵌入 AI 检测，以及两种场景下截然不同的设计策略。
>
> **先修要求**：已完成第十六章（对比总览）和第十七章（基础设施）的学习。

---

## 18.0 从第一性原理出发：视频流中每一帧都在抢时间

在第十六章，我们看到了 CameraWebServer-2/ 的全局架构——8 个逻辑块如何组成 AI 子系统。在第十七章，我们拆解了"地基"——编译开关、状态变量、画框画字工具函数。

现在是时候进入**核心**了：AI 检测是如何嵌入到实际的拍照和视频流功能中的？

```
第一性原理推导：

"在摄像头数据流中插入 AI 检测"的本质是什么？

原版数据流（CameraWebServer/）：
  采集 → 编码 → 发送
  每次拿到一帧 → 立即压缩成 JPEG → 立即送给浏览器
  这是最短路径，延迟最低。

插入 AI 后的数据流（CameraWebServer-2/）：
  采集 → 【检测 + 画框】 → 编码 → 发送
  在"编码"之前插入了一个"理解"步骤。

插入带来的代价：
  1. 时间代价：检测耗时 30-50ms → 帧率下降
  2. 内存代价：检测器模型权重 ≈ 150KB PSRAM
  3. 格式代价：神经网络无法处理 JPEG 压缩数据，必须是原始像素

设计师面临的根问题：
  "如何在不破坏原有管道的前提下，插入一个耗时、耗内存、还要求特定数据格式的步骤？"

  答案：用 if 分支。检测关闭 → 原路；检测开启 → 新路。
        路径内部再分层：RGB565 直通（零拷贝）或 统统转 RGB888（万能兼容）。
```

---

## 18.1 数据格式的物理约束：为什么不能直接在 JPEG 上做检测？

在动手看代码之前，必须先理解一个根本的硬件约束。这个问题如果不搞清楚，后面的所有代码逻辑都会感觉"莫名其妙"。

### 18.1.1 JPEG 和 RGB565 的本质区别

```
摄像头传感器 → ADC → 原始像素数据

原始像素数据有两条出路：

出路 1：硬件 JPEG 编码器（CameraWebServer/ 的默认配置）
  像素数据 → JPEG 硬件编码器 → 压缩后的 JPEG 字节流
  优点：速度快（硬件并行）、体积小（10:1 压缩）、直接可发送
  缺点：JPEG 数据不是像素阵列，神经网络无法直接使用

出路 2：保留为 RGB565 格式（CameraWebServer-2/ 检测时需要的配置）
  像素数据 → 直接存入帧缓冲（每个像素 16 位 RGB565）
  优点：每个像素值直接可读，卷积运算可以直接做
  缺点：体积大（不压缩）、需要额外编码步骤才能发送给浏览器
```

**为什么神经网络不能处理 JPEG？** 这是理解整个数据流设计的根本问题：

```
JPEG 压缩后的数据（十六进制）：
  FF D8 FF E0 00 10 4A 46 49 46 00 01 ...
  ↑这是"压缩算法"的输出，包括文件头、霍夫曼表、量化后的 DCT 系数等
  这些字节和"第 3 行第 5 列的像素是什么颜色"完全没有直接关系

RGB565 原始像素（十六进制）：
  07E0 07E0 F800 07E0 ...
  ↑每 2 个字节 = 一个像素的颜色值
  07E0 = 绿，F800 = 红（在 RGB565 格式下）

神经网络需要"直接读像素值做卷积运算"：
  输入层：[像素(0,0), 像素(0,1), ..., 像素(239,239)] → 240×240×3 = 172,800 个值
  每一个值都必须是"这个像素红/绿/蓝分量的强度"，不是一个 JPEG 压缩系数的值
```

**一个关键洞察**：ESP32 的 OV2640/OV5640 摄像头传感器内建了 JPEG 硬件编码器。这意味着从像素到 JPEG 的转化是"零 CPU 开销"的——硬件自动完成。但反过来，从 JPEG 解压回像素（JPEG 解码）需要 CPU 软件完成，这在 ESP32 上非常慢。所以 CameraWebServer/ 的原版设计是"摄像头输出 JPEG → 直接发送到浏览器"，CPU 几乎不参与——这是最优策略。

但 CameraWebServer-2/ 必须打破这个策略——它需要让 CPU"看到"原始像素来做 AI 推理。这正是 `capture_handler` 和 `stream_handler` 中新增代码要解决的核心问题。

### 18.1.2 代码中的解决方案：两条路径

设计师没有强制要求摄像头改为 RGB565 模式（这会破坏原版的 JPEG 直发流程），而是设计了**两条自适应路径**：

```
                 fb = esp_camera_fb_get()
                           │
                    fb->format 是什么？
                           │
              ┌────────────┼────────────┐
              │ RGB565 且               │ JPEG / GRAYSCALE / 其他
              │ 未开识别                │
              ▼                         ▼
      ┌─────────────────┐     ┌─────────────────────┐
      │ 路径 A：直通路径  │     │ 路径 B：格式转换路径  │
      │ （零拷贝）        │     │ （万能兼容）          │
      │                 │     │                     │
      │ fb->buf 是       │     │ ① malloc(out_len)  │
      │ RGB565 像素数组   │     │   分配临时缓冲区     │
      │     ↓            │     │ ② fmt2rgb888()     │
      │ 直接 infer()     │     │   转换 → RGB888    │
      │     ↓            │     │ ③ return(fb)       │
      │ draw_face_boxes  │     │   尽早归还帧缓冲    │
      │     ↓            │     │ ④ infer(out_buf)   │
      │ fmt2jpg          │     │ ⑤ (可选)识别       │
      │     ↓            │     │ ⑥ draw_face_boxes  │
      │ 发送             │     │ ⑦ fmt2jpg          │
      │                  │     │ ⑧ free(out_buf)    │
      │                  │     │ ⑨ 发送             │
      └─────────────────┘     └─────────────────────┘

路径 A 的选择条件：
  fb->format == PIXFORMAT_RGB565 && !recognition_enabled
  → 摄像头刚好输出 RGB565，且没开识别 → 零拷贝直通

路径 B 的选择条件：
  所有其他情况
  → 包括 JPEG/YUV/GRAYSCALE 格式
  → 包括 RGB565 但识别开启（需 RGB888 格式）
```

**两条路径的本质区别**：

| 维度 | 路径 A（直通） | 路径 B（转换） |
|------|-------------|-------------|
| 额外内存分配 | 0（零拷贝） | `width × height × 3` 字节 |
| 格式转换耗时 | 0 | `fmt2rgb888()` ≈ 2-5ms |
| 像素格式 | RGB565（16 位） | RGB888（24 位） |
| 支持识别 | 否 | 是（RGB888 是识别器需要的格式） |
| 适用场景 | 摄像头设 RGB565 + 纯检测 | JPEG 摄像头 / 或需要识别 |

> **RTOS 知识点（对应 RTOS_Esp32/第四节《FreeRTOS 内存管理——切蛋糕的艺术》）**：
> 路径 A 是实现**零拷贝设计**的典范。在 RTOS 的上下文里，减少一次 `malloc` 不仅节省 CPU（`malloc` 需要遍历空闲链表），更避免了堆碎片化的风险。路径 B 每次都要分配 `width × height × 3` 字节的临时缓冲——对于 400×300 的图像就是 360KB，约占 PSRAM 4MB 的 9%。单次还好，但如果频繁拍照，每次 `malloc/free` 都可能加速碎片化。

---

## 18.2 capture_handler 中的检测管线（app_httpd.cpp:353-518）

`capture_handler` 是拍照功能——用户点击网页上的"拍照"按钮触发一次 HTTP 请求。CameraWebServer-2/ 在这个函数中插入了约 132 行新增检测代码。

### 18.2.1 从原版到增强版的演化

```
原版 CameraWebServer/ capture_handler 的执行流程：
  ① esp_camera_fb_get()        ← 从帧缓冲池获取一帧
  ② 判断 fb->format
     ├─ JPEG  → 直接 httpd_resp_send(fb->buf, fb->len) 发送
     └─ 非 JPEG → frame2jpg_cb() 转 JPEG → 发送
  ③ esp_camera_fb_return(fb)   ← 归还帧缓冲

CameraWebServer-2/ capture_handler 的执行流程：
  ① esp_camera_fb_get()
  ② 判断：detection_enabled 且 fb->width ≤ 400？
     ├─ 否 → 跟原版完全一样（回退到原版逻辑）
     └─ 是 → ③ 判断 fb->format
              ├─ RGB565 且 未开识别 → 路径 A
              └─ 其他 → 路径 B

关键：原版逻辑完全保留，"回退"不是"替代"，是"新增分支"。
      检测分支是 if 的一个 else，需要满足条件才走。
```

### 18.2.2 完整代码逐段讲解

**第一段：检测入口判断（第 385-395 行）**

```cpp
#if CONFIG_ESP_FACE_DETECT_ENABLED
    size_t out_len, out_width, out_height;
    uint8_t *out_buf;
    bool s;
#if ARDUHAL_LOG_LEVEL >= ARDUHAL_LOG_LEVEL_INFO
    bool detected = false;
#endif
    int face_id = 0;
    if (!detection_enabled || fb->width > 400)    // ← ① 两个条件
    {
        // === 回退到原版拍照逻辑（第 396-421 行）===
#endif
```

**① `!detection_enabled || fb->width > 400` 的双重判断**

这是代码中最容易被忽视的设计智慧。

```
条件 1：!detection_enabled（检测开关关了）
  → 用户没开检测 → 没必要走 AI 路径 → 回退原版
  → 这是"用户意愿"判断

条件 2：fb->width > 400（图像太宽）
  → 即使检测开着，但分辨率太高 → 检测耗时过长 → 回退原版
  → 这是"资源可行性"判断

为什么是 400？

各种分辨率下的检测耗时估算（MSR+MNP 两级）：
  240×240 → 检测约 25ms → 人脸太小，可能检不到
  320×240 → 检测约 35ms → 流畅可用
  400×296 → 检测约 50ms → 可接受（拍照后等 0.05 秒）
  640×480 → 检测约 150ms → 体验变差（等 0.15 秒）
  1600×1200 → 检测约 700ms → 不可接受

400 是"可用体验"和"可用精度"的经验平衡点。
```

这是一种**优雅降级**策略（Graceful Degradation）：当资源不够时，自动降低服务质量（跳过检测），而不是让整个请求失败或卡死。这是嵌入式 RTOS 的核心哲学——**宁可降低服务质量，也不要让系统崩溃**。

**第二段：路径 A —— RGB565 直通（第 424-453 行）**

```cpp
    jpg_chunking_t jchunk = {req, 0};

    if (fb->format == PIXFORMAT_RGB565
#if CONFIG_ESP_FACE_RECOGNITION_ENABLED
     && !recognition_enabled                     // ← ② 识别开启时强制不走路 A
#endif
     ){
#if TWO_STAGE
        // ③ 创建检测器（局部变量，函数返回时自动析构）
        HumanFaceDetectMSR01 s1(0.1F, 0.5F, 10, 0.2F);
        HumanFaceDetectMNP01 s2(0.5F, 0.3F, 5);
        // ④ 两级推理
        std::list<dl::detect::result_t> &candidates =
            s1.infer((uint16_t *)fb->buf, {(int)fb->height, (int)fb->width, 3});
        std::list<dl::detect::result_t> &results =
            s2.infer((uint16_t *)fb->buf, {(int)fb->height, (int)fb->width, 3}, candidates);
#else
        HumanFaceDetectMSR01 s1(0.3F, 0.5F, 10, 0.2F);
        std::list<dl::detect::result_t> &results =
            s1.infer((uint16_t *)fb->buf, {(int)fb->height, (int)fb->width, 3});
#endif
        if (results.size() > 0) {               // ⑤ 检测到了才画框
            fb_data_t rfb;
            rfb.width = fb->width;
            rfb.height = fb->height;
            rfb.data = fb->buf;                  // ← 直接指向帧缓冲，零拷贝
            rfb.bytes_per_pixel = 2;
            rfb.format = FB_RGB565;
#if ARDUHAL_LOG_LEVEL >= ARDUHAL_LOG_LEVEL_INFO
            detected = true;
#endif
            draw_face_boxes(&rfb, &results, face_id);
        }
        // ⑥ 编码 + 流式发送
        s = fmt2jpg_cb(fb->buf, fb->len, fb->width, fb->height,
                       PIXFORMAT_RGB565, 90, jpg_encode_stream, &jchunk);
        esp_camera_fb_return(fb);               // ⑦ 归还帧缓冲
```

**② 为什么 `!recognition_enabled` 是路径 A 的条件？**

路径 A 使用 RGB565 格式（16 位/像素），但人脸识别需要的 Tensor 输入是 RGB888 格式（24 位/像素）。如果 `recognition_enabled == 1`，即使帧缓冲是 RGB565，也必须走路径 B 把它转成 RGB888 才能给识别器用。

**③④ 检测器局部创建（与 stream_handler 的关键差异）**

```
capture_handler 的策略：检测器在函数体内创建
  HumanFaceDetectMSR01 s1(...);  // 这是函数栈上的局部变量
  s1.infer(...)
  // 函数返回时 → s1 析构 → 模型权重卸载 → PSRAM 释放

  "用后即弃"策略：拍照是偶尔触发的，没必要让 ~150KB 模型常驻内存。

stream_handler 的策略：检测器在循环外创建（见 18.3 节）
  HumanFaceDetectMSR01 s1(...);  // 循环之前创建
  while(true) { s1.infer(...) }  // 模型常驻 PSRAM

  "一次加载，反复使用"策略：每帧 50ms，每帧都加载模型 100ms → 不可接受。
```

**⑤⑥⑦ 画框→编码→归还**

注意顺序：**画框在编码之前**。这确保了人脸框被画在原始像素上，然后才被编码进 JPEG。编码后的 JPEG 已经包含了画好的框。

`esp_camera_fb_return(fb)` 在第 453 行——路径 A 中，帧缓冲一直保留到编码完成后才归还。因为编码器读取的就是 `fb->buf`（`fmt2jpg_cb` 的第一个参数）。

**第三段：路径 B —— 万能转换路径（第 454-505 行）**

```cpp
    } else {
        // ⑧ 分配转换缓冲区
        out_len = fb->width * fb->height * 3;
        out_width = fb->width;
        out_height = fb->height;
        out_buf = (uint8_t*)malloc(out_len);
        if (!out_buf) {
            log_e("out_buf malloc failed");
            httpd_resp_send_500(req);
            return ESP_FAIL;                     // ← ⑧ 分配失败直接报错
        }
        // ⑨ 格式转换
        s = fmt2rgb888(fb->buf, fb->len, fb->format, out_buf);
        esp_camera_fb_return(fb);                // ← ⑩ 尽早归还！
        fb = NULL;                                // ← 防止后续误用

        if (!s) {
            free(out_buf);
            log_e("To rgb888 failed");
            httpd_resp_send_500(req);
            return ESP_FAIL;                     // ← ⑨ 转换失败也报错
        }

        fb_data_t rfb;
        rfb.width = out_width;
        rfb.height = out_height;
        rfb.data = out_buf;
        rfb.bytes_per_pixel = 3;                 // ← RGB888 = 3 字节/像素
        rfb.format = FB_BGR888;

#if TWO_STAGE
        HumanFaceDetectMSR01 s1(0.1F, 0.5F, 10, 0.2F);
        HumanFaceDetectMNP01 s2(0.5F, 0.3F, 5);
        std::list<dl::detect::result_t> &candidates =
            s1.infer((uint8_t *)out_buf, {(int)out_height, (int)out_width, 3});
        std::list<dl::detect::result_t> &results =
            s2.infer((uint8_t *)out_buf, {(int)out_height, (int)out_width, 3}, candidates);
#else
        HumanFaceDetectMSR01 s1(0.3F, 0.5F, 10, 0.2F);
        std::list<dl::detect::result_t> &results =
            s1.infer((uint8_t *)out_buf, {(int)out_height, (int)out_width, 3});
#endif

        if (results.size() > 0) {
#if ARDUHAL_LOG_LEVEL >= ARDUHAL_LOG_LEVEL_INFO
            detected = true;
#endif
#if CONFIG_ESP_FACE_RECOGNITION_ENABLED
            if (recognition_enabled) {
                face_id = run_face_recognition(&rfb, &results);  // ⑫ 识别
            }
#endif
            draw_face_boxes(&rfb, &results, face_id);            // ⑬ 画框
        }

        // ⑭ 编码 + 发送
        s = fmt2jpg_cb(out_buf, out_len, out_width, out_height,
                       PIXFORMAT_RGB888, 90, jpg_encode_stream, &jchunk);
        free(out_buf);                                           // ⑮ 释放
    }
```

**⑧ 内存分配：`out_len = w × h × 3`**

为什么要乘 3？因为 RGB888 格式每个像素 3 字节（红、绿、蓝各 1 字节）。对于 400×300 的图像，`out_len = 400 × 300 × 3 = 360,000 字节 = 约 352KB`。注意有完整的错误处理——`malloc` 返回 NULL 则返回 500 错误。

**⑩ 尽早归还帧缓冲——RTOS 资源管理的黄金实践**

```
路径 B 的关键时序：
  fb = esp_camera_fb_get()          ← 获取帧缓冲（从缓冲池）
  fmt2rgb888(fb->buf, ..., out_buf)  ← 把像素复制到 out_buf
  esp_camera_fb_return(fb)           ← 立即归还！
  fb = NULL;                         ← 置空指针，防止后续误用

  // 之后的 s1.infer() / draw_face_boxes() / fmt2jpg_cb()
  // 全部在 out_buf 上操作，完全不碰 fb

为什么"尽早归还"如此重要？
  - 帧缓冲是 ESP32 摄像头驱动的稀缺资源（默认只有 1-2 个）
  - 持有帧缓冲 = 摄像头驱动无法写入新帧 = 可能丢帧
  - s1.infer() 耗时 30-50ms，这段时间如果持有帧缓冲，
    摄像头驱动可能已经产出了 1-2 帧新画面但无处存放
  - 尽早归还 → 释放缓冲池资源 → 允许驱动继续工作
```

这就是 RTOS 中"互斥资源的最小持有时间"原则——获取资源后，只做必须用它做的事，做完立刻释放。这个原则在第六章（互斥锁）中反复强调。

**⑫ 识别嵌入（仅在路径 B 中）**

路径 B 的另一个关键特性——它支持人脸识别。因为 `fmt2rgb888` 转换后的 `out_buf` 是 RGB888 格式，识别器需要的就是这个格式。

**⑭⑮ 编码 + 释放**

路径 B 中，`fmt2jpg_cb` 的第一个参数是 `out_buf`（不是 `fb->buf`）。编码完成后释放 `out_buf`——保证每个 `malloc` 都有对应的 `free`。

**第四段：日志输出（第 515 行）**

```cpp
log_i("FACE: %uB %ums %s%d",
      (uint32_t)(jchunk.len),                    // JPEG 文件大小
      (uint32_t)((fr_end - fr_start) / 1000),    // 总耗时（ms）
      detected ? "DETECTED " : "",               // 是否检测到脸
      face_id);                                   // 识别 ID（检测到时）
```

示例输出：
```
FACE: 15234B 65ms DETECTED 3
      └─────┘ └──┘ └───────┘ └┘
      文件大小  耗时  是否检测到脸 识别ID
```

---

### 18.2.3 本节 RTOS 知识点

> **RTOS 知识点（对应 RTOS_Esp32/第六节《互斥锁与任务同步》）**：
>
> capture_handler 和 stream_handler 可能同时被触发——用户一边开着视频流，一边点击拍照。两者都调用 `esp_camera_fb_get()` 获取帧缓冲。
>
> `esp_camera_fb_get` 内部使用了信号量保护帧缓冲池，保证两个任务不会拿到同一块帧缓冲。但这里有一个潜在的性能问题：如果 capture_handler 在路径 B 中花费 65ms 做检测+编码，stream_handler 在这 65ms 内获取帧缓冲可能会因为缓冲池耗尽而等待或丢帧。
>
> 这就是 RTOS 中的**资源竞争**——多个任务竞争同一个稀缺资源（帧缓冲池）。解决方案不是"加更多锁"，而是"最小化持有时间"（路径 B 中的 `esp_camera_fb_return(fb)` 紧接着 `fmt2rgb888` 之后就是这一思想的体现）。
>
> **对应 RTOS_Esp32/第十节《哲学家就餐问题与死锁》**：
> 如果 capture_handler 持有帧缓冲 A（等待编码完成），stream_handler 持有帧缓冲 B（等待检测完成），而编码器又需要等待某种资源——这就形成了类似哲学家就餐的死锁条件。虽然这段代码中没有发生，但理解这种可能性是 RTOS 程序员的必修课。

---

## 18.3 stream_handler 中的检测管线（app_httpd.cpp:520-795）

stream_handler 是 CameraWebServer-2/ 中**最长、最复杂**的函数。新增的检测代码约 259 行。它与 capture_handler 有相同的核心逻辑（两级检测、画框、编码），但有三个根本性的设计差异。

### 18.3.1 设计差异全景

| 维度 | capture_handler | stream_handler |
|------|----------------|----------------|
| 检测器创建位置 | 函数体内（局部变量） | `while(true)` 循环之前 |
| 模型加载次数 | 每次拍照都加载 | stream 启动时加载一次 |
| 模型常驻内存 | 否（用完释放） | 是（~150KB PSRAM） |
| 计时精度 | 总耗时一条日志 | 四阶段精确计时 |
| 帧缓冲释放 | 编码后归还 | 多种路径，各有不同释放时机 |
| 帧率影响 | 不适用（单次） | 检测延迟直接决定最大帧率 |
| 设计哲学 | 短任务模式：最小化内存 | 长任务模式：最小化重复开销 |

### 18.3.2 差异 1：检测器在循环外创建（第 528-547 行）

```cpp
static esp_err_t stream_handler(httpd_req_t *req)
{
    camera_fb_t *fb = NULL;
    struct timeval _timestamp;
    esp_err_t res = ESP_OK;
    size_t _jpg_buf_len = 0;
    uint8_t *_jpg_buf = NULL;
    char *part_buf[128];

#if CONFIG_ESP_FACE_DETECT_ENABLED
    // ... 计时变量声明 ...

    // === 关键！检测器在 while(true) 之外创建 ===
#if TWO_STAGE
    HumanFaceDetectMSR01 s1(0.1F, 0.5F, 10, 0.2F);
    HumanFaceDetectMNP01 s2(0.5F, 0.3F, 5);
#else
    HumanFaceDetectMSR01 s1(0.3F, 0.5F, 10, 0.2F);
#endif
#endif

    // ... HTTP 响应头设置 ...

    while (true) {                                     // ← 循环从这里开始
        fb = esp_camera_fb_get();
        // ... s1.infer() / s2.infer() 每帧都调用 ...
    }
}
```

这个设计的含义：**模型在 stream 启动时加载一次（约 100ms），之后每帧直接推理，不再重复加载**。如果每帧都加载一次模型，帧率从 ~20fps 降到 ~10fps 以下——用户看视频会明显卡顿。

```
为什么 stream 用"常驻"而 capture 用"即弃"？

capture（拍照）：用户偶尔点击
  → 模型加载 100ms 在整个拍照流程（可能 3 秒）中只占 3%
  → 常驻 PSRAM 的代价（~150KB）在不需要时纯属浪费
  → "即弃"策略：用的时候花 100ms 加载，不用的时候归还内存

stream（视频流）：一直开着
  → 每帧 50ms，加载 100ms → 帧率下降 67%
  → 常驻 PSRAM 的代价（~150KB / 4MB = ~4%）可接受
  → "常驻"策略：花 100ms 加载一次，换来长期稳定的帧率
```

### 18.3.3 差异 2：四阶段精确计时（第 589-721 行）

stream_handler 在路径 A 和路径 B 的每个关键步骤都插入了计时点：

```cpp
// 时间戳定义（循环内每帧初始化）
#if ARDUHAL_LOG_LEVEL >= ARDUHAL_LOG_LEVEL_INFO
    fr_start = esp_timer_get_time();
    fr_ready = fr_start;        // 初始值 = fr_start
    fr_encode = fr_start;
    fr_recognize = fr_start;
    fr_face = fr_start;
#endif

// 检测开启时：
if (detection_enabled && fb->width <= 400) {
    // 路径 A 的计时点：
    fr_ready = esp_timer_get_time();        // 时刻 1：格式准备完成（路径 A 中 = 抓帧后）
    // s1.infer() + s2.infer()
    fr_face = esp_timer_get_time();         // 时刻 2：检测推理完成
    fr_recognize = fr_face;                 // 时刻 3：识别完成（未开识别时 = 等于 fr_face）
    // draw_face_boxes() → fmt2jpg()
    fr_encode = esp_timer_get_time();       // 时刻 4：编码完成

    // 路径 B 的计时点类似，但 fr_ready 在 fmt2rgb888 后才设置
    // fr_recognize 在 run_face_recognition 后才设置
}
```

**计时计算与日志输出**：

```cpp
// 第 760-786 行：计算各阶段耗时
int64_t ready_time      = (fr_ready - fr_start) / 1000;       // 准备耗时（ms）
int64_t face_time       = (fr_face - fr_ready) / 1000;        // 检测耗时（ms）
int64_t recognize_time  = (fr_recognize - fr_face) / 1000;    // 识别耗时（ms）
int64_t encode_time     = (fr_encode - fr_recognize) / 1000;  // 编码耗时（ms）
int64_t process_time    = (fr_encode - fr_start) / 1000;      // 总处理耗时（ms）

int64_t frame_time = fr_end - last_frame;
frame_time /= 1000;                    // 帧间隔（ms）
uint32_t avg_frame_time = ra_filter_run(&ra_filter, frame_time); // 滑动平均

log_i("MJPG: %uB %ums (%.1ffps), AVG: %ums (%.1ffps)"
      ", %u+%u+%u+%u=%u %s%d",
      jpg_buf_len,                      // JPEG 文件大小
      frame_time, 1000.0/frame_time,   // 瞬时帧间隔和帧率
      avg_frame_time, 1000.0/avg_frame_time, // 平均帧间隔和帧率
      ready_time, face_time,            // 四阶段耗时
      recognize_time, encode_time,      //
      process_time,                     // 总耗时
      detected ? "DETECTED " : "",      // 是否检测到
      face_id);                         // 识别 ID
```

**示例输出**：
```
MJPG: 12345B 55ms (18.2fps), AVG: 52ms (19.2fps), 3+48+0+4=55 DETECTED 1
└──────┘ └─┘ └────┘           └──┘                | |  | |  |       |
 大小    瞬时  瞬时帧率        平均帧率             | |  | |  |      ID:1
      帧间隔                                    准备 检测 识别 编码
```

**这张日志揭示了系统的性能瓶颈分布**：

```
数据分析：
  face_time = 48ms   ← 占比 87% → 主要瓶颈！
  ready_time = 3ms   ← 格式准备（路径 B 时：fmt2rgb888）
  recognize_time = 0  ← 未开识别
  encode_time = 4ms   ← JPEG 编码
  process_time = 55ms ← 总处理
  frame_time = 55ms   ← 帧间隔

结论：如果能把检测时间从 48ms 降到 24ms，帧率就会从 18fps 提升到 ~35fps。
      而检测时间主要花在神经网络推理上——减少它的方法：
      - 降低图像分辨率（320→240）
      - 使用单级检测（TWO_STAGE=0）
      - 升级芯片（ESP32→ESP32-S3，SIMD 加速推理）
```

**`ra_filter_run` 滑动平均滤波**（已在第七章讲解过），这里回顾一下：

```cpp
// app_httpd.cpp:152-168
static int ra_filter_run(ra_filter_t *filter, int value)
{
    filter->sum -= filter->values[filter->index];    // 减去旧值
    filter->values[filter->index] = value;           // 存入新值
    filter->sum += filter->values[filter->index];    // 加上新值
    filter->index++;
    filter->index = filter->index % filter->size;    // 环形推进
    if (filter->count < filter->size) filter->count++;
    return filter->sum / filter->count;              // 返回平均值
}
```

它维护一个环形缓冲区（`ra_filter_init(&ra_filter, 20)` 表示最近 20 帧），每帧计算滑动平均值。这避免了因某帧的偶然波动（如 WiFi 重传导致帧间隔跳到 200ms）让 FPS 显示剧烈跳动。

### 18.3.4 差异 3：帧缓冲的多种释放路径（第 742-752 行）

stream_handler 中有**三种不同的帧缓冲处理路径**，每种路径下帧缓冲和 JPEG 缓冲的归属关系不同：

```
┌──────────────────────────────────────────────────────┐
│ 路径① 检测关闭/分辨率太高：                             │
│   fb = get() → frame2jpg() → return(fb)              │
│   _jpg_buf 指向 fb->buf 内部 → 归还 fb 即可           │
├──────────────────────────────────────────────────────┤
│ 路径② 检测开启 + RGB565（路径 A）：                    │
│   fb = get() → infer() → draw_boxes() → fmt2jpg()    │
│   → esp_camera_fb_return(fb) → fb=NULL               │
│   _jpg_buf 是 fmt2jpg 动态分配的 → 需要 free()        │
├──────────────────────────────────────────────────────┤
│ 路径③ 检测开启 + 非 RGB565（路径 B）：                │
│   fb = get() → fmt2rgb888(fb→out_buf) → return(fb)   │
│   → infer(out_buf) → fmt2jpg(out_buf) → free(out_buf)│
│   _jpg_buf 是 fmt2jpg 动态分配的 → 需要 free()        │
└──────────────────────────────────────────────────────┘
```

**释放逻辑（第 742-752 行）**：

```cpp
if (fb) {
    esp_camera_fb_return(fb);     // 路径①：_jpg_buf 在 fb->buf 内部
    fb = NULL;                     //   归还帧缓冲 = 一并归还 JPEG 数据
    _jpg_buf = NULL;               //   置空，防止后续误 free
} else if (_jpg_buf) {
    free(_jpg_buf);               // 路径②③：_jpg_buf 是独立 malloc 的
    _jpg_buf = NULL;               //   需要显式 free
}
```

这个逻辑区分了两种情况：
- `fb != NULL` → 走的是路径①，`_jpg_buf` 指向帧缓冲内部，归还 `fb` 即可
- `fb == NULL && _jpg_buf != NULL` → 走的是路径②或③，`_jpg_buf` 是 `fmt2jpg` 内部 `malloc` 来的，需要 `free`

**如果写错会有什么后果？**

```
错误 1：路径②中忘记 return(fb)，又去 free(_jpg_buf)
  _jpg_buf 指向的内容已经被 esp_camera_fb_return 释放
  → use-after-free → 可能损坏帧缓冲池数据 → 后续摄像头操作崩溃

错误 2：路径①中去 free(_jpg_buf)
  _jpg_buf 指向 fb->buf 内部，free 内部指针 → 行为未定义 → 崩溃

错误 3：路径③中忘记 free(_jpg_buf)
  → 内存泄漏 → 每帧泄漏约 15KB JPEG 数据 → 几分钟后 PSRAM 耗尽
```

这就是嵌入式系统中**资源所有权管理**的复杂性——同一个变量在不同路径下有不同的拥有者，搞混了就是灾难。

---

### 18.3.5 完整的 stream_handler 检测管线流程

```
while(true) {
    ┌─ fb = esp_camera_fb_get()                      // 阻塞等待新帧
    │
    ├─ detection_enabled == 0 或 fb->width > 400？
    │   YES → 路径①：
    │          frame2jpg(fb) → 发送 → return(fb) → 继续下一轮
    │
    │   NO  → ▼
    │
    ├─ fb->format == RGB565 且 recognition_enabled == 0？
    │   YES → 路径②（零拷贝）：
    │          fr_ready = now()
    │          s1.infer(fb->buf) → s2.infer(fb->buf, cand)
    │          fr_face = now()
    │          draw_face_boxes(fb)
    │          fmt2jpg(fb->buf) → _jpg_buf
    │          fr_encode = now()
    │          esp_camera_fb_return(fb) → fb = NULL
    │
    │   NO  → ▼
    │
    └─ 路径③（格式转换）：
           out_buf = malloc(w*h*3)
           fmt2rgb888(fb->buf → out_buf)
           esp_camera_fb_return(fb) → fb = NULL
           fr_ready = now()
           s1.infer(out_buf) → s2.infer(out_buf, cand)
           fr_face = now()
           (可选) run_face_recognition(out_buf) → fr_recognize = now()
           draw_face_boxes(out_buf)
           fmt2jpg(out_buf) → _jpg_buf
           fr_encode = now()
           free(out_buf)

    发送阶段（公共）：
    httpd_resp_send_chunk(STREAM_BOUNDARY)
    httpd_resp_send_chunk(STREAM_PART)
    httpd_resp_send_chunk(_jpg_buf, _jpg_buf_len)

    释放阶段（公共）：
    if (fb) return(fb)         // 路径①
    else if (_jpg_buf) free(_jpg_buf)  // 路径②③

    日志阶段：
    计算四阶段耗时 → 输出详细性能日志
    记录本帧时间到 last_frame
}
```

---

## 18.4 两种 handler 设计策略对比

capture_handler 和 stream_handler 虽然功能相似（都是"检测+画框+编码+发送"），但设计策略完全不同。下面将这两个设计范式的差异提炼为可复用的工程原则。

### 18.4.1 对比总表

| 维度 | capture_handler（拍照） | stream_handler（视频流） |
|------|------------------------|-------------------------|
| **触发方式** | HTTP GET 请求一次 | HTTP 长连接持续推送 |
| **执行频率** | 偶尔（用户点击按钮） | 连续（每帧 ≈ 50ms） |
| **检测器创建位置** | 函数体内（局部变量） | `while(true)` 循环外部 |
| **模型加载次数** | 每次拍照都加载（≈100ms） | stream 启动时加载一次 |
| **模型内存占用** | 短暂（用完即释放） | 常驻 PSRAM（≈150KB） |
| **内存策略** | **用后即弃**——零内存累积 | **一次分配**——反复使用 |
| **格式支持** | 路径 A + 路径 B | 路径 A + 路径 B（逻辑一致） |
| **识别支持** | 路径 B 模式下支持 | 路径 B 模式下支持 |
| **性能计时** | 总耗时一条日志 | 四阶段精确计时 |
| **帧率影响** | 不适用（单次操作） | 检测延迟 = 帧率上限 |
| **设计哲学** | **短任务模式** | **长任务模式** |

### 18.4.2 两种设计范式的深层权衡

```
capture_handler 范式：短任务模式
  适用场景：偶尔执行的、非连续的任务
  核心原则：最小化"不使用时的内存浪费"
  实现手段：
    - 对象在需要时才创建（懒加载）
    - 用后立刻释放（不缓存）
    - 宁可每次多花 100ms 加载，也不浪费 150KB 内存

  优点：内存效率最高（不用检测时完全不占 PSRAM）
  缺点：每次执行都多花 ≈100ms 模型加载时间
  适合：拍照、单次分析、定时巡检

stream_handler 范式：长任务模式
  适用场景：持续执行的、高频重复的任务
  核心原则：最小化"每轮次的重复开销"
  实现手段：
    - 对象在循环外创建（预加载）
    - 模型常驻内存直到 stream 结束
    - 宁可占用 150KB 内存，也不能每帧浪费 100ms

  优点：检测延迟稳定可预测（模型加载只花一次时间）
  缺点：模型常驻 PSRAM，占用约 4% 的总 PSRAM
  适合：视频流、持续监控、高频采样
```

### 18.4.3 延伸思考：如果你要设计"每 30 秒自动拍照并检测人脸"

这是一个新场景——不连续（每 30 秒一次）、但也不偶尔（每 30 秒触发一次）。应该用哪种策略？

```
方案 A（capture 模式）：每 30 秒创建一个新检测器，加载模型，检测，释放
  每 30 秒额外开销：100ms 加载 + 50ms 检测 = 150ms
  PSRAM 占用：0（不用时不占）

方案 B（stream 模式）：一直保持一个检测器在内存中，定时触发检测
  每 30 秒额外开销：50ms 检测（无需加载）
  PSRAM 占用：150KB 常驻

方案 C（混合模式）：如果 stream 正在运行，复用其检测器；
                 如果 stream 未运行，用 capture 方式创建-检测-释放
  最优：结合两种模式的优点

结论：没有"最佳"方案——只有"最适合当前约束"的方案。
      这就是嵌入式系统设计的核心：不是做正确的事，是在约束下做合理的事。
```

---

## 18.5 [实验] 通过串口日志定位性能瓶颈

### 实验目的

通过分析 `stream_handler` 的四阶段计时日志，找出当前系统的性能瓶颈。

### 第 1 步：打开串口监视器

1. 烧录 CameraWebServer-2/ 到 ESP32-S3-EYE
2. 打开 Arduino IDE 的串口监视器（波特率 115200）
3. 在浏览器中打开摄像头的 IP 地址，进入视频流页面
4. 点击 "Face Detect" 按钮开启检测

### 第 2 步：收集 10 条日志并分析

从串口输出中找 10 条包含四阶段计时的日志（如 `3+48+0+5=56`），填表：

| 序号 | ready | face | recognize | encode | process | 帧率(fps) | 瓶颈阶段 |
|------|-------|------|-----------|--------|---------|-----------|---------|
| 1 | | | | | | | |
| 2 | | | | | | | |
| ... | | | | | | | |

分析：
- `face_time` 占比 = face / process × 100%
- 瓶颈是否在 `face_time`？（通常 >80% 即为瓶颈）
- 如果 `recognize_time` > 0，识别比检测慢多少？

### 第 3 步：对比不同分辨率下的数据

在浏览器中修改分辨率（QVGA → QQVGA），收集新数据，观察：
- 降低分辨率后，`face_time` 降低多少？
- 帧率提升多少？

### 第 4 步：画出"分辨率→face_time"散点图

把你收集的数据画成散点图。你会看到一条近似线性的关系——输入图像的像素数翻倍，检测时间也翻倍。这是因为神经网络的计算量与输入像素数成正比。

---

## 18.6 RTOS 知识点汇总

本章展示了 AI 功能在"短任务"和"长任务"两种场景下的集成模式：

| 代码位置 | 代码逻辑 | RTOS 概念 | 对应的 RTOS_Esp32 教程 | 为什么重要 |
|---------|---------|----------|---------------------|----------|
| `app:393,596` | `fb->width > 400` 跳过检测 | **优雅降级**——资源不足时自动降低服务质量 | 第三节《调度器工作原理与任务管理》 | RTOS 核心思想：资源有限时，宁可降低 QoS 也不能让系统崩溃 |
| `app:466,670` | 路径 B 中 `fmt2rgb888` 后立即 `return(fb)` | **共享资源尽早释放**——最小化互斥资源的持有时间 | 第六节《互斥锁与任务同步》 | 帧缓冲是稀缺资源（1-2 个），持有越短，其他任务等待越短 |
| `app:541-546` | stream 中检测器循环外创建 | **预分配 vs 按需分配**——长任务预分配，短任务按需 | 第四节《内存管理》 | 100ms 加载延迟在 50ms/帧的视频流中不可接受 |
| `app:528-726` | 抓帧→检测→画框→编码→发送串行管线 | **生产者-消费者**——多级数据流水线 | 第七节《生产者-消费者模型》 | 每级输出是下级的输入，阻塞在任一级都会影响全局 |
| `app:742-752` | `if (fb)...else if (_jpg_buf)` 双路径释放 | **资源所有权追踪**——不同路径隶属关系不同 | 第四节/第六节 | 搞混所有权 → double-free 或内存泄漏，嵌入式最难调的 bug |
| `app:589-721` | 四阶段 `esp_timer_get_time()` 计时 | **软件性能分析**——手插计时定位瓶颈 | 第八节《FreeRTOS 软件定时器详解》 | 嵌入式没有 profiler，手插计时是唯一的分析方法 |
| `app:760-772` | `ra_filter_run` 帧间隔滑动平均 | **环形缓冲区**——固定窗口平滑 | 第七节《生产者-消费者模型与同步机制综合应用》 | 消除单帧波动，得到稳定的帧率显示 |

### 本章的核心洞察

CameraWebServer-2/ 的设计展示了嵌入式 AI 的**非侵入式集成**范式：

```
非侵入式集成 = 不重写原有代码 + 在关键节点插入条件分支

原代码的每一行都在，只不过加了一个 else 分支：
  if (!AI_enabled || !AI_capable) {
      原代码（100% 保留）
  } else {
      新代码（AI 检测 + 画框 + ...）
  }

这种设计让同一份代码能编译成两种固件：
  - 无 PSRAM 板子 → 轻量版（≈ CameraWebServer/）
  - 有 PSRAM + S3 板子 → 全功能版（检测 + 识别）

这就是 RTOS 的 configUSE_* 模式在应用层的实践。
```

**本章的第二个核心洞察**：capture_handler 和 stream_handler 代表了嵌入式系统中两种通用的设计范式——**短任务范式**（用后即弃，最小化空闲内存）和**长任务范式**（一次投资，最小化重复开销）。选择哪个范式，取决于"执行频率 × 单次开销"和"内存固定开销"之间的权衡。这就是嵌入式设计的永恒主题——**时间和空间的置换**。

---

## 进入下一章之前，确认你理解以下四个问题：

1. **为什么 capture_handler 和 stream_handler 使用不同的检测器生命周期策略？**
   > capture 偶尔触发 → 加载模型 100ms 可接受 → "用后即弃"省内存。stream 每帧触发 → 每帧都加载 100ms 不可接受 → "一次加载"用到底。本质是"执行频率"决定了"缓存策略"。

2. **如果 `fb->format == PIXFORMAT_JPEG` 且 `detection_enabled == 1`，代码会走哪条路径？为什么？**
   > 会走路径 B。因为 JPEG 数据是压缩后的字节流，神经网络无法直接使用——必须先用 `fmt2rgb888` 解码回 RGB888 像素格式。这是"物理格式"对"算法输入"的硬约束。

3. **路径 A 的零拷贝检查和 `recognition_enabled` 的关系是什么？为什么识别强制走路径 B？**
   > 路径 A 使用 RGB565（2 字节/像素），识别器需要 RGB888（3 字节/像素）作为 Tensor 输入。如果 `recognition_enabled == 1`，即使摄像头输出 RGB565，也必须走路径 B 转成 RGB888 才能给识别器。这是"下游消费者"对"上游数据格式"的约束。

4. **stream_handler 中 `if (fb) ... else if (_jpg_buf)` 的释放逻辑解决了什么问题？如果写错会导致什么后果？**
   > 同一变量 `_jpg_buf` 在不同路径下归属不同——路径①指向 fb 内部，路径②③是独立 malloc。写错会导致：free 内部指针（崩溃）或忘记 free（内存泄漏）。这个模式体现了嵌入式编程中"资源所有权必须清晰"的原则——不多不少，每个分配都要有对应的释放。

---

*第十九章预告：我们将进入 CameraWebServer-2/ 的"终极能力"——人脸识别系统。理解检测和识别的本质区别、`cmd_handler` 中三个 AI 命令的状态约束逻辑、`run_face_recognition()` 的特征提取与比对、以及 Flash 持久化存储如何实现"断电后还记得谁是谁"。*
