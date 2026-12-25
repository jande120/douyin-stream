# douyin-stream

把一条抖音视频通过 GitHub Actions 转封装并发布成可直接播放的流地址。

- 源视频：抖音「用户8860902382567」— *Merry Christmas Mr. Lawrence*，约 5 分 53 秒，1080p
- 流程：Actions 运行时从抖音拉取源视频 → `ffmpeg -c copy -movflags +faststart` 转封装 → 发布到 GitHub Release 资产 → 同时生成播放页推到 `gh-pages`
- 播放页：`https://jande120.github.io/douyin-stream/`（需在仓库 Settings → Pages 里把 Source 选为 `gh-pages` 分支）
- 直链：`https://github.com/jande120/douyin-stream/releases/download/stream/stream.mp4`（支持 Range，可边下边播、可拖进度）

重新推流：向 `main` 推送任意提交，或在 Actions 页面手动 Run workflow。

> 说明：视频版权归原作者所有，此仓库仅作个人观看用途的技术演示。