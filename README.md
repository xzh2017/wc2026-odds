# 🏆 2026世界杯 · 实时赔率 & AI预测

> FIFA World Cup 2026™ · bet365实时赔率 · 泊松分布 · 动态ELO · 多因子AI预测

## 🚀 快速发布

### 方式1：GitHub Pages (推荐，免费)

```bash
# 1. 先登录GitHub (只需一次)
"/c/Program Files/GitHub CLI/gh" auth login

# 2. 创建仓库并推送
"/c/Program Files/GitHub CLI/gh" repo create wc2026-odds --public --source=. --push

# 3. 启用GitHub Pages
"/c/Program Files/GitHub CLI/gh" repo edit --pages-source="main" --pages-branch="main"
```

### 方式2：Netlify拖拽发布 (30秒，免费)

1. 打开 https://app.netlify.com/drop
2. 把 `index.html` 拖进去 → 立即可访问

### 方式3：本地打开 (0秒)

直接双击 `index.html` 即可在浏览器中使用。

## 🔧 功能

- 📊 72场世界杯小组赛完整赛程 (北京时间)
- 🎯 泊松分布 + 动态ELO + 6因子融合AI预测
- 📋 12组小组积分榜 + 晋级形势分析
- 🔴 45秒实时比分轮询 + LIVE跑马灯
- ⚡ 多源竞速赔率 (本地0ms + Football-Data.org + The Odds API)
- 💰 EV期望值计算 + 赔率去抽水分析
- ⚠️ 冷门检测 + 控分预警 + 淘汰赛路径
- 📱 响应式设计 (桌面/平板/手机)

## 🔑 API Keys (可选)

不填任何Key也能用 — 基于ELO+档案的智能模拟赔率。填入Key获取真实赔率：

| 数据源 | 注册地址 | 免费额度 |
|--------|---------|---------|
| Football-Data.org | https://www.football-data.org/client/register | 150次/天 |
| The Odds API | https://the-odds-api.com | 500次/月 |

## 📈 模型版本

**v3.1** — 动态ELO + 泊松分布 + 多源竞速 + 小组分析
