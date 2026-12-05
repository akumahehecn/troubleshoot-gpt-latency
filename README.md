# GPT 回复慢排查 Skill

「发一句你好，等半天才回复？」这个 Codex Skill 会先分辨是连接超时、浏览器问题、服务异常，还是长对话或模型生成本身耗时。适合不熟悉终端和代理设置的人。

## 安装与使用

1. 复制下面这句话，发给 Codex。它会使用内置的 Skill 安装器。

   > 用 $skill-installer 安装这个 GitHub 仓库根目录里的 Skill，安装名为 troubleshoot-gpt-latency。仓库是 https://github.com/akumahehecn/troubleshoot-gpt-latency

2. 如果找不到新 Skill，完全退出 Codex 所在的应用再重新打开。
3. 在 Codex 里发一条描述症状的消息。例如：

   > $troubleshoot-gpt-latency 我用的是 Mac 桌面版，发一句你好要等一分钟，有时还会重连。我不懂代理，先帮我查原因。

也可以手动[下载 SKILL.md](https://raw.githubusercontent.com/akumahehecn/troubleshoot-gpt-latency/main/SKILL.md)，将它放到用户目录下的 `.agents/skills/troubleshoot-gpt-latency/` 文件夹。参见 [Codex Skill 官方安装位置](https://learn.chatgpt.com/docs/build-skills)。

## 它会怎么查

它会先确认你用的是 ChatGPT 网页、应用还是 Codex，看看慢在第一行字之前，还是回复开始之后。如果有连接超时迹象，再对比直连和已配置的代理。普通的网络探测只能说明网站是否有回应，最终以实际发一条短消息的结果为准。

Skill 安装在 Codex 里，也可以用来排查 ChatGPT 的问题。建议带上设备、使用的版本和大概等待多久。无需提供密码、密钥或代理订阅链接。
