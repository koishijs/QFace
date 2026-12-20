# QQNT 表情库

收集腾讯 QQ 的完整表情资源，包含高清图片、APNG 和 Lottie 动画文件。

- QQNT 表情：https://koishijs.github.io/QFace/#/qqnt （由仓库维护者手动同步）
- 微信表情：https://koishijs.github.io/QFace/#/wechat （不经常更新，可能有缺失）

> [!IMPORTANT]
> 这是一个业余的收集项目，网页只用于展示，不提供任何可用性保证，地址随时可能变化或失效。
>
> 请不要在你的项目里直接外链本站的图片或索引文件。如果需要这些资源，请从本仓库下载一份，自行托管。

---

## Development

### Generate QQNT Emoji Indexes

Requires Docker. Emoji definitions are looked up through a NapCat (QQNT) container in `docker/napcat`.

First time only: start the container, scan the QR code at http://localhost:6100/webui?token=qface with a secondary account, and enable auto login for it in the WebUI settings.

```bash
cd docker/napcat && docker compose up -d
```

Then:

```bash
pnpm gen:qqnt          # restart NapCat, look up every emoji id, download assets from the CDN, write both indexes
pnpm gen:qqnt --reuse  # rebuild from the last lookup (docker/napcat/data/definitions.json) without touching NapCat
pnpm test              # unit tests for the sync planner
```

Assets are downloaded into `.cache/qq-emoji-cdn`. When an emoji's assets change, the old files move to `public/assets/qq_emoji/<emojiId>/_history/<publish timestamp>/` (`before-<replacing timestamp>` when the publish time is unknown).

### Generate WeChat Emoji Indexes

```bash
pnpm run gen:wechat
```

> Currently broken.

---

所有表情资源均来自腾讯官方，版权归腾讯公司所有。仅供学习交流使用，请勿用于商业用途。

本仓库代码由 Koishi 团队维护，采用 MIT 协议开源。
