<div align="center">

# CS2 Supply History

**CS2 饰品存世量历史档案**

按日保存 SteamDT 存世量快照，追踪每件饰品的供应变化。

[**下载全部数据 ↓**](https://github.com/zouheyun/cs2-supply-history/archive/refs/heads/main.zip)　 ·　 [按日期浏览](./daily/)　 ·　 [饰品清单](./items.csv)　 ·　 [数据字典](./schema.json)

</div>

---

## 为什么记录存世量？

训练量化模型时，我发现steamdt和csqaq等站只能查到当下存世量的数字，无法把存世量作为有效参数，是限制模型表达能力的重要因素。

于是我决定从今天开始，每天为同一批饰品留一份记录。

| 首次记录 | 初始饰品池 | 更新计划 | 数据格式 |
| :--- | :--- | :--- | :--- |
| 2026 年 12 月 21 日 | 交易额top3000 | 每日 · 北京时间 | CSV · UTF-8 |

## 看一眼数据

以下三条记录来自 [2026 年 12 月 21 日的快照](./daily/2026/12/2026-12-21.csv)，饰品名称通过 `steamdt typeVal` 关联自 [饰品清单](./items.csv)。

| 饰品 | 磨损 | 存世量 | 观测时间（北京） |
| :--- | :--- | ---: | :--- |
| ★ Butterfly Knife \| Gamma Doppler | 崭新出厂 | 30,213 | 13:15:51 |
| ★ Karambit \| Doppler | 崭新出厂 | 34,582 | 13:15:51 |
| ★ Sport Gloves \| Hedge Maze | 久经沙场 | 5,694 | 13:15:51 |

> [!NOTE]
> 各日覆盖情况请以当天文件的 `status` 为准。

## 如何使用

1. 在 [`items.csv`](./items.csv) 中按英文市场名 `marketHashName` 找到饰品。不同磨损分别记录。
2. 打开 [`daily/`](./daily/) 下的 `YYYY/MM/YYYY-MM-DD.csv`，按 `typeVal` 关联。请将这个 ID 读作**字符串**，避免长整数丢失精度。
3. 按实际观测时间 `observed_at` 排序，读取存世量 `supply`。做回测时，只使用决策时刻之前已经观测到的数据。

| `status` | `supply` | 含义 |
| :--- | :--- | :--- |
| `ok` | 正整数 | 页面显示的存世量 |
| `zero` | `0` | 页面显示零，可能暂未覆盖该品类，建议按未知处理 |
| `missing` | 空白 | 当天没有有效观测，保留缺口 |

<details>
<summary><strong>饰品池怎么选？为什么不每天重排？</strong></summary>

首批饰品从 45,654 条扫描记录中选出，按截至 2026 年 12 月 19 日的近 30 天累计观测成交额降序，取前 3,000 件。缺失交易日按零计入排名，只有 1,050 件具备完整的 30 天成交额记录，因此排名受数据覆盖影响。

固定饰品池后，即使某件饰品的交易热度下降，也能继续追踪它的存世量。后续新品按需追加，首次纳入日期记录在 `added_on`，不回填加入前的历史。

</details>

<details>
<summary><strong>存世量和在售量有什么区别？</strong></summary>

在售量只统计市场上正在挂牌出售的饰品。本项目记录 [SteamDT](https://www.steamdt.com/) 公开页面展示的「存世量」，无法独立核实全市场实际总量。页面数值的变化也可能来自上游统计范围或更新节奏的变化。

每天每件饰品保留首次成功观测。`observed_at` 记录本项目看到该数值的时间，上游可能更早就已更新。缺测时不沿用昨天的数值，也不做插值。

</details>

---

数据来源于 [SteamDT](https://www.steamdt.com/)，仓库仅发布数据与说明。

[反馈数据问题](https://github.com/zouheyun/cs2-supply-history/issues) · [侵权请联系作者](mailto:2412915328@qq.com)
