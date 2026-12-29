# LMS Mentor

在支持 Computer Use 的会话中，发送 `$lms-mentor` 即可打开 CS LMS，按截止时间依次完成、检查并提交当前课程的待交作业。交卷后，技能会核实提交状态，再结合题目讲解 AP CSA 知识点、易错条件和难题。

**直接调用会提交作业。** 只想查看时，请发送 `$lms-mentor 只列出待提交作业，不作答、不提交`。也可以点名某份作业，例如 `$lms-mentor 只完成并提交 AP42 的选择题作业`。

## 安装

向支持联网和安装技能的 agent 发送：

> 帮我从 https://github.com/bYYYyyL/lms-mentor 安装 lms-mentor。

也可以在安装了 Node.js 的环境中，使用 [skills CLI](https://github.com/vercel-labs/skills)：

```sh
npx skills add bYYYyyL/lms-mentor --skill lms-mentor
```

对于 Codex，也可以要求它使用技能安装器，指定仓库 `bYYYyyL/lms-mentor` 和路径 `skills/lms-mentor`。手动安装时，将 `skills/lms-mentor` 文件夹复制到所用 agent 的技能目录，并按该 agent 的要求重新加载。

不同 agent 的安装方式和搜索范围不同。只提供名称不一定能找到本项目；提供仓库地址可以明确安装来源。

## 第一次使用

在常用浏览器中登录 LMS，然后打开 CS 课程页，或在第一次调用时附上课程链接。技能会自动调用当前会话提供的 Computer Use，优先复用已登录的浏览器。无需单独发送 Computer Use 指令。

如果希望关闭课程标签页后也能直接打开，可以把以下内容保存到用户目录下的 `.config/lms-mentor/course.json`，换成自己的课程地址和标题。这个文件独立于技能安装目录，只在本机使用。只填普通课程链接，不要放入登录令牌、密码或 Cookie。

```json
{
  "course_url": "https://lms.example.org/student/course/4",
  "course_title": "AP Computer Science A",
  "browser": "Edge"
}
```

## 运行时会发生什么

- 默认处理本次启动时待提交的常规作业和编程作业。考试、测验、教师追问、补交、订正和重复练习不在默认范围内。
- 登录失效或需要验证时，技能会停下并提醒你。在原浏览器中完成验证后回复“继续”，技能会核对已有进度。提交结果不明确时不会重复交卷。
- 如果当前会话没有 Computer Use，技能会按[连接指南](skills/lms-mentor/references/browser-setup.md)检查可用的浏览器工具。安装技能本身不会开通设备权限，平台要求的授权和确认仍需完成。
- 实际测试已覆盖通过 Computer Use 打开 Edge 中的课程、识别登录状态和读取待交数量。尚未在真实作业上验证完整的作答和交卷流程。

[查看执行规则](skills/lms-mentor/SKILL.md) · [查看 Codex 默认提示](skills/lms-mentor/agents/openai.yaml)
