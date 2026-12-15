# WBOX 游戏中心

WBOX 的静态游戏站，首发作品 **WBox Minecraft C++ 版**。首页是游戏卡片墙，Minecraft 只是第一张卡，后面加游戏补一张卡片即可。纯 HTML，直接丢 GitHub Pages 就能跑。

## 目录

```
index.html        整站（样式和逻辑全部内联）
assets/hero.png   游戏卡片封面
data/users.json   所有 WBOX 账号数据（单个 JSON）
.nojekyll         关闭 Jekyll，让 Pages 原样发布
```

## 部署

1. 新建仓库，把本目录全部文件推上去（保留 `assets/`、`data/`）。
2. Settings → Pages → Deploy from a branch，分支 `main`、目录 `/ (root)`。
3. 仓库设成 **Public**，否则访客读不到账号数据。

## 加一张游戏卡片

游戏库是 JS 渲染的，只改 `index.html` 里的 `GAMES` 数组，加一行就多一张卡：

```js
{ title: '游戏名', meta: '版本 / 体积', desc: '一句话介绍',
  tag: '标签', mono: '封面大字', c1: '#主色', c2: '#底色',
  url: 'https://下载链接' },
```

- `mono` + `c1` / `c2`：自动生成渐变封面（不用准备图片）。
- 想用真封面，改成 `img: 'assets/xxx.png'`，并去掉 `mono` / `c1` / `c2`。
- `url` 就是下载跳转地址，点卡片上的「下载」先弹 3 秒倒计时，再新标签页打开。

数组最后会自动追加一张「待上架」占位卡，不用手动加。

## 已上架的下载链接

| 游戏 | 网盘 |
|---|---|
| WBox Minecraft C++ 版 | buzzheavier.com/jmxaou62ltk1 |
| GTA V 22GB | buzzheavier.com/gay0rakzbzyk |
| GTA V 40GB | buzzheavier.com/w6gqiq80wacf |
| FIFA 25 | gofile.io/d/X63yOk |
| Minecraft Dungeons OPTI | gofile.io/d/X84Xk0 |
| 荒野大镖客：救赎 | gofile.io/d/8YODzt |
| 极限竞速：地平线 5 | gofile.io/d/eVupkr |
| 极限竞速：地平线 4 | 1fichier.com/?m7e103bpg5hh76fzhppg |
| 堡垒之夜 轻量版 | gofile.io/d/zfEcQx |

## WBOX 账号

- 一个账号通用 WBOX 全部项目；注册/登录全在前端，密码用 `SHA-256 + 站点盐 + 600 轮迭代` 存哈希。
- 每台浏览器在 `localStorage` 留副本；管理员在「⚙ 数据同步设置」里填 `owner/repo`、分支、`data/users.json` 和一个 GitHub 令牌，就能拉取 / 合并上传 / 导出 / 导入。
- 数据结构：

```json
{
  "version": 1,
  "updatedAt": 1750000000000,
  "users": [
    {
      "username": "pangpang",
      "nickname": "胖胖2023",
      "passHash": "…",
      "role": "member",
      "createdAt": 1750000000000,
      "lastLogin": 1750000000000,
      "downloads": 3,
      "updatedAt": 1750000000000
    }
  ]
}
```

## 一句实话

静态站点没有服务端：令牌只存在管理员那台浏览器里，不能写进代码或公开仓库。所以别人在自己设备注册的账号，需要管理员点一次「合并并上传」才会进仓库 JSON；想让所有访客注册即写入，只能加一层 Cloudflare Worker / 云函数持有令牌，那不是 GitHub Pages 能干的事。
