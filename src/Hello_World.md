# 第二章习题

2.2 设 $X_1, X_2$ 独立同分布，其共同密度函数为

$$
p(x; \theta) = k\theta^k x^{-(k+1)}, \quad x > \theta, \quad \theta > 0, \quad k > 2已知.
$$

(1) 证明 $T_1 = \frac{k-1}{2k}(x_1+x_2)$ 和 $T_2 = \frac{2k-1}{2k}\min(x_1,x_2)$ 都是 $\theta$ 的无偏估计；

(2) 计算 $T_1$ 和 $T_2$ 的均方误差并进行比较；

(3) 证明：在均方误差意义下，在形如 $T_c = c\min(x_1, x_2)$ 的估计中，$c = \frac{2k-2}{2k-1}$ 时最优；

(4) 如果 $1 < k \le 2$，则 $T_1$ 的方差为无穷大而 $T_2$ 的方差有限；如果 $k=1$，你用什么估计？


2.14 设 $X_1,\cdots,X_n$ 是来自 $N(\theta,1)$ 的一个样本，令 $g(\theta)=Pr(X_1 \leqslant 0)$，试求 $g(\theta)$ 的 UMVUE.


2.24 对 Poisson 分布 $P(\theta)$，

(1) 求 $I(\theta)$；

(2) 求 $I\left(\frac{1}{\theta}\right)$；

(3) 找一个函数 $g(\cdot)$，使 $g(\theta)$ 的 Fisher 信息与 $\theta$ 无关。


2.34 设 $X_1,\cdots,X_n$ 是来自 $N(0,\sigma^2)$ 的一个样本.

(1) 利用二阶矩构造 $\sigma^2$ 的矩估计，进而给出 $\sigma$ 的矩估计 $\hat{\sigma}_1$；

(2) 证明 $E_\sigma|X_1| = \sigma\sqrt{\frac{2}{\pi}}$. 由此给出 $\sigma$ 的另一矩估计 $\hat{\sigma}_2$；

(3) 比较 $\hat{\sigma}_1$ 和 $\hat{\sigma}_2$ 的 MSE，解释比较结果.


2.35 设 $X_1,\cdots,X_n$ 为独立同分布变量，$0<\theta<1$，

$$
Pr(X_1 = -1) = \frac{1-\theta}{2}, \quad Pr(X_1 = 0) = 1/2
$$

$$
Pr(X_1 = 1) = \frac{\theta}{2}
$$

(1) 求 $\theta$ 的 MLE $\hat{\theta}_1$ 并问 $\hat{\theta}_1$ 是否是无偏的；

(2) 求 $\theta$ 的矩估计 $\hat{\theta}_2$；

(3) 计算 $\theta$ 的无偏估计的方差的 C-R 下界.


2.44 $X_1,\cdots,X_n$ 是来自 $N(\theta,a\theta^2)$ 的一个样本，$\theta>0$ 未知，$a>0$ 已知.

(1) 计算 $\theta$ 的 MLE 并求其渐近分布；

(2) 对什么 $a$ 值，$\overline{X}$ 的渐近效超过 0.9?



2.49 设 $X_1,\cdots,X_n$ 独立同分布，$X_1$ 的密度函数为 $kx^{k-1}/\theta^k, 0<x<\theta, k>0$ 已知，$\theta>0$ 未知。试在尺度变换下求 $\theta$ 的最优同变估计。


2.51 设 $X_1,\cdots,X_n$ 是来自密度函数为 $\frac{1}{2\sigma}\exp\{-|x_i|/\sigma\}$ 的双指数分布的一个样本，$\sigma>0$ 是未知参数，试在尺度变换下求 $\sigma$ 的最优同变估计。
