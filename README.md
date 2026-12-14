# video-replica — 1:1 复刻爆款视频 Skill

> ⭐ **Support This Project**
>
> [![GitHub stars](https://img.shields.io/github/stars/oeaf/video-replica-skill?style=social)](https://github.com/oeaf/video-replica-skill)
> [![GitHub forks](https://img.shields.io/github/forks/oeaf/video-replica-skill?style=social)](https://github.com/oeaf/video-replica-skill)
>
> 如果这个项目对你有用，欢迎点个 ⭐ Star！

把「1:1 复刻爆款视频」写成 Agent 能直接执行的 Skill：锁人 → 四张定妆照 → 机器实测拆解 → 动作迁移 → 干净背景 → 逐帧验收 → 清元数据交付。任何一步不过关，不进下一步。

融合来源（方法归原作者，本仓做工程化整理）：
- @TWAISearch《用 Muse 1:1 复刻爆款视频｜把整套 Skill 拆开了》https://x.com/TWAISearch/status/2132131962458607628
- @LiEvancool《用 Muse 1:1 复刻爆款视频｜实拆 10 条案例，4 步法与 5 个硬坑》https://x.com/LiEvancool/status/2129942885785325971

## 给 Agent 的安装说明

把本仓的 `SKILL.md` 放进你的技能目录（如 `~/.muse/skills/video-replica/SKILL.md` 或工作区 `.agents/skills/video-replica/`），两个 template-*.md 一并复制。依赖：ffmpeg/ffprobe（实测拆解）；可选 video-shots 拉片、video-scrub 清元数据。

## 用法

对 Agent 说：「按 video-replica skill 复刻这条参考视频：<本地 MP4 路径>，严格按顺序不要跳步，定妆照先交我批准，动作必须走动作迁移，工具不可用就停下告诉我，交付前抽帧自检，只修坏段。」

## 目录

- `SKILL.md` — 全流程（含空词翻译表、六硬坑、定向返工）
- `template-character-lock.md` — 人物锁定档案模板
- `template-breakdown.md` — 参考视频拆解表模板

## License

整理文字 MIT；原方法出处见上。
