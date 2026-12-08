# 麦趣社小红书图文 Skill

把一份已经定稿的日报整理成可发布的小红书滑图。默认逐条同步原刊，保留关键数据、条件、来源和「启发」，并交付按顺序编号的 1080 × 1440 PNG、笔记文案和逐页来源。也可以用自己的品牌和选题做专题。

## 安装与使用

用 Git 将本仓库克隆到 Codex 的用户技能目录，再打开或刷新 Codex。

macOS / Linux

~~~sh
git clone https://github.com/MAIQUCLUB/produce-maiqu-xiaohongshu.git ~/.codex/skills/produce-maiqu-xiaohongshu
~~~

Windows PowerShell

~~~powershell
git clone https://github.com/MAIQUCLUB/produce-maiqu-xiaohongshu.git (Join-Path $env:USERPROFILE '.codex/skills/produce-maiqu-xiaohongshu')
~~~

也可以下载仓库 ZIP，把解压目录改名为 produce-maiqu-xiaohongshu，再放入相同位置。

把日报定稿或原始来源交给 Codex，并发送这句指令。

> 使用 $produce-maiqu-xiaohongshu，把这份日报的全部资讯做成小红书滑图。保留每条的适用条件、出处和启发，并给我能直接复制的笔记标题和正文。

生成图片时，Codex 使用当前环境可用的排版和渲染工具。版式细节和手机预览方法见[移动端版式](references/mobile-layout.md)。如果手头还没有日报，可从[麦趣社日报 Skill](https://github.com/MAIQUCLUB/produce-maiqu-daily)开始选题和核验。

本仓库的 Skill 文本按 [MIT 许可证](LICENSE)发布。用到的第三方素材请按原出处的许可处理。
