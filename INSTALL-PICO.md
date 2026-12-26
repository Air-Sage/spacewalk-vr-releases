# 把《出舱》0.0.13 装到 PICO 头显

[直接下载 APK](https://github.com/Air-Sage/spacewalk-vr-releases/releases/download/v0.0.13/chucang-pico-0.0.13.apk) · [版本页](https://github.com/Air-Sage/spacewalk-vr-releases/releases/tag/v0.0.13) · [校验文件](https://github.com/Air-Sage/spacewalk-vr-releases/releases/download/v0.0.13/SHA256SUMS.txt)

只需下载名为 `chucang-pico-0.0.13.apk` 的文件。无需登录 GitHub，页面里的 Source code 压缩包只含发布说明等文件。安装后，游戏在头显本机运行，不需要电脑持续连接。

## 1. 准备材料

- 面向 PICO 4 Ultra 的试玩包、两只手柄、一根支持数据传输的 USB-C 线。其他型号尚未充分验证。
- 一台电脑。已有 Android 调试工具 adb 的同学，可直接使用现有工具。
- 没有 adb 时，从 Google 下载 [Windows 版 Platform-Tools](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)、[macOS 版](https://dl.google.com/android/repository/platform-tools-latest-darwin.zip)或 [Linux 版](https://dl.google.com/android/repository/platform-tools-latest-linux.zip)。解压后，把 APK 放到有 `adb` 或 `adb.exe` 的文件夹里。

## 2. 开启头显的 USB 调试

打开「设置 → 通用 → 关于本机」，连续点「软件版本号」7 到 8 次，直到出现「开发者」。打开「开发者 → USB 调试」。如果开关为灰色，先在头显登录 PICO 账号再试。不同系统版本的菜单可能略有不同。

用数据线连接电脑，保持头显亮屏。下面查询设备时，头显会弹出 USB 调试授权窗口。确认是自己的电脑后再允许。用完可以关掉 USB 调试。

## 3. 用电脑安装

在 APK 和 adb 所在的文件夹里打开终端。先执行前两行，核对文件摘要和连接状态，再执行安装命令。

**Windows PowerShell**

```powershell
Get-FileHash .\chucang-pico-0.0.13.apk -Algorithm SHA256
.\adb.exe devices
.\adb.exe install -r .\chucang-pico-0.0.13.apk
```

**macOS 或 Linux**

```bash
openssl dgst -sha256 chucang-pico-0.0.13.apk
./adb devices
./adb install -r chucang-pico-0.0.13.apk
```

0.0.13 的 SHA-256 值如下，大小写不影响结果。若不一致，请停止安装并从版本页重新下载。

```text
6c89f601872de32385743e386d528747b45005f07bf5ce152f013f1a2c14bc63
```

- 序列号后显示 `device` 即可安装。显示 `unauthorized` 时，戴上头显确认授权再查询一次。
- 列表为空时，先检查 USB 调试、线材和接口。Windows 可再检查设备驱动。
- 如果同时连接了多台设备，请先只保留要安装的那台。
- 安装返回 `Success` 后可以拔线。`-r` 可覆盖安装相同签名的旧版本。若显示 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`，请先确认原应用来源和签名，卸载会删除本地记录。

## 4. 第一次进入 VR

在「资源库」里找「出舱」，也可能在「未知来源」里。启动后会自动打开 PICO 浏览器。若没有打开，请保持「出舱」运行，在头显浏览器里输入 `http://localhost:8205/`，或使用启动窗口显示的地址。

选择「近地轨道出舱」或「月面活动」，按「戴上头显开始」，等载入完成，再按「进入」。允许浏览器进入 VR。可以先在设置中选择「坐着玩」。

| 想做的事 | 手柄操作 |
| --- | --- |
| 开始练习后的任务 | 右手 A |
| 暂停并重看手柄图 | 左手 X，再按一次继续 |
| 在空间站移动 | 手靠近扶手，中指按住侧键，把手往胸口拉，松开后继续漂移 |
| 飘远了 | 找到安全绳，抓住它，一把一把拉回来 |
| 拿工具 | 中指握侧键拿起，松开放下 |
| 操作开关或应答 | 伸手碰到目标，变黄后用食指扣前扳机。旋钮需按住扳机并转手腕 |
| 下舷梯 | 双手交替抓横档，或推左摇杆 |
| 在月面移动 | 左摇杆走，右手 A 跳 |
| 快进等待或打开菜单 | 右手 B 快进，左手 Y 打开菜单 |

第一次选近地轨道任务，先低头看地球一秒。等通话结束，按黄色标记找到蓝色扶手，试着让自己移动 0.8 米。月面任务开始时，等程序从 63 变为 64，再按黄圈标出的 PRO 键。

## 5. 常见问题

- 进入 VR 后黑屏或两眼画面对不齐，可在启动窗口选兼容模式，或在头显浏览器打开 `http://localhost:8205/?layers=0`。
- 画面卡顿时，在「设置 → 头显清晰度」选择「省电」，重新进入。
- 游戏暂不保存进度。下次在任务页选上次玩到的阶段。结束后回到「出舱」启动窗口，点「退出」。
- 包名为 `io.spacewalk.chucang`，版本号为 0.0.13，版本代码为 13。这个 APK 使用头显本机的网页服务和浏览器来运行游戏。
