# 国家队ETF每日净买入卖出报表

线上页面: https://turnin888.github.io/gjd/

## 自动刷新

GitHub Actions 每天北京时间 08:30 和 09:30 自动运行 `refresh.py`，
抓取 ETF 份额与净值数据，重新生成 `index.html` 并提交回 `main` 分支，
GitHub Pages 随后自动重新部署。也可以在 Actions 页手动运行
`每日自动刷新国家队ETF报表` 工作流。

口径: 34 只国家队相关宽基 ETF。净买入 = (当日份额 - 前一日份额) x 当日单位净值。
数据仅为展示，不构成投资建议。
