# Android API 参考文档 更新时间2026-12-08

# Android API 参考文档

本文档介绍 FFmpegStreamPlayer SDK 的 Android 接入方式，以及播放配置、事件回调、截图、录制、画面变换和实时 AI 视频处理接口。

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
- [九、RGB 预处理（模型输入）](#九rgb-预处理模型输入)
- [十、Vulkan 播放与第三方实时 AI](#十vulkan-播放与第三方实时-ai)
- [十一、画面变换](#十一画面变换)
- [十二、状态与统计](#十二状态与统计)
- [十三、数据模型](#十三数据模型)

---

## 一、接入方式

常规播放场景使用 `StreamPlayer`：

- 最短接入：`StreamPlayer.play(surfaceView, url)`
- 需要页面销毁时自动释放：`StreamPlayer.play(owner, surfaceView, url)`
- 需要先创建、稍后手动开始：`StreamPlayer.prepare(...)`
- 需要调参：`StreamPlayer.playWithConfig(...)`

默认播放策略为：超低延迟、硬解 `SURFACE_DIRECT`、关闭音频、RTSP TCP、开启 KeepAlive 和断流恢复。

### 1.1 生命周期

- 传入 `LifecycleOwner` 时，SDK 自动处理前后台暂停与恢复，并在 `onDestroy` 释放播放器
- 不传入 `LifecycleOwner` 时，应用需要在不再播放时调用 `release()`
- 需要返回前台后继续播放时，保留播放器实例，不要在 `onStop()` 中调用 `release()`；系统结束进程后需要重新创建
- AI 分析会话由应用单独管理，停止与释放方式见第十章

---

## 二、快速开始

### 2.1 引入依赖

将核心 AAR 放入应用的 `libs` 目录，在 `app/build.gradle.kts` 中添加依赖。SDK 最低支持 Android API 24；Vulkan 功能要求 API 26+。

```kotlin
dependencies {
    implementation(fileTree(mapOf("dir" to "libs", "include" to listOf("*.aar"))))
    implementation("androidx.appcompat:appcompat:1.7.1")
    implementation("com.google.android.material:material:1.12.0")
    implementation("androidx.lifecycle:lifecycle-common:2.8.7")
}
```

应用已有相应 AndroidX/Material 依赖时，统一使用应用兼容的版本。

### 2.2 Release 混淆接入

AAR 已包含所需混淆规则，应用开启 R8 时自动生效，无需为 SDK 添加额外的 keep 规则。

```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

可选 NCNN Vulkan 插件也已包含所需规则。应用自行使用反射或序列化的业务类型，按对应框架要求配置混淆规则。

### 2.3 添加权限

在 `AndroidManifest.xml` 中添加：

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

播放网络流只需要 `INTERNET`。截图、录制如果写入应用专属目录，不需要
`WRITE_EXTERNAL_STORAGE`；如果要写入系统相册或公共媒体目录，应使用 MediaStore。
仅面向 Android 9（API 28）及以下并直接写公共外部存储时，才需要按旧版存储规则申请写权限。

### 2.4 最短播放示例

```java
StreamPlayer player = StreamPlayer.play(surfaceView, "rtsp://your-server/stream")
        .setOnPlaybackStarted(videoInfo ->
                Log.i(TAG, "播放成功: " + videoInfo))
        .setOnError((errorCode, errorMessage) ->
                Log.e(TAG, "播放失败: " + errorCode + ", " + errorMessage));
```

### 2.5 绑定 LifecycleOwner

如果页面希望在生命周期结束时自动释放播放器，可以直接传入 `LifecycleOwner`：

```java
StreamPlayer player = StreamPlayer.play(this, surfaceView, "rtsp://your-server/stream");
```

#### 播放 SRT

将 SRT 地址传给同一个播放入口。流媒体服务应提供 SRT 上承载的 MPEG-TS 流。

```java
StreamPlayer player = StreamPlayer.play(
        this, surfaceView, "srt://192.168.1.100:9000?mode=caller&latency=120000");
```

`latency=120000` 对应 120 毫秒，由两端协商实际接收延迟。服务要求流标识或加密时，
按服务端配置附加 `streamid`、`passphrase` 和 `pbkeylen`。`NetworkOptions` 的连接超时和
读取超时继续适用。请在业务日志中避免打印包含口令的完整地址。

#### 播放 HTTPS

将 HTTPS 的 HLS（`.m3u8`）、FLV 或 MP4 地址传给同一个播放入口。

```java
StreamPlayer player = StreamPlayer.play(this, surfaceView, "https://your-server/live/index.m3u8");
```

播放器使用 Android 系统 CA 校验服务端证书链，以及证书是否匹配 URL 中的域名或 IP 地址。
HLS 子播放列表、分片和密钥通过 HTTPS 请求时，也执行这些校验。

### 2.6 需要调参时再使用 `StreamConfig`

```java
StreamConfig config = new StreamConfig.Builder("rtsp://your-server/stream")
        .video(VideoOptions.software(StreamConfig.SoftwareRenderMode.OPENGL))
        .audio(AudioOptions.enabled())
        .build();

StreamPlayer player = StreamPlayer.playWithConfig(this, surfaceView, config);
```

### 2.7 先创建，稍后再开始播放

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

### 2.8 RTP 网络流与 RTP 字节注入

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
发送端应周期性发送参数集和关键帧。网络存在明显乱序时，可选择 `LOW_LATENCY` 或 `SMOOTH` 模式提高容错能力。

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

- 适合先无预览播放、后续再显示画面的场景
- 配置 `allowStartWithoutSurface(true)`，并选择软件解码或硬解 `CPU_FRAME_OPENGL` / `VULKAN` 后，启动时不要求提供 `Surface`
- 挂载后复用当前流，不需要重新拉流

### 3.10 动态移除预览 Surface

```java
player.detachSurface();
```

说明：

- 适合从预览切换为无预览播放
- 仅移除预览，不会自动停止流

### 3.11 YUV 主动取帧

`player.openLatestYuvSource()` 返回 `LatestYuvFrameSource`，支持硬解 `OPENGL_TEXTURE`。设置格式、尺寸和最大 FPS 后，在工作线程调用 `acquireLatest()`，处理完成后关闭帧租约。使用方法见第八章。

### 3.12 RGB 主动取帧

`player.openLatestRgbSource(config)` 打开 RGB/BGR 模型输入 Source；`player.getRgbPerformanceStats()` 查询当前 RGB Source 的累计统计。只支持硬解 `OPENGL_TEXTURE`，与同流内置 AI 互斥。示例见 [RGB 预处理](#九rgb-预处理模型输入)。

### 3.13 Vulkan 共享图像

`player.openGpuFrameSource()` 返回 `GpuFrameSource`，用于获取 Vulkan 视频帧并接入自有图像处理或 AI 推理。使用方法见[第十章](#十vulkan-播放与第三方实时-ai)。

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
  - `ULTRA_LOW_LATENCY`：优先降低播放延迟，适合实时预览；默认值
  - `LOW_LATENCY`：兼顾低延迟和网络抖动
  - `SMOOTH`：优先保持播放流畅，适合网络波动较大的场景
- `video(VideoOptions)`：以一个配置项同时选择解码方式与对应渲染模式，避免产生无效搭配。
  - `VideoOptions.hardware(SURFACE_DIRECT)`：硬件解码并直接输出到 Surface；默认模式，处理开销最低
  - `VideoOptions.hardware(OPENGL_TEXTURE)`：硬件解码并使用 OpenGL 渲染；支持 RGB/YUV 主动取帧
  - `VideoOptions.hardware(CPU_FRAME_OPENGL)`：硬件解码并通过 CPU 帧进行 OpenGL 渲染；支持无 Surface 启动
  - `VideoOptions.hardware(VULKAN)`：硬件解码并使用 Vulkan 渲染；支持 GPU 取帧和无 Surface 启动，需要 API 26+ 及兼容设备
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
- `allowStartWithoutSurface(boolean)`：允许无 Surface 启动；支持软解或硬解 `CPU_FRAME_OPENGL` / `VULKAN`，不支持硬解 `SURFACE_DIRECT` / `OPENGL_TEXTURE`。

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


### 5.3 无 Surface 播放

软件解码、硬解 `CPU_FRAME_OPENGL` 和硬解 `VULKAN` 支持设置 `allowStartWithoutSurface(true)`。使用 `StreamPlayer.prepare(config)` 创建播放器，再调用 `play()`；需要显示时调用 `attachSurface(surfaceView)`。

无预览 AI 分析使用 Vulkan 路径，见第十章。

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
  连续未收到数据多长时间后触发恢复。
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

### 8.1 支持范围与播放配置

业务 YUV 导出使用 `LatestYuvFrameSource` / `YuvFrameLease`，RGB 模型输入使用下一节的主动 Source。两者仅支持硬解 `OPENGL_TEXTURE`，需显式选择该路径：

```java
StreamConfig config = new StreamConfig.Builder("rtsp://your-server/stream")
        .video(VideoOptions.hardware(StreamConfig.HardwareRenderMode.OPENGL_TEXTURE))
        .build();
StreamPlayer player = StreamPlayer.playWithConfig(this, surfaceView, config);
```

Vulkan 路径的图像获取与转换接口见第十章。

### 8.2 YUV 主动获取

流创建后，在业务后台线程打开 Source 并按需取帧：

```java
try (LatestYuvFrameSource source = player.openLatestYuvSource()) {
    if (source == null) return;
    source.setOutputFormat(YUVPixelFormat.NV21);
    source.setOutputSize(1920, 1080);
    source.setMaxFps(10);
    while (running && !Thread.currentThread().isInterrupted()) {
        try (YuvFrameLease frame = source.acquireLatest()) {
            if (frame != null) {
                analyzeYuv(frame.yBuffer, frame.uBuffer, frame.vBuffer,
                        frame.width, frame.height, frame.yStride, frame.uvStride);
            }
        }
        Thread.sleep(33);
    }
}
```

`running`、`analyzeYuv(...)` 由应用实现。工作线程应处理 `InterruptedException` 并退出循环；关闭页面时取消任务、关闭 Source 并释放所有帧租约。

| 接口 | 行为 |
| --- | --- |
| `player.openLatestYuvSource()` | 每流唯一 Source；流未就绪、路径/授权/独占条件不满足时返回 `null` |
| `setOutputFormat(format)` | 支持 `NV21`、`NV12`、`YUV420P` |
| `setOutputSize(width, height)` | `(0,0)` 恢复源尺寸；正尺寸在 GPU 下采样，不放大，以 lease 实际尺寸为准 |
| `setMaxFps(fps)` | `0..240`，`0` 不限频；设置的是提交上限，不保证达到该帧率 |
| `acquireLatest()` | 非阻塞；首次、没有新发布帧或已持有两个 lease 等情况可返回 `null` |
| `getStats()` | Source 生命周期计数和当前帧池快照，见 13.12 |
| `isClosed()` / `close()` | 查询/关闭 Source；关闭可重复调用 |

### 8.3 帧寿命、格式与最新帧语义

- 调用 `acquireLatest()` 按需获取最新可用帧；没有新帧时返回 `null`。对时效敏感的业务应结合 `frameIndex`、`pts` 判断重复或过期帧。
- 每个 Source 最多同时持有两个帧租约。慢处理会跳过部分帧，适合实时分析；需要处理每一帧的场景应使用其他输入方案。
- Buffer 是只读 `DirectByteBuffer`。在 lease 关闭前读取，`slice()` / `duplicate()` 不延长寿命，读取与关闭必须同步。Source 或播放器关闭不使已领取的 lease 失效；旧 lease 全部释放后才能重开 Source。
- NV12 是 Y + UV，NV21 是 Y + VU；交错色度均位于 `uBuffer`，`vBuffer` 为 `null`。YUV420P 为 Y/U/V 三平面。按实际 stride 读取，色度宽高为 `(width + 1) / 2`、`(height + 1) / 2`。
- 业务支持 ByteBuffer 时无需再次复制。需要独立寿命或下游仅接受 `byte[]` 时，才在关闭 lease 前复制；`YUVConverter.convert(frame, targetFormat)` 返回独立的 `YUVConvertedFrame`。
- 格式/尺寸切换、恢复重连、Source 关闭重开会使在途旧任务失效，已领取 lease 的内容保持不变。
- 按模型需要设置输出尺寸和取帧频率，减少图像处理对播放性能的影响。

### 8.4 统计

`source.getStats()` 提供帧发布、获取、跳帧和内存使用统计，可用于调整取帧频率与输出尺寸。

## 九、RGB 预处理（模型输入）

### 9.1 RGB 配置与获取

使用前述硬解 OpenGL 播放配置。创建流后，在工作线程打开 Source：

```java
RgbPreprocessConfig rgbConfig = RgbPreprocessConfig.builder()
        .size(640, 640)
        .maxFps(10)
        .resizeMode(RgbPreprocessConfig.ResizeMode.LETTERBOX)
        .paddingMode(RgbPreprocessConfig.PaddingMode.CENTER)
        .padding(114, 114, 114)
        .outputFormat(RgbPreprocessConfig.PixelFormat.RGB888)
        .build();

try (LatestRgbFrameSource source = player.openLatestRgbSource(rgbConfig)) {
    while (running && !Thread.currentThread().isInterrupted()) {
        try (RgbFrameLease frame = source.acquireLatest()) {
            if (frame != null) {
                analyzeRgb(frame.data, frame.width, frame.height, frame.stride);
            }
        }
        Thread.sleep(33);
    }
    RgbPerformanceStats stats = player.getRgbPerformanceStats();
    Log.i(TAG, "RGB published=" + stats.completed + ", failed=" + stats.failed);
}
```

`analyzeRgb(...)` 为应用的同步模型处理函数；异步模型任务必须在完成数据读取后才关闭帧租约。线程中断处理与 YUV 示例相同。流未就绪、渲染模式或授权不满足，或同流已有 RGB Source、内置 AI 会话或未释放的帧租约时，打开操作抛出 `IllegalStateException`。

| 配置 | 默认值与范围 |
| --- | --- |
| `size(width, height)` | `640×640`；各边 `1..4096`，总像素数不超过 `4096×2160` |
| `maxFps(fps)` | `10`；`0..240`，`0` 不限频 |
| `resizeMode(mode)` | `LETTERBOX` 等比缩放并填充；`STRETCH` 拉伸 |
| `paddingMode(mode)` | `CENTER` 居中；`TOP_LEFT` 左上对齐 |
| `padding(r, g, b)` | `(114,114,114)`；各分量 `0..255` |
| `outputFormat(format)` | `RGB888`；也支持 `BGR888` |

RGB 配置在 Source 生命周期内不可变；修改时先关闭 Source、释放帧租约，再用新配置打开。每个流只能打开一个 RGB Source，且不能与同流的内置 AI 会话同时使用。帧租约的读取和释放规则与 YUV 一致。

### 9.2 RGB 内存与坐标

`frame.data` 为只读 DirectByteBuffer，左上为原点，行紧凑排列，`stride = width × 3`。输入为 RGB/BGR 字节；张量布局、浮点归一化、量化等转换由模型适配层负责。

lease 提供 `sourceWidth/sourceHeight`、`resizedWidth/resizedHeight`、`padLeft/padTop`、`scaleX/scaleY`。模型坐标反算源图坐标：

```text
sourceX = (modelX - padLeft) / scaleX
sourceY = (modelY - padTop) / scaleY
```

应先处理落在 padding 区域的检测框，再裁剪到源尺寸。叠加到预览时还需应用预览的缩放、留边、旋转/镜像变换。`pts` 单位为微秒，`frameIndex` 用于识别帧；模型推理完成时预览可能已前进，应按业务需求丢弃过期检测结果。

### 9.3 RGB 统计

在关闭 Source 前调用 `player.getRgbPerformanceStats()`，查询帧处理数量、失败次数、处理耗时和内存使用情况。`completed` 表示成功发布的帧数，`outstandingLeases` 表示尚未关闭的帧租约数量。累计耗时使用微秒，`*MaxUs` 为本次 Source 的单次最大耗时。

---

## 十、Vulkan 播放与第三方实时 AI

Vulkan 路径支持在播放视频的同时运行图像处理或 AI 识别。根据模型输入和推理框架选择接入方式：

| 需求 | 使用接口 |
|---|---|
| 已有 GPU 图像处理或推理引擎 | `GpuFrameSource` 获取共享图像，交给自己的适配器 |
| 模型或算法接受 RGB/BGR/YUV 像素 | `GpuFrameConverter` / `GpuYuvConverter` 转换输入 |
| 希望 SDK 管理取帧、限频和结果回调 | `GpuAnalysisSession` 或 `GpuProviderSession` |
| 使用 NCNN 模型进行 GPU 推理 | 可选 `ffmpegrtsp-ai-vulkan-ncnn` 插件，见 10.6 |

通用图像和分析接口位于 `com.jxj.ffmpegrtsp.lib.gpu`，模型、标签与识别结果由应用配置。

### 10.1 播放配置与运行要求

```java
StreamConfig config = new StreamConfig.Builder(url)
        .video(VideoOptions.hardware(StreamConfig.HardwareRenderMode.VULKAN))
        .latencyMode(StreamConfig.LatencyMode.ULTRA_LOW_LATENCY)
        .build();
StreamPlayer player = StreamPlayer.prepare(this, surfaceView, config);
player.setOnError((code, message) -> Log.e(TAG, code + ": " + message));
player.play();
```

仅分析、不显示视频时，设置 `allowStartWithoutSurface(true)`，通过 `StreamPlayer.prepare(config)` 或 `prepare(owner, config)` 创建。需要预览时调用 `player.attachSurface(surfaceView)`；不需要预览时调用 `detachSurface()`。

要求 Android API 26+ 和支持 Vulkan 视频处理的设备。在工作线程调用 `GpuFrameSource.queryVulkanDeviceSupport()` 查询设备支持情况；视频格式是否可播放，以播放器的播放状态与错误回调为准。设备不支持时，可由应用选择其他渲染模式。

打开 GPU 图像 Source 需要 SDK 分析功能授权。播放与分析分别启动，仅播放时无需配置模型。

### 10.2 共享帧、能力查询与资源寿命

```java
// 工作线程；播放器在整个消费期间保持有效。
try (GpuFrameSource source = player.openGpuFrameSource()) {
    GpuFrameCapabilities capabilities = source.getCapabilities();
    Log.i(TAG, "GPU source: " + capabilities.sourceState);
    try (GpuFrameLease frame = source.acquireLatest(200)) {
        if (frame != null) {
            android.hardware.HardwareBuffer image = frame.getHardwareBuffer();
            // 在此调用自有适配器处理 image，并等待本次 GPU 操作完成。
            // 离开 try 块后，frame 自动关闭，不能再使用 image。
        }
    }
}
```

| 接口 | 说明 |
|---|---|
| `GpuFrameSource.acquireLatest()` | 非阻塞取最新未交付帧；没有新帧、图像忙或租约预算满时返回 `null` |
| `acquireLatest(timeoutMs)` | 超时范围 `0..60000`；非零超时在工作线程调用，关闭 Source 可唤醒等待 |
| `getCapabilities()` | 查询 Source 状态、支持的图像处理能力和可用帧租约数量 |
| `getStats()` / `isClosed()` / `close()` | 诊断、关闭查询及释放 Source |
| `GpuFrameLease.width/height`、`cropLeft/Top/Right/Bottom` | 图像大小与有效视频区域；处理时按 crop 读取有效区域 |
| `frameId`、`sourceTimestampNs`、`acquiredMonotonicNs`、`dataSpace` | 帧标识、源时间戳、本地发布时间及颜色空间信息；未知 dataSpace 为 `-1` |
| `getHardwareBuffer()` | 借用的包装对象，不能单独关闭；由 lease 负责关闭 |
| `getNativeLeaseHandle()` | 供公开 `gpu_frame_api.h` 使用的不透明 ID，不是 C++ 指针 |

同一 Source 不重复返回同一帧。每流最多同时持有 3 个外部帧租约，使用完及时关闭；多个消费者竞争同一帧时可能返回 `null`。关闭 Source 后，已获取的帧租约仍需逐个关闭。

在关闭帧租约前，必须完成对该图像的全部 GPU 操作。C/C++ 适配器可使用 AAR 中的 `assets/ffmpegrtsp/include/gpu_frame_api.h` 和 `getNativeLeaseHandle()`；应用应通过 `getCapabilities()` 判断可用能力。

### 10.3 按需 CPU RGB/BGR/YUV 导出

算法需要 CPU 像素输入时，使用以下转换器指定尺寸、格式和缩放方式：

```java
GpuRgbConfig rgbConfig = GpuRgbConfig.builder(320, 320)
        .pixelFormat(GpuRgbConfig.PixelFormat.RGB888)
        .resizeMode(GpuRgbConfig.ResizeMode.LETTERBOX)
        .padding(114, 114, 114)
        .build();
java.nio.ByteBuffer storage = java.nio.ByteBuffer.allocateDirect(rgbConfig.requiredBytes());
// 工作线程；循环复用 converter 和 storage，按算法需要的频率获取帧。
try (GpuFrameSource source = player.openGpuFrameSource();
     GpuFrameConverter converter = new GpuFrameConverter(rgbConfig)) {
    try (GpuFrameLease frame = source.acquireLatest(200)) {
        if (frame != null) {
            GpuRgbFrame rgb = converter.convert(frame, storage);
            // 使用 rgb.pixels、rgb.width、rgb.height、rgb.rowStrideBytes 运行算法。
            // 下次转换会覆盖 storage；需要保留图像时请先复制。
        }
    }
}
```

`GpuFrameConverter` 输出紧密排列的 8 位 RGB888/BGR888，支持绝对 ROI、STRETCH/LETTERBOX、居中/左上补边和 nearest 采样；归一化、量化由模型适配器完成。`GpuYuvConverter` 配合 `GpuYuvConfig` 输出 I420/NV12/NV21，支持奇数尺寸，使用 `requiredBytes()` 分配目标空间。

目标 buffer 必须为可写 direct buffer；转换从索引 0 写入，保留原 position/limit，指定偏移时传入 slice。创建、转换和关闭转换器均在工作线程执行，循环处理时复用转换器与 buffer。输入取自原视频，不应用播放器的显示旋转、镜像和放大。输出包含缩放与补边信息，可通过 `sourceX()` / `sourceY()` 将模型坐标转换回源图坐标。

### 10.4 自定义分析算法与 Provider

| 类型 | 用途 |
|---|---|
| `GpuAnalysisSession<I, R>` | 可选单工作线程调度，串行执行取帧、算法和结果交付；慢算法跳过旧输入，不积压逐帧任务 |
| `GpuAnalysisInputs.rgb(player, config)` / `.yuv(player, config)` | 提供按需 CPU 图像输入工厂；输入 buffer 在下一次取帧时复用 |
| `GpuAnalysisSession.Algorithm<I, R>` | 应用实现 `process(input, cancellation)`，返回自己的结果类型；返回 `null` 时不触发结果回调 |
| `GpuAnalysisSession.Listener<R>` | 工作线程同步接收结果或失败；更新 View 需切主线程，不能阻塞等待 UI |
| `GpuAnalysisProvider<C, I, R>`、`GpuProviderContract` | 第三方描述并协商输入路线、自有配置及处理结果，不要求固定模型框架 |
| `GpuProviderSession.start(...)` | 完成路线协商并托管运行，可通过 `getDecision()`、`getStats()` 查询选择与运行情况 |

通过 `GpuAnalysisSession.Config.builder()` 设置分析参数：

| 参数 | 说明 | 默认值 |
|---|---|---|
| `maxFps(double)` | 分析频率上限，`0` 表示不限频 | `0` |
| `maxInputAgeMs(long)` | 跳过本地等待时间超过指定毫秒数的输入，`0` 表示不检查 | `0` |
| `resultTtlMs(long)` | 从本地帧获取时间起计算结果有效期，过期结果不交付；`0` 表示不检查 | `0` |
| `modelId(String)` | 随结果返回的应用自定义模型标识 | 空字符串 |

结果应使用独立存储，避免引用下一帧会覆盖的像素。结果进入 `onResult` 后，由应用负责使用与释放；被取消或过期而未交付的结果，可在 `onDiscard` 中清理。

调用 `close()` 请求停止，在工作线程调用 `awaitStopped(timeout, TimeUnit)`，返回 `true` 后再释放相关 Source、播放器和模型。超时返回 `false` 时，会话可能仍在处理图像。应用应在离开页面或不再识别时停止分析会话，并单独管理自有模型的释放。

### 10.5 结果叠加

将 `GpuResultOverlay<R>` 放在视频 SurfaceView 上层，并保持相同尺寸。通过 `setRenderer(...)` 绘制检测框、类别、置信度或其他结果。SurfaceView 保持默认层级，不设置 `setZOrderOnTop(true)`。

开始识别时调用 `beginSession(streamId, generation)`，通过 `submit(GpuOverlayFrame<R>)` 更新结果；停止识别时调用 `endSession()` 清除结果。`generation` 可使用分析会话的 session ID，`GpuOverlayFrame` 设置与之对应的流、帧和源图尺寸。`maxAgeMs` 用于自动清除过期结果。

修改视频旋转、水平镜像或缩放时，同步调用叠加层 `setDisplayTransform(scaleMode, clockwiseDegrees, mirrorX)`。支持 FIT_CENTER/CENTER_CROP/STRETCH、0/90/180/270 度和旋转后的水平镜像。视频使用垂直翻转或电子放大时，应用需自行处理对应的结果坐标。

### 10.6 NCNN 模型 GPU 推理

使用 NCNN 模型时，添加核心 SDK 和 `ffmpegrtsp-ai-vulkan-ncnn` 两个 AAR。插件包名为 `com.jxj.ffmpegrtsp.ai.vulkan.ncnn`，模型文件由应用提供。

| 插件 API | 用途 |
|---|---|
| `NcnnGpuProvider.Options`、`ModelSource.assets(...) / files(...)` | 指定自有 NCNN 模型、输入输出名、尺寸、输出元素数和预处理 |
| `NcnnModelConfig.read(File)` | 从 JSON 读取模型配置，相对模型路径按配置所在目录解析 |
| `NcnnLoadedModel.load(...)` | 在工作线程显式加载并保留模型，供顺序运行的 Provider 会话复用 |
| `NcnnModelValidator` | 在播放前检查模型是否可加载、输入输出名称及 GPU 算子支持情况 |
| `NcnnGpuProvider<R>` | 将 NCNN Vulkan 推理与应用自定义后处理接入 `GpuProviderSession` |
| `NcnnException.codeOf(...)` | 从推理失败信息中提取插件错误代码 |

插件支持静态三通道 FP32、单输入/单输出的 NCNN 模型，模型算子需支持 GPU。模型的输入输出名称、尺寸、输出元素数、通道顺序和归一化参数应与训练及导出配置一致。

```java
import com.jxj.ffmpegrtsp.ai.vulkan.ncnn.NcnnGpuProvider;
import com.jxj.ffmpegrtsp.lib.gpu.*;

// player 已使用 Vulkan 配置开始播放。
// paramFile、weightsFile 和以下模型参数由应用提供。
NcnnGpuProvider.Options options = new NcnnGpuProvider.Options(
        NcnnGpuProvider.ModelSource.files(paramFile, weightsFile),
        inputName, outputName, inputWidth, inputHeight, outputElements,
        false, new float[]{0, 0, 0}, new float[]{1, 1, 1},
        NcnnGpuProvider.Preprocessing.letterbox(0x727272));

NcnnGpuProvider<NcnnGpuProvider.Output> provider = new NcnnGpuProvider<>(
        player, context.getAssets(), NcnnGpuProvider.rawOutput());
GpuFrameSource source = player.openGpuFrameSource();

GpuProviderSession<NcnnGpuProvider.Options, Long, NcnnGpuProvider.Output> session =
        GpuProviderSession.start(
                player.getStreamId(),
                GpuAnalysisSession.Config.builder().maxFps(5).build(),
                source::getCapabilities,
                provider,
                new GpuProviderContract.Request<>(options,
                        java.util.Collections.singletonList(NcnnGpuProvider.ROUTE_ID)),
                new GpuAnalysisSession.Listener<NcnnGpuProvider.Output>() {
                    @Override public void onResult(
                            GpuAnalysisSession.Result<NcnnGpuProvider.Output> result) {
                        float[] values = result.payload.values;
                        // 按模型输出格式解析为检测框、类别、置信度等业务结果。
                        Log.d(TAG, "frame=" + result.frameId + ", outputs=" + values.length);
                    }

                    @Override public void onError(GpuAnalysisSession.Failure failure) {
                        Log.e(TAG, "识别失败: " + failure.code, failure.cause);
                    }
                });
```

示例使用 RGB、等比例补边和归一化公式 `(channel / 255 - mean) * scale`。请按模型要求调整参数；输出为模型原始结果，检测框解码、置信度筛选和 NMS 由后处理完成，也可通过 `NcnnGpuProvider<R>` 返回自定义结果。

将 `session` 与 `source` 作为页面或业务对象的字段保存。停止识别时先调用 `session.close()`，再在工作线程中等待结束：

```java
if (session.awaitStopped(30, java.util.concurrent.TimeUnit.SECONDS)) {
    source.close();
    // 如不再播放，可继续调用 player.release()。
}
```

等待时处理 `InterruptedException`；超时后保留依赖资源，待会话结束再释放。模型复用、JSON 配置和后处理示例见 [NCNN 插件接入文档](ffmpegrtsp-ai-vulkan-ncnn/README.md) 与 [完整示例应用](examples/vulkan-provider-host/README.md)。插件版本为 `0.1.0-preview.5`，升级时请核对对应版本的 API。

Vulkan AI 使用本节的 Provider 接口；`attachAiSession()` 适用于硬解 OpenGL 路径。

---

## 十一、画面变换

以下画面变换支持软件解码和硬解 `VULKAN`，设置后在播放过程中生效。Vulkan 的显示变换不改变 AI 输入图像。`VideoTransformManager` 的 OSD 接口仅支持软件解码。

画面变换通过 `VideoTransformManager` 设置，并使用 `player.getStreamId()` 指定目标播放器：

### 11.1 旋转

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

### 11.2 镜像与翻转

```java
VideoTransformManager.setMirrorHorizontal(player.getStreamId(), true);
VideoTransformManager.setFlipVertical(player.getStreamId(), true);
```

### 11.3 缩放模式

```java
VideoTransformManager.setScaleType(
        player.getStreamId(),
        VideoTransformManager.ScaleType.CENTER_CROP
);
```

### 11.4 电子放大

```java
VideoTransformManager.setZoom(player.getStreamId(), 2.0f, 0.5f, 0.5f);
```

### 11.5 重置变换

```java
VideoTransformManager.resetTransform(player.getStreamId());
```

### 11.6 便捷切换

```java
VideoTransformManager.Rotation rotation =
        VideoTransformManager.rotateNext(player.getStreamId());
boolean mirrored = VideoTransformManager.toggleMirror(player.getStreamId());
boolean flipped = VideoTransformManager.toggleFlip(player.getStreamId());
```

`setZoom(...)` 会将放大倍数限制在 `0.5..8.0`，中心点限制在 `0.0..1.0`；旋转角度通过
`setRotationDegrees(...)` 按区间映射到 `0/90/180/270`，不是任意角度旋转。

Vulkan 的具体行为：

- `FIT_CENTER` 保持比例居中，`FIT_XY` 拉伸填满，`CENTER_CROP` 保持比例裁剪填满，`CENTER_INSIDE` 与 `FIT_CENTER` 一致
- 先旋转，再按旋转后的坐标电子放大，之后执行水平镜像/垂直翻转；小于 1 倍按 1 倍显示
- 放大中心 `0/1` 表示裁剪窗口在可移动范围内的起点/终点，`0.5` 为居中
- 与 AI 结果叠加配合时，需要同步叠加层的显示变换，见 10.5

---

## 十二、状态与统计

### 12.1 获取状态快照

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

### 12.2 常用快捷查询

```java
boolean created = player.isCreated();
boolean playing = player.isPlaying();
boolean recording = player.isRecording();
boolean released = player.isReleased();
int streamId = player.getStreamId();
```

### 12.3 获取播放统计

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
- `lastErrorCode`：最近一次恢复的错误码。
- `nextBackoffMs`：下一次恢复前的等待时间；不在退避等待时为 `0`。

明确不可恢复的错误不会进入无限重试，包括鉴权失败（HTTP 401/403）、参数错误、流不存在、格式/编码不支持和资源分配失败。

### 12.4 进程级运行时方法

```java
StreamPlayerRuntime.setLogLevel(level);
StreamPlayerRuntime.enableLogging(true);
StreamPlayerRuntime.onAppBackground();
StreamPlayerRuntime.onAppForeground();
```

日志和应用前后台通知对进程内的全部播放器生效，应通过 `StreamPlayerRuntime` 设置。

使用带 `LifecycleOwner` 的入口时，SDK 自动处理前后台通知，无需重复调用。未绑定 owner 时，应用按实际前后台状态调用这些方法，并管理播放器与 AI 会话的释放。

---

## 十三、数据模型

### 13.1 `VideoInfo`

说明：播放成功后返回的视频基础信息。

```java
int width = videoInfo.width;
int height = videoInfo.height;
int fps = videoInfo.fps;
String codec = videoInfo.codec;
```

### 13.2 `MediaInfo` 与 `AudioInfo`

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

### 13.3 `PlayerStateSnapshot`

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

### 13.4 `StreamConfig`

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
- `isStartWithoutSurfaceAllowed()`
  是否允许在没有预览 Surface 时开始播放。

### 13.4.1 `RecoveryStats`

说明：当前播放会话的自动恢复运行时快照。通过 `StreamPlayer.getRecoveryStats()` 获取；播放器尚未创建或已经释放时返回 `null`。

字段：

- `attemptCount`：当前恢复事务实际执行的尝试次数。
- `successCount`：恢复成功累计次数。
- `lastErrorCode`：最近恢复错误码。
- `nextBackoffMs`：下一次恢复等待时间。

### 13.5 `StreamStateCode`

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

### 13.6 `StreamErrorCode`

说明：播放器错误枚举，可用于分类处理播放失败原因。

常见错误枚举包括：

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

可用 `getValue()` 获取错误码数值，`fromValue(int)` 将未知数值映射为 `UNKNOWN`；网络类、
终态类和许可证类错误还可分别通过 `isNetworkRelated()`、`isTerminalLike()`、
`isLicenseRelated()` 判断。

### 13.7 `FrameCaptureRequest`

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

### 13.8 `FrameCaptureResult`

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

### 13.9 `YuvFrameLease` 与 `LatestYuvFrameSource`

帧字段：`streamId`、`width/height`、`yStride/uvStride`、`pts`（微秒）、`frameIndex`、`format`、只读 `yBuffer/uBuffer/vBuffer`。NV12/NV21 的交错 UV/VU 存放在 uBuffer，vBuffer 为空。必须在 close 前读取，duplicate 不延长生命周期。

Source 每流唯一、最多同时持有两个帧租约。关闭 Source 或播放器后，已获取的帧租约仍需由应用关闭。使用方法见第八章。

### 13.10 `YUVConvertedFrame`

说明：通过 `YUVConverter.convert(YuvFrameLease, YUVPixelFormat)` 得到的独立副本，可在 lease 关闭后持有。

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

### 13.11 `YUVPixelFormat`

说明：YUV 像素格式枚举。

常见值：

- `YUV420P`
- `NV12`
- `NV21`
- `UNKNOWN`

### 13.12 `YuvSourceStats`

通过 `LatestYuvFrameSource.getStats()` 查询帧发布、获取、跳帧数量、当前配置和内存使用情况。

### 13.13 `RgbPreprocessConfig`、`LatestRgbFrameSource` 与 `RgbFrameLease`

`RgbPreprocessConfig.builder()` 配置 GPU 缩放、padding 和 RGB/BGR 排列。`LatestRgbFrameSource` 提供 `acquireLatest()`、`isClosed()`、`close()`。

`RgbFrameLease` 提供 `streamId`、`width/height/stride/dataSize`、`sourceWidth/sourceHeight`、`resizedWidth/resizedHeight`、`padLeft/padTop`、`scaleX/scaleY`、`pts`（微秒）、`frameIndex`、`format`、只读 `data`，以及 `isClosed()` / `close()`。缓冲仅在 lease 关闭前有效，详见 [RGB 预处理](#九rgb-预处理模型输入)。

### 13.14 `RgbPerformanceStats`

由 `player.getRgbPerformanceStats()` 获取，包含当前 RGB Source 的累计发布/失败/耗时统计与瞬时持帧数。该对象不是 Source，也不拥有帧内存。字段含义见 RGB 统计一节。

### 13.15 `RtpPushConfig` 与 `RtpPushSource`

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

### 13.16 `AudioInfo`、`VideoOptions` 与 `RecoveryOptions`

`AudioInfo` 字段为 `sampleRate`、`channels`、`codec`。`VideoOptions` 可通过
`getDecodeMode()`、`getHardwareRenderMode()`、`getSoftwareRenderMode()` 和
`getSoftwareDecodeThreads()` 查询实际配置。

`RecoveryOptions` 的 `Mode` 为 `DISABLED`、`LIMITED`、`INFINITE`；`maxAttempts(-1)` 表示
无限恢复，`1..20` 表示有限恢复。`builder()` 默认使用 `INFINITE`。

### 13.17 公开枚举的数值转换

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
