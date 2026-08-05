# CPO总结

## Chapter1:延续TRPO的理论推导

首先，我们令:
$$d_{\pi}(s) = (1-\gamma)\cdot\sum_{t = 0}^{\infty}\gamma^t P(S_{t} = s|\pi)$$

令初始状态分布为 $S_{0} \sim \mu(\cdot)$

接着，我们有:
$$\begin{aligned}
J(\pi) & = \underset{\tau \sim \pi}{E}\big[\sum_{t=0}^{\infty}\gamma^t R(S_{t},A_{t},S_{t+1})\big] \\[2ex]
& = \sum_{t=0}^{\infty}\gamma^t\underset{\tau \sim \pi}{E}\big[R(S_{t},A_{t},S_{t+1})\big] \\[2ex]
& = \sum_{t=0}^{\infty}\gamma^t\sum_{s}P(S_{t} = s|\pi)\underset{a \sim \pi(\cdot|s),s' \sim P}{E}\big[R(s,a,s')\big] \\[2ex]
& = \sum_{s}\frac{1}{1-\gamma}\cdot d_{\pi}(s)\underset{a \sim \pi(\cdot|s),s' \sim P}{E}\big[R(s,a,s')\big] \\[2ex]
& = \frac{1}{1-\gamma}\cdot\underset{s \sim d_{\pi}(\cdot),a \sim \pi(\cdot|s),s' \sim P}{E}\big[R(s,a,s')\big]
\end{aligned}$$

其中 $P$ 是转移概率

特别的，我们有:
$$\begin{equation}
d_{\pi}(s) = (1-\gamma)\mu(s) + \gamma\sum_{s'}d_{\pi}(s')P_\pi(s|s')
\end{equation}$$

如果状态空间有限，我们得到:
$$\begin{equation}
d_{\pi}^T(I - \gamma P_{\pi}) = (1-\gamma)\mu^T
\end{equation}$$

**接着我们可以得到引理一:**

对于任意的函数 $f:S \to R$ ，在状态空间 $S$ 有限下，我们通过式(2)有:
$$d_{\pi}^T(I - \gamma P_{\pi})\cdot f = (1-\gamma)\mu^T\cdot f$$

得到:
$$\begin{equation}
\underset{s \sim d_{\pi}(\cdot)}{E}\big[f(s)\big] - \gamma\underset{s \sim d_{\pi}(\cdot),a \sim \pi(\cdot|s),s' \sim P}{E}\big[f(s')\big] = (1-\gamma)\underset{s \sim \mu(\cdot)}{E}\big[f(s)\big]
\end{equation}$$

因此，我们改造目标函数为:
$$\begin{equation}
J(\pi) = \underset{s \sim \mu(\cdot)}{E}\big[f(s)\big] + \frac{1}{1-\gamma}\cdot\underset{s \sim d_{\pi}(\cdot),a \sim \pi(\cdot|s),s' \sim P}{E}\big[R(s,a,s') + \gamma f(s')- f(s)\big]
\end{equation}$$

这意味着，当我们用神经网络去模拟 $V_{\pi}$ 时，TD-error足够小，我们的近似就足够精确

特别的，我们通过式(1)，通过积分能证明引理一在连续状态空间也成立

**继续我们能得到引理二:**

定义:
$$\begin{equation}
L_{\pi,f}(\pi') = \underset{s \sim d_{\pi}(\cdot),a \sim \pi(\cdot|s),s' \sim P}{E}\big[\big(\frac{\pi'(a|s)}{\pi(a|s)}-1\big)(R(s,a,s') + \gamma f(s') - f(s))\big]
\end{equation}$$

定义:
$$\begin{equation}
\epsilon_{f}^{\pi'} = \max_{s}\big|\underset{a \sim \pi'(\cdot|s),s' \sim P}{E}\big[R(s,a,s') + \gamma f(s') - f(s)\big]\big|
\end{equation}$$

引理二的内容是:
$$\begin{align}
& J(\pi') - J(\pi) \ge \frac{1}{1-\gamma}\big(L_{\pi,f}(\pi') - 2\epsilon_{f}^{\pi'}D_{TV}(d_{\pi'}||d_{\pi})\big) \\[2ex]
& J(\pi') - J(\pi) \le \frac{1}{1-\gamma}\big(L_{\pi,f}(\pi') + 2\epsilon_{f}^{\pi'}D_{TV}(d_{\pi'}||d_{\pi})\big)
\end{align}$$

观察到，如果 $\pi' = \pi$ ,上述上下界严格等于 $J(\pi') - J(\pi)$

See the proof:

我们定义:
$$\delta_{f}(s,a,s') = R(s,a,s') + \gamma f(s') - f(s)$$

定义:
$$\bar\delta_{f}^{\pi}(s) = \underset{a \sim \pi(\cdot|s),s' \sim P}{E}\delta_{f}(s,a,s')$$

因此我们有:
$$J(\pi') - J(\pi) = \frac{1}{1-\gamma}\big(\underset{s \sim d_{\pi'}(\cdot),a \sim \pi'(\cdot|s),s' \sim P}{E}[\delta_{f}(s,a,s')] - \underset{s \sim d_{\pi}(\cdot),a \sim \pi(\cdot|s),s' \sim P}{E}[\delta_{f}(s,a,s')]\big)$$

接着我们有:
$$\underset{s \sim d_{\pi'}(\cdot),a \sim \pi'(\cdot|s),s' \sim P}{E}[\delta_{f}(s,a,s')] = \underset{s \sim d_{\pi'}(\cdot)}{E}\bar\delta_{f}^{\pi'}(s) =\langle d_{\pi'},\bar\delta_{f}^{\pi'}\rangle\ =\ \langle d_{\pi},\bar\delta_{f}^{\pi'}\rangle + \langle d_{\pi'}-d_{\pi},\bar\delta_{f}^{\pi'}\rangle$$

因此我们根据Holder inequation，我们有:
$$|\langle d_{\pi'}-d_{\pi},\bar\delta_{f}^{\pi'}\rangle| \le ||d_{\pi'} - d_{\pi}||_p \cdot ||\delta_{f}^{\pi'}||_q, \quad\text{where }\frac{1}{p} + \frac{1}{q} = 1$$

特别的，我们选择 $p \to 1$ ，因此不等式为:
$$|\langle d_{\pi'}-d_{\pi},\bar\delta_{f}^{\pi'}\rangle| \le 2\cdot D_{TV}(d_{\pi'}||d_{\pi})\cdot\epsilon_{f}^{\pi'}$$

而:
$$<d_{\pi},\delta_{f}^{\pi'}>\ = \underset{s \sim d_{\pi}(\cdot),a \sim \pi'(\cdot|s), s' \sim P}{E}\big[\delta_{f}(s,a,s')\big] = \underset{s \sim d_{\pi}(\cdot),a \sim \pi(\cdot|s), s' \sim P}{E}\big[\frac{\pi'(a|s)}{\pi(a|s)}\delta_{f}(s,a,s')\big]$$

整理这些式子，我们即可证明引理二

特别的，我们选择 $f = V_{\pi'}$ ，我们发现:
$$\epsilon_{V_{\pi'}}^{\pi'} = \max_{s}\big|\underset{a \sim \pi'(\cdot|s)}{E}A_{\pi'}(s,a)\big| = 0$$

则放缩项严格相等，上下界相等

值得说明，上述定理在连续空间上也成立，同样是把求和改为积分即可

但是对于 $d_{\pi'}$ 依然需要化简替代

**接着我们继续得出引理三:**

从式(2)开始，在有限空间下，令 $G = (I - \gamma P_{\pi}^T)^{-1}$， $G' = (1 - \gamma P_{\pi'}^T)^{-1}$， $\Delta^T = P_{\pi'}^T - P_{\pi}^T$ 我们有:
$$G^{-1} - G'^{-1} = \gamma\Delta^T$$

于是得到:
$$G' - G = \gamma G'\cdot \Delta^T \cdot G$$

因此我们有:
$$\begin{equation}
d_{\pi'} - d_{\pi} = (1-\gamma)(G' - G)\mu = \gamma(1-\gamma)G'\cdot \Delta^T \cdot G\mu = \gamma G'\cdot\Delta^T\cdot d_{\pi}
\end{equation}$$

我们想扩展到连续情形，我们从式(1)出发，令 $\delta(s) = d_{\pi'}(s) - d_{\pi}(s)$， $P_{\pi'} - P_{\pi} = \Delta$ 我们有:
$$\begin{align}
\delta(s) & = \gamma \sum_{s'}(\delta(s') + d_{\pi}(s'))P_{\pi'}(s|s') - \gamma \sum_{s'}d_{\pi}(s')(P_{\pi'}(s|s') - \Delta(s|s')) \nonumber \\
& = \gamma\sum_{s'}\delta(s')P_{\pi'}(s|s') + \gamma\sum_{s'}d_{\pi}(s')\Delta(s|s')
\end{align}$$

化简到这

接着先回到有限情形，我们有:
$$||d_{\pi'} - d_{\pi}||_1 \le \gamma ||G'||_1 \cdot ||\Delta^T \cdot d_{\pi}||_1$$

而:
$$||G'||_1 = ||(I - \gamma P_{\pi'})^{-1}||_1 = ||\sum_{t = 0}^{\infty}\gamma^t P_{\pi'}||_1 \le \sum_{t=0}^{\infty}\gamma^t ||P_{\pi'}||_1 = \frac{1}{1-\gamma}$$

接着，我们有:
$$\begin{aligned}
||\Delta^T\cdot d_{\pi}||_1 & = \sum_{s'}|\sum_{s}\Delta^T(s'|s)\cdot d_{\pi}(s)| \\[2ex]
& \le \sum_{s'}\sum_{s}|\Delta^T(s'|s)|d_{\pi}(s) \\[2ex]
& = \sum_{s'}\sum_{s}\big|[P(s'|s,a)\sum_{a}(\pi'(a|s)-\pi(a|s))]\big|d_{\pi}(s) \\[2ex]
& = \sum_{s}\sum_{a}|\pi'(a|s) - \pi(a|s)|d_{\pi}(s) \\[2ex]
& = 2\underset{s \sim d_{\pi}(\cdot)}{E}D_{TV}(\pi'(\cdot|s)||\pi(\cdot|s))
\end{aligned}$$

因此我们有:
$$\begin{equation}
||d_{\pi'} - d_{\pi}||_1 \le \frac{2\gamma}{1-\gamma}\underset{s \sim d_{\pi}(\cdot)}{E}D_{TV}(\pi'(\cdot|s)||\pi(\cdot|s))
\end{equation}$$

该式即为引理三

上式是通过有限状态空间有限推导出来的，同样的，我们也可以通过式(10)推导出来，有:
$$|\delta(s)| \le \gamma \sum_{s'}|\delta(s')|P_{\pi'}(s|s') + \gamma \sum_{s'}d_{\pi}(s')|\Delta(s|s')|$$

接着对 $s$ 积分，我们有:
$$\begin{aligned}
\sum_{s}|\delta(s)| & \le \gamma\sum_{s}\sum_{s'}|\delta(s')P_{\pi'}(s|s') + \gamma \sum_{s}\sum_{s'}d_{\pi}(s')|\Delta(s|s')| \\[2ex]
& = \gamma \sum_{s'}|\delta(s')| + \gamma \sum_{s}\sum_{s'}|P(s|s',a)\sum_{a}(\pi'(a|s')-\pi(a|s'))|d_{\pi}(s')
\end{aligned}$$

同样的，化简之后得到式(11)，这不失为一种更简单的证明办法

紧接着，利用KL散度的不等式进一步化简，我们有:
$$\underset{s \sim d_{\pi}(\cdot)}{E}\big[D_{TV}(\pi'(\cdot|s)||\pi(\cdot|s))\big] \le \underset{s \sim d_{\pi(\cdot)}}{E}\big[\sqrt{\frac{1}{2}D_{{KL}(\pi'(\cdot|s)||\pi(\cdot|s))}}\big] \le \sqrt{\frac{1}{2}\underset{s \sim d_{\pi}(\cdot)}{E}\big[D_{KL}(\pi'(\cdot|s)||\pi(\cdot|s))\big]}$$

**因此我们得到最终的上下界:**
$$\begin{equation}
\begin{aligned}
&\frac{L_{f,\pi}(\pi')}{1-\gamma} - \frac{\sqrt{2}\gamma\epsilon_{f}^{\pi'}}{(1-\gamma)^2}\sqrt{\underset{s \sim d_{\pi}(\cdot)}{\mathbb{E}}D_{KL}(\pi'(\cdot|s)||\pi(\cdot|s))} \\
&\quad \le J(\pi') - J(\pi) \\
&\quad \le \frac{L_{f,\pi}(\pi')}{1-\gamma} + \frac{\sqrt{2}\gamma\epsilon_{f}^{\pi'}}{(1-\gamma)^2}\sqrt{\underset{s \sim d_{\pi}(\cdot)}{\mathbb{E}}D_{KL}(\pi'(\cdot|s)||\pi(\cdot|s))}
\end{aligned}
\end{equation}$$

## Chapter2:约束强化学习算法

约束强化学习即为为agent的行动赋予约束反馈，假设有约束 $C_1,C_2,...C_m$，我们有:
$$J_{C_i}(\pi) = \underset{\tau \sim \pi}{E}\big[\sum_{t=0}^{\infty}C_i(S_{t},A_{t},S_{t+1})\big]$$

而我们要求 $J_{C_i}(\pi) \le d_i$

再回头看式(12)，令 $f = V_{\pi}$ ，我们有:
$$\begin{aligned}
& L_{f,\pi}(\pi') = \underset{s \sim d_{\pi}(\cdot),a \sim \pi(\cdot|s)}{E}\big[\frac{\pi'(a|s)}{\pi(a|s)}A_{\pi}(s,a)\big] \\[2ex]
& \epsilon_{V_{\pi}}^{\pi'} = \max_{s}|\underset{a \sim \pi'(\cdot|s)}{E}A_{\pi}(s,a)|
\end{aligned}$$

我们优化上下界，我们要解决:
$$\begin{aligned}
& \pi_{k+1} = \argmax_{\pi \in \Pi_{\theta}}\underset{s \sim d_{\pi_k}(\cdot),a \sim \pi_k(\cdot|s)}{E}\big[\frac{\pi(a|s)}{\pi_k(a|s)}A_{\pi_k}(s,a)\big] - \alpha_{k}\sqrt{\underset{s \sim d_{\pi_k}(\cdot)}{E}D_{KL}(\pi(\cdot|s)||\pi_k(\cdot|s))} \\[2ex]
& s.t.\ J_{C_i}(\pi) + \frac{1}{1-\gamma}\underset{s \sim d_{\pi_k}(\cdot),a \sim \pi_k(\cdot|s)}{E}\big[\frac{\pi(a|s)}{\pi_k(a|s)}A_{\pi_k}^{C_i}(s,a)\big] + \beta_{k}^i \sqrt{\underset{s \sim d_{\pi_k}(\cdot)}{E}D_{KL}(\pi(\cdot|s)||\pi_k(\cdot|s))} \le d_i
\end{aligned}$$

接着，我们令 $\underset{s \sim d_{\pi_k}(\cdot)}{E}D_{KL}(\pi(\cdot|s)||\pi_k(\cdot|s)) \le \delta$，同trpo的做法，将惩罚项转换为硬约束，有:
$$\begin{aligned}
& \pi_{k+1} = \argmax_{\pi \in \Pi_{\theta}}\underset{s \sim d_{\pi_k}(\cdot),a \sim \pi_k(\cdot|s)}{E}\big[\frac{\pi(a|s)}{\pi_k(a|s)}A_{\pi+k}(s,a)\big] \\[2ex]
& J_{C_i}(\pi) + \frac{1}{1-\gamma}\underset{s \sim d_{\pi_k}(\cdot),a \sim \pi_k(\cdot|s)}{E}\big[\frac{\pi(a|s)}{\pi_k(a|s)}A_{\pi_k}^{C_i}(s,a)\big] \le d_i \\[2ex]
& {\underset{s \sim d_{\pi_k}(\cdot)}{E}D_{KL}(\pi(\cdot|s)||\pi_k(\cdot|s))} \le \delta
\end{aligned}$$

再根据局部线性一阶近似或者二阶近似，我们有:
$$\begin{equation}
\begin{aligned}
\theta_{k+1} = \arg\max_{\theta} \quad & g^T(\theta - \theta_k) \\
\text{s.t.} \quad & J_{C_i}(\theta_k) + b_i^T(\theta - \theta_k) \le 0 \quad i = 1, \dots, m \\
& \frac{1}{2}(\theta - \theta_k)^T H (\theta - \theta_k) \le \delta.
\end{aligned}
\end{equation}$$

这是凸优化问题(H起码是半正定矩阵)，且明显问题是满足Slater条件的，强对偶性成立

那么此时最优解的充要条件是KKT条件，接下来我们认为 $H$ 可逆

特别的，当 $m = 1$ 时，令 $c = J_C(\theta_k)$ , 我们构造Lagrange乘子函数:
$$L(\Delta\theta, \lambda, \nu) = g^T \Delta\theta - \lambda (b^T \Delta\theta + c) - \nu \left( \frac{1}{2}\Delta\theta^T H \Delta\theta - \delta \right)$$

 $\lambda,\ \nu \ge 0$

有求出Lagrange乘子函数的梯度为0，我们有:
$$\nabla_{\Delta\theta} L = g - \lambda b - \nu H \Delta\theta = 0$$

解得:
$$\begin{equation}\Delta\theta^* = \frac{1}{\nu} H^{-1} (g - \lambda b)\end{equation}$$

之后，根据线性约束是否激活从而解出相应的具体最优解

特别的，当通过回溯直线搜索下已经不能调整到安全界限内的时候，我们不再优化目标函数，反而采取恢复步，即:
$$\begin{aligned}
\min_{\Delta\theta} \quad & b^T \Delta\theta + c \\
\text{s.t.} \quad & \frac{1}{2}\Delta\theta^T H \Delta\theta \le \delta
\end{aligned}$$

解得:
$$\begin{equation}\Delta\theta_{\text{recovery}} = - \sqrt{\frac{2\delta}{b^T H^{-1} b}} H^{-1} b\end{equation}$$