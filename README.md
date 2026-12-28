# Journal Tags

Zotero 条目列表显示 EasyScholar 期刊标签和影响因子。

> 本仓库为 [`chen7447/journal-tags`](https://github.com/chen7447/journal-tags) 的 Zotero 11 适配分支，支持 Zotero 7–11（包括 Zotero 11 的多窗口与多文库标签页）。

## 安装

1. 关掉 Ethereal Style 的「期刊标签列 / 影响因子列」（两插件会抢同一列）。
2. 如之前安装过原版 `chen7447/journal-tags`（插件 ID `journaltags@chen7447`），请先**禁用或卸载原版**。本分支使用新插件 ID `journaltags@BoyaYan` 以避免更新冲突，但会自动复用原有的偏好设置、EasyScholar 密钥与 `journal-tags-cache.json` 缓存。
3. 从 [Releases](https://github.com/BoyaYan/journal-tags/releases) 下载 `journal-tags.xpi`，工具 → 插件 → 安装插件。
4. 重启 Zotero。

## 使用

1. 编辑 → 设置 → Journal Tags，填 **EasyScholar 密钥**，点 **读取**（只补缺失，已缓存的秒回）；**重新读取** 先清空可见期刊缓存再全量重拉。
2. 条目列表右键列标题，勾选 **期刊标签**、**影响因子**。
3. 右键列头菜单底部有 **期刊标签（重新读取）** 与 **影响因子（刷新）** 快捷入口。
4. 影响因子列：徽标长度按当前视图 min–max 归一，最长者为最高影响因子，随列宽等比缩放；点徽标强制刷新该期刊。

缓存超过 180 天（`cacheMaxAgeDays`，0 为关闭）会在渲染时自动后台刷新。

密钥在 [EasyScholar](https://www.easyscholar.cc/) 申请。缓存文件：Zotero 配置目录下的 `journal-tags-cache.json`。

## 设置

| 项 | 含义 | 默认 |
|---|---|---|
| 显示字段 | 标签列要画的 EasyScholar 字段，逗号分隔 | `sciif, sci, utd24, ajg, sciBase, ssci, pku, 复合影响因子` |
| 标签映射 | `原名=显示名` | `北大中文核心=北核, SCIIF=IF, …` |
| 分区颜色 | 1–5 区背景色 | `#ffe2dd, #e8deee, …` |
| 排序 | 标签列排序键，`-` 前缀表示数值倒序 | `sci, -sciif` |
| 影响因子字段 | 影响因子列用哪个字段 | `sciif` |

## 参考

期刊标签与影响因子功能参考 [ZoteroStyle](https://github.com/MuiseDestiny/ZoteroStyle)。本插件刻意只保留这一项单一功能，不含 ZoteroStyle 的其他繁杂特性。

## 开发

```bash
npm install
npm run build   # 输出 .scaffold/build/journal-tags.xpi
```
