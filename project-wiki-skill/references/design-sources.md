# 参考实现与设计取舍

于 2026-12-19 从 GitHub 读取下列版本的 `SKILL.md`，下载资料位于 `/tmp/project-wiki-research/`。仅参考流程并重新编写本技能，没有运行第三方脚本，也没有安装依赖。

## Astro-Han/karpathy-llm-wiki

- 仓库 https://github.com/Astro-Han/karpathy-llm-wiki
- 已读版本 https://github.com/Astro-Han/karpathy-llm-wiki/blob/eafcc77001e496cc43499e4923b663aec722c813/SKILL.md
- 借鉴来源层与知识层分离、导入前检索归并、冲突标记、关联更新、只读查询和知识巡检。
- 本技能不采用固定一层目录、无条件保存每个来源、自动修复权限或每次查询都归档。目录与写入范围由目标项目决定。
- 证据可来自文献、代码产物、实验和用户确认。允许明确标注的推导与单位换算，不把逐字匹配等同于证据充分。

## sdyckjq-lab/llm-wiki-skill

- 仓库 https://github.com/sdyckjq-lab/llm-wiki-skill
- 已读版本 https://github.com/sdyckjq-lab/llm-wiki-skill/blob/87ef029732a3175e65e9e6d77403e44892f9c045/SKILL.md
- 借鉴初始化、素材导入、查询、健康检查和对话沉淀等意图区分，以及持续维护互相链接的 Markdown 知识页。
- 本技能不采用只给链接就默认写入、不使用用户全局路径注册、不要求安装抓取适配器。资料获取沿用当前可用工具和用户授权。

## pc-config 的原有经验

保留渐进读取、失败尝试、状态标记、增量合并、低价值信息过滤和明确写入授权。将排障主题推广到课程需求、研究概念、文献综合、实验与工程决策。共享记忆通过文件延续，不依赖能否访问其他聊天。
