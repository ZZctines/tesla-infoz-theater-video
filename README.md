# 剧场 / 全档视频 / 剧场全屏 / 个性喇叭

适用固件：Tesla INFOZ 2026.26.200.11（x86_64）

## 作用

放开剧场可点与全档位视频播放、剧场左上角全屏按钮（挡内）、以及个性喇叭 Boombox 的挡位/通话限制。

## 改动项

| 函数 / 位置 | 作用 |
|---|---|
| TheaterManager::theaterAllowed(int) / VideoManager::allowVideoPlaybackInAllGears() 恒 true | 剧场应用可点，任何挡位都能播放视频。 |
| VehicleUtils::fullscreenAppsInGearAllowed() 恒 true | 挡内（D/R/N）也允许剧场进入全屏，左上角出现全屏/还原按钮；其余限制（双闪、通话、语音、紧急呼叫、供电恢复）保持原样。 |
| 个性喇叭 Boombox 9 处 | 去掉 Boombox 的挡位/通话限制：5 处立即数改 1、2 处恒 0、1 处跳转改 jmp、1 处改调 `boomboxAllowed()`。 |

## 涉及文件与服务

- 文件：`/usr/tesla/UI/lib/libQtCarGUI.so.1.0.0`（副本 `/var/car-menu/libGUI.patch`）
- 服务：`sv restart qtcar`

## 安装（实车，root）

```bash
export PATH=/bin:/usr/bin:/sbin:/usr/sbin:/usr/local/bin
# 变量（按需）
# 详见 patches.txt 里的逐条 dd 命令（需要副本存在）
# 1) 若副本不存在先复制：cp -f <原库> <副本> && chmod 644 <副本>
# 2) 按 patches.txt 逐条执行 dd（每条带 od 校验）
# 3) 挂载：umount -l <原路径>; mount --bind <副本> <原路径>;
#          mount -o remount,bind,exec,nosuid,nodev <原路径>
# 4) 重启：`sv restart qtcar`
```

## 回退

```bash
# umount -l <原路径> && 重启服务（恢复原厂）；或用原字节 dd 写回副本
```

## 说明

- 只改 `/var/car-menu/*.patch` 副本 + bind，不动 `/usr` 原件；重启/断电后挂载消失。
- 完整逐条命令见 `patches.txt`（每项带原字节 od 校验与 dd 写入）。
- 该文件由《改动大全-实车执行-2026-12-23.txt》按项目拆出，保持原偏移与字节。
