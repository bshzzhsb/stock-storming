# stock-storming

`stock-storming` 是一个产业链及股票研究项目，用三种互补视角帮助形成更稳健的投资研究结论：

- **Stock Storming 总调度视角**：把 Serenity、巴菲特和格雷厄姆三种方法合并成一份结构化投研报告，并分别给出防御型和进取型投资建议。
- **Serenity 视角**：从热点和产业链出发，拆供应链层级，寻找真实瓶颈、证据链和优先研究标的。
- **巴菲特视角**：从企业长期质量、护城河、能力圈、所有者思维和安全边际出发，审视一笔投资是否值得长期持有。
- **格雷厄姆视角**：从财务安全、正常化盈利、保守估值和安全边际出发，区分投资、投机、防御型买入和进取型买入。

本项目用于研究辅助，不执行交易，不承诺收益。所有当前价格、财报、公告、监管文件和持仓信息都应以最新公开资料核验。

## 视角来源

### Stock Storming 总调度视角

本项目已内置：[`.agents/skills/stock-storming/SKILL.md`](.agents/skills/stock-storming/SKILL.md)

Stock Storming 负责把三种视角合理调度到同一份报告中。触发条件较宽：当用户要求深度调研、分析产业链、分析某只股票、研究行业主题、比较候选公司或给投资建议时，都可以使用它。每个章节都分别给出 Serenity、巴菲特和格雷厄姆观点，最后综合三者，分别形成防御型投资者和进取型投资者的建议。

### Serenity 视角

原始链接：[muxuuu/serenity-skill](https://github.com/muxuuu/serenity-skill/tree/main)

Serenity 视角适合产业链主题研究，例如 AI 半导体、机器人、CPO、算力、电力设备、创新药等。它的核心路径是：

1. 从市场叙事还原真实需求。
2. 拆解下游需求、系统集成、芯片/器件、设备、材料、封测和基础设施。
3. 寻找供应商少、验证周期长、扩产困难、客户认证严格、材料或工艺要求高的瓶颈层。
4. 再回到股票和基金方向，按证据强弱、产业链位置、估值压力和风险排序。

### 巴菲特视角

原始链接：[will2025btc/buffett-perspective](https://github.com/will2025btc/buffett-perspective)

巴菲特视角适合判断一家公司是否是“值得长期拥有的企业”。它重点关注：

1. 经济护城河：品牌、规模、网络效应、转换成本、成本优势或监管壁垒是否持久。
2. 能力圈：是否真的理解这家公司和行业，还是应该放进“太难”篮子。
3. 市场先生：价格波动是否提供机会，而不是左右判断。
4. 复利滚雪球：企业是否有足够长的坡和足够湿的雪。
5. 所有者思维：买股票是否像买整个企业一样谨慎。
6. 决策纪律：安全边际、管理层诚信、打孔卡规则、报纸测试和避免杠杆投机。

### 格雷厄姆视角

本项目已内置：[`.agents/skills/graham-perspective/SKILL.md`](.agents/skills/graham-perspective/SKILL.md)

格雷厄姆视角适合对单只股票做保守价值评估。它要求先检查资产负债表、盈利稳定性、股东回报和估值，再判断是否存在足够安全边际。没有安全边际时，不给出买入评级。

## 安装 stock-storming skills

四个视角都可用 `npx skills add` 安装。Serenity 和巴菲特来自原始仓库；Stock Storming 总调度视角和格雷厄姆视角来自本仓库：

```bash
npx skills add https://github.com/bshzzhsb/stock-storming --skill stock-storming
npx skills add https://github.com/bshzzhsb/stock-storming --skill graham-perspective
npx skills add https://github.com/muxuuu/serenity-skill --skill serenity-skill
npx skills add https://github.com/will2025btc/buffett-perspective --skill buffett-perspective
```

## 使用示例

```text
用 stock-storming 分析 A 股 AI 半导体产业链，每个章节都给出 Serenity、巴菲特和格雷厄姆观点，最后分别给防御型和进取型投资者建议。
```

```text
用 stock-storming 分析 [公司/股票代码] 是否值得投资，综合产业链位置、护城河、财务安全和安全边际。
```

```text
用 serenity-skill 深度调研 A 股 AI 半导体产业链，先找产业链瓶颈，再给出优先研究标的。
```

```text
用巴菲特视角分析这家公司是否值得长期持有，重点看护城河、管理层、能力圈和安全边际。
```

```text
用格雷厄姆的方法评估这只股票，判断它是防御型买入、进取型买入、观察名单、投机还是拒绝。
```

## 推荐组合流程

1. 先用 Serenity 视角确定产业链中更值得研究的瓶颈层和候选公司。
2. 再用巴菲特视角筛掉不具备长期护城河、管理层质量或能力圈清晰度的公司。
3. 最后用格雷厄姆视角做价格与安全边际检查，避免“好公司、坏价格”。
