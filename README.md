# etf-div-board

杠杆 ETF 派息套利看板（非官方）：币安杠杆 ETF 永续在除息前后的折价、资金费、剩余空间、五个交易所的价格和派息复盘。

线上地址：https://juiceless.cn/etf-div-board/

- 页面是单个文件 `site/index.html`，没有构建步骤，推送到 `main` 后由 GitHub Pages 自动发布。
- 页面由脚本生成，请不要直接修改。
- 页面每 30 秒读取一次 `https://juiceless.cn/etf-div/api/` 的只读 JSON。采集程序不在这个仓库里。
- 本仓库不含任何密钥、口令或账户信息，也不下单。

数据来自各交易所公开接口。派息估计、警报线和操作安排都是个人判断，可能是错的，不构成投资建议。
