# 战舰世界联合挂机

国服 360 和 Steam 亚服都能用，自动打联合作战。  
支持 1920×1080、2560×1440，游戏要开无边框窗口。

## 下载

**[点我直接下载 WoWS_AFK_win64.zip](https://github.com/IreinaAsh/wows-coop-bot/releases/latest/download/WoWS_AFK_win64.zip)**

解压出来有 `WoWS_AFK.exe`、`templates` 和 `config.json`，别单独把 exe 拿走。

## 用法

1. 先开游戏，登录到港口。
2. 双击 `WoWS_AFK.exe`，弹权限提示点“是”。
3. 点“开始挂机”，等 3 秒倒计时。

然后就不用管了，它会自己排队、进战斗、结算、回港、下一把。  
`CapsLock` 暂停/继续；切出游戏会自动暂停，切回来会自己继续；手动暂停不会自己恢复。

![界面](docs/ui-screenshot.png)

## 常见问题

**点了开始没反应？**  
用管理员身份跑。普通权限下开始按钮是禁用的。

**第一次打开被 Windows 拦了？**  
点“更多信息”→“仍要运行”。没买签名证书，会有这个提示。

**识别不到、模板缺失？**  
确认 `templates` 文件夹跟 exe 在一起。还不行就去设置里的“高级维护与诊断”重新采集模板。

**分辨率不是 1920×1080 / 2560×1440？**  
不保证能用。游戏记得开无边框窗口。

## 其他

只截屏识别和模拟键鼠，不读内存、不改游戏文件。  
用脚本有封号风险，自己掂量。跟官方没关系。

旧版本和更新记录看 [Releases](https://github.com/IreinaAsh/wows-coop-bot/releases) 和 [CHANGELOG.md](CHANGELOG.md)。
