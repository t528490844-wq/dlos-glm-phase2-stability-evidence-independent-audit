# GLM 独立审计包 · 稳定性历史证据（唯一入口）

- 任务: `DLOS-GLM-VISUAL-LIFE-ENGINE-ROUND03-PHASE2-STABILITY-EVIDENCE-INDEPENDENT-AUDIT` · 生成: 2026-12-28T17:53:37.651572+00:00
- **先读**: GLM-STABILITY-EVIDENCE-AUDIT-REPORT.md
- 判词: A/B/C/D/E/F/G 全 PASS → OVERALL_INDEPENDENT_AUDIT = **PASS**（仅指历史报告与冻结输入通过审计；E3/E4 保持 NOT_EXECUTED；不代表 Phase 2 整体 PASS）

## 关键结论
- 输入身份: 权威 ZIP 287,604,175 B / `3cd36ba0…`，59 成员与冻结目录逐字节互证；双口径 59/50 分别成立。
- 版本身份: R1=v0.2.5（误载，现场证据）；R2/R3/R4=v0.2.6（现场检查点逐点证实）。
- 连续性: 四个独立实例（窗口不重叠）；最大单轮 3.23h；**无任何一轮达 8h**；E3=NOT_EXECUTED（正确）。
- R4: 17/17 文件吻合；13 段录像全部逐帧解码，帧链 0→11460 无缺失无重复，时间戳单调，seg-012 截断与设备离线吻合。
- 指标: FPS 56.99–59.76（中位 57.12）、p95 18.2（末窗）/18.3（跨窗最大）、堆 0.7–1.5MB 无增长、控制台错误 0。
- 矩阵: 37 行精确吻合（29/4/0/0/4）；E3/E4 行 NOT_EXECUTED；人工视觉验收不在矩阵内（历史判词记 INCOMPLETE，Owner 待裁）。
- 发现: MINOR×3（R2 行、R4 末采样、堆范围）、INFO×2（p95 口径、矩阵过期总结行）、LOW×1（矩阵 prose）、GLM 工具 INFO×1；开发 MER 13 项缺口全部如实登记并确认。

## 文件说明

| 文件 | 说明 |
|---|---|
| GLM-STABILITY-EVIDENCE-AUDIT-REPORT.md | 主报告（A–G 全维度+问题清单+边界） |
| GLM-RUN-IDENTITY-VERIFICATION.json | A: 逐检查点版本身份独立核验 |
| GLM-RUN-CONTINUITY-REVIEW.json | B: 独立性/连续性/时长复算 |
| GLM-RUN04-EVIDENCE-REVIEW.json | C: R4 文件/检查点/资源/设备事件 |
| GLM-VIDEO-SEGMENT-VERIFICATION.json | C: 13 段录像逐段解码+烙印时间戳 |
| GLM-STABILITY-METRICS-REVIEW.json | D: 指标复算+负载对比+GPU 口径 |
| GLM-E3-E4-VERDICT-REVIEW.json | E/F: E3/E4 状态核验 |
| GLM-HISTORICAL-MATRIX-CROSSCHECK.json | G: 37 条矩阵精确解析 |
| GLM-AUDIT-EVIDENCE-INDEX.json | 输入身份（ZIP/清单/SHA/远端/工具） |
| GLM-AUDIT-SHA256SUMS.txt | 本包逐件 SHA-256 |

## 边界

只读审计；不代表 E3/E4 测试 PASS；不代表 Phase 2 整体 PASS；不构成后续阶段授权；等待 GPT 复核与 Owner 裁定。