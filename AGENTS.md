# AGENTS.md — Flying Fish 作品集仓库说明（写给 AI 助手）

修改这个仓库之前，请先完整读完本文件。

## 这个仓库是什么

- 仓库：`meisong-oss/flying-fish`
- 用途：主人的个人海报作品集网站「Flying Fish · 飞鱼」，文艺风格，用于个人展示
- 网址：https://meisong-oss.github.io/flying-fish/
- 发布方式：GitHub Pages，Source = Deploy from a branch，分支 `main`，目录 `/(root)`
- 改动推送到 `main` 后，网站 1～2 分钟内自动更新

## 文件结构

```
/
├── index.html        网站唯一的页面（样式和脚本都写在这个文件里，没有外部依赖）
├── AGENTS.md         本说明
├── README.md         仓库简介
└── *.JPG / *.jpg     作品照片，全部放在根目录，和 index.html 同一层
```

现有作品（文件名必须和 index.html 里引用的完全一致，包括大小写）：

| 编号 | 文件名 | 标题 | 地点 |
|---|---|---|---|
| No.01 | 九寨.JPG | 九寨 | 四川 |
| No.02 | 北京胡同5.JPG | 胡同 | 北京 |
| No.03 | 宽窄巷子02.JPG | 宽窄巷子 | 成都 |

## 添加新作品的流程

1. **处理照片**
   - 转成 JPG（不要上传 HEIC，浏览器显示不了）
   - 长边 2500～3000 像素，单张控制在 5MB 以内
   - 新文件名用英文小写 + 数字 + 短横线，例如 `hutong-06.jpg`，不要用中文和空格
2. **上传**到仓库根目录
3. **修改 index.html**：在 `<main class="works" id="works">` 里、最后一个作品区块之后，按下面的模板加一段，编号顺延：

```html
  <section class="work">
    <figure data-full="文件名.jpg">
      <img src="文件名.jpg" alt="标题" loading="lazy">
    </figure>
    <div class="caption">
      <span class="no">No.04</span>
      <span class="title">标题</span>
      <span class="place">地点</span>
    </div>
  </section>
```

   - `data-full` 和 `src` 两处文件名都要改
   - 标题和地点**先问主人**，不要自己编
   - 作品会自动一左一右交替排版，不需要额外设置
4. **提交**到 `main`，说明写清楚，例如「添加作品 No.04 胡同」
5. 等 1～2 分钟，打开网址确认新作品显示正常、点击能放大

## 设计规范（不要改动，除非主人要求）

- 底色 `#f4f1ea`（米白纸张），文字 `#2b2a27`，辅助灰 `#8a857b`，强调红 `#9c3b2e`（印章、编号）
- 字体：宋体系（Songti SC / STSong / SimSun），英文用 Georgia 斜体
- 封面：竖排大标题「飞鱼」+ 红色小印章「作品」，左上角 FLYING FISH，右下竖排一句话
- 作品说明文字竖排；手机端（宽度 ≤ 700px）自动改成横排、单列
- 点击照片全屏放大，点击或按 Esc 关闭
- 不引入外部字体、框架或 CDN，保持单文件

## 注意事项

- 不要删除或重命名已有照片；如必须改名，同时修改 index.html 里的两处引用
- 不要改仓库的 Pages 设置
- 每次改完，用简单的中文告诉主人改了什么（主人是平面设计师，刚开始用 GitHub）
- 涉及删除、改设计风格、改网址这类大改动，先问主人
