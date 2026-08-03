# 我的烹饪助理 · 部署说明

这是一个纯静态网页，不需要服务器，随便选一种方式就能上线，手机浏览器打开网址即可使用，还能“添加到主屏幕”。

## 方式一：Netlify Drop（最省事，推荐）

1. 用电脑浏览器打开：https://app.netlify.com/drop
2. 把本文件夹（`deploy` 里的全部文件）直接拖进网页中间的虚线框
3. 几秒钟后就会得到一个网址（形如 `https://xxxx.netlify.app`），手机浏览器打开就能用

第一次需要注册/登录 Netlify 账号（免费），之后改文件后重新拖一次就能更新。

## 方式二：GitHub Pages

1. 注册/登录 GitHub（免费），新建一个仓库（Repository），名称随意，比如 `cooking-assistant`
2. 把本文件夹里的文件上传到仓库（网页上点 Add file → Upload files）
3. 进入仓库 Settings → Pages → Source 选 `main` 分支 / root 目录 → Save
4. 等 1-2 分钟，你的网址就是 `https://你的用户名.github.io/cooking-assistant/`

## 方式三：Vercel / Cloudflare Pages

- Vercel：https://vercel.com/new → Import → 或直接拖文件夹到 vercel.com/new 的“Deploy”
- Cloudflare Pages：https://pages.cloudflare.com → Create project → Direct Upload 拖文件夹

## 手机端使用

- 打开部署后的网址，用浏览器菜单“添加到主屏幕 / Add to Home Screen”，就会像 App 一样有图标、全屏打开
- 有网时首开会缓存，之后离线也能打开（Service Worker 已配置）
- 朗读做法用的是手机系统语音，安卓和 iPhone 都支持

## 注意事项

- 数据（已选食材、收藏、周计划等）保存在打开它的那个浏览器里，不会跨设备同步
- 更新部署时，把整个文件夹里的文件重新上传覆盖即可
