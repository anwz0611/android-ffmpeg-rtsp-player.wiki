# Android API 参考文档 更新时间2026-08-20

本文档介绍 FFmpegStreamPlayer SDK 面向 Android 应用提供的公开 API，包括播放器生命周期、播放配置、事件回调、截图、录制、YUV 数据处理和 RGB 模型输入预处理能力。

---

## 目录

- [一、接入方式](#一接入方式)
- [二、快速开始](#二快速开始)
- [三、StreamPlayer 核心 API](#三streamplayer-核心-api)
- [四、事件回调](#四事件回调)
- [五、StreamConfig 配置项](#五streamconfig-配置项)
- [六、截图功能](#六截图功能)
- [七、录制功能](#七录制功能)
- [八、YUV 数据处理](#八yuv-数据处理)
  - [RGB 预处理（模型输入）](#rgb-预处理模型输入)
- [九、画面变换](#九画面变换)
- [十、状态与统计](#十状态与统计)
- [十一、数据模型](#十一数据模型)

---

## 一、接入方式

常规播放场景使用 `StreamPlayer`：

- 最短接入：`StreamPlayer.play(surfaceView, url)`
- 需要页面销毁时自动释放：`StreamPlayer.play(owner, surfaceView, url)`
- 需要先创建、稍后手动开始：`StreamPlayer.prepare(...)`
- 需要调参：`StreamPlayer.playWithConfig(...)`

默认播放策略为：超低延迟、硬解 `SURFACE_DIRECT`、关闭音频、RTSP TCP、开启 KeepAlive 和断流恢复。

### 1.1 生命周期

- 传入 `LifecycleOwner` 时，播放器会在对应生命周期结束时自动释放
- 不传入 `LifecycleOwner` 时，应用需要在不再播放时调用 `release()`

---

## 二、快速开始

### 2.1 引入依赖

在 `app/build.gradle.kts` 中添加：

```kotlin
dependencies {
    implementation(fileTree(mapOf("dir" to "libs", "include" to listOf("*.aar"))))
}
```

### 2.2 添加权限

在 `AndroidManifest.xml` 中添加：

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

播放网络流只需要 `INTERNET`。截图、录制如果写入应用专属目录，不需要
`WRITE_EXTERNAL_STORAGE`；如果要写入系统相册或公共媒体目录，应使用 MediaStore。
仅面向 Android 9（API 28）及以下并直接写公共外部存储时，才需要按旧版存储规则申请写权限。

### 2.3 最短播放示例

```java
StreamPlayer player = StreamPlayer.play(surfaceView, "rtsp://your-server/stream")
        .setOnPlaybackStarted(videoInfo ->
                Log.i(TAG, "播放成功: " + videoInfo))
        .setOnError((errorCode, errorMessage) ->
                Log.e(TAG, "播放失败: " + errorCode + ", " + errorMessage));
```

### 2.4 绑定 LifecycleOwner

如果页面希望在生命周期结束时自动释放播放器，可以直接传入 `LifecycleOwner`：

```java
StreamPlayer player = StreamPlayer.play(this, surfaceView, "rtsp://your-server/stream");
```

### 2.5 需要调参时再使用 `StreamConfig`

```java
StreamConfig config = new StreamConfig.Builder("rtsp://your-server/stream")
        .video(VideoOptions.software(StreamConfig.SoftwareRenderMode.OPENGL))
        .audio(AudioOptions.enabled())
        .build();

StreamPlayer player = StreamPlayer.playWithConfig(this, surfaceView, config);
```

### 2.6 先创建，稍后再开始播放

适合多宫格、批量预创建、先绑定回调再统一开始的场景：

```java
StreamConfig config = new StreamConfig.Builder("rtsp://your-server/stream")
        .audio(AudioOptions.enabled())
        .build();

StreamPlayer player = StreamPlayer.prepare(this, surfaceView, config)
        .setOnPlaybackStarted(videoInfo ->
                Log.i(TAG, "播放成功: " + videoInfo))
        .setOnError((errorCode, errorMessage) ->
                Log.e(TAG, "播放失败: " + errorCode + ", " + errorMessage));

player.play();
```

### 2.7 RTP 网络流与 RTP 字节注入

静态 RTP Payload Type（例如 RTP/MPEG-TS 的 PT=33）可以直接作为普通地址播放：

```java
StreamPlayer player = StreamPlayer.play(surfaceView, "rtp://0.0.0.0:5004");
```

H.264/H.265 通常使用动态 Payload Type（例如 PT=96），必须由 SDP 描述编码格式。
本地 `.sdp` 文件和内嵌 SDP 均由播放器支持。

如果 RTP 包来自串口、WebSocket 或厂商 SDK，可以使用 `RtpPushSource` 直接提交完整 RTP
datagram（包含 RTP 头，不是单独的 NAL payload）：

```java
// 建议作为页面字段持有，并在播放器释放后 close。
RtpPushSource rtpSource = RtpPushSource.open(
        RtpPushConfig.h264()
                .payloadType(96)
                // 可选；也可以由 RTP 码流周期性携带 SPS/PPS。
                .formatParameters("packetization-mode=1")
                .build());

StreamConfig config = rtpSource.newStreamConfigBuilder()
        .latencyMode(StreamConfig.LatencyMode.ULTRA_LOW_LATENCY)
        .audio(AudioOptions.disabled())
        .build();

StreamPlayer player = StreamPlayer.playWithConfig(this, surfaceView, config);

// 在工作线程等待；就绪后再启动上游回调。
rtpExecutor.execute(() -> {
    try {
        if (rtpSource.awaitReceiverReady(player, 3_000)) {
            startVendorRtpCallbacks();
        } else {
            Log.e(TAG, "RTP 接收端启动超时");
        }
    } catch (InterruptedException interrupted) {
        Thread.currentThread().interrupt();
    }
});

// 每次回调提交一个完整 UDP/RTP 包。
void onRtpPacket(byte[] packet) {
    try {
        rtpSource.pushPacket(packet);
    } catch (IOException error) {
        Log.e(TAG, "提交 RTP 包失败", error);
    }
}

// 页面销毁时：
player.release();
rtpSource.close();
```

也可以提交 `ByteBuffer`；调用不会改变原 buffer 的 `position`：

```java
rtpSource.pushPacket(rtpByteBuffer);
```

`StreamPlayer.isInputReady()` 可用于非阻塞查询；
`RtpPushSource.awaitReceiverReady(player, timeoutMs)` 则适合在工作线程协调启动。
就绪状态由 Native 在 `avformat_open_input()` 成功后发布，不会通过抢占端口来探测。

`RtpPushSource` 内部使用仅限本机的 `127.0.0.1` UDP 通道，把字节交给 FFmpeg 的 RTP/SDP
解复用器。因此 RTP 解包、FU-A/FU 分片重组、STAP/AP 聚合包、时间戳和参数集处理与普通
网络 RTP 完全共用一条链路，数据不会离开设备。即使已经等待就绪，发送端仍应遵循普通 RTP
直播规则，周期性发送参数集和关键帧。乱序缓冲强度取决于延迟模式；
`ULTRA_LOW_LATENCY` 为追求最低延迟，基本关闭 RTP 重排队列。

---

## 三、StreamPlayer 核心 API

### 3.1 创建并开始播放

#### 最短入口

```java
StreamPlayer player = StreamPlayer.play(surfaceView, url);
```

`StreamPlayer.play(String url)` 也有对应重载，但默认配置仍要求 Surface；无 Surface 分析或
后台播放应使用 `StreamConfig` 显式配置 `allowStartWithoutSurface(true)`，再调用
`playWithConfig(config)`。

#### 带生命周期绑定

```java
StreamPlayer player = StreamPlayer.play(owner, surfaceView, url);
```

#### 使用自定义配置

```java
StreamPlayer player = StreamPlayer.playWithConfig(surfaceView, config);
```

或：

```java
StreamPlayer player = StreamPlayer.playWithConfig(owner, surfaceView, config);
```

如果当前场景不需要立即显示画面，也可以只传配置：

```java
StreamPlayer player = StreamPlayer.playWithConfig(owner, config);
```

### 3.2 仅创建，不立即开始播放

```java
StreamPlayer player = StreamPlayer.prepare(surfaceView, config);
```

无 Surface 创建：

```java
StreamPlayer player = StreamPlayer.prepare(config);
```

或：

```java
StreamPlayer player = StreamPlayer.prepare(owner, surfaceView, config);
```

如果配置已经通过 `allowStartWithoutSurface(true)` 明确允许无 Surface 启动，也可以只传配置：

```java
StreamPlayer player = StreamPlayer.prepare(owner, config);
```

说明：

- `prepare(...)` 只创建播放器和播放会话，不会自动开始播放
- 适合先绑定回调、批量创建实例，再由应用统一调用 `play()`
- 传入 `LifecycleOwner` 时，实例仍会在生命周期结束时自动释放

### 3.3 开始播放

```java
player.play();
```

说明：

- 如果播放器已经开始播放，不会重复发起播放操作
- 如果播放器正在执行其他异步操作，本次调用不会发起新的播放操作

### 3.4 停止播放

```java
player.stop();
```

说明：

- `stop()` 会停止播放
- 如果当前同时在录制，录制也会一并停止

### 3.5 切换播放源

```java
player.switchSource("rtsp://your-server/backup-stream");
```

说明：

- 新 URL 不能为空
- 如果传入的 URL 与当前 URL 相同，会直接忽略
- 切换完成后会触发 `setOnSourceChanged(...)`

### 3.6 释放播放器

```java
player.release();
```

说明：

- 调用后播放器不可继续使用
- 可重复调用
- `release()` 会解绑 `SurfaceView`，并释放播放器占用的相关资源

### 3.7 设置音量

默认配置关闭音频。需要声音时，应在创建播放器时启用音频：

```java
StreamConfig config = new StreamConfig.Builder(url)
        .audio(AudioOptions.enabled())
        .build();

StreamPlayer player = StreamPlayer.playWithConfig(this, surfaceView, config);
player.setVolume(0.5f);
```

说明：

- `setVolume()` 只调整已经启用的音频输出，不会启用音频
- 音量范围为 `0.0f ~ 1.0f`
- `0.0f` 表示静音，`1.0f` 表示原始音量
- 超出范围会抛出 `IllegalArgumentException`
- 音频渲染器尚未就绪时会先缓存设置值
- 切流、断流恢复、音频组件重建后，会继续沿用最近一次设置的音量

### 3.8 获取当前音量

```java
float volume = player.getVolume();
```

说明：

- 返回当前 `StreamPlayer` 实例维护的音量值
- 默认值为 `1.0f`
- 返回值不表示音频是否启用；是否启用应读取 `config.getAudioOptions().isEnabled()`

### 3.9 动态挂载预览 Surface

```java
player.attachSurface(surfaceView);
```

说明：

- 适合先进行无界面分析、后续再显示预览画面的场景
- 配置 `allowStartWithoutSurface(true)`，并选择软件解码或硬解 `CPU_FRAME_OPENGL` 后，启动时不要求提供 `Surface`
- 挂载后复用当前流，不需要重新拉流

### 3.10 动态移除预览 Surface

```java
player.detachSurface();
```

说明：

- 适合从“分析 + 预览”回到“纯分析”模式
- 仅移除预览，不会自动停止流
- 与 `setBuiltinRenderEnabled(false)` 不同，这是 surface 绑定层面的切换

### 3.11 YUV 数据导出控制

```java
YuvExportControlHandle handle = player.registerYuvProcessorWithExportControl(processor);
if (handle != null) {
    handle.setOutputFormat(YUVPixelFormat.NV12);
    handle.disableExport();
}
```

说明：

- 适用于按需取帧、低频分析或持续接收 YUV 数据
- SDK 不会自动限制导出帧率；应用可通过单帧请求方法自行控制频率
- `setOutputFormat(...)` 只决定导出的 YUV 布局，不改变频率语义
- `YUV420P` 适用范围最广；`NV12` / `NV21` 适合需要半平面输出的场景
- 如果不需要导出，直接保持 `disableExport()`
- 如果需要持续导出，再切换为 `enableMetadataContinuous()` 或 `enableFrameDataContinuous()`
- 不再使用时先调用 `handle.close()`，再通过 `unregisterYuvProcessor(processor)` 注销处理器

---

## 四、事件回调

`StreamPlayer` 为各类事件提供独立的回调设置方法，应用只需注册所关注的事件。

### 4.1 状态变化

```java
player.setOnStateChanged(state -> {
    Log.i(TAG, "状态: " + state.getStreamStateCode());
});
```

### 4.2 播放开始

```java
player.setOnPlaybackStarted(videoInfo -> {
    if (videoInfo != null) {
        Log.i(TAG, "播放成功: " + videoInfo.width + "x" + videoInfo.height);
    } else {
        Log.i(TAG, "播放成功（当前源没有视频轨）");
    }
});
```

当媒体源不包含视频轨时，`videoInfo` 可能为 `null`。需要同时判断视频轨和音频轨时，使用媒体信息回调：

```java
player.setOnMediaInfoReady(mediaInfo -> {
    Log.i(TAG, "hasVideo=" + mediaInfo.hasVideo +
            ", hasAudio=" + mediaInfo.hasAudio);
});
```

### 4.3 播放停止

```java
player.setOnPlaybackStopped(() -> {
    Log.i(TAG, "播放已停止");
});
```

### 4.4 录制开始

```java
player.setOnRecordingStarted(outputPath -> {
    Log.i(TAG, "录制开始: " + outputPath);
});
```

### 4.5 录制停止

```java
player.setOnRecordingStopped(() -> {
    Log.i(TAG, "录制已停止");
});
```

### 4.6 切流完成

```java
player.setOnSourceChanged((url, videoInfo) -> {
    Log.i(TAG, "切流成功: " + url);
});
```

### 4.7 错误回调

```java
player.setOnError((errorCode, errorMessage) -> {
    Log.e(TAG, "播放器错误: " + errorCode + ", " + errorMessage);
});
```

### 4.8 回调补充说明

- 事件回调不保证在主线程触发；更新 Android View 前，应切换到主线程
- 注册 `setOnStateChanged(...)` 后会立即收到当前状态
- 如果播放器已经开始播放、正在录制、已经取得媒体信息或已有错误，注册对应回调后会立即收到最近一次结果
- 所有 `setOnXxx(...)` 方法都返回 `StreamPlayer`，支持链式调用

---

## 五、StreamConfig 配置项

`StreamConfig` 只在需要调参时使用。最简单场景优先用：

```java
StreamPlayer.play(surfaceView, url);
```

### 5.1 基本示例

```java
StreamConfig config = new StreamConfig.Builder(url)
        .latencyMode(StreamConfig.LatencyMode.LOW_LATENCY)
        .video(VideoOptions.software(
                StreamConfig.SoftwareRenderMode.OPENGL,
                4))
        .audio(AudioOptions.builder()
                .enabled(true)
                .initialBufferMs(80)
                .build())
        .network(NetworkOptions.builder()
                .rtspTransport(StreamConfig.TransportProtocol.TCP)
                .connectTimeoutMs(3000)
                .readTimeoutMs(5000)
                .socketBufferBytes(32768)
                .keepAliveEnabled(true)
                .keepAliveIntervalMs(30000)
                .build())
        .recovery(RecoveryOptions.builder()
                .maxAttempts(3)
                .retryIntervalMs(300)
                .noPacketTimeoutMs(1500)
                .connectTimeoutMs(3000)
                .build())
        .build();
```

### 5.2 常用配置项说明

- `latencyMode(LatencyMode)`：整套播放策略的首选入口。
  - `ULTRA_LOW_LATENCY`：约 1 帧队列，只保留最新待播数据，积极追帧；延迟最低，默认值
  - `LOW_LATENCY`：约 3 帧队列，明显落后时追帧，兼顾延迟和抗抖动
  - `SMOOTH`：约 6 帧队列，不主动丢晚帧，流畅优先
- `video(VideoOptions)`：以一个配置项同时选择解码方式与对应渲染模式，避免产生无效搭配。
  - `VideoOptions.hardware(SURFACE_DIRECT)`：硬件解码并直接输出到 Surface；默认模式，处理开销最低
  - `VideoOptions.hardware(OPENGL_TEXTURE)`：硬件解码并使用 OpenGL 纹理渲染；适合 GPU 后处理和 YUV 观察
  - `VideoOptions.hardware(CPU_FRAME_OPENGL)`：硬件解码并通过 CPU 帧进行 OpenGL 渲染；支持无 Surface 启动
  - `VideoOptions.software(OPENGL)`：软解 + OpenGL
  - `VideoOptions.software(SURFACE)`：软解 + Surface
  - `VideoOptions.software(renderMode, decodeThreads)`：显式指定软解线程；`0` 表示 SDK 自动选择
- `audio(AudioOptions)`：音频开关、初始化缓冲与主时钟策略。默认 `AudioOptions.disabled()`。
  - `AudioOptions.enabled()`：启用音频，默认初始化缓冲为 60ms
  - `AudioOptions.disabled()`：关闭音频，也是 `StreamConfig` 默认值
  - `AudioOptions.builder()`：默认启用音频、`clockPolicy=AUTO`、`initialBufferMs=60ms`；可继续设置 `enabled(...)`、`clockPolicy(...)` 和 `initialBufferMs(...)`
  - `AudioOptions.builder().clockPolicy(...)`：可选 `AUTO / AUDIO_MASTER / VIDEO_MASTER`
  - `initialBufferMs` 有效范围为 `20..1000`
- `network(NetworkOptions)`：RTSP 传输、连接/读取超时、socket 缓冲、KeepAlive 和 HTTP(S) 代理。
  - RTSP 公开传输协议为 `TCP / UDP / MULTICAST`，默认 `TCP`
  - 配置 HTTP(S) 代理后，RTSP 自动使用 HTTP(S) 隧道
  - `connectTimeoutMs / readTimeoutMs` 默认均为 3000ms，有效范围为 `500..60000`
  - `socketBufferBytes` 默认 8192，有效范围为 `512..4194304`
  - `keepAliveIntervalMs` 默认 30000ms，有效范围为 `1000..300000`
  - `proxy(url, username, password)`：设置 HTTP(S) 代理；不需要身份认证时，用户名和密码均传 `null`。用户名和密码必须同时存在或同时为空
  - 代理只接受 `http://`、`https://` 或不带协议的 `host:port`；账号和密码必须同时提供
- `recovery(RecoveryOptions)`：断流恢复策略、最大尝试次数、重试间隔、无包阈值和单次恢复连接超时；使用 `RecoveryOptions.disabled()`、`limited(n)` 或 `infinite()` 明确选择策略。
- `allowStartWithoutSurface(boolean)`：允许无 Surface 启动；支持软解或硬解 `CPU_FRAME_OPENGL`，不支持硬解 `SURFACE_DIRECT` / `OPENGL_TEXTURE`。

补充说明：

- 默认配置为：`ULTRA_LOW_LATENCY` + 硬解 `SURFACE_DIRECT` + 关闭音频 + RTSP TCP + KeepAlive + 断流恢复
- 延迟模式会统一调整解码、数据缓冲、帧队列、晚帧处理和时钟策略，一般不需要逐项调节
- 解码与渲染通过 `VideoOptions.hardware(...)` / `VideoOptions.software(...)` 一次性组合，不能混用硬解和软解的渲染模式
- `VideoOptions.software(renderMode, decodeThreads)` 的线程数范围为 `0..64`；`0` 才表示 SDK 自动选择
- 配置代理时，RTSP 实际传输会切换成 HTTP(S) 隧道，`rtspTransport(...)` 不再决定 UDP/TCP
- 如果软解性能不足或网络抖动导致超低延迟模式下频繁丢帧、画面卡顿，可先切换到 `LOW_LATENCY`；仍不稳定时再切换到 `SMOOTH`。缓冲越多，播放越平稳，但端到端延迟也会相应增加
- 如需“硬解 + OpenGL + 低延迟显示”，推荐：

```java
new StreamConfig.Builder(url)
        .video(VideoOptions.hardware(StreamConfig.HardwareRenderMode.OPENGL_TEXTURE))
        .latencyMode(StreamConfig.LatencyMode.ULTRA_LOW_LATENCY)
        .build();
```

- `setBuiltinRenderEnabled(false)` 是运行时渲染开关，不代表播放器可以在无 Surface 条件下启动

### 5.3 无 Surface 分析示例

```java
StreamConfig config = new StreamConfig.Builder(url)
        .video(VideoOptions.software())
        .audio(AudioOptions.disabled())
        .allowStartWithoutSurface(true)
        .build();

StreamPlayer player = StreamPlayer.prepare(this, config);

IYUVFrameProcessor processor = new IYUVFrameProcessor() {
    @Override
    public YUVProcessMode getProcessMode() {
        return YUVProcessMode.OBSERVE_ONLY;
    }

    @Override
    public YUVProcessResult onProcessFrame(YUVFrameInfo frame) {
        Log.i(TAG, "分析帧: " + frame.width + "x" + frame.height);
        return YUVProcessResult.passthrough();
    }
};

if (!player.registerYuvProcessor(processor)) {
    throw new IllegalStateException("YUV processor registration failed");
}
player.play();

player.attachSurface(surfaceView);   // 需要预览时再挂载
player.detachSurface();              // 回到纯分析模式
```

### 5.4 断流恢复相关参数

- `RecoveryOptions.disabled()`
  禁用自动断流恢复。发生断流后直接进入错误状态，由业务决定是否重新播放。
- `RecoveryOptions.limited(int maxAttempts)`
  有限恢复策略，`maxAttempts` 表示一次恢复事务中实际执行的最大恢复尝试次数。
- `RecoveryOptions.infinite()`
  无限守护策略。对网络超时、EOF、无包和短暂播放停滞持续恢复，直到 `stop()` 或 `release()`。
- `RecoveryOptions.builder().mode(RecoveryOptions.Mode)`
  可选 `DISABLED`、`LIMITED`、`INFINITE`。使用 `maxAttempts(n)` 时会自动切换为 `LIMITED`，使用 `maxAttempts(-1)` 时切换为 `INFINITE`。
- `maxAttempts(int)`
  `1..20` 表示有限尝试次数；`-1` 表示无限守护。
- `retryIntervalMs(int)`
  两次恢复之间的等待时间。
- `noPacketTimeoutMs(int)`
  连续无包多久判定为坏流。
- `connectTimeoutMs(int)`
  单次恢复连接等待上限。

默认值：

- `mode=INFINITE`
- `maxAttempts=-1`
- `retryIntervalMs=300`
- `noPacketTimeoutMs=1500`
- `connectTimeoutMs=3000`

参数边界：

- `maxAttempts`：`-1` 或 `1..20`
- `retryIntervalMs`：`50..10000`
- `noPacketTimeoutMs`：`200..30000`
- `connectTimeoutMs`：`500..30000`，并且不能小于 `noPacketTimeoutMs`

---

## 六、截图功能

### 6.1 最简单截图

```java
player.captureFrame(result -> {
    Log.i(TAG, "截图成功: " + result.getWidth() + "x" + result.getHeight());
});
```

### 6.2 使用自定义截图请求

```java
FrameCaptureRequest request = new FrameCaptureRequest.Builder()
        .targetWidth(960)
        .quality(90)
        .timeoutMs(2000)
        .imageFormat(FrameCaptureRequest.ImageFormat.JPEG)
        .outputPath(new File(
                context.getExternalFilesDir(Environment.DIRECTORY_PICTURES),
                "capture_01.jpg").getAbsolutePath())
        .returnBytes(false)
        .returnBitmap(false)
        .build();

player.captureFrame(request, result -> {
    Log.i(TAG, "截图成功: " + result.getOutputPath());
});
```

应用应处理 `getExternalFilesDir(...)` 返回 `null` 的情况，或改用始终可用的 `context.getFilesDir()`。

### 6.3 同时处理成功和失败

```java
player.captureFrame(
        request,
        result -> Log.i(TAG, "截图成功"),
        (errorCode, errorMessage) ->
                Log.e(TAG, "截图失败: " + errorCode + ", " + errorMessage)
);
```

### 6.4 `FrameCaptureRequest` 常用字段

- `targetWidth(int)`
  目标宽度，传 `0` 表示自动按原视频尺寸计算。
- `targetHeight(int)`
  目标高度，传 `0` 表示自动按原视频尺寸计算。
- `quality(int)`
  编码质量，范围 `1~100`。
- `timeoutMs(int)`
  截图超时时间，有效范围 `100..15000`，默认 1500ms。
- `outputPath(String)`
  输出文件路径。
- `returnBitmap(boolean)`
  是否返回 `Bitmap`。
- `returnBytes(boolean)`
  是否返回图片字节数组。
- `imageFormat(ImageFormat)`
  图片格式，支持 `JPEG / PNG`。

默认值为：`targetWidth=0`、`targetHeight=0`（按源尺寸）、`quality=92`、`timeoutMs=1500ms`、
`imageFormat=JPEG`、`returnBytes=true`、`returnBitmap=false`、`outputPath=null`。
`targetWidth/targetHeight` 必须大于等于 `0`，`quality` 范围为 `1..100`，`timeoutMs` 范围为
`100..15000ms`。`outputPath`、`returnBytes`、`returnBitmap` 至少要提供一个输出目标。

### 6.5 `FrameCaptureResult` 常用字段

- `getWidth() / getHeight()`
  截图尺寸。
- `getTimestampMs()`
  截图时间，毫秒。
- `getFramePtsNs()`
  帧时间戳，纳秒。
- `getOutputPath()`
  输出路径。
- `getImageBytes()`
  图片字节数组。
- `getBitmap()`
  返回的位图。
- `hasBitmap()`
  返回结果是否包含尚未回收的 `Bitmap`。
- `getCaptureBackend()`
  截图后端，可能为 `OPENGL_FBO / SOFTWARE_CPU / PIXEL_COPY / UNKNOWN`。
- `getCaptureMode()`
  截图模式，可能为 `NATIVE_PIPELINE / PIXEL_COPY`。
- `recycleBitmap()`
  主动释放 Bitmap 内存。

### 6.6 截图错误

推荐入口 `StreamPlayer.captureFrame(...)` 的失败回调类型是
`StreamPlayer.OnErrorListener`，收到的是 `StreamErrorCode` 和错误文本：

```java
player.captureFrame(request, result -> {
    // success
}, (errorCode, errorMessage) -> {
    Log.e(TAG, "capture failed: " + errorCode + ", " + errorMessage);
});
```

应用应根据 `StreamErrorCode` 判断错误类型，并将错误文本用于日志记录或用户提示。

### 6.7 使用建议

- 若仅需落盘，建议使用 `returnBytes(false)` 和 `returnBitmap(false)`，降低 Java 堆峰值
- 高分辨率设备建议显式设置 `targetWidth`
- `Bitmap` 如果不再使用，建议调用 `result.recycleBitmap()`

---

## 七、录制功能

### 7.1 开始录制

```java
File outputFile = new File(
        context.getExternalFilesDir(Environment.DIRECTORY_MOVIES),
        "record.mp4");
player.startRecording(outputFile.getAbsolutePath());
```

应用同样应处理 `getExternalFilesDir(...)` 返回 `null` 的情况。

可配合事件监听：

```java
player.setOnRecordingStarted(outputPath -> {
    Log.i(TAG, "录制开始: " + outputPath);
});
```

### 7.2 停止录制

```java
player.stopRecording();
```

可配合事件监听：

```java
player.setOnRecordingStopped(() -> {
    Log.i(TAG, "录制停止");
});
```

### 7.3 录制补充说明

- 已经处于录制状态时，再次调用 `startRecording()` 不会启动第二个录制任务
- `outputPath` 应指向应用有写权限的完整文件路径；写入公共媒体目录应使用 MediaStore，或由应用自行迁移文件
- 如果调用 `stop()`，当前播放会话的录制也会一并停止
- 如果调用 `release()`，录制状态也会被清理

---

## 八、YUV 数据处理

> YUV 数据处理能力按视频模式分为以下几类：
> 1. 软件解码：支持 `OBSERVE_ONLY / PROCESS_AND_RENDER / CUSTOM_RENDER_ONLY / IAsyncYUVProcessor`，并支持导出控制
> 2. 硬解 `OPENGL_TEXTURE`：支持 `OBSERVE_ONLY / IAsyncYUVProcessor`，并支持导出控制
> 3. 硬解 `CPU_FRAME_OPENGL`：提供 CPU 帧输出，可注册 YUV 处理器并使用导出控制；适合无 Surface 分析或需要硬解后 CPU/GPU 处理的场景
> 4. 硬解 `SURFACE_DIRECT`：不提供 CPU 可访问的 YUV 数据
>
> 补充说明：
> - `VideoOptions.hardware(OPENGL_TEXTURE)` 支持将画面转换为 CPU 可访问的 YUV 数据；默认格式为 `YUV420P`，导出控制句柄还可请求 `NV12 / NV21`
> - 硬解 `OPENGL_TEXTURE` 的 YUV 回调会增加 GPU 到 CPU 的数据传输和像素格式转换开销
> - 软件解码、硬解 `OPENGL_TEXTURE` 和硬解 `CPU_FRAME_OPENGL` 均支持导出控制；调用 `disableExport()` 后，处理器不再收到 YUV 导出数据
> - `PROCESS_AND_RENDER` / `CUSTOM_RENDER_ONLY` 仅支持软件解码
> - `IAsyncYUVProcessor` 支持软件解码；在 `VideoOptions.hardware(OPENGL_TEXTURE)` 下也可用于异步观察分析
> - `VideoOptions.hardware(CPU_FRAME_OPENGL)` 可提供 CPU 帧回调；它不是 `SURFACE_DIRECT` 直出链路
> - 硬解 `SURFACE_DIRECT` 不支持 YUV 处理回调

### 8.1 注册处理器

```java
IYUVFrameProcessor processor = new IYUVFrameProcessor() {
    @Override
    public int getPriority() {
        return 100;
    }

    @Override
    public YUVProcessMode getProcessMode() {
        return YUVProcessMode.OBSERVE_ONLY;
    }

    @Override
    public YUVProcessResult onProcessFrame(YUVFrameInfo frame) {
        return YUVProcessResult.passthrough();
    }
};

boolean success = player.registerYuvProcessor(processor);
```

### 8.1.1 注册处理器并获取导出控制句柄

如果应用需要按需获取帧数据或控制导出频率，应使用带导出控制句柄的注册方法：

```java
YuvExportControlHandle handle = player.registerYuvProcessorWithExportControl(processor);
if (handle != null) {
    handle.setOutputFormat(YUVPixelFormat.NV12);
    handle.disableExport();
}
```

说明：

- `registerYuvProcessorWithExportControl(...)` 返回 `YuvExportControlHandle`
- 新建句柄初始就是 `DISABLED`；`disableExport()` 可显式恢复为不导出状态
- `enableMetadataContinuous()` 表示持续导出帧元数据
- `enableFrameDataContinuous()` 表示持续导出完整 YUV 帧数据
- `requestNextMetadata()` 表示只请求下一帧的元数据
- `requestNextFrameData()` 表示只请求下一帧的完整 YUV 数据
- `setOutputFormat(YUVPixelFormat format)` 表示设置该导出句柄期望收到的 YUV 输出布局
- `close()` 会关闭该导出控制句柄
- `close()` 不等同于注销处理器；完整清理还需要 `unregisterYuvProcessor(processor)`
- 句柄关闭后，不应再继续调用其导出控制方法

补充说明：

- 上述方法只设置导出模式与输出格式，不提供自动帧率限制
- 应用如需 1fps、5fps、10fps 等固定频率，可定时调用 `requestNextFrameData()` / `requestNextMetadata()`
- `setOutputFormat(...)` 会影响 YUV 数据转换和内存开销：
  - 硬解 `OPENGL_TEXTURE` 下，请求 `NV12` 可减少 U、V 平面拆分开销
  - 请求 `YUV420P` 时，输出三个独立的 Y、U、V 平面
  - 请求 `NV21` 时，会输出 VU 交错布局
- 同一播放器存在多个导出句柄且格式要求不一致时，SDK 统一输出 `YUV420P`

### 8.1.2 使用单帧请求控制导出频率

如需按 1fps、5fps 等固定频率导出，应用可以定时请求下一帧数据：

示例：

```java
private final Handler yuvHandler = new Handler(Looper.getMainLooper());
private YuvExportControlHandle yuvHandle;
private final Runnable requestYuvOnce = new Runnable() {
    @Override
    public void run() {
        if (yuvHandle != null && !yuvHandle.isClosed()) {
            yuvHandle.requestNextFrameData();
        }
        yuvHandler.postDelayed(this, 200L); // 5fps
    }
};

yuvHandle = player.registerYuvProcessorWithExportControl(processor);
if (yuvHandle != null) {
    yuvHandle.setOutputFormat(YUVPixelFormat.NV12);
    yuvHandle.disableExport();
    yuvHandler.post(requestYuvOnce);
}
```

单帧请求适合：

- AI 低频分析
- 按需保存单帧 YUV 数据
- 控制 1fps / 5fps / 10fps 导出时的数据转换和内存开销

如果应用更关注数据处理效率，建议优先评估 `YUVPixelFormat.NV12`。

### 8.2 注销处理器

```java
handle.close();
boolean success = player.unregisterYuvProcessor(processor);
```

使用 `registerYuvProcessorWithExportControl(...)` 时，应同时保留 processor 和 handle，
关闭句柄后再注销 processor。播放器 `release()` 时会统一清理相关资源。

### 8.3 清空全部处理器

```java
player.clearYuvProcessors();
```

### 8.4 处理模式

#### `OBSERVE_ONLY`

适合 AI 分析、统计、截图辅助等只读场景：

```java
return YUVProcessResult.passthrough();
```

支持范围：

- 软件解码：支持
- 硬解 + `OPENGL_TEXTURE`：支持
- 硬解 + `CPU_FRAME_OPENGL`：支持
- 硬解 + `SURFACE_DIRECT`：不支持，注册会返回 `false` / `null`

#### `PROCESS_AND_RENDER`

适合滤镜、美颜、水印等处理后再渲染的场景：

```java
return YUVProcessResult.renderProcessed(processedY, processedU, processedV);
```

如果输出带 stride/padding，或处理后尺寸、像素格式发生变化，使用显式描述符重载：

```java
return YUVProcessResult.renderProcessed(
        frame.width,
        frame.height,
        frame.yStride,
        frame.uvStride,
        frame.format,
        processedY,
        processedU,
        processedV
);
```

要求：

- 输出缓冲区必须由 `ByteBuffer.allocateDirect(...)` 创建
- 支持的输出格式为 `YUV420P / NV12 / NV21`
- 该模式仅支持软件解码；硬件解码不会使用处理后的数据替换显示画面

#### `CUSTOM_RENDER_ONLY`

适合完全自定义渲染，跳过内置渲染：

```java
return YUVProcessResult.skipRender();
```

支持范围：

- 软件解码：支持
- 硬件解码：不会关闭默认画面输出

### 8.5 异步处理器

耗时操作可以实现 `IAsyncYUVProcessor`：

```java
IAsyncYUVProcessor asyncProcessor = new IAsyncYUVProcessor() {
    private final AtomicLong asyncSubmitted = new AtomicLong();

    @Override
    public int getPriority() {
        return 20;
    }

    @Override
    public YUVProcessMode getProcessMode() {
        return YUVProcessMode.OBSERVE_ONLY;
    }

    @Override
    public YUVProcessResult onProcessFrame(YUVFrameInfo frame) {
        // IAsyncYUVProcessor 仍要求实现此方法；异步处理时不会调用
        return YUVProcessResult.passthrough();
    }

    @Override
    public CompletableFuture<YUVProcessResult> processFrameAsync(YUVFrameInfo frame) {
        asyncSubmitted.incrementAndGet();
        return CompletableFuture.supplyAsync(() -> {
            return YUVProcessResult.passthroughWithMetadata("done");
        });
    }

    @Override
    public long getAsyncTimeout() {
        return 2000;
    }
};

player.registerYuvProcessor(asyncProcessor);
```

说明：

- 异步处理器通过 `processFrameAsync()` 接收帧，不会额外触发 `onProcessFrame()`
- 由于接口继承关系，仍需实现 `onProcessFrame()`，但异步处理时不会调用它
- 如需统计异步提交次数，应在 `processFrameAsync()` 内计数，而不是依赖 `onProcessFrame()`
- `processFrameAsync()` 在独立线程执行
- 传入的 `frame` 是独立帧副本，可以跨线程持有
- 可通过 `getSnapshotCopyMode()` 控制复制范围，例如只复制亮度平面
- 异步任务超时后会被标记为失败，后续结果不再生效
- 软件解码、硬解 `OPENGL_TEXTURE` 和硬解 `CPU_FRAME_OPENGL` 均支持异步观察分析；异步处理结果不会替换硬件解码的显示画面
- 没有有效的导出请求时，SDK 不会为处理器生成 YUV 帧数据

补充：

- 软件解码、硬解 `OPENGL_TEXTURE` 和硬解 `CPU_FRAME_OPENGL` 均支持相同的导出控制方法
- `disableExport()` / `requestNextFrameData()` / `enableFrameDataContinuous()` 并不只针对硬解
- `setOutputFormat(...)` 同时适用于软件解码和硬解 `OPENGL_TEXTURE`；回调中的 `YUVFrameInfo.format` 表示实际输出格式

### 8.6 内置渲染控制

```java
player.setBuiltinRenderEnabled(false);
boolean enabled = player.isBuiltinRenderEnabled();
int count = player.getYuvProcessorCount();
```

说明：

- `setBuiltinRenderEnabled(false)` 主要用于软件解码下的 `CUSTOM_RENDER_ONLY`
- 硬件解码模式下，该设置不会关闭硬件解码器的默认画面输出

### 8.7 按需导出建议

仅在需要时获取一帧 YUV 数据，可以减少持续导出带来的性能开销：

- 平时 `disableExport()`
- 注册后先 `setOutputFormat(YUVPixelFormat.NV12)`
- 需要数据时调用 `requestNextFrameData()`
- 完成一次回调后会自动恢复为不导出状态

这种方式适合按需保存、低频分析和离线处理。需要连续接收每一帧时，使用 `enableFrameDataContinuous()`。

### 8.8 `YUVFrameInfo` 常用字段

- `streamId`
- `width / height`
- `yStride / uvStride`
- `pts`
- `frameIndex`
- `format`
- `yBuffer / uBuffer / vBuffer`

注意：

- 请求完整帧数据时，`yBuffer/uBuffer/vBuffer` 为直接缓冲区；只导出元数据时这些字段可能为空，处理器不应读取
- 同步 `IYUVFrameProcessor` 的 buffer 仅在 `onProcessFrame()` 回调期间有效；需要长期持有时请复制数据或调用 `convertTo(...)`
- 异步 `IAsyncYUVProcessor` 收到的是异步专用快照，可跨线程持有，但仍应遵守 `YUVSnapshotCopyMode` 对复制范围的约束
- 使用 `registerYuvProcessor(...)` 注册时，默认持续导出 `YUV420P`
- 使用导出控制句柄时，输出格式由 `setOutputFormat(YUV420P/NV12/NV21)` 指定；多个句柄的格式要求不一致时统一输出 `YUV420P`

### 8.9 YUV 统计

```java
YuvPerformanceStats perfStats = player.getYuvPerformanceStats();
YuvMemoryStats memoryStats = player.getYuvMemoryStats();
player.resetYuvPerformanceStats();
```

`YuvPerformanceStats` 字段：

- `totalFramesProcessed`
- `totalJniCalls`
- `avgProcessingTimeMs`
- `maxProcessingTimeMs`
- `asyncTasksSubmitted`
- `asyncTasksCompleted`
- `asyncTasksFailed`
- `asyncTasksDropped`
- `asyncQueueDepth`
- `asyncSnapshotsCreated`
- `snapshotBytesCopied`
- `renderProcessedFrames`
- `jniTransientWrappersCreated`
- `jniOwnedWrappersCreated`

`YuvMemoryStats` 字段：

- `bufferPoolSize`
- `totalMemory`

### RGB 预处理（模型输入）

RGB 预处理用于把视频帧转换为模型通常需要的 `RGB888` 或 `BGR888` 输入，并完成尺寸变换、
letterbox 和 padding。Tensor layout、dtype、归一化、量化和模型推理不属于 SDK 的 RGB
预处理范围，应由模型适配器自行处理。

#### 注册 RGB 处理器

每个流最多注册一个 RGB 处理器。生产代码推荐使用带生命周期句柄的接口：

RGB 预处理与 YUV 数据导出共用同一授权能力。调用注册接口前，SDK 会执行授权检查；未授权
时注册失败（`registerRgbProcessor(...)` 返回 `false`，
`registerRgbProcessorHandle(...)` 返回 `null`），同时记录与 YUV 导出相同的授权错误。播放、
预览和不读取帧数据的普通渲染不受该 RGB/YUV 数据授权门禁影响。

```java
RgbPreprocessConfig config = RgbPreprocessConfig.builder()
        .size(640, 640)
        .resizeMode(RgbPreprocessConfig.ResizeMode.LETTERBOX)
        .padding(114, 114, 114)
        .outputFormat(RgbPreprocessConfig.PixelFormat.RGB888)
        .outputOrder(RgbPreprocessConfig.PixelOrder.RGB)
        .mode(RgbPreprocessConfig.Mode.GPU)
        .processMode(RgbPreprocessConfig.ProcessMode.SYNC)
        .build();

RgbRegistrationHandle rgbHandle = player.registerRgbProcessorHandle(
        config,
        frame -> {
            // frame.data 是 RGB888 DirectByteBuffer，只在本次回调期间有效。
            ByteBuffer modelInput = frame.data.duplicate();
            runModel(modelInput, frame.width, frame.height, frame.stride);
        });

if (rgbHandle == null) {
    throw new IllegalStateException("RGB processor registration failed");
}

// 播放器或模型不再使用 RGB 时：
rgbHandle.close();
```

也可以使用 `registerRgbProcessor(config, processor)`，但应用必须自行调用
`unregisterRgbProcessor(processor)`。注销时已经开始执行的同步/GPU 回调会自然返回，不能依赖
注销立即中断回调。

#### 解码路径与 RGB 后端

| 解码/渲染模式 | `Mode.CPU` | `Mode.GPU` | 说明 |
| --- | --- | --- | --- |
| 软件解码 | 支持 | 不支持 | CPU 路径使用可读的 YUV/AVFrame |
| 硬解 `CPU_FRAME_OPENGL` | 支持 | 不支持 | 硬解帧先进入 CPU 可读帧路径 |
| 硬解 `OPENGL_TEXTURE` | 不支持 | 支持 | 在渲染线程中使用外部纹理、FBO 和 GPU shader |
| 硬解 `SURFACE_DIRECT` | 不支持 | 不支持 | 没有 SDK 可读的帧输入 |

`StreamPlayer.registerRgbProcessor(...)` 会在注册时检查上述组合；不支持的组合返回
`false`，`registerRgbProcessorHandle(...)` 返回 `null`。硬解 `OPENGL_TEXTURE` 必须使用
`Mode.GPU`，不能隐式回退到 CPU RGB。

#### 配置项

- `size(width, height)`：目标输出尺寸，宽高必须为正数；默认 `640x640`
- `resizeMode(STRETCH)`：拉伸到目标尺寸
- `resizeMode(LETTERBOX)`：保持宽高比，在 `padding(...)` 指定的颜色上加边框
- `outputFormat(RGB888/BGR888)`：每像素 3 字节；必须与 `outputOrder(RGB/BGR)` 匹配
- `padding(r, g, b)`：letterbox 填充颜色，范围为 `0..255`
- `mode(CPU/GPU)`：选择预处理后端，具体可用后端由解码模式决定
- `processMode(SYNC/ASYNC)`：CPU 路径的回调交付方式；GPU 路径已经在渲染线程完成 shader
  和 readback，`ASYNC` 只影响结果交付，不会把 GPU 计算迁移到 CPU worker
- `outputStrideAlignment(...)`：CPU 路径可按需要设置；GPU RGB 当前要求为 `1`，否则
  `build()` 会抛出 `IllegalArgumentException`
- `queueCapacity(1..8)` 与 `dropPolicy(...)`：仅对 CPU `ASYNC` 结果队列生效
- `explicitStaging(...)`：控制 CPU 路径是否允许显式 staging；不改变 GPU shader 的执行位置

#### 回调数据与生命周期

`RgbFrameInfo` 常用字段包括：

- `width / height`：RGB 输出尺寸
- `stride`：每行字节数；RGB888/BGR888 且 alignment 为 1 时通常为 `width * 3`
- `size`：有效 RGB 字节数
- `formatValue`：`0=RGB888`、`1=BGR888`
- `orderValue`：`0=RGB`、`1=BGR`
- `scale / resizedWidth / resizedHeight / padLeft / padTop`：letterbox 的缩放和边框信息
- `pts / frameIndex`：源帧时间戳和序号
- `data`：瞬时 DirectByteBuffer

`data` 只在 `onProcessFrame()` 回调期间有效。模型需要异步持有数据时，应在回调内复制到
自己的 buffer；不能把 `ByteBuffer` 或底层 native 内存保存到回调之外。`copyData()` 可用于
生成 `byte[]`，但会产生一次额外复制。

#### GPU RGB 的设备兼容与安全回退

硬解 `OPENGL_TEXTURE + Mode.GPU` 依赖 EGL OpenGL ES 3、外部纹理扩展、shader 编译/link、
FBO 和 GPU readback。SDK 会在渲染线程创建 RGB shader program，并在真正调用
`glUniform*()` 前确认 program 和 uniform location 有效。

某些设备或驱动可能不支持该 GPU RGB 能力。此时 SDK 会禁用 RGB GPU 预处理并保留主预览
链路，不会把 `glUniform*()` 调用发送到未绑定的 program，也不会因为该可选功能导致播放器
崩溃。应用应通过注册结果、RGB 回调数量和性能统计判断 RGB 是否实际可用；如果业务必须拿到
RGB 数据，应在能力探测失败时选择软件解码或硬解 `CPU_FRAME_OPENGL`，再注册 `Mode.CPU`。

GPU RGB 预处理使用单个受控的 FBO/PBO/fence readback 槽位。当前 GPU readback 尚未完成时，
新帧可能被丢弃，以避免隐式 GPU 同步；这属于低延迟设计，不代表播放器主画面丢帧。

#### RGB 性能统计

```java
RgbPerformanceStats stats = player.getRgbPerformanceStats();
Log.i(TAG, "RGB submitted=" + stats.submitted
        + ", completed=" + stats.completed
        + ", failed=" + stats.failed
        + ", dropped=" + stats.dropped
        + ", outputBytes=" + stats.outputBytes);
```

统计字段：

- `submitted / completed / failed`：提交、成功交付和失败的帧数
- `backendUnavailable`：CPU 处理路径因后端不可用而拒绝处理的次数
- `dropped`：CPU 异步队列溢出丢弃的任务数；GPU readback 槽位丢帧不一定计入此字段
- `queueDepth`：当前 CPU 异步队列深度
- `conversionTimeUs`：CPU `libswscale` 转换累计耗时；GPU shader 时间不计入此字段
- `outputBytes`：已交付的 RGB 字节数

处理器注销后，`getRgbPerformanceStats()` 返回全零快照；需要长期观察时应在句柄关闭前读取
并保存统计结果。

---

## 九、画面变换

> 注意：画面变换功能通常要求软件解码模式。
> 即在创建播放器时使用 `video(VideoOptions.software(...))`。

画面变换通过 `VideoTransformManager` 设置，并使用 `player.getStreamId()` 指定目标播放器：

### 9.1 旋转

```java
VideoTransformManager.setRotation(
        player.getStreamId(),
        VideoTransformManager.Rotation.ROTATION_90
);
```

或：

```java
VideoTransformManager.setRotationDegrees(player.getStreamId(), 180);
```

### 9.2 镜像与翻转

```java
VideoTransformManager.setMirrorHorizontal(player.getStreamId(), true);
VideoTransformManager.setFlipVertical(player.getStreamId(), true);
```

### 9.3 缩放模式

```java
VideoTransformManager.setScaleType(
        player.getStreamId(),
        VideoTransformManager.ScaleType.CENTER_CROP
);
```

### 9.4 电子放大

```java
VideoTransformManager.setZoom(player.getStreamId(), 2.0f, 0.5f, 0.5f);
```

### 9.5 重置变换

```java
VideoTransformManager.resetTransform(player.getStreamId());
```

### 9.6 OSD 与便捷切换

```java
VideoTransformManager.setChannelName(player.getStreamId(), "一楼大厅");
VideoTransformManager.setShowTimestamp(player.getStreamId(), true);
VideoTransformManager.setShowRecordingIndicator(player.getStreamId(), true);
VideoTransformManager.setAlarmBlink(player.getStreamId(), false);

VideoTransformManager.Rotation rotation =
        VideoTransformManager.rotateNext(player.getStreamId());
boolean mirrored = VideoTransformManager.toggleMirror(player.getStreamId());
boolean flipped = VideoTransformManager.toggleFlip(player.getStreamId());
```

`setZoom(...)` 会将放大倍数限制在 `0.5..8.0`，中心点限制在 `0.0..1.0`；旋转角度通过
`setRotationDegrees(...)` 按区间映射到 `0/90/180/270`，不是任意角度旋转。

---

## 十、状态与统计

### 10.1 获取状态快照

```java
PlayerStateSnapshot state = player.getState();
```

常用方法：

- `getStreamId()`
- `isCreated()`
- `isReleased()`
- `hasSurface()`
- `isPlaying()`
- `isRecording()`
- `isOperationPending()`
- `getStreamStateCode()`
- `getLastErrorCode()`
- `getLastErrorMessage()`
- `getCurrentUrl()`
- `getLastMediaInfo()`
- `getLastVideoInfo()`
- `getVolume()`

### 10.2 常用快捷查询

```java
boolean created = player.isCreated();
boolean playing = player.isPlaying();
boolean recording = player.isRecording();
boolean released = player.isReleased();
int streamId = player.getStreamId();
```

### 10.3 获取播放统计

```java
String stats = player.getStreamStats();
```

播放器尚未创建完成或已经释放时，返回值可能为 `null`。

JSON 中的 `recovery` 对象包含恢复运行时信息：

```json
{
  "recovery": {
    "attempt_count": 2,
    "success_count": 4,
    "last_error_code": 5,
    "next_backoff_ms": 1200
  }
}
```

推荐使用强类型接口读取恢复统计：

```java
RecoveryStats recovery = player.getRecoveryStats();
if (recovery != null) {
    Log.d(TAG, "恢复次数=" + recovery.attemptCount
            + ", 成功次数=" + recovery.successCount
            + ", 最近错误=" + recovery.lastErrorCode
            + ", 下次退避=" + recovery.nextBackoffMs + "ms");
}
```

`RecoveryStats` 字段说明：

- `attemptCount`：当前恢复事务已执行的实际尝试次数。
- `successCount`：当前播放会话累计恢复成功次数。
- `lastErrorCode`：最近一次恢复错误对应的 native `ErrorCode` 数值。
- `nextBackoffMs`：下一次恢复前的等待时间；不在退避等待时为 `0`。

明确不可恢复的错误不会进入无限重试，包括鉴权失败（HTTP 401/403）、参数错误、流不存在、格式/编码不支持和资源分配失败。

### 10.4 进程级运行时方法

```java
StreamPlayerRuntime.setLogLevel(level);
StreamPlayerRuntime.enableLogging(true);
StreamPlayerRuntime.onAppBackground();
StreamPlayerRuntime.onAppForeground();
```

日志和应用前后台通知对进程内的全部播放器生效，应通过 `StreamPlayerRuntime` 设置。

---

## 十一、数据模型

### 11.1 `VideoInfo`

说明：播放成功后返回的视频基础信息。

```java
int width = videoInfo.width;
int height = videoInfo.height;
int fps = videoInfo.fps;
String codec = videoInfo.codec;
```

### 11.2 `MediaInfo` 与 `AudioInfo`

`MediaInfo` 表示当前源实际包含的轨道，不等同于 `AudioOptions` 中“是否请求启用音频”的配置：

```java
player.setOnMediaInfoReady(mediaInfo -> {
    if (mediaInfo.hasVideo && mediaInfo.videoInfo != null) {
        VideoInfo video = mediaInfo.videoInfo;
    }
    if (mediaInfo.hasAudio && mediaInfo.audioInfo != null) {
        AudioInfo audio = mediaInfo.audioInfo;
    }
});
```

常用字段：

- `MediaInfo.hasVideo / hasAudio`
- `MediaInfo.videoInfo / audioInfo`，对应轨道不存在时为 `null`
- `MediaInfo.isVideoOnly() / isAudioOnly() / isAudioVideo()`
- `AudioInfo.sampleRate / channels / codec`

### 11.3 `PlayerStateSnapshot`

说明：播放器当前状态快照，适合页面层直接驱动 UI。

常用字段含义：

- `getStreamId()`
  当前流 ID。
- `isCreated()`
  播放会话是否已创建。
- `isReleased()`
  播放器是否已释放。
- `hasSurface()`
  当前是否已绑定有效显示面。
- `isPlaying()`
  当前是否处于播放中。
- `isRecording()`
  当前是否处于录制中。
- `isOperationPending()`
  当前是否有异步操作正在执行。
- `getStreamStateCode()`
  当前播放状态。
- `getLastErrorCode()`
  最近一次错误码。
- `getLastErrorMessage()`
  最近一次错误信息。
- `getCurrentUrl()`
  当前播放源 URL。
- `getLastMediaInfo()`
  最近一次完整媒体轨道信息，尚未收到时为 `null`。
- `getLastVideoInfo()`
  最近一次拿到的视频信息。
- `getVolume()`
  当前播放器实例缓存的音量值，范围 `0.0f ~ 1.0f`；不代表音频已经启用。

### 11.4 `StreamConfig`

说明：播放配置对象，只有在需要调参时才需要显式构造。

核心字段：

- `getUrl()`
  播放地址。
- `getLatencyMode()`
  延迟模式。
- `getVideoOptions()`
  解码与渲染配置；可进一步读取 `getDecodeMode()`、对应渲染模式和软件解码线程数。
- `getAudioOptions()`
  音频开关、主时钟与初始化缓冲。
- `getNetworkOptions()`
  RTSP 传输、连接/读取超时、socket 缓冲、KeepAlive 与代理。
- `getRecoveryOptions()`
  断流恢复模式、最大连续尝试次数、间隔、无包阈值与恢复连接超时。

### 11.4.1 `RecoveryStats`

说明：当前播放会话的自动恢复运行时快照。通过 `StreamPlayer.getRecoveryStats()` 获取；播放器尚未创建或已经释放时返回 `null`。

字段：

- `attemptCount`：当前恢复事务实际执行的尝试次数。
- `successCount`：恢复成功累计次数。
- `lastErrorCode`：最近恢复错误码。
- `nextBackoffMs`：下一次恢复等待时间。

`StreamConfig.isStartWithoutSurfaceAllowed()` 属于 `StreamConfig`，表示配置是否允许无
Surface 启动；它不是 `RecoveryStats` 的字段。

### 11.5 `StreamStateCode`

说明：播放器状态枚举，可用于更新界面状态或记录播放流程。

常见状态包括：

- `IDLE`
- `READY`
- `CONNECTING`
- `CONNECTED`
- `PLAYING`
- `PAUSED`
- `RECOVERING`
- `STOPPING`
- `ERROR`
- `DISCONNECTED`
- `INITIALIZING`
- `CONFIGURING`
- `CONFIGURED`
- `SURFACE_PENDING`
- `UNKNOWN`

### 11.6 `StreamErrorCode`

说明：播放器错误枚举，可用于分类处理播放失败原因。

完整错误枚举包括：

- `OK`
- `INVALID_ARGUMENT`、`INVALID_PARAMETER`、`INVALID_STATE`
- `NETWORK_TIMEOUT`、`NETWORK_ERROR`、`CONNECTION_FAILED`、`RECONNECTION_FAILED`
- `STREAM_NOT_FOUND`、`STREAM_INFO_FAILED`、`NO_DATA_AVAILABLE`、`BUFFER_TIMEOUT`
- `DECODE_ERROR`、`DECODE_FAILED`、`RENDER_ERROR`
- `RESOURCE_ALLOCATION_FAILED`、`MEMORY_ALLOCATION_FAILED`
- `INITIALIZATION_ERROR`、`CONFIGURATION_FAILED`、`OPERATION_CANCELLED`、`OPERATION_FAILED`
- `CLEANUP_ERROR`、`CLEANUP_FAILED`、`NOT_INITIALIZED`
- `LICENSE_FILE_MISSING`、`LICENSE_INVALID`、`LICENSE_EXPIRED`、`LICENSE_APP_MISMATCH`
- `LICENSE_STREAM_LIMIT`、`LICENSE_YUV_NOT_ALLOWED`（YUV 导出和 RGB 预处理共用）、`LICENSE_CHECK_FAILED`
- `UNKNOWN_ERROR`、`UNKNOWN`

可用 `getValue()` 获取 native 数值，`fromValue(int)` 将未知数值映射为 `UNKNOWN`；网络类、
终态类和许可证类错误还可分别通过 `isNetworkRelated()`、`isTerminalLike()`、
`isLicenseRelated()` 判断。

### 11.7 `FrameCaptureRequest`

说明：截图请求参数。

常用字段：

- `getTargetWidth()`
  目标宽度。
- `getTargetHeight()`
  目标高度。
- `getQuality()`
  编码质量。
- `getTimeoutMs()`
  超时时间。
- `getOutputPath()`
  输出路径。
- `isReturnBitmap()`
  是否返回 Bitmap。
- `isReturnBytes()`
  是否返回图片字节数组。
- `getImageFormat()`
  图片格式。

### 11.8 `FrameCaptureResult`

说明：截图结果对象。

常用字段：

- `getStreamId()`
  所属流 ID。
- `getWidth() / getHeight()`
  截图尺寸。
- `getTimestampMs()`
  截图时间。
- `getFramePtsNs()`
  帧时间戳。
- `getOutputPath()`
  输出路径。
- `getImageBytes()`
  图片字节数组。
- `getBitmap()`
  返回位图。
- `getCaptureBackend()`
  截图后端。
- `getCaptureMode()`
  截图模式。

### 11.9 `YUVFrameInfo`

说明：同步 YUV 回调中的单帧信息，`ByteBuffer` 只在 `onProcessFrame()` 调用期间有效；异步处理器
收到的是独立快照，可跨线程持有。

常用字段：

- `streamId`
  所属流 ID。
- `width / height`
  分辨率。
- `yStride / uvStride`
  平面步长。
- `pts`
  时间戳。
- `frameIndex`
  帧序号。
- `format`
  当前像素格式。
- `yBuffer / uBuffer / vBuffer`
  原始 YUV 数据。

常用方法：

- `copyYData() / copyUData() / copyVData()`
  复制当前帧数据。
- `getYSize() / getUSize() / getVSize()`
  获取平面大小。
- `isPlanar() / isSemiPlanar()`
  判断像素格式。
- `convertTo(targetFormat)`
  转换为独立副本格式。

### 11.10 `YUVConvertedFrame`

说明：通过 `YUVFrameInfo.convertTo(...)` 或 `YUVConverter` 得到的独立副本，可安全在回调外持有。

常用字段：

- `width / height`
  分辨率。
- `yStride / uvStride`
  紧凑布局步长。
- `format`
  输出像素格式。
- `yData / uData / vData`
  独立复制后的平面数据。

常用方法：

- `isPlanar() / isSemiPlanar()`
- `getYSize() / getUSize() / getVSize()`
- `toPackedData()`

### 11.11 `YUVProcessResult`

说明：YUV 处理器返回结果，用来决定后续渲染行为。

补充：

- `RENDER_PROCESSED` 仅在软件解码模式下使用处理后的数据进行渲染
- 显式描述符可声明处理后输出的尺寸、stride 与像素格式

核心字段：

- `resultType`
  结果类型。
- `processedYUV`
  处理后的 YUV 数据。
- `processedWidth / processedHeight`
  处理后输出尺寸，`<=0` 时沿用输入。
- `processedYStride / processedUVStride`
  处理后 plane stride，`<=0` 时按紧凑布局解析。
- `processedFormatValue`
  处理后像素格式值，`<0` 时沿用输入格式。
- `metadata`
  附加元数据。

常用工厂方法：

- `passthrough()`
- `passthroughWithMetadata(metadata)`
- `skipRender()`
- `renderProcessed(y, u, v)`
- `renderProcessedWithMetadata(y, u, v, metadata)`
- `renderProcessed(width, height, yStride, uvStride, format, y, u, v)`
- `renderProcessedWithMetadata(width, height, yStride, uvStride, format, y, u, v, metadata)`

### 11.12 `YUVPixelFormat`

说明：YUV 像素格式枚举。

常见值：

- `YUV420P`
- `NV12`
- `NV21`
- `UNKNOWN`

### 11.13 `YUVProcessMode`

说明：YUV 处理模式枚举。

常见值：

- `OBSERVE_ONLY`
- `PROCESS_AND_RENDER`
- `CUSTOM_RENDER_ONLY`

补充：

- `PROCESS_AND_RENDER` 与 `CUSTOM_RENDER_ONLY` 仅支持软件解码
- 硬件解码模式不会应用这两种模式的渲染控制

### 11.14 `YuvPerformanceStats`

说明：YUV 处理性能统计对象。

字段：

- `totalFramesProcessed`
- `totalJniCalls`
- `avgProcessingTimeMs`
- `maxProcessingTimeMs`
- `asyncTasksSubmitted`
- `asyncTasksCompleted`
- `asyncTasksFailed`
- `asyncTasksDropped`
- `asyncQueueDepth`
- `asyncSnapshotsCreated`
- `snapshotBytesCopied`
- `renderProcessedFrames`
- `jniTransientWrappersCreated`
- `jniOwnedWrappersCreated`

### 11.15 `YuvMemoryStats`

说明：YUV 处理内存统计对象。

字段：

- `bufferPoolSize`
- `totalMemory`

### 11.16 `RtpPushConfig` 与 `RtpPushSource`

`RtpPushConfig.h264()` / `h265()` 创建 RTP 视频输入配置。默认值为：
`payloadType=96`、`clockRate=90000`、`formatParameters=""`、`maxPacketBytes=65507`。
`payloadType` 范围为 `0..127`，`clockRate` 范围为 `1..1000000`，`maxPacketBytes` 范围为
`12..65507`。`formatParameters` 必须是单行可打印 ASCII 文本，例如
`packetization-mode=1;sprop-parameter-sets=...`。

`RtpPushSource.open(config)` 创建本机回环 RTP 输入，调用方必须提交完整 RTP datagram（含
RTP 头），不能只提交 NAL payload。常用方法：

- `getInputUrl()`：返回带内嵌 SDP 的输入地址，用于 `new StreamConfig.Builder(...)`
- `newStreamConfigBuilder()`：直接创建可继续配置的 `StreamConfig.Builder`
- `awaitReceiverReady(player, timeoutMs)`：等待 FFmpeg 打开 RTP 输入，超时范围为 `0..30000ms`
- `pushPacket(byte[])`、`pushPacket(byte[], offset, length)`、`pushPacket(ByteBuffer)`：提交 RTP 包
- `isReceiverReady(player)`、`isClosed()`、`getLocalRtpPort()`、`getConfig()`、`close()`

`pushPacket(ByteBuffer)` 使用 `position..limit` 范围，且不会改变调用方 buffer 的 position。
`awaitReceiverReady(...)` 应在工作线程调用，并可能抛出 `InterruptedException`；`close()` 可重复调用，
播放器释放后应关闭 `RtpPushSource`。

### 11.17 YUV 导出控制类型

`YuvExportControlHandle` 的导出状态由以下方法控制：

- `disableExport()`
- `enableMetadataContinuous()` / `enableFrameDataContinuous()`
- `requestNextMetadata()` / `requestNextFrameData()`（one-shot，交付后自动回到禁用）
- `setOutputFormat(YUVPixelFormat)`：支持 `YUV420P`、`NV12`、`NV21`，不接受 `UNKNOWN`
- `isClosed()`、`getHandleId()`、`close()`

`YuvExportMode` 是 SDK 内部意图枚举，通常不需要应用直接使用。`YUVSnapshotCopyMode` 可
返回 `FULL_FRAME` 或 `LUMA_ONLY`；`DOWNSCALED` 当前为预留值。

### 11.18 `AudioInfo`、`VideoOptions` 与 `RecoveryOptions`

`AudioInfo` 字段为 `sampleRate`、`channels`、`codec`。`VideoOptions` 可通过
`getDecodeMode()`、`getHardwareRenderMode()`、`getSoftwareRenderMode()` 和
`getSoftwareDecodeThreads()` 查询实际配置。

`RecoveryOptions` 的 `Mode` 为 `DISABLED`、`LIMITED`、`INFINITE`；`maxAttempts(-1)` 表示
无限恢复，`1..20` 表示有限恢复。`builder()` 默认是 `INFINITE`，并非禁用恢复。

### 11.19 YUV 插件（可选扩展）

需要统一管理可复用 YUV 处理器时，可实现 `YUVPlugin` 并注册到进程级
`YUVPluginManager.getInstance()`：

```java
YUVPluginManager plugins = YUVPluginManager.getInstance();
plugins.registerPlugin(myPlugin);
List<YUVPlugin> nv12Plugins = plugins.getPluginsForFormat(YUVPixelFormat.NV12);
```

插件必须提供唯一 `getPluginId()`、`getVersion()`、`getConfig()`、`supportsFormat(...)` 和
`createProcessor()`。`YUVPluginConfig.Builder` 的默认值为：空名称、空描述、优先级 `100`、
`enabled=true`。插件管理器提供注册、注销、按格式查询、数量查询和 `clearAll()`。

### 11.20 公开枚举的数值转换

`StreamConfig.TransportProtocol`、`DecodeMode`、`HardwareRenderMode`、`SoftwareRenderMode`、
`LatencyMode`、`ClockPolicy`、`YUVPixelFormat`、`StreamStateCode` 和 `StreamErrorCode` 均提供
`getValue()`；这些类型均提供 `fromValue(int)`。未知数值会回退到各自定义的安全默认值（状态/错误为
`UNKNOWN`）。

---

## 使用建议

常规播放场景可直接使用：

```java
StreamPlayer player = StreamPlayer.play(this, surfaceView, url);
```

按需使用以下扩展能力：

- 需要调参时，使用 `StreamConfig.Builder`
- 需要监听事件时，使用对应的 `setOnXxx(...)` 方法
- 需要截图、录制、YUV、变换时，再调用对应扩展方法

播放器创建、控制和状态查询均通过 `StreamPlayer` 完成。
