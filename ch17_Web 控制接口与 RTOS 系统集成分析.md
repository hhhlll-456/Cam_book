# 第二十章：Web 控制接口与 RTOS 系统集成分析

> **学习目标**：理解 CameraWebServer-2/ 的 Web 控制层如何让用户开关 AI 功能，以及整个 AI 子系统对 RTOS 双核系统的性能影响。本章也是第五阶段的收尾——将前面四章的知识串联成一个完整的系统视角。
>
> **先修要求**：已完成第十六大章（对比总览）、第十七章（基础设施）、第十八章（检测管线）、第十九章（识别系统）的学习。

---

## 20.0 从第一性原理出发：Web 控制层的本质是什么？

前面四章（16-19）我们深入了 CameraWebServer-2/ 的 AI 子系统——编译开关、状态变量、检测管线、识别引擎、Flash 持久化。但所有这些"能力"还有一个关键问题没解决：**用户怎么控制它们？**

```
第一性原理推导：

"控制"的本质：
  用户在浏览器上做一个动作 → 这个动作转化成 ESP32 内部的状态变化
  → 状态变化被正在运行的检测/识别代码感知 → 行为发生改变

这个过程要求三个环节：
  ① 接收用户指令（cmd_handler）
  ② 修改系统状态（全局变量）
  ③ 反馈当前状态（status_handler）

缺少任意一环，控制就断了：
  - 没有①：用户不知道怎么告诉 ESP32 "我要开检测"
  - 没有②：ESP32 知道了但没地方记下来
  - 没有③：用户不知道系统当前是什么状态（按钮是灰的还是亮的？）

三个环节组成一个完整的"控制闭环"：
  用户点击 → cmd_handler 修改状态 → status_handler 报告新状态 → Web UI 更新按钮颜色
```

这就是本章要解决的问题——**控制层**。它不是 AI 功能本身，但它是 AI 功能的"开关面板"和"仪表盘"。

---

## 20.1 cmd_handler 新增的三个控制命令（app_httpd.cpp:900-921）

`cmd_handler` 是摄像头的"遥控器"——浏览器通过 HTTP GET 请求发送 `?var=xxx&val=xxx` 参数，ESP32 解析后执行相应操作。原版 CameraWebServer/ 有 22 个控制变量（framesize、quality、contrast 等），CameraWebServer-2/ 新增了 3 个 AI 相关的。

### 20.1.1 代码全文

```cpp
// app_httpd.cpp:900-921
#if CONFIG_ESP_FACE_DETECT_ENABLED
    // ① face_detect：开关人脸检测
    else if (!strcmp(variable, "face_detect")) {
        detection_enabled = val;               // 直接赋值（0 或 1）
#if CONFIG_ESP_FACE_RECOGNITION_ENABLED
        if (!detection_enabled) {
            recognition_enabled = 0;            // 关检测时强制关识别
        }
#endif
    }
#if CONFIG_ESP_FACE_RECOGNITION_ENABLED
    // ② face_enroll：翻转注册模式
    else if (!strcmp(variable, "face_enroll")){
        is_enrolling = !is_enrolling;           // 翻转开关（toggle）
        log_i("Enrolling: %s", is_enrolling ? "true" : "false");
    }
    // ③ face_recognize：开关人脸识别
    else if (!strcmp(variable, "face_recognize")) {
        recognition_enabled = val;
        if (recognition_enabled) {
            detection_enabled = val;             // 开识别时自动开检测
        }
    }
#endif
#endif
```

### 20.1.2 三个命令的级联状态机

这三个命令形成了一个**级联状态机**——它们之间存在依赖关系，修改一个会影响另一个：

```
                    ┌─────────────────────┐
                    │   face_detect = 0   │
                    │   face_recognize = 0 │
                    │   is_enrolling = 0   │
                    │   (AI 完全关闭)      │
                    └────────┬────────────┘
                             │ 用户点击 "Face Detect" ON
                             ▼
                    ┌─────────────────────┐
                    │   face_detect = 1   │
                    │   face_recognize = 0 │
                    │   is_enrolling = 0   │
                    │   (仅检测，画黄框)    │
                    └────────┬────────────┘
                             │ 用户点击 "Face Recognize" ON
                             ▼
                    ┌─────────────────────┐
                    │   face_detect = 1   │  ← 自动改成 1
                    │   face_recognize = 1 │
                    │   is_enrolling = 0   │
                    │  (检测+识别，绿/红框) │
                    │                     │
                    │   face_enroll toggle  │ ← 独立于前两者
                    │   → is_enrolling 翻转 │
                    └─────────────────────┘
```

### 20.1.3 三条级联规则的逐条分析

**规则 1：`face_detect = 0` → 强制 `face_recognize = 0`（下行级联）**

```cpp
if (!detection_enabled) {
    recognition_enabled = 0;
}
```

逻辑：关检测时必须关识别。检测是识别的前提——没有检测就没有人脸框，没有框就没有关键点，没有关键点就无法对齐，无法对齐就无法识别。

```
这个规则防止了一种"不可能的状态"：
  recognition_enabled = 1, detection_enabled = 0
  → stream_handler 中：detection_enabled==0 → 跳过整个检测分支
  → run_face_recognition() 永远不会被调用
  → "识别开着"但实际什么都没做
  → 用户在浏览器上看不到任何变化，以为 bug

级联保证了：状态始终自洽。不能出现"开车但没引擎"的情况。
```

**规则 2：`face_recognize = 1` → 自动 `face_detect = 1`（上行级联）**

```cpp
if (recognition_enabled) {
    detection_enabled = val;
}
```

逻辑：用户要开识别 → 说明他需要检测 → 自动帮他开。这是一种**体贴的设计**——用户不需要手动先开检测再开识别，两步简化为一步。

**规则 3：`face_enroll` 独立于前两者（无级联）**

```cpp
is_enrolling = !is_enrolling;
```

注册模式不与检测/识别联锁。它是第三种独立状态——你可以：
- 只在检测模式下注册（虽然识别没开，但如果编译时识别宏是开的，`run_face_recognition` 仍会尝试注册）
- 在检测+识别模式下注册（正常使用场景）
- 注册模式的翻转开关意味着：**同一个按钮既是"进入注册"也是"退出注册"**

### 20.1.4 级联约束的极限情况分析

```
场景：用户同时打开两个浏览器标签页

标签页 A：点击 "Face Detect OFF"
标签页 B：几乎同时点击 "Face Recognize ON"

时间线：
  t1: 标签页 A 的 HTTP 到达 → cmd_handler 执行 face_detect=0 → recognition_enabled=0
  t2: 标签页 B 的 HTTP 到达 → cmd_handler 执行 face_recognize=1 → detection_enabled=1
  （t1 和 t2 之间的时间差约 10-100ms）

最终状态：
  face_detect = 1
  face_recognize = 1
  结果："正确"——因为 B 的请求晚到达，B 的级联规则"开识别→自动开检测"覆盖了 A 的"关检测"。

但如果反过来：
  A: Face Recognize ON  → 到达
  B: Face Detect OFF    → 到达（晚）

最终状态：
  face_detect = 0
  face_recognize = 0（被规则 1 强制关了）
  结果：也"正确"——虽然 B 只关了检测，但级联规则保证了识别也关。
```

**关键洞察**：虽然两个 HTTP 请求之间存在"竞态窗口"，但级联规则保证了**最终一致性**——无论请求以什么顺序到达，结果状态总是逻辑自洽的（不会出现"识别开而检测关"）。

> **RTOS 知识点（对应 RTOS_Esp32/第三节《调度器工作原理与任务管理》+ 第六节《互斥锁与任务同步》）**：
>
> 三个全局变量之间存在**级联约束**——修改一个时需要同时修改另一个。每个 `int8_t` 的单次读写是原子的，但两次赋值之间可能被任务切换打断。`cmd_handler` 在 Core 1 上运行（与 `stream_handler` 同一个核），FreeRTOS 的抢占式调度可能在第一个赋值和第二个赋值之间切换到 `stream_handler`。
>
> 极限场景：`face_detect = 0` 刚刚执行完，还没执行 `recognition_enabled = 0`，此时 `stream_handler` 被调度到，读到 `detection_enabled=0` 而 `recognition_enabled=1`——进入了"识别开但检测关"的瞬时不一致状态。
>
> 但后果可忽略：这个不一致的窗口约 0.5 微秒（两次赋值的间隔），几乎不可能被 `stream_handler` 正好撞上。即使撞上了，`recognition_enabled=1` 时 `stream_handler` 会被 `fb->format != RGB565` 强制走路径 B，路径 B 中检测器也有——所以实际上不影响检测结果。这是**可接受的弱一致性**设计。

---

## 20.2 status_handler 新增的 JSON 字段（app_httpd.cpp:1007-1013）

`status_handler` 是摄像头的"仪表盘"——浏览器定期（约每 1-2 秒）轮询 `GET /status`，获取摄像头当前的所有设置和状态。返回值是一个 JSON 字符串。

### 20.2.1 新增代码

```cpp
// app_httpd.cpp:1007-1013
#if CONFIG_ESP_FACE_DETECT_ENABLED
    p += sprintf(p, ",\"face_detect\":%u", detection_enabled);
    //                    ↑ 逗号：因为追加在已有字段之后
#if CONFIG_ESP_FACE_RECOGNITION_ENABLED
    p += sprintf(p, ",\"face_enroll\":%u,", is_enrolling);
    //                    ↑ 中间字段，后面还有 → 需要逗号
    p += sprintf(p, "\"face_recognize\":%u", recognition_enabled);
    //               ↑ 最后一个字段 → 不需要结尾逗号
#endif
#endif
```

注意 JSON 格式的细节：
- `"face_detect"` 前面有逗号——它追加在 `led_intensity` 字段之后
- `"face_enroll"` 后面有逗号——后面还有 `face_recognize`
- `"face_recognize"` 后面无逗号——它是整个 JSON 的最后一个字段

### 20.2.2 完整的 JSON 响应

```json
{
  "xclk": 20,
  "pixformat": 3,
  "framesize": 6,
  "quality": 10,
  "brightness": 0,
  "contrast": 0,
  "saturation": 0,
  "sharpness": 0,
  "special_effect": 0,
  "wb_mode": 0,
  "awb": 1,
  "awb_gain": 1,
  "aec": 1,
  "aec2": 1,
  "ae_level": 0,
  "aec_value": 300,
  "agc": 1,
  "agc_gain": 0,
  "gainceiling": 0,
  "bpc": 1,
  "wpc": 1,
  "raw_gma": 1,
  "lenc": 1,
  "hmirror": 0,
  "dcw": 1,
  "colorbar": 0,
  "led_intensity": 0,
  "face_detect": 1,          ← 新增：检测开
  "face_enroll": 0,          ← 新增：注册关
  "face_recognize": 1        ← 新增：识别开
}
```

前面的 26 个字段是 CameraWebServer/ 原版就有的，后 3 个是 CameraWebServer-2/ 新增的。总字段数从 26 个变为 29 个（含 `led_intensity`）。

### 20.2.3 前端如何使用这些字段

Web 前端的 JavaScript 代码（在 `camera_index.h` 中）收到这个 JSON 后，根据字段值决定 UI 按钮的显示状态：

```
if (data.face_detect == 1) {
    // "Face Detection" 按钮高亮 → 显示为"已开启"
}
if (data.face_recognize == 1) {
    // "Face Recognition" 按钮高亮 → 显示为"已开启"
    // 同时显示 "Enroll" 按钮（只有识别开时才可见）
}
if (data.face_enroll == 1) {
    // "Enroll" 按钮显示为激活状态（按下/凹陷样式）
}
```

**轮询的频率**：前端通常每 1-2 秒发送一次 `GET /status`。这意味着用户点击按钮后，最多等 1-2 秒 UI 才会更新。这不是实时的，但足够快——对嵌入式设备来说，1-2 秒的 UI 刷新延迟完全在可接受范围内。

### 20.2.4 状态读取的一致性

`status_handler` 在构造 JSON 时会连续读取三个全局变量。这里有一个微妙的问题：

```
status_handler 中连续三次 sprintf：
  sprintf(p, "face_detect": %u, detection_enabled);       // 时刻 t1
  sprintf(p, "face_enroll": %u, is_enrolling);            // 时刻 t2
  sprintf(p, "face_recognize": %u, recognition_enabled);  // 时刻 t3

t1 和 t3 之间可能发生任务切换（约 0.1ms）。
如果在这 0.1ms 内 cmd_handler 修改了变量，返回的 JSON 可能出现微小的时序不一致。

但实际影响：三个 int8_t 变量各自独立，值域都是 0/1。
即使出现了瞬间不一致（如 t1=1, t3=0），前端也只是短暂显示一个"过渡状态"。
下一轮 poll（1-2 秒后）就会刷新到最新一致状态。

这种"最终一致性"在嵌入式 Web 控制层是可接受的——不需要事务级别的强一致性。
```

> **RTOS 知识点（对应 RTOS_Esp32/第六节《互斥锁与任务同步》）**：
> `status_handler` 和 `stream_handler` 同时读取这三个变量。`int8_t` 的天然原子性保证了单次读取不会读到"半个字节"。但两次读取之间的任务切换可能导致时序不一致——不过这仅影响显示，不影响系统运行。这也是**可接受的弱一致性**。

---

## 20.3 stream_handler 的计时日志系统（app_httpd.cpp:760-786）

这是 CameraWebServer-2/ 中为**性能分析**专门设计的日志系统。在第十八章我们已经见过四阶段计时的代码，这里从**系统性能分析**的角度重新审视这条日志。

### 20.3.1 日志生成代码

```cpp
// app_httpd.cpp:761-786

// 各阶段耗时计算（微秒 → 毫秒）
int64_t ready_time     = (fr_ready - fr_start) / 1000;
int64_t face_time      = (fr_face - fr_ready) / 1000;
int64_t recognize_time = (fr_recognize - fr_face) / 1000;
int64_t encode_time    = (fr_encode - fr_recognize) / 1000;
int64_t process_time   = (fr_encode - fr_start) / 1000;

// 帧间隔与滑动平均
int64_t frame_time = fr_end - last_frame;
frame_time /= 1000;
uint32_t avg_frame_time = ra_filter_run(&ra_filter, frame_time);

// 格式化输出
log_i("MJPG: %uB %ums (%.1ffps), AVG: %ums (%.1ffps)"
      ", %u+%u+%u+%u=%u %s%d",
      jpg_len, frame_time, 1000.0/frame_time,
      avg_frame_time, 1000.0/avg_frame_time,
      ready_time, face_time, recognize_time, encode_time,
      process_time,
      (detected) ? "DETECTED " : "", face_id);
```

### 20.3.2 日志解读

```
MJPG: 12345B 55ms (18.2fps), AVG: 52ms (19.2fps), 3+48+0+4=55 DETECTED 1
└──────┘ └─┘ └────┘           └──┘                | |  | |  |       | |
 JPEG大小 帧间隔 瞬时帧率      平均帧率             | |  | |  |       | 识别到ID=1
                                                    | |  | |  |      检测到人脸
                                                    | |  | |  =55ms
                                                    | |  | JPEG编码=4ms
                                                    | |  识别=0ms(没开识别)
                                                    | 人脸检测=48ms
                                                    准备耗时=3ms
```

**对照表**（当检测开启、无人脸时）：

```
检测中的"无人脸"帧 vs 检测中的"有人脸"帧：

有人脸（DETECTED）：
  MJPG: 15234B 55ms (18.2fps), AVG: 52ms, 3+48+0+4=55 DETECTED 1
  → JPEG 更大（含画框像素）、检测时间更长（MNP 找到了人脸）

无人脸（无 DETECTED）：
  MJPG: 8234B 53ms (18.9fps), AVG: 52ms, 3+46+0+4=53
  → JPEG 更小（无画框）、检测时间略短（MNP 候选框为空或快速丢弃）
  → 但帧率仍然 ~18fps（MSR 粗检仍在运行，不需要人脸也能消耗 46ms）
```

### 20.3.3 从日志中定位性能瓶颈

| 时间分量 | 典型值 | 占比 | 瓶颈判断 |
|---------|--------|------|---------|
| `ready_time` | 1-5ms | 5-10% | 路径A时≈0ms（零拷贝），路径B时≈3ms（fmt2rgb888）。>20ms 说明格式转换是瓶颈——切换摄像头为 RGB565 模式 |
| `face_time` | 40-50ms | 80-90% | **主要瓶颈**。MSR+MNP 两级推理。降低分辨率 → 减少像素数 → 推理加速 |
| `recognize_time` | 0ms(关) / 5-10ms(开) | 0-15% | 识别开启后增加约 5ms。S8 量化下开销可控 |
| `encode_time` | 3-5ms | 5-10% | JPEG 编码瓶颈极小，已接近硬件极限 |
| `process_time` | 45-60ms | 100% | 帧率 ≈ 1000/process_time |

### 20.3.4 帧率对比

```
原版 CameraWebServer（无检测）：
  MJPG: 8234B 8ms (125.0fps), AVG: 9ms (111.1fps)
  → 理论帧率极高（受限于摄像头采集 ≈ 25fps 实际）

CameraWebServer-2/（检测开启，有人脸）：
  MJPG: 15234B 55ms (18.2fps), AVG: 52ms (19.2fps), 3+48+0+4=55 DETECTED 1
  → 帧率下降到 ~18fps

帧率下降 ≈ 28%（从 25fps→18fps）
  48ms 检测 = 87% 的总处理时间
  检测是唯一的瓶颈——其他阶段（准备/编码/发送）加起来才 ~7ms

视频流畅度参考：
  20+ fps：流畅（人眼感知连续运动）
  15-20 fps：可接受（轻微卡顿，但可看）
  10-15 fps：卡顿（明显不流畅）
  <10 fps：不可用（幻灯片）

18 fps 在"可接受"的边界——这是嵌入式 AI 实时检测的典型代价。
```

> **RTOS 知识点（对应 RTOS_Esp32/第八节《FreeRTOS 软件定时器详解》）**：
> `esp_timer_get_time()` 是 ESP32 的微秒级高精度硬件定时器，基于 CPU 的 64 位硬件计数器（`CCOUNT` 寄存器），精度约 1 微秒，不受 FreeRTOS 任务切换影响。它的精度比 FreeRTOS 软件定时器（基于系统 tick，ESP32 默认 tick=1ms）高出 1000 倍。但需要注意：在中断上下文中调用 `esp_timer_get_time()` 是安全的（它只是读一个硬件寄存器），在高频调用时每次约 0.3 微秒的开销。

---

## 20.4 人脸检测对 RTOS 系统的整体性能影响

这是本章最重要的部分——把前面所有章节的知识串联起来，从**系统层面**理解 AI 功能引入后对 ESP32 双核 RTOS 的整体影响。

### 20.4.1 加入 AI 前后的系统负载全景对比

```
┌──────────────────────────────────────────────────────────────────┐
│ 加入人脸检测前（CameraWebServer/）                                │
├──────────────────────────────────────────────────────────────────┤
│ Core 0：WiFi 协议栈                                               │
│   ├── TCP/IP 栈（LWIP）                                          │
│   ├── WiFi 驱动（收发中断处理、DMA）                               │
│   └── 占用率：~30%（空闲 70%）                                     │
│                                                                   │
│ Core 1：用户任务                                                   │
│   ├── stream_handler：while(true) {                              │
│   │      抓帧(1ms) + JPEG编码(2ms) + HTTP发送(2ms) = 5ms/帧      │
│   │      理论帧率 200fps，实际 ~25fps（摄像头采集速率限制）        │
│   │   }                                                          │
│   ├── capture_handler（偶尔触发）：抓帧+编码+发送 ≈ 6ms           │
│   ├── status_handler（每 2s 触发）：构造 JSON ≈ 2ms              │
│   └── 占用率：~20%（空闲 80%）                                     │
│                                                                   │
│ PSRAM 占用（以 VGA 双缓冲为例）：                                  │
│   帧缓冲：640×480×2×2 = 1.2MB                                     │
│   WiFi 栈 + HTTP 缓冲：~0.5MB                                     │
│   总计：~1.7MB（8MB PSRAM 的 21%）                                │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│ 加入人脸检测后（CameraWebServer-2/）                              │
├──────────────────────────────────────────────────────────────────┤
│ Core 0：WiFi 协议栈                                               │
│   └── 占用率：~30%（WiFi 负载不变）                                 │
│                                                                   │
│ Core 1：用户任务                                                   │
│   ├── stream_handler：while(true) {                              │
│   │      抓帧(1ms) + 格式准备(3ms) + 检测MSR+MNP(48ms)           │
│   │      + 识别(0-10ms) + 画框(0.5ms) + 编码(4ms) + 发送(2ms)    │
│   │      = 55-65ms/帧 → ~16-18fps                                │
│   │   }                                                          │
│   ├── capture_handler（偶尔触发）：                                │
│   │      含检测+模型加载 ≈ 65-150ms                               │
│   ├── status_handler：新增 3 个 JSON 字段 → 多 0.1ms              │
│   └── 占用率：~80%（仅剩 20% 余量）                                │
│                                                                   │
│ PSRAM 占用（VGA 双缓冲为例）：                                     │
│   原版占用：~1.7MB                                                 │
│   MSR 模型权重：~100KB                                             │
│   MNP 模型权重：~50KB                                              │
│   识别模型权重（S8）：~112KB                                       │
│   out_buf 临时（路径B）：w×h×3 = 最大 ~480KB（动态）              │
│   总计：~2.4MB（8MB PSRAM 的 30%）                                │
└──────────────────────────────────────────────────────────────────┘
```

### 20.4.2 双核负载不均分析

```
Core 0 负载：WiFi 协议栈 ≈ 30% → 空闲 70%
Core 1 负载：stream_handler ≈ 80% → 仅剩 20% 余量

问题：Core 0 有 70% 空闲算力，但所有 AI 推理全压在 Core 1 上。

为什么会这样？

因为代码中 stream_handler 由 HTTP 服务器的任务驱动，
HTTP 服务器（esp_http_server）默认在 Core 1 的运行上下文中执行。

Core 1 跑 stream_handler → 每帧 55ms 全占满 → 没空干别的
Core 0 跑 WiFi → 只是偶尔收发数据 → 大部分时间空闲

这是 ESP32 双核系统中最典型的"负载不均"问题——
WiFi 协议栈绑定在 Core 0，用户任务运行在 Core 1，
而 Core 1 没有足够的计算余量来应对高负载的 AI 任务。
```

### 20.4.3 PSRAM 内存压力分析

```
不同分辨率下 PSRAM 占用的详细计算：

  UXGA (1600×1200) + 双缓冲：
    帧缓冲：1600×1200×2×2 = 7.68MB
    + AI 额外 ≈ 0.75MB = 8.43MB → 超过 8MB！→ 系统死机！

  SVGA (800×600) + 双缓冲：
    帧缓冲：800×600×2×2 = 1.92MB
    + AI 额外 ≈ 0.75MB = 2.67MB → 可接受（8MB 的 33%）

  VGA (640×480) + 双缓冲：
    帧缓冲：640×480×2×2 = 1.23MB
    + AI 额外 ≈ 0.75MB = 1.98MB → 充裕（8MB 的 25%）

  QVGA (320×240) + 双缓冲：
    帧缓冲：320×240×2×2 = 0.31MB
    + AI 额外 ≈ 0.75MB = 1.06MB → 非常充裕

结论：使用 AI 功能时，UXGA 分辨率是不可行的（PSRAM 不够）。
      推荐使用 VGA 或更低分辨率。
      代码中的默认配置（SVGA + 双缓冲）在 8MB PSRAM 下可行。
```

### 20.4.4 新引入的系统级问题总结

| 问题 | 严重程度 | 描述 | 根因 |
|------|---------|------|------|
| Core 1 过载 | **中** | stream_handler 占用从 20%→80%，剩余算力不足 | AI 推理全压在 Core 1 上 |
| PSRAM 紧张 | **高（当分辨率高时）** | UXGA+双缓冲+AI = 8.43MB > 8MB | 帧缓冲和模型权重争抢 PSRAM |
| 帧率下降 | **中** | 检测延迟 48ms → 帧率从 25fps→18fps | MSR+MNP 两级推理的计算开销 |
| 检测延迟抖动 | **中** | 候选框数量变化 → MNP 耗时不均（0-5 个框 → 0-30ms 波幅） | 画面中人脸数量不固定 |
| capture/stream 竞争 | **低** | 同时访问帧缓冲和全局开关变量 | 已有 int8_t 原子保护 + 帧缓冲信号量 |
| 堆碎片化 | **低** | 路径 B 的 out_buf malloc/free 循环 | 临时大块分配，连续操作时碎片化可控 |

---

## 20.5 优化建议与对应的 RTOS 知识

基于上文的分析，这里有三个实际的优化方向，每一个都对应着具体的 RTOS 知识。

### 20.5.1 优化方向 1：双核负载均衡

```
当前状态：
  Core 0：WiFi (30%) ── 大量空闲 ── 70% 浪费
  Core 1：stream_handler (80%) ── 接近满负荷

优化方案：将人脸检测迁移到 Core 0

  xTaskCreatePinnedToCore(
      face_detect_task,          // 检测任务函数
      "detect",                  // 任务名
      8192,                      // 栈深度（检测器需要大栈）
      &detect_queue,             // 参数：队列句柄
      1,                         // 优先级
      NULL,                      // 任务句柄
      0                          // ★ 固定在 Core 0
  );

  新架构：
  Core 0：WiFi (30%) + detect_task (需要 50ms) ≈ 80% ← 负载均衡了
  Core 1：stream_handler (抓帧+编码+发送) ≈ 5ms → 帧率恢复到 25fps

  数据流：
  Core 1 抓帧 → FreeRTOS 队列传递 → Core 0 检测 → 结果回传 → Core 1 画框+编码+发送

  代价：引入跨核通信 → 代码复杂度增加
        需要使用 FreeRTOS 队列在双核间安全传递数据
```

这是理论上最有效的优化——利用 Core 0 的 70% 空闲算力。但它需要对现有代码做**结构性改造**（拆出独立检测任务 + 跨核队列），属于"高级优化"。

> **RTOS 知识点（对应 RTOS_Esp32/第十二节《多核系统与任务固定》）**：
> `xTaskCreatePinnedToCore()` 的最后一个参数 `xCoreID` 决定任务运行在哪个核上。这是 ESP32 FreeRTOS 的 SMP（对称多处理）特性——在共享任务列表的两个核上，你可以把某个任务"钉"在指定核上。这种操作叫 **Task Pinning（任务固定）**，是解决"双核负载不均"问题的直接手段。

### 20.5.2 优化方向 2：帧缓冲池扩容

```
当前：camera_config.fb_count = 2（双缓冲）

  问题分析：
    帧缓冲池只有 2 个槽：
    - Core 1 抓了 1 帧 → 占 1 个槽
    - 检测需要 48ms → 这 48ms 内只释放 1 个槽给驱动
    - 摄像头每 40ms 产出 1 帧 → 在 48ms 内产出 1-2 帧
    - 如果只有 1 个空槽 → 第 2 帧无处存放 → 丢帧！

  优化：camera_config.fb_count = 3（三缓冲）

    3 个槽：
    - 槽 1：正在被检测使用
    - 槽 2：正在被编码使用
    - 槽 3：空闲等待新帧写入
    → 丢帧概率大幅降低

  代价：
    VGA 分辨率下，每个缓冲 ≈ 640×480×2 = 614KB
    增加 1 个缓冲 → 额外消耗 614KB PSRAM
    总 PSRAM 占用：原 1.98MB + 0.61MB = 2.59MB → 仍然充裕
```

这是一项低成本高收益的优化——只要 PSRAM 够，增加缓冲池大小是减少丢帧的最直接方法。

### 20.5.3 优化方向 3：自适应降级

```cpp
// 在 stream_handler 的 while(true) 循环中插入降级逻辑：

// 读取滑动平均帧间隔
uint32_t avg_frame_time = ra_filter_run(&ra_filter, frame_time);

if (avg_frame_time > 100) {
    // 平均帧率 < 10fps → 系统过载
    // 自动关闭检测（但保持用户的选择意愿）
    if (detection_enabled) {
        detection_enabled = 0;
        log_w("Frame rate too low (%ums avg), auto-disabling face detection",
              avg_frame_time);
    }
} else if (avg_frame_time < 50 && !detection_enabled) {
    // 平均帧率 > 20fps → 系统恢复
    // 如果之前是被自动关闭的（而非用户手动关的），自动恢复
    detection_enabled = 1;
    log_i("Frame rate recovered (%ums avg), re-enabling face detection",
          avg_frame_time);
}
```

这个机制体现了 RTOS 中**反压**（Back-Pressure）的思想：

```
正常状态：
  摄像头产出 → stream_handler 消费 + 检测 → 帧率 18fps
  ↓ 如果系统突然过载（温度升高等）
  帧率降到 8fps → avg_frame_time > 100ms
  ↓ 反压触发
  自动关闭检测 → 帧率恢复到 25fps
  ↓ 过载缓解
  avg_frame_time < 50ms → 自动恢复检测
  → 循环

反压 = 消费者告诉生产者"我处理不过来"
       → 生产者降低产出（关检测 → 帧率提升 → 消费恢复）
```

> **RTOS 知识点（对应 RTOS_Esp32/第三节《调度器工作原理与任务管理》）**：
> 自适应降级是 RTOS 系统稳定性的核心保障——当资源不足时，宁可降低服务质量（QoS），也不让系统崩溃。类似于 FreeRTOS 的看门狗（Watchdog）机制：当检测到任务长时间未响应时，触发复位而非继续死等。两者的共同理念是"退化而非崩溃"。

---

## 20.6 [实验] 通过串口日志验证性能数据

### 实验目的

亲手观察人脸检测对系统性能的影响，建立"代码→数据→直觉"的完整链路。

### 第 1 步：设置日志级别

在 Arduino IDE 中：
```
Tools → Core Debug Level → Info
```
或在 CameraWebServer.ino 中确认：
```cpp
#define ARDUHAL_LOG_LEVEL ARDUHAL_LOG_LEVEL_INFO
```

### 第 2 步：烧录并打开串口监视器

1. 编译烧录 CameraWebServer-2/
2. 打开串口监视器（115200 baud）
3. 观察初始输出（检测关闭状态）：

```
MJPG: 8234B 8ms (125.0fps), AVG: 9ms (111.1fps)
```

### 第 3 步：开启人脸检测

1. 浏览器访问 ESP32 IP
2. 点击 "Face Detect" → 观察串口日志变化：

```
MJPG: 8234B 54ms (18.5fps), AVG: 53ms (18.9fps)                ← 第一帧变慢（模型加载）
MJPG: 15234B 55ms (18.2fps), AVG: 52ms (19.2fps), 3+48+0+4=55  ← 有人脸检测
MJPG: 10234B 53ms (18.9fps), AVG: 52ms (19.2fps), 3+46+0+4=53  ← 无人脸帧
MJPG: 15234B 54ms (18.5fps), AVG: 52ms (19.2fps), 3+48+0+3=54  ← 又有人脸
```

注意观察：
- 帧率从 ~125fps（理论值）落到 ~18fps——下降约 85%
- `face_time`（46-48ms）占总处理时间的 ~87%
- 有人脸的帧 JPEG 更大（含画框像素）、检测时间略长

### 第 4 步：修改分辨率，观察检测时间变化

在 CameraWebServer.ino 中修改：
```cpp
config.frame_size = FRAMESIZE_QVGA;  // 320×240
```
重新编译烧录，观察日志：
```
MJPG: 4521B 28ms (35.7fps), AVG: 27ms (37.0fps), 2+22+0+3=27
```

检测时间从 48ms → 22ms（降低 54%），帧率从 18fps → 35fps。**像素数减半，检测时间也减半**——验证了"神经网络计算量与输入像素数成正比"的物理规律。

### 第 5 步：开启人脸识别，观察额外开销

在浏览器点击 "Face Recognize" → 观察日志变化：
```
MJPG: 15234B 62ms (16.1fps), AVG: 60ms (16.7fps), 3+48+5+4=60 DETECTED 3
                                                                   ↑
                                                              识别耗时 5ms
```

### 第 6 步：绘制"分辨率 → face_time"散点图

在纸上画出：

| 分辨率 | 像素数 | face_time(ms) | fps |
|--------|--------|--------------|-----|
| QQVGA 160×120 | 19200 | ~8 | ~60 |
| QVGA 320×240 | 76800 | ~22 | ~35 |
| VGA 640×480 | 307200 | ~48 | ~18 |

你会发现一条近似线性的关系——像素数翻 4 倍，检测时间也翻约 4 倍。

---

## 20.7 第五阶段总结：CameraWebServer-2/ 全景回顾

经过第五阶段（第十六章→第二十章）的学习，你现在应该能够从系统层面理解 CameraWebServer-2/ 的设计。

### 20.7.1 第五阶段知识地图

```
第十六章（对比总览）：
  CameraWebServer/ vs CameraWebServer-2/ 的全局差异
  新增 546 行代码 = 8 个逻辑块
  PSRAM 三级开关：BOARD_HAS_PSRAM → S3 判别 → 检测/识别

第十七章（基础设施）：
  块 1 编译开关：TWO_STAGE/QUANT_TYPE/颜色常量
  块 2 状态变量：detection_enabled/recognition_enabled/is_enrolling
  块 3 工具函数：draw_face_boxes()/rgb_printf()/run_face_recognition()
  关键设计：int8_t 原子性、RGB565 位转换、栈→堆双路分配

第十八章（核心集成）：
  capture_handler：短任务模式（用完即弃）
  stream_handler：长任务模式（一次加载反复使用）
  路径A（RGB565零拷贝）/ 路径B（RGB888万能转换）
  四阶段精确计时（ready/face/recognize/encode）

第十九章（识别系统）：
  Tensor 共享内存 + set_auto_free(false) 资源所有权
  landmarks 关键点对齐（仿射变换）
  Flash "fr" 独立分区持久化
  S8 vs S16 量化——稳定性是底线

第二十章（Web 控制 + 系统集成）：
  cmd_handler 级联状态机
  status_handler JSON 状态上报
  系统性能分析：双核负载不均/PSRAM 内存压力/帧率影响
  优化建议：双核均衡/帧缓冲扩容/自适应降级
```

### 20.7.2 第五阶段掌握情况自检

确认你能回答以下问题：

1. 画出 CameraWebServer-2/ 的完整数据流图：采集→检测→画框→编码→发送
2. 画出系统架构图：Core0/Core1 任务分配 + PSRAM 内存占用分布
3. 解释 capture_handler 和 stream_handler 为什么使用不同的检测器生命周期策略
4. 读懂四阶段计时日志，定位性能瓶颈
5. 解释 S8 vs S16 选择的权衡——为什么默认是 S8
6. 说出加入 AI 后双核负载、PSRAM 内存、帧率的具体变化数值

---

## 20.8 RTOS 知识点汇总

本章覆盖了 CameraWebServer-2/ 的控制层和系统集成分析：

| 代码位置 | 代码逻辑 | RTOS 概念 | 对应的 RTOS_Esp32 教程 | 为什么重要 |
|---------|---------|----------|---------------------|----------|
| `app:900-921` | `face_detect/recog/enroll` 级联控制 | **级联状态机**——变量间存在依赖关系，修改一个触发另一个 | 第三节《调度器工作原理》 | 类似 RTOS 中任务优先级的继承——改变一个影响另一个 |
| `app:1007-1013` | status_handler JSON 状态上报 | **任务间状态共享**——多个 handler 读同一组全局变量 | 第六节《互斥锁与任务同步》 | int8_t 原子性 + 可接受的弱一致性 |
| `app:760-786` | 四阶段计时日志 | **软件性能分析**——精确计时定位瓶颈 | 第八节《FreeRTOS 软件定时器详解》 | 嵌入式环境无 profiler，手插计时是唯一方法 |
| 20.4 | 帧率从 25fps→18fps（-28%） | **实时性下降**——AI 计算负载对时间约束的影响 | 第三节 + 第十二节 | 帧率下降不是调度器延迟，是算法耗时的物理限制 |
| 20.4 | PSRAM 额外占用 0.75MB | **内存压力分析**——多项功能叠加的资源边界 | 第四节《FreeRTOS 内存管理》 | 嵌入式无虚拟内存，超了就是超了 |
| 20.5.1 | Core0(30%) vs Core1(80%) | **多核负载均衡**——Task Pinning 让空闲核心分摊计算 | 第十二节《多核系统与任务固定》 | ESP32-SMP 的核心优势：可以手动分配任务到指定核心 |
| 20.5.3 | `avg_frame_time > 100` 自动关检测 | **反压/降级**——过载时降低 QoS 而非崩溃 | 第三节 | RTOS 稳定性保障的最后一环：退化而非死亡 |

---

## 进入下一阶段之前，确认你理解以下问题：

1. cmd_handler 的三个 AI 命令之间存在什么级联关系？如果用户关了检测，识别会自动关吗？反之呢？
2. status_handler 返回的 JSON 中包含哪些 AI 相关字段？前端如何利用这些字段更新 UI？
3. 四阶段计时日志中，`face_time` 通常占 `process_time` 的多少百分比？这个数字告诉你什么？
4. 加入 AI 后，Core 0 和 Core 1 的负载分别是多少？为什么会出现负载不均？
5. 为什么 UXGA 分辨率 + 双缓冲 + 全 AI 功能在 8MB PSRAM 上不可行？至少需要多少 PSRAM？

---

*第六阶段预告：我们将进入 ESP32 DW3000 UWB 定位系统——这是一个全新的技术领域。如果说第五阶段是人脸检测（"看见"），第六阶段就是超宽带定位（"知道在哪"）。你将学习 UWB 的飞行时间（ToF）测距原理、双边双向测距（DS-TWR）的精确算法、以及如何用 RTOS 任务管理 UWB 的实时测距数据流。*
