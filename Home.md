# Android API 参考文档

本文档介绍 FFmpegStreamPlayer Android 调用层的所有 API 使用方法。

---

## 目录

- [一、基础配置](#一基础配置)
- [二、流管理](#二流管理)
- [三、播放控制](#三播放控制)
- [四、Surface 管理](#四surface-管理)
- [五、录制功能](#五录制功能)
- [六、YUV 数据处理](#六yuv-数据处理)
- [七、画面变换管理](#七画面变换管理)
- [八、统计和状态查询](#八统计和状态查询)
- [九、生命周期管理](#九生命周期管理)
- [十、配置管理](#十配置管理)
- [十一、数据模型](#十一数据模型)

---

## 一、基础配置

### 1.1 引入依赖

在 `app/build.gradle` 中添加：

```kotlin
dependencies {
    implementation(fileTree(mapOf("dir" to "libs", "include" to listOf("*.aar"))))
}
```

### 1.2 添加权限

在 `AndroidManifest.xml` 中添加：

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

---

## 二、流管理

### 2.1 创建流

#### 方法 1：使用默认配置（硬件解码）

```java
int streamId = FFmpegRTSPLibrary.createStream("rtsp://your-server/stream");
```

#### 方法 2：指定解码模式

```java
// useSoftwareDecode: true=软件解码, false=硬件解码
int streamId = FFmpegRTSPLibrary.createStreamWithDecodeMode(url, true);
```

#### 方法 3：指定解码模式和音频开关

```java
// 参数: url, useSoftwareDecode(是否软件解码), audioEnabled(是否启用音频)
int streamId = FFmpegRTSPLibrary.createStreamWithOptions(url, false, true);
```

> **注意**：此方法已废弃，推荐使用 `StreamConfig` 方式（方法 4）。

#### 方法 4：使用 StreamConfig（推荐，支持完整配置）

```java
StreamConfig config = new StreamConfig.Builder(url)
        .useSoftwareDecode(false)              // 是否使用软件解码
        .audioEnabled(true)                    // 是否启用音频
        .transportProtocol(TransportProtocol.AUTO)  // 传输协议
        .bufferSize(4096)                      // 缓冲区大小（字节）
        .timeout(10000)                        // 超时时间（毫秒）
        .proxyUrl("http://proxy.example.com") // 代理URL（可选）
        .proxyUsername("user")                 // 代理用户名（可选）
        .proxyPassword("pass")                // 代理密码（可选）
        .enableKeepAlive(true)                 // 是否启用Keep-Alive
        .keepAliveInterval(30)                 // Keep-Alive间隔（秒）
        .rendererType(RendererType.AUTO)       // 渲染器类型
        .build();

int streamId = FFmpegRTSPLibrary.createStream(config);
```

**返回值**：成功返回流ID（≥0），失败返回-1

### 2.2 切换流URL

```java
FFmpegRTSPLibrary.changeStreamUrlAsync(streamId, newUrl, 
    new FFmpegCallbacks.StreamChangeCallback() {
        @Override
        public void onStreamChanged(int streamId, String newUrl, VideoInfo videoInfo) {
            Log.i(TAG, "URL切换成功: " + newUrl);
        }

        @Override
        public void onStreamChangeError(int streamId, int errorCode, String errorMessage) {
            Log.e(TAG, "URL切换失败: " + errorMessage);
        }
    });
```

### 2.3 销毁流

#### 销毁单个流

```java
FFmpegRTSPLibrary.destroyStreamAsync(streamId);
```

#### 销毁所有流

```java
FFmpegRTSPLibrary.destroyAllStreamsAsync();
```

### 2.4 销毁管理器（完全清理）

```java
int result = FFmpegRTSPLibrary.destroyManager();//应用销毁的时候调用
// result: 0=成功, -1=失败
```

---

## 三、播放控制

### 3.1 开始播放

```java
FFmpegRTSPLibrary.startPlayAsync(streamId, new FFmpegCallbacks.PlaybackStartCallback() {
    @Override
    public void onPlaybackStarted(int streamId, VideoInfo videoInfo) {
        if (videoInfo != null) {
            Log.i(TAG, "视频信息: " + videoInfo.width + "x" + videoInfo.height +
                       ", fps=" + videoInfo.fps + ", codec=" + videoInfo.codec);
        }
    }

    @Override
    public void onPlaybackError(int streamId, int errorCode, String errorMessage) {
        Log.e(TAG, "播放失败: " + errorCode + " - " + errorMessage);
    }
});
```

### 3.2 停止播放

```java
FFmpegRTSPLibrary.stopPlayAsync(streamId, new FFmpegCallbacks.PlaybackStopCallback() {
    @Override
    public void onPlaybackStopped(int streamId) {
        Log.i(TAG, "播放停止");
    }

    @Override
    public void onPlaybackError(int streamId, int errorCode, String errorMessage) {
        Log.e(TAG, "停止失败: " + errorCode + " - " + errorMessage);
    }
});
```

---

## 四、Surface 管理

### 4.1 设置 Surface

```java
Surface surface = surfaceView.getHolder().getSurface();
int result = FFmpegRTSPLibrary.setSurface(streamId, surface);
// result: 0=成功, -1=失败
```

### 4.2 Surface 生命周期回调

```java
@Override
public void surfaceCreated(SurfaceHolder holder) {
    if (currentStreamId >= 0) {
        FFmpegRTSPLibrary.onSurfaceCreated(currentStreamId, holder.getSurface());
    }
}

@Override
public void surfaceDestroyed(SurfaceHolder holder) {
    if (currentStreamId >= 0) {
        FFmpegRTSPLibrary.onSurfaceDestroyed(currentStreamId);
    }
}
```

---

## 五、录制功能

### 5.1 开始录制

```java
FFmpegRTSPLibrary.startRecordingAsync(streamId, "/sdcard/record.mp4",
    new FFmpegCallbacks.RecordingStartCallback() {
        @Override
        public void onRecordingStarted(int streamId, String outputPath) {
            Log.i(TAG, "录制开始: " + outputPath);
        }

        @Override
        public void onRecordingError(int streamId, int errorCode, String errorMessage) {
            Log.e(TAG, "录制失败: " + errorCode + " - " + errorMessage);
        }
    });
```

### 5.2 停止录制

```java
FFmpegRTSPLibrary.stopRecordingAsync(streamId, new FFmpegCallbacks.RecordingStopCallback() {
    @Override
    public void onRecordingStopped(int streamId) {
        Log.i(TAG, "录制停止");
    }

    @Override
    public void onRecordingError(int streamId, int errorCode, String errorMessage) {
        Log.e(TAG, "停止录制失败: " + errorCode + " - " + errorMessage);
    }
});
```

---

## 六、YUV 数据处理

> **注意**：YUV 数据处理功能仅在**软件解码模式**下可用。

### 6.1 注册 YUV 处理器

```java
IYUVFrameProcessor processor = new IYUVFrameProcessor() {
    @Override
    public int getPriority() {
        return 100; // 优先级，数值越小优先级越高
    }

    @Override
    public YUVProcessMode getProcessMode() {
        return YUVProcessMode.OBSERVE_ONLY; // 只读观察模式
    }

    @Override
    public YUVProcessResult onProcessFrame(YUVFrameInfo frame) {
        // frame.yBuffer, frame.uBuffer, frame.vBuffer: DirectByteBuffer（零拷贝）
        // frame.width, frame.height: 分辨率
        // frame.pts: 时间戳（微秒）
        // frame.frameIndex: 帧序号
        
        // 处理逻辑...
        
        return YUVProcessResult.passthrough(); // 透传，不影响渲染
    }

    @Override
    public void onRegistered(int streamId) {
        Log.i(TAG, "处理器已注册: streamId=" + streamId);
    }

    @Override
    public void onUnregistered(int streamId) {
        Log.i(TAG, "处理器已注销: streamId=" + streamId);
    }
};

boolean success = FFmpegRTSPLibrary.registerYUVProcessor(streamId, processor);
```

### 6.2 处理模式说明

#### OBSERVE_ONLY（只读观察）

```java
@Override
public YUVProcessMode getProcessMode() {
    return YUVProcessMode.OBSERVE_ONLY;
}

@Override
public YUVProcessResult onProcessFrame(YUVFrameInfo frame) {
    // AI 分析、数据统计等
    // 返回透传，不影响原始渲染
    return YUVProcessResult.passthrough();
}
```

#### PROCESS_AND_RENDER（处理并渲染）

```java
@Override
public YUVProcessMode getProcessMode() {
    return YUVProcessMode.PROCESS_AND_RENDER;
}

@Override
public YUVProcessResult onProcessFrame(YUVFrameInfo frame) {
    // 应用滤镜、美颜等效果
    ByteBuffer processedY = applyFilter(frame.yBuffer);
    ByteBuffer processedU = applyFilter(frame.uBuffer);
    ByteBuffer processedV = applyFilter(frame.vBuffer);
    
    // 返回处理后的数据，替换原始渲染
    return YUVProcessResult.renderProcessed(processedY, processedU, processedV);
}
```

#### CUSTOM_RENDER_ONLY（自定义渲染）

```java
@Override
public YUVProcessMode getProcessMode() {
    return YUVProcessMode.CUSTOM_RENDER_ONLY;
}

@Override
public YUVProcessResult onProcessFrame(YUVFrameInfo frame) {
    // 自定义 OpenGL 渲染
    glRenderer.updateTexture(frame.yBuffer, frame.uBuffer, frame.vBuffer);
    
    // 跳过内置渲染
    return YUVProcessResult.skipRender();
}
```

### 6.3 注销 YUV 处理器

```java
boolean success = FFmpegRTSPLibrary.unregisterYUVProcessor(streamId, processor);
```

### 6.4 清空所有 YUV 处理器

```java
FFmpegRTSPLibrary.clearYUVProcessors(streamId);
```

### 6.5 内置渲染控制

#### 禁用内置渲染

```java
FFmpegRTSPLibrary.setBuiltinRenderEnabled(streamId, false);
```

#### 检查内置渲染状态

```java
boolean enabled = FFmpegRTSPLibrary.isBuiltinRenderEnabled(streamId);
```

#### 获取处理器数量

```java
int count = FFmpegRTSPLibrary.getYUVProcessorCount(streamId);
```

### 6.6 异步 YUV 处理

对于耗时操作（如 AI 分析、复杂图像处理），可以使用 `IAsyncYUVProcessor` 接口，避免阻塞解码线程。

```java
IAsyncYUVProcessor asyncProcessor = new IAsyncYUVProcessor() {
    @Override
    public YUVProcessMode getProcessMode() {
        return YUVProcessMode.OBSERVE_ONLY;
    }

    @Override
    public YUVProcessResult onProcessFrame(YUVFrameInfo frame) {
        // 同步快速返回（不阻塞解码线程）
        return YUVProcessResult.passthrough();
    }

    @Override
    public CompletableFuture<YUVProcessResult> processFrameAsync(YUVFrameInfo frame) {
        // 异步处理（在独立线程执行，不阻塞解码线程）
        return CompletableFuture.supplyAsync(() -> {
            // 执行耗时AI分析（如人脸检测、物体识别）
            List<FaceRect> faces = detectFaces(frame);
            
            // 更新UI（切换到主线程）
            new Handler(Looper.getMainLooper()).post(() -> {
                updateFaceOverlay(faces);
            });
            
            return YUVProcessResult.passthroughWithMetadata(faces);
        });
    }

    @Override
    public long getAsyncTimeout() {
        return 2000; // 异步处理超时时间（毫秒），默认1000ms
    }

    @Override
    public void onAsyncProcessComplete(int streamId, long frameIndex, YUVProcessResult result) {
        Log.i(TAG, "异步处理完成: frameIndex=" + frameIndex);
    }

    @Override
    public void onAsyncProcessError(int streamId, long frameIndex, Throwable error) {
        Log.e(TAG, "异步处理失败: frameIndex=" + frameIndex, error);
    }
};

// 注册异步处理器
FFmpegRTSPLibrary.registerYUVProcessor(streamId, asyncProcessor);
```

**注意事项**：
- `onProcessFrame()` 仍会被调用，应快速返回
- `processFrameAsync()` 在独立线程执行，不会阻塞解码
- 超时任务会被自动取消
- 异步处理结果不会影响渲染（除非在回调中手动处理）

### 6.7 YUV 性能统计

```java
// 获取性能统计
FFmpegRTSPLibrary.PerformanceStats stats = 
    FFmpegRTSPLibrary.getYUVPerformanceStats(streamId);
if (stats != null) {
    Log.i(TAG, "处理帧数: " + stats.totalFramesProcessed);
    Log.i(TAG, "平均处理时间: " + stats.avgProcessingTimeMs + "ms");
    Log.i(TAG, "最大处理时间: " + stats.maxProcessingTimeMs + "ms");
    Log.i(TAG, "异步任务提交数: " + stats.asyncTasksSubmitted);
    Log.i(TAG, "异步任务完成数: " + stats.asyncTasksCompleted);
}

// 获取内存统计
FFmpegRTSPLibrary.MemoryStats memory = 
    FFmpegRTSPLibrary.getYUVMemoryStats(streamId);
if (memory != null) {
    Log.i(TAG, "缓冲区池大小: " + memory.bufferPoolSize);
    Log.i(TAG, "DirectBuffer数量: " + memory.directBufferCount);
}

// 重置性能统计
FFmpegRTSPLibrary.resetYUVPerformanceStats(streamId);
```

---

## 七、画面变换管理

> **注意**：画面变换功能仅在**软件解码模式**下可用。

### 7.1 画面旋转

```java
import com.jxj.ffmpegrtsp.lib.transform.VideoTransformManager;

// 设置旋转角度（枚举方式）
VideoTransformManager.setRotation(streamId, VideoTransformManager.Rotation.ROTATION_90);

// 设置旋转角度（度数方式）
VideoTransformManager.setRotationDegrees(streamId, 90); // 0/90/180/270

// 获取当前旋转角度
VideoTransformManager.Rotation rotation = VideoTransformManager.getRotation(streamId);

// 快速旋转到下一个角度（循环：0° -> 90° -> 180° -> 270° -> 0°）
VideoTransformManager.Rotation next = VideoTransformManager.rotateNext(streamId);
```

**旋转角度枚举**：
- `ROTATION_0`: 不旋转
- `ROTATION_90`: 顺时针旋转 90 度
- `ROTATION_180`: 旋转 180 度
- `ROTATION_270`: 顺时针旋转 270 度（逆时针 90 度）

### 7.2 水平镜像

```java
// 设置水平镜像（常用于前置摄像头，实现左右翻转）
VideoTransformManager.setMirrorHorizontal(streamId, true);

// 获取水平镜像状态
boolean isMirrored = VideoTransformManager.getMirrorHorizontal(streamId);

// 切换水平镜像状态
boolean newState = VideoTransformManager.toggleMirror(streamId);
```

### 7.3 垂直翻转

```java
// 设置垂直翻转
VideoTransformManager.setFlipVertical(streamId, true);

// 获取垂直翻转状态
boolean isFlipped = VideoTransformManager.getFlipVertical(streamId);

// 切换垂直翻转状态
boolean newState = VideoTransformManager.toggleFlip(streamId);
```

### 7.4 缩放模式

```java
// 设置缩放模式
VideoTransformManager.setScaleType(streamId, VideoTransformManager.ScaleType.FIT_CENTER);

// 获取当前缩放模式
VideoTransformManager.ScaleType scaleType = VideoTransformManager.getScaleType(streamId);
```

**缩放模式枚举**：
- `FIT_CENTER`: 保持比例居中（可能有黑边）
- `FIT_XY`: 拉伸填满（可能变形）
- `CENTER_CROP`: 保持比例裁剪填满
- `CENTER_INSIDE`: 保持比例完整显示

### 7.5 电子放大

```java
// 设置电子放大（监控场景常用，用于区域放大查看细节）
// zoomFactor: 放大倍数（1.0=原始，2.0=2倍，最大8.0）
// centerX, centerY: 放大中心点坐标（0.0-1.0，0.5为画面中心）
VideoTransformManager.setZoom(streamId, 2.0f, 0.5f, 0.5f);

// 使用画面中心放大
VideoTransformManager.setZoom(streamId, 2.0f);
```

### 7.6 重置画面变换

```java
// 重置所有画面变换为默认值
VideoTransformManager.resetTransform(streamId);
```

### 7.7 OSD 叠加（监控场景）

```java
// 设置通道名称（如"大门入口"、"一楼大厅"）
VideoTransformManager.setChannelName(streamId, "大门入口");

// 设置是否显示时间戳
VideoTransformManager.setShowTimestamp(streamId, true);

// 设置是否显示录制指示器（录制时显示红色圆点）
VideoTransformManager.setShowRecordingIndicator(streamId, true);

// 设置报警闪烁（报警时画面边框闪烁）
VideoTransformManager.setAlarmBlink(streamId, true);
```

---

## 八、统计和状态查询

### 7.1 获取流统计信息

```java
String statsJson = FFmpegRTSPLibrary.getStreamStats(streamId);
// 返回 JSON 格式的统计信息字符串
```

### 7.2 获取活跃流数量

```java
int count = FFmpegRTSPLibrary.getActiveStreamCount();
```

---

## 九、生命周期管理

### 8.1 应用前后台切换

```java
@Override
protected void onPause() {
    super.onPause();
    FFmpegRTSPLibrary.onAppBackground();//可选
}

@Override
protected void onResume() {
    super.onResume();
    FFmpegRTSPLibrary.onAppForeground();//可选
}
```

### 8.2 Activity 销毁时清理

```java
@Override
protected void onDestroy() {
    super.onDestroy();
    FFmpegRTSPLibrary.destroyAllStreamsAsync();
}
```

---

## 十、配置管理

### 9.1 设置日志级别

```java
// 日志级别：0=VERBOSE, 1=DEBUG, 2=INFO, 3=WARN, 4=ERROR
FFmpegRTSPLibrary.setLogLevel(2);
```

### 9.2 启用/禁用日志

```java
FFmpegRTSPLibrary.enableLogging(true);  // 启用日志
FFmpegRTSPLibrary.enableLogging(false); // 禁用日志
```

---

## 十一、数据模型

### 10.1 StreamConfig

流配置类，使用 Builder 模式创建。

**字段说明**：

- `url`: 流地址（必需）
- `useSoftwareDecode`: 是否使用软件解码（默认 false）
- `audioEnabled`: 是否启用音频（默认 true）
- `transportProtocol`: 传输协议（AUTO/TCP/UDP/MULTICAST，默认 AUTO）
- `bufferSize`: 缓冲区大小（字节，默认 4096）
- `timeoutMs`: 超时时间（毫秒，默认 10000）
- `proxyUrl`: 代理URL（可选）
- `proxyUsername`: 代理用户名（可选）
- `proxyPassword`: 代理密码（可选）
- `enableKeepAlive`: 是否启用Keep-Alive（默认 true）
- `keepAliveInterval`: Keep-Alive间隔（秒，默认 30）
- `rendererType`: 渲染器类型（AUTO/SOFTWARE/OPENGL，默认 AUTO）

**枚举类型**：

```java
// 传输协议
StreamConfig.TransportProtocol.AUTO
StreamConfig.TransportProtocol.TCP
StreamConfig.TransportProtocol.UDP
StreamConfig.TransportProtocol.MULTICAST

// 渲染器类型
StreamConfig.RendererType.AUTO      // 自动选择
StreamConfig.RendererType.SOFTWARE  // 软件渲染
StreamConfig.RendererType.OPENGL    // OpenGL ES 渲染
```

### 10.2 VideoInfo

视频信息类。

```java
public class VideoInfo {
    public final int width;    // 视频宽度
    public final int height;   // 视频高度
    public final int fps;      // 视频帧率
    public final String codec; // 视频编码格式
}
```

### 10.3 YUVFrameInfo

YUV 帧信息类。

```java
public final class YUVFrameInfo {
    public final int streamId;        // 流ID
    public final int width;           // 视频宽度
    public final int height;          // 视频高度
    public final int yStride;         // Y平面步长
    public final int uvStride;        // UV平面步长
    public final long pts;             // 展示时间戳（微秒）
    public final long frameIndex;      // 帧序号
    public final YUVPixelFormat format; // 像素格式
    public final ByteBuffer yBuffer;   // Y平面数据（DirectByteBuffer）
    public final ByteBuffer uBuffer;   // U平面数据（DirectByteBuffer）
    public final ByteBuffer vBuffer;   // V平面数据（DirectByteBuffer，NV12/NV21为null）
    
    // 便捷方法
    public byte[] copyYData();         // 复制Y数据
    public byte[] copyUData();         // 复制U数据
    public byte[] copyVData();         // 复制V数据
    public boolean isPlanar();         // 是否为平面格式（YUV420P）
    public boolean isSemiPlanar();     // 是否为半平面格式（NV12/NV21）
}
```

### 10.4 YUVProcessMode

YUV 处理模式枚举。

```java
public enum YUVProcessMode {
    OBSERVE_ONLY,        // 只读观察模式
    PROCESS_AND_RENDER,  // 处理并渲染模式
    CUSTOM_RENDER_ONLY   // 自定义渲染模式
}
```

### 10.5 YUVProcessResult

YUV 处理结果类。

```java
// 静态工厂方法
YUVProcessResult.passthrough()                    // 透传
YUVProcessResult.passthroughWithMetadata(metadata) // 透传+元数据
YUVProcessResult.skipRender()                     // 跳过渲染
YUVProcessResult.renderProcessed(y, u, v)        // 使用处理后数据渲染
```

### 11.6 IAsyncYUVProcessor

异步 YUV 处理器接口，扩展 `IYUVFrameProcessor`。

```java
public interface IAsyncYUVProcessor extends IYUVFrameProcessor {
    // 异步处理 YUV 帧（在独立线程执行）
    CompletableFuture<YUVProcessResult> processFrameAsync(YUVFrameInfo frame);
    
    // 是否支持异步处理（默认 true）
    default boolean supportsAsync() { return true; }
    
    // 异步处理超时时间（毫秒，默认 1000）
    default long getAsyncTimeout() { return 1000; }
    
    // 异步处理完成回调（可选）
    default void onAsyncProcessComplete(int streamId, long frameIndex, YUVProcessResult result) {}
    
    // 异步处理失败回调（可选）
    default void onAsyncProcessError(int streamId, long frameIndex, Throwable error) {}
}
```

### 11.7 VideoTransformManager

画面变换管理器类。

**旋转角度枚举**：
```java
VideoTransformManager.Rotation.ROTATION_0    // 0度
VideoTransformManager.Rotation.ROTATION_90   // 90度
VideoTransformManager.Rotation.ROTATION_180 // 180度
VideoTransformManager.Rotation.ROTATION_270 // 270度
```

**缩放模式枚举**：
```java
VideoTransformManager.ScaleType.FIT_CENTER      // 保持比例居中
VideoTransformManager.ScaleType.FIT_XY          // 拉伸填满
VideoTransformManager.ScaleType.CENTER_CROP     // 保持比例裁剪填满
VideoTransformManager.ScaleType.CENTER_INSIDE   // 保持比例完整显示
```

### 11.8 FFmpegCallbacks

回调接口集合。

```java
// 播放开始回调
FFmpegCallbacks.PlaybackStartCallback {
    void onPlaybackStarted(int streamId, VideoInfo videoInfo);
    void onPlaybackError(int streamId, int errorCode, String errorMessage);
}

// 播放停止回调
FFmpegCallbacks.PlaybackStopCallback {
    void onPlaybackStopped(int streamId);
    void onPlaybackError(int streamId, int errorCode, String errorMessage);
}

// 录制开始回调
FFmpegCallbacks.RecordingStartCallback {
    void onRecordingStarted(int streamId, String outputPath);
    void onRecordingError(int streamId, int errorCode, String errorMessage);
}

// 录制停止回调
FFmpegCallbacks.RecordingStopCallback {
    void onRecordingStopped(int streamId);
    void onRecordingError(int streamId, int errorCode, String errorMessage);
}

// 流URL切换回调
FFmpegCallbacks.StreamChangeCallback {
    void onStreamChanged(int streamId, String newUrl, VideoInfo videoInfo);
    void onStreamChangeError(int streamId, int errorCode, String errorMessage);
}
```

### 11.9 PerformanceStats

性能统计信息。

```java
public static class PerformanceStats {
    public long totalFramesProcessed;    // 总处理帧数
    public long totalJniCalls;          // 总JNI调用次数
    public double avgProcessingTimeMs;   // 平均处理时间（毫秒）
    public double maxProcessingTimeMs;   // 最大处理时间（毫秒）
    public long asyncTasksSubmitted;    // 异步任务提交数
    public long asyncTasksCompleted;    // 异步任务完成数
    public long cacheHits;               // 缓存命中数
    public long cacheMisses;            // 缓存未命中数
}
```

### 11.10 MemoryStats

内存统计信息。

```java
public static class MemoryStats {
    public long bufferPoolSize;      // 缓冲区池大小
    public int directBufferCount;    // DirectBuffer数量
    public int javaObjectCount;      // Java对象数量
    public long totalMemory;         // 总内存
}
```

---

## 完整示例

### 基础播放示例

```java
// 1. 创建流
int streamId = FFmpegRTSPLibrary.createStream("rtsp://your-server/stream");

// 2. 设置Surface
Surface surface = surfaceView.getHolder().getSurface();
FFmpegRTSPLibrary.setSurface(streamId, surface);

// 3. 开始播放
FFmpegRTSPLibrary.startPlayAsync(streamId, new FFmpegCallbacks.PlaybackStartCallback() {
    @Override
    public void onPlaybackStarted(int streamId, VideoInfo videoInfo) {
        Log.i(TAG, "播放成功: " + videoInfo);
    }

    @Override
    public void onPlaybackError(int streamId, int errorCode, String errorMessage) {
        Log.e(TAG, "播放失败: " + errorMessage);
    }
});

// 4. 停止播放
FFmpegRTSPLibrary.stopPlayAsync(streamId, null);

// 5. 销毁流
FFmpegRTSPLibrary.destroyStreamAsync(streamId);
```

### YUV 数据处理示例

```java
// 1. 创建流（必须使用软件解码）
StreamConfig config = new StreamConfig.Builder(url)
        .useSoftwareDecode(true)
        .audioEnabled(false)
        .build();
int streamId = FFmpegRTSPLibrary.createStream(config);

// 2. 注册YUV处理器（同步处理）
IYUVFrameProcessor processor = new IYUVFrameProcessor() {
    @Override
    public YUVProcessMode getProcessMode() {
        return YUVProcessMode.OBSERVE_ONLY;
    }

    @Override
    public YUVProcessResult onProcessFrame(YUVFrameInfo frame) {
        // 处理YUV数据（AI分析、统计等）
        // 注意：避免耗时操作，如需更新UI请切换到主线程
        
        return YUVProcessResult.passthrough();
    }
};
FFmpegRTSPLibrary.registerYUVProcessor(streamId, processor);

// 3. 开始播放
FFmpegRTSPLibrary.startPlayAsync(streamId, null);
```

### 异步 YUV 处理示例

```java
// 1. 创建流（必须使用软件解码）
StreamConfig config = new StreamConfig.Builder(url)
        .useSoftwareDecode(true)
        .audioEnabled(false)
        .build();
int streamId = FFmpegRTSPLibrary.createStream(config);

// 2. 注册异步YUV处理器（用于耗时AI分析）
IAsyncYUVProcessor asyncProcessor = new IAsyncYUVProcessor() {
    @Override
    public YUVProcessMode getProcessMode() {
        return YUVProcessMode.OBSERVE_ONLY;
    }

    @Override
    public YUVProcessResult onProcessFrame(YUVFrameInfo frame) {
        // 同步快速返回，不阻塞解码线程
        return YUVProcessResult.passthrough();
    }

    @Override
    public CompletableFuture<YUVProcessResult> processFrameAsync(YUVFrameInfo frame) {
        // 异步处理耗时操作（在独立线程执行）
        return CompletableFuture.supplyAsync(() -> {
            // 执行AI分析（人脸检测、物体识别等）
            List<FaceRect> faces = detectFaces(frame);
            
            // 更新UI（切换到主线程）
            new Handler(Looper.getMainLooper()).post(() -> {
                updateFaceOverlay(faces);
            });
            
            return YUVProcessResult.passthroughWithMetadata(faces);
        });
    }

    @Override
    public long getAsyncTimeout() {
        return 2000; // 超时时间2秒
    }
};
FFmpegRTSPLibrary.registerYUVProcessor(streamId, asyncProcessor);

// 3. 开始播放
FFmpegRTSPLibrary.startPlayAsync(streamId, null);
```

### 画面变换示例

```java
// 1. 创建流（必须使用软件解码）
int streamId = FFmpegRTSPLibrary.createStreamWithDecodeMode(url, true);

// 2. 设置画面旋转（适配摄像头安装角度）
VideoTransformManager.setRotationDegrees(streamId, 90);

// 3. 设置水平镜像（前置摄像头左右翻转）
VideoTransformManager.setMirrorHorizontal(streamId, true);

// 4. 设置缩放模式
VideoTransformManager.setScaleType(streamId, VideoTransformManager.ScaleType.FIT_CENTER);

// 5. 设置电子放大（监控场景）
VideoTransformManager.setZoom(streamId, 2.0f, 0.5f, 0.5f); // 2倍放大，中心点

// 6. 设置OSD叠加（监控场景）
VideoTransformManager.setChannelName(streamId, "大门入口");
VideoTransformManager.setShowTimestamp(streamId, true);
VideoTransformManager.setShowRecordingIndicator(streamId, true);

// 7. 开始播放
FFmpegRTSPLibrary.startPlayAsync(streamId, null);
```

---

## 注意事项

1. **线程安全**：所有回调方法在子线程中调用，如需更新UI请切换到主线程
2. **YUV数据有效期**：`YUVFrameInfo` 中的 `ByteBuffer` 只在回调期间有效，不要持有引用
3. **软件解码限制**：YUV 数据处理和画面变换功能仅在软件解码模式下可用
4. **异步处理**：耗时操作应使用 `IAsyncYUVProcessor`，避免在 `onProcessFrame()` 中执行耗时操作
5. **Surface生命周期**：建议在 `SurfaceHolder.Callback` 中管理 Surface 的生命周期
6. **资源清理**：Activity 销毁时务必调用 `destroyAllStreamsAsync()` 释放资源
7. **异步方法**：推荐使用带 `Async` 后缀的异步方法，避免阻塞UI线程

---

## 错误码说明

- `0`: 成功
- `-1`: 失败（具体错误信息见回调中的 `errorMessage`）

---

## 支持协议

RTSP、RTMP、HTTP、HLS、HTTP-FLV、RTP、UDP、TCP

## 支持格式

- **视频**：H.264、H.265/HEVC（硬件/软件解码）、MPEG-4（软件解码）
- **分辨率**：4K、2K、1080p、720p 及以下
- **音频**：AAC、MP3、PCM

---

## 环境要求

- Android 7.0+ (API 24)

