# cases001
tc_br_tsv_ctrl_0
TSV_PP PD/SR 转换、MRS 间接访问、脉冲时序窗与写数据 BG 对齐	
(1) PD 期间发 SRE，验证 PD 期不响应 SRE；再发 PDX 后发 SRE 生效（TSV_PHY 侧 cmd_self_ref_st/cmd_pwer_down_st 为电平语义：上升沿进入、下降沿退出），预期结果A。
(2) cfg_path_sel=1 经 APB 间接下发 MRS/MRR/MPC_AS/MPC_PS（cfg_op_type 0~3），busy 期间再下发产生 alm_op_during_busy，预期结果B。
(3) 校验脉冲窗口：命令宽度满足 cfg_tact_wd/tact_wd_l/l、cfg_tref_wd，过窄产生 alm_lt_tact_wd/alm_lt_tref_wd；ACT 紧跟 RAS 有 cfg_tras 延迟，预期结果C。
(4) 写数据按对齐窗口参数对齐（v3.9 起 cfg_twl 参数名移除，具体命名待设计确认），wr_bk[3] 选择 BG0/BG1，构造错位产生 alm_neq_twl，预期结果D。"	cfg_* 时序配置寄存器可写；DRAM_MODULE 可显示电平状态	"
**预期结果A：** PD 期 SRE 无效；PDX→SRE 序列正确进入自刷新，电平语义在 TSV_PHY 侧符合进入/退出约定。
**预期结果B：** 四类操作均正确执行；busy 注入产生 alm_op_during_busy 且操作被拒。
**预期结果C：** 达标命令通过，过窄命令被拒并对应 alm_lt_* 告警；ACT 在 cfg_tras 延迟后输出。
**预期结果D：** wr_bk[3]=0/1 时数据分别落到 BG0/BG1；wl 错位时告警且数据不误写。"

tc_br_dcap_0	
DCAP 向量匹配、时间窗、停止源、序列与计数
(1) 配置向量匹配条件 (vec^value)&~mask==0 的 RA(40)→CA(32)→DQ（DQ0/DQ1(336)+dq_sel）捕获链，回放含目标命令的流，预期结果A。
(2) 配置 match_win（0x006，v3.9 前名 cfg_win）有效窗（窗内重装/到期作废）与 t1/t1_sign/t2 延迟窗口，预期结果B。
(3) 验证捕获起止地址/24bit 时戳/wrap、RA 滚动缓冲行为（HOST RAM：RA 128×40/CA 128×32/DQ 每 PC 336×64 ECC、ram_mode ctrl[6:5] 共享 DQ RAM 分时仲裁），预期结果C。
(4) 四路停止源（匹配/DFx/联动/BIST 预留）并发触发仲裁，并验证前后级联动延迟 X 拍，预期结果D。
(5) 装载 ≤16 条命令序列做序列匹配（seq_cfg_en/seq_op_trig/valid_mask、多 lane），读 match_done_cnt/cmd_done_cnt，验证 4bit 饱和，预期结果E。
(6) 读出捕获 RAM（按 PC 拆分），核对内容与触发时刻；与 STAT err_cnt_pc0/pc1 联动核对，预期结果F。"	DCAP 配置寄存器可达；捕获 RAM 有读出通道	"
**预期结果A：** 匹配链逐级推进（need 前缀），命中后触发捕获，未命中流不触发。
**预期结果B：** 窗外匹配不触发；窗内到期自动作废、命中后重装。
**预期结果C：** 起止地址与时戳与回放序列对齐，RA 循环正确 wrap，共享 DQ RAM 分时无冲突。
**预期结果D：** 停止仲裁符合先到先得/优先级次序；联动延迟恰为 X 拍。
**预期结果E：** 序列按顺序匹配，计数器正确递增并在 15 后饱和不回绕。
**预期结果F：** 各 RAM 内容分别对应各自 PC，数据与时戳一致，STAT 计数与 capture 计数一致。"

tc_br_dcap_0	"tp_br_dcap_vec_match
tp_br_dcap_win
tp_br_dcap_ram_ctrl
tp_br_dcap_stop_arb
tp_br_dcap_seq
tp_br_dcap_cnt"	DCAP 向量匹配、时间窗、停止源、序列与计数	"(1) 配置向量匹配条件 (vec^value)&~mask==0 的 RA(40)→CA(32)→DQ（DQ0/DQ1(336)+dq_sel）捕获链，回放含目标命令的流，预期结果A。
(2) 配置 match_win（0x006，v3.9 前名 cfg_win）有效窗（窗内重装/到期作废）与 t1/t1_sign/t2 延迟窗口，预期结果B。
(3) 验证捕获起止地址/24bit 时戳/wrap、RA 滚动缓冲行为（HOST RAM：RA 128×40/CA 128×32/DQ 每 PC 336×64 ECC、ram_mode ctrl[6:5] 共享 DQ RAM 分时仲裁），预期结果C。
(4) 四路停止源（匹配/DFx/联动/BIST 预留）并发触发仲裁，并验证前后级联动延迟 X 拍，预期结果D。
(5) 装载 ≤16 条命令序列做序列匹配（seq_cfg_en/seq_op_trig/valid_mask、多 lane），读 match_done_cnt/cmd_done_cnt，验证 4bit 饱和，预期结果E。
(6) 读出捕获 RAM（按 PC 拆分），核对内容与触发时刻；与 STAT err_cnt_pc0/pc1 联动核对，预期结果F。"	DCAP 配置寄存器可达；捕获 RAM 有读出通道	"**预期结果A：** 匹配链逐级推进（need 前缀），命中后触发捕获，未命中流不触发。
**预期结果B：** 窗外匹配不触发；窗内到期自动作废、命中后重装。
**预期结果C：** 起止地址与时戳与回放序列对齐，RA 循环正确 wrap，共享 DQ RAM 分时无冲突。
**预期结果D：** 停止仲裁符合先到先得/优先级次序；联动延迟恰为 X 拍。
**预期结果E：** 序列按顺序匹配，计数器正确递增并在 15 后饱和不回绕。
**预期结果F：** 各 RAM 内容分别对应各自 PC，数据与时戳一致，STAT 计数与 capture 计数一致。"

tc_br_chrep_0	"tp_br_sch_backup
tp_br_chrep"	SCH SID 级备份通路与 CH_REPAIR 通道修复	"(1) 经 CIB 0x0~0x7 配置 CH_REPAIR 的 {CH[0],SID} 粒度保护与 spare_map_cfg[4:0] 替换映射，访问被映射/未映射通道，预期结果A。
(2) 构造 map_miss（命中未配置映射项），核对读清告警（RC_H，地址 0x2），预期结果B。
(3) 配置 sch_backup_en[ch*4+sid] one-hot 使能备份 bank，经 TEST_GEN 对备份/非备份 bank 并发 ACT→WR→RD，预期结果C。"	CIB 配置窗口可达；DRAM_MODULE 按通道修复后组织建模	"**预期结果A：** 有效映射项访问被前向两级并行比较 2 选 1 正确替换，地址/数据经 DRAM_MODULE 核对无误路由。
**预期结果B：** map_miss 触发读清告警，读后清零不残留；无效映射访问不替换。
**预期结果C：** 备份命令/数据走 o_bk_* 备份通路，广播副本一致，备份读副本并回主通路第二级仲裁，非备份 bank 访问不受影响。"

tc_br_wdr_0	tp_br_pp_wdr	HOST_PP IEEE1500 WDR 编解码（Host_pp_wdr）	"(1) 经 1500 链下发 MODE_REGISTER_DUMP_SET 指令，验证 Host_pp_wdr 解析与 S18 帧结构编解码，预期结果A。
(2) WDR 下发同时经 Bridge APB 下发 MRS 至同一 MR，验证 MRS 冲突优先仲裁，预期结果B。
(3) WDR 编码结果经 1500 链读回，与本侧影子寄存器比对，预期结果C。"	IEEE1500_master 链路可用（icts ieee_1500_ctrl）；Bridge APB 窗口可达	"**预期结果A：** MODE_REGISTER_DUMP_SET 正确解析，S18 帧结构按协议编码无错位。
**预期结果B：** 冲突时 MRS 优先生效，WDR 侧不产生影子寄存器误写。
**预期结果C：** 读回编码与影子寄存器当前值一致。"


