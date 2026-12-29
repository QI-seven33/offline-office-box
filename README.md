# 离线办公盒子 Offline Office Box

> **不联网、不上传文件、双击即用**：把 6 个高频办公工具塞进 1 个 HTML 文件。内置 CSP 网络禁闭（`connect-src 'none'`），浏览器层面物理禁止任何网络请求，涉密表格、合同、照片都能放心处理。

![离线办公盒子](assets/cover.png)

## 立即免费试用（不用下载也能先用）

- **在线直接打开体验版（GitHub Pages）**：https://qi-seven33.github.io/offline-office-box/trial/
- **下载离线体验版 HTML / ZIP**：https://github.com/QI-seven33/offline-office-box/releases/download/v1.0.0-trial/trial-v1.0.0.zip
- **¥9.9 完整版直接购买（面包多）**：https://mbd.pub/o/bread/YZaZm51saQ==
- **落地页**：https://qi-seven33.github.io/offline-office-box/
- **开发过程与实现细节文章（掘金）**：https://juejin.cn/post/7724244067425386506

下载 ZIP 解压后，双击里面的 `.html` 用 Chrome / Edge 即可离线使用，无需安装、无需注册。

## 6 个模块解决什么

| 模块 | 能干什么 | 体验版额度 | 完整版 |
| --- | --- | --- | --- |
| 表格合并 | xlsx / xls / csv 混选合并，GB18030 乱码自动回退，列并集对齐、来源列，导出 XLSX / 带 BOM CSV | 最多 3 个文件、每文件 500 行 | 不限 |
| 按列拆分 | 按某列拆成多个 XLSX ZIP、CSV ZIP 或多工作表 XLSX | 同上 | 不限 |
| 去重清洗 | 按指定列去重（保留首/末条）、去空格换行、全角转半角、忽略大小写 | 同上 | 不限 |
| 批量改名 | 前缀/后缀/编号补零/查找替换/非法字符清理，输出 ZIP 附对照表 CSV，不改原文件 | 最多 20 个文件 | 不限 |
| 图片压缩 | JPG / PNG / WebP 批量缩放、调画质、对比体积、打包 ZIP | 最多 5 张 | 不限 |
| PDF 合并/提页 | 多份 PDF 合并成一份，按 `1-3,5` 表达式提取页码 | 最多 4 个 PDF | 不限 |

## 真实界面截图

![表格合并](assets/ui-merge.png)
![批量改名](assets/ui-rename.png)
![PDF 工具](assets/ui-pdf.png)

## 完整版与授权

完整版解除上表所有额度限制，首发价 **¥19.9**。面包多创作者审核正在走流程，上架后购买链接会同步更新到落地页与本仓库。

---

**隐私承诺**：所有计算都在你本机浏览器内完成，页面 CSP 已声明 `default-src 'self'; script-src 'unsafe-inline' blob:; connect-src 'none'; img-src 'self' data: blob:; style-src 'self' 'unsafe-inline'`（体验版为内联单文件写法），断开 Wi-Fi 也一样能用。