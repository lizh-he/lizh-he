# 李志河 · Li Zhihe

<img src="./assets/gh-banner.svg" width="100%" alt="李志河 · AI 应用落地">

<p align="center">
  <img src="./assets/gh-avatar.svg" width="96" height="96" alt="李志河" style="border-radius:50%">
</p>

<p align="center">
  <strong>16 年后端 · 企业级 AI Agent 从 0 到 1 · 高级技术经理</strong>
</p>

<p align="center">
  <a href="mailto:415212943@qq.com">415212943@qq.com</a>
</p>

---

## 一句话

我做过跑在生产上的 AI 应用，不是 Demo。

多轮问答、RAG 召回、MCP 工具调用、模型动态路由与降级、评测与 Bad Case 闭环——
这些不是方案文档里的名词，是我在真实线上被用户投诉、被监控告警逼出来的东西。

## 我解决什么问题

| 你遇到的问题 | 我的判断 | 可交付物 |
|---|---|---|
| 「我们要做个智能客服」，但需求说不清 | 先问 5 个问题再动手：场景是高频还是偶发、错了代价多大、数据能不能出域、有没有人在用、验收标准是什么。**场景不收敛就别开工** | 需求澄清清单 · 场景收敛建议 · 验收标准定义 |
| Agent 上线了，但效果时好时坏 | 先分清是检索问题还是生成问题。90% 的「效果不好」是召回不准，不是模型不行。检索侧没做好就换模型，基本是烧钱 | 召回链路诊断 · 排序去重策略 · 效果指标定义 |
| Demo 跑得好，上不了生产 | Demo 到生产差 8 件事：评测集、降级策略、告警口径、成本控制、人工接管、Bad Case 闭环、监控、验收标准。**前 3 件不做，后面全是补丁** | 生产化改造清单 · 上线前体检报告 · 优先级排期 |
| 模型成本压不下来 | 成本三段拆：人力是大头、模型调用、运维迭代（首年开发费的一个固定比例）。**token 降一半，总价只降一成**——降的是最小分母，别指望靠降 token 省钱 | 成本拆解模型 · SaaS vs 自研判断表 · 保守区间估算 |
| 线上告警不可信，团队不知道该不该慌 | AI 系统的告警必须和真实失败路径逐条对齐。模型调用失败、超时、重试耗尽、工具调用异常是四种不同的失败，混在一起统计既漏报又重复 | 失败路径梳理 · 告警口径方案 · 唯一计数口径设计 |
| 老系统迭代多年，改不动了 | 重构的第一步不是改代码，是重新划分模块边界。**代码混乱的根因通常在边界不清，不在语法** | 重构路线图 · 模块边界设计 · 灰度切换方案 |

## 能力矩阵

> 熟练度按「能独立上线并背锅」为专家级标准。每项能力的证据在 [digital-assets 仓库](https://github.com/lizh-he/digital-assets/tree/main/cases)（8 个脱敏案例，编号与作者私有案例库一致）。

| 能力 | 熟练度 | 实战年限 |
|---|---|---|
| 企业级 Agent 落地全链路 | 专家 | 4 年 |
| Agent 稳定性与降级设计 | 专家 | 4 年 |
| RAG 知识检索与召回优化 | 专家 | 4 年 |
| MCP 工具调用与多轮对话编排 | 专家 | 4 年 |
| AI 落地的需求翻译 | 专家 | 16 年 |
| 分布式系统与跨服务一致性 | 专家 | 16 年 |
| 业务 0→1 与系统设计 | 专家 | 16 年 |
| 模型评测与 Bad Case 闭环 | 熟练 | 4 年 |
| 遗留系统重构 | 熟练 | 12 年 |

## 三个我敢接的判断

#### 「这个 Agent 项目到底能不能做」

我不接需求没冻结的项目，但会先告诉你差什么。
场景不收敛的项目，失败率不是技术问题造成的，是需求没谈清造成的。

#### 「效果不稳定先改哪」

先查召回，不是先换模型。
检索侧的切分、混合检索、Top-K 阈值没做完就换模型，准确率提升通常在几个百分点以内，成本翻几倍。

#### 「成本能不能降」

我会先给你成本三段拆解。
人力是大头，模型调用只是一段，运维按首年开发费的一个固定比例预留。
降 token 降的是最小分母。
（这段是判断方法，不是某个项目的账单；具体区间要看你自己的团队和用量来算。）

## 脱敏案例（8 个，可直接读）

- [CASE-01 生产级 Agent 的告警口径治理](https://github.com/lizh-he/digital-assets/blob/main/cases/CASE-01.md)
- [CASE-02 新业务线 0→1 的系统搭建](https://github.com/lizh-he/digital-assets/blob/main/cases/CASE-02.md)
- [CASE-03 跨系统审核链路的数据一致性](https://github.com/lizh-he/digital-assets/blob/main/cases/CASE-03.md)
- [CASE-04 遗留系统重构与能力收口](https://github.com/lizh-he/digital-assets/blob/main/cases/CASE-04.md)
- [CASE-05 模型评测与 Bad Case 闭环](https://github.com/lizh-he/digital-assets/blob/main/cases/CASE-05.md)
- [CASE-07 回答指纹与漂移归因机制](https://github.com/lizh-he/digital-assets/blob/main/cases/CASE-07.md)
- [CASE-08 ES 跨大版本无缝迁移](https://github.com/lizh-he/digital-assets/blob/main/cases/CASE-08.md)
- [CASE-09 Agent 稳定性与降级设计](https://github.com/lizh-he/digital-assets/blob/main/cases/CASE-09.md)

## 资产库

方法论、提示词、模板、脱敏案例都在这里，欢迎直接拿去用：

### [lizh-he/digital-assets](https://github.com/lizh-he/digital-assets)

方法论、提示词、模板、脱敏案例都在这里，欢迎直接拿去用。

我的具体经历和案例做了脱敏，保留在私有层。公开层的规则是：
**每一条能力声明都挂证据锚点，挂不上的就降级，绝不吹。**

## 联系我

- 邮箱：415212943@qq.com
- 领域：企业级 Agent 落地的咨询、诊断与实施

如果你们正在做或准备做 AI 落地，把问题丢过来，我用真实项目的经验给你判断和下一步。

---

## License

[MIT](https://github.com/lizh-he/lizh-he/blob/main/LICENSE)
