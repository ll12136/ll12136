[![LAH · 从串口到车轮｜嵌入式与机器人，401 麦轮小车概念图](./assets/cover.png)](https://github.com/ll12136/STC-Mecanum-Wireless)

我是 **LAH**。我做嵌入式控制，也写能在浏览器里直接试用的调试工具。

**[走进硬件展廊](https://ll12136.github.io/jiale-hardware-gallery/)** · [看麦轮小车源码](https://github.com/ll12136/STC-Mecanum-Wireless) · [试用 QuotaSlate](https://quotaslate.neonhyssop256.chatgpt.site/tool#zh)

## 松开方向键，和按下空格，有什么不同？

用电脑打开[麦轮遥控台](https://ll12136.github.io/STC-Mecanum-Wireless/)，选 **离线演练 → 解锁手动**，不用接车，也不用选串口。

1. 按住 **W**，观察四个车轮的目标方向和底部的指令帧。
2. 松开 **W**，指令回到 **中立**，此时仍可继续操作。
3. 按 **空格**，状态变成 **已锁停**。再按 W 不会前进，必须重新解锁。

演练只展示本机指令，不是实车反馈。[查看协议与轮向映射 →](https://github.com/ll12136/STC-Mecanum-Wireless/blob/main/docs/development.md)

## 另外两个项目

**[STM32 机械臂](https://github.com/ll12136/m3508_can1_test)** · RoboMaster C 板 / CAN / Orange Pi  
香橙派的目标坐标怎样传给机械臂？从[视觉跟随协议](https://github.com/ll12136/m3508_can1_test/blob/main/App/Docs/视觉跟随协议.md)看坐标系与时序，再对照[两套区域参数](https://github.com/ll12136/m3508_can1_test/blob/main/App/Params/app_params.c)。

**[QuotaSlate](https://github.com/ll12136/quotaslate)** · Codex CLI / 本地分析 / 中英双语  
找出用量最高的五分钟，生成一份脱敏说明。可以先用内置模拟数据体验；无需上传真实日志。[下载离线版](https://github.com/ll12136/quotaslate/releases/tag/v1.1.0)

## 一起改进

没有硬件也能帮忙。试一次离线演练，如果看到的状态和上面不同，欢迎[告诉我浏览器版本、操作步骤和实际显示](https://github.com/ll12136/STC-Mecanum-Wireless/issues/new/choose)。请勿贴出账号、密钥或原始日志。

课程练习：[传感器六章复习](https://ll12136.github.io/sensor-review/) · [通信电路 200 题](https://ll12136.github.io/communication-circuits-practice/)
