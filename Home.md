# Android API 参考文档 更新时间2026-07-01

本文档介绍 FFmpegStreamPlayer Android 调用层的所有 API 使用方法。

---

## 目录

- [一、接入原则](#一接入原则)
- [二、快速开始](#二快速开始)
- [三、StreamPlayer 核心 API](#三streamplayer-核心-api)
- [四、事件回调](#四事件回调)
- [五、StreamConfig 配置项](#五streamconfig-配置项)
- [六、截图功能](#六截图功能)
- [七、录制功能](#七录制功能)
- [八、YUV 数据处理](#八yuv-数据处理)
- [九、画面变换](#九画面变换)
- [十、状态与统计](#十状态与统计)
- [十一、数据模型](#十一数据模型)

---

## 一、接入方式

普通业务页面使用 `StreamPlayer`：

- 最短接入：`StreamPlayer.play(surfaceView, url)`
- 需要页面销毁时自动释放：`StreamPlayer.play(owner, surfaceView, url)`
- 需要先创建、稍后手动开始：`StreamPlayer.prepare(...)`
- 需要调参：`StreamPlayer.playWithConfig(...)`

### 1.1 生命周期

- 传入 `LifecycleOwner` 时，播放器会在对应生命周期结束时自动释放
- 不传入 `LifecycleOwner` 时，需要业务层自己调用 `release()`

---

## 二、快速开始

### 2.1 引入依赖

在 `app/build.gradle` 中添加：

```kotlin
dependencies {
    implementation(fileTree(mapOf("dir" to "libs", "include" to listOf("*.aar"))))
}
```

### 2.2 添加权限

在 `AndroidManifest.xml` 中添加：

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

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
        .audioEnabled(true)
        .decodeMode(StreamConfig.DecodeMode.SOFTWARE)
        .build();

StreamPlayer player = StreamPlayer.playWithConfig(this, surfaceView, config);
```

### 2.6 先创建，稍后再开始播放

适合多宫格、批量预创建、先绑定回调再统一开始的场景：

```java
StreamConfig config = new StreamConfig.Builder("rtsp://your-server/stream")
        .audioEnabled(true)
        .build();

StreamPlayer player = StreamPlayer.prepare(this, surfaceView, config)
        .setOnPlaybackStarted(videoInfo ->
                Log.i(TAG, "播放成功: " + videoInfo))
        .setOnError((errorCode, errorMessage) ->
                Log.e(TAG, "播放失败: " + errorCode + ", " + errorMessage));

player.play();
```

---

## 三、StreamPlayer 核心 API

### 3.1 创建并开始播放

#### 最短入口

```java
StreamPlayer player = StreamPlayer.play(surfaceView, url);
```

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

或：

```java
StreamPlayer player = StreamPlayer.prepare(owner, surfaceView, config);
```

如果当前是 headless / analysis-only 场景，也可以只传配置：

```java
StreamPlayer player = StreamPlayer.prepare(owner, config);
```

说明：

- `prepare(...)` 只创建播放器和底层会话，不会自动开始播放
- 适合先绑定回调、批量创建实例、再由业务统一调用 `play()`
- 传入 `LifecycleOwner` 时，实例仍会在生命周期结束时自动释放

### 3.3 开始播放

```java
player.play();
```

说明：

- 如果已经在播放，调用会安全返回
- 如果当前有异步操作正在进行，调用会安全返回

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
- `release()` 会解绑播放器对 `SurfaceView` 的监听，并异步销毁底层流资源

### 3.7 设置音量

```java
player.setVolume(0.5f);
```

说明：

- 音量范围为 `0.0f ~ 1.0f`
- `0.0f` 表示静音，`1.0f` 表示原始音量
- 超出范围会抛出 `IllegalArgumentException`
- 音量设置会绑定在当前 `StreamPlayer` 实例上
- 切流、断流恢复、音频组件重建后，会继续沿用最近一次设置的音量

### 3.8 获取当前音量

```java
float volume = player.getVolume();
```

说明：

- 返回当前 `StreamPlayer` 实例维护的音量值
- 默认值为 `1.0f`

### 3.9 动态挂载预览 Surface

```java
player.attachSurface(surfaceView);
```

说明：

- 适合先 headless 分析、后续再上屏预览的场景
- `renderlessMode(true)` / `analysisOnly(true)` 下不要求先有 `Surface`
- 挂载后复用当前流，不需要重新拉流

### 3.10 动态移除预览 Surface

```java
player.detachSurface();
```

说明：

- 适合从“分析 + 预览”回到“纯分析”模式
- 仅移除预览，不会自动停止流
- 与 `setBuiltinRenderEnabled(false)` 不同，这是 surface 绑定层面的切换

### 3.11 YUV 导出控制

```java
YuvExportControlHandle handle = player.registerYuvProcessorWithExportControl(processor);
if (handle != null) {
    handle.setOutputFormat(YUVPixelFormat.NV12);
    handle.disableExport();
}
```

说明：

- 这是面向低频导出和调试场景的入口
- 频率由调用层自己调度，native 不会替你做 fps 限制
- `setOutputFormat(...)` 只决定导出的 YUV 布局，不改变频率语义
- `YUV420P` 兼容性最高；`NV12` / `NV21` 适合调用层明确要半平面输出的场景
- 如果不需要导出，直接保持 `disableExport()`
- 如果需要持续导出，再切换为 `enableMetadataContinuous()` 或 `enableFrameDataContinuous()`
- 资源释放时调用 `handle.close()`

---

## 四、事件回调

`StreamPlayer` 支持轻量事件挂点，不要求业务实现一个“大 Listener”。

### 4.1 状态变化

```java
player.setOnStateChanged(state -> {
    Log.i(TAG, "状态: " + state.getStreamStateCode());
});
```

### 4.2 播放开始

```java
player.setOnPlaybackStarted(videoInfo -> {
    Log.i(TAG, "播放成功: " + videoInfo.width + "x" + videoInfo.height);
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

- 回调默认在哪个线程触发，不应在文档里做强依赖假设；如果要更新 UI，建议自行切回主线程
- `setOnStateChanged(...)`、`setOnPlaybackStarted(...)`、`setOnRecordingStarted(...)`、`setOnError(...)` 在某些场景下会做状态回放，方便页面晚绑定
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
        .decodeMode(StreamConfig.DecodeMode.HARDWARE)
        .audioEnabled(true)
        .rtspTransport(StreamConfig.TransportProtocol.AUTO)
        .bufferSize(4096)
        .timeout(10000)
        .enableFastSeek(true)
        .hardwareRenderMode(StreamConfig.HardwareRenderMode.SURFACE_DIRECT)
        .renderlessMode(false)
        .analysisOnly(false)
        .latencyMode(StreamConfig.LatencyMode.ULTRA_LOW_LATENCY)
        .clockPolicy(StreamConfig.ClockPolicy.AUTO)
        .audioInitBufferMs(40)
        .recoveryEnabled(true)
        .recoveryMaxAttempts(3)
        .recoveryIntervalMs(300)
        .recoveryNoPacketTimeoutMs(1500)
        .recoveryConnectTimeoutMs(3000)
        .build();
```

### 5.2 常用配置项说明

- `decodeMode(DecodeMode)`
  解码模式，支持 `HARDWARE / SOFTWARE`。默认 `HARDWARE`。
- `hardwareRenderMode(HardwareRenderMode)`
  硬解渲染模式，仅在 `decodeMode(HARDWARE)` 下可设置。支持：
  - `SURFACE_DIRECT`：默认模式，MediaCodec 直接渲染到 Surface，预览开销最低
  - `OPENGL_TEXTURE`：硬解 + OpenGL 纹理渲染，适合低延迟预览、截图、录制，以及 YUV 观察回调；如需不传 `SurfaceView` 先启动，再后续上屏，需同时开启 `renderlessMode(true)`
  - `CPU_FRAME_OPENGL`：硬解输出 CPU 帧后再走 OpenGL 上传，属于特定调试/兼容模式，性能不如前两者
- `softwareRenderMode(SoftwareRenderMode)`
  软解渲染模式，仅在 `decodeMode(SOFTWARE)` 下可设置。支持：
  - `OPENGL`：默认模式，软解后走 OpenGL 渲染
  - `SURFACE`：软解后走软件渲染输出
- `audioEnabled(boolean)`
  是否启用音频。
- `rtspTransport(TransportProtocol)`
  RTSP 传输协议，可选 `AUTO / TCP / UDP / MULTICAST`。
- `rtspKeepAliveEnabled(boolean)`
  是否启用 RTSP Keep-Alive。
- `rtspKeepAliveInterval(int)`
  RTSP Keep-Alive 间隔，单位秒。
- `bufferSize(int)`
  网络缓冲区大小。
- `timeout(int)`
  超时时间，单位毫秒。
- `enableFastSeek(boolean)`
  低延迟模式下是否启用更激进的 fastseek 策略。
- `renderlessMode(boolean)`
  正式启用“无渲染可启动”模式。该模式下播放器可以在没有 `SurfaceView` 的情况下完成建流、解码、YUV 输出，后续仍可通过 `attachSurface(...)` 动态挂载预览。
- `analysisOnly(boolean)`
  面向 AI / 统计场景的纯分析模式。会隐式启用 `renderlessMode(true)`，用于表达“不以上屏为前提”的播放语义。
- `latencyMode(LatencyMode)`
  延迟模式，可选 `BALANCED / ULTRA_LOW_LATENCY`。
- `clockPolicy(ClockPolicy)`
  主时钟策略，可选 `AUTO / AUDIO_MASTER / VIDEO_MASTER`。
- `audioInitBufferMs(int)`
  音频初始化缓冲时长，单位毫秒。

补充说明：

- `decodeMode(HARDWARE)` 下只能设置 `hardwareRenderMode(...)`，不能再设置 `softwareRenderMode(...)`
- `decodeMode(SOFTWARE)` 下只能设置 `softwareRenderMode(...)`，不能再设置 `hardwareRenderMode(...)`
- 默认配置等价于：硬解 + `SURFACE_DIRECT`
- 如果使用 `hardwareRenderMode(OPENGL_TEXTURE)` 且希望“先不传 `SurfaceView` 启动，后续再 `attachSurface(...)` 上屏”，必须同时设置 `renderlessMode(true)`
- 如果你的目标是“硬解 + OpenGL + 低延迟显示”，推荐：

```java
new StreamConfig.Builder(url)
        .decodeMode(StreamConfig.DecodeMode.HARDWARE)
        .hardwareRenderMode(StreamConfig.HardwareRenderMode.OPENGL_TEXTURE)
        .latencyMode(StreamConfig.LatencyMode.ULTRA_LOW_LATENCY)
        .build();
```

- `setBuiltinRenderEnabled(false)` 是运行时渲染开关，不等同于 headless 模式本身
- `analysisOnly(true)` 会隐式启用 `renderlessMode(true)`，并要求 `audioEnabled(false)`

### 5.3 Headless 分析示例

```java
StreamConfig config = new StreamConfig.Builder(url)
        .analysisOnly(true)
        .audioEnabled(false)
        .build();

StreamPlayer player = StreamPlayer.playWithConfig(this, config);

player.setOnPlaybackStarted(videoInfo -> {
    player.registerYuvProcessor(new IYUVFrameProcessor() {
        @Override
        public YUVProcessMode getProcessMode() {
            return YUVProcessMode.OBSERVE_ONLY;
        }

        @Override
        public YUVProcessResult onProcessFrame(YUVFrameInfo frame) {
            Log.i(TAG, "分析帧: " + frame.width + "x" + frame.height);
            return YUVProcessResult.passthrough();
        }
    });
});

player.attachSurface(surfaceView);   // 需要预览时再挂载
player.detachSurface();              // 回到纯分析模式
```

### 5.4 断流恢复相关参数

- `recoveryEnabled(boolean)`
  是否启用 native 自动断流恢复。通常建议保持开启。
- `recoveryMaxAttempts(int)`
  最大恢复尝试次数。
- `recoveryIntervalMs(int)`
  两次恢复之间的等待时间。
- `recoveryNoPacketTimeoutMs(int)`
  连续无包多久判定为坏流。
- `recoveryConnectTimeoutMs(int)`
  单次恢复连接等待上限。

推荐默认值：

- `recoveryEnabled=true`
- `recoveryMaxAttempts=3`
- `recoveryIntervalMs=300`
- `recoveryNoPacketTimeoutMs=1500`
- `recoveryConnectTimeoutMs=3000`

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
        .outputPath("/sdcard/Movies/capture_01.jpg")
        .returnBytes(false)
        .returnBitmap(false)
        .build();

player.captureFrame(request, result -> {
    Log.i(TAG, "截图成功: " + result.getOutputPath());
});
```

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
  截图超时时间。
- `outputPath(String)`
  输出文件路径。
- `returnBitmap(boolean)`
  是否返回 `Bitmap`。
- `returnBytes(boolean)`
  是否返回图片字节数组。
- `imageFormat(ImageFormat)`
  图片格式，目前支持 `JPEG / PNG`。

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
- `getCaptureBackend()`
  截图后端，可能为 `OPENGL_FBO / SOFTWARE_CPU / PIXEL_COPY / UNKNOWN`。
- `getCaptureMode()`
  截图模式，可能为 `NATIVE_PIPELINE / PIXEL_COPY`。
- `recycleBitmap()`
  主动释放 Bitmap 内存。

### 6.6 截图错误码

错误码定义在 `FrameCaptureErrorCode`：

- `CAPTURE_ERROR_INVALID_ARGUMENT (-20001)`
- `CAPTURE_ERROR_UNSUPPORTED (-20002)`
- `CAPTURE_ERROR_SURFACE_NOT_READY (-20003)`
- `CAPTURE_ERROR_CAPTURE_IN_PROGRESS (-20004)`
- `CAPTURE_ERROR_PIXEL_COPY_FAILED (-20005)`
- `CAPTURE_ERROR_IO_FAILED (-20006)`
- `CAPTURE_ERROR_TIMEOUT (-20007)`
- `CAPTURE_ERROR_INTERNAL (-20008)`

### 6.7 使用建议

- 若仅需落盘，建议使用 `returnBytes(false)` 和 `returnBitmap(false)`，降低 Java 堆峰值
- 高分辨率设备建议显式设置 `targetWidth`
- `Bitmap` 如果不再使用，建议调用 `result.recycleBitmap()`

---

## 七、录制功能

### 7.1 开始录制

```java
player.startRecording("/sdcard/record.mp4");
```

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

- 重复调用 `startRecording()`，在当前实现下会安全返回
- 如果调用 `stop()`，当前流上的录制也会一并停止
- 如果调用 `release()`，录制状态也会被清理

---

## 八、YUV 数据处理

> 当前 YUV 暴露能力分三类：
> 1. 软件解码链路：支持 `OBSERVE_ONLY / PROCESS_AND_RENDER / CUSTOM_RENDER_ONLY / IAsyncYUVProcessor`，并支持导出意图控制
> 2. 硬解 + OpenGL 纹理链路：支持 `OBSERVE_ONLY / IAsyncYUVProcessor`，并支持导出意图控制
> 3. 导出意图控制：调用层可显式决定某个 processor 当前是否要导出，以及导出下一帧还是持续导出
>
> 补充说明：
> - `decodeMode(HARDWARE) + hardwareRenderMode(OPENGL_TEXTURE)` 时，YUV 回调来自 OpenGL 离屏回读并统一导出为 `YUV420P`
> - 这条硬解 OpenGL YUV 回调链路会引入额外 GPU -> CPU 回读与像素格式转换开销
> - 软件解码链路和硬解 OpenGL 链路都已接入同一套导出意图控制，`disableExport()` 后都不会再继续进入 YUV 分发入口
> - `PROCESS_AND_RENDER` / `CUSTOM_RENDER_ONLY` 当前仍主要由软件解码链路消费
> - `IAsyncYUVProcessor` 在软件解码链路触发；在 `decodeMode(HARDWARE) + hardwareRenderMode(OPENGL_TEXTURE)` 下也可用于异步观察分析
> - 纯硬解 Surface 直出模式不提供可用的 YUV 处理回调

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

如果调用层希望控制导出频率，不要使用旧的“注册即持续导出”方式，改为使用导出控制句柄：

```java
YuvExportControlHandle handle = player.registerYuvProcessorWithExportControl(processor);
if (handle != null) {
    handle.setOutputFormat(YUVPixelFormat.NV12);
    handle.disableExport();
}
```

说明：

- `registerYuvProcessorWithExportControl(...)` 返回 `YuvExportControlHandle`
- `disableExport()` 表示当前不导出
- `enableMetadataContinuous()` 表示持续导出 metadata
- `enableFrameDataContinuous()` 表示持续导出真实 YUV
- `requestNextMetadata()` 表示只请求下一帧 metadata
- `requestNextFrameData()` 表示只请求下一帧真实 YUV
- `setOutputFormat(YUVPixelFormat format)` 表示设置该导出句柄期望收到的 YUV 输出布局
- `close()` 会关闭该导出控制句柄
- 句柄关闭后，不应再继续调用其导出控制方法

补充说明：

- 上述方法都只是“当前导出意图/格式状态”的设置，不包含 native 自己的限频逻辑
- 如果业务想做 1fps、5fps、10fps 等限频，请继续用 `requestNextFrameData()` / `requestNextMetadata()` 自己调度
- `setOutputFormat(...)` 会影响 native 侧 readback / YUV 组包成本：
  - 硬解 OpenGL 链路下，请求 `NV12` 时可直接输出半平面 UV，减少 CPU 拆 U/V 成本
  - 请求 `YUV420P` 时，会回到兼容性优先的平面输出
  - 请求 `NV21` 时，会输出 VU 交错布局
- 同一流如果多个导出句柄对输出格式要求冲突，native 会回退到 `YUV420P`

### 8.1.2 用 one-shot 控制导出频率

如果业务想要 1fps、5fps 之类的导出频率，频率应由调用层自己调度，而不是交给 native 推导。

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

这类 one-shot 调度适合：

- AI 低频分析
- 偶发导出一帧做调试
- 控制 1fps / 5fps / 10fps 的 CPU 回读开销

如果业务更关心吞吐而不是兼容性，建议优先尝试 `YUVPixelFormat.NV12`。

### 8.2 注销处理器

```java
boolean success = player.unregisterYuvProcessor(processor);
```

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

- 软件解码链路：支持
- 硬解 + `OPENGL_TEXTURE`：支持
- 硬解 + `SURFACE_DIRECT`：不建议依赖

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

- 输出 `ByteBuffer` 必须是 `DirectByteBuffer`
- 当前可渲染输出格式为 `YUV420P / NV12 / NV21`
- 该模式当前仅软件解码链路真正消费，硬解链路不会应用处理后的输出

#### `CUSTOM_RENDER_ONLY`

适合完全自定义渲染，跳过内置渲染：

```java
return YUVProcessResult.skipRender();
```

支持范围：

- 软件解码链路：支持
- 硬解链路：不会关闭默认硬件渲染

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
        // 仅为满足接口实现保留；默认异步链路不会执行这里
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

- 异步处理器默认只走 `processFrameAsync()` 链路，不再额外触发 `onProcessFrame()`
- 由于接口继承关系，仍需实现 `onProcessFrame()`，但默认异步链路不会调用它
- 如需统计异步提交次数，应在 `processFrameAsync()` 内计数，而不是依赖 `onProcessFrame()`
- `processFrameAsync()` 在独立线程执行
- 传入的 `frame` 为异步专用 owned snapshot，可安全跨线程持有
- 可通过 `getSnapshotCopyMode()` 控制复制粒度，如仅复制亮度平面
- 异步任务超时后会被标记为失败并从 Native 跟踪队列移除
- 当前用于软件解码与硬解 OpenGL 观察分析链路，不直接影响硬件渲染结果
- 如果没有 active export intent，native 不会再为这些处理器付出多余的 readback / YUV 构造成本

补充：

- 软件解码链路和硬解 OpenGL 链路都支持同一套导出意图控制
- `disableExport()` / `requestNextFrameData()` / `enableFrameDataContinuous()` 并不只针对硬解
- `setOutputFormat(...)` 也不只针对硬解；软件解码链路同样会按目标格式把 `YUVFrameInfo.format` 暴露给调用层

### 8.6 内置渲染控制

```java
player.setBuiltinRenderEnabled(false);
boolean enabled = player.isBuiltinRenderEnabled();
int count = player.getYuvProcessorCount();
```

说明：

- `setBuiltinRenderEnabled(false)` 主要用于软件解码下的 `CUSTOM_RENDER_ONLY`
- 硬解模式下该设置不会关闭 MediaCodec 默认渲染

### 8.7 调试页示例

`HardwareGlRenderDebugActivity` 已接入 one-shot 导出控制：

- 平时 `disableExport()`
- 注册后先 `setOutputFormat(YUVPixelFormat.NV12)`
- 点击“保存YUV帧”时调用 `requestNextFrameData()`
- native 只在下一帧承担 YUV 导出成本

这类接入适合调试、离线验证和低频导出，不适合作为持续高频导出策略。

### 8.8 `YUVFrameInfo` 常用字段

- `streamId`
- `width / height`
- `yStride / uvStride`
- `pts`
- `frameIndex`
- `format`
- `yBuffer / uBuffer / vBuffer`

注意：

- `yBuffer/uBuffer/vBuffer` 是 `DirectByteBuffer`
- 这些 buffer 仅在回调期间有效
- 如果需要长期持有，请复制数据或调用转换方法
- 在线路 `HARDWARE + OPENGL_TEXTURE` 下，同步观察回调收到的格式默认统一为 `YUV420P`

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

---

## 九、画面变换

> 注意：画面变换功能通常要求软件解码模式。
> 即在创建播放器时使用 `decodeMode(StreamConfig.DecodeMode.SOFTWARE)`。

`VideoTransformManager` 仍然是独立扩展模块，但调用方式建议基于 `player.getStreamId()`。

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

### 10.4 全局静态方法

```java
StreamPlayer.setLogLevel(level);
StreamPlayer.enableLogging(true);
StreamPlayer.onAppBackground();
StreamPlayer.onAppForeground();
```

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

### 11.2 `PlayerStateSnapshot`

说明：播放器当前状态快照，适合页面层直接驱动 UI。

常用字段含义：

- `getStreamId()`
  当前流 ID。
- `isCreated()`
  底层流是否已创建。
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
  当前 native 状态码包装值。
- `getLastErrorCode()`
  最近一次错误码。
- `getLastErrorMessage()`
  最近一次错误信息。
- `getCurrentUrl()`
  当前播放源 URL。
- `getLastVideoInfo()`
  最近一次拿到的视频信息。
- `getVolume()`
  当前播放器实例维护的音量值，范围 `0.0f ~ 1.0f`。

### 11.3 `StreamConfig`

说明：播放配置对象，只有在需要调参时才需要显式构造。

核心字段：

- `getUrl()`
  播放地址。
- `getDecodeMode()`
  解码模式。
- `getHardwareRenderMode()`
  硬解渲染模式。
- `getSoftwareRenderMode()`
  软解渲染模式。
- `isAudioEnabled()`
  是否启用音频。
- `getRtspOptions().getTransportProtocol()`
  RTSP 传输协议。
- `getRtspOptions().isEnableKeepAlive()`
  RTSP Keep-Alive 是否开启。
- `getRtspOptions().getKeepAliveInterval()`
  RTSP Keep-Alive 间隔秒数。
- `getBufferSize()`
  缓冲区大小。
- `getTimeoutMs()`
  超时时间。
- `isEnableFastSeek()`
  是否启用 fastseek。
- `isRenderlessMode()`
  是否启用无渲染模式。
- `isAnalysisOnly()`
  是否启用纯分析模式。
- `getLatencyMode()`
  延迟模式。
- `getClockPolicy()`
  主时钟策略。
- `getAudioInitBufferMs()`
  音频初始化缓冲。
- `getRecoveryOptions().isEnabled()`
  是否开启断流恢复。
- `getRecoveryOptions().getMaxAttempts()`
  最大恢复次数。
- `getRecoveryOptions().getIntervalMs()`
  恢复重试间隔。
- `getRecoveryOptions().getNoPacketTimeoutMs()`
  无包判定阈值。
- `getRecoveryOptions().getConnectTimeoutMs()`
  单次恢复连接超时。

### 11.4 `StreamStateCode`

说明：native 流状态码的 Java 枚举包装。

常见状态包括：

- `IDLE`
- `READY`
- `CONNECTING`
- `CONNECTED`
- `PLAYING`
- `RECOVERING`
- `STOPPING`
- `ERROR`
- `DISCONNECTED`
- `SURFACE_PENDING`

### 11.5 `StreamErrorCode`

说明：native 错误码的 Java 枚举包装。

常见错误包括：

- `INVALID_STATE`
- `NETWORK_TIMEOUT`
- `NETWORK_ERROR`
- `RENDER_ERROR`
- `CONNECTION_FAILED`
- `RECONNECTION_FAILED`
- `STREAM_INFO_FAILED`
- `DECODE_FAILED`
- `CLEANUP_FAILED`
- `UNKNOWN_ERROR`

### 11.6 `FrameCaptureRequest`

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

### 11.7 `FrameCaptureResult`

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

### 11.8 `YUVFrameInfo`

说明：YUV 回调中的单帧信息，`ByteBuffer` 只在回调期间有效。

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

### 11.9 `YUVConvertedFrame`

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

### 11.10 `YUVProcessResult`

说明：YUV 处理器返回结果，用来决定后续渲染行为。

补充：

- `RENDER_PROCESSED` 当前只在软件解码链路真正影响渲染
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

### 11.11 `YUVPixelFormat`

说明：YUV 像素格式枚举。

常见值：

- `YUV420P`
- `NV12`
- `NV21`
- `UNKNOWN`

### 11.12 `YUVProcessMode`

说明：YUV 处理模式枚举。

常见值：

- `OBSERVE_ONLY`
- `PROCESS_AND_RENDER`
- `CUSTOM_RENDER_ONLY`

补充：

- `PROCESS_AND_RENDER` 与 `CUSTOM_RENDER_ONLY` 当前仅 software pipeline 生效
- 硬解模式下不会触发对应的渲染控制

### 11.13 `YuvPerformanceStats`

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

### 11.14 `YuvMemoryStats`

说明：YUV 处理内存统计对象。

字段：

- `bufferPoolSize`
- `totalMemory`

---

## 结论

如果你只需要普通播放接入，记住这一条就够了：

```java
StreamPlayer player = StreamPlayer.play(this, surfaceView, url);
```

只有在以下场景再往下用扩展能力：

- 需要调参时，使用 `StreamConfig.Builder`
- 需要监听事件时，使用 `setOnError / setOnStateChanged / setOnPlaybackStarted / setOnPlaybackStopped`
- 需要截图、录制、YUV、变换时，再调用对应扩展方法

普通播放接入优先围绕 `StreamPlayer` 组织代码。
