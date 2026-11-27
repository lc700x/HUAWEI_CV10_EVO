# CV10 在通用 Android 手机上的兼容修复

2026-11-27 · XREAL Beam Pro X4000 / Android 14 · Monado CV10 `0.1.4-rc.1`

## 背景

原版 `ports/Monado_CV10` 只在 Galaxy Z Fold7 上验证过。代码里有两处按 Fold7 写死的假设，
换到 Beam Pro 后运行时认不出眼镜，OpenXR 会话能起来但镜片黑屏。

基线：

| 层 | 提交 |
| --- | --- |
| 主仓库 | `b68662c` Pin factory CV10 optics integration |
| Monado 子模块 | `11b9dcc` Integrate factory CV10 projection and RGB distortion |
| 修复一、二 | `66c179a` fix: recognize CV10 on Beam Pro and follow actual refresh rate |
| 修复三 | `1d3c1cc` fix: allow CV10 presentation on Android 10 and 11 |

三处修复都只改识别、时序与显示通路，不触碰原厂光学/畸变实现，Fold7 上的行为保持不变。

## 定位

接线正常时，外屏在系统里是存在的：

```
displayId=3
DisplayDeviceInfo{"HDMI Screen", 3200 x 1600, modeId 3, renderFrameRate 70.0,
  type EXTERNAL, deviceProductInfo DeviceProductInfo{name=HUAWEIAV03,
  manufacturerPnpId=HWV, productId=3, ...}}
```

但运行时日志里缺少这两行：

```
I MonadoView: CV10 target id=3 name=HDMI Screen ...
I MonadoCV10: CV10 IMU enabled, interrupt IN 0x84
```

说明运行时没有接管外屏，后续的 Presentation、IMU、PCUI 唤醒都没有触发。
根因是显示识别失败，不是畸变或 IMU 问题。

## 修复一：外屏识别

### 原因

原版只用显示名与常量 `HUAWEIAV03` 比较：

```java
if (display.isValid()
        && Cv10DisplayPortLink.DISPLAY_NAME.equalsIgnoreCase(display.getName().trim())) {
    return display;
}
return null;
```

Fold7 把显示名直接上报为 `HUAWEIAV03`，所以能过；Beam Pro 上报的是 `HDMI Screen`，
真实产品名只在 EDID 的 `DeviceProductInfo` 里，比较失败即返回 null。

### 改法

`src/xrt/auxiliary/android/src/main/java/org/freedesktop/monado/auxiliary/MonadoView.java`

```java
Display fallback = null;
for (Display display : manager.getDisplays(DisplayManager.DISPLAY_CATEGORY_PRESENTATION)) {
    if (!display.isValid()) continue;
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
        DeviceProductInfo info = display.getDeviceProductInfo();
        if (info != null
                && Cv10DisplayPortLink.DISPLAY_NAME.equalsIgnoreCase(info.getName().trim())) {
            return display;
        }
    }
    if (Cv10DisplayPortLink.DISPLAY_NAME.equalsIgnoreCase(display.getName().trim())) return display;
    if (fallback == null && hasCv10Mode(display)) fallback = display;
}
return fallback;
```

三级判据，逐级放宽：

| 顺序 | 判据 | 覆盖场景 |
| --- | --- | --- |
| 1 | EDID `deviceProductInfo.name` == `HUAWEIAV03` | Android 10+，Beam Pro 靠这级命中 |
| 2 | 显示名 == `HUAWEIAV03` | 原版路径，Fold7 |
| 3 | 支持模式含 3200×1600 | 既无 EDID 名、显示名也不标准的机型 |

第 3 级只缓存第一个候选，前两级命中立即返回，不会改变原版命中结果。

## 修复二：帧周期跟随实际刷新率

### 原因

原版写死 90 Hz 对应值：

```c
xdev->hmd->screens[0].nominal_frame_interval_ns = 11111111;
```

Fold7 的外屏正好 3200×1600@90，Beam Pro 只有 3200×1600@70。写死会让运行时按 90 Hz
安排帧和预测，实际呈现是 70 Hz，帧节奏与延迟都不对。

### 改法

`src/xrt/drivers/android/cv10_device.c`，在 `cv10_device_create()` 里读外屏实际刷新率：

```c
struct xrt_android_display_metrics metrics;
if (android_custom_surface_get_display_metrics(android_globals_get_vm(),
                                               android_globals_get_context(),
                                               &metrics) &&
    metrics.refresh_rate > 0.0f) {
    xdev->hmd->screens[0].nominal_frame_interval_ns = time_s_to_ns(1.0f / metrics.refresh_rate);
}
```

保留原来的 `11111111` 作为读不到度量时的默认值，不新增失败路径。

## 修复三：Android 10/11 的显示通路

`MonadoView.canPresentOnCv10()` 原本要求 Android 12：

```java
return Build.VERSION.SDK_INT >= Build.VERSION_CODES.S && findCv10(context) != null;
```

这个返回值决定客户端是否把 Surface 交还给运行时。Android 10/11 上恒为 false，
客户端会用自己的 Surface 渲染，画面留在手机屏幕，眼镜不亮。

改为：

```java
if (findCv10(context) == null) return false;
return Build.VERSION.SDK_INT >= Build.VERSION_CODES.S || Settings.canDrawOverlays(context);
```

Android 12+ 行为不变；10/11 在授予「显示在其他应用上层」后，运行时改用
`TYPE_APPLICATION_OVERLAY` 窗口接管外屏（`attachCv10` 的 `path=overlay` 分支，
Android 11 会再套一层 `createWindowContext`）。窗口创建失败时会额外打印授权提示。

这条路径手头没有 Android 10/11 设备，**未实机验证**；Android 10 上 overlay 窗口挂在
外屏还是默认屏，取决于厂商的 WindowManager 实现。Android 14 上做了回归：
`path=presentation`、`14.285714ms`、`XR_SESSION_STATE_FOCUSED` 与改动前一致，
说明新增的 `||` 分支不影响 Android 12+。

## 验证

XREAL Beam Pro（Android 14，无线 ADB）实测日志：

```
I MonadoView: CV10 target id=3 name=HDMI Screen active={id=3, width=3200, height=1600, fps=70.0}
              owner=runtime path=presentation
I monado.u_pc_fake_create: estimated_frame_period: 14.285714ms
I MonadoCV10: CV10 proximity enabled=true, state=1
I MonadoCV10: CV10 IMU enabled, interrupt IN 0x84
I MonadoCV10: CV10 valid IMU samples=5000 deviceNs=94715269062
I MonadoCV10: CV10 PCUI AT^SWITCHSCREEN=1 OK
I VRB: OpenXR system name: Monado: Huawei VR Glass CV10 (USB IMU)
I VRB: XrEventDataSessionStateChanged: ... XR_SESSION_STATE_FOCUSED
```

| 项目 | 结果 |
| --- | --- |
| 外屏识别 | `HDMI Screen` 经 EDID 命中，Presentation 直出 3200×1600 |
| 帧周期 | 14.285714 ms（70 Hz） |
| IMU | 约 1 kHz 持续采样 |
| 面板唤醒 | `AT^SWITCHSCREEN=1 OK`，佩戴传感器 `state=1` |
| 会话 | hello_xr 与 Wolvic 均到 `XR_SESSION_STATE_FOCUSED`，左右眼画面正常 |

复核命令：

```powershell
adb shell "dumpsys display | grep -E 'HDMI|mDisplayId'"
adb logcat -d | Select-String -Pattern 'CV10 target|proximity|valid IMU|SWITCHSCREEN|estimated_frame'
```

## 构建期本机适配（未提交）

原版 Gradle 脚本在 AGP 8 / 新 CMake 下有三处解析问题，仅影响本机编译，编译前临时打补丁、
编译后还原，没有进入提交：

| 位置 | 问题 | 处理 |
| --- | --- | --- |
| `src/xrt/targets/openxr_android/build.gradle` | `android.sdkDirectory` 在任务配置阶段不可用 | 改用 `project.findProperty('sdkDirectory')` |
| 同上 | `PYTHON_EXECUTABLE` 已废弃 | 追加 `-DPython3_EXECUTABLE=` |
| 同上 | `android.productFlavors` 被 `-Pandroid.injected.build.abi` 干扰 | 改用 `project.extensions.getByName('android')` |

运行 `local.properties` 需要 `sdk.dir`、`eigenCMakeDir`、`pythonBinary` 三项。

## 边界

- 刷新率只在 HMD 创建时读一次；CV10 外屏在每台手机上只有固定模式，运行中不会变化。
- 只改 Android 离屏运行时的显示识别与帧周期，不影响桌面端与 in-process 调试构建。
- 修改后的 APK 使用原版整合功能（启动器、Pocket XR、CF20、6DoF 套件、软件瞳距），
  包名为 `org.cv10.monado.out_of_process`，Broker 中显示 **Monado CV10**。
- 检测不到 CV10 时行为与原版一致（`findCv10()` 返回 null）。
