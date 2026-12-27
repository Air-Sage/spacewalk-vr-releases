# 把《出舱》0.4.1 装到 PICO 头显

[直接下载 APK](https://github.com/Air-Sage/spacewalk-vr-releases/releases/download/v0.4.1/chucang-pico.apk) · [版本页](https://github.com/Air-Sage/spacewalk-vr-releases/releases/tag/v0.4.1) · [校验文件](https://github.com/Air-Sage/spacewalk-vr-releases/releases/download/v0.4.1/SHA256SUMS.txt)

请下载名为 `chucang-pico.apk` 的文件。无需登录 GitHub，页面里的 Source code 压缩包只含发布说明等文件。安装后，游戏在头显本机运行，不需要电脑持续连接。

**装过旧版的同学**，如果电脑已有 adb、头显已开启 USB 调试，连接后可直接跳到第 3 步。先在「出舱」启动窗口点「退出」，关掉浏览器里的旧游戏标签页。0.4.1 与公开版 0.0.13 的包名和签名一致，可用下方命令覆盖安装，无需先卸载。更新后从「出舱」重新打开游戏。

## 1. 准备材料

- 面向 PICO 4 Ultra 的试玩包、两只手柄、一根支持数据传输的 USB-C 线。其他型号尚未充分验证。
- 一台电脑。已有 Android 调试工具 adb 的同学，可直接使用现有工具。
- 没有 adb 时，从 Google 下载 [Windows 版 Platform-Tools](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)、[macOS 版](https://dl.google.com/android/repository/platform-tools-latest-darwin.zip)或 [Linux 版](https://dl.google.com/android/repository/platform-tools-latest-linux.zip)。解压后，把 APK 放到有 `adb` 或 `adb.exe` 的文件夹里。

## 2. 开启头显的 USB 调试

打开「设置 → 通用 → 关于本机」，连续点「软件版本号」7 到 8 次，直到出现「开发者」。打开「开发者 → USB 调试」。如果开关为灰色，先在头显登录 PICO 账号再试。不同系统版本的菜单可能略有不同。

用数据线连接电脑，保持头显亮屏。下面查询设备时，头显会弹出 USB 调试授权窗口。确认是自己的电脑后再允许。用完可以关掉 USB 调试。

## 3. 用电脑安装

在 APK 和 adb 所在的文件夹里打开终端。先执行前两行，核对下方的 SHA-256 摘要，确认设备状态为 `device` 后再执行第三行。

**Windows PowerShell**

```powershell
Get-FileHash .\chucang-pico.apk -Algorithm SHA256
.\adb.exe devices
.\adb.exe install -r .\chucang-pico.apk
```

**macOS 或 Linux**

```bash
openssl dgst -sha256 chucang-pico.apk
./adb devices
./adb install -r chucang-pico.apk
```

0.4.1 的 SHA-256 值如下，大小写不影响结果。若不一致，请停止安装并从版本页重新下载。

```text
bfe300849bacba5832181f37b4c532c561c8fb0280ac0ad6da3e0dfdae996752
```

- 序列号后显示 `device` 即可安装。显示 `unauthorized` 时，戴上头显确认授权再查询一次。
- 列表为空时，先检查 USB 调试、线材和接口。Windows 可再检查设备驱动。
- 如果同时连接了多台设备，请先只保留要安装的那台。
- 安装返回 `Success` 后可以拔线。`-r` 可覆盖安装相同签名的旧版本。若显示 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`，请先确认原应用来源和签名，卸载会删除本地记录。

## 4. 第一次进入 VR

在「资源库」里找「出舱」，也可能在「未知来源」里。启动后会自动打开 PICO 浏览器。若没有打开，请保持「出舱」运行，在头显浏览器里输入 `http://localhost:8205/`，或使用启动窗口显示的地址。

第一次玩可以先点「操作方法」。选择「近地轨道出舱」或「月面活动」，按「戴上头显开始」，等载入完成，再按「进入」。允许浏览器进入 VR。可以先在设置中选择「坐着玩」。

| 想做的事 | 手柄操作 |
| --- | --- |
| 结束练习，开始任务 | 右手 A |
| 暂停并重看手柄图 | 左手 X，再按一次继续 |
| 在空间站移动 | 手靠近扶手，中指按住侧键，把手往胸口拉，松开后继续漂移 |
| 飘远了 | 找到安全绳，抓住它，一把一把拉回来 |
| 拿工具 | 中指握侧键拿起，松开放下 |
| 操作开关或应答 | 伸手碰到目标，变黄后用食指扣前扳机。旋钮需按住扳机并转手腕 |
| 下舷梯 | 双手交替抓横档，或推左摇杆 |
| 在月面移动 | 左摇杆走，右手 A 跳 |
| 快进等待或开始月面返程 | 右手 B，依照当前提示操作 |
| 暂停、看照片或重做 | 左手 Y 打开菜单 |

第一次选近地轨道任务，先低头看地球一秒。等通话结束，按黄色标记找到蓝色扶手，试着让自己移动 0.8 米。月面任务开始时，等程序从 63 变为 64，再按黄圈标出的 PRO 键。

## 5. 月面任务小提示

- **插旗**时把旗杆上半截放到下半截的杆口，看到「已对准旗杆顶端」再松侧键。布置反射器时，按黄圈提示下压高的一角，等气泡居中再转动把手。
- **拍照**时看向目标，手碰胸前的相机，再扣扳机。拍第二张侧面立体照之前，先横移半步。按左手 Y 选「查看本次照片」。
- **采样**时中指握住长柄夹，食指扣住扳机夹起石头。走到同伴面前，对准袋口，只松食指。做落体实验时，把锤子和羽毛举平，同时松手。
- **返程**时先用梯子左边的刷子清理腿上的尘土，退到黄圈给同伴让路。等同伴进舱后，面向梯子前推左摇杆爬上去。

## 6. 常见问题

- 进入 VR 后黑屏或两眼画面对不齐，可在启动窗口选兼容模式，或在头显浏览器打开 `http://localhost:8205/?layers=0`。
- 画面卡顿时，按左手 Y →「设置」查看帧率，确认「画面细节」为「自动」。仍不流畅时，退出 VR 在页面「设置 → 头显清晰度」选择「省电」，再进入。
- 两项任务在本机分别记录进度。下次点「从这里继续」，会从相应阶段或步骤的开头开始。分数和照片仅在本次任务内保留。卡住时按左手 Y，可重做当前步骤或阶段。结束后回到「出舱」启动窗口，点「退出」。
- 包名为 `io.spacewalk.chucang`，版本号为 0.4.1，版本代码为 18。这个 APK 使用头显本机的网页服务和浏览器来运行游戏。
