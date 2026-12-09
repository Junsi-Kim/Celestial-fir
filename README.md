# Celestial Fir · 星空圣诞树 🎄

An interactive, glowing particle Christmas tree — a small creative coding project celebrating the winter sky.

用代码写下冬日浪漫：从跳动的星星开始，逐渐生成一棵发光的粒子圣诞树，搭配动态极光、飘雪和星光。

## Live demo / 在线体验

[Open Celestial Fir / 打开圣诞树](https://celestial-fir-christmas.vercel.app/)

## Features / 作品特点

- Procedural 3D-style particle tree rendered with Canvas 2D / Canvas 粒子绘制与三维投影
- Animated starlight, tree formation, aurora, snow and decorative lights / 星光、树体生成、极光、飘雪及装饰灯
- Glowing handwritten-style SVG lettering and scrolling decorative code / 发光花体字与滚动代码
- Responsive desktop and mobile layout with adaptive rendering / 手机与电脑自适应布局
- Self-contained HTML, CSS and vanilla JavaScript; no external libraries required / 单文件运行，无需第三方库

## Run locally / 本地运行

Download this repository using **Code → Download ZIP**, extract it, and open `index.html` in a modern desktop browser. On mobile, use the live demo link in Safari or Chrome rather than a messaging application's HTML attachment preview.

下载并解压项目，在电脑浏览器打开 `index.html` 即可。手机建议通过上面的在线体验链接打开，聊天软件的附件预览可能无法执行 JavaScript。

Optional local server / 可选本地服务器:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Controls / 操作

| Control | Function |
| --- | --- |
| Replay / R | Restart animation / 重播 |
| Pause / Space | Pause or resume / 暂停或继续 |
| Clean view / H | Toggle controls / 隐藏或恢复操作按钮 |
| Fullscreen / F | Enter fullscreen if supported / 全屏（视浏览器支持情况而定） |

## Files / 文件结构

- `index.html` — Responsive version used for the live site / 在线手机版及电脑版
- `original/Christmas_Celestial_Fir.html` — Original desktop version / 原始版本

## License / 使用许可

The source is publicly viewable. No open-source license has been selected yet; please request permission before redistributing or modifying it for publication.

源码公开供浏览学习，目前未指定开源许可协议；如需再发布或修改后公开发布，请先征得许可。

Built with AI-assisted creative coding.
