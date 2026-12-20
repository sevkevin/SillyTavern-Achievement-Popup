🏆 成就弹窗 · Achievement Popup

一个为 SillyTavern 打造的成就系统扩展。

将剧情中的重要时刻转化为游戏成就，让角色互动与故事发展拥有更直观的记录和反馈。

✨ 功能特色

- 成就弹窗：剧情达成条件时触发成就提示，支持多种稀有度样式。
- 多种主题：内置多款成就弹窗主题，可自由切换。
- 成就墙：集中查看已解锁的成就与完成记录。
- 角色档案：记录角色资料、经历、关系及好感度变化。
- 好感度里程碑：记录角色好感度的重要变化。
- 进度型成就：支持累计进度与前置成就条件。
- 分支回滚：支持重生成时的成就记录回滚。
- 音效设置：支持成就音效及弹窗延迟调整。
- 备份与迁移：支持成就数据的 JSON 备份与恢复。
- 低负载模式：针对移动设备优化显示效果。

📥 安装方式

本扩展由主脚本和配套 Regex 隐藏规则组成，建议两项都安装。

1. 安装成就弹窗主脚本

复制下方链接，在 SillyTavern 对应的脚本安装入口粘贴即可。

https://raw.githubusercontent.com/sevkevin/SillyTavern-Achievement-Popup/main/ws_achievement_popup_v25.json

2. 导入 Regex 隐藏规则

用于隐藏成就标签和角色档案标签，避免原始标签显示在聊天正文中。

1. 下载下方 JSON 文件：
   
   https://raw.githubusercontent.com/sevkevin/SillyTavern-Achievement-Popup/main/regex_hide_tags.json

2. 打开 SillyTavern 的 Extensions（扩展） 面板，找到 Regex。

3. 点击 Regex 设置中的 Import 按钮，选择刚刚下载的 JSON 文件导入。

导入后确认规则处于启用状态即可。

注意： Regex 隐藏规则是配套配置，不会随主脚本自动安装。未导入时，主脚本仍可运行，但成就和角色档案的原始标签可能显示在聊天正文中。

📌 版本信息

当前版本：v2.5

💬 反馈与建议

欢迎提交使用反馈、问题报告与功能建议。

---

Made with ❤️ for SillyTavern
