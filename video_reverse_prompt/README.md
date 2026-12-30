# video_reverse_prompt

Muse 自定义 skill：从一段参考视频反推可直接使用的生成提示词。

- 抽帧、分镜拆解、镜头/光线/音频（波形、BPM）分析
- 输出分镜表 + 中文提示词（需要时附英文版）+ 首帧图生视频提示词
- 支持换主体复刻（例如换成自己的人物模型）
- 附带开源视频工具检索（离线索引 + GitHub 实时搜索）和纯代码动画 SOP

## 来源与改造

改编自 [zhenbai123/GPT-code-video-skills](https://github.com/zhenbai123/GPT-code-video-skills)
（MIT 协议，见 LICENSE）。2026-12-30 安装前做过安全审计：脚本为 Python 标准库
（可选 numpy）+ ffmpeg/ffprobe，不读环境变量/密钥/Cookie，无上传与遥测；
唯一联网路径是 `skill_finder.py --live` 用搜索词查询 GitHub 公开 API。

相对上游的改动：

- SKILL.md 重写为 Muse 适配版，重心放在视频反推提示词，代码出片与生态检索降为次要路径
- 配置目录从 `~/.video-code-studio/` 改到本 skill 内的 `.config/`
- 保留全部 7 份 guides、4 个脚本和离线数据索引；未带上游多语言 README

## 用法

直接把视频发给 Muse，说「反推一下这个视频的提示词」即可自动触发。
分析产物默认写到 `~/workspace/video_reverse/<slug>/`。
