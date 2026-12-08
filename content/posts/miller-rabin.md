---
title: "Miller–Rabin 最小合数见证的显式常数、渐近界与降阶条件"
description: "结合现代解析数论显式估计、局部乘法群结构、无浮点计算验证与 Lean 4 算术归约，推导强 Miller–Rabin 测试在 GRH 下的显式界 (4/9)log²n、全体奇合数渐近界 1523/4500、半素数渐近界 0.190375，以及无条件降阶族与有限区间尖锐常数。"
date: 2026-12-08
tag: "密码学 · 理论"
tags:
  - "数论"
---

## 引言

设 $n \ge 9$ 为奇合数，并分解 $n - 1 = 2^s d$，其中 $s \ge 1$，$d$ 为奇数。给定整数底数 $a \in \{2, 3, \dots, n - 1\}$，若 $a^d \equiv 1 \pmod n$，或存在 $0 \le j < s$ 满足 $a^{2^j d} \equiv -1 \pmod n$，则称 $a$ 通过 $n$ 的强 Miller–Rabin 测试。否则称 $a$ 为 $n$ 的一个强见证（strong witness）。不与 $n$ 互素的底数不可能在模 $n$ 下取到 $\pm 1$，因此自动计为见证。我们记奇合数 $n$ 的最小强见证为

$$
W(n) := \min\{a \in \mathbb{Z} : 2 \le a < n,\ a \text{ 为 } n \text{ 的强见证}\}.
$$

文中对数 $\log$ 均指自然对数，$\mathrm{GRH}$ 专指 Dirichlet $L$-函数的广义黎曼猜想。记 $v_2(m)$ 为整数 $m$ 的 $2$-进赋值，$\operatorname{ord}_p(a)$ 为 $a \bmod p$ 在乘法群 $\mathbf{F}_p^\times$ 中的阶。

在 $\mathrm{GRH}$ 假设下，Miller [1976] 证明 $W(n) = O(\log^2 n)$，Bach [1] 进一步确立了经典显式界 $W(n) \le 2\log^2 n$。此后关于字符非剩余与乘法子群逃逸的显式与渐近估计取得了多项改进，特别是 Lamzouri–Li–Soundararajan [5] 与 Carneiro–Milinovich–Quesada-Herrera–Ramos [3] 的工作；而在无条件方向，费马商与光滑数计数也有了更精细的界 [2, 4, 6]。将这些结果组合并作用到强测试诱导的局部子群上，可以得到下表中的五项结论。

| 适用范围 | 假设 | 结论 |
| --- | --- | --- |
| 全体奇合数 $n \ge 9$ | $\mathrm{GRH}$ | $W(n) \le \tfrac{4}{9}\log^2 n$，且该范围内存在素数见证 |
| 奇合数 $n \to \infty$ | $\mathrm{GRH}$ | $\limsup_{n\to\infty} W(n)/\log^2 n \le 1523/4500 \approx 0.338444$ |
| 奇半素数 $n = pq \to \infty$（$p < q$） | $\mathrm{GRH}$ | $\limsup W(pq)/\log^2(pq) \le 0.7615/4 = 0.190375$ |
| 含平方因子奇合数（$\exists\, p,\ p^2 \mid n$） | 无条件 | 对任意固定 $\delta > 0$，$W(n) \ll_\delta (\log n)^{5977/3276 + \delta}$（完整发表证明给出 $463/252 + \delta$） |
| $9 \le n \le \psi_{13} = 3317044064679887385961981$ | 无条件 | $W(n) \le (2/\log^2 9)\log^2 n$，且在 $n = 9$ 取等 |

前三行是将上述已发表定理应用于局部乘法群所得的推论，本文不主张这些组合推论的首创性。第一行给出对所有奇合数普遍适用的显式搜索截止值。第二、三行则是渐近上极限；从 $W(9) = 2$ 立即可见，任何覆盖全体奇合数的显式常数都不可能小于 $2/\log^2 9 \approx 0.414268$。

## 一、强测试诱导的局部代数约束

强 Miller–Rabin 测试看似只检验若干模 $n$ 幂次，但它把通过测试的底数牢牢限制在模素因子或其乘积的真子群之中。

**引理 1.1（公共 **$2$**-进赋值与费马同余）。** 设 $n$ 为奇合数且 $n - 1 = 2^s d$（$d$ 为奇数）。若整数 $a$ 通过 $n$ 的强测试，则 $\gcd(a, n) = 1$ 且 $a^{n-1} \equiv 1 \pmod n$。此外，记 $u_p := v_2(\operatorname{ord}_p(a))$，则所有素因子 $p \mid n$ 取相同的 $u_p$：若 $a^d \equiv 1 \pmod n$，则全体 $u_p = 0$；若 $a^{2^j d} \equiv -1 \pmod n$（$0 \le j < s$），则全体 $u_p = j + 1$。

*证明。* 无论 $a$ 落在哪个分支，反复平方至指数 $2^s d = n - 1$ 必得 $a^{n-1} \equiv 1 \pmod n$，从而 $a$ 为 $\mathbb{Z}/n\mathbb{Z}$ 中的单位。对任一奇素因子 $p \mid n$，若 $a^d \equiv 1 \pmod p$，则 $\operatorname{ord}_p(a)$ 整除奇数 $d$，必有 $u_p = 0$。若 $a^{2^j d} \equiv -1 \pmod p$，因 $p$ 为奇素数故 $-1 \not\equiv 1 \pmod p$，于是 $\operatorname{ord}_p(a)$ 整除 $2^{j+1} d$ 而不整除 $2^j d$；结合 $d$ 为奇数即得 $u_p = j + 1$。$\square$

**引理 1.2（双素因子诱导的非平凡二次特征）。** 设 $p, q$ 为奇合数 $n$ 的两个不同素因子，记 $t_p := v_2(p - 1)$ 与 $t_q := v_2(q - 1)$。那么存在模数 $m \in \{p, q, pq\}$ 的非平凡二次 Dirichlet 特征 $\chi \pmod m$，使得所有通过 $n$ 强测试的底数 $a$ 均满足 $\chi(a) = 1$。

*证明。* 乘法群 $\mathbf{F}_p^\times$ 为 $p - 1$ 阶循环群，因此对任意 $p \nmid a$，勒让德符号 $(a/p) = -1$ 当且仅当 $u_p = t_p$。由引理 1.1，每个通过底数满足 $u_p = u_q \le \min(t_p, t_q)$。

若 $t_p < t_q$，则 $u_q = u_p \le t_p < t_q$，不可能取到 $u_q = t_q$；因此每个通过底数都满足 $(a/q) = 1$，取 $m = q$ 与 $\chi(\cdot) = (\cdot/q)$ 即可（$t_q < t_p$ 时交换 $p, q$）。若 $t_p = t_q$，则 $u_p = t_p$ 与 $u_q = t_q$ 等价，于是 $(a/p)(a/q) = 1$；由中国剩余定理，乘积特征 $\chi(\cdot) = (\cdot/p)(\cdot/q)$ 是模 $m = pq$ 的非平凡本原二次特征。$\square$

必须注意，引理 1.2 给出的是一个**包含**所有通过底数的乘法子群 $\ker\chi \subsetneq (\mathbb{Z}/m\mathbb{Z})^\times$，而通过强测试的底数集合本身未必对乘法封闭。以 $\psi_{13} = 3317044064679887385961981$ 为例，底数 $2$ 与 $11$ 均在第 $j = 1$ 轮满足 $a^{2d} \equiv -1 \pmod{\psi_{13}}$ 而通过测试，但乘积 $22$ 满足 $22^{2d} \equiv 1$ 且 $22^d \not\equiv \pm 1 \pmod{\psi_{13}}$，反而成为 $\psi_{13}$ 的最小整数见证（最小素数见证为 $43$）。

## 二、全局显式界：$W(n) \le \frac{4}{9}\log^2 n$

**定理 2.1（显式条件界）。** 假设 $\mathrm{GRH}$ 成立。每个奇合数 $n \ge 9$ 都存在素数强见证 $\ell \le B(n) := \frac{4}{9}\log^2 n$，特别地 $W(n) \le \frac{4}{9}\log^2 n$。

下面按 $n$ 的范围与素因子结构分四种情形证明。论证中用到的因子分解仅用于确立见证的存在性；实际执行素性检测时只需直接枚举不超过 $B(n)$ 的素底数。

### 情形 1：有限起点 $9 \le n \le 9\,000\,000$

我们在区间 $[9, 9\,000\,000]$ 内用埃拉托斯特尼筛定位了全部 $3\,897\,511$ 个奇合数并保留真因子，逐项求出最小强见证 $w = W(n)$，再通过按指数直接模幂独立复核。枚举结果显示 $w$ 仅取 $2, 3, 5$ 三个素数值，频次分别为 $3\,897\,361$、$143$ 与 $7$。

为了杜绝浮点舍入误差，对每对 $(n, w)$ 取最小正整数 $k = 1 + \lfloor\sqrt{(w - 1)/2}\rfloor$ 使 $w \le 2k^2$，并在纯整数算术下逐项检验 $9^k \le n$。全部样本均通过该检验，由此推出 $\log n \ge k\log 9$ 以及 $w/\log^2 n \le 2/\log^2 9$。又因为泰勒级数 $\log 3 = 2\sum_{m=0}^{\infty} \frac{1}{(2m+1)2^{2m+1}}$ 仅取前两项便给出 $\log 3 > 1 + 1/12 = 13/12$，我们有 $\log 9 = 2\log 3 > 13/6$，继而 $\log^2 9 > 169/36 > 9/2$，最终严格得到 $2/\log^2 9 < 4/9$。

这一有限起点将剩余证明归约到 $n > 9\,000\,000$。在此范围内 $B(n) > \frac{4}{9}\log^2(9\times 10^6) > 113.9 > 100$。

### 情形 2：存在素数 $p$ 使 $p^2 \mid n$

若底数 $a$ 通过 $n$ 的强测试，由引理 1.1 有 $\gcd(a, p) = 1$ 且 $a^{n-1} \equiv 1 \pmod{p^2}$。因此 $a$ 在 $(\mathbb{Z}/p^2\mathbb{Z})^\times$ 中的阶同时整除 $n - 1$ 与 $\varphi(p^2) = p(p - 1)$。由于 $p \mid n$ 推出 $p \nmid (n - 1)$，该阶必整除 $p - 1$，从而 $a$ 必落入子群 $U_p := \{x \in (\mathbb{Z}/p^2\mathbb{Z})^\times : x^{p-1} \equiv 1 \pmod{p^2}\}$。

当 $p = 3$ 时，$2^2 = 4 \not\equiv 1 \pmod 9$，直接取素见证 $\ell = 2 < B(n)$。当 $p \ge 5$ 时，Granville 的显式费马商上界（见 Bourgain–Ford–Konyagin–Shparlinski [2, 式 (2)]）保证存在正整数 $a \le \log^2 p$ 使 $a^{p-1} \not\equiv 1 \pmod{p^2}$。对一切 $p \ge 5$ 均有 $\log^2 p < p < n$，因此最小此类正整数 $\ell_p$ 自动与 $p$ 互素且落在 $[2, p - 1]$。又因 $U_p$ 对乘法封闭，最小逃逸元 $\ell_p$ 必为素数。由 $p^2 \mid n$ 知 $\log p \le \frac{1}{2}\log n$，故 $\ell_p \le \log^2 p \le \frac{1}{4}\log^2 n < B(n)$。

### 情形 3：$n$ 无平方因子且至少有三个不同素因子

取 $n$ 最小的两个素因子 $p < q$，其余至少还有一个素因子 $r > q$，于是 $(pq)^3 < (pqr)^2 \le n^2$，即 $pq < n^{2/3}$。由引理 1.2，存在模数 $m \in \{p, q, pq\}$（故 $m < n^{2/3}$）的非平凡二次特征 $\chi \pmod m$，且所有通过底数均落入 $H := \ker\chi \subsetneq (\mathbb{Z}/m\mathbb{Z})^\times$。按 $m$ 的大小与素性分三支处理：

- 当 $m \ge 3000$ 时，若 $m$ 含有小于 $\log^2 m$ 的素因子 $\ell$，因 $m \mid n$ 且 $\ell < \log^2 m < B(n) < n$，该素因子即为见证。若 $m$ 无小于 $\log^2 m$ 的素因子，则 Lamzouri–Li–Soundararajan [5, 定理 1.1(2)] 在 $\mathrm{GRH}$ 下给出落在 $H$ 外的素数 $\ell \le \log^2 m < B(n)$，无论 $\ell$ 是否整除 $n$ 均为素见证。
- 当 $m < 3000$ 且 $m = pq$ 为合数时，较小素因子满足 $p < \sqrt{3000}$，即 $p \le 53 < 100 < B(n)$，$p$ 本身即为素见证。
- 当 $m < 3000$ 且 $m$ 为素数时，按引理 1.2 的选取方式，$t_m = v_2(m - 1)$ 严格大于另一奇素因子的 $2$-进赋值，故 $t_m \ge 2$，进而 $4 \mid (m - 1)$ 且 $m \ge 5$。此时 [5, 推论 1.1] 保证模 $m$ 的最小二次非剩余 $\ell$ 满足 $\ell < \log^2 m < B(n)$，而完全积性迫使最小非剩余必为素数。

### 情形 4：$n = pq$ 为两个不同奇素数之积（$p < q$）

由 $n > 9\,000\,000$ 且 $p < q$ 立即得到 $q > 3000$。因为 $n - 1 = p(q - 1) + (p - 1) \equiv p - 1 \pmod{q - 1}$，引理 1.1 表明所有通过底数模 $q$ 必落入真子群

$$
H := \{x \in \mathbf{F}_q^\times : x^{p-1} = 1\}, \qquad |H| = \gcd(p - 1, q - 1) \le p - 1 < q - 1.
$$

若 $q \le p^2$，则 $q^3 \le p^2 q^2 = n^2$，即 $q \le n^{2/3}$。素数 $q > 3000$ 满足 $\log^2 q < q$，自动满足无小素因子条件，因此 [5, 定理 1.1(2)] 直接给出落在 $H$ 外的素数 $\ell \le \log^2 q \le B(n)$（若 $\ell = p$ 则 $\ell \mid n$ 仍为见证）。

余下 $q > p^2$，这一步完全无须 $\mathrm{GRH}$。置 $r := \log p/\log q \in (0, 1/2)$，$L := \log q$，并取光滑度参数 $y := L^{1/(1-r)}$。因 $q > 3000$，有 $L > 8 > e$（故 $\log L > 1$），且 $2 < L < y < L^2 < q$。记 $\Psi(x, y)$ 为不超过 $x$ 且素因子均不超过 $y$ 的正整数个数（含 $1$）。Konyagin–Pomerance 的显式光滑数下界（[2, 引理 5]：对 $x \ge 4$ 且 $x \ge y \ge 2$ 有 $\Psi(x, y) > x^{1 - \log\log x/\log y}$）在 $x = q$ 处给出

$$
\Psi(q, y) > q^{1 - (\log L)/(\log y)} = q^r = p.
$$

因为 $q > y$ 为素数，这 $\Psi(q, y)$ 个 $y$-光滑数全部位于 $[1, q - 1]$ 中且模 $q$ 两两不同。若所有不超过 $y$ 的素数都通过强测试，它们的乘积模 $q$ 将全部落入子群 $H$，与 $|H| \le p - 1 < \Psi(q, y)$ 矛盾。故存在素数见证 $\ell \le y$。

最后检验实数截止值 $y \le B(n)$。注意 $\log n = (1 + r)L$，因此 $B(n) = \frac{4}{9}(1 + r)^2 L^2$。令 $u := \frac{1 - 2r}{2(1 + r)} > 0$，利用 $\log(1 + u) \le u$、$1 - r < 1 + r$ 与 $\log L > 1$，可直接写出不等式链

$$
2\log\frac{3}{2(1 + r)} = 2\log(1 + u) \le \frac{1 - 2r}{1 + r} < \frac{1 - 2r}{1 - r}\log L = \left(2 - \frac{1}{1 - r}\right)\log L.
$$

移项并两边取指数即得 $y < \frac{4}{9}(1 + r)^2 L^2 = B(n)$。四种情形覆盖全部奇合数，定理 2.1 证毕。$\square$

## 三、$\mathrm{GRH}$ 下的渐近常数与半素数精细分析

考察 $n \to \infty$ 时的渐近行为，结合 Fourier 优化与固定核显式公式可以把归一化上极限大幅压低。

**定理 3.1（渐近上界）。** 在 $\mathrm{GRH}$ 下，全体奇合数满足

$$
\limsup_{\substack{n \to \infty \\ n\text{ 为奇合数}}} \frac{W(n)}{\log^2 n} \le \frac{1523}{4500} \approx 0.338444.
$$

若将输入限制在两个不同奇素数的乘积（奇半素数）上，上极限可进一步收紧为

$$
\limsup_{\substack{pq \to \infty \\ 2 < p < q\text{ 素数}}} \frac{W(pq)}{\log^2(pq)} \le \frac{0.7615}{4} = 0.190375.
$$

*证明。* 我们仍将奇合数分为含平方因子、奇半素数与至少三个不同素因子的无平方因子三类，分别估计归一化上极限。

含平方因子的奇合数最先排除：由下文定理 4.1(1)（无须 $\mathrm{GRH}$），此类输入满足 $W(n) = o(\log^2 n)$，归一化上极限为 $0$。

接着处理奇半素数 $n = pq$（$p < q$）。沿用第二节情形 4 中的子群 $H = \{x \in \mathbf{F}_q^\times : x^{p-1} = 1\}$，记其指数为 $h := (q - 1)/\gcd(p - 1, q - 1) > 1$，记 $\ell$ 为 $H$ 外的最小素数，于是 $W(n) \le \ell$。在任意实现 $\limsup W(pq)/\log^2(pq)$ 的半素数序列上，指数 $h$ 必有某条子序列保持有界，或者趋于无穷。

若 $h$ 沿子序列有界，可进一步抽取使 $h \ge 2$ 取固定常值的子序列。此时 $p < q \le h(p - 1) + 1$，故 $\log q / \log n \to 1/2$。当 $h = 2$ 时，循环群 $\mathbf{F}_q^\times$ 中唯一的指数 $2$ 子群就是二次剩余群，Carneiro–Milinovich–Quesada-Herrera–Ramos [3, 推论 7(i)] 给出 $\ell \le (0.7615 + o(1))\log^2 q$，换算到分母 $\log^2 n$ 得上极限不超过 $0.7615/4 = 0.190375$。当 $h \ge 3$ 为固定常数时，Lamzouri–Li–Soundararajan [5, 定理 1.2] 给出的系数 $\alpha(h)$ 满足 $\alpha(3) = 0.7$ 且对 $h \ge 4$ 有 $\alpha(h) = 0.66$，均严格低于 $0.7615$，归一化上极限不超过 $0.7/4 = 0.175$。

若 $q, h \to \infty$，记 $X := \ell - 1$，则所有不超过 $X$ 的素数都在 $H$ 内。若 $X$ 有界或沿子序列满足 $X/\log^2 q \to 0$，所需比值直接趋零；以下沿 $X \to \infty$ 且 $X \gg \log^2 q$ 的子序列论证。这一步需要格外注意极限顺序：不能将增长的 $h \to \infty$ 直接代入 [5, 定理 1.3] 中依赖 $h$ 的参数 $\alpha = \frac{1}{2}\log(2h)$，而应回到 [5, 命题 6.1 与第 6.2 节] **先固定核函数**。

具体地，任取固定常数 $\alpha > 1$，考虑核函数 $K_\alpha(s) := ((e^{\alpha s} - e^{-\alpha s})/s)^2$（在 $s = 0$ 处取连续值 $4\alpha^2$）。对这一固定核，[5, 引理 6.1 与命题 6.1] 中的误差项对模素数 $q$ 的全部特征一致；将在 $H$ 上平凡的 $h$ 个特征求和，得到 [5, 第 6.2 节] 选取 $\alpha = \frac{1}{2}\log(2h)$ 之前的显式不等式：

$$
\left(h(4\alpha - 4 + 4e^{-\alpha}) - 4(e^{\alpha/2} - e^{-\alpha/2})^2\right)\sqrt{X} \le (1 + o_\alpha(1))\,2\alpha(h - 1)\log q.
$$

两边同除以 $h\log q$，先保持 $\alpha > 1$ 固定而令 $q, h \to \infty$。此时 $4(e^{\alpha/2} - e^{-\alpha/2})^2/h \to 0$，从而得到

$$
(4\alpha - 4 + 4e^{-\alpha})\limsup \frac{\sqrt{X}}{\log q} \le 2\alpha.
$$

该不等式对每个固定 $\alpha > 1$ 成立，且左端系数 $4\alpha - 4 + 4e^{-\alpha}$ 恒正。现在令 $\alpha \to \infty$，再两边平方并代入 $\ell = X + 1$，严格得到 $\limsup \ell/\log^2 q \le 1/4$。

随后将分母从 $\log^2 q$ 换为 $\log^2 n$。沿此子序列写 $r := \log p/\log q \in (0, 1)$。在满足 $r < 1/4$ 的子序列上，$q > p^4 > p^2$，第二节情形 4b 的光滑数界给出 $W(n) \le (\log q)^{1/(1-r)} < (\log q)^{4/3} = o(\log^2 n)$，上极限为 $0$。在满足 $r \ge 1/4$ 的子序列上，$\log q/\log n = 1/(1 + r) \le 4/5$，上极限至多为 $\frac{1}{4}\cdot(4/5)^2 = 4/25 = 0.16$。综合 $h$ 有界与 $h \to \infty$ 两类子序列，奇半素数的归一化上极限不超过 $\max\{0.7615/4,\ 4/25\} = 0.190375$。

最后考虑至少有三个不同素因子的无平方因子奇合数。引理 1.2 给出模数 $m \le n^{2/3}$ 的非平凡二次特征 $\chi \pmod m$，使得任何满足 $\chi(a) = -1$ 或 $\gcd(a, n) > 1$ 的底数都是见证。Carneiro 等 [3, 定理 6 与推论 7(i)] 对合数模数的非主特征同样适用，给出模 $m$ 最小特征非剩余 $n_\chi \le (0.7615 + o(1))\log^2 m$（$m \to \infty$）。若 $m$ 有界则 $n_\chi$ 有界、比值趋零；若 $m \to \infty$，由 $m \le n^{2/3}$ 得

$$
\limsup \frac{W(n)}{\log^2 n} \le 0.7615 \cdot \frac{4}{9} = \frac{1523}{4500} \approx 0.338444.
$$

合并三类输入即得定理 3.1。$\square$

上述证明也把 $1523/4500$ 的真正瓶颈定位到了一个很窄的结构族。当 $n$ 有四个及以上不同素因子 $p_1 < p_2 < p_3 < p_4 \le \cdots$ 时，$(p_1 p_2)^2 < p_1 p_2 p_3 p_4 \le n$ 迫使 $m \le p_1 p_2 < n^{1/2}$，系数退回到 $0.190375$。对三个素因子 $n = p_1 p_2 p_3$，本方法的上界要逼近 $1523/4500$，必须同时要求 $\log p_i = (\frac{1}{3} + o(1))\log n$（$i = 1, 2, 3$）以及三个 $2$-进赋值 $v_2(p_i - 1)$ 完全相等；否则要么最小两素因子之积显著小于 $n^{2/3}$，要么可挑出赋值不同的一对而退化为单素数模数 $m = p_j = n^{1/3 + o(1)}$（对应系数仅 $0.7615/9 \approx 0.0846$）。是否存在实际输入序列达到这一系数仍待研究。

## 四、超越平方对数阶：无条件降阶族与条件缺口

仅假设 $\mathrm{GRH}$ 时，本框架对全体奇合数得到的对数指数仍为 $2$。不过在两个具体的结构族上可以无条件突破平方对数阶，而在附加临界线辐角猜想时可将降阶推广至全体奇合数。

**定理 4.1（降阶条件）。**

1. 若奇合数 $n$ 含有素数平方因子 $p^2 \mid n$，则对任意固定 $\delta > 0$，无须 $\mathrm{GRH}$ 即有
   $$
   W(n) \ll_\delta (\log n)^{463/252 + \delta} \qquad \left(\frac{463}{252} \approx 1.8373,\ \text{可取固定指数 } 1.84\right),
   $$

   此界仅依赖 Bourgain–Ford–Konyagin–Shparlinski [2, 定理 1] 在 *Michigan Mathematical Journal* 发表的完整证明。若进一步采用 Shkredov–Solodkova–Vyugin [6, 定理 28]（预印本中标作 *Sketch of the proof*），指数可改进至 $5977/3276 + \delta$（$5977/3276 \approx 1.8245$，可取固定指数 $1.83$）。
1. 对任意固定 $\eta > 0$，若奇半素数 $n = pq$ 满足 $q \ge p^{2 + \eta}$，则无须 $\mathrm{GRH}$ 即有 $W(n) \le (\log q)^{(2 + \eta)/(1 + \eta)} < (\log n)^{(2 + \eta)/(1 + \eta)}$（对足够大的 $n$），其指数严格小于 $2$。
1. 在 $\mathrm{GRH}$ 之上附加 Carneiro 等 [3, 附录 A 猜想 14]（关于 Dirichlet $L$-函数临界线辐角 $S(t, \chi)$ 的增长估计）时，全体无平方因子奇合数满足 $W(n) = O(\log n (\log\log n)^3)$；与 (1) 合并后，全体奇合数满足 $W(n) = O((\log n)^{1.83})$（仅依赖完整发表文献 [2] 则为 $O((\log n)^{1.84})$）。

*证明。* 含平方因子情形由第二节情形 2 已归约到模 $p^2$ 的最小非零费马商底数 $\ell_p$。直接代入 [2, 定理 1] 的 $\ell_p \le (\log p)^{463/252 + o(1)}$ 或 [6, 定理 28] 的 $\ell_p \le (\log p)^{5977/3276 + o(1)}$，配合 $p \le \sqrt{n}$ 并将有界素数 $p$ 吸收进隐含常数，即得第一项结论。

不平衡半素数 $q \ge p^{2 + \eta}$ 等价于 $r = \log p/\log q \le 1/(2 + \eta)$，因此 $1/(1 - r) \le (2 + \eta)/(1 + \eta) < 2$，代入第二节情形 4b 的光滑数界 $W(n) \le (\log q)^{1/(1-r)}$ 立即成立。

至于全体奇合数，任何无平方因子奇合数都由引理 1.2 诱导模数 $m \le n$ 的非平凡二次特征 $\chi \pmod m$。在 $\mathrm{GRH}$ 与猜想 14 同时成立时，[3, 推论 15] 给出 $n_\chi \ll \log m (\log\log m)^3 \le \log n (\log\log n)^3$（$m$ 有界时 $n_\chi$ 一致有界）。再与 (1) 中的非无平方因子输入合并，即得第三项结论。$\square$

## 五、有限区间尖锐无条件界、数值验证

### 1. 截至 $\psi_{13}$ 的无条件尖锐界

记 $\psi_{13} := 3\,317\,044\,064\,679\,887\,385\,961\,981$，其素因子分解为 $1\,287\,836\,182\,261 \times 2\,575\,672\,364\,521$。

**命题 5.1。** 无须任何未证猜想，对所有满足 $9 \le n \le \psi_{13}$ 的奇合数 $n$ 均有

$$
W(n) \le \frac{2}{\log^2 9}\log^2 n \approx 0.414268\,\log^2 n.
$$

这一不等式在 $n = 9$ 处取等（$W(9) = 2$）。

*证明。* 区间 $[9, 9\,000\,000]$ 已由第二节情形 1 的全枚举与整数证书 $9^k \le n$ 认证完毕。对 $9\,000\,000 < n < \psi_{13}$，Sorenson–Webster [7, 定理 1.1] 证明 $\psi_{13}$ 是通过前 $13$ 个素底数（$2, 3, \dots, 41$）的最小奇合数，因此该区间内的每个奇合数都满足 $W(n) \le 41$。由于 $n > 9\,000\,000 > 59\,049 = 9^5$，有 $\log n/\log 9 > 5$，故 $W(n) \le 41 < 50 = 2 \cdot 5^2 < (2/\log^2 9)\log^2 n$。最后在端点 $\psi_{13}$ 处逐一核查整数底数 $2$ 至 $22$，测得 $W(\psi_{13}) = 22 < 41$，不等式依然严格成立。$\square$

命题 5.1 完整覆盖了全部 $65$ 至 $81$ 位整数以及 $82$ 位区间直至 $\psi_{13}$。同时 $W(9) = 2$ 说明任何适用于全体奇合数的显式常数都不可能低于 $2/\log^2 9 \approx 0.414268$，定理 2.1 中的显式常数 $4/9 \approx 0.444444$ 与这一必要下限之间仅差约 $0.03018$。

### 2. 数值实验与 128 位搜索开销对比

下表汇总了基于纯 Python 标准库复现的主要数值证书（含无浮点整数验证、Wieferich 素数平方与 Sorenson–Webster 强伪素数）：

| 实验输入 | 覆盖范围或因子证据 | 实测结果 |
| --- | --- | --- |
| $9 \le n \le 9\,000\,000$ | 全部 $3\,897\,511$ 个奇合数（筛法给真因子 + 独立模幂复核） | $W = 2$：$3\,897\,361$ 个；$W = 3$：$143$ 个；$W = 5$：$7$ 个 |
| $1093^2,\ 3511^2$ | 两个底数 $2$ 的 Wieferich 素数之平方 | 两例均有 $q_p(2) = 0$ 且 $W = 3$ |
| $101 \times 65537$ | $\gcd(100, 65536) = 4$ | $2^0, 2^1, \dots, 2^{16} \bmod 65537$ 给出 $17$ 个互异剩余类，强迫 $W = 2$ |
| $\psi_{12} = 399165290221 \times 798330580441$（79 位） | 已知因子 + 逐底数核验 | $W(\psi_{12}) = 14$ |
| $\psi_{13} = 1287836182261 \times 2575672364521$（82 位） | 已知因子 + 逐底数核验 | $W(\psi_{13}) = 22$，最小素数见证为 $43$ |

对 $128$ 位整数（$n < 2^{128}$），确定性判定合数只需枚举素底数。按经典 Bach 界 $2\log^2 n$，搜索截止值为 $15\,743$，最坏情况需检验 $1\,836$ 个素底数；按定理 2.1 的 $\frac{4}{9}\log^2 n$（使用 $\log 2 = 2\operatorname{artanh}(1/3)$ 级数截断加余项的精确有理数上界向外取整），搜索截止值降至 $3\,498$，最坏情况仅需检验 $488$ 个素底数，模幂调用次数缩减约 $3.76$ 倍。

## 参考文献

1. E. Bach, *Explicit bounds for primality testing and related problems*, Math. Comp. **55** (1990), no. 191, 355–380.
1. J. Bourgain, K. Ford, S. V. Konyagin, and I. E. Shparlinski, *On the divisibility of Fermat quotients*, Michigan Math. J. **59** (2010), no. 2, 313–328. ([PDF](https://ford126.web.illinois.edu/wwwpapers/FermatQuot.pdf))
1. E. Carneiro, M. B. Milinovich, E. Quesada-Herrera, and A. P. Ramos, *Fourier optimization, the least quadratic non-residue, and the least prime in an arithmetic progression*, arXiv:2404.08380v2 (2025). ([PDF](https://arxiv.org/pdf/2404.08380v2))
1. A. Granville, *On pairs of coprime integers with no large prime factors*, Expo. Math. **9** (1991), 335–350. ([PDF](https://dms.umontreal.ca/~andrew/PDF/Smooth2.pdf))
1. Y. Lamzouri, X. Li, and K. Soundararajan, *Conditional bounds for the least quadratic non-residue and related problems*, Math. Comp. **84** (2015), 2391–2412; corrigendum arXiv:1309.3595v3 (2016). ([PDF](https://arxiv.org/pdf/1309.3595v3))
1. I. D. Shkredov, E. V. Solodkova, and I. V. Vyugin, *Intersections of multiplicative subgroups and Heilbronn's exponential sum*, arXiv:1302.3839v3 (2015). ([PDF](https://arxiv.org/pdf/1302.3839v3))
1. J. P. Sorenson and J. Webster, *Strong pseudoprimes to twelve prime bases*, Math. Comp. **86** (2017), no. 304, 985–1003; arXiv:1509.00864. ([PDF](https://arxiv.org/pdf/1509.00864))
