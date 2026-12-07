# GPT 回复慢排查 Skill（Windows 和 macOS）

发一句「你好」也要等很久？这个 Codex Skill 会帮你区分连接超时、服务异常、浏览器问题，以及长对话或模型生成带来的等待。

## 一条消息安装

把下面这句话发给有本机访问权限的 Codex。Windows 和 macOS 使用同一条指令，无需打开终端或编译。

> 用 $skill-installer 安装这个 GitHub 仓库根目录里的 Skill，安装名为 troubleshoot-gpt-latency。仓库是 https://github.com/akumahehecn/troubleshoot-gpt-latency

如果找不到新 Skill，完全退出 Codex 所在的应用再重新打开。已装过旧版的用户可在安装指令末尾加上「请备份并更新已安装的同名技能」。

手动安装时，把仓库里的 SKILL.md 和整个 references 文件夹一起放进用户技能目录下的 troubleshoot-gpt-latency 文件夹。[Codex 技能安装位置](https://learn.chatgpt.com/docs/build-skills)

## 开始排查

在 Codex 里发一条消息，例如：

> $troubleshoot-gpt-latency 发一句「你好」要等一分钟，有时还会重连。请检查这台电脑，帮我找出原因并修复。

Codex 会在排查时识别受影响电脑的系统。如果它运行在云端、远程主机或 WSL 中，会先确认能否检查那台电脑。安装本身只复制技能文件，排查和修复在调用技能时进行。

技能会先检查延迟出现在哪个阶段，再根据症状查看连接、重连和代理。若确实需要调整配置，会优先选择可撤销的改动。最终用实际短消息确认效果。无需提供密码、密钥或代理订阅链接。
