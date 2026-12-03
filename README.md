# 站群搭建指南 + 站群规划 Skill

群鱼学院 · 清华韩敏

《站群搭建指南》（45 页）讲清楚哪些站群能做、哪些是雷，以及从判断要不要建站，到选域名、做内容、接询盘、看数据的完整方法。

`b2b-site-network-planner` 把指南里的方法做成 AI 能执行的流程：判断每个候选站该不该建、用子目录还是独立域名，给要建的站写站点任务卡，列独有内容清单，生成上线检查表和评估计划。

| 文件 | 是什么 |
|---|---|
| [`站群搭建指南.pdf`](站群搭建指南.pdf) | 指南，先读第 3、4 章（该不该建、站点任务卡） |
| [`skills/b2b-site-network-planner/`](skills/b2b-site-network-planner/) | Skill，装进 Codex 或 Claude Code 使用 |

**下载全部**：点页面上方绿色 **Code** → **Download ZIP**。

## 安装到 Codex

复制下面这段话发给 Codex：

```text
请用 $skill-installer 安装群鱼学院的站群规划 Skill。
https://github.com/QunYu-Academy/b2b-site-network-planner/tree/main/skills/b2b-site-network-planner
安装完成后告诉我如何调用。此次只安装。
```

手动安装：下载 ZIP 解压，把 `skills/b2b-site-network-planner` 整个文件夹放进 `~/.codex/skills/`。

## 安装到 Claude Code

下载 ZIP 解压，在解压后的文件夹里运行：

```bash
mkdir -p ~/.claude/skills && cp -R skills/b2b-site-network-planner ~/.claude/skills/
```

Windows：把文件夹复制到 `C:\Users\你的用户名\.claude\skills\`（Codex 是 `.codex\skills\`）。装完重新打开 Claude Code 或 Codex。

## 怎么用

把下面这段话发给 AI，改成你自己的情况：

```text
用 b2b-site-network-planner 帮我规划站群。
我们是做【产品】的工厂，主站是【网址】，主要客户是【国家 / 客户类型】。
我在考虑做：【比如：德国站、酒店家具行业站、自有品牌站】。
我们的情况：【这类客户有没有询过盘？当地有没有库存和销售？谁负责新站？】
```

它会告诉你每个站该不该建、为什么，并给要建的站写好任务卡。

## 原则

只做业务型站群：每个站背后都要有一门真实的生意，有一群主站服务不好的客户。不提供任何操纵排名的做法。

有问题，到视频评论区留言。
