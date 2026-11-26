# learn-tiny-gpu

用**复现**的方式学习 [tiny-gpu](https://github.com/adam-maj/tiny-gpu) —— 一个用 SystemVerilog 写的、专为学习而生的极简 GPU。

本仓库是一场开卷考试:`tiny-gpu/`(submodule)是参考答案,`gpu/` 是我的作答过程。开卷考试最难的是忍住不翻书。

## 路线哲学

传统读法是"按模块搭积木":先读 `gpu.sv`,再读 `core.sv`,再读 `lsu.sv`……每个文件都读懂了,合上书还是造不出 GPU。本路线换成迭代式:

1. **通关即运行** —— 每一关的出口都是一个跑起来的内核,而不是一份读后感
2. **撞墙驱动** —— 每关收尾都会撞上一堵具体的墙,拆掉它就是下一关的全部内容
3. **一鱼多吃** —— 同一个 matadd 内核会在多个关卡以不同硬件形态重跑,trace 与性能数字的变化,就是理解本身
4. **先答题后对答案** —— tiny-gpu 源码就在 submodule 里。规则:自己卡满 1 小时,才允许看

## 仓库结构

```
.
├── README.md        # 本文件:通关地图与进度
├── gpu/             # 我的复现:一个不断演进的 cocotb + iverilog 工程,从第 1 关起从零搭起
├── notes/           # 每关一篇(level-N.md):目标、做法、trace 观察、与原版的差距、aha 时刻
└── tiny-gpu/        # 原版源码(submodule,参考答案)
```

## 通关地图

### 第 0 关 · 看清终点

跑通原版仿真,知道"通关"长什么样。读 `test/logs/` 里的日志:初始/最终数据内存、逐周期执行 trace。**通关**:能在 trace 里指出一条 `LDR` 从发请求到数据写回寄存器经历了哪些周期。彩蛋:把 `.threads 8` 改成 4 再跑一次,对比 trace 有何不同。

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
| 第 3 关 | 待填 | 单线程 + 理想内存 |
| 第 4 关 | 待填 | 8 线程 + 理想内存 |
| 第 6 关 | 待填 | 8 线程 + 真实内存延迟/带宽 |
| 第 7 关 | 待填 | 多核 + 真实内存 |
| 第 8 关 | 待填 | 多核 + 真实内存 + 我的优化 |

## 环境准备(第 0 关用)

```bash
# iverilog(Ubuntu/Debian)
sudo apt install iverilog

# cocotb(Python 协程仿真框架)
pip3 install cocotb

# sv2v(SystemVerilog → Verilog 转换器)
#    从 https://github.com/zachjs/sv2v/releases 下载,解压后放入 $PATH

# 原版仿真需要 build 目录
cd tiny-gpu && mkdir build
make test_matadd   # 矩阵加法内核仿真,日志在 test/logs/
```

自己的 `gpu/` 工程用同一套工具链,Makefile 与测试骨架可以到第 1 关时再从原版"偷师"。

## 通关进度

- [ ] 第 0 关 · 看清终点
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

## 参考

- [tiny-gpu 仓库](https://github.com/adam-maj/tiny-gpu)(本仓库 submodule,即"参考答案")
- [Miaow](https://github.com/VerticalResearchGroup/miaow)、[VeriGPU](https://github.com/hughperkins/VeriGPU) —— 更完整的开源 GPU,通关后的下一站
