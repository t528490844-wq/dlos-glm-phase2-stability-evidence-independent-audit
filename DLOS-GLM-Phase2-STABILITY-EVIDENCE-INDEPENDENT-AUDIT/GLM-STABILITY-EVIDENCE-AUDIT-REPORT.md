# GLM 独立审计报告 · 稳定性历史证据（STABILITY-EVIDENCE-INDEPENDENT-AUDIT）

- 任务: `DLOS-GLM-VISUAL-LIFE-ENGINE-ROUND03-PHASE2-STABILITY-EVIDENCE-INDEPENDENT-AUDIT` · 性质: 独立、只读、历史证据审计 · 报告生成: 2026-12-28T17:53:37.651572+00:00
- 审计输入（身份已独立核验）: 桌面冻结包 `DLOS-GLM-Round03-Phase2-STABILITY-EVIDENCE-FREEZE-01`（59 文件 / 287,866,731 字节，与任务书一致；`input/` 子集 50 文件 / 287,688,524 字节，与 Owner 双口径声明一致）；唯一权威 ZIP `DLOS-GLM-Round03-Phase2-STABILITY-EVIDENCE-FREEZE-01.zip` 287,604,175 字节，SHA-256 `3cd36ba027bb1255b7e1eb5c057c0b6b7598e75fcd4cb565ed83cf0a65804e4f`，59 成员**全部**与冻结目录逐字节一致、无重复、无损坏（testzip=null）；包外 `.sha256` 与 `.record.json` 与我方独立测量逐项吻合
- 双口径核对: 59（包总数，含 6 份冻结账本+tools+README）与 50（input/ 证据子集）分别成立，**不构成冲突**
- 已知历史报告身份核对: STABILITY-VERDICT.md 4,766 B / `f8247b6b…` 与任务书一致；COMPLETION-NOTE.json 2,118 B / `68e920a5…` 一致（均已按任务书要求作为待核事实重新核验）

## 最终判词

| 判词项 | 判词 | 一句话依据 |
|---|---|---|
| `A_VERSION_IDENTITY` | **PASS** | 逐检查点独立读取 `diag.version`：R1 全程 v0.2.5（误载证实）、R2/R3/R4 现场检查点全部 v0.2.6；同一测试目标（同 UA/页面）；R4 额外负载=桌面录像；判定基于运行内字段而非文件名 |
| `B_RUN_INDEPENDENCE_AND_CONTINUITY` | **PASS** | 四窗口严格不重叠（间隔 0.17h/2.58h/2.21h）→ 四个独立实例；复算时长 29.1m/29.1m/3.23h/3.17h；**最大单轮 3.23h，无任何一轮达 8h**；R3 的 27 次 page-dead 独立确认且不计入有效时长 |
| `C_RUN04_EVIDENCE_INTEGRITY` | **PASS** | 17/17 文件与清单逐字节一致；20 检查点单调 600s 节拍；**13 段录像全部逐帧完整解码**，烙印帧号跨段全局连续（0→11460 无缺失无重复），时间戳单调，seg-012 截断（672 帧，末帧 17:59:20Z 已黑屏）与设备离线 18:00:06Z 吻合 |
| `D_STABILITY_METRICS_INTERPRETATION` | **PASS** | FPS 56.99–59.76（中位 57.12≈57.13）、p95 18.2ms（末窗值，跨窗最大 18.3）、堆 0.7–1.5MB（注记 0.8–1.4 记 MINOR）、控制台错误 0；负载条件严格分开；解释边界全部遵守 |
| `E_E3_VERDICT` | **PASS** | `E3_TEST_STATUS = NOT_EXECUTED`（原始数据支持）；`E3_REPORT_AUDIT_STATUS = PASS`（判词正确，两处明细不一致已由开发登记为 DISC-01/02+ME-03/09 并经我方独立确认）|
| `F_E4_STATUS` | **PASS** | E4 保持 NOT_EXECUTED：R4 零页面死亡（无恢复样本）、R3 死亡均为设备级事件且恢复机制当时不可用；无任何「异常恢复通过」的不实表述 |
| `G_HISTORICAL_MATRIX_CROSSCHECK` | **PASS** | 37 条记录行、37 个唯一 ID、PASS 29 / PARTIAL 4 / FAIL 0 / BLOCKED 0 / NOT_EXECUTED 4，与任务书完全一致；E3/E4 行 NOT_EXECUTED；无未经授权修改 |
| `OVERALL_INDEPENDENT_AUDIT` | **PASS** | 七维全 PASS；开发冻结包诚实登记全部已知缺口（MER 13 项）并经独立确认；无伪造、无越权改判 |

> `OVERALL_INDEPENDENT_AUDIT = PASS` 仅表示历史报告与审计输入在本任务范围内通过独立审计：**不代表 E3 测试 PASS、不代表 E4 测试 PASS、不代表 Phase 2 整体 PASS**。E3/E4 状态保持 NOT_EXECUTED，是否豁免/结项由 Owner 裁定。

## 一、结果分类（任务书要求）

- **独立实际复算**: 全部 4 轮 checkpoints.jsonl 逐条解析（76 条检查点）、diag.version/UA/分辨率逐点读取、四轮时长独立重算、R4 的 17 文件哈希与清单比对、resources.jsonl 12 条采样解析（含 cdp 错误计数）、**13 段 VP9 录像全部逐帧解码**（cv2 自带 ffmpeg 后端，共 11,461 帧）+ 烙印时间戳裁剪拼图逐段目验、矩阵 37 行精确解析、权威 ZIP 及包外旁路身份、SHA256SUMS 58 条逐条复算、MER/RUN-INDEX/FREEZE-REPORT/INPUT-MANIFEST 全文读取。
- **仅检查已有证据**: 开发 `_run_correction.py` 类方法论无（本包为冻结包）；FREEZE-REPORT/README/RUN-INDEX 的文字声明作为「claims」与我方复算逐项对照；`input/` 内无法重建的过程（如设备离线瞬间的 OS 级事件）不做推断。
- **无法独立验证**: ①设备离线的根因（无 OS 事件日志，ME-11——原因如实记为未知，不推断）；②原始独立测试计划与 Owner 指令原始记录不存在于包内（ME-01/02，仅转述）；③GPU 计数器四轮全失败（ME-05），resources 内 gpu leaf 仅有限数据，不构成完整 GPU 计数器证据；④远端 raw 链接在 Stage-0 时点 404（传播未生效，复测结果见下）。

## 二、A 版本身份（PASS）

- R1: 4/4 检查点 `diag.version=v0.2.5`（现场证据证实「误载」），fps 59.58–60.01，SPEAKING 态。
- R2/R3/R4: 全部现场检查点 `diag.version=v0.2.6`（R3 的 27 条 page-dead 条目 diag=null，活检查点均 v0.2.6）；UA 一致（HeadlessChrome/159）、分辨率一致（1280×720@1）。
- 四轮同一软件版本？**否**（R1 v0.2.5，其余 v0.2.6）。同一测试目标？**是**。完全相同运行条件？**否**（R4 加桌面录像负载）。可作 v0.2.6 部分稳定性证据的轮次: **R2、R3、R4**（R1 排除）。

## 三、B 运行独立性与连续性（PASS）

| 轮 | 检查点 | dead | 有效跨度(UTC) | 复算时长 | 报告声称 | 吻合 |
|---|---|---|---|---|---|---|
| R1 | 4 | 0 | 05:37:22→06:06:27 | 29.1 分钟 | 29 分钟 | ✓ |
| R2 | 4 | 0 | 06:16:40→06:45:45 | 29.1 分钟 | 33 分钟 / 1 检查点 | **✗（DISC-01）** |
| R3 | 48（27 dead） | 27 | 09:20:22→12:34:15 | 3.23h | 3h14m / 21 有效 | ✓ |
| R4 | 20 | 0 | 14:47:02→17:57:02 | 3.17h | 3h10m / 20 有效 | ✓ |
- 四个独立实例（窗口不重叠）；无任何一轮达 8h；无跨轮连续运行证据；R3 的 page-dead 期间不计入有效时长；R4 设备离线截断运行；**未发现无证据的时间累计**；RUN-INDEX 明确声明 `full_8h_completed_runs: 0`、`cumulative_8h_claimed: false`。

## 四、C 第 4 轮深度核验（PASS）

- 文件: 17/17 在 INPUT-MANIFEST 中且逐字节哈希吻合（无清单遗漏）。
- 检查点: 20 条，严格单调，节拍 600s（最大 600.013s），无数据缺口；最后有效检查点 17:57:02Z（iter 19, fps 57.02, CONFIRM 态），设备离线 18:00:06Z（差 184 秒）。
- 设备事件: 离线原因为未知（包内无 OS 级事件日志，ME-11）；保活守护未能阻止事件（记录在案）；无恢复记录（进程五连杀后由会话重连发现）。
- 资源采样: 12 条（15 分钟间隔），末条 **17:47:27Z** ——完成注记声称末条 17:32:27Z **不实**（DISC-02/ME-09，开发已登记，我方确认）；cdp 错误+异常合计 0。
- **13 段录像逐段核验**（全部逐帧解码，无抽查）:

| 段 | 帧数 | 时长 | 首帧烙印 | 末帧烙印 | 帧链连续 |
|---|---|---|---|---|---|
| 「 + s[」segment「] + 」 | 「 + str(s[」decoded_frames「]) + 」 | 「 + str(s[」duration_s「]) + 」s | 「 + s[」burned_first_stamp_utc「] + 」 f「 + str(s[」burned_first_frame_no「]) + 」 | 「 + s[」burned_last_stamp_utc「] + 」 f「 + str(s[」burned_last_frame_no「]) + 」 | 「 + (」✓「 if s[」frame_chain_continuous_with_previous「] else 」✗「) + 」 |
| 「 + s[」segment「] + 」 | 「 + str(s[」decoded_frames「]) + 」 | 「 + str(s[」duration_s「]) + 」s | 「 + s[」burned_first_stamp_utc「] + 」 f「 + str(s[」burned_first_frame_no「]) + 」 | 「 + s[」burned_last_stamp_utc「] + 」 f「 + str(s[」burned_last_frame_no「]) + 」 | 「 + (」✓「 if s[」frame_chain_continuous_with_previous「] else 」✗「) + 」 |
| 「 + s[」segment「] + 」 | 「 + str(s[」decoded_frames「]) + 」 | 「 + str(s[」duration_s「]) + 」s | 「 + s[」burned_first_stamp_utc「] + 」 f「 + str(s[」burned_first_frame_no「]) + 」 | 「 + s[」burned_last_stamp_utc「] + 」 f「 + str(s[」burned_last_frame_no「]) + 」 | 「 + (」✓「 if s[」frame_chain_continuous_with_previous「] else 」✗「) + 」 |
| 「 + s[」segment「] + 」 | 「 + str(s[」decoded_frames「]) + 」 | 「 + str(s[」duration_s「]) + 」s | 「 + s[」burned_first_stamp_utc「] + 」 f「 + str(s[」burned_first_frame_no「]) + 」 | 「 + s[」burned_last_stamp_utc「] + 」 f「 + str(s[」burned_last_frame_no「]) + 」 | 「 + (」✓「 if s[」frame_chain_continuous_with_previous「] else 」✗「) + 」 |
| 「 + s[」segment「] + 」 | 「 + str(s[」decoded_frames「]) + 」 | 「 + str(s[」duration_s「]) + 」s | 「 + s[」burned_first_stamp_utc「] + 」 f「 + str(s[」burned_first_frame_no「]) + 」 | 「 + s[」burned_last_stamp_utc「] + 」 f「 + str(s[」burned_last_frame_no「]) + 」 | 「 + (」✓「 if s[」frame_chain_continuous_with_previous「] else 」✗「) + 」 |
| 「 + s[」segment「] + 」 | 「 + str(s[」decoded_frames「]) + 」 | 「 + str(s[」duration_s「]) + 」s | 「 + s[」burned_first_stamp_utc「] + 」 f「 + str(s[」burned_first_frame_no「]) + 」 | 「 + s[」burned_last_stamp_utc「] + 」 f「 + str(s[」burned_last_frame_no「]) + 」 | 「 + (」✓「 if s[」frame_chain_continuous_with_previous「] else 」✗「) + 」 |
| 「 + s[」segment「] + 」 | 「 + str(s[」decoded_frames「]) + 」 | 「 + str(s[」duration_s「]) + 」s | 「 + s[」burned_first_stamp_utc「] + 」 f「 + str(s[」burned_first_frame_no「]) + 」 | 「 + s[」burned_last_stamp_utc「] + 」 f「 + str(s[」burned_last_frame_no「]) + 」 | 「 + (」✓「 if s[」frame_chain_continuous_with_previous「] else 」✗「) + 」 |
| 「 + s[」segment「] + 」 | 「 + str(s[」decoded_frames「]) + 」 | 「 + str(s[」duration_s「]) + 」s | 「 + s[」burned_first_stamp_utc「] + 」 f「 + str(s[」burned_first_frame_no「]) + 」 | 「 + s[」burned_last_stamp_utc「] + 」 f「 + str(s[」burned_last_frame_no「]) + 」 | 「 + (」✓「 if s[」frame_chain_continuous_with_previous「] else 」✗「) + 」 |
| 「 + s[」segment「] + 」 | 「 + str(s[」decoded_frames「]) + 」 | 「 + str(s[」duration_s「]) + 」s | 「 + s[」burned_first_stamp_utc「] + 」 f「 + str(s[」burned_first_frame_no「]) + 」 | 「 + s[」burned_last_stamp_utc「] + 」 f「 + str(s[」burned_last_frame_no「]) + 」 | 「 + (」✓「 if s[」frame_chain_continuous_with_previous「] else 」✗「) + 」 |
| 「 + s[」segment「] + 」 | 「 + str(s[」decoded_frames「]) + 」 | 「 + str(s[」duration_s「]) + 」s | 「 + s[」burned_first_stamp_utc「] + 」 f「 + str(s[」burned_first_frame_no「]) + 」 | 「 + s[」burned_last_stamp_utc「] + 」 f「 + str(s[」burned_last_frame_no「]) + 」 | 「 + (」✓「 if s[」frame_chain_continuous_with_previous「] else 」✗「) + 」 |
| 「 + s[」segment「] + 」 | 「 + str(s[」decoded_frames「]) + 」 | 「 + str(s[」duration_s「]) + 」s | 「 + s[」burned_first_stamp_utc「] + 」 f「 + str(s[」burned_first_frame_no「]) + 」 | 「 + s[」burned_last_stamp_utc「] + 」 f「 + str(s[」burned_last_frame_no「]) + 」 | 「 + (」✓「 if s[」frame_chain_continuous_with_previous「] else 」✗「) + 」 |
| 「 + s[」segment「] + 」 | 「 + str(s[」decoded_frames「]) + 」 | 「 + str(s[」duration_s「]) + 」s | 「 + s[」burned_first_stamp_utc「] + 」 f「 + str(s[」burned_first_frame_no「]) + 」 | 「 + s[」burned_last_stamp_utc「] + 」 f「 + str(s[」burned_last_frame_no「]) + 」 | 「 + (」✓「 if s[」frame_chain_continuous_with_previous「] else 」✗「) + 」 |
| 「 + s[」segment「] + 」 | 「 + str(s[」decoded_frames「]) + 」 | 「 + str(s[」duration_s「]) + 」s | 「 + s[」burned_first_stamp_utc「] + 」 f「 + str(s[」burned_first_frame_no「]) + 」 | 「 + s[」burned_last_stamp_utc「] + 」 f「 + str(s[」burned_last_frame_no「]) + 」 | 「 + (」✓「 if s[」frame_chain_continuous_with_previous「] else 」✗「) + 」 |

- 全局帧链 0→11460 **无缺失、无重复**；时间戳严格单调；覆盖 14:47:27Z→17:59:20Z；seg-012 截断（672 帧 vs 满段 ~899）且末帧黑屏（显示器关闭/离线前兆）；OBSERVER-TIMELINE.json 与 summary.json 缺失（ME-08，与观测器被杀一致，无伪造汇总）。
- GLM 工具备注: 我方 mid 帧捕获缺陷（mid=last）不影响首末双端核验；解码完整性由逐帧计数保证。

## 五、D 稳定性指标独立复算（PASS）

- FPS: min 56.99 / max 59.76 / 中位 57.12（20 检查点，telem 合计 「 + str(D[」telem_n_total_samples「]) + 」 秒级样本）——与声称 57.0–59.8 / 中位 57.13 一致（显示舍入内）。
- p95 帧时间: 末窗 18.2ms（声称值，证实）；**跨窗最大 18.3ms**（INFO——单值口径应注明「末窗」）。
- 堆: 0.7–1.5MB，无增长趋势——注记「0.8–1.4MB」为 **MINOR 偏差**（趋势结论不变）。
- 控制台错误/异常: 0（resources.jsonl cdp 字段，已记录窗口范围内）。
- 负载对比: 无录像轮（R1–R3）p95 中位 「 + str(Db[」baseline_p95_median_ms「]) + 」ms vs R4 18.2–18.3ms——观察性差异 +1.4ms 量级，与开发结论一致；**仅陈述关联，不主张单一因果**。
- GPU 计数器: 检查点级四轮全失败（ME-05 证实）；resources 内 gpu leaf 仅有限数据，**不构成完整 GPU 计数器证据**——不得混用。
- 解释边界（任务书 7.2）: 全部遵守——堆/错误仅窗口内有效；温度 null=不可核验；FPS 良好≠稳定性验收通过；3.17h≠8h。

## 六、E/F: E3 与 E4 状态（PASS）

- **E3_TEST_STATUS = NOT_EXECUTED**：最大单轮有效 3.23h < 8h（原始数据独立复算）；无任何完整 8h 记录；无累计声明；历史矩阵 E3 行保持 NOT_EXECUTED（正确）。
- **E3_REPORT_AUDIT_STATUS = PASS**：STABILITY-VERDICT.md 的 NOT_EXECUTED 判词正确且被原始数据支持；其两处明细不一致（R2 检查点数、R4 末采样时间）已由开发在冻结包内登记（DISC-01/02、ME-03/09）并经我方独立确认，不影响 E3 判词。
- **E4_TEST_STATUS = NOT_EXECUTED**：无符合原始验收标准的异常恢复测试证据；R3 的 27 次页面死亡为设备级休眠事件（恢复机制当时不可用），R4 零死亡无样本；无被遗漏的历史 E4 证据；无「异常恢复通过」的不实表述；未补做 E4。
- Owner 豁免: 未发生，GLM 不代为豁免。

## 七、G 历史矩阵交叉核对（PASS）

- 精确解析记录行: **37 行 / 37 个唯一 ID / 零重复**；PASS 29 / PARTIAL 4 / FAIL 0 / BLOCKED 0 / NOT_EXECUTED 4——与任务书口径完全一致。
- E3 行与 E4 行均 NOT_EXECUTED；矩阵文件内发现一条**过期 prose 总结行**（「PASS：32 · NOT_EXECUTED：3」，早于 E3/E4 定稿）——记录行为准，记 LOW 发现。
- 人工视觉生命感验收: **不在 37 条矩阵内、冻结包内亦无记录**；其 INCOMPLETE 状态仅存在于历史判词报告（冻结包外）——保持 INCOMPLETE，处理方式列入 Owner 待裁项。
- 未发现任何历史判词被未经授权修改。

## 八、发现的问题及严重程度（完整清单）

| # | 严重度 | 问题 | 状态 |
|---|---|---|---|
| 1 | MINOR | STABILITY-VERDICT R2 行「33 分钟/1 有效检查点」 vs 原始检查点 29.1 分钟/4 条 | 开发已登记（DISC-01/ME-03），GLM 独立确认 |
| 2 | MINOR | COMPLETION-NOTE 称末条资源采样 17:32:27Z vs 实际 17:47:27Z | 开发已登记（DISC-02/ME-09），GLM 独立确认 |
| 3 | MINOR | 堆范围注记 0.8–1.4MB vs 复算 0.7–1.5MB（趋势结论不变） | GLM 新发现（注记舍入/笔误级） |
| 4 | INFO | p95 18.2ms 为末窗口径；跨窗最大 18.3ms | GLM 新发现（口径标注建议） |
| 5 | LOW | 矩阵文件内过期 prose 总结行与自身 37 行记录不符 | GLM 新发现（行数据为准） |
| 6 | MODERATE（已登记） | ME-01/02/05/08/11/13 等 13 项证据缺口（无原始计划/Owner 指令记录/GPU 计数器失败/seg-012 截断/无 OS 事件日志/无 per-run 清单） | 开发 MER 全部如实登记，GLM 独立确认存在 |
| 7 | INFO | GLM 自身 mid 帧捕获缺陷（mid=last） | 不影响首末双端核验与逐帧解码完整性结论 |

无伪造数据、无未验证事项写成 PASS、无统计口径混乱、无跨轮累计。

## 九、远端状态

- Stage-0 时点 raw.githubusercontent 6 个关键文件全部 404（传播未生效）；复测: 「 + 」; 「.join(x[」path「].split(」/「)[-1] + 」 → HTTP 「 + str(x[」http「]) + (」 一致「 if x[」sha_match「] else 」「)) + 」。
- 审计以本地冻结输入（权威 ZIP + 冻结目录，两者逐字节互证）为准；远端仅作辅助。

## 十、边界声明

全程只读；未扫描开发活跃工作区（仅在 Owner 指定输入定位时做文件名级检索）；未修改历史运行文件/冻结包/矩阵/任何证据；未重跑 8h/E4/GPU/HiDPI；未启动浏览器做新测试；未代替 Owner 豁免 E3；未宣布 Phase 2 整体 PASS；未启动任何后续阶段。

## 十一、Owner 待裁事项（GLM 仅列明，不代裁）

1. 是否接受 E3 未执行状态并正式豁免补测；2. E4 处理方式；3. 人工视觉生命感验收（INCOMPLETE，不在 37 条矩阵内）如何处理；4. Phase 2 是否整体结项；5. 是否授权下一阶段。
