# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s quadratic growth bound with a fixed logarithmic power for a Sidon sequence

## Original statement

    Does there exist an infinite $B_2$ sequence in the printed sense and positive real constants $C$ and $D$ such that
    $$
    a_k<C k^2(\log k)^D
    $$
    for every integer $k\ge2$?

## Source or original work

    Paul Erdős, A Survey of Problems in Combinatorial Number Theory (1980), printed p. 98 (PDF p. 10). The question leading into equation (6). The logarithmic bound is read on indices at least two.

## Definitions and assumptions

    Use the definition on printed page 98. The sequence consists of positive integers with $1\le a_1<a_2<\cdots$. All sums of at most two distinct terms must be different for different choices of terms. Thus the sums $a_i+a_j$ with $i<j$ are pairwise distinct and none equals a single term. The empty sum, if included, is zero. Use the natural logarithm. The lower endpoint is $k=2$, where the logarithmic factor becomes positive. Increasing $C$ absorbs any finite initial segment with $k\ge2$.

## Source attribution

Authors: Paul Erdős

Location: Printed p. 98 (PDF p. 10). The question leading into equation (6). The logarithmic bound is read on indices at least two.

Paul Erdős poses the fixed-logarithmic-power upper bound independently after equation (5). Ruzsa and Cilleruelo reach the smaller recorded counting exponent.

Previous manuscript commit: `498f6a4f23593ded8a4865f333843f570dc2c610`

## 中文题名

Erdős 关于 Sidon 序列的二次乘固定对数幂增长上界

## 中文题面

是否存在一条符合原刊定义的无限 $B_2$ 序列，以及正实常数 $C,D$，使每个整数 $k\ge2$ 都满足
$$
a_k<C k^2(\log k)^D?
$$

## 中文假设

采用印刷第 98 页的定义。数列由正整数组成，且 $1\le a_1<a_2<\cdots$。每种至多选取两个不同项的取法都须给出不同的和。因此，$i<j$ 时的 $a_i+a_j$ 两两不同，且均不等于任何单项。空和若计入，其值为零。 使用自然对数。从 $k=2$ 起，对数因子为正。增大 $C$ 可覆盖 $k\ge2$ 范围内任何有限的起始项。

## 中文来源说明

Paul Erdős，《A Survey of Problems in Combinatorial Number Theory》（1980），印刷第 98 页（PDF 第 10 页）。引出公式 (6) 的提问。对数不等式从下标二开始。

## Mathematical value

The proposition records a single logarithmic power and upper-bound constant for the entire tail.

## 中文价值说明

明确一条序列的整个尾部共用一个固定对数幂和上界常数。
