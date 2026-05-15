# 🔍 KOL Finder — YouTube · Instagram · TikTok

> 一个纯前端的 KOL 搜索工具，无需服务器，双击 HTML 文件即可在浏览器中使用。
> 基于 Apify 爬虫平台，支持三平台合并搜索、多选筛选、去重记录、商务邮箱抓取、一键导出 CSV。

---

## ✨ 功能介绍

| 功能 | 说明 |
|---|---|
| 三平台搜索 | YouTube / Instagram / TikTok 同时搜索，结果合并展示 |
| 关键词扩展 | 输入一个词，自动扩展为多个组合（review / unboxing / 2025 等） |
| 平台开关 | 每个平台独立 ON/OFF 开关，灵活控制搜索范围 |
| 多选筛选 | 平台 / 国家 / KOL梯队 / 合作建议 / 联系方式 / 出现状态，全部支持多选 |
| 去重记录 | 下载 CSV 时自动标记已见博主，再次搜索显示「曾经出现」和首次发现日期 |
| 商务邮箱抓取 | 勾选 YouTube 博主，一键调用专属 Email Scraper 获取真实商务邮箱 |
| 导出 CSV | 一键导出当前筛选结果，文件名自动带日期和关键词 |

---

## 🚀 快速开始

### 第一步：注册 Apify 账号

1. 打开 [apify.com](https://apify.com) 点击右上角 **Sign Up** 注册
2. 注册完成后进入 **Console**（控制台）
3. 点击左下角头像 → **Settings** → **Integrations**
4. 找到 **API token**，点击 **Copy** 复制

> 💡 **套餐建议**：免费套餐每月 $5 额度，够基础体验。如需 Instagram / TikTok 稳定出数据，建议升级到 **Starter $29/月**（包含 Residential Proxy，大幅提升抓取成功率）。

---

### 第二步：配置 API Token

1. 用任意文本编辑器打开 `kol_finder_public.html`
   - **Windows**：右键文件 → 打开方式 → 记事本
   - **Mac**：右键文件 → 打开方式 → 文本编辑
   - **推荐**：用 VS Code 打开，更方便
2. 按 `Ctrl+F`（Windows）或 `Cmd+F`（Mac）搜索：
   ```
   YOUR_APIFY_TOKEN_HERE
   ```
3. 将 `YOUR_APIFY_TOKEN_HERE` 替换成你自己的 Apify Token：
   ```javascript
   // 改之前：
   const APIFY_TOKEN = "YOUR_APIFY_TOKEN_HERE";

   // 改之后（示例）：
   const APIFY_TOKEN = "apify_api_xxxxxxxxxxxxxxxxxxxxxx";
   ```
4. 保存文件（`Ctrl+S` / `Cmd+S`）

---

### 第三步：打开工具

双击 `kol_finder_public.html`，选择用 **Chrome 或 Edge** 打开。

> ⚠️ 不支持 Safari（CORS 跨域限制），请务必使用 Chrome 或 Edge。

---

## 📖 详细使用说明

### 搜索博主

1. 在顶部搜索框输入关键词，例如：`AI recorder`、`translation device`
2. 通过平台开关选择要搜索的平台（**绿色 ON = 开启**，**灰色 OFF = 关闭**）
3. 设置每个平台的返回条数（条数越多耗时越长、费用越高）
4. 点击 **搜索** 按钮或按 **回车键**
5. 等待 30–90 秒，结果自动展示在表格中

**快捷词**：点击搜索框下方的标签自动填入常用关键词：
`AI recorder` · `voice note` · `translation device` · `productivity tools` · `meeting notes AI` · `tech gadgets` · `AI gadget review` · `study tools`

---

### 筛选结果

搜索完成后，使用筛选栏缩小范围（全部支持多选）：

| 筛选项 | 说明 |
|---|---|
| 平台 | 只看某个或某几个平台 |
| 目标市场 | 按国家筛选，**建议同时勾选 N/A**，避免遗漏国家未知的博主 |
| KOL 梯队 | Micro 1K–50K / Mid 50K–300K / Large 300K+ |
| 合作建议 | 推荐合作 / 可考虑 / 不推荐 |
| 联系方式 | 有邮箱 / 仅DM |
| 出现状态 | 首次出现 / 曾经出现 |

---

### 抓取商务邮箱（仅 YouTube）

1. 搜索完成后，勾选你感兴趣的 YouTube 博主（每行第一列的勾选框）
2. 表格上方绿色栏显示已选数量和预估费用（**约 $0.12 / 个博主**）
3. 点击 **抓取商务邮箱** 按钮，等待 30–60 秒
4. 邮箱和真实国家信息自动更新到表格

> 此功能会跳过验证码，直接获取 YouTube About 页面的真实商务邮箱，命中率接近 100%。

---

### 下载 CSV

点击右下角 **下载 CSV（并标记已下载）** 按钮：
- 导出当前筛选后的所有博主数据
- 文件名格式：`kol_2025-01-01_AI_recorder.csv`
- **同时将本次博主标记为「已见」**，下次搜到同一博主会显示「曾经出现」+ 首次发现日期

---

### 去重记录

- 去重记录存储在**浏览器本地**（localStorage），同一台电脑同一个浏览器自动共享
- 点击 **清除去重记录** 按钮可以重置所有历史记录
- 换浏览器或清除浏览器数据会导致记录丢失

---

## 📊 数据字段说明

| 字段 | 说明 |
|---|---|
| 平台 | YouTube / Instagram / TikTok |
| 账号名称 | 博主频道名，点击蓝色链接可跳转主页 |
| 粉丝数 | 订阅/关注人数 |
| 梯队 | Micro（1K–50K）/ Mid（50K–300K）/ Large（300K+） |
| 国家 | 账号所在国家（N/A 表示未获取到，可通过「抓取商务邮箱」补充） |
| 互动率 | 点赞数 ÷ 播放量；≥5% 优质，≥3% 达标 |
| 均播放量 | 近期视频平均播放量 |
| 内容类型 | 科技测评 / 开箱 / 效率工作流 / 教程 / Vlog / 科技数码 |
| 邮箱/联系方式 | 商务邮箱（如有），否则显示 DM |
| 合作建议 | 基于互动率和播放量综合评分：推荐合作 / 可考虑 / 不推荐 |
| 出现状态 | 首次出现 / 曾经出现 |
| 首次发现 | 第一次下载 CSV 时记录的日期 |
| 匹配关键词 | 本次搜索使用的关键词 |

---

## 💰 费用参考

| 操作 | 预估费用 |
|---|---|
| YouTube 搜索 100条 | ~$0.24 |
| Instagram 搜索 50条 | ~$0.08 |
| TikTok 搜索 50条 | ~$0.09 |
| 一次三平台完整搜索 | ~$0.40–1.00 |
| 抓取商务邮箱（每个博主） | ~$0.12 |

> 免费套餐每月 $5 额度，约可进行 5–10 次完整搜索。

---

## ⚠️ 注意事项

1. **必须用 Chrome 或 Edge 打开**，Safari 因 CORS 限制无法使用
2. **Instagram 和 TikTok 需要 Residential Proxy**，免费套餐可能返回空结果，建议升级 Starter 套餐
3. **商务邮箱抓取仅支持 YouTube 博主**，Instagram / TikTok 博主无此功能
4. **筛选国家时建议同时勾选 N/A**，避免遗漏大量国家信息缺失的博主
5. **去重记录绑定浏览器本地**，团队多人使用时建议指定一台固定电脑操作

---

## 🔧 使用的 Apify Actor

| Actor | 用途 | Actor ID |
|---|---|---|
| YouTube Scraper | YouTube 视频和频道搜索 | `streamers~youtube-scraper` |
| Instagram Scraper | Instagram 话题/账号搜索 | `apify~instagram-scraper` |
| TikTok Scraper | TikTok 话题搜索 | `clockworks~tiktok-scraper` |
| YouTube Channel Email Scraper | 抓取 YouTube 频道商务邮箱 | `dataovercoffee~youtube-channel-business-email-scraper` |

---

## 📝 License

MIT License — 自由使用和修改，请勿将含有 API 密钥的版本公开分享。
