# 长明

一款水墨淡彩风格的纪念主题互动叙事网页作品。

**在线体验**：<https://wulishu395-maker.github.io/changming/>
**仓库**：<https://github.com/wulishu395-maker/changming>

---

## 作品简介

走进碑林，在五座碑前停下。每座碑都可以做一种致敬——献花、敬礼、擦碑、上香、点灯；动作做完，会亮起一段属于这位先辈的影像（守阵者、突击者、掩护者、通信兵、潜行者）。

五段影像都看过之后，出现最后一幕：一句「想对先辈说说」，点开是一封竖排的短信，逐句慢慢显形——「花，替你们放在碑前了」……「剩下的，我们接着走」……「不用回信」。合上信，黑场里落款两个字：**长明**。

没有计时、没有分数、没有失败，只有「轻触」与「再走一遍」。

## 玩法

1. 标题页点「进入游戏」，沿阶而上穿过门洞，进入碑林。
2. 画面下方提示「轻触　选一座」，点选任意一座碑。
3. 碑前出现五种致敬动作，选一个（或依次做完），对应一段影像自动播放；浏览器若拦截自动出声，轻触可开声。
4. 轻触收起影像返回，继续选下一座。五段影像看完后自动进入收尾一幕。
5. 收尾信读完后轻触合上，停一会儿再点可回到标题重走。

按钮做成「题款」样式（墨字 + 一道细线，无边框），浅底用墨色、暗底自动换米色；字口用隶书/楷书优先回退。

## 技术说明

| 项 | 说明 |
| --- | --- |
| 形态 | 纯静态网页，**一个 `index.html`** 承担全部逻辑与样式，无构建、无框架、无后端 |
| 渲染 | Canvas 2D 画水墨场景、碑林与粒子；DOM 浮层负责按钮、题款、提示、竖排信；`<video>` 单独一层播影像 |
| 资源 | `bg/` 三张水墨背景（约 8MB）、`film/captures/` 五段 MP4 + 五张封面 JPG（约 57MB） |
| 状态机 | `phase`：title → walk → choose → votive → act → reel → done → final → letter → end；`watched` 集合判断是否集齐五段影像 |
| 适配 | 竖屏优先，`viewport-fit=cover`，Canvas 按容器等比缩放；`playsinline` 系列属性兼顾移动端内联播放 |
| 外部依赖 | **零**。不引 CDN、不引字体文件、不调任何 API；图片与影像均为本项目生成并随仓库分发 |

## 本地运行

双击 `index.html` 即可打开。若要让五段影像完整播放，建议起一个本地静态服务（浏览器对 `file://` 下的视频有较多限制）：

```bash
python -m http.server 8000
```

然后打开 <http://localhost:8000/>。

## 目录结构

```
changming/
  index.html                 作品本体（由 game_v3.html 发布）
  bg/
    act1_ink_864.png         阶下看牌坊
    act2_forest_864.png      穿过门洞看碑林
    act2_stone_864.png       碑前
  film/captures/
    0_shouzhenzhe.mp4/.jpg   守阵者
    1_tujizhe.mp4/.jpg       突击者
    2_yanhuzhe.mp4/.jpg      掩护者
    3_tongxinbing.mp4/.jpg   通信兵
    4_qianxingzhe.mp4/.jpg   潜行者
  README.md                  本说明
  .nojekyll                  让 GitHub Pages 原样托管
```

## 调试参数（开发用，普通游玩不需要）

`?p=` 直达行进位置、`?pick=` 直达选碑、`?v=` 或 `?a=` 直达致敬、`?rl=` 直达影像、`?fin=1|2|3` 直达收尾三阶段；配合 `&nofade` 可跳过淡入直出终态，便于无头浏览器截图自查。

---

GitHub Pages 托管（`main` 分支根目录 + `.nojekyll`）。看着像旧版时按 `Ctrl + F5` 强刷（Pages 有约 10 分钟缓存）。
