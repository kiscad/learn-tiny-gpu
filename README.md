# learn-tiny-gpu

用**复现**的方式学习 [tiny-gpu](https://github.com/adam-maj/tiny-gpu) —— 一个用 SystemVerilog 写的、专为学习而生的极简 GPU。

本仓库是一场开卷考试:`tiny-gpu/`(submodule)是参考答案,`gpu/` 是我的作答过程。开卷考试最难的是忍住不翻书。

## 路线哲学

传统读法是"按模块搭积木":先读 `gpu.sv`,再读 `core.sv`,再读 `lsu.sv`……每个文件都读懂了,合上书还是造不出 GPU。本路线换成迭代式:

1. **通关即运行** —— 每一关的出口都是一个跑起来的内核,而不是一份读后感
2. **撞墙驱动** —— 每关收尾都会撞上一堵具体的墙,拆掉它就是下一关的全部内容
3. **一鱼多吃** —— 同一个 matadd 内核会在多个关卡以不同硬件形态重跑,trace 与性能数字的变化,就是理解本身
4. **先答题后对答案** —— tiny-gpu 源码就在 submodule 里。规则:设计问题自己卡满 1 小时,才允许看;语法/语义问题直接查,不算翻答案

## 仓库结构

```
.
├── .venv/           # Python 虚拟环境(uv sync 生成;已 gitignore)
├── pyproject.toml   # uv 项目定义:cocotb 锁定 ==1.8.1(1.x 才兼容原版 Makefile)
├── uv.lock          # 依赖锁定(随仓库提交,环境可复现)
├── README.md        # 本文件:通关地图与进度
├── gpu/             # 我的复现:一个不断演进的 cocotb + iverilog 工程,从第 1 关起从零搭起
├── notes/           # 每关一篇(level-N.md):目标、做法、trace 观察、与原版的差距、aha 时刻
└── tiny-gpu/        # 原版源码(submodule,参考答案)
```

## 通关地图

### 第 0 关 · 看清终点

跑通原版仿真,知道"通关"长什么样。读 `test/logs/` 里的日志:初始/最终数据内存、逐周期执行 trace。**通关**:能在 trace 里指出一条 `LDR` 从发请求到数据写回寄存器经历了哪些周期。彩蛋:把 `.threads 8` 改成 4 再跑一次,对比 trace 有何不同。

### 第 0.5 关 · 语言地基:换脑子,不背语法

零基础直接开写,头几堵墙全是**语言墙**(`always` 为什么"同时"执行、`=` 和 `<=` 差在哪),它们还会伪装成设计问题,让 1 小时规则误触发。所以在第 1 关前花两三个晚上垫一小块地基 —— 目标不是背语法,是把"顺序执行程序"的直觉换成"描述一块并发电路"。最小集恰好就是第 1 关要用的那几样:

- **心智模型**:Verilog 是描述电路,不是执行程序;所有 `always` 块是并联的硬件
- **时序 vs 组合**:`always_ff @(posedge clk)` = 触发器(PC、寄存器、状态机);`assign` / `always_comb` = 组合逻辑(ALU、译码器)
- **`=` vs `<=`**:阻塞与非阻塞,新手 bug 第一大来源,值得单独一晚
- **`case` / `if` / `parameter`**:剩下就是普通编程

明确**不用**学:`#` 延迟、门级原语、综合约束、FPGA 流程、UVM;SystemVerilog 子集(`logic` 等)边遇到边查。资源只推荐 [HDLBits](https://hdlbits.01xz.net) —— 免费交互式练习,题目全是"给你电路,写出描述",刷完 *Circuits → Sequential Logic* 部分即可。

**通关**:不看资料,写出①带同步复位的 8 位计数器,②带写使能的寄存器堆 —— 这正是第 1 关的头两块砖,写完直接搬进 `gpu/` 用。

### 第 1 关 · 点亮:一台只会算术的机器

程序存储器 + PC + 译码器 + 寄存器堆 + ALU,支持 `CONST/ADD/SUB/MUL/DIV/RET`。没有数据内存,没有分支,只有 1 个线程。**通关**:写一段程序计算 `((3+4)*12-6)/2`,cocotb 直接检查寄存器里的值。
**撞墙**:想算 1+2+…+100?只能写 100 行加法。

### 第 2 关 · 让它会转弯,它成了计算机

加 `CMP` + `BRnzp` 与 NZP 寄存器。**通关**:写循环内核算出 sum(1..100),结果落进寄存器。
**撞墙**:数据写死在指令和寄存器里,换一组数据就得重写程序。

### 第 3 关 · 给它记忆:第一个真内核

加数据内存与 `LDR/STR` —— 内存先做成理想的:读一拍就回、带宽无限。**通关**:单线程 for 循环版 matadd(1×8),数据内存 dump 里 C = A+B。记下它花了多少周期(性能日记开张)。
**撞墙**:8 个加法明明互不依赖,却在被一个线程串行执行。

### 第 4 关 · 八线程齐飞:SIMD 时刻

数据通路 ×8:每线程独享寄存器堆与 ALU,同 PC 锁步推进,加 `%blockIdx/%blockDim/%threadIdx` 三个只读寄存器。**通关**:同一个 matadd 换成 `.threads 8`,每线程算一个元素;trace 里 8 线程齐头并进,周期数再记一笔。
**撞墙**:想跑更真实的内核(矩阵乘法),分支与"所有线程同 PC"的假设开始相互牵扯。

### 第 5 关 · 手写 matmul

不看 README 里的答案,自己用这 11 条指令写出 2×2 matmul:行/列地址计算 + k 循环累加。**通关**:结果正确。
**附加挑战(强烈推荐)**:故意写一个让线程分道扬镳的内核(如 `if threadIdx 为偶数走 A 路否则走 B 路`),观察并推理"所有线程同 PC"假设如何被打破 —— 记录它为什么跑不了,这就是 branch divergence 的原始形态。
**撞墙**:到现在为止,内存一直零延迟、带宽无限 —— 太理想了。

### 第 6 关 · 内存变慢之后

给数据内存加上延迟与有限带宽;数据通路重构为 FETCH → DECODE → REQUEST → WAIT → EXECUTE → UPDATE 六阶段;LSU 握手、内存控制器按通道限流。**通关**:带真实内存约束重跑 matadd,结果仍正确,且能完整讲出一条 `LDR` 的生命周期;周期数暴涨,如实记入性能日记。
**aha**:GPU 的一切调度艺术,都是在跟内存延迟抢时间。
**撞墙**:单核在 WAIT 里干等,而 ALU 和寄存器堆其实很便宜 —— 为什么不多堆几个核?

### 第 7 关 · 多核!

加设备控制寄存器(DCR)、dispatcher(block 分发)、N 个计算核。**通关**:跑 `.threads 16` 的 matadd(或 2×4 matmul),block 被派发到多个核,trace 可见调度过程,结果正确,性能日记再记一笔。
**撞墙**:现在你有一台完整的 tiny-gpu 了 —— 和原版还有差距吗?真实 GPU 还做了什么?

### 第 8 关 · 对答案,越级挑战

① 逐文件对照自己的实现与原版(`diff` + 笔记,此时读原版应该很轻松);② 读原版 README 的 Advanced Functionality:多级缓存与 shared memory、memory coalescing、pipelining、warp scheduling、branch divergence、barrier;③ 挑一个做成实验(建议从 naive 指令缓存或 memory coalescing 入手),目标只有一个:让性能日记里的数字变小。**通关**:完整对照笔记 + 一个让周期数下降的实验。

## 每关的节奏

1. 带着本关目标写硬件/内核(不翻答案)
2. 写 cocotb 测试,跑通
3. 打开 trace,看机器在想什么
4. 对照 `tiny-gpu/` 原版找差距,写 `notes/level-N.md`
5. `git tag level-N` —— git 历史就是通关存档

## 性能日记

同一个 matadd,不同硬件形态下的周期数(学习期间最看重的数字):

| 关卡 | matadd 周期数 | 硬件形态 |
| --- | --- | --- |
| 原版(参考答案) | **178** | tiny-gpu 原版:2 核 × 每核 4 线程 + 4 通道异步数据内存 |
| 第 3 关 | 待填 | 单线程 + 理想内存 |
| 第 4 关 | 待填 | 8 线程 + 理想内存 |
| 第 6 关 | 待填 | 8 线程 + 真实内存延迟/带宽 |
| 第 7 关 | 待填 | 多核 + 真实内存 |
| 第 8 关 | 待填 | 多核 + 真实内存 + 我的优化 |

## 环境准备(第 0 关用)

```bash
# iverilog(Ubuntu/Debian)
sudo apt install iverilog

# sv2v(SystemVerilog → Verilog 转换器)
#    从 https://github.com/zachjs/sv2v/releases 下载,解压后放入 $PATH

# cocotb:必须装 1.x!原版 Makefile 依赖 cocotb 1.x 的 `cocotb-config --prefix`,
# 该参数在 cocotb 2.0 已移除(踩坑 2026-11-26:装了 2.1.0,make 报
# "cocotb-config: error: unrecognized arguments: --prefix")
uv sync                           # 按 pyproject.toml + uv.lock 重建 .venv(依赖已锁 1.8.1)

# 跑仿真:Makefile 运行期要在 PATH 里找到 cocotb-config,先激活 venv
source .venv/bin/activate
cd tiny-gpu && mkdir -p build
make test_matadd   # 矩阵加法内核仿真,日志在 test/logs/log_*.txt
```

自己的 `gpu/` 工程用同一套工具链,Makefile 与测试骨架可以到第 1 关时再从原版"偷师"。

## 通关进度

- [ ] 第 0 关 · 看清终点
- [ ] 第 0.5 关 · 语言地基:换脑子,不背语法
- [ ] 第 1 关 · 点亮:一台只会算术的机器
- [ ] 第 2 关 · 让它会转弯,它成了计算机
- [ ] 第 3 关 · 给它记忆:第一个真内核
- [ ] 第 4 关 · 八线程齐飞:SIMD 时刻
- [ ] 第 5 关 · 手写 matmul
- [ ] 第 6 关 · 内存变慢之后
- [ ] 第 7 关 · 多核!
- [ ] 第 8 关 · 对答案,越级挑战

## 进度日志

| 日期 | 事项 |
| --- | --- |
| 2026-11-26 | 添加 tiny-gpu 为 submodule,制定通关地图 |
| 2026-11-26 | 环境踩坑:cocotb 2.1.0 与原版 Makefile 不兼容(`--prefix` 已移除),venv 降级至 1.8.1;原版 matadd 仿真跑通(178 周期) |
| 2026-11-26 | pyproject.toml 收尾:依赖锁定 `cocotb==1.8.1`,改用 `uv sync` 重建环境(uv.lock 入库,可复现) |

## 参考

- [tiny-gpu 仓库](https://github.com/adam-maj/tiny-gpu)(本仓库 submodule,即"参考答案")
- [Miaow](https://github.com/VerticalResearchGroup/miaow)、[VeriGPU](https://github.com/hughperkins/VeriGPU) —— 更完整的开源 GPU,通关后的下一站
