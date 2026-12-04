# autopilot — AI 自动驾驶工程套件

> **v3.80.2**：**worktree 落点顺序合同——根治隔离会话守卫连环拒绝（纯文档零机制）**。实证：harmony-space R1 视口修复（2026-12-04）headless worker 从主仓根起步 → setup 在主检出注册 task_dir → 会话中途 EnterWorktree → 此后写主检出 state.md / knowledge inbox 被 harness 隔离守卫拒——单会话 3 次 EDIT-MAIN-PATH + 14 次「无法静态验证」命令形态拒绝（$71.88 / 45min；守卫是 Claude Code 本体行为，按设计工作，错的是落点/顺序合同缺失）。修法：`references/headless-protocol.md` 新增「worktree 落点合同」节（对齐既有 brainstorm 落点修复先例、补齐其未覆盖的编排器主链路）：① 落点顺序主合同——worker 启动 cwd 必须已在实现 worktree 内再调 skill / setup（task_dir 由 lib.sh `init_paths` worktree-aware 决定），派单方预建 worktree（`scripts/worktree.mjs create`，stdin JSON `{name,cwd}`，自动 fetch origin 默认分支防 stale main 切支）+ 错序迁移规则（主检出旧登记弃用，新落点为准）；② 隔离会话附录——tree_sig 变体（Write worktree 内临时脚本 + `bash` 执行，替代被拒的 `source lib.sh`）与命令形态五条（Write 工具替代 heredoc / git 纯单命令 / 正文避字面 `git` / 产物不出 worktree / 跨 worktree 取证预拷或 Read+Write）。SKILL.md 零改动（主 skill 只减不增纪律）；消费路径 = headless SSOT 既有读取链 + 派单方模板（harmony-space qa-fix-dispatch 同步改造，launch cwd 直落 worktree）。验证：run-all.sh / npm test / shellcheck / headless-mode 单跑全绿。

> **v3.80.1**：**WorktreeCreate hook 创建/修复根治——装依赖退出关键路径 + 完整性 stamp + 跨进程安装锁**。实证：批量共建流水线（agent-device 仓 26 个 worktree 任务）18 次 agent 启动全灭于 "Hook cancelled"——hooks.json 300s 总预算内 `git remote show origin` + `fetch origin` + `worktree add` + `execSync('pnpm install')` 同步串跑，pnpm store 锁把 N 路并发安装串行化，叠加宿主高负载（并行 agent 跑 build/gates）拖慢，集体超预算被强杀；且超时 kill 残留半截 node_modules 后 `existsSync(nodeModules)` 判真跳过重装，agent 拿坏依赖（双层坑）。修法三件：① 安装加 180s 显式 timeout，超时/失败只降级为「worktree 已就绪，agent 侧首步需自行 pnpm install」，hook 必成功返回——worktree 创建成功 ≠ 依赖装好，300s 预算从生死线降级为尽力而为；② `node_modules/.autopilot-install-ok` stamp 判完整性，残缺/缺失一律重装；③ `.autopilot/runtime/install.lock`（mkdir + pid 存活检测 + 死锁清理）跨进程互斥，并发创建 1 装 N 让路秒回。prisma generate 同步加 60s 预算 + 非致命化。验证：仓内 acceptance 37/37；agent-device 真仓单发 + 3 路并发创建全 exit 0、stdout 契约（仅 worktree 路径）不变，并发日志实证 1 持锁安装 + 2 让路秒回，stamp 跳过路径实测。效果：批量 worktree 并行度从被迫串行恢复为 lock 让路语义的并行。

> **v3.80.0**：**project 模式 DAG 拆分原则反转——「原子性」→「默认合并」**。治项目模式总开销被拆分粒度线性放大：每任务固定承担一次完整四阶段运行（design→implement→qa→merge）+ 独立 commit，任务数是项目总开销的第一乘数，而原「原子性」原则只描述任务闭环、无合并偏向，AI 拆 DAG 天然偏细（实证：本仓唯一完整 project 运行为 3 任务线性 DAG，每任务仍承担全套 sub-agent 流水线）。修法纯文案零机制：autopilot-project SKILL.md 核心原则 1 行原位替换净 0 行——「默认合并：能合并的不拆，仅当单次运行无法承载才拆，宁少勿多」，拆分边界交 AI 运行时裁量（AI-First 默认+逃生口形态，不设机械阈值）。零脚本/测试改动。

> **v3.79.0**：**UI 视觉质量全链路优化——ux-exploration channel + 冻结锚协议 + 设计文档视觉规格传递 + 验收测试执行面挂接**。治 harmony-space 实证 UI 质量三断点（mockup 无保真标准双层失真 / design→implement 无视觉传递通道 / 观感验证不阻塞合并），沿既有谓词骨架补齐而非新建执行面：① QA 谓词 channel 合法集只扩不缩新增 `ux-exploration`，双形态（anchor-compare 锚图对照语义评分 / exploration UX 启发式走查）共用同一机械守卫，Critical 发现 = 0 二值判定进 auto-fix；`visual-residue`/`ux-exploration` 均强制 artifact 字段（stop-hook §5.7）。② brainstorm 视觉伴侣补全保真 mockup 四锚定规范（真实 tokens/数据/设备框/字体栈）+ VLM 自检环（上限 2 轮）+ Design Anchor 冻结协议（用户确认 → `$TASK_DIR/design-anchor/` 冻结，design/implement/qa 各阶段禁改锚）。③ 设计文档新增 `## 视觉规格` 传递节（锚图路径 + 逐屏规格 + 冻结声明）；blue-team 新增规则 11 视觉规格消费（按锚实现，截图对比归 QA）。④ 新增红队 T7 验收套件 `tests/ux-exploration-channel.acceptance.test.mjs`（9 场景 30 用例，spawnSync 真跑五守卫 .sh）挂进 `npm test` 白名单，补齐白名单制运行器执行面假全量缺口。

> **v3.78.0**：**治项目模式「卡住」——brief 三级解析 + 指针自愈 + 终止信号闭集落盘 + block 自修通道**。harmony-space 2026-10-17 实证事故链：dag.yaml 用短形态 `brief: tasks/M1-X.md`，auto-chain 按仓根解析未命中 → 兜底分支 `rm -f active.ptr` 自毁 + exit 0 静默（transcript #47 删指针同秒实锤）→ 此后 18 次 Stop 全部静默放行，QA 全绿任务永久停摆。四组件根治：① `lib.sh:resolve_task_file` 三级解析（绝对路径原样 → `$PROJECT_ROOT/.autopilot/project/<brief>` → `$PROJECT_ROOT/<brief>`，空 brief 回退 `tasks/<id>.md` 兼容不变），治短形态解析缺口；② Case 0.5/Case 1 brief 未命中改 block 自修 JSON（报实值 + 修复指引 + 绑定该分支实际驱动变量的有效逃生口），不再 rm 指针 + 误发完成通知；③ init_paths 三态合一指针自愈（ptr 缺失/0 字节/悬空 → 扫同拓扑基目录 active:true ∧ phase≠done 候选，mtime 择新收养，stderr/systemMessage 双通道可见化，worktree 不跨界）+ 全库 9 处 rm 指针点逐一盘点、7 处合法释放点 rm 前 `set_field "active" "false"` 落盘（防 cancel 被自愈静默撤销、防 §7 max_iterations 安全阀被「收养→秒杀」循环架空）；④ brief-auto-approve AC-P3 夹具补 v3.68/v3.69 分级三字段（e2e_status/leftover_critical/unexecuted_core_paths，主基线即红修复，断言不动）。测试：新增红队 real-process 套件（node --test，16 场景 20 用例，spawnSync 真跑 stop-hook/setup）+ 契约层验收套件，红队 real-process 20/20 绿。

> **v3.77.1**：**hooks.json 路径引号修复**——Stop / SessionStart 两处 `${CLAUDE_PLUGIN_ROOT}` 未加引号，`claude plugin validate --strict` 判 warning（展开路径含空格会词分裂）。对齐 WorktreeCreate/Remove 既有写法补双引号，零行为变化（当前路径无空格）。为 Anthropic 官方 Directory 提交做 strict 预检清障。

> **v3.77.0**：**auto-chain 信心门删 `retry_count=0`——拦截基于证据不基于计数**。治项目模式低价值停等（harmony-space 实证 t1-logger-core 走过一次 auto-fix（retry_count=1）后 QA 全绿完成，信心门第 2 条不满足 → 不自动连跑，控制权停等用户 42 分钟）。根因：信心门三条件里 #1（QA 全 ✅）/#3（handoff 无偏差）是任务结果直接证据，#2 是代理计数——「红队抓到一次且修复复验全绿」是 QA 网正常工作的证据而非低信心证据；且「超过重试还没修复」的拦截已在上游更优位置存在（auto-fix 用尽 `max_retries` → `gate: "review-accept"` 停等发生在 merge 前、带遗留合入会被条件 1 的 ❌ 拦在 merge 时），retry_count 无独立信息量；auto_approve=true 已信任「QA 全绿 → 自动 merge」，同一全绿在任务边界却不敢拉起下一任务，边界无新信息、双标。修法（纯文案零新机制）：信心门收敛为两条件（QA 全 ✅ + handoff 偏差说明为空），SKILL.md:449 / auto-chain-guide.md 条件表（+表下加一行「为什么不拦计数」防未来回填）/ merge-phase.md 简要流程三处单行/单行替换；铁律例外钩子（auto-fix 中改过红队测试的任务仍拦）记录在案暂不加（YAGNI，未真实发生过）。误差不复合依据：每任务独立红队网（下游用例实际压上游交付面）+ 每边界重新全绿才续链 + tamper 守卫。三处行数：SKILL.md 476 持平、merge-phase.md 93 持平、auto-chain-guide.md 50→51 净 +1（表删 1 行、表下加 1 行「为什么不拦计数」依据）。

> **v3.76.0**：**brainstorm 消费知识库——补齐 Q&A 环节的历史知识盲区**。此前知识库消费只发生在主 skill（步骤 0 加载 + design 接力后 context.md `## 相关历史知识`），brainstorm 本体 0 处 knowledge 引用——知识库已定事项（历史决策/最佳实践）仍可能被白纸式重复提问，间接继承的会话上下文没有任何指令让它被利用。修法（纯文案零新机制，对齐主 skill Consumption Rules）：autopilot-brainstorm Checklist 步骤 1 追加扫描 `.autopilot/knowledge/`，两跳发现（有 `index.md` → tags 匹配按需加载 + `ls inbox/` 读未收编条目；无 → 全量加载 `decisions.md` + `patterns.md`；<=15s 最多 3 文件、无匹配跳过不阻断、会话已加载条目不重复 Read）；消费三分支——已定事项直接作为方案前提不再问用户、冲突/可能过期条目显式向用户确认（「知识库记录 X，本次沿用还是改变？」）、命中条目写入 brainstorm.md「探索的目的与约束」（模板同步扩展 + 无命中写 N/A）。worktree 读路径零特殊处理（守卫只拦写不拦读，inbox 为真实目录）；时效性核对不上移（brainstorm 引用均经用户确认，design 阶段仍执行 Staleness Awareness）。附带根治上一版（收件箱机制）遗留基线红：其 doctor/SKILL.md 净增 2 行被两道独立守卫同时抓获（skill-shrinkage 1.P2 `deleted < added` + worktree-repair N5 `净增 > 0`，design-step4 级联）——Wave 1 收集命令等语义压缩（find+ls 两行并一行 / 双注释行合并）净 -2 行（578→576，低于收件箱机制前 576 基线），inbox 积压信号与全部收集项零损失。

> **v3.75.0**：**知识库 inbox 收件箱零冲突机制**——治并行会话/worktree merge 阶段向聚合文件（`decisions.md`/`patterns.md`/`index.md`）同一锚点追加必然冲突（harmony-space 实测 471 次 merge 中 17 次显式处理 knowledge 冲突）。三协议分层：① 写侧——任意会话 merge 提取只写 `knowledge/inbox/YYYY-MM-DD-<slug>.md` 独立新文件（一任务一文件、slug ∈ `[a-z0-9-]` ≤40、同名 `-2` 递增、禁直写聚合层、写侧不做 Integration），冲突按构造消失；② 收编侧——仅主检出（`.git` 为目录）merge 顺带执行 Integration over Append 语义合并进聚合层 + 重建 `index.md` 收编基（≤100 行）+ 删已收编文件，worktree 永不收编；③ 消费侧——两跳发现（index 收编基 + `ls inbox/`），inbox 为正式知识态非待处理队列，收编永不发生系统仍正确——把「靠人记的收编」移出正确性关键路径，降级为聚合优化（残余冲突 union 处置，豁免依据援引知识库 [2026-06-02]）。配套：doctor Wave 1 增 inbox 积压计数（>10 提醒收编）、plan-reviewer 维度 9 两跳适配、decisions 条目禁手工全局序号（防并行收编撞号）、主 SKILL.md 净持平 476 行、零脚本改动。验收 28 谓词：新建 `knowledge-inbox.acceptance.test.sh`（含双分支真跑 git merge 零冲突）+ `knowledge-inbox-protocol-lock.acceptance.test.sh`（T1-T10 协议文案锁）+ `knowledge-inbox-smoke.acceptance.test.mjs`（顺带修 `NODE_TEST_CONTEXT` 嵌套执行泄漏假绿——spawnSync 净化 env + `# pass>0 ∧ # fail=0` 汇总语义断言）+ knowledge-upgrade 套件 +153 行并入 `npm test`。

> **v3.74.2**：**brainstorm worktree 会话写入被守卫拦截根治——task_dir 落点补齐 worktree 分支**。治生产必现（harmony-space 9 个 worktree session 全中，如 `launch` 的 `20260927-start-window-icon`）：隔离会话中独立 `/autopilot:autopilot-brainstorm` 落盘 brainstorm.md 被 harness 拒绝（"isolated in the worktree"）。根因两层：① worktree 的 `.autopilot/runtime/requirements` 是指向主仓的共享 symlink（worktree.mjs `SHARED_AUTOPILOT_ITEMS`），harness 对隔离会话的 Write/Edit **会解析 symlink**，真实路径落主仓即判 "shared-checkout path" 拦截；② `autopilot-brainstorm SKILL.md` 独立调用兜底无条件写 `项目根/runtime/requirements/<slug>`——是唯一没跟上 v3.35 worktree 架构（lib.sh `init_paths` / 主 SKILL.md:10：worktree 实例落 `sessions/<name>/requirements/` 本地真实目录）的路径文案。次生问题：模型被拦后用 Bash heredoc 直写主仓绝对路径绕守卫（碰巧成功但每轮浪费 2-3 次重试，且同款 `mkdir -p` 在其他 session 被「命令复杂无法验证」守卫二次拦截，绕行不可靠）。修法（纯文案零新机制）：brainstorm 兜底先判 worktree（`[[ -f .git ]]`）→ 落 `sessions/<名>/requirements/<slug>` + 严禁写共享 symlink 路径；主 SKILL.md:57 与 design-modes.md §3 的 brainstorm 复用扫描从固定 glob `.autopilot/runtime/requirements/*/brainstorm.md` 改为 `$TASK_DIR` 同级扫描（worktree 自动落本地 requirements，防接力时扫不到本地产物）；brainstorm-reuse-handoff SC5.P1 双重 grep 锚点不动全绿。⑥ `plugin.json`/`marketplace.json` 的 description 瘦身——历史变更说明曾逐版以括号追加（accumulated v3.38→v3.74 约 10KB，marketplace 条目还与 plugin.json 条目不同步），恢复为纯能力简介（245 字），版本演进史归位 README + git log。

> **v3.74.1**：**验收套件修复 + `setup.sh` 告警路径崩溃根治**。① `scripts/setup.sh` 的「未知的审批门」告警在 `set -uo pipefail` 下**直接崩**而不是打印未知 gate 值——`$GATE（` 后紧跟全角括号，bash 把多字节字符的字节并进变量名，解析成 `GATE\xef` 未定义。同一陷阱全仓扫出 **36 处**（11 文件，含 9 个验收套件），全部加花括号（逐行配对核验：仅花括号插入、零语义变化）。② **落机械守卫** `tests/bash-var-multibyte-boundary.acceptance.test.mjs` 并入 `npm test`：扫全仓 `*.sh` 非注释行的 `$VAR`+非 ASCII 形态（排除转义美元），违规即 CI 红——该陷阱知识库 [2026-05-30] 已入库、[2026-09-09] 复现过一次，本次再复现，**同一陷阱三次复发证明约定层防不住**，故改机械执法。它的危害不是崩一下：崩在 `fail` 消息里时会把真正的失败原因吃掉（`knowledge-context-fanout` scene 5.P4 断言真失败时，只留一句 unbound variable，排查方向被带偏）。③ `design-step4-mech-invariants` 场景7 取证改**钉死到「design 步骤 4 自治」那次改动的区间**——原「最近触碰该路径的 commit」fallback 会被后续提交 latch 到新 commit 使 C5 白名单恒红（TaskStop 修复提交之后即如此），并删去随之成为死代码的 `resolve_dir_spec`。④ `has-pending-subagents` C7/C8 改用 jq shim 强制走 fail-safe 路径——pending 检测改为 `fromjson?` 容错直读后，「全文件垃圾」不再令 jq **失败**，原夹具根本到不了 fail-safe 分支。⑤ `knowledge-context-fanout` 场景 5 版本断言改从 `plugin.json` 动态读取（回归 [2026-05-09] 已根治的硬编码版本号盲区）。验收套件 **run-all 53/53**、`npm test` **95/95**

> **v3.74.0**：**design 步骤 3 Plan 审查轮次上限 2 → 5，并把停点语义写死**。治复杂任务「最后一批修复未经复核」缺口：实测 146 份 requirement `state.md`，6 份撞 2 轮上限，撞限那一刻的修复直接进 implement；raven-cli `20260920-开始实现` 手动突破到 6 轮，BLOCKER 收敛曲线 **6 → 1 → 1 → 0**（第 4 轮归零），而第 3 轮那条 BLOCKER 是 reviewer 自认**前两轮共同漏检**——说明第 2 轮不是收敛点而是「复核上一轮修复」的位置，而修复本身会引入新缺陷（raven/20260916 的 R2 又出 3 条新 BLOCKER、raven/20260920-彻底根治 1 → 3）。同时把停点从「轮数」改成「BLOCKER」：**任一轮 0 BLOCKER 即 PASS 放行，不得自行加轮去消除重要问题（80-89）**——实测第 5 轮的修复会制造新的重要问题，追它是不收敛目标。**成本是条件性的**：只有 R2 仍 FAIL 的复杂任务才会继续跑，多数在 R2 就收敛的典型任务行为不变。SKILL.md 单行原地替换净 0 行（476 保持）、design-modes.md §3 同步；3 处既有测试锚点随之上调（tier1-deoverfitting P8 + 2 个 legacy `.mjs`），P8 新增「不得自行加轮」停点语义守护

> **v3.73.1**：**stop hook 静默卡死根治——TaskStop 终止信号并入 pending 判定**。治 raven-cli 生产实证（`20260924-走-autopilot-实现这个方` 任务停在 `implement` iteration 1）：每轮 Stop 都被判「有后台任务在跑」而静默放行（只发一句 `⏳ 正在等待后台 sub-agent / 后台命令完成`），autopilot 循环整条死，换会话也不自愈。根因：`has_pending_subagents` 路径 B/C 的终止集原先只认 queue-operation 的 `<task-id>` 完成通知，而 **TaskStop 成功停掉的任务不发该通知**（harness 只回一条 tool_result `Successfully stopped task: <id>`，`stop-hook.sh` 的 `TaskStop` 调用全库 1017 次）⇒ 该 id 在启动集里永久悬挂、假阳性固化（CC 2.1.270 全库实测：显式停掉的 137 个任务只有 17 个收到过通知；近 21 天 31/55 个 session 已中招）。修法：终止集 = 完成通知 ∪ TaskStop 成功停止，jq 精确路径与 jq 失败时的 grep fail-safe 文本路径同源；fail-safe 计数对账只扣「停止 id ∩ 异步启动 id」（防过度抵消把 fail-safe 从「宁判 pending」推向漏判）。边界：只认成功字面量，失败文案「Task not found」（文案内无 id）不闭合，保守朝 pending。回归：新增 `taskstop-terminal-signal.acceptance.test.mjs` 13 测（含 jq shim 强制走 fail-safe 路径 4 条）并纳入 `npm test`；变异检验同一套测试跑未修复版 8 失败 / 修复后全绿；`npm test` 93 测全绿，shellcheck 无告警。

> **v3.73.0**：**Agent 输入路径化传递——把编排器从「复写员」解放为「调度员」**。六处 Agent 启动（blue/red/qa-reviewer/plan-reviewer/scenario-generator/commit-agent）从「模板全文 + 设计文档 + 完整 diff 逐字内联进 prompt」改为 prompt 短桩 + 磁盘路径传递（state.md 节指针 / `$TASK_DIR/context.md` / CLAUDE.md 路径），子代理自行 Read；红队信息隔离升级为节级白名单（state.md 仅 `## 目标`/`## 设计文档`/`## 验收场景` 三节，禁读 `## 实现计划` 与蓝队区域）；commit Agent 的 diff 改为自取（编排器不再预收集完整 diff 生成进 prompt）。配套：design 步骤 1 探针写入 context.md 的 `## 测试命令`/`## 构建命令` 强制为实测 exit=0 的完整可执行命令行（含环境加载前缀），下游蓝队/QA 免重复环境探测（coder lane 实证单轮蓝队 6 次 env.sh 探测浪费）。SKILL.md 净持平 476 行（headless 行号锚 :348/:362 保全），四文件（SKILL/blue/red/implement-phase）净减 7 行；acceptance 53 测 50 绿（3 失败为既有基线，与本次无关）。

> **v3.72.0**：**design 步骤 4 从「闭合 guardrail 必问」改为 AI-First 自治**——默认完成风险评估后同轮 `auto_approve: true` + `phase: "implement"` 并在 `## 变更日志` 留痕一行 `[design-auto] <风险点与依据> → 放行`，仅结论级例外（① 存在不可逆且无证据门禁可兜底的动作 ② 含必须由用户裁决的取舍）才 AskUserQuestion（`headless: true` 时例外不征询——自答假设 + `[headless]` 留痕）；用户「先看方案 / 先给我审」反向通道保留；原五类风险清单与「闭合 guardrail（命任一即必须问）」彻底删除，判据与正反例下沉 `references/design-modes.md §5`；QA→merge 证据门禁（stop-hook §5.5 四∧）零改动，安全网不变；SKILL.md 478→476 净减 2 行。

> **v3.71.0**：**机制级 headless 档位**——`--headless` flag（setup.sh）+ frontmatter `headless` 字段（写入者=setup.sh 唯一、幂等、正交于 fast/standard 可组合；headless 时 session_id 写空，由 stop-hook Guard 1 首轮认领真实 runtime session），复杂度分流 / brainstorm 委托 / guardrail 必问 / :53 环节失败回退 / U1-U4 升级 / qa 收口问六个交互点全部确定性化且必落 `[headless]` 变更日志留痕（行为矩阵 SSOT：references/headless-protocol.md）；stop-hook Guard 2 加宿主 CLAUDE_CODE_SESSION_ID 泄漏告警（signature 不命中零输出，行为仍放行，交互模式零变化）。
> **v3.71.0 flag 解析修正**：首个目标文本 token 出现后其余 argv 全部归入目标描述——显式 flag 仅在目标描述之前生效（shell 惯例），根治目标 prose 中的 `--fast`/`--standard`/`--headless` 字面量被误识别为档位 flag（live specimen 误报）。

> **v3.70.0**：**真实验收执行面闭环——验证边界 = 执行面闭集非谓词集**（治 v3.68 dogfood 实证 tunnel 链路纯文档锚点交付却 verified+0 自动 merge）。① 生成层：scenario-generator + real-process 强制规则（目标含 CLI/API/服务/部署/外部系统语义交付物 → 至少 1 条 real-process 谓词真跑留 artifact，禁全 Config 锚点，纯文档说明类才豁免）② 收口层：qa-report-template 决策卡「端到端真实验证结论」升级执行面清单（`- 链路 ｜ 已执行/未执行 ｜ 证据/原因` 三段固定格式，枚举源=设计文档声明交付物+新增文件清单非 diff，默认全核心链路入清单+非核心降级行内留理由，纯文档任务「无可执行链路」单行豁免）+ frontmatter 第三字段 `unexecuted_core_paths`（与 leftover_critical 完全同构：非负整数十进制串、同轮写入；verified 硬判据=清单存在未执行核心链路时最多 partial）③ 消费层：stop-hook §5.5 分级四∧（verified ∧ leftover=0 ∧ unexecuted=0）/ §5.7b 三字段 fail-safe 校验（缺失/越界 block 回 qa 补判不耗 retry）+ qa-reviewer 执行面一致性反查（清单漏列设计声明链路 Important；三方矛盾升 Critical）+ 充分性反查风险面增「文档型交付物声明的可执行工作流」④ tunnel 首次交付冒烟制度化（deploy → drops results → rm 三步真跑 + artifact 证据一行链留痕，服务不可用走降级不阻塞）⑤ 红队 execution-surface.acceptance.test.sh 新建 74 断言（16 场景含 tunnel 真跑）+ tiered-approve/auto-approve-gate-bypass 语义化适配。
> **v3.68.0**：**分级自动 approve——QA 收口写机器可读分级字段 + stop-hook 机械分级 + 验收决策卡（消费视角收口）**。① 分级字段：QA 结果判定轮与验收决策卡同轮写 state.md frontmatter `e2e_status`（verified/partial/unverified）/ `leftover_critical`（非负整数，用户可感知/影响核心链路条数），决策卡持久化 `$TASK_DIR/acceptance-card.md`（一句话消费视角 + 端到端真实验证结论 + 遗留统一叫法 + 风险 + 证据一行链 `命令｜结果｜exit=码`，空区块写字面「无」，规范下沉 qa-report-template.md）② stop-hook §5.5 分级短路：达标（auto_approve ∧ verified ∧ 0）→ 自动清 gate 进 merge；字段有效但未达标 → **保持 gate** 落 §6 放行交回用户 + systemMessage「分级未达标」（[2026-05-31] 不 block 依据）；字段缺失/非法 → §5.5 静默跳过自动推进、由 §5.7b block 独揽 systemMessage——单 JSON 铁律双段分工（stop-hook:1124 先例）③ stop-hook §5.7b（§5.7 后，仅 auto_approve=true，向后兼容）：缺失/越界 → 清 gate + block 回 qa 补判，不耗 retry_count（tier5_status §5.6 先例，fail-safe 宁卡不放）④ qa-reviewer Section C 加「e2e_status 一致性反查」防虚标 verified（不一致列 Important）⑤ SKILL.md 收口点名问（auto_approve=false 且分级未达标：AskUserQuestion 点名具体未实证链路/遗留，选项补验证后合入/带遗留合入/回炉修复）+ 完成报告顶部复用决策卡结构（completion-report-template.md 重写 6 区块→决策卡 4 区块）；按需 tunnel 详审交互页（references/tunnel-review-guide.md 新建，radio 三选项 + 降级 AskUserQuestion）⑥ 红队 tiered-approve.acceptance.test.sh 81 断言（新建）+ auto-approve-gate-bypass 语义化适配；dogfood 自指实证：本任务收口写 verified+0 → §5.5 真实裁决自动进 merge；SKILL.md 净持平 478。
> **v3.69.0**：**知识库消费扇出——design 步骤 1 探针结论写入 context.md 扩为固定五节（新增 `## 相关历史知识`：步骤 0 加载到的相关条目一句话摘要 ≤3 条，无则 N/A），红队 prompt 增读侧义务（`## 相关历史知识` 非 `N/A` 时用例设计必须显式避开所列历史模式），蓝队 prompt 节列表同步五节；三个 skill md 均单行内替换净 0 行**。

> **v3.67.0**：**红队铁律仲裁点迁移——三情形例外修改从「须 AskUserQuestion 确认」升级为双层决策树（证据链闭合 AI 自决，证据不足才升级问用户），防放水三件套兜底**。① 双层决策树：证据链闭合（E1~E3：契约逐字锚点 + 设计文档/知识库佐证 + 失败输出定向证据）→ AI 自决改测试 + `lock_acceptance_tests` 重锁 + `## 变更日志` 留痕，不打断用户；证据链不闭合（U1~U4：契约歧义 / 谓词 SSOT 冲突 / 根因不明 / 覆盖语义变化）→ `AskUserQuestion` 升级；SKILL.md 两行改写净 0 行 ② 防放水三件套：`contract-protocol.md` 核心规则 5→6 条新增第 6 条「契约逐字一致」（红队写测试与 AI 自决改测试共用同一锚点）+ lib.sh `acceptance_trace_missing`（已锁测试文件相对 index 有 diff ∧ `## 变更日志` 无 `[auto-fix] AI 自决改红队测试`（行内同现「证据」）留痕 → rc=2；index 基线天然豁免首次合流，HEAD 基线对新 add 文件恒非空会误伤）+ stop-hook 留痕守卫 留痕 backstop（与 tamper 守卫 同构双信号：rc==2 ∥ stdout 含 TRACE-MISSING → block 不耗 retry_count；tamper 守卫 sha 守卫在重锁后即放行，本守卫把「改测试必须留痕」升为确定性执法，治静默重锁无痕放水）+ qa-reviewer QA 报告「红队测试修改清单」转记审计区块 ③ auto-fix-phase.md §6 重写（红队 38 断言含 C6b 真跑双向 + claude -p 四情境验证）；package.json `lint` 加 `--severity=warning` 对齐 CI 口径治本地信号失效；既有 `skill-shrinkage-invariants` 语义化适配。

> **v3.65.0**：**机制性能与卫生——stop-hook 每次 stop 的固定浪费清零 + 产物 TTL 清理 + runtime 体积客观信号**。① lib.sh `load_state` 批量化：一次遍历吐 frontmatter 全字段 `KEY=value`（值 printf %q 转义——eval 后字面保存不执行不 word-split，直接消除注入面；与 get_field 逐字段对抗平价：多空格吞并 / 尾随空格 quirk / mode 锚定不误匹配 plan_mode / 重复键取第一 / 首对 `---` 之外正文含伪块零产出；文件缺失空输出 rc=0），stop-hook 43 处 get_field/get_enum_field 直调清零改读小写键原样变量（下游大写引用不改名只改赋值来源；枚举归一复用既有 normalize_enum_value 不重造；函数内 local-shadow 合并声明）+ 状态切换 3 点位（create_brief_state_file ×2 / create_project_qa_state_file）+ 同 run 读回链 2 点位（§5.5 转换后 / detect_smoke_eligible 调用后）重新 eval load_state（C9 五点位，重读时机与改前 get_field 调用点一一对应，防 stale-variable 回归）——一个任务生命周期 15~40 次 stop 曾 ≈3000+ 次冗余全文扫描归零 ② lib.sh `cleanup_artifacts_ttl [dir] [days]`：/tmp/autopilot-artifacts（238MB 跨项目混放实证）>7 天文件删除 + 空子目录 rmdir，目录缺失 rc0 幂等、目录外零触碰，setup.sh SessionStart 接线（`2>/dev/null || true` 容错不阻断）③ lib.sh `detect_runtime_size [dir]`：du -sk KB 整数首行 + >500MB 附 `RUNTIME-SIZE-WARN` 信号行，doctor SKILL.md Wave 1 接线 + 报告矩阵行（体积检测下沉 lib.sh SSOT，语义清理建议留 AI，对齐 Dim 13/14 哲学）——`SKILL.md` 478 零改、doctor `SKILL.md` 577→576 净减 1；既有 acceptance 测试语义化适配 2 处（tier5-deterministic-sink C7.1 锚点扩展 / skill-shrinkage-invariants 1.P2 autopilot 分支补 commit-aware 跳过）。

> **v3.64.0**：**QA 回炉治理——auto-fix 从「逐项修→逐项跑检查」改批量两段式，蓝队自检证据复用免同命令重跑**。① auto-fix 批量修复纪律：SKILL.md §3 + auto-fix-phase.md §3 重构为两段式——阶段一全部失败项逐项完成观察/假设/验证（不改代码）+ 共同上游根因分析（看似独立的失败优先找共同上游脆弱点），阶段二统一修复（互不依赖并行 Edit）→ `git add` → **一轮**跑齐所有失败项对应检查命令（同一命令只跑一次）输出作证据；四阶段方法论保留、逐项跑检查的旧表述全仓清零，SKILL.md §3 压缩为骨架 + 指针（progressive disclosure）② 蓝队自检证据复用：blue-team-prompt.md 规则8 + 返回格式要求自检结果以机器可读清单输出 `- <命令> ｜ exit=<码> ｜ <一句话范围>`（C3 契约）→ 编排器合流时调 lib.sh `tree_sig`（sha256 复用 lock_acceptance_tests 跨平台双探测；输入 = `git diff HEAD` ∪ `ls-files -o -m` 非测试文件，测试路径后缀/目录排除，untracked 盲区闭合）写 state.md `## 蓝队自检` 区域（**首行 `tree_sig: <64-hex>`**，随后清单条目）→ QA Tier 1 三条件「同语义命令 + exit=0 + tree_sig 匹配」缺一重跑，沿用在 QA 报告标注「沿用蓝队自检」，区域缺失照常执行（向后兼容）；auto-fix 触及任何测试文件 → 作废区域；`state-file-guide.md` 登记区域（83 行持平）+ `anti-rationalization.md` 加「沿用判定不得扩大化」反向条目——`SKILL.md` 491→478 净减 13、`auto-fix-phase.md` 94→91 净减 3。

> **v3.63.0**：**QA 重复执行合并——同一测试套件单轮 QA 只跑一次，契约三重验证并为一道**。① Tier 1 ∪ Tier 5 coverage 合并：检出 coverage 工具时 Tier 1 单元测试直接以 coverage 形态执行，Tier 5 复用产物（`freshness_check` FRESH 不二次执行，src_dir 口径防 state.md 致恒 STALE；无工具项目行为逐字节不变）② 契约校验并入 qa-reviewer Section D：删 implement 后 contract-checker 串行点（SKILL.md 步骤 2.5 整节 + contract-checker-prompt.md），mismatch 含 severity=high/medium/low、high 计 Critical 复用谓词闸门，smoke 行保留 Section D（质量闸门不动）③ context.md 探针产物化：design 步骤 1 把技术栈/测试框架/测试命令/构建命令写 `$TASK_DIR/context.md`，蓝/红/qa-reviewer prompt 改为 Read 该文件免各自重复扫描——`SKILL.md` 501→491 净减 10、`lib.sh` 零改、`stop-hook.sh` 仅 fast prompt 文案一处；`design-modes.md`/`state-file-guide.md`/`contract-protocol.md`（写作规约保留）/`setup.sh`/`plugin.json`/`marketplace.json` 引用清扫 11 处；`tests/contract-protocol/` 语义化适配（structural 重指向 Section D、functional-meta 随被测对象删除）。

> **v3.61.0**：**brainstorm 衔接 A' 方案——design Standard 模式委托前编排器语义扫描复用独立 brainstorm 产物**。治「先独立 `/autopilot:autopilot-brainstorm` 再 `/autopilot`」三断点（slug 双轨：brainstorm AI 手挑 vs setup.sh 机械算 → task_dir 分裂 / active.ptr 不衔接：brainstorm 纯 AI skill 不写指针 + setup.sh 无条件新建覆盖 / design 无条件重跑：SKILL.md 硬编码委托无复用检测）——SKILL.md Standard 段整段重组融入「先查复用」+ 删 plan_mode 弃用句 512→510 净减 2、`design-modes.md §3` 补详细步骤（progressive disclosure）；`setup.sh`/`lib.sh`/`stop-hook.sh`/`autopilot-brainstorm SKILL.md` 零改（语义判断留编排器、机械活不下沉 bash，对齐 [2026-07-08] 智力活留 skill）；红队 `brainstorm-reuse-handoff.acceptance.test.sh` 9 断言锁 A' 契约（净非增/行数≤510/Standard 段先查复用/Skill 字面保留/§3 详细步骤/零改边界/hunk⊂Standard 段/双重 grep）。

> **v3.60.0**：**前置知识沉淀到 commit 前，普通模式一次提交**。merge 阶段顺序重排：知识提取 → Handoff → commit Agent（`git add -A` 自动包含知识库 + handoff + dag.yaml，治三步分裂多次 commit）——`knowledge-engineering.md` 删 Worktree-Aware 四段 bash 改为 Commit Routing 兜底 + `merge-phase.md`/`phase-checklists.md`/`commit-agent-prompt.md` 同步 + 新增 `merge-knowledge-order.acceptance.test.sh` 7 条谓词锁契约 + 顺手修复 pre-existing 字面量 SKILL.md 核心铁律「成功需要证据」。

> **v3.59.0**：**doctor 新增 Dim 14「命脉链路 readiness 覆盖」维度**。治 doctor 对命脉级回归给 84/A 假绿的结构性盲区（dogfood little-bee 07-21 实证：全站媒体 404 命脉级回归穿透所有验证层）——`SKILL.md +21 行`（Dim 14 段：命脉穿透审计 High freedom 认知框架「识别命脉→假设回归→逐层追问验证能否上线前抓到」四档 na/pass/warn/fail + 权重 0.07 六维匀权 sum=1.00 + 报告矩阵 + 兼容性矩阵行 + `--fix` 表）+ `references/critical-path-readiness-principles.md`（CP-01 dev↔prod 异构 / CP-02 liveness≠readiness / CP-03 build 期固化，代表性盲区非穷举 + 修复方向非 scaffold 给方向不给模板）+ `scripts/critical-path-readiness.acceptance.test.sh` 红队 17 断言。`lib.sh` 零改纯 AI 语义（对齐 Dim 13 哲学：语义留 AI、不塞 prompt）。

> **v3.58.1**：**SKILL.md 减法减肥回归 best practice（autopilot 582→510 / doctor 664→570 净减 166，约束只减不增）**。B 回退 borderline 关键 step（auto-fix 含义×3 / Tier 3.5 不与 Tier 3 同轮 / 防合理化 Tier 1.5 H5）+ scene 5 双重 grep 长效守护防 [2026-05-25] cdad541 翻版（awk 段 + grep -F 字面）+ 修红队测试 bash bug（grep -c 双重 0 / 中文括号 / set -u）+ predicate-coverage SC1.P1 `added==0`→`deleted>=added` 净非增适配减法任务 + 治 pre-existing README v3.58.0 同步债。

> **v3.58.0**：**doctor 新增 Dim 13「AI 可观测性/调试友好度」9 维分层**。治 doctor 缺运行时可观测性度量（dogfood little-bee 实证：console only + 无 health/clean/diagnose 命令 + error 无 code 字段 + 命名空间混用）——`lib.sh +8 函数`（`detect_tech_stack` 函数化 Step 0 内联规则表 + `detect_ai_observability` 统一入口调度 6 客观子探测器 `_ai_struct_log`/`_ai_log_rotation`/`_ai_cli_diagnostic`/`_ai_health_json`/`_ai_cache_clean`/`_ai_debug_switch_detect`，三态 0/1/2 + stdout `AI-OBS-<DIM>-<STATE>:` 信号，纯 bash + `grep --exclude-dir` 排除 `.build/.next/dist` 产物目录）+ `SKILL.md` 净持平 664 行（Step 0 函数化减行 + Dim 13 Wave 1/2 接入 + 权重表 Dim 13=0.05 其余微调 sum=1.00 + 报告矩阵/兼容性行 + `--fix` 修复方案引用 reference）+ `references/ai-observability-principles.md` 9 维核心原则（6 客观 + 3 语义，非 scaffold，驱动 AI 自主调研本栈最佳实践）。

> **v3.57.0**：**谓词 channel/artifact 确定性三守卫**（dogfood iINA 实证 AI 自创 `[human-obs]` 豁免 6 个 GUI e2e + 一张截图复制 7 份冒充 artifact 骗过 §5.7 双重失效）——`lib.sh +3 函数`（`validate_predicate_channels` 拦非法 channel 枚举外值如 human-obs / `validate_predicate_coverage` 仅 `[visual-residue]` 须有 artifact 兼容 ACC-GUARD-30 det-machine 无 artifact 放行 / `validate_predicate_artifact_uniqueness` 路径不同但 MD5 相同判重）+ `compute_file_hash` 跨平台 md5sum/md5 -q + stop-hook §5.7 接 3 守卫（双信号 rc==2 ∥ stdout grep 信号串 → block 不耗 retry_count）+ scenario-generator-prompt GUI AX 反向条目 + red-team-prompt visual-residue 须产出二值清单 artifact；SKILL.md 零改动，执法全下沉 bash。

> **v3.50.0**：**Tier 5 量化门禁确定性下沉**。治 Tier 5 真实 session 三态失效（buddy 37MB 实证：沉默缺席/措辞偏离/smoke 自觉跳过）——全链路 5 环从 prompt 软约束下沉脚本硬信号。机制层三组件：① `lib.sh +3 函数`（`detect_quantitative_tools` 检 5 工具含独立 istanbul 治 I4 欠拟合 / `tier5_coverage_check` 解析 coverage-summary.json 按 changed_files **file 级过滤**产 uncovered_critical，passed 按 §8 反向否决口径 uncovered_critical 空→pass / `tier5_mutation_check` 解析 stryker mutation.json 比 60 阈值）；② `stop-hook §8.5.3`（qa 进入时**幂等**自动判：tier5_status 空时 qa_scope=smoke→skipped / 无工具→na + jq 注入 §7 规定文案 systemMessage；有工具留编排器跑）；③ `stop-hook §5.6`（gate=review-accept 时校验 tier5_status 合规，缺失/越界 → decision:block 清 gate 回 qa 补判，**非 auto-fix 不耗 retry_count** 治 B2 死锁）。新 state 字段 `tier5_status`（枚举 na/skipped/pass/fail）。SSOT 收敛：detect_quantitative_tools 唯一实现=lib.sh，doctor SKILL.md 改引用、qm §2 表加 istanbul 行治 B3 三源分裂。**SKILL.md 净减 2 行**（删 Tier 5 重复阈值段，引用并入 Wave 1 段首）+ qa-report-template.md 净减 8 行（na 文案由 stop-hook 注入，模板不再教 AI 编）。治沉默缺席不引入死锁/抖动（幂等前置治 B1 + 路径区分治 B2）。

> **v3.49.0**：删 worktree-repair 死代码 skill（bootstrap SessionStart 自动覆盖同命令 + disable-model-invocation 不在可用列表，[2026-06-18] 零价值删除）+ doctor:289 gitignore 检查 -F 单模式升级 -E 双模式覆盖 local-config.json（拓扑外 autopilot 产物纳入 Layer 3 防御，[2026-05-23] 拓扑即语义）+ doctor:230 指引改「重进 worktree 触发 SessionStart 自动 repair」消除悬空引用；skill md 净减 27 行、红队 grep 不变量。

> **v3.48.1**：**snapshot_re 覆盖补丁 + §8.5.2 端到端行为断言**。独立 claude -p 验证 v3.48.0 发现两处问题：① N1 snapshot_re 漏 Playwright 默认目录 `tests/<spec>.spec.ts-snapshots/`（自门控把漏检静默化为 n/a 假阴性）→ 加 `__screenshots__`/`cypress/snapshots`/`snapshots`/`[^/]*-snapshots/` 条目覆盖；② N2 §8.5.2 只有 grep 接线断言（可命中注释）→ 升级为构造 tainted worktree + state.md(phase=qa) 直接跑 stop-hook 断 `decision=="block"` 的端到端行为断言。红队 test 加路径 6（Playwright 真实默认目录，防 fixture 掩盖）。skill md 净增 0。

> **v3.48.0**：**快照 oracle 污染守卫——确定性硬信号检测快照 baseline 重录，逼 AI 提供独立 oracle**。治 a56a55fe 实证缺陷：AI 删除快照 baseline 重录后，用 14/14 快照断言冒充 T1.5 谓词全 PASS，但全程从未启动 app——重录后的快照断言对任何输入恒真，判别力归零。机制层双点落地（严格参照 §8.5.1 tamper 守卫同构）：① `lib.sh snapshot_oracle_regened`（git status --porcelain -uall 检测快照/baseline 改动或删除，三态 rc 0=clean / 2=tainted / 1=n/a；路径模式覆盖 `__snapshots__/*.snap`、`e2e/tests/visual-report/snapshots/`、`.baselines/`；-uall 必需，默认 -unormal 对未跟踪目录只显顶层目录名会漏文件级快照）；② `stop-hook §8.5.2`（implement→qa 转入时一次性检测，rc==2 或 stdout 含 ORACLE-REGHEN → decision:block 注入确定性 prompt「快照判别力失效，依赖快照 artifact 的 T1.5 谓词不得 PASS，需独立 oracle：真机截图 / 非快照断言 / freshness 类硬信号」）。自门控：非 git 仓库 rc=1 不触发。**SKILL.md 零改动**（确定性硬信号层兜底，skill 本就无快照相关散文可删；遵守"skill 只减不增"铁律）。

> **v3.45.0**：**删除 fast mode design 阶段编排器自审**——自审无独立性（写设计的同一个 agent 审自己的设计 = 橡皮图章），实测几乎不发现问题，纯浪费 token/时间。fast mode 改为写完设计文档直接进 implement（或 `html_review=true` 时走 HTML 评审）。保留 `plan-reviewer-prompt.md`（standard/auto-approve 的独立 Agent 仍用）+ QA smoke inline 代码自审（性质不同：审 diff 客观事实 vs 审自己的设计意图）。纯 prompt/markdown/shell 减法（net -12 行），新增红队验收测试 `fast-mode-self-review-removed`（8 断言双向有效）。触及 4 处：stop-hook fast_mode PROMPT 删自审指引、SKILL.md Fast Mode 子章节删自审描述、`design-modes.md` §4 删自审环节 + §5 整节删除（自审失败回退判定）、翻转 `skill-fast-mode-doc` 断言 7/10。

> **v3.43.1**：**stop-hook §7.6 加 `design_doc_written` 前置——根治 v3.43.0 §7.6 一刀切放行误停 brainstorm 接力点的回归**。v3.43.0 的 §7.6「standard design 无 pending 即放行」本意只堵**审批点**（防 §9 block 唤醒 AI 冲进 implement），却连 brainstorm 写完 brainstorm.md 后的**接力点**（设计文档仍空、本该自动接力写设计文档）也一并停住，逼用户手动「继续」。修复：放行条件追加 `design_doc_written "$STATE_FILE"`——awk 提取 `## 设计文档` 区域到下一个**已知 top section**（实现计划/红队验收测试/QA 报告/变更日志/用户反馈；非泛 `/^## /`，否则设计文档内部 `## Context`/`## 契约规约` 子标题会误截断成 0 字节），去空行后 >80 字节才视为已落盘。接力点（仅占位符 ~25 字节）→ 不命中 → fall through §9 自动唤醒接力；审批点（已落盘）→ 保持放行停住。**信号选择**：设计文档落盘对「审批用 AskUserQuestion 还是纯文本」「AskUserQuestion pending 时 Stop hook 是否触发」均不敏感，比检测未闭合 AskUserQuestion 鲁棒——后者前提（pending 触发 Stop hook）被官方 hooks 文档否定。零新增字段/gate，一函数 + 一条件前置；红队 `design-phase-hold` 加场景 8（接力点→block）与场景 1（审批点→放行）互为反例锁定边界，23/23 全过。

> **v3.43.0**：**fast_mode 判定时机搬迁——从「启动流程步骤 2」零代码上下文盲判（凭目标文本猜且偏 fast），移到「design 步骤 1」探针后定，与 single/project 共用同一次 1-2 个 Glob/Grep 探针**。不是"更晚定"而是"探针后定"：判定仍在 iteration 1 内，输入从目标文本升级为探针结果。对脆弱 SKILL 的安全保证：① 判据整段从步骤 2 搬迁+压缩到步骤 1（非新增规则清单），SKILL.md 行数 **净 0**；② stop-hook 只在迭代边界读 fast_mode，首次写入点搬迁仍在同一 iteration 1 内，迭代末状态一致 → `stop-hook.sh` 字节不变；③ fast_mode 判定无条件先行于 mode 分流，消除 single/brief 路径漏判；④ 9 个相关验收测试断言全在改动面外，回归全过；⑤ 新增红队验收测试 `fast-mode-decision-timing` 守护语义不被回退。

> **v3.42.1**：**`set_field` upsert 修复——根治 fast_mode→smoke 自动降级在生产中从未生效的潜伏 bug**。源于知识库 `[2026-05-30]` 记录的真实功能缺陷：`lib.sh` 的 `set_field` 用 awk 只替换 frontmatter 中**既有**键，键缺失时静默吞掉写入（no-op）；而 `setup.sh` 初始 frontmatter **不含 `qa_scope` 字段**，于是 stop-hook `detect_smoke_eligible` 调 `set_field "qa_scope" smoke` 在生产单任务模式下**从未落盘**——fast_mode 任务本该跳过 Wave 2 qa-reviewer 的 smoke 降级实际从未发生。测试测不出是因为所有 mock state 都预置了 `qa_scope` 行（既有键替换路径），掩盖了缺键路径。修复：`set_field` 改 **upsert**——键缺失时在闭合 `---` 前追加（既有键替换 + 重复键自愈语义不变），一个原语修复消除整类"未来新字段同样静默丢失"的 footgun，零新增字段/状态。回归防御：`detect-smoke-eligible` 新增**生产口径路径 I**（frontmatter 照搬 setup.sh 模板、不含 qa_scope，含前置防御断言禁止预置该字段），红→绿验证旧版必失败、修复版通过。全套件 22/22。

> **v3.42.0**：**QA 假阳性确定性硬信号——用客观脚本锚定"真实可用"，不再加 prompt 自检规则**。源于对 19 个真实 session 的执行审计：头号缺陷是"QA 全绿但真机不可用"（声称 rebuild 实际跑旧产物 / 契约 13/13 PASS 但目标没达成 / SSE 进度恒 0 仍判 6/6 通过）。该假阳性历史被"修"过 8 轮、其中 6+ 轮是 prompt 加规则全部复发（知识库自承"AI 自检已被证伪 6+ 轮"）。本版换路：**确定性硬信号**而非主观自查（业界共识：coverage 达标 ≠ 绿灯，Inozemtseva ICSE 2014；Tier 5 此前是"假硬门"——无脚本、项目没装 Stryker/c8 就静默 na 放行退回被证伪的 AI 自检）。四个信号，**全骑既有谓词体系、零新增 Tier/gate/术语**：① **产物新鲜度**（`lib.sh freshness_check`，源码 mtime > 产物 → `STALE` 不放行，兼顾编译型 binary/bundle 与解释型 dist/，跨平台 `find -newer`+`ls -t` 不用 `stat`）骑 scenario-generator 谓词 + Tier 1.5 求值，填"声称 rebuild 实际没 rebuild"的零覆盖洞；② **测试篡改 git/sha 守卫**（`lock_acceptance_tests`/`acceptance_tests_tampered`，把"绝不改红队测试"散文铁律变成 stop-hook §8.5 硬 backstop——`[2026-05-07]` AI 自觉不可靠必须 hook 兜底，不让作弊者自查）；③ **Tier 5 无工具 na 可见化**（连接 `[2026-05-31]` 静默放行反模式：na 报告显式标"测试有效性维度未验证"，非绿灯）；④ **coverage 只反向否决**（达标不作通过信号，仅未覆盖改动行作否决）。空壳/恒真断言**不另建正则 AST 扫描器**（违反"语义判断走 AI"），折叠进 mutation 可见化。`/tmp` dry-run 10/10 先验证两原语再实现；附 `tests/acceptance/{freshness-check,acceptance-tamper-guard}.acceptance.test.sh`。**本版即用 autopilot 自身闭环开发（dogfood）**。

> **v3.41.0**：**状态字段健壮性——机制层根治 AI 易错状态值**。源于对 19 个真实 session 的执行审计：merge 收尾时 AI 反复把 `knowledge_extracted` 写成非法 token（`yes`/`done`/中文摘要，合法仅 `true`/`skipped`），旧 stop-hook 一律回滚到 merge **重跑全部知识提取**——即便活早已做完、只是 token 写错（*tautological-key 陷阱*：断言"token 对不对"而非"活有没有做"），白烧 iteration、曾酿近似死循环。修复落在**机制层、不改 SKILL**（合法值早写在 state-file-guide + 回滚提示里，AI 照样写错——再加指令治不了"AI 忽略已有指令"，让机制吸收错误才对）：① `knowledge_extracted` 守卫**三态化**——合法值放行 done / **空值**（这一步根本没做）才回滚 merge（真守卫保留）/ **非空乱值**自动归一为 `true`、不回滚、stderr 告知（`true`/`skipped` 下游等价，误放行低危；回滚烧 iteration 才高危）；② 顺带根治同类易错字段——`lib.sh` `get_field`(`grep -m1`)/`set_field`(awk 写时去重) **抗 frontmatter 重复键**（AI Edit 失误产生的 `gate: ""` 两行等会让多行值打断枚举比较）、`fast_mode`/`auto_approve` 改 `get_enum_field` **容错读**（`"True"` 不再误判 false）。附 `tests/acceptance/knowledge-extracted-normalize.acceptance.test.sh`（4 断言：三态 + 重复键健壮性）。

> **v3.40.4**：根治 stop-hook §7.5 后台 sub-agent silent-wait 的**活性缺陷**（与 v3.40.3 §7.6 同族、方向相反）。根因：merge 近似死循环（v3.40.2）催生的「检测到 pending sub-agent 就静默等待」用裸 `exit 0` + 仅 stderr 实现，三条致命属性——① `exit 0` 在 §8 iteration 递增**之前** → iteration 冻结使 §7 `max_iterations` backstop 永不触发；② 只 `echo >&2`（Stop hook 的 stderr 用户看不到）→ 零用户信号；③ 若 `has_pending_subagents` 出现假阳性（sub-agent 崩溃未写完成标记 / Claude Code transcript schema 漂移，v3.26.0 注释已记载发生过）→ autopilot **永久静默卡死**，唯一出路 `/autopilot cancel` 但用户无从得知。修复：把 v3.40.3 §7.6 已验证的 **systemMessage 放行模式**延伸到 §7.5——silent-wait 不再裸 exit，改输出 `{"systemMessage":...}`（不带 `decision:block`，不重新唤醒 AI、不破坏 Claude Code 经 tool_result 的自然恢复），文案告知"正在等待后台 sub-agent + 若超过 ~10 分钟仍无进展用 /autopilot cancel 恢复"。**零新增状态字段，单点纯追加，可独立回滚**。深度审计（对抗验证 + 盲扫双 agent 交叉核对）确认：自动推进越过人类检查点这一族（上次 bug 的正面）已被 §7.6/§6 结构性闭合，本族（无声卡死）即此一处。附 `tests/acceptance/silent-wait-visibility.acceptance.test.sh`（9 断言：P1-P5 + 自救提示 + 全阶段泛化，含反 tautological mutation 自检）。

> **v3.40.0**：合入 **Tier 1 AI-First 反过拟合减法**——此前以 v3.37.1 在独立工作树完成、未随 v3.38/v3.39 进 main，本版补合并升版。删除 prompt/references 中「用刚性数字/正则替 AI 做语义判断」的过拟合规则，改为 AI 自适应：plan-reviewer 去伪精度置信度分数线（≥91/80-90/<80 + 子任务 ≤8 硬上限 → BLOCKER/重要语义二分 + 范围蔓延语义判断）、qa-reviewer Section C 正则转语义、Explore agent 计数自适应（按代码面自行决定，不再裸计数 1-2/最多3/<5文件）、防合理化去重恢复 SSOT。合理护栏（信息隔离/终止边界/契约/客观门禁）一律保留——AI First ≠ 删护栏，只删限制 AI 发挥的伪精度。附 `tests/acceptance/tier1-deoverfitting.acceptance.test.sh` 9 条不变量护栏 grep（编辑生效 + 护栏未误伤双向断言）。纯 prompt/markdown 减法，零脚本改动。

> **v3.39.0**：**谓词传动轴接线**——收尾 v3.38.0 谓词闸门的未竟环节。诊断发现 v3.38.0 只统一了两端的"语言"（生成器产 EARS-OST 谓词、QA 闸门据谓词放行），却没接通中间的"数据流"：生成器产的谓词写进 `## 验收场景` 后无人消费，闸门说的"预注册验收谓词"是个**无上游来源、无执行者、无报告落点的悬空引用**；`## 验收场景`（谓词）/`## 验证方案`（散文场景）/`## 红队验收测试`（红队据设计文档自写）三个语义重叠的区域互不连通，谓词成孤岛。本版让 **`## 验收场景` 成为全链路谓词唯一权威源（SSOT）**，五处接线贯通：① design 步骤 2 编排器**冻结写入** `## 验收场景`；② 红队**双消费**——新增谓词输入，每条 `det-machine`/`real-process` 谓词须对应 ≥1 个硬断言（期望值取自 `assert:`），`visual-residue` 留 QA 真机（论证：谓词=设计意图前身，与设计文档同级，读它不破信息隔离铁律）；③ Tier 1.5 主驱动从散文场景改为谓词清单，**执行者=编排器**，对每条谓词驱动真实产物→观测→产 `(谓词, artifact, PASS/FAIL)` 三元组，`## 验证方案` 降为"如何驱动产物"的前置说明（此处即下一步 harness 的挂载点）；④ 闸门补"三元组来自 Tier 1.5 谓词求值"，闭合悬空引用；⑤ qa-report Tier 1.5 区升为三元组表，qa-reviewer Section C 扩"审谓词质量"（tautological 谓词打回 + artifact 真实性核验）。附：文档化 state.md `## 验收场景` 区域、修正 qa-report 过期 `## QA 报告` 区域引用。**本版只接数据流，不做 harness**（按栈探明驱动/观测+脚手架生成，是接线落地后的独立下一步）。

> **v3.38.0**：QA 验证从"打分制"改"**谓词闸门**"——根治"测试全绿仍出厂不可用"的抽卡问题（动机：claude-code-buddy 一个 launcher 项目 864 测全绿 + SC 全覆盖，真机却"输入框完全不可用 / 回车弹 Keychain"）。① 验收场景的 OST 升级为 **EARS-OST + 观测绑定**：`When/While/If + shall` 冻结意图（消歧）+ `observe/assert/channel` 机器谓词，`channel ∈ det-machine（数字/exit/文件/AX 属性，零主观）｜ real-process（真子进程/真 API 一次冒烟）｜ visual-residue（仅 AX 表达不了的纯视觉，二值清单）`；GUI 断言强制走可达性树、禁 golden-image 像素快照当回归门（基线易漂移、re-record 即失值）。② qa-reviewer 删"整体评分 X/100 + Ready to merge"，改二值 + Critical（审查者只供 Critical 事实，不下放行结论）。③ 结果判定改 **谓词闸门**：每条预注册谓词产出 `(谓词, artifact, PASS/FAIL)` 三元组，**PASS 必须引真实 artifact**，无法观测（INCONCLUSIVE）记 FAIL，闸门 = ∀谓词 PASS + 0 Critical（无分数、无 Ready to merge）。④ 封两个自审逃生口：smoke 模式与 qa-reviewer 失败时**不再"编排器自审"**（自审无独立性、是抽卡来源），改重试或 review-accept 等人。⑤ 反 tautological 检查前移到 design 阶段审谓词（`height>=44` 合格 / `element visible` 打回）。附：清理 5 个孤儿 QA 文档（-403 行：qa-phase/project-qa-guide/code-quality-reviewer-prompt/design-reviewer-prompt/review-checklist）+ 补 project-qa playbook 入 autopilot-project（修复 mode=project-qa 此前无 live playbook 的潜伏 bug）+ 移除 plan-review-toc 过期工作树守卫。选型对齐业界：EARS（Mavin/AWS Kiro）/ DbC（Meyer）/ property-based / RULERS 抗 LLM-judge 方差，结论是 autopilot 已有 OST+DbC 等价语法、只缺观测绑定，故增强不嫁接。

> **v3.36.3**：修复 project 模式 auto-chain 失效**双链第 2 环**（v3.36.1-3 三连击至此双链 4 环全修）。根因：stop-hook 三处 Case 切换 state 文件后（Case 0.5 project-design → 首子任务、Case 1 AI next_task auto-chain、Case 2-ALL_DONE 全任务完成 → project-qa）**只重读了 `PHASE/ITERATION/MAX_ITERATIONS`，未重读 `GATE/AUTO_APPROVE`**。导致旧 state 若残留 `gate=review-accept`（v3.36.2 修了「当前 state 卡 review-accept」但没修「下游 Case 切换时旧 GATE 变量过期」），第 6 步审批门用旧 GATE 变量误命中、notify + exit 0、新 state 的 block JSON 永不输出。现场证据：claude-code-buddy 002→003 卡死，stop.txt 显示 AI 自己写「Stop-hook 接管推进到 task 003」但实际 stop-hook 静默 exit。修复：stop-hook.sh 三处 Case 各加 2 行 `GATE=$(get_field "gate" || true)` + `AUTO_APPROVE=$(get_field "auto_approve" || true)`，共 12 行新增零删除。R12 第 6 条断言完整 fixture 复现 002→003 卡死并验证修复。SKILL.md merge §5 顺手加「确认 gate 清空」软性提醒（防御主力靠 stop-hook，不依赖 AI 行为）。

> **v3.36.2**：修复 project 模式 auto-chain 失效**双链第 3 环**。根因：stop-hook 第 6 步处理 review-accept gate 时**完全不看 `auto_approve` 字段**，与 design 阶段 auto_approve 跳过审批的逻辑不对称；auto-chain 子任务 QA 通过设 gate=review-accept 后被静默 exit、永不进 merge。修复：stop-hook.sh 第 5.5 节插入 14 行短路（三条件 AND：`gate=="review-accept"` && `phase=="qa"` && `auto_approve=="true"` → 清 gate + phase→merge + 落入下方 block JSON 注入路径）；新增 `auto-approve-gate-bypass.acceptance.test.sh`（R12，5 条断言：正向 + 双向反向行为 + 2 个版本同步守护）。附范围扩大根治 v3.36.1 漏修的硬编码盲区：`brainstorm-default` / `plan-review-html` / `brainstorm-skill-extract` / `tier5-quantitative` 4 个 acceptance test 的 `TARGET_VERSION="3.x.0"` 改为从 plugin.json 动态读，根治 [2026-05-09] knowledge 警告的「acceptance test 隐藏版本同步盲区」（升一次版本只需改 plugin.json 一处）。全套件 9/16 → 13/16 PASS。

> **v3.36.1**：修复 project 模式 auto-chain 失效回归（cdad541 引入约 1 个月）。根因：SKILL.md merge 章节在 "恢复完整内联" 时漏掉 Auto-Chain 评估步骤，导致 AI 永不设置 `next_task`，stop-hook 静默释放、子任务完成后无法自动链接下一个任务。修复：SKILL.md merge §2 补回 Auto-Chain 评估段（4 行）+ §5 清理交叉引用；`skill-references-consistency.acceptance.test.sh` 新增双重 CI 守护（merge 章节必须含 `next_task` **且**含 `#### N. Auto-Chain` 标题段）。dry-run 双向验证：删段 → 测试 FAIL exit 1，恢复 → PASS exit 0。

> **v3.36.0**：QA 阶段新增 **Tier 5 量化指标门禁**（Wave 1 内并行）— Stryker mutation score ≥ 60% + Istanbul/c8 coverage line ≥ 80% / branch ≥ 70%。工具可用时**强制**，任一未达 → ❌ → auto-fix（**不可 ⚠️ 复盘绕过**，与 Tier 3.5 不阻塞模式区分）；两子项均无工具 → N/A + ⚠️ 不阻塞 + doctor 推荐安装。设计依据：Meta FSE 2025（mutation-targeted 32% vs coverage-targeted 5.3%；约 50% LLM 测试无法 kill 任何 mutation）。同步精简 `references/test-mutation-survival.md` 从 201 → 60 行为"工具不可用时降级清单"，保留 5 类核心 mutator + Mutation-Survival 自检铁律兜底。CI 阈值 SKILL.md 行数从 < 600 上调到 < 615 预留空间。新增 `references/quantitative-metrics.md`（含 `tier5-report.json` schema 完整定义 + 双向语义对偶 + 降级矩阵 4 状态）；`autopilot-doctor` Dim 1 扩展 L4 量化工具检测 + `detect_quantitative_tools()` 函数。

> **v3.35.0**：`.autopilot/` 目录二级分层 — `knowledge/`（git 入库，跨任务持久知识）+ `runtime/`（gitignored，单次运行产物）。三层防御解决「AI 在 commit 时遗忘 autopilot 文件」痛点：(1) `.gitignore` 单条规则 `.autopilot/runtime/` 拦截所有运行时产物；(2) `autopilot-commit` 新增 5.c 子节显式检查知识库变更；(3) `autopilot-doctor` Dim 12 新增子项 6「文件分类正确性」长期巡检。`setup.sh` 内置幂等迁移逻辑，老用户首次升级自动迁移旧布局；`worktree.mjs` 新增 `cleanupStaleLinks()` helper 清理 v3.34 残留 symlink。版本号 acceptance test 同步动态化（消灭 [2026-05-09] 已知盲区）。

> **v3.33.0**：brainstorm 抽离为独立 skill（autopilot-brainstorm），主 SKILL 通过 `Skill: "autopilot-brainstorm"` 显式委托；删除 references/brainstorm-guide.md，visual-companion-guide.md 随迁至新 skill；新 skill 借鉴 superpowers brainstorming 的 HARD-GATE / Anti-Pattern / Checklist 强语言风格，解决 brainstorm 在 references 后置位置被 AI 跳过的痛点。主 SKILL 实际净减 2 行（644→642，原设计预估 ~64 行偏乐观——brainstorm-guide.md 89 行内容从未内嵌主 SKILL，只是 4 行引用链接被删除）。
>
> **v3.24.0**：契约规约协议 — 集中 references/contract-protocol.md（DbC 谓词 + Pact example）+ 新增 contract-checker agent 在蓝队完成后自动校验实现 vs 契约字面一致性 + 历史豁免机制（contract_required frontmatter）。基于 relight 7 个红蓝契约不对齐案例 + 业界 CDC/MetaGPT/CANDOR SOTA 模式落地。
>
> **v3.23.0**：基于 relight 项目回归案例（c3648c2 删除字段映射 + 路由，CI 红但流程过）加固 TDD 质量。4 处铁律改动：(1) red-team-prompt 加测试质量铁律段，禁止 `if (status === expected) {assert} else {warn}` 等宽容跳过模式；(2) merge-phase 新增 2.5 CI 验证步骤，commit 后已 push 时通过 gh run watch 等 CI 结论，CI 失败回 auto-fix（不改变 commit-only 默认行为）；(3) qa-reviewer 加 Section C 红队测试质量审查；(4) anti-rationalization 加红队 Agent 视角反模式段。
>
> **v3.22.1**：修复 stop-hook 对 `run_in_background=true` 的 Agent 无法识别的 bug — async tool_result 启动瞬间就回流，原 sync 检测误判完成。新增 async pending 检测路径（toolUseResult.isAsync + queue-operation 完成事件比对），与 sync 检测合并判定。
>
> **v3.22.0**：design 阶段步骤 4「请求审批」新增可选 HTML 浏览器评审路径（复用 visual-companion，0 runtime 依赖；内嵌 marked.min.js 提供原生 markdown 渲染——标题/列表/表格/代码块）。环境变量 `AUTOPILOT_HTML_REVIEW=1` 或 frontmatter `html_review: true` 开启，默认仍走 AskUserQuestion + preview，preview 末尾含开启提示。
>
> **v3.17.1**：修复 stop-hook 在 implement 阶段对后台 sub-agent 无感知导致主 agent 反复无效唤醒的 bug（解析 transcript_path 检测主线程 pending Agent，仅 implement 阶段静默放行）。
>
> **v3.17.0**：新增 `--fast` 快速模式（design 阶段 1 个 Explore agent + 编排器自审，QA 阶段 smoke 模式，自动检测小 diff 降级）。

从目标描述到代码合并，全程自动化。人只在两个审批门介入：**设计审批** 和 **验收审批**。

## 工作流程

```
用户输入目标 → AI 设计方案 → [审批门 1] → 并行分叉:
    蓝队(编码) + 红队(仅看设计写验收测试) → 合流 → AI 全面测试(红队测试优先)
    → AI 自动修复 ←→ AI 重新测试(循环) → [审批门 2] → AI 合并代码
```

## 快速开始

```bash
# 推荐：在 worktree 中运行（隔离代码改动）
claude -w autopilot-avatar

# 启动全流程闭环
/autopilot 实现用户头像上传功能，支持裁剪和压缩

# AI 自动完成设计后，审批设计方案
/autopilot approve

# 或者要求修改
/autopilot revise 需要支持 WebP 格式

# AI 自动完成编码和测试后，验收代码
/autopilot approve

# 独立使用智能提交（不需要全流程）
/autopilot commit
```

## 命令

| 命令 | 说明 |
|------|------|
| `/autopilot <目标>` | 启动全流程闭环 |
| `/autopilot commit` | 智能提交（React 优化 + 代码测验 + 任务同步） |
| `/autopilot doctor` | 工程健康度诊断（评估 autopilot 兼容性） |
| `/autopilot doctor --fix` | 诊断 + 自动修复低分项 |
| `/autopilot approve` | 批准当前审批门 |
| `/autopilot revise <反馈>` | 要求修改当前阶段产出 |
| `/autopilot status` | 查看当前状态 |
| `/autopilot cancel` | 取消并清理 |
| `/autopilot --help` | 显示帮助 |

## 选项

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `--max-iterations` | 30 | 最大迭代次数 |
| `--max-retries` | 3 | QA 失败后自动修复的最大重试次数 |

## 阶段说明

### 1. Design（设计）
AI 分析目标，探索代码库，产出设计文档和实现计划。完成后进入审批门。

### 2. Implement（实现）— 红蓝对抗
并行启动两个 AI Agent：
- **蓝队（实现者）**：按计划逐任务编码，TDD 模式
- **红队（验证者）**：仅看设计文档编写验收测试，不能看实现代码

信息隔离确保测试独立于实现，验证"应该做什么"而非"已经做了什么"。

### 3. QA（质量检查）
五层质量检查：
- **Tier 0**: 红队验收测试（最高优先级，失败 = 实现不符合设计）
- **Tier 1**: 类型检查、Lint、单元测试、构建验证（融合 local-test 智能验证策略）
- **Tier 2a**: 设计符合性（先做）
- **Tier 2b**: 代码质量（后做）— 模式一致性、安全审查、边界处理
- **Tier 3**: Dev server 启动、API 端点验证、导入完整性
- **Tier 3.5**: 性能保障验证（条件性，需前端项目 + 性能工具就位 + 本次变更涉及前端）
- **Tier 4**: 回归检查

### 4. Auto-fix（自动修复）
QA 发现问题时，按系统化调试方法论（观察 → 假设 → 验证 → 修复）逐项修复。**默认不允许修改红队测试**——如果实现通不过验收测试，问题在实现而非测试；明确属红队测试本身问题时，须经用户确认 + 重锁后可改（详见 auto-fix-phase.md §6）。最多重试 3 次。

### 5. Merge（合并）
调用 autopilot-commit 完成智能提交，生成完成报告。

## 智能提交（/autopilot commit）

独立于全流程闭环，可单独使用：
- 三阶段并行执行模型（分析 → 并行优化 → 提交）
- 自动检测 React 代码并调用最佳实践优化
- Bugfix 验证：检测到 bugfix 自动补充单测
- 提交前代码理解测验（监督者视角）
- CLAUDE.md 智能更新 + 版本自动升级
- ai-todo 任务同步
- 高质量中文提交信息

## 工程诊断（/autopilot doctor）

扫描项目工程基础设施，输出 11 维度加权评分（S/A/B/C/D/F 等级）：
- 测试基础设施（17%）、类型安全（12%）、代码质量工具链（11%）、构建系统（11%）
- CI/CD（7%）、项目结构（7%）、文档质量（7%）、Git 工作流（7%）
- 依赖健康（6%）、AI 就绪度（7%）、性能保障（8%）

输出 autopilot 兼容性矩阵（哪些功能可用/降级/不可用）和 Top 3 改进建议。

使用 `--fix` 自动修复低分项（每个修复前确认）。报告保存到 `.autopilot/runtime/doctor-report.md`。

## 可追溯性

所有过程记录在 `.autopilot/autopilot.local.md` 状态文件中：
- 目标描述、设计文档、实现计划
- 红队验收测试和验收标准
- 每轮 QA 报告（完整保留历史）
- 变更日志（时间戳 + 每个关键事件）

## Worktree 自动初始化机制

autopilot plugin 通过 `WorktreeCreate` hook 在 worktree 创建时配置环境（symlink、依赖安装、`local-config.json`）。但 Claude Code 当前版本（≤ 2.1.128）有一个已知 gap，详见 [issue #36205](https://github.com/anthropics/claude-code/issues/36205)：**`claude -w` 触发的 `WorktreeCreate` hook 只派发给 user/project `settings.json`，不派发给 plugin 的 `hooks.json`**。

为此 plugin 同时注册了 `SessionStart` hook 作为兜底：每次 session 启动时检测 cwd 是否为未配置的 worktree，是就自动 repair。代价是 worktree 首次启动 session 时会卡几十秒（pnpm install）。

如想跳过兜底延迟、在 worktree 创建瞬间就完成初始化，可在 `~/.claude/settings.json` 直接注册 `WorktreeCreate` hook 调 `worktree.mjs create`，但需硬编码 plugin 缓存路径（plugin 升级后需更新）。

## 与其他插件的配合

- **worktree（内置）**: 建议在 worktree 中运行，隔离代码改动
- **ralph-loop**: 两者互斥（共用 Stop hook 机制）
