# ScriptRunner

Windows 游戏脚本链启动器，自用。依次运行多个游戏脚本，卡死或超时自动重启，仍失败则跳过，最后发送 Telegram 汇总并关机。

状态：计划已确认，代码尚未开始。

- 开发计划：[docs/plan.md](docs/plan.md)
- 技术：C# / .NET 10，界面用 Avalonia

## 分支约定

- `main` 只放通过验收的代码。
- 每个阶段用一个分支开发，验收后合并并打标签。

## 不要提交

Bot Token、Chat ID、`push.yml`、运行日志和本机配置都不进仓库。
