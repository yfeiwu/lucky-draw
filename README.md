# 中国瑞达 · 年会幸运抽奖

[English](README.en.md) · [项目介绍](docs/ABOUT.md) · [在线体验](https://yfeiwu.github.io/lucky-draw/)

面向年会大屏的中国瑞达风格抽奖网页。单文件运行，支持离线使用。

![深色模式](docs/images/preview.webp)

![浅色模式](docs/images/preview-light.webp)

## 功能

- 中国瑞达透明 SVG 标识，深蓝与红色主视觉
- 深色和浅色主题，自动记住浏览器中的选择
- 3D 名单滚轮、中奖揭晓、礼花和音效
- 五档奖项及席位设置，零席位奖项自动隐藏
- 姓名与部门手动输入，或从 CSV、Excel `.xlsx` 导入
- 中奖后自动移出候选池，支持查看和导出中奖名单

## 使用

1. 打开[在线页面](https://yfeiwu.github.io/lucky-draw/)，或用 Chrome、Edge 打开 `index.html`。
2. 点击「名单与设置」，填写活动信息、参与名单和各奖项席位。
3. 点击「导入 CSV / Excel」可预览文件内容，再选择替换或追加。确认后保存设置。
4. 点击「开启幸运」开始抽奖。中奖记录可在幸运榜单中导出。

快捷键

| 按键 | 功能 |
| --- | --- |
| F | 切换全屏 |
| 空格 | 开始或继续抽奖 |
| M | 开关音效 |
| 数字键 | 按抽奖页显示顺序切换奖项 |
| Esc | 关闭弹窗 |

## 名单与奖项

名单可每行填写一位，格式为 `姓名,部门`。导入时建议使用「姓名」「部门」表头，列顺序可调整，其他列会忽略。多工作表 Excel 可选择工作表，页面也提供 CSV 模板下载。

CSV 支持 UTF-8、UTF-16 和 GB18030。旧版 `.xls` 请另存为 `.xlsx`。单次导入文件上限为 20 MB，最多 50000 行。重复的姓名和部门会自动合并。

将奖项席位设为 0 后，该奖项会从抽奖页隐藏，可在设置中重新启用。已有中奖记录的奖项不能将席位降至已中奖人数以下。

## 数据与文件

名单、设置和中奖记录保存在当前浏览器的本地存储中。导入的文件在浏览器内处理。默认名单仅供演示，请在正式活动前替换。

`index.html` 已内嵌 Logo 和所需样式、脚本。[china-rida-logo.svg](assets/china-rida-logo.svg) 为独立透明标识，深色页头使用浅蓝字标以保持可读性。

## 文件结构

```text
index.html                 抽奖页面
README.md                  中文使用说明
README.en.md               English guide
assets/
  china-rida-logo.svg      独立矢量标识
docs/
  ABOUT.md                 中文项目介绍
  ABOUT.en.md              English overview
  images/                  当前与历史界面预览
```
