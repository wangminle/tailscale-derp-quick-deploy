# tests/ 测试套件说明

本目录是 deploy_derper_ip_selfsigned.sh 的全部回归与验收测试。产品脚本的缺陷状态以根目录 `task-list.md` 台账为准；本文件说明套件分工、命名体系与运行方式，新增用例必须遵循。

## 套件总览

| 文件 | 职责 | 运行环境 | CI | 传参单跑 | 退出码 |
| --- | --- | --- | --- | --- | --- |
| test_deploy_script.sh | 主回归套件：参数解析、环境检查、证书、unit、防火墙、健康检查、向导、main 编排与底层辅助函数（127 个注册入口，含安装进度伪终端验证、失败门禁变异回归、BUG-165 合并 unit/运行参数检查、ADJ-039 工具链校验及 BUG-174～185 行为反例，按领域组织） | 非 root（root 专属断言自动跳过） | ✅ | ✅ | 0 通过 / 1 有失败 |
| test_review_regressions.sh | 审查回归：历次审查反例的先红后绿用例、B 阶段行为、回环接口与加固一致性、默认发布门禁/LocalAPI服务用户请求，以及 BUG-130～160 诊断边界/维护提示/RegionID预检/健康调度/最小授权/Go构建缓存与空间门禁、DEV-016统一版本模型和工具链预检（118 用例） | 非 root（root/工具缺失场景输出 skip） | ✅ | ✅ | 0 通过 / 1 有失败 |
| test_s2_fixes.sh | S2 批次修复行为回归（BUG-053/055/059/060/061/070/077～081/110，24 用例），替身服务管理，含已就绪跳过、首次迁移/权限修复/恢复集保护及unit仅最终重启 | 非 root，需 gcc | ✅ | ✅ | 0 通过 / 1 有失败 |
| test_s2_evidence.sh | 真实环境证据：flock、服务用户权限、旧用户恢复、BUG-110就绪跳过/换用户/不可读拒绝，以及 root 拒绝低权限同名进程/不可信 inode | 需 root + flock + useradd + gcc | ✅（sudo） | ❌（整文件执行） | 0 通过 / 1 失败 / 2 环境不符 |
| test_c_stage.sh | C 阶段契约与行为（DEV-011/012/013）：配置白名单、新旧 CLI、ELF 导入、JSON/derpMap、H0～H3、状态与门禁（35 用例）；需 python3，ELF 用例需 gcc | 非 root；2项 root 专属用例退出 77 跳过 | ✅（含 sudo 补跑 root 用例） | ✅ | 0 通过 / 1 有失败 |
| test_d_stage.sh | D 阶段契约与行为（DEV-008）：prepare/apply/cancel、HuJSON 最小补丁、策略 API 替身、自动/人工/未知三态、启用/停用持久化与维护 unit，以及事务归档、身份绑定、OAuth/ETag/HTTP 状态、timer 参数、符号链接写入、内网放行继承、cancel/maintain 反馈、purge-all、换证回滚重启、停用优先、幂等启停、过期续期、短期证书提前天数、调度失败跨命令持久化和安装根目录链接拒绝、Tailnet 目标和配置提前天数显式校验回归及反向补偿、BUG-111 本地恢复/归档失败/停止意图、BUG-113 BSD locale、BUG-114 实际 VM 执行块回归、BUG-116/118～121 maintain 结束状态/候选有效期/到期未知/反向补偿歧义/卸载传播，以及云端已更新后重试、尚未生效候选和 maintain 停用入口回归、BUG-166～173 安全边界、RSA-3072 实签发检查及 BUG-186 链接证书物化（102 用例）；需 openssl，HuJSON 补丁需 python3 | 非 root | ✅ | ✅ | 0 通过 / 1 有失败 |
| test_systemd_integration.sh | GB及可选C/D集成：真实systemd PID1一次性VM执行发布/恢复/健康与证书维护timer，D仅用本地HTTP fixture（非GD） | 仅人工标记的一次性 VM（`DERPER_INTEGRATION_VM=1` + `/root/DERPER_DISPOSABLE_GB_VM`），否则退出 2 | 手动（自托管一次性 VM） | ❌ | 0 通过 / 1 失败 / 2 环境不符 |
| test_iter1_vm.sh | DEV-016真实Go目标解析、annotated tag规范化、go.dev阻断下工具链获取、目标/GOSUMDB失败时失败原因断言（场景02用`|direct`真实触发回退）、旧错误日志清理、二进制/证书/unit/配置/真实derper进程保全，以及持久证据和清理 | root一次性Linux VM，`systemd-detect-virt --vm`通过且非容器，基础Go≥1.21且低于目标要求，`DERPER_ITER1_VM=1` + `/root/DERPER_DISPOSABLE_ITER1_VM`，否则退出2 | 手动，不纳入普通CI | ❌ | 0通过 / 1失败 / 2环境不符 |

| test_h3_probe.py / test_acceptance_assets.py | 独立客户端适配器（含 ping 归因、双栈地址、STUN 复核预算与旧版 Python socket.timeout 兼容）、真实Unix socket/UDP协议、HTTP fixture及CI/清理契约（26项） | Python3，Linux/macOS本地替身 | 固定矩阵 | unittest | 0通过 / 非零失败 |

真实VM、隔离GD/H3及长效兼容的逐步操作见[真实验收操作包](REAL_ACCEPTANCE.md)。本地Python回归不能替代真实Tailnet证据。

## 命名体系

- **文件名**：`test_<对象或批次>.sh`。主套件按对象（deploy script）；批次套件按交付批次（s2_fixes、c_stage）或用途（review_regressions、s2_evidence、systemd_integration）。文件重命名会同时牵动 CI 与台账引用，除非整批重组否则不改名。
- **用例函数名**：三种前缀，各自归属固定：
  - `test_bug<台账ID>_<行为>`：钉住某个已关闭缺陷的反例（如 `test_bug061_scheduled_healthcheck_keeps_non_global_ip_opt_in`），台账 ID 与根目录 task-list.md 一一对应；
  - `test_b1_ / test_b2_ / test_b3_<行为>`：B 阶段工作包级行为（锁/候选发布/安装树），对应 DEV-006 的三个子包；
  - `test_<领域>_<行为>`：无单一缺陷编号的领域行为（主套件全部用例与 C 阶段多数用例），名称描述可观察行为而非实现（如 `test_json_outputs_keep_stdout_clean_when_ip_inferred`）。
- **辅助函数**：`fail`（输出 `not ok -` 并使当前用例失败）、`ok`（仅主套件，用例成功时输出可读摘要）、`skip`（输出 `skip -`，不按通过计数）。

## Harness 约定（全部套件统一）

1. **子 shell 隔离**：每个用例在独立子 shell 中执行（`DERPER_TEST_MODE=1 source` 产品脚本 + `mktemp -d` 临时目录 + EXIT 清理），用例间不泄漏函数与变量。
2. **累计失败计数**：主套件在非条件子 shell 中启用 `errexit`，父进程捕获并累计退出码；禁止把用例放进 `if` 或 `||` 条件而抑制内层失败。BUG-112 用必然失败的副本确认退出非零且后续用例继续执行。一个用例失败不中止整个套件，全部执行完输出 `not ok - <用例名>` 清单并以退出码 1 结束（主套件与审查回归自本轮起由首败即停改为计数制，与 s2_fixes/c_stage 一致）。
3. **跳过语义**：环境不具备（root、python3、flock、Unix socket 等）时输出 `skip - <原因>`，不得计入通过；root 专属用例用退出码 77 标记并由 CI 的 sudo 步骤单独补跑；一次性 VM 套件整体以退出码 2 表示“环境不符”，不能当失败或通过。
4. **单用例运行**：可运行的套件支持 `bash tests/<套件>.sh <测试函数名> [...]` 只执行指定用例，用于定位与变异验证。
5. **注册防死函数**：新增用例必须同时登记进文件尾部的用例列表（`cases=(` / `tests=(` / `selected=(`）；只定义不注册的用例永远不会被执行。
6. **断言可观察行为**：断言输出/退出码/文件效果，不只断言函数或字符串存在（见台账 BUG-033 的教训）。

## 覆盖映射（台账 ID → 套件）

| 台账范围 | 套件 |
| --- | --- |
| BUG-001～033（早期审计与修复，TST-009 按领域重组） | test_deploy_script.sh（描述性命名的等价断言） |
| BUG-034～052、BUG-054～058（A 批审查反例 + 复查重开项） | test_review_regressions.sh |
| B 阶段 b1/b2/b3（BUG-036/037，DEV-006） | test_review_regressions.sh（test_b1/b2/b3_*） |
| BUG-053/055/059/060/061/070/077～081（S2 修复轮） | test_s2_fixes.sh；BUG-080真实跨用户证据另在test_s2_evidence.sh |
| BUG-081 新增回归入口 | test_bug081_rollback_restores_absent_unit_and_state_set、test_bug081_cleanup_failure_keeps_marker、test_bug081_hidden_state_and_unsafe_entries、test_bug081_unit_cleanup_and_reload_failure_keep_marker；真实unit缺失回退另在test_systemd_integration.sh |
| 真实 flock/权限/双用户回退证据（TST-014/016） | test_s2_evidence.sh（root） |
| BUG-062 重复回退、C 阶段全部契约（DEV-011/012/013） | test_c_stage.sh |
| D 阶段 prepare/apply/cancel、策略替身与维护三态（DEV-008） | test_d_stage.sh |
| BUG-101～108（BUG-100 与105同源） | test_d_stage.sh 中 test_bug101_～test_bug108_ 入口；目标缺失/来源、配置提前天数、调度跨命令状态与换证边界 |
| BUG-111～114、116、118～121 | test_d_stage.sh 的 test_bug111_、test_bug113_、test_bug114_、test_bug116_、test_bug118_～test_bug121_；主套件 test_bug112_harness_propagates_inner_failures 验证真实失败传播与累计 |
| BUG-117、122、123 | test_review_regressions.sh 的 test_bug117_（默认部署门禁）、test_bug122_（LocalAPI 按 derper 服务用户判断）、test_bug123_（切换为该用户实际请求 LocalAPI，属主/权限位不作为健康依据；需 python3 与 Unix socket，否则 skip） |
| BUG-130～136 | test_review_regressions.sh 的 test_bug130_～test_bug136_；RegionID占用/同目标/多节点/显式放行/结构异常/显式IPv4/解析未知与临时Go缓存均有行为断言 |
| BUG-137 | test_deploy_script.sh 的 test_main_modes_end_to_end_orchestration 使用固定derpMap并覆盖完整入口冲突阻断；test_review_regressions.sh 的 BUG-117 main 夹具同步隔离真实Tailnet |
| BUG-138、ADJ-037 | test_review_regressions.sh 的 test_bug138_scheduled_healthcheck_preserves_config_and_region 与 test_adj037_healthcheck_uses_stable_config_only；覆盖相对/绝对配置路径、单来源稳定配置、无配置时Region继承及H3去重；test_adj037_report_health_summary_order_and_not_installed 覆盖摘要顺序和未安装状态，主套件覆盖check冲突完整总结 |
| BUG-139 | test_review_regressions.sh 的 test_bug139_readonly_go_cache_is_cleaned_and_empty_tmpdir_refused；覆盖只读Go模块缓存随退出清理，以及安全临时目录未初始化时拒绝构建 |
| BUG-140 | test_d_stage.sh 的 test_bug103_idempotent_deploy_honors_maintain_switch 固定 RegionID 预检，幂等部署用例不再读取本机真实 derpMap |
| BUG-141～143 | test_review_regressions.sh 的 test_bug141_（同地址改端口/空Nodes/未知IP）、test_bug142_（最小授权建议与双语文档）、test_bug143_（持久缓存、独立查询两文件系统空间门禁、root属主/链接拒绝及独立临时目录清理） |
| BUG-144～145 | test_review_regressions.sh 的 test_bug144_install_failure_explains_transient_revision_resolution；覆盖 commit 解析失败时的 `direct` 回退定向提示、代理示例，以及 direct-only、语义版本 Git 失败和其他 `go install` 失败不误报 |
| BUG-146～149 | test_review_regressions.sh 新增7项：分隔符和终止标记、CLI/环境/Go持久配置优先级与默认回退、代理预检、构建错误提示矩阵、短commit安装判定与双向同源校验；覆盖仅代理无direct、竖线、off截断、direct终止、7/11/12/40位与大小写、不同或非法hash拒绝；BUG-149同步中英文缓存说明和本索引 |
| DEV-016 / TST-039 | test_review_regressions.sh 的5项迭代一入口覆盖版本字段与tag对象/源commit分离、前置解析失败诊断、安装固定规范模块版本、映射只对同revision复用、main check展示及无需构建不强制查询；BUG-150～151新增3项真实安装/候选/幂等反例；BUG-156～157新增2项check升级单次查询与缺Go/Go过旧静默前置反例；BUG-158～160新增3项不可用Go的check语义、正式安装失败去重与短tag SHA歧义反例；test_iter1_vm.sh覆盖go.dev阻断下真实工具链获取、目标/GOSUMDB独立失败、完整部署夹具与真实derper进程保全、虚拟化门禁及持久清理证据。Docker只辅助开发不替代该门禁 |
| BUG-066/067、071～076 | test_c_stage.sh新增8个test_bug<ID>入口；067直接覆盖rollback_deploy_change首装分支，071含忽略TERM及父进程先退出的子进程清理，072以root补验状态/指标祖先权限，074含词法/符号/硬链接别名，075检查目标/检查范围切换。真实首装拒停及独立CLI重试另在test_systemd_integration.sh |
| GB 真实 systemd 故障注入（TST-017） | test_systemd_integration.sh（一次性 VM） |
| BUG-063 Bash 3.2 兼容 | 全部套件须在 macOS Bash 3.2 与 Linux Bash 5 双环境通过 |
| BUG-165、ADJ-039 | test_deploy_script.sh 的 test_bug165_effective_unit_and_runtime_verification 与 test_adj039_go_fallback_is_current_and_pinned；覆盖注释/drop-in/加固/实际进程参数及 Go 版本与双架构摘要 |
| TST-043 | test_s2_fixes.sh 的 BUG-077 运行 inode 夹具显式 chmod 755，避免 umask 002 使组写位触发产品既有信任拒绝 |
| BUG-166～173、BUG-179、RSA-3072 | test_d_stage.sh 的 test_bug166_～test_bug173_ 与 test_new_certificates_use_rsa3072_for_issue_and_rotation；覆盖凭据参数、HTTP 地址与最终状态、旧 curl 兼容、云端端口、短期/未来证书、候选私钥、事务写失败和实际密钥位数 |
| BUG-174～185 | test_deploy_script.sh 的 test_bug174_～test_bug185_；覆盖卸载残留、secure_path Go、IP 规范化、调度绝对路径、cron 百分号、同源未知、reload 回滚、初始化/哈希失败、双栈限流和有效用户 |
| BUG-186 | test_d_stage.sh 的 test_bug186_symlinked_live_pair_is_materialized_and_rotation_converges；验证原字节/指纹不变且重复 prepare/apply 收敛 |
| CHK-086 重开与新增 BUG-165/168/171/172/175/178/185/188～191 | test_deploy_script.sh 的 test_bug165_last_verify_clients_value_wins、test_bug178_continuation_joins_with_a_space、test_bug185_user_assignment_allows_spaces_around_equals、test_bug190_purge_all_removes_non_executable_binary、test_bug191_systemd_percent_is_escaped_independently_of_cron；test_d_stage.sh 的 test_bug172_reopen_*、test_bug168_reopen_*、test_bug171_reopen_directory_targets_fail_closed、test_bug189_install_root_symlink_is_refused_before_materialize；test_c_stage.sh 的 test_bug188_derpmap_invalid_inputs_fail_without_fragment；test_review_regressions.sh 的 test_bug175_reopen_check_entry_discovers_installed_go。覆盖重复布尔参数后者生效、默认端口规范化与零写入、实际秒数续期与 1 天证书策略、目录/链接路径拒绝、链接安装根目录先拒绝、非法 Region 输出为空、入口发现自装 Go、续行与 `User =` 解析、无执行位二进制清理及 systemd `%%` 转义 |
| BUG-187 | test_c_stage.sh 的 test_bug187_derpmap_success_exit_ignores_unrelated_unknown_layers；可信 JSON 输出退出 0 |
| BUG-192、BUG-193、TST-045 | 主套件的 `test_bug192_go_flag_argument_boundaries` 覆盖 Go 参数终止、布尔与带值参数、NUL 保留及健康模式不降级；D 阶段的 `test_bug193_saved_timer_rejects_invalid_renewal_window` 覆盖旧配置两次拒绝、证书与候选保全及停用；S2 的 `test_bug077_running_exe_not_disk_binary` 等待目标 inode，非 Linux `/proc` 环境跳过 |
| BUG-194 | 主套件的 `test_bug194_build_time_history_is_kept_per_parallelism`；覆盖 2→4→2 切换后各并行度样本互不覆盖、构建失败与不足 10 秒的重建不改样本、旧版单行记录可复用、损坏记录回退粗估及样本条数上限 |
| 后续新增缺陷 | 修复时按先红后绿补入对应套件，实际状态见task-list.md，不在本文复制容易过期的待修编号列表 |

## 本地运行

```bash
bash -n scripts/deploy_derper_ip_selfsigned.sh
bash tests/test_deploy_script.sh
bash tests/test_review_regressions.sh
bash tests/test_s2_fixes.sh
bash tests/test_c_stage.sh                 # 需 python3；ELF 用例需 gcc
bash tests/test_d_stage.sh                 # 需 openssl；HuJSON 补丁需 python3
sudo bash tests/test_s2_evidence.sh        # 需 root + flock
shellcheck -S error scripts/deploy_derper_ip_selfsigned.sh tests/*.sh
python3 -m unittest discover -s tests -p 'test_*.py'
# 一次性VM（CI手动入口需root disposable-vm runner；可选C/D开关）：
DERPER_INTEGRATION_VM=1 DERPER_INTEGRATION_C=1 DERPER_INTEGRATION_D=1 DERPER_TEST_BINARY=/root/derper bash tests/test_systemd_integration.sh
# 迭代一真实Go/受限源码路径（另需root一次性Linux VM与对应marker）：
DERPER_ITER1_VM=1 bash tests/test_iter1_vm.sh
```

主套件与审查回归建议在 Bash 5 环境（Linux/WSL/debian:12 容器）执行完整套件，macOS Bash 3.2 用于兼容性抽查（见台账 TST-002）。
