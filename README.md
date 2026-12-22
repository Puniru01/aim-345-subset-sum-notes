# Subset sums with linear support and a reduction to cyclic groups

**AIM #345 子集和研究笔记** · Puniru · 预印稿 v1.0 · 2026-12-22

[英文论文](paper.pdf) · [LaTeX 源码](paper.tex) · [核验记录](verification/README.md) · [引用信息](CITATION.cff) · [本轮论文索引](INDEX.md)

## 原题与进展

对一个实数列表，每个位置都独立地以一半概率被选入。记 N 为不同子集和的个数，ρ 为单个和的最大概率。[AIM #345](https://github.com/MColbrook/AIM/blob/main/problems/345-subset-sum-support-concentration.md) 问的是 **Nρ² ≤ 1** 对所有有限实数列表是否成立。

权重可以重复。例如列表 (1, 1) 有四种选法，三个不同的和 0、1、2，概率依次为 1/4、1/2、1/4，故 Nρ² = 3/4。我们另研究一个加强猜想，要求非全零列表满足 Nρ² ≤ 3/4，且只有删零后恰剩两个绝对值相等的权重时取等号。**本文没有解决这两个一般问题。**

## 线性支撑下能达到多高的峰值

删去零项，以 n 表示余下的位置数，令 n 趋于无穷。对固定有限实数 C ≥ 1，[定理 1](paper.pdf#page=2) 区分两个问题。

- **固定密度**。要求 N/n → C，求 √n ρ 的最大上极限 A(C)。这时 Nρ² 的最大上极限是 C A(C)²。
- **密度上限**。只要求 N/n 的上极限不超过 C，直接求 Nρ² 的最大上极限 B(C)。密度可以取更小的值。

两者都能由至多 ⌈C⌉ − 1 个位置组成的有限模型求出，且存在达到上界的序列。取 c = √(2/π)，前两个区间的答案为

| 密度范围 | A(C) |
|---|---|
| 1 ≤ C ≤ 2 | c / √(3C − 2) |
| 2 ≤ C ≤ 3 | c / 2 |

例如 C = 2 时，固定密度的最优分数是 1/π。若只限制上限，取全部权重为 1，密度就趋于 1，分数趋于 2/π。

## 有限循环群归约

[定理 3](paper.pdf#page=6) 在所有有限循环群、所有长度的列表上取同样分数的上确界 Q。则所有有限 C 对应的 B(C) 的上确界等于 2Q/π。实数原题等价于 Q 有限，也等价于 Q ≤ π/2。**常数须同时独立于群阶和列表长度。** 这里没有证明这样的统一界。

## 与前人工作的关系

[Jain、Sah 和 Sawhney，问题 1.1 与定理 1.2](https://arxiv.org/pdf/2101.07726#page=2) 研究支撑与反集中之间的权衡。[Li，猜想 1.1 与定理 1.5](https://arxiv.org/pdf/2609.01529#page=3) 给出 Rényi 熵表述与依赖参数的比较。[Carpenter、Defant 和 Kravitz](https://arxiv.org/abs/2605.05498) 研究不同正实数组成的集合，该情形支撑至少按二次增长。本文处理允许重复的列表，给出线性支撑尺度上的精确渐近公式。

## 编译与审阅

在常规 TeX Live 环境中运行两次 `pdflatex -no-shell-escape -halt-on-error paper.tex`。证明无需计算证书。研究、查阅文献、写作和核验使用了 AI 辅助。尚未经外部同行评审或 Lean 形式化，未作全球优先权断言。欢迎在 Issues 补充先例或勘误。

## English summary

We determine the sharp asymptotic concentration of labelled real subset sums for fixed linear support, distinguish exact density from a density cap, and reduce AIM #345 to uniform boundedness over finite cyclic groups. The unrestricted conjecture remains open here. See the [research index](INDEX.md) for related preprints.
