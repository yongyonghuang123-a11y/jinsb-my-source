# jinsb-my-source（勇哥的 jinsb 插件源）

搬运自 QQ127 的 jinsb 插件源 https://qq127.github.io/jinsb-my-source/ ，2027-01-01 搬运，插件作者为 QQ127，源说明为“可以随便改”。

## 插件清单

- **防撤回提示** 1.0.1（com.tencent.xin）：独立插件：对方撤回消息时保留原消息，并在聊天里插入一条灰色提示，格式如“张三 在 14:23:05 撤回了：原消息内容”。
- **微信助手** 3.0（com.tencent.xin）：微信（com.tencent.xin）的 jinsb 注入插件：液态玻璃、语音自动转文字、快速搜索网络表情、快捷发送图片/表情。滑动返回已拆为独立插件「左滑返回」。
- **我的第一个插件** 1.0（SpringBoard/示例）：一个最小的示例，拿来改。
- **消息时间** 1.1.0（com.tencent.xin）：在微信聊天中每条消息的头像下方或上方显示发送时间，格式为 HH:MM:SS（时:分:秒）。
- **朋友圈原图** 2.2（com.tencent.xin）：独立插件：朋友圈发图菜单“从相册选择（原图）”、相册“原图”勾选框；图片跳过客户端压缩。视频由微信服务器压缩，不支持。
- **我的测试插件** 1.0（SpringBoard/示例）：只打日志、不改 App，方便反复试。bundle id 例子：com.tencent.xin 微信，com.ss.iphone.ugc.Aweme 抖音，com.tencent.mqq QQ
- **左滑返回** 1.3（com.tencent.xin）：独立插件：从屏幕右边缘向左滑、左边缘向右滑都能返回上一页（直接 pop）。朋友圈右边缘带透明窄条，避免被微信自己的手势抢走。
- **语音转发** 2.0（com.tencent.xin）：独立插件：长按语音消息出现“转发”，发给好友/群后对方收到可播放的语音。jinsb 2.4 的驻留脚本模式下会自动退回 jinsb 引擎运行（因此需要 jinsb 保持打开）。

- **灵动岛通知 · Notisland** 1.0-zh2（SpringBoard）：通知显示在灵动岛上，展开显示标题和内容，点按打开。搬运自 007over汉化合集，作者 YangJiiii。

## 说明

- `repo.json` 是 jinsb 源清单，`packages/` 下是各插件文件，校验和与原源一致。
- 原源的图标为二进制图片，未搬运，清单中的 icon 字段已移除，插件功能不受影响。
- 源地址：https://yongyonghuang123-a11y.github.io/jinsb-my-source/ ，在 jinsb「源」里添加即可。
- **双卡胶囊 · DuoBar** 1.2.4-zh7（SpringBoard）：状态栏胶囊显示电量、双卡信号与网络类型。基于 007over汉化合集 1.2.4-zh6 修复：VPN 变绿改为内置检测（旧版只镜像 VPNIndicator 的绿色、且开关 VPN 不触发重绘，开/关 VPN 颜色都不变），无需再装 VPNIndicator，作者 Lober26。
