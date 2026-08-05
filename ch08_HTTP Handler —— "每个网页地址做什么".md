# 第八章：HTTP Handler —— "每个网页地址做什么"

> **本章涵盖的代码**：app_httpd.cpp 第 103-206 行（bmp_handler / capture_handler）、第 208-298 行（stream_handler）、第 300-319 行（parse_get）、第 321-411 行（cmd_handler）、第 417-490 行（status_handler）、第 492-517 行（xclk_handler）、第 519-549 行（reg_handler）、第 551-579 行（greg_handler）、第 589-615 行（pll_handler）、第 617-650 行（win_handler）、第 652-668 行（index_handler）
> **配套 RTOS 知识点**：第一节第一节《操作系统的抽象化》、第二节第二节《vTaskDelay 与 delay 的本质区别》、第二节第二节《任务函数必须 while(1)》、第三节《调度器工作原理》、第四节第一节《静态局部变量 static》、第四节第三节《堆（Heap）—— malloc/free》、第七节《生产者-消费者模型》、第八节《软件定时器》、第九节《中断服务程序与临界区保护》、第十二节《多核系统》
> **学习目标**：理解 app_httpd.cpp 中全部 12 个 HTTP Handler 函数的代码逻辑、设计意图，以及每个 Handler 背后运用的 RTOS 核心概念。学完本章后，你能说出"浏览器输入 `http://ESP32_IP/control?var=framesize&val=10` 后，ESP32 内部究竟发生了什么"。

---

## 第一部分：第一性原理分析——"Handler 层"要解决什么问题？

### 1.1 从"为什么"开始——浏览器和 ESP32 之间到底发生了什么？

```
根本问题 1：为什么需要这么多个 Handler 函数？（12 个！）
         → 因为浏览器的每一个"请求"都需要一个对应的"处理器"。
           你在浏览器输入 http://192.168.1.100/capture 和 http://192.168.1.100/stream，
           虽然 IP 地址一样，但 /capture 和 /stream 是不同的"URL 路径"。
           HTTP 服务器看到不同的路径，需要调用不同的 Handler 函数去处理。
         → 这就是"路由"（Routing）的概念：一条路径对应一个处理函数。
         → 就像餐厅的菜单：你点"红烧肉"和"清蒸鱼"，后厨启动不同的烹饪流程。

根本问题 2：这些 Handler 函数在什么时候被执行？谁调用了它们？
         → 答案是：HTTP 服务器库（esp_http_server）内部创建了 FreeRTOS 任务。
           当浏览器发送 HTTP 请求时，底层 TCP/IP 协议栈接收到数据，
           FreeRTOS 的调度器唤醒 HTTP 任务，HTTP 任务解析 URL 路径，
           然后调用对应的 Handler 函数。
         → 所以 Handler 函数 = "被 HTTP 任务调用的回调函数"。
         → 它们运行在 HTTP 任务的上下文（堆栈）中。

根本问题 3：为什么 capture_handler 中用的是 vTaskDelay 而不是 delay？
         → 这是全代码中最明显的 FreeRTOS API 调用！
         → capture_handler 被 HTTP 任务调用，HTTP 任务只是众多 FreeRTOS 任务之一。
           如果在这里用 delay(150)，HTTP 任务会"傻等"150ms，占着 CPU 不放。
           但用 vTaskDelay(150 / portTICK_PERIOD_MS)，HTTP 任务会"睡着"，
           调度器可以把 CPU 分配给其他任务（如 WiFi 维护任务、视频流任务）。
         → 这就是 RTOS 并发能力的实际体现：一段 150ms 的延时，不让整个系统停摆。

根本问题 4：stream_handler 中的 while(true) 循环为什么不叫"任务"？
         → 因为它就在一个任务中运行！HTTP 服务器库在调用 stream_handler 时，
           stream_handler 内部的 while(true) 就在调用它的 HTTP 任务的栈上运行。
           stream_handler 没有通过 xTaskCreate 创建——它是被调用的函数。
         → 但这不影响"while(true) + 阻塞操作"的模式和 FreeRTOS 任务是同构的。
         → 从调度器的角度看：有一个任务在运行 while(true) 循环，
           每次 httpd_resp_send_chunk 调用后，调度器可以让出 CPU 给其他任务。
         → 这是一个"事实上的任务"，只是没有显式的 xTaskCreate。
```

### 1.2 读者隐性需求分析

| 显性需求 | 隐性需求 |
|---------|---------|
| 理解每个 Handler 的代码逻辑 | 建立"Handler = URL 端点 = 独立功能入口"的架构思维。当你看到一个新的嵌入式 HTTP 项目，能立即识别出"需要哪些 URL 端点、每个端点做什么" |
| 知道 vTaskDelay 和 delay 的区别 | 养成"永远在 RTOS 中写 vTaskDelay 而非 delay"的肌肉记忆。这是一个 RTOS 程序员的"条件反射"——看到 delay 就要改成 vTaskDelay |
| 理解 MJPEG 流媒体协议 | 掌握"在一个 HTTP 连接中持续发送数据"的流式传输模式。这不仅是摄像头视频流的基础，也是 WebSocket、Server-Sent Events 的基础 |
| 知道 cmd_handler 可以控制 20+ 个参数 | 理解"网页按钮 → URL 参数 → 传感器 API 调用 → 硬件寄存器写入"的四层抽象链——这是所有嵌入式 Web 控制面板的通用设计模式 |
| 看懂 stream_handler 的 while(true) | 能够从"while(true) + 阻塞操作"一眼判断出"这是一个隐式的 RTOS 任务"。未来学习 xTaskCreate 时，能立刻建立映射 |

### 1.3 12 个 Handler 函数全景

```
┌─────────────────────────────────────────────────────────────────────┐
│            app_httpd.cpp 中 12 个 Handler 函数全景（第 103-668 行）    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  用户常用（5 个）：                                          │   │
│  │  ├── index_handler    /          → 返回摄像头控制网页        │   │
│  │  ├── status_handler   /status    → 返回传感器状态的 JSON    │   │
│  │  ├── cmd_handler      /control   → 设置摄像头参数（20+ 个） │   │
│  │  ├── capture_handler  /capture   → 拍摄一张 JPEG 照片       │   │
│  │  └── stream_handler   /stream    → 开启 MJPEG 实时视频流    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  BONUS：备用格式（1 个）：                                    │   │
│  │  └── bmp_handler      /bmp       → 拍摄一张 BMP 格式照片    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  底层调试（6 个）：                                          │   │
│  │  ├── xclk_handler     /xclk      → 设置/读取摄像头主时钟    │   │
│  │  ├── reg_handler      /reg       → 直接写入传感器寄存器     │   │
│  │  ├── greg_handler     /greg      → 直接读取传感器寄存器     │   │
│  │  ├── pll_handler      /pll       → 配置传感器锁相环（8 参） │   │
│  │  └── win_handler      /resolution→ 配置传感器窗口（11 参数）│   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.4 生命周期认知：Handler 函数的"出生"和"死亡"

```
每个 Handler 函数被调用的完整生命周期：

1. 浏览器发送 HTTP 请求（GET /capture HTTP/1.1）
                  ↓
2. WiFi 协议栈接收 TCP 数据包（FreeRTOS WiFi 任务在 Core 0 上运行）
                  ↓
3. HTTP 服务器库接收完整请求（HTTP 任务在 Core 1 上运行）
                  ↓
4. HTTP 服务器解析 URL 路径 → 匹配 /capture → 找到 capture_handler
                  ↓
5. HTTP 任务调用 capture_handler(req)
   req 是一个 httpd_req_t 指针，包含请求的所有信息
                  ↓
6. capture_handler 执行业务逻辑：
   - 开 LED → vTaskDelay(150ms) → 抓帧 → 关 LED → 发送 HTTP 响应
                  ↓
7. capture_handler 返回 ESP_OK 或 ESP_FAIL
                  ↓
8. HTTP 服务器库发送响应，清理连接
                  ↓
9. HTTP 任务回到监听状态，等待下一个请求

关键理解：
- Handler 函数不是常驻的——每次请求来，调用一次，执行完就返回
- 唯一的例外是 stream_handler：它的 while(true) 让函数"不返回"，持续发送帧
- Handler 函数的每次调用都在 HTTP 任务的栈上执行
```

---

## 第二部分：Handler 函数的标准模式（8.1）

### 2.1 所有 Handler 的统一签名

```cpp
static esp_err_t xxx_handler(httpd_req_t *req);
```

**逐词解析**：

```
static：
- 含义：这个函数只在当前文件（app_httpd.cpp）内部可见
- 为什么：Handler 是内部实现细节，外部不需要调用它们
- 好处：避免命名冲突 + 编译器可能做内联优化

esp_err_t：
- 含义：ESP32 的错误码类型
- 取值：ESP_OK（成功）或 ESP_FAIL（失败）
- 为什么：HTTP 服务器库需要知道 Handler 是否成功执行

xxx_handler：
- 命名规范：{功能}_handler
- 例如：capture_handler、stream_handler、cmd_handler

httpd_req_t *req：
- 含义：指向 HTTP 请求结构体的指针
- 这个结构体包含了请求的全部信息：
  - 请求方法（GET/POST）
  - URL 路径
  - 查询参数（?var=framesize&val=10）
  - 请求头
  - 客户端信息
- 同时也用于发送响应：
  - httpd_resp_send(req, ...) —— 通过 req 发送响应
```

### 2.2 Handler 的三种标准操作模式

```
模式 1：一读一发（占大多数）
  ├── 解析请求参数（如 parse_get）
  ├── 执行业务逻辑（如改传感器参数）
  ├── 发送响应（如 200 OK 或 500 错误）
  └── 返回 ESP_OK / ESP_FAIL

  示例：cmd_handler、xclk_handler、reg_handler、pll_handler、win_handler
        index_handler、status_handler、bmp_handler、capture_handler

模式 2：持续发送（唯一一个）
  ├── 设置 HTTP 响应头（multipart/x-mixed-replace）
  ├── while(true) 循环：
  │   ├── 抓帧
  │   ├── httpd_resp_send_chunk（分块发送）
  │   └── 检测连接是否断开
  ├── 清理资源
  └── 返回 ESP_OK / ESP_FAIL

  示例：stream_handler

模式 3：仅读（只查看，不修改）
  ├── 解析请求参数
  ├── 读取传感器状态
  ├── 返回读取结果
  └── 返回 ESP_OK / ESP_FAIL

  示例：greg_handler、status_handler
```

### 2.3 HTTP 响应发送的三种方式

```cpp
// 方式 1：一次性发送完整数据（最常用）
httpd_resp_send(req, data, data_len);
// 用途：发送 HTML 页面、JSON 字符串、JPEG 图片
// 示例：index_handler、status_handler、capture_handler

// 方式 2：分块发送（用于大数据或流式数据）
httpd_resp_send_chunk(req, chunk_data, chunk_len);
httpd_resp_send_chunk(req, NULL, 0);  // 最后一块（终止信号）
// 用途：发送 MJPEG 流、JPEG 实时转码
// 示例：stream_handler、capture_handler（非 JPEG 格式时）

// 方式 3：发送 500 内部错误
httpd_resp_send_500(req);
// 用途：所有 Handler 在出错时使用
// 等价于发送 HTTP 500 Internal Server Error
```

---

## 第三部分：用户常用 Handler（5 个）逐函数详解

---

### 3.1 index_handler —— 首页（/）

> **代码位置**：app_httpd.cpp:652-668
> **RTOS 知识点**：第一节第一节《操作系统的抽象化》—— 不同摄像头，统一接口
> **URL 路径**：`/`（即 `http://ESP32_IP/`）

#### 3.1.1 完整代码

```cpp
static esp_err_t index_handler(httpd_req_t *req) {
    httpd_resp_set_type(req, "text/html");
    httpd_resp_set_hdr(req, "Content-Encoding", "gzip");
    sensor_t *s = esp_camera_sensor_get();
    if (s != NULL) {
        if (s->id.PID == OV3660_PID)
            return httpd_resp_send(req, (const char *)index_ov3660_html_gz,
                                   index_ov3660_html_gz_len);
        else if (s->id.PID == OV5640_PID)
            return httpd_resp_send(req, (const char *)index_ov5640_html_gz,
                                   index_ov5640_html_gz_len);
        else
            return httpd_resp_send(req, (const char *)index_ov2640_html_gz,
                                   index_ov2640_html_gz_len);
    } else {
        log_e("Camera sensor not found");
        return httpd_resp_send_500(req);
    }
}
```

#### 3.1.2 逐行详解

**第 1-2 行：设置 HTTP 响应类型和编码**

```cpp
httpd_resp_set_type(req, "text/html");
httpd_resp_set_hdr(req, "Content-Encoding", "gzip");
```

```
httpd_resp_set_type(req, "text/html")：
- 告诉浏览器："我返回的是 HTML 网页"
- 浏览器收到后会用 HTML 解析器渲染，而不是当作纯文本显示

httpd_resp_set_hdr(req, "Content-Encoding", "gzip")：
- 告诉浏览器："这个 HTML 被 gzip 压缩了"
- 浏览器会自动解压 gzip 数据，然后渲染 HTML
- 为什么压缩？HTML 网页数据大约 100KB+，
  嵌入固件会占用大量 FLASH 空间。用 gzip 压缩后可以缩小到约 30KB
- 这些 HTML 数据以 C 数组形式定义在 camera_index.h 中，
  编译时被链接到固件的 .rodata（只读数据段）

为什么压缩后的数据还能直接用 httpd_resp_send 发送？
- 因为浏览器支持"透明解压"：收到 gzip 数据后自动解压
- 这是 HTTP 协议的通用机制，不是 ESP32 特有的
```

**第 3-12 行：根据传感器型号选择不同的 HTML 页面**

```cpp
sensor_t *s = esp_camera_sensor_get();
if (s != NULL) {
    if (s->id.PID == OV3660_PID)
        return httpd_resp_send(req, (const char *)index_ov3660_html_gz, ...);
    else if (s->id.PID == OV5640_PID)
        return httpd_resp_send(req, (const char *)index_ov5640_html_gz, ...);
    else
        return httpd_resp_send(req, (const char *)index_ov2640_html_gz, ...);
}
```

```
esp_camera_sensor_get()：
- 获取当前摄像头传感器对象的指针
- 这是一个全局句柄，在 setup() 中的 esp_camera_init() 后初始化

s->id.PID：
- PID = Product ID（产品 ID）
- 不同传感器有不同的 PID：
  - OV3660_PID：OmniVision OV3660 传感器
  - OV5640_PID：OmniVision OV5640 传感器（500 万像素）
  - OV2640_PID：OmniVision OV2640 传感器（200 万像素，默认）

为什么不同传感器需要不同的 HTML 页面？
- 不同传感器的可控参数不同（如 OV3660 支持更多特殊效果）
- 网页上的控制面板需要匹配传感器的能力
- 如果给 OV2640 显示 OV5640 的控制项，某些设置会无效甚至导致错误

为什么 s 可能为 NULL？
- 如果 esp_camera_init() 失败，传感器对象不存在
- 这是防御性编程：永远检查指针是否为 NULL 再使用
```

**RTOS 知识点对应**：第一节第一节《操作系统的抽象化》

```
这段代码体现的 RTOS 知识：

操作系统的"抽象化"职责：
  不同摄像头传感器的硬件完全不同（寄存器地址、时序参数、功能集都不同），
  但 esp_camera_sensor_get() 返回一个统一的 sensor_t 指针。
  通过 s->id.PID 识别型号后，上层代码用统一的 index_handler 处理。

  这就是"抽象"的力量：
  ┌──────────────────────────────────────────────────────────┐
  │  浏览器：    访问同一个 / 路径                           │
  │      ↓                                                   │
  │  index_handler：根据 PID 选择对应的 HTML                 │
  │      ↓                                                   │
  │  底层驱动：   OV2640 / OV3660 / OV5640 各自不同的驱动    │
  └──────────────────────────────────────────────────────────┘

  类比：你在电脑上插一个 U 盘，不管是金士顿还是闪迪的，
  Windows 都用同一个"U 盘驱动"图标显示。
  操作系统帮你"抽象"掉了品牌差异。
```

#### 3.1.3 数据流图

```
浏览器访问 http://192.168.1.100/
        │
        ▼
HTTP 服务器（FreeRTOS 任务 on Core 1）
        │ 解析 URL 路径：/
        ▼
index_handler(req)
        │
        ├── httpd_resp_set_type("text/html")
        ├── httpd_resp_set_hdr("Content-Encoding", "gzip")
        ├── esp_camera_sensor_get() → 获取 s
        ├── 判断 s->id.PID：
        │   ├── OV3660 → 发送 index_ov3660_html_gz
        │   ├── OV5640 → 发送 index_ov5640_html_gz
        │   └── 其他   → 发送 index_ov2640_html_gz
        └── NULL → httpd_resp_send_500(req)
        │
        ▼
浏览器收到 gzip 压缩的 HTML → 自动解压 → 渲染摄像头控制面板
```

---

### 3.2 status_handler —— 传感器状态 JSON（/status）

> **代码位置**：app_httpd.cpp:417-490
> **RTOS 知识点**：第四节第一节《静态局部变量 static》
> **URL 路径**：`/status`（即 `http://ESP32_IP/status`）

#### 3.2.1 完整代码（精简版）

```cpp
static esp_err_t status_handler(httpd_req_t *req) {
    static char json_response[1024];

    sensor_t *s = esp_camera_sensor_get();
    char *p = json_response;
    *p++ = '{';

    // 根据传感器型号读取不同的寄存器区域
    if (s->id.PID == OV5640_PID || s->id.PID == OV3660_PID) {
        // ... 读取大量传感器寄存器 ...
    } else if (s->id.PID == OV2640_PID) {
        // ... 读取 OV2640 特有的寄存器 ...
    }

    // 拼接通用状态字段（约 25 个）
    p += sprintf(p, "\"xclk\":%u,", s->xclk_freq_hz / 1000000);
    p += sprintf(p, "\"pixformat\":%u,", s->pixformat);
    p += sprintf(p, "\"framesize\":%u,", s->status.framesize);
    p += sprintf(p, "\"quality\":%u,", s->status.quality);
    p += sprintf(p, "\"brightness\":%d,", s->status.brightness);
    // ... 还有 20+ 个字段 ...
    p += sprintf(p, "\"colorbar\":%u", s->status.colorbar);
    p += sprintf(p, ",\"led_intensity\":%u", led_duty);

    *p++ = '}';
    *p++ = 0;
    httpd_resp_set_type(req, "application/json");
    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "*");
    return httpd_resp_send(req, json_response, strlen(json_response));
}
```

#### 3.2.2 核心知识点：`static char json_response[1024]`

```
这是全代码中最重要的 C 语言语法点之一！

static char json_response[1024]：
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
在函数内使用 static 修饰局部变量：

1. 没有 static：
   char json_response[1024];
   → 每次调用 status_handler 都重新分配 1024 字节
   → 在函数的栈（Stack）上分配
   → 函数返回后，内存被释放
   → 如果被多次调用，每次 1024 字节的栈操作，可能栈溢出

2. 有 static：
   static char json_response[1024];
   → 只在第一次调用时分配 1024 字节
   → 在静态存储区（Static Memory）分配，不在栈上
   → 函数返回后，内存保留
   → 后续调用时，直接使用同一个缓冲区，不重新分配

为什么这里必须用 static？
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
原因 1：节省栈空间
  - status_handler 运行在 HTTP 任务的栈上
  - HTTP 任务的栈大小有限（通常 4KB-8KB）
  - 如果不用 static，1024 字节直接压在栈上，留给其他调用的空间就少了
  - 用 static 后，这 1024 字节放在静态存储区，不占栈

原因 2：节省时间
  - 不用 static：每次调用都要在栈上开辟 1024 字节（清零），耗时
  - 用 static：只在第一次分配，后续直接使用

原因 3：避免碎片化
  - 如果多次请求 /status，每次重新分配栈空间可能导致内存碎片

静态局部变量的"记忆力"：
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
static 局部变量在多次函数调用之间保持值不变，这就是它的"记忆力"。

但这里不需要"记忆力"——每次调用都会完全覆盖 json_response 的内容。
我们只是利用 static 的"只分配一次"特性来节省栈空间。
```

**RTOS 知识点对应**：第四节第一节《静态局部变量》

```
FreeRTOS 内存教程中的对应内容：

全局变量 vs static 局部变量的存储位置：
┌─────────────────────────────────────────────────────┐
│  静态存储区（Static Memory / .bss / .data 段）      │
│  ├── 全局变量：如 led_duty、isStreaming             │
│  ├── 静态全局变量：如 ra_filter                     │
│  └── 静态局部变量：如 json_response（这里！）       │
│                                                     │
│  共同特点：                                         │
│  - 生命周期 = 整个程序运行期                         │
│  - 不受函数调用的"进入/退出"影响                     │
│  - 编译器自动初始化为 0（全局/静态变量）             │
└─────────────────────────────────────────────────────┘
```

#### 3.2.3 指针拼接 JSON 的原理

```cpp
char *p = json_response;  // p 指向缓冲区的开头
*p++ = '{';               // 写入 '{'，然后 p 向前移动 1 字节

// 现在 p 指向 json_response[1]
// 假设 json_response 现在的内容是: "{"

p += sprintf(p, "\"xclk\":%u,", s->xclk_freq_hz / 1000000);
// sprintf 在 p 的位置写入 "\"xclk\":20,"（假设 XCLK 是 20MHz）
// sprintf 的返回值 = 写入的字符数 = 11
// 所以 p += 11，p 指向下一段的起始位置

// 现在 json_response 的内容是: "{\"xclk\":20,"

p += sprintf(p, "\"pixformat\":%u,", s->pixformat);
// 继续拼接："\"pixformat\":4,"

// ... 重复 25 次，直到 ...

// 最后一段不加逗号：
p += sprintf(p, "\"colorbar\":%u", s->status.colorbar);

// 现在 json_response 内容是: "{\"xclk\":20,\"pixformat\":4,...,\"colorbar\":0"

*p++ = '}';  // 闭合 JSON 对象
*p++ = 0;    // C 字符串终止符 '\0'

// 最终 json_response 完整内容类似：
// {"xclk":20,"pixformat":4,"framesize":10,"quality":12,"brightness":0,-8\ 08\"sharpness\":0,...,\"colorbar\":0,"led_intensity":0}
```

#### 3.2.4 为什么 print_reg 封装成一个单独的函数？

```cpp
static int print_reg(char *p, sensor_t *s, uint16_t reg, uint32_t mask) {
    return sprintf(p, "\"0x%x\":%u,", reg, s->get_reg(s, reg, mask));
}

// 使用：
p += print_reg(p, s, 0x3400, 0xFFF);  // 读取 0x3400 寄存器，12 位
```

```
封装 print_reg 的好处：
1. 每次调用只需一行代码，不需要重复写 sprintf 格式
2. sprintf 的返回值直接用于指针移动（p +=）
3. 如果格式需要改变（如从十进制改为十六进制），只需改一处
4. mask 参数支持只读取寄存器的指定位：
   - 0xFFF = 12 位
   - 0xFF = 8 位
   - 0xFFFF = 16 位

这是"SRP（Single Responsibility Principle，单一职责原则）"的体现：
每个函数只做一件事——print_reg 只负责"格式化一个寄存器的值"。
```

---

### 3.3 cmd_handler —— 摄像头参数控制（/control?var=X&val=Y）

> **代码位置**：app_httpd.cpp:321-411
> **RTOS 知识点**：第一节第一节《操作系统的抽象化》—— 网页按钮到传感器寄存器的抽象链
> **URL 路径**：`/control?var=framesize&val=10`

#### 3.3.1 完整代码结构

```cpp
static esp_err_t cmd_handler(httpd_req_t *req) {
    char *buf = NULL;
    char variable[32];
    char value[32];

    // 第 1 步：解析 URL 参数
    if (parse_get(req, &buf) != ESP_OK) return ESP_FAIL;
    if (httpd_query_key_value(buf, "var", variable, sizeof(variable)) != ESP_OK
        || httpd_query_key_value(buf, "val", value, sizeof(value)) != ESP_OK) {
        free(buf);
        httpd_resp_send_404(req);
        return ESP_FAIL;
    }
    free(buf);

    // 第 2 步：提取参数
    int val = atoi(value);
    sensor_t *s = esp_camera_sensor_get();
    int res = 0;

    // 第 3 步：命令分发（20+ 个 if-else 分支）
    if (!strcmp(variable, "framesize"))     res = s->set_framesize(s, (framesize_t)val);
    else if (!strcmp(variable, "quality"))  res = s->set_quality(s, val);
    else if (!strcmp(variable, "contrast")) res = s->set_contrast(s, val);
    // ... 中间省略 18 个 else-if 分支 ...
    else if (!strcmp(variable, "led_intensity")) {
        led_duty = val;
        if (isStreaming) enable_led(true);
    }
    else {
        log_i("Unknown command: %s", variable);
        res = -1;
    }

    // 第 4 步：返回结果
    if (res < 0) return httpd_resp_send_500(req);
    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "*");
    return httpd_resp_send(req, NULL, 0);
}
```

#### 3.3.2 第一步：URL 参数解析

```cpp
// 浏览器请求：http://192.168.1.100/control?var=framesize&val=10

// parse_get(req, &buf) 提取整个 query string：
// buf = "var=framesize&val=10"
parse_get(req, &buf);  // 这个 parse_get 在第七章已详细讲解

// httpd_query_key_value 从 "var=framesize&val=10" 中提取：
httpd_query_key_value(buf, "var", variable, sizeof(variable));
// → variable = "framesize"
httpd_query_key_value(buf, "val", value, sizeof(value));
// → value = "10"

// atoi("10") → 10（ASCII to Integer）
int val = atoi(value);
```

#### 3.3.3 第二步：命令分发机制

```cpp
if (!strcmp(variable, "framesize")) {
    if (s->pixformat == PIXFORMAT_JPEG)
        res = s->set_framesize(s, (framesize_t)val);
}
```

```
strcmp(a, b) 返回值：
- 0：a 和 b 相同（精确匹配）
- 正数/负数：不同

!strcmp(variable, "framesize")：
- 等价于：strcmp 返回 0 → !0 → true → 进入分支
- 等价于：variable 和 "framesize" 相等

为什么 framesize 分支有 PIXFORMAT_JPEG 检查？
- set_framesize 只在 JPEG 模式下生效
- 如果当前是 RGB/BMP 模式，设置 framesize 会被忽略
- 这是一个"模式门控"（Mode Gate）——类比某些功能只在特定模式下可用

s->set_framesize(s, (framesize_t)val)：
- val 是 int，被强制转换为 framesize_t 枚举类型
- framesize_t 取值：FRAMESIZE_QVGA(4)、FRAMESIZE_SVGA(8)、FRAMESIZE_UXGA(10) 等
- 这个调用通过 I2C/SCCB 协议向摄像头传感器写入对应寄存器
```

#### 3.3.4 完整的 20+ 个可控参数

```cpp
// ┌──────────────┬──────────────────────┬────────────────────────────┐
// │  参数名      │  功能                 │  调用的传感器 API          │
// ├──────────────┼──────────────────────┼────────────────────────────┤
// │  framesize   │  图像分辨率           │  s->set_framesize()        │
// │  quality     │  JPEG 质量（0-63）    │  s->set_quality()          │
// │  contrast    │  对比度（-2 ~ 2）     │  s->set_contrast()         │
// │  brightness  │  亮度（-2 ~ 2）       │  s->set_brightness()       │
// │  saturation  │  饱和度（-2 ~ 2）     │  s->set_saturation()       │
// │  gainceiling │  增益上限             │  s->set_gainceiling()      │
// │  colorbar    │  彩条测试模式         │  s->set_colorbar()         │
// │  awb         │  自动白平衡开关       │  s->set_whitebal()         │
// │  agc         │  自动增益控制开关     │  s->set_gain_ctrl()        │
// │  aec         │  自动曝光控制开关     │  s->set_exposure_ctrl()    │
// │  hmirror     │  水平镜像翻转         │  s->set_hmirror()          │
// │  vflip       │  垂直翻转             │  s->set_vflip()            │
// │  awb_gain    │  白平衡增益           │  s->set_awb_gain()         │
// │  agc_gain    │  AGC 增益值           │  s->set_agc_gain()         │
// │  aec_value   │  曝光值               │  s->set_aec_value()        │
// │  aec2        │  高级 AEC 开关        │  s->set_aec2()             │
// │  dcw         │  数字裁剪窗口开关     │  s->set_dcw()              │
// │  bpc         │  黑像素校正开关       │  s->set_bpc()              │
// │  wpc         │  白像素校正开关       │  s->set_wpc()              │
// │  raw_gma     │  RAW Gamma 开关       │  s->set_raw_gma()          │
// │  lenc        │  镜头阴影校正开关     │  s->set_lenc()             │
// │  special_effect│ 特殊效果（黑白等）  │  s->set_special_effect()   │
// │  wb_mode     │  白平衡模式           │  s->set_wb_mode()          │
// │  ae_level    │  曝光补偿级别         │  s->set_ae_level()         │
// │  led_intensity│ LED 补光灯亮度       │  led_duty + enable_led()  │
// └──────────────┴──────────────────────┴────────────────────────────┘
```

#### 3.3.5 抽象链分析

**RTOS 知识点对应**：第一节第一节《操作系统的抽象化》

```
这是全代码中最完整的"硬件抽象链"示例：

浏览器网页          → 用户在网页上拖动"对比度"滑动条
      ↓
JavaScript（前端） → 发送 GET /control?var=contrast&val=1
      ↓
WiFi 协议栈         → TCP 数据包 → HTTP 请求
      ↓
cmd_handler        → 解析 URL 参数：variable="contrast", val=1
      ↓  !strcmp(variable, "contrast")
s->set_contrast(s, 1)
      ↓  sensor_t 结构体内部实现（驱动层）
通过 SCCB/I2C 协议 → 向传感器的 0x5580 等控制寄存器写入值
      ↓
摄像头传感器硬件    → 对比度参数生效

总共 6 层抽象：
网页 → 网络 → HTTP → cmd_handler → 驱动 API → 硬件寄存器

RTOS 在这个链条中的角色：
- Layer 2（网络层）：WiFi 任务在 Core 0 运行
- Layer 3（HTTP 层）：HTTP 任务在 Core 1 运行
- Layer 5（驱动层）：SCCB/I2C 操作使用 FreeRTOS 定时保护

这就是"操作系统的抽象化"：用户只需要拖动滑动条，完全不用关心底层
传感器的寄存器地址、I2C 总线协议、时钟时序。
```

#### 3.3.6 共享资源的隐式问题

```cpp
else if (!strcmp(variable, "led_intensity")) {
    led_duty = val;          // 直接修改全局变量
    if (isStreaming) {       // 读取另一个全局变量
        enable_led(true);    // 调用使 LED 生效
    }
}
```

```
注意：led_duty 和 isStreaming 是全局变量
- led_duty 在第 32 行定义
- isStreaming 在第 33 行定义
- 它们在 cmd_handler 和 stream_handler 之间共享

潜在问题：
- 如果 cmd_handler 正在修改 led_duty 的同时，
  stream_handler 也在读取 isStreaming，
  两个操作在 FreeRTOS 的不同任务中可能交错执行
- 当前代码中，isStreaming 的读写比较简单（只有 true/false），
  没有造成严重问题。但如果是更复杂的共享数据，
  就需要互斥锁（Mutex）保护

RTOS 知识点对应：第六节《互斥锁》—— 这个场景就是互斥锁的"典型案例"
详见第十二章的进阶实验 1："在 capture_handler 中使用互斥锁保护共享资源"
```

---

### 3.4 capture_handler —— 单张照片捕获（/capture）

> **代码位置**：app_httpd.cpp:154-206
> **RTOS 知识点**：第二节第二节《vTaskDelay 与 delay 的本质区别》、第四节第三节《堆管理——用完必须释放》、第七节《生产者消费者》
> **URL 路径**：`/capture`（即 `http://ESP32_IP/capture`）

#### 3.4.1 完整代码

```cpp
static esp_err_t capture_handler(httpd_req_t *req) {
    camera_fb_t *fb = NULL;
    esp_err_t res = ESP_OK;
    int64_t fr_start = esp_timer_get_time();

    // === 第 1 步：LED 预点亮 + 延时 + 抓帧 ===
#if defined(LED_GPIO_NUM)
    enable_led(true);
    vTaskDelay(150 / portTICK_PERIOD_MS);
    fb = esp_camera_fb_get();
    enable_led(false);
#else
    fb = esp_camera_fb_get();
#endif

    // === 第 2 步：抓帧失败的检查 ===
    if (!fb) {
        log_e("Camera capture failed");
        httpd_resp_send_500(req);
        return ESP_FAIL;
    }

    // === 第 3 步：设置 HTTP 响应头 ===
    httpd_resp_set_type(req, "image/jpeg");
    httpd_resp_set_hdr(req, "Content-Disposition", "inline; filename=capture.jpg");
    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "*");

    char ts[32];
    snprintf(ts, 32, "%lld.%06ld", fb->timestamp.tv_sec, fb->timestamp.tv_usec);
    httpd_resp_set_hdr(req, "X-Timestamp", (const char *)ts);

    // === 第 4 步：发送照片数据 ===
    size_t fb_len = 0;
    if (fb->format == PIXFORMAT_JPEG) {
        fb_len = fb->len;
        res = httpd_resp_send(req, (const char *)fb->buf, fb->len);
    } else {
        jpg_chunking_t jchunk = {req, 0};
        res = frame2jpg_cb(fb, 80, jpg_encode_stream, &jchunk)
              ? ESP_OK : ESP_FAIL;
        httpd_resp_send_chunk(req, NULL, 0);
        fb_len = jchunk.len;
    }
    esp_camera_fb_return(fb);

    // === 第 5 步：打印日志 ===
    int64_t fr_end = esp_timer_get_time();
    log_i("JPG: %uB %ums", (uint32_t)(fb_len),
          (uint32_t)((fr_end - fr_start) / 1000));
    return res;
}
```

#### 3.4.2 第一步详解：LED 预点亮 + vTaskDelay + 抓帧

```cpp
enable_led(true);
vTaskDelay(150 / portTICK_PERIOD_MS);   // ⚠️ 核心 FreeRTOS API
fb = esp_camera_fb_get();
enable_led(false);
```

**这 4 行代码是全代码中最明显的 FreeRTOS API 调用！**

```
为什么需要"预点亮 150ms"？

摄像头的曝光过程：
1. 摄像头传感器不断在循环曝光（每一帧都在"看"）
2. 但 LED 从关闭到完全亮起需要时间
3. 如果同时开 LED 和抓帧：帧曝光开始时 LED 还没亮 → LED 效果不可见

时序图：
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
没有预点亮（错误）：
  时间轴：  |── 开 LED+抓帧 ──|……
  摄像头曝光：  [████████████████████]
  LED 亮度：     ▁▁▁▁▃▃▆▆██  ← 大部分曝光时间内 LED 还没全亮

有预点亮（正确）：
  时间轴：  |── 开 LED ──|── 150ms ──|── 抓帧 ──|
  摄像头曝光：                  [████████████████████]
  LED 亮度：  ▁▃▆██ ████████████████████  ← 全帧曝光都在全亮度下
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**RTOS 知识点对应**：第二节第二节《vTaskDelay 与 delay 的本质区别》

```
vTaskDelay(150 / portTICK_PERIOD_MS)：
──────────────────────────────────────
这是 FreeRTOS 的"非阻塞延时"。

vTaskDelay：
- v → 函数返回 void（无返回值）
- TaskDelay → 让当前任务延时
- 效果：当前任务进入"阻塞态"（Blocked），持续 150ms
- 150ms 后，调度器把任务放回"就绪态"（Ready），等待再次被调度运行

150 / portTICK_PERIOD_MS 的含义：
- portTICK_PERIOD_MS → 一个 tick 的毫秒数（通常是 1）
- 150 / 1 = 150 个 tick
- 即延时 150 毫秒
- 使用除法是为了"可移植性"——如果改变了 tick 频率（如 10ms/tick），
  公式自动适应（150/10 = 15 tick）

vTaskDelay 和 delay 的本质区别：
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

delay(150)：
  ┌────────────────────────────────────┐
  │ 当前任务：                           │
  │   "盯着表数 150 毫秒"               │
  │   ∀ CPU 100% 被占用                  │
  │   ∀ 其他任务无法运行                 │
  │   ∀ WiFi 收发可能中断                │
  │   ∀ 视频流帧率会掉                   │
  └────────────────────────────────────┘

vTaskDelay(150 / portTICK_PERIOD_MS)：
  ┌────────────────────────────────────┐
  │ 当前任务：                           │
  │   "睡 150 毫秒，到点闹钟叫醒"        │
  │   → 调度器：让出 CPU                 │
  │   → WiFi 任务可以运行               │
  │   → 视频流任务可以运行               │
  │   → 150ms 后调度器叫醒当前任务        │
  │   → 继续执行 esp_camera_fb_get()     │
  └────────────────────────────────────┘

用一个类比来理解：
- delay(150) = 你在排队等电梯，堵在门口不动 → 别人都过不去
- vTaskDelay(150) = 你到旁边坐着等，闹钟响了再回来 → 别人可以过
```

#### 3.4.3 帧缓冲的"获取-归还"配对

```cpp
fb = esp_camera_fb_get();    // "借"一块帧缓冲
// ... 使用 fb ...
esp_camera_fb_return(fb);   // "还"回去
```

```
帧缓冲（Frame Buffer）是稀缺资源：
- 摄像头驱动维护一个帧缓冲池（pool）
- 通常只有 1-2 块帧缓冲（受 PSRAM 大小限制）
- esp_camera_fb_get() 从池中"取"一块可用缓冲
- 用完后必须用 esp_camera_fb_return() 归还
- 如果不归还：缓冲池耗尽 → 后续 get 返回 NULL → 摄像头无法工作

这就像图书馆借书：
- 图书馆只有 2 本《FreeRTOS 入门》
- 你借走一本不还 → 别人借不到 → 图书馆"耗尽"
- 你用完及时还 → 别人可以借 → 图书馆正常运转

在 capture_handler 中：
- fb_get() 时：缓冲池数量 -1
- fb_return() 时：缓冲池数量 +1
- 如果忘记 return：3 次请求后缓冲池为空，系统崩溃

这是一个"生产者-消费者"模型的具体实例。
```

**RTOS 知识点对应**：第四节第三节《堆（Heap）》+ 第七节《生产者消费者》

```
malloc/free 的配对 → 内存管理铁律
fb_get/fb_return 的配对 → 资源管理铁律（类比）

两者的共同模式：
  资源获取（Get/Acquire）
    ↓  使用资源
  资源释放（Return/Release/Free）

为什么 RTOS 中"资源配对"特别重要？
- 在超级循环模式（无 RTOS）中，资源泄漏只是"慢慢吐血"
- 在 RTOS 中，多个任务轮流使用资源，一个任务泄漏 → 所有任务都"死"
- 泄漏一个帧缓冲 → 500ms 后所有试图抓帧的 Handler 都返回 NULL
```

#### 3.4.4 第四步：JPEG 格式分支

```cpp
if (fb->format == PIXFORMAT_JPEG) {
    // 已经是 JPEG → 直接发送
    res = httpd_resp_send(req, (const char *)fb->buf, fb->len);
} else {
    // 不是 JPEG → 需要实时转码
    jpg_chunking_t jchunk = {req, 0};
    res = frame2jpg_cb(fb, 80, jpg_encode_stream, &jchunk)
          ? ESP_OK : ESP_FAIL;
    httpd_resp_send_chunk(req, NULL, 0);
}
```

```
为什么有两个分支？

摄像头传感器的输出格式可能是 JPEG，也可能是 RGB565 / YUV422。
这取决于 setup() 中的配置：
  config.pixel_format = PIXFORMAT_JPEG;

当是 JPEG 时（最常见）：
  → 直接发送 fb->buf → 简单高效

当不是 JPEG 时（如配置为 RGB 格式）：
  → frame2jpg_cb() → 将原始像素数据实时转码为 JPEG
  → jpg_encode_stream() → 转码过程中每生成一块数据就通过 httpd_resp_send_chunk 发送
  → 这叫"流式编码"——不需要在内存中保存完整的 JPEG 文件

frame2jpg_cb 的参数：
- fb：源帧缓冲（原始像素数据）
- 80：JPEG 质量（0-100，80 是较好的平衡）
- jpg_encode_stream：回调函数，每生成一块数据就调用一次
- &jchunk：传给回调的上下文（包含 req 指针和累计长度）
```

#### 3.4.5 时间戳的生成

```cpp
char ts[32];
snprintf(ts, 32, "%lld.%06ld", fb->timestamp.tv_sec, fb->timestamp.tv_usec);
httpd_resp_set_hdr(req, "X-Timestamp", (const char *)ts);
```

```
fb->timestamp：
- camera_fb_t 结构体的一个字段
- tv_sec：Unix 时间戳的秒部分（1970 年以来的秒数）
- tv_usec：微秒部分（0-999999）

snprintf(ts, 32, "%lld.%06ld", ...)：
- 格式化：秒.微秒
- 结果如："1716451200.123456"
- %lld：long long 整数（tv_sec 是 64 位）
- %06ld：6 位左补零的整数（如 000123）

X-Timestamp 响应头：
- 自定义 HTTP 头（以 X- 开头表示扩展头）
- 浏览器端 JavaScript 可以读取这个时间戳
- 用于显示"照片拍摄于 xx 年 xx 月 xx 日 xx:xx:xx"
```

---

### 3.5 stream_handler —— 实时视频流（/stream）

> **代码位置**：app_httpd.cpp:208-298
> **RTOS 知识点**：第二节第二节《任务函数必须 while(1)》、第三节《调度器——任务隔离》、第七节《生产者消费者》
> **URL 路径**：`/stream`（即 `http://ESP32_IP/stream`）

#### 3.5.1 完整代码结构

```cpp
static esp_err_t stream_handler(httpd_req_t *req) {
    camera_fb_t *fb = NULL;
    struct timeval _timestamp;
    esp_err_t res = ESP_OK;
    size_t _jpg_buf_len = 0;
    uint8_t *_jpg_buf = NULL;
    char *part_buf[128];

    static int64_t last_frame = 0;
    if (!last_frame) last_frame = esp_timer_get_time();

    // 设置 HTTP 响应头（multipart/x-mixed-replace）
    res = httpd_resp_set_type(req, _STREAM_CONTENT_TYPE);
    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "*");
    httpd_resp_set_hdr(req, "X-Framerate", "60");

#if defined(LED_GPIO_NUM)
    isStreaming = true;
    enable_led(true);
#endif

    // === 核心循环：持续抓帧 + 发送 ===
    while (true) {
        // 1. 抓帧
        fb = esp_camera_fb_get();
        if (!fb) {
            log_e("Camera capture failed");
            res = ESP_FAIL;
        } else {
            // 2. 保存时间戳 + 格式转换（必要的话）
            _timestamp.tv_sec = fb->timestamp.tv_sec;
            _timestamp.tv_usec = fb->timestamp.tv_usec;
            if (fb->format != PIXFORMAT_JPEG) {
                bool jpeg_converted = frame2jpg(fb, 80, &_jpg_buf, &_jpg_buf_len);
                esp_camera_fb_return(fb);
                fb = NULL;
                if (!jpeg_converted) {
                    log_e("JPEG compression failed");
                    res = ESP_FAIL;
                }
            } else {
                _jpg_buf_len = fb->len;
                _jpg_buf = fb->buf;
            }
        }

        // 3. 发送 MJPEG 帧（三块：boundary + 帧头 + 帧数据）
        if (res == ESP_OK) {
            res = httpd_resp_send_chunk(req, _STREAM_BOUNDARY,
                                        strlen(_STREAM_BOUNDARY));
        }
        if (res == ESP_OK) {
            size_t hlen = snprintf((char *)part_buf, 128, _STREAM_PART,
                                   _jpg_buf_len, _timestamp.tv_sec,
                                   _timestamp.tv_usec);
            res = httpd_resp_send_chunk(req, (const char *)part_buf, hlen);
        }
        if (res == ESP_OK) {
            res = httpd_resp_send_chunk(req, (const char *)_jpg_buf,
                                        _jpg_buf_len);
        }

        // 4. 归还帧缓冲
        if (fb) {
            esp_camera_fb_return(fb);
            fb = NULL;
            _jpg_buf = NULL;
        } else if (_jpg_buf) {
            free(_jpg_buf);
            _jpg_buf = NULL;
        }

        // 5. 如果发送失败（客户端断开），退出循环
        if (res != ESP_OK) {
            log_e("Send frame failed");
            break;
        }

        // 6. 帧率计算
        int64_t fr_end = esp_timer_get_time();
        int64_t frame_time = fr_end - last_frame;
        last_frame = fr_end;
        frame_time /= 1000;  // 微秒 → 毫秒
        uint32_t avg_frame_time = ra_filter_run(&ra_filter, frame_time);
        log_i("MJPG: %uB %ums (%.1ffps), AVG: %ums (%.1ffps)",
              (uint32_t)(_jpg_buf_len), (uint32_t)frame_time,
              1000.0 / (uint32_t)frame_time,
              avg_frame_time, 1000.0 / avg_frame_time);
    }

    // 清理 + 返回
#if defined(LED_GPIO_NUM)
    isStreaming = false;
    enable_led(false);
#endif
    return res;
}
```

#### 3.5.2 核心：while(true) = 隐式的 FreeRTOS 任务

**RTOS 知识点对应**：第二节第二节《任务函数必须 while(1)》

```
stream_handler 不是通过 xTaskCreate 创建的显式任务，
但它完全符合 FreeRTOS 任务的所有特征：

显式任务（xTaskCreate）：             隐式任务（stream_handler）：
┌──────────────────────────┐        ┌──────────────────────────┐
│ void taskFn(void *p) {   │        │ esp_err_t handler(req) { │
│   while(1) {             │        │   while(true) {          │
│     // 业务逻辑           │        │     fb_get() → 抓帧      │
│     vTaskDelay(t);       │        │     send_chunk() → 发送  │
│   }                      │        │     fb_return() → 归还   │
│ }                        │        │   }                      │
│                          │        │ }                        │
│ xTaskCreate(taskFn, ...) │        │ 被 HTTP 任务调用         │
└──────────────────────────┘        └──────────────────────────┘

共同点：
1. 都有 while(1) 死循环
2. 都在 FreeRTOS 任务的上下文中运行
3. 都会通过阻塞操作让出 CPU（send_chunk 内部有阻塞等待）
4. 调度器可以中断它们去运行其他任务

关键理解：
- "显式任务"和"隐式任务"只是创建方式不同
- 从调度器的角度看，它们的行为完全一样
- stream_handler 的 while(true) 就像一个"寄生"在 HTTP 任务中的子任务

调度器视角：
  当前 HTTP 任务正在运行 stream_handler
  → while(true) 循环中
  → httpd_resp_send_chunk() 底层可能调用 vTaskDelay 或等待队列
  → 调度器发现当前任务阻塞 → 切换到其他任务
  → 其他任务运行一段时间
  → 调度器再次返回 HTTP 任务 → send_chunk 完成
  → while(true) 继续下一帧
```

**RTOS 知识点对应**：第三节《调度器——任务隔离》

```
为什么 stream 使用独立端口 81？

在第九章 startCameraServer() 中可以看到：
  - 控制服务器：端口 80（处理 /、/status、/control、/capture 等）
  - 流媒体服务器：端口 81（只处理 /stream）

为什么分离？
  stream_handler 的 while(true) 会长期占用 HTTP 连接。
  如果不分离端口：
  - 一个客户端访问 /stream → stream_handler 的 while(true) 绑定 HTTP 任务
  - 同时另一个客户端访问 /capture → 无法被 HTTP 任务处理
  - 因为 HTTP 任务正忙于 while(true)！

  分离后：
  - 端口 80 的 HTTP 任务响应控制请求（短连接）
  - 端口 81 的 HTTP 任务跑 while(true)（长连接）
  - 两个 HTTP 任务独立运行，互不阻塞

这就是"任务隔离"的思想：把长期运行的工作分离到独立的执行环境中。
在 FreeRTOS 中，这等价于为不同类型的工作创建不同的任务。
```

#### 3.5.3 MJPEG 协议的帧格式

```cpp
// app_httpd.cpp:42-45 定义的常量
#define PART_BOUNDARY "123456789000000000000987654321"
static const char *_STREAM_CONTENT_TYPE =
    "multipart/x-mixed-replace;boundary=" PART_BOUNDARY;
static const char *_STREAM_BOUNDARY = "\r\n--" PART_BOUNDARY "\r\n";
static const char *_STREAM_PART =
    "Content-Type: image/jpeg\r\nContent-Length: %u\r\n"
    "X-Timestamp: %d.%06d\r\n\r\n";
```

```
MJPEG 流的数据格式（MIME multipart）：

┌─────────────────────────────────────┐
│  HTTP 响应头（只发送一次）           │
│  Content-Type: multipart/x-mixed-   │
│    replace;boundary=123456789...    │
│  Access-Control-Allow-Origin: *     │
│  X-Framerate: 60                    │
├─────────────────────────────────────┤
│                                     │
│  ← 第 1 帧 →                        │
│  --123456789000000000000987654321   │  ← boundary 分隔符
│  Content-Type: image/jpeg           │  ← 帧的 Content-Type
│  Content-Length: 45678              │  ← 帧大小
│  X-Timestamp: 1716451.234567        │  ← 帧时间戳
│                                     │  ← 空行（分隔头和数据）
│  [45678 字节的 JPEG 数据]           │  ← 帧数据体
│                                     │
│  ← 第 2 帧 →                        │
│  --123456789000000000000987654321   │
│  Content-Type: image/jpeg           │
│  Content-Length: 45321              │
│  ...                                │
│  [45321 字节的 JPEG 数据]           │
│                                     │
│  ... 持续发送 ...                   │
└─────────────────────────────────────┘

浏览器收到这个格式后：
1. 识别 multipart/x-mixed-replace → 知道这是一个"持续替换"的流
2. 每收到一个新 part → 用新图片"替换"之前的显示
3. 效果：看起来像一个连续的视频流

这不是真正的视频编码（如 H.264），而是连续的 JPEG 图片快速切换。
之所以能实现"视频"效果，是因为摄像头每秒可以产出 10-30 帧 JPEG 图片。
```

#### 3.5.4 帧号 = 分块序列

```cpp
// 第 1 块：boundary（分隔符）
res = httpd_resp_send_chunk(req, _STREAM_BOUNDARY, strlen(_STREAM_BOUNDARY));
// 发送："\r\n--123456789000000000000987654321\r\n"

// 第 2 块：帧头（Content-Type + Content-Length + 时间戳）
size_t hlen = snprintf((char *)part_buf, 128, _STREAM_PART,
                       _jpg_buf_len, _timestamp.tv_sec, _timestamp.tv_usec);
res = httpd_resp_send_chunk(req, (const char *)part_buf, hlen);
// 发送："Content-Type: image/jpeg\r\nContent-Length: 45231\r\n..."

// 第 3 块：帧数据（JPEG 图片的原始字节）
res = httpd_resp_send_chunk(req, (const char *)_jpg_buf, _jpg_buf_len);
// 发送：45231 字节的 JPEG 数据
```

```
为什么用 httpd_resp_send_chunk 而不是 httpd_resp_send？
- httpd_resp_send 是"一次性发送"：发送完整数据后关闭连接
- httpd_resp_send_chunk 是"分块发送"：允许多次调用，保持连接打开
- stream_handler 需要持续发送帧 → 必须用 chunk 模式
- 只有在客户端断开时，send_chunk 返回 ESP_FAIL → break 退出循环
```

#### 3.5.5 帧率监控

```cpp
static int64_t last_frame = 0;
if (!last_frame) last_frame = esp_timer_get_time();

// ... 每帧结束后 ...
int64_t fr_end = esp_timer_get_time();
int64_t frame_time = fr_end - last_frame;  // 微秒
last_frame = fr_end;
frame_time /= 1000;                        // 微秒 → 毫秒

uint32_t avg_frame_time = ra_filter_run(&ra_filter, frame_time);
// ra_filter_run 计算最近 20 帧的平均帧间隔

log_i("MJPG: %uB %ums (%.1ffps), AVG: %ums (%.1ffps)",
      _jpg_buf_len, frame_time, 1000.0 / frame_time,
      avg_frame_time, 1000.0 / avg_frame_time);
```

```
esp_timer_get_time()：
- 返回系统启动以来的微秒数（int64_t）
- 精度：微秒级
- 用途：高精度时间戳

帧率计算：
  frame_time = fr_end - last_frame       // 当前帧的耗时（微秒）
  fps = 1000000.0 / frame_time           // 微秒 → 帧/秒
  或
  frame_time /= 1000                     // 微秒 → 毫秒
  fps = 1000.0 / frame_time              // 毫秒 → 帧/秒

ra_filter_run(&ra_filter, frame_time)：
- 将当前帧间隔送入运行平均滤波器
- 返回最近 20 帧的平均帧间隔
- 用于平滑 FPS 显示（不会因为单帧抖动而剧烈波动）

日志输出示例：
  MJPG: 45231B 82ms (12.2fps), AVG: 78ms (12.8fps)
  ↑       ↑     ↑      ↑        ↑        ↑
  │       │     │      │        │        └── 平均帧率
  │       │     │      │        └── 平均帧间隔
  │       │     │      └── 当前帧的瞬时帧率
  │       │     └── 当前帧的耗时
  │       └── 当前帧的 JPEG 大小（字节）
  └── 格式标识
```

#### 3.5.6 内存管理的两个分支

```cpp
// 分支 1：fb 还在（从 fb_get 获取的，格式已是 JPEG）
if (fb) {
    esp_camera_fb_return(fb);  // 归还帧缓冲
    fb = NULL;
    _jpg_buf = NULL;
}

// 分支 2：_jpg_buf 存在（frame2jpg 在堆上分配的新缓冲区）
else if (_jpg_buf) {
    free(_jpg_buf);            // 释放堆内存
    _jpg_buf = NULL;
}
```

```
为什么有两个分支？

当初的 JPEG 格式转换有两种情况：

情况 A：摄像头直接输出 JPEG（fb->format == PIXFORMAT_JPEG）
  → _jpg_buf 直接指向 fb->buf（没有额外分配内存）
  → 归还 fb 即可（esp_camera_fb_return）

情况 B：摄像头输出非 JPEG 格式
  → frame2jpg(fb, 80, &_jpg_buf, &_jpg_buf_len)
  → frame2jpg 在堆上分配了一个新的缓冲区存放 JPEG 数据
  → fb 已经归还了（在 frame2jpg 调用后）
  → 需要 free(_jpg_buf) 释放堆内存

这个设计在内存管理中很重要：
  esp_camera_fb_return：释放帧缓冲池中的缓冲
  free：释放堆（Heap）中的缓冲

  两者都是"释放"，但管理的是不同的内存池！

  RTOS 知识点对应：第四节第三节《堆管理》——
  帧缓冲池在 PSRAM 中，堆在 DRAM 中。
  需要通过不同的 API 归还。
```

---

## 第四部分：备用格式 Handler（1 个）

---

### 3.6 bmp_handler —— BMP 格式照片（/bmp）

> **代码位置**：app_httpd.cpp:103-140
> **RTOS 知识点**：第四节第三节《堆（Heap）—— malloc/free》
> **URL 路径**：`/bmp`（即 `http://ESP32_IP/bmp`）

#### 3.6.1 完整代码

```cpp
static esp_err_t bmp_handler(httpd_req_t *req) {
    camera_fb_t *fb = NULL;
    esp_err_t res = ESP_OK;
    uint64_t fr_start = esp_timer_get_time();

    fb = esp_camera_fb_get();
    if (!fb) {
        log_e("Camera capture failed");
        httpd_resp_send_500(req);
        return ESP_FAIL;
    }

    httpd_resp_set_type(req, "image/x-windows-bmp");
    httpd_resp_set_hdr(req, "Content-Disposition",
                       "inline; filename=capture.bmp");
    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "*");

    char ts[32];
    snprintf(ts, 32, "%lld.%06ld", fb->timestamp.tv_sec,
             fb->timestamp.tv_usec);
    httpd_resp_set_hdr(req, "X-Timestamp", (const char *)ts);

    uint8_t *buf = NULL;
    size_t buf_len = 0;
    bool converted = frame2bmp(fb, &buf, &buf_len);
    esp_camera_fb_return(fb);
    if (!converted) {
        log_e("BMP Conversion failed");
        httpd_resp_send_500(req);
        return ESP_FAIL;
    }
    res = httpd_resp_send(req, (const char *)buf, buf_len);
    free(buf);

    uint64_t fr_end = esp_timer_get_time();
    log_i("BMP: %llums, %uB", (uint64_t)((fr_end - fr_start) / 1000),
          buf_len);
    return res;
}
```

#### 3.6.2 与 capture_handler 的关键差异

```
                    capture_handler          bmp_handler
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
输出格式            JPEG                    BMP
Content-Type        image/jpeg              image/x-windows-bmp
文件名              capture.jpg             capture.bmp
转换函数            frame2jpg_cb (流式)     frame2bmp (一次性)
内存管理            只用 fb 缓冲            需要额外堆分配 + free
LED 闪光            有（vTaskDelay 150ms）  无

关键差异在于内存：
- JPEG 模式：摄像头直接输出 JPEG → 不需要额外内存分配
- BMP 模式：摄像头输出原始像素 → frame2bmp 在堆上新建 BMP 缓冲区
  → 发送后必须 free(buf)

注意代码中 print_return 的顺序：
  frame2bmp(fb, &buf, &buf_len);  ← 先转换
  esp_camera_fb_return(fb);       ← 归还帧缓冲（buf 已独立存在）
  httpd_resp_send(req, buf, ...); ← 发送 buf 数据
  free(buf);                      ← 释放堆上的 buf

如果交换了 return 和 free 的顺序：
  free(buf);                      ← 释放了堆内存
  esp_camera_fb_return(fb);       ← 归还帧缓冲
  ← buf 已被释放，但代码后面没有引用它了，所以没问题

正确的顺序就是"先使用再释放"——这是内存管理的基本常识。
```

**RTOS 知识点对应**：第四节第三节《堆（Heap）中的 malloc/free》

```
frame2bmp 函数的内部：
→ 计算 BMP 文件大小（width × height × 3 + 54 字节头）
→ malloc(buf_len) 在堆上分配空间
→ 填充 BMP 文件头和像素数据
→ 通过 buf 指针参数返回分配的空间

因为 buf 是在堆上分配的（而不是在栈上），
所以函数返回后 buf 仍然可用。
调用者（bmp_handler）必须负责调用 free(buf) 来释放。

栈 vs 堆的区别（再次强调）：
- 栈变量：函数返回后自动销毁
- 堆变量：直到显式 free() 才销毁

如果忘记 free(buf)：
→ 每次 /bmp 请求泄漏 BMP 数据（约 1.4MB for UXGA）
→ 堆空间很快耗尽
→ ESP32 的堆非常有限（约 300KB）→ 几次请求后系统崩溃
```

---

## 第五部分：底层调试 Handler（6 个）逐函数详解

这些 Handler 用于底层硬件调试，普通用户不常用。它们直接操作摄像头的硬件寄存器、时钟、锁相环等。

---

### 3.7 xclk_handler —— 设置摄像头主时钟（/xclk?xclk=N）

> **代码位置**：app_httpd.cpp:492-517
> **RTOS 知识点**：第八节《软件定时器》—— 硬件定时器用作外设时钟
> **URL 路径**：`/xclk?xclk=20`

```cpp
static esp_err_t xclk_handler(httpd_req_t *req) {
    char *buf = NULL;
    char _xclk[32];

    if (parse_get(req, &buf) != ESP_OK) return ESP_FAIL;
    if (httpd_query_key_value(buf, "xclk", _xclk, sizeof(_xclk)) != ESP_OK) {
        free(buf);
        httpd_resp_send_404(req);
        return ESP_FAIL;
    }
    free(buf);

    int xclk = atoi(_xclk);
    log_i("Set XCLK: %d MHz", xclk);

    sensor_t *s = esp_camera_sensor_get();
    int res = s->set_xclk(s, LEDC_TIMER_0, xclk);
    if (res) return httpd_resp_send_500(req);

    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "*");
    return httpd_resp_send(req, NULL, 0);
}
```

```
XCLK = 外部时钟（External Clock）
- 摄像头传感器本身不产生时钟
- ESP32 通过 LEDC（LED PWM Controller）硬件定时器为摄像头提供时钟
- XCLK 是摄像头传感器的主时钟（Master Clock）
- 典型值：10 MHz（低功耗）、20 MHz（标准）、24 MHz（高速）

LEDC_TIMER_0：
- ESP32 的 LEDC 模块包含 4 个硬件定时器（TIMER_0 ~ TIMER_3）
- 这里将 TIMER_0 用作摄像头传感器的时钟源
- 设置不同频率 → 改变摄像头的像素时钟 → 影响帧率

改变 XCLK 的影响：
  升高 XCLK（如 10 → 20 MHz）：
  → 摄像头像素时钟翻倍 → 帧率翻倍
  → 但功耗增加，稳定性可能降低

  降低 XCLK（如 20 → 10 MHz）：
  → 帧率降低
  → 但功耗降低，适合电池供电场景

注意：返回空响应体（httpd_resp_send(req, NULL, 0)）。
     HTTP 状态码 200 OK + 空 body = "操作成功，没有数据返回"
     这是 HTTP API 的常见模式。
```

**RTOS 知识点对应**：第八节《软件定时器》

```
LEDC 定时器和 FreeRTOS 软件定时器的关系：

LEDC 定时器（硬件）：                  FreeRTOS 软件定时器：
- 硬件计数器，独立于 CPU 运行          - 纯软件实现，需要 CPU 参与
- 用于产生精确的 PWM 或时钟信号        - 用于定时触发回调函数
- 不消耗 CPU 时间                      - 每次触发占用少量 CPU 时间
- 本例用作摄像头时钟源                 - 本例未直接使用（但计时用 esp_timer_get_time）

本质区别：
  硬件定时器 → 真实世界的物理时钟信号（连接到摄像头芯片的引脚）
  软件定时器 → 操作系统内部的定时回调机制（不产生物理信号）

本例中：
  LEDC_TIMER_0 产生 10-24 MHz 的方波 → 通过 GPIO 连接到摄像头芯片的 XCLK 引脚
  摄像头芯片收到这个时钟 → 内部的 PLL 倍频 → 驱动像素采样
```

---

### 3.8 reg_handler —— 写传感器寄存器（/reg?reg=N&mask=M&val=V）

> **代码位置**：app_httpd.cpp:519-549
> **RTOS 知识点**：第九节《中断服务程序与临界区保护》—— 操作共享硬件寄存器需要保护
> **URL 路径**：`/reg?reg=0x5580&mask=0xFF&val=0x01`

```cpp
static esp_err_t reg_handler(httpd_req_t *req) {
    char *buf = NULL;
    char _reg[32], _mask[32], _val[32];

    if (parse_get(req, &buf) != ESP_OK) return ESP_FAIL;
    if (httpd_query_key_value(buf, "reg", _reg, sizeof(_reg)) != ESP_OK
        || httpd_query_key_value(buf, "mask", _mask, sizeof(_mask)) != ESP_OK
        || httpd_query_key_value(buf, "val", _val, sizeof(_val)) != ESP_OK) {
        free(buf);
        httpd_resp_send_404(req);
        return ESP_FAIL;
    }
    free(buf);

    int reg = atoi(_reg);
    int mask = atoi(_mask);
    int val = atoi(_val);

    sensor_t *s = esp_camera_sensor_get();
    int res = s->set_reg(s, reg, mask, val);
    if (res) return httpd_resp_send_500(req);

    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "*");
    return httpd_resp_send(req, NULL, 0);
}
```

```
reg_handler 的三个参数：
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
reg  — 寄存器地址（如 0x5580）
mask — 位掩码（如 0xFF 表示修改寄存器的全部 8 位）
val  — 要写入的值（如 0x01）

mask 的作用：Read-Modify-Write（读-改-写）

  假设寄存器 0x5580 当前值是 0xA5（二进制：10100101）

  想修改最低 4 位为 0101，但不影响高 4 位：
  reg=0x5580, mask=0x0F, val=0x05

  内部操作：
  1. 读：读取 0x5580 当前值 → 0xA5（10100101）
  2. 掩码：mask=0x0F → 只修改低 4 位
  3. 清除：0xA5 & ~0x0F = 0xA5 & 0xF0 = 0xA0（10100000）
  4. 写入：0xA0 | (0x05 & 0x0F) = 0xA0 | 0x05 = 0xA5（10100101）

  结果：高 4 位不变（仍为 1010），低 4 位变为 0101

为什么需要 mask？
- 摄像头传感器的寄存器是位级操作
- 一个 8 位寄存器中，不同位控制不同功能
- 如果你只想改"亮度"而保留"对比度"，就需要 mask 保护其他位
```

**RTOS 知识点对应**：第九节《中断服务程序与临界区保护》

```
硬件寄存器操作的"临界区"问题：

s->set_reg(s, reg, mask, val) 底层会：
1. 通过 SCCB/I2C 总线发送寄存器地址
2. 读取当前寄存器值
3. 根据 mask 修改指定位
4. 写回修改后的值

如果两个 Handler 同时操作同一个寄存器：
  时间轴：  |── read(0x5580)=0xA5 ──|── ……
  Handler A: read → modify → write 0x??
  Handler B:            read → modify → write 0x??

  可能出现"丢失更新"（Lost Update）：
  A 读取 0xA5 → 同时 B 读取 0xA5 → A 写入 0xA1 → B 写入 0xB5
  → B 的写入覆盖了 A 的修改！（B 的 read 没有看到 A 的 write）

解决方案：
  使用互斥锁（Mutex）保护整个"读-改-写"操作：

  xSemaphoreTake(i2c_mutex, portMAX_DELAY);
  read_reg();  // 第 1 步
  modify();    // 第 2 步
  write_reg(); // 第 3 步
  xSemaphoreGive(i2c_mutex);

当前代码中没有使用互斥锁保护，因为：
1. reg_handler 是低频调试功能（不会多个用户同时调用）
2. 每个 HTTP 请求的 Handler 调用是串行的（在同一个 HTTP 任务中）
3. 但如果你同时用 reg_handler 和 cmd_handler 修改同一个参数，就可能冲突
```

---

### 3.9 greg_handler —— 读传感器寄存器（/greg?reg=N&mask=M）

> **代码位置**：app_httpd.cpp:551-579
> **RTOS 知识点**：第九节《中断服务程序与临界区保护》
> **URL 路径**：`/greg?reg=0x5580&mask=0xFF`

```cpp
static esp_err_t greg_handler(httpd_req_t *req) {
    char *buf = NULL;
    char _reg[32], _mask[32];

    if (parse_get(req, &buf) != ESP_OK) return ESP_FAIL;
    if (httpd_query_key_value(buf, "reg", _reg, sizeof(_reg)) != ESP_OK
        || httpd_query_key_value(buf, "mask", _mask, sizeof(_mask)) != ESP_OK) {
        free(buf);
        httpd_resp_send_404(req);
        return ESP_FAIL;
    }
    free(buf);

    int reg = atoi(_reg);
    int mask = atoi(_mask);
    sensor_t *s = esp_camera_sensor_get();
    int res = s->get_reg(s, reg, mask);
    if (res < 0) return httpd_resp_send_500(req);

    char buffer[20];
    const char *val = itoa(res, buffer, 10);
    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "*");
    return httpd_resp_send(req, val, strlen(val));
}
```

```
greg_handler 与 reg_handler 的对称设计：

  reg_handler： 写寄存器 → 返回空响应体（200 OK + 空 body）
  greg_handler：读寄存器 → 返回寄存器值（200 OK + 十进制数字）

itoa(res, buffer, 10)：
- Integer TO ASCII：整数转字符串
- 参数：res（数值）、buffer（输出缓冲区）、10（十进制）
- 结果：buffer = "165"（如果 res = 165）

注意 greg_handler 返回的是十进制（10），不是十六进制（16）。
因为 httpd_resp_send 发送的是文本响应体（text/plain），
浏览器可以直接显示这个数字。
```

---

### 3.10 pll_handler —— 配置传感器 PLL（/pll?...）

> **代码位置**：app_httpd.cpp:589-615
> **RTOS 知识点**：第一节第一节《操作系统的抽象化》—— 8 参数硬件配置被抽象为一个 URL
> **URL 路径**：`/pll?bypass=0&mul=200&sys=1&root=2&pre=1&seld5=0&pclken=1&pclk=1`

```cpp
static esp_err_t pll_handler(httpd_req_t *req) {
    char *buf = NULL;

    if (parse_get(req, &buf) != ESP_OK) return ESP_FAIL;

    int bypass = parse_get_var(buf, "bypass", 0);
    int mul     = parse_get_var(buf, "mul", 0);
    int sys     = parse_get_var(buf, "sys", 0);
    int root    = parse_get_var(buf, "root", 0);
    int pre     = parse_get_var(buf, "pre", 0);
    int seld5   = parse_get_var(buf, "seld5", 0);
    int pclken  = parse_get_var(buf, "pclken", 0);
    int pclk    = parse_get_var(buf, "pclk", 0);
    free(buf);

    sensor_t *s = esp_camera_sensor_get();
    int res = s->set_pll(s, bypass, mul, sys, root, pre, seld5, pclken, pclk);
    if (res) return httpd_resp_send_500(req);

    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "*");
    return httpd_resp_send(req, NULL, 0);
}
```

```
PLL（Phase-Locked Loop，锁相环）：
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PLL 是摄像头传感器内部的时钟生成器。
它接收 XCLK（外部时钟）输入，通过分频/倍频产生传感器内部需要的各种时钟：
  - 像素时钟（PCLK, Pixel Clock）
  - 系统时钟（System Clock）
  - ADC 采样时钟
  - 等等

8 个参数的含义：
  bypass  — 旁路模式（0=正常 / 1=跳过 PLL）
  mul     — 倍频系数（输入时钟 × mul）
  sys     — 系统时钟分频（除以 sys）
  root    — 根时钟分频
  pre     — 预分频系数
  seld5   — 选择 ÷5 分频
  pclken  — 像素时钟使能（0=关闭 / 1=开启）
  pclk    — 像素时钟分频

典型配置示例（20MHz XCLK → 8MHz PCLK）：
  bypass=0, mul=200, sys=1, root=2, pre=1, seld5=0, pclken=1, pclk=1

  计算过程（简化）：
  20MHz × 200 = 4GHz
  4GHz / 1(sys) / 2(root) / 1(pre) = 2GHz
  PCLK = 2GHz / 1(pclk) = 2GHz / ? → 实际取决于传感器内部的时钟树

parse_get_var(buf, "bypass", 0) 的技巧：
  第三个参数 def = 0 是"默认值"。
  URL 中没有提供该参数时（如只访问 /pll?mul=200），
  其他未指定的参数都取默认值 0。
  这避免了"必填所有 8 个参数"的不便。
```

**RTOS 知识点对应**：第一节第一节《操作系统的抽象化》

```
这是硬件抽象的另一个优秀示例：

硬件层面：
  传感器内部有复杂的时钟树：
  XCLK → PLL 倍频 → 多个分频器 → PCLK, SYSCLK, ADCCLK...
  每个传感器型号的 PLL 结构都不同（OV2640 和 OV3660 的 PLL 完全不一样）

驱动层面：
  s->set_pll(s, ...) 封装了所有差异
  不管是什么传感器型号，上层代码的调用方式都一样

HTTP 层面：
  浏览器发送 8 个 URL 参数 → cmd_handler 解析 → set_pll 调用
  用户完全不需要知道传感器的内部时钟树结构

这就是抽象的力量：
  你在浏览器中修改几个数字 → ESP32 自动配置复杂的硬件时钟系统
```

---

### 3.11 win_handler —— 配置传感器窗口/分辨率（/resolution?...）

> **代码位置**：app_httpd.cpp:617-650
> **RTOS 知识点**：第一节第一节《操作系统的抽象化》—— 11 参数窗口配置
> **URL 路径**：`/resolution?sx=0&sy=0&ex=1600&ey=1200&...`

```cpp
static esp_err_t win_handler(httpd_req_t *req) {
    char *buf = NULL;

    if (parse_get(req, &buf) != ESP_OK) return ESP_FAIL;

    int startX   = parse_get_var(buf, "sx", 0);
    int startY   = parse_get_var(buf, "sy", 0);
    int endX     = parse_get_var(buf, "ex", 0);
    int endY     = parse_get_var(buf, "ey", 0);
    int offsetX  = parse_get_var(buf, "offx", 0);
    int offsetY  = parse_get_var(buf, "offy", 0);
    int totalX   = parse_get_var(buf, "tx", 0);
    int totalY   = parse_get_var(buf, "ty", 0);
    int outputX  = parse_get_var(buf, "ox", 0);
    int outputY  = parse_get_var(buf, "oy", 0);
    bool scale   = parse_get_var(buf, "scale", 0) == 1;
    bool binning = parse_get_var(buf, "binning", 0) == 1;
    free(buf);

    sensor_t *s = esp_camera_sensor_get();
    int res = s->set_res_raw(s, startX, startY, endX, endY,
                             offsetX, offsetY, totalX, totalY,
                             outputX, outputY, scale, binning);
    if (res) return httpd_resp_send_500(req);

    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "*");
    return httpd_resp_send(req, NULL, 0);
}
```

```
传感器"窗口"（Window / ROI）的含义：

摄像头的物理像素阵列通常是：
  例如 OV2640：1632 × 1232 像素（物理分辨率）

但你可以：
  1. 只读取传感器的一部分（裁剪/Crop）
  2. 将多个像素合并为一个（Binning）
  3. 缩放输出（Scale）

11 个参数的含义：
  sx, sy      — 起始坐标（Start X/Y）：裁剪区域的左上角
  ex, ey      — 结束坐标（End X/Y）：裁剪区域的右下角
  offx, offy  — 偏移量（Offset）：传感器读出区域的偏移
  tx, ty      — 总量（Total）：传感器读出的总像素数
  ox, oy      — 输出大小（Output）：最终输出的图像尺寸
  scale       — 是否缩放（true = 缩放）
  binning     — 是否像素合并（true = 合并）

Binning 的含义：
  2×2 Binning = 将 4 个像素（2×2）合并为 1 个像素
  好处：低光环境下提高信噪比和亮度
  缺点：分辨率降低（1600×1200 → 800×600 after 2×2 binning）

Scale 和 Binning 的转换：
  parse_get_var(buf, "scale", 0) == 1  → bool 类型
  atoi 返回 int，与 1 比较转为 bool

这是 6 个底层调试 Handler 中参数最多的一个（11 个参数）。
完整的 URL 可能是：
  /resolution?sx=0&sy=0&ex=800&ey=600&offx=0&offy=0&tx=1600&ty=1200&ox=800&oy=600&scale=1&binning=0
```

---

## 第六部分：8.1 节要点——Handler 函数标准模式总结

### 6.1 统一签名

```cpp
static esp_err_t xxx_handler(httpd_req_t *req);
```

所有 12 个 Handler 函数共享这一签名。这是 HTTP 服务器库（esp_http_server）规定的回调函数类型。

### 6.2 标准错误处理流程

```
几乎所有 Handler 都遵循同一错误处理模式：

parse_get(req, &buf)          → 失败 → return ESP_FAIL
httpd_query_key_value(...)    → 失败 → free(buf) + 返回 404
s->set_xxx(s, val)            → 失败 → 返回 500
httpd_resp_send(req, ...)     → 失败 → return ESP_FAIL
                               成功 → return ESP_OK
```

### 6.3 内存管理铁律

在 Handler 函数中，每块动态分配的内存都必须释放：

```cpp
char *buf = NULL;
if (parse_get(req, &buf) == ESP_OK) {
    // ... 使用 buf ...
    free(buf);  // ← 必须释放！
}

// fb_get 和 fb_return 必须配对：
fb = esp_camera_fb_get();
// ... 使用 fb ...
esp_camera_fb_return(fb);  // ← 必须归还！

// frame2bmp 分配的内存必须 free：
frame2bmp(fb, &buf, &buf_len);
// ... 使用 buf ...
free(buf);  // ← 必须释放！
```

### 6.4 vTaskDelay 的使用规范

```
在本章中，唯一使用 vTaskDelay 的地方是 capture_handler 的 LED 预点亮：

vTaskDelay(150 / portTICK_PERIOD_MS);

使用规则：
1. 只在 RTOS 任务上下文中使用（Handler 运行在 HTTP 任务中 → OK）
2. 不在中断服务程序中使用（ISR 中不能用 vTaskDelay）
3. 总是使用 portTICK_PERIOD_MS 转换系数（保证时间准确）
4. 永远不用 delay()（除非在 setup() 初始化阶段，此时还没创建其他任务）
```

---

## 第七部分：从 12 个 Handler 中学到的 RTOS 核心概念

```
概念 1：任务模式（第二节）
→ 12 个 Handler 被 HTTP 任务调用，运行在 FreeRTOS 任务的上下文中
→ stream_handler 的 while(true) = 隐式的 RTOS 任务
→ vTaskDelay 是 Handler 中唯一的显式 FreeRTOS API 调用

概念 2：硬件抽象（第一节）
→ cmd_handler：URL 参数 → 传感器 API → 硬件寄存器（3 层抽象）
→ pll_handler：8 个 URL 参数驱动复杂的 PLL 时钟树配置
→ win_handler：11 个参数控制传感器像素窗口
→ 用户不需要知道传感器的寄存器地址

概念 3：内存管理（第四节）
→ static json_response[1024]：栈空间优化
→ malloc/free 配对：bmp_handler 中的 frame2bmp
→ fb_get/fb_return 配对：所有图像 Handler 的铁律

概念 4：调度器与并发（第三节）
→ stream_handler 的 while(true) 被调度器中断 → 其他任务可运行
→ 独立端口 81 = 任务隔离的体现
→ vTaskDelay 让出 CPU → WiFi 和其他任务不受影响

概念 5：生产者-消费者（第七节）
→ 摄像头硬件 ISR（生产者）→ 帧缓冲 → Handler（消费者）
→ stream_handler 中的 while(true) 是持续的消费者
→ capture_handler 中的 fb_get + return 是一次性消费

概念 6：临界区保护（第九节）
→ reg_handler 的"读-改-写"是典型的临界区
→ 当前代码没有使用互斥锁（因为 Handler 调用是串行的）
→ 但本教程指出了潜在风险和改进方向
```

---

## 第八节：课后实验

### 实验 1：观察 vTaskDelay 的效果

在 capture_handler 中将 `vTaskDelay(150 / portTICK_PERIOD_MS)` 改为 `delay(150)`，重新编译上传。
同时打开 /stream 网页，然后访问 /capture。

**预期观察**：
- 使用 vTaskDelay：视频流不受影响，拍照后流畅继续
- 使用 delay：拍照时视频流短暂卡顿（150ms），因为 HTTP 任务被"傻等"阻塞了

### 实验 2：制造帧缓冲泄漏

在 capture_handler 中注释掉 `esp_camera_fb_return(fb);` 这一行。重新编译上传。连续访问 /capture 3 次。

**预期观察**：
- 第 1 次请求：正常
- 第 2 次请求：正常（有 2 块帧缓冲）
- 第 3 次请求：`Camera capture failed`（帧缓冲池耗尽）
- 有时 ESP32 会自动重启（看门狗超时）

### 实验 3：阅读串口日志中的帧率信息

打开串口监视器，访问 /stream。观察串口输出：
```
MJPG: 45231B 82ms (12.2fps), AVG: 78ms (12.8fps)
```
修改 /control?var=framesize&val=8（改为 SVGA），观察帧率变化。
改为 /control?var=framesize&val=4（改为 QVGA），再观察。

**预期观察**：
- UXGA(1600×1200)：帧率最低（约 8-12 fps）
- SVGA(800×600)：帧率中等（约 15-20 fps）
- QVGA(320×240)：帧率最高（约 25-30 fps）

### 实验 4：跟踪静态局部变量的行为

修改 status_handler，在 `static char json_response[1024];` 后添加：
```cpp
static int call_count = 0;
call_count++;
log_i("status_handler called %d times", call_count);
```
多次访问 /status，观察串口输出。

**预期观察**：
- 第 1 次访问：`status_handler called 1 times`
- 第 2 次访问：`status_handler called 2 times`
- ...
- call_count 在多次调用之间保持值 → 证明 static 的"记忆力"

---

## 第九节：自测题

### 自测题 1

**问题**：capture_handler 为什么要用 `vTaskDelay(150 / portTICK_PERIOD_MS)` 而不是 `delay(150)`？

<details>
<summary>点击查看答案</summary>

**参考答案**：
1. capture_handler 运行在 HTTP 任务（FreeRTOS 任务）中
2. delay(150) 会占用 CPU 150ms，阻塞整个 HTTP 任务
3. vTaskDelay(150) 会让 HTTP 任务"睡觉"，调度器可以把 CPU 分配给其他任务
4. 其他任务包括：WiFi 维护任务、视频流任务等
5. 如果 WiFi 维护任务在 150ms 内得不到 CPU，可能导致断线
</details>

### 自测题 2

**问题**：stream_handler 中的 `while(true)` 循环为什么不叫"任务"？

<details>
<summary>点击查看答案</summary>

**参考答案**：
1. 它没有通过 xTaskCreate 显式创建——是 HTTP 服务器库调用的回调函数
2. 但它运行在 FreeRTOS 任务的上下文中（HTTP 任务）
3. 从调度器角度看，它和显式任务的行为完全一样
4. 可以称之为"隐式的 FreeRTOS 任务"
5. while(true) + 阻塞操作 = 任务的结构特征
</details>

### 自测题 3

**问题**：status_handler 中为什么要用 `static char json_response[1024]`？不用 static 会怎样？

<details>
<summary>点击查看答案</summary>

**参考答案**：
用 static：
- 只分配一次，在静态存储区而非栈上
- 节省 HTTP 任务的栈空间（1024 字节）
- 节省"每次分配-释放"的时间开销

不用 static：
- 每次调用都在栈上分配 1024 字节
- HTTP 任务栈通常是 4KB-8KB，1024 字节占很大比例
- 可能导致栈溢出（Stack Overflow）
- 分配和零初始化需要时间
</details>

### 自测题 4

**问题**：为什么 stream_handler 使用独立端口 81？

<details>
<summary>点击查看答案</summary>

**参考答案**：
1. stream_handler 的 while(true) 循环会长期占用 HTTP 连接
2. 如果不分离端口，控制请求（/capture、/control）也会被阻塞
3. 分离后，端口 80 处理短连接请求，端口 81 处理长连接流
4. 这是"任务隔离"的思想
</details>

### 自测题 5

**问题**：reg_handler 中 mask 参数的作用是什么？为什么需要 mask？

<details>
<summary>点击查看答案</summary>

**参考答案**：
mask（位掩码）用于实现"读-改-写"（Read-Modify-Write）操作：
1. 读取寄存器当前值
2. 使用 mask 清除要修改的位
3. 写入新的位值

需要 mask 的原因：
- 一个寄存器中不同位控制不同功能
- 修改某一位时不能影响其他位
- mask 确定了哪些位可以被修改，哪些位保持不变

例如：改亮度（低 4 位）但不影响对比度（高 4 位）→ mask=0x0F
</details>

### 自测题 6

**问题**：cmd_handler 中为什么用 `!strcmp(variable, "framesize")` 而不是 `variable == "framesize"`？

<details>
<summary>点击查看答案</summary>

**参考答案**：
C 语言中，字符串不能用 `==` 比较：
- `"framesize"` 是一个字符数组（const char[]），也是指针
- `==` 比较的是指针地址，而不是字符串内容
- 必须用 strcmp：逐字符比较字符串内容
- strcmp 返回 0 表示相等，所以用 `!strcmp(...)` 来判断

这是 C 语言的经典知识点，也是初学者常犯的错误。
</details>

### 自测题 7

**问题**：bmp_handler 中 `frame2bmp(fb, &buf, &buf_len)` 分配的 buf 放在哪里？为什么必须 free？

<details>
<summary>点击查看答案</summary>

**参考答案**：
buf 放在堆（Heap）上：
1. frame2bmp 内部调用 malloc 在堆上分配内存
2. 堆内存不会在函数返回后自动释放
3. 必须显式调用 free(buf) 归还

如果不 free：
- 每次 /bmp 请求泄漏约 1.4MB（UXGA BMP 文件大小）
- 堆空间很快耗尽
- 系统崩溃

在 RTOS 中，这种泄漏特别危险，因为多个任务共享堆空间。
</details>

---

> **下一章预告**：第九章《startCameraServer() —— 启动所有服务》。我们将看到 12 个 Handler 函数如何通过 URI 注册结构体被"挂载"到 HTTP 服务器上，以及为什么需要两个独立的 HTTP 服务器（端口 80 和 81）。

---

*教材版本：v1.0*
*最后更新：2026 年 5 月 23 日*
