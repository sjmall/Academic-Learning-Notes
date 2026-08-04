# SACv1总结

## Chapter1:算法步骤

**首先阐明用到的符号:**

+ $r(s_{t},a_{t}):$ 状态动作对$(s_{t},a_{t})$获得的奖励

+ $H(\pi(\cdot|s_{t})):$ 状态$s_{t}$处策略的熵:
$$H(\pi(\cdot|s_{t})) =  - \underset{a \sim \pi(\cdot|s_{t})}{E}\big[\pi(a|s_{t})\ln\pi(a|s_{t})\big]$$

+ $\tau:$ a trajectory like $(S_{0},A_{0},r(S_{0},A_{0}),...)$

**现在介绍算法步骤:**

首先soft方法是在目标函数上添加策略熵来鼓励策略的探索欲，同时保留促进同一个状态下多种有效动作概率权重相同

因此我们的目标函数可以写成(初始状态分布给定):
$$J(\pi) = \sum_{t = 0}^{\infty}\gamma^t\underset{(s_{t},a_{t}) \sim P_{\pi}((S_{t},A_{t}) = (\cdot,\cdot))}{E}\big[r(s_{t},a_{t}) + \alpha H(\pi(\cdot|s_{t}))\big]$$

算法是朝 $\text{maximize }J(\pi)$ 的方向优化的，特别的，接下来不会再写成$\alpha$，因为它可以被提出来，只需要在所有奖励前作用$\alpha^{-1}$

同时在这种情况下，状态值的定义需要改写:
$$V_{\pi}(s) = \underset{\tau(s) \sim \pi}{E}\big[\sum_{t = 0}^{\infty}\gamma^t[r({S_{t},A_{t}}) + H(\pi(\cdot|S_{t}))]\big] = \underset{a \sim \pi(\cdot|s)}{E}\big[Q_{\pi}(s,a) - \ln\pi(a|s)\big]$$

同时:
$$Q_{\pi}(s,a) = \underset{\tau(s,a) \sim \pi}{E}\big[r(s,a) + \sum_{t = 1}^{\infty}\gamma^t[r({S_{t},A_{t}}) + H(\pi(\cdot|S_{t}))]\big] = \underset{s' \sim P_{\pi}(\cdot|(s,a))}{E}\big[r(s,a) + \gamma V_{\pi}(s')\big]$$

特别值得注意的是，在 $Q_\pi(s,a)$ 的最后一个等式中，$P(\cdot|(s,a))$与策略无关！可以利用replay buffer更新！

特别的我们指出SAC目标指向continuous tasks，在连续情景下，$\pi(\cdot|s)$吐出的是一个概率密度函数

我们有neural network去近似$Q_{\pi}(s,a)$，在我们更新policy的时候，我们不采取epsilon-greedy策略去更新(最大值难求)，我们有:
$$\pi(a|s) = \frac{e^{Q_{\pi}(s,a)}}{Z(s)}$$

但其中归一化系数很难求，我们采取更聪明的思路，就是设定一个容易求的策略集合  $\Pi$ ，其中比如可以是由每个状态下的动作分布都是高斯分布的策略形成的集合，我们在这个集合下求该集合中距离我们想求的策略的最近策略，即KL散度最小:
$$\pi_{new}(\cdot|s) = \argmin_{\pi' \in \Pi}D_{KL}\big[\pi'(\cdot|s)||\frac{exp(Q_{\pi_{old}}(s,\cdot))}{Z_{old}(s)}\big]$$

为什么把$\pi'(\cdot|s)$放在散度左侧，是为了在求梯度的时候能忽略掉$Z_{old}(s)$

这里提出两个结论:

+ 特别的，可以证明，这样的更新理想下保证了$Q_{\pi_{new}}(s,a) \ge Q_{\pi_{old}}(s,a)$

+ 特别的，我们可以证明，在这样的算法下，理想下，最终 $\pi_{new}$ 会收敛到最优的 $\Pi$ 中的策略

接着:

+ 我们采取神经网络(参数为$\psi$)来近似状态值函数: $V_{\psi}(\cdot)$

+ 我们采取神经网络(参数为$\theta$)来近似Q-value: $Q_{\theta}(\cdot,\cdot)$

+ 我们采取神经网络(参数为$\phi$)来表达策略 $\pi$ : $\pi_{\phi}(\cdot|\cdot)$

虽然本质上 $Q$ ， $V$ 能互相表达，但是使用不同的网络去近似能显著减小方差，加快收敛

因此，在近似状态值函数时，我们有损失函数:
$$J_{{V}}(\psi) = \underset{s \sim D}{E}\big[\frac{1}{2}(V_{\psi}(s) - \underset{a \sim \pi_{\phi}}{E}[Q_{\theta}(s,a) - \ln\pi_{\phi}(a|s)])^2\big]$$

其中， $D$ 可以是跟随策略采取的状态，也可以是replay buffer(不影响收敛性，但可能影响收敛效果)，但是 $a$ 需要根据 $s$ ，通过当前策略 $\pi_{\phi}$ 来获取

所以，我们可以通过无偏估计来近似梯度，有:
$$\nabla_{\psi}J_{V}(\psi) \approx \nabla_{\psi}V_{\psi}(s)(V_{\psi}(s) - Q_{\theta}(s,a) + \ln\pi_{\phi}(a|s))$$

我们也有关于Q-value的损失函数:
$$J_{Q}(\theta) = \underset{(s,a) \sim D}{E}\big[\frac{1}{2}(Q_{\theta}(s,a) - (r(s,a) + \gamma V_{\bar\psi}(s')))^2\big]$$

同样的，我们可以近似梯度:
$$\nabla_{\theta}J_{Q}(\theta) = \nabla_{\theta}Q_{\theta}(s,a)\big[Q_{\theta}(s,a) - (r(s,a) + \gamma V_{\bar\psi}(s'))\big]$$

其中 $V_{\bar\psi}(\cdot)$ 是状态值函数的目标函数，它的存在是为了防止 $V_{\psi}(\cdot)$ ， $Q_{\theta}(\cdot,\cdot)$ 发生每一步都互相更新的情况，这样可以避免在更新过程中出现的单步偏差的积累(如 $V_{\psi}(s_{k})$ 过分估高，又立马导致能到达 $s_{k}$ 的Q-value被过分估高，下一步更新又导致与这些Q-value相关的状态值被过分估高...)，设置目标状态值函数，它的更新周期更长，从而中和那些偏差

传统更新 $V_{\bar\psi}(\cdot)$ ，一般是状态值主网络更新多少step后再直接赋值给 $V_{\bar\psi}(\cdot)$ ，这里采用一种更聪明的思路，即:
$$\bar\psi_{new} = \beta\cdot\psi_{new} + (1-\beta)\cdot\bar\psi_{old}$$

这样能防止目标状态值函数出现太过滞后的情况

特别的，我们同时训练多个Q-value函数 $(\theta_{1},\theta_{2},...)$ ，在更新状态值函数时，取这些网络的最小值带入，防止其中一个出现偏差过度积累的情况

对于策略，我们也有损失函数:
$$\begin{aligned}
J_{\pi}(\phi) & =  \underset{s \sim D}{E}\big[D_{KL}(\pi_{\phi}(\cdot|s)||\frac{exp(Q_{\theta}(s,\cdot))}{Z_{\theta}(s)})\big] \\[2ex]
& = \underset{s \sim D}{E}\big[\underset{a \sim \pi_{\phi}(\cdot|s)}{E}(\ln\frac{\pi_{\phi}(a|s)}{\frac{exp(Q_{\theta}(s,a))}{Z_{\theta}(s)}})\big] \\[2ex]
& = \underset{s \sim D}{E}\big[\underset{a \sim \pi_{\phi}(\cdot|s)}{E}(\ln\pi_{\phi}(a|s) - Q_{\theta}(s,a)) + Z_{\theta}(s)\big]
\end{aligned}$$

对它的求导有两种方法:

+ 1.似然比:
$$\begin{aligned}
\nabla_{\phi}J_{\pi}(\phi) & = \underset{s \sim D}{E}\big[\nabla_{\phi}(\int_{a}(\pi_{\phi}(a|s)(\ln\pi_{\phi}(a|s) - Q_{\theta}(s,a)))da)\big] \\[3ex]
& = \underset{s \sim D}{E}\big[\int_{a}(\pi_{\phi}(a|s)[\nabla_{\phi}\ln\pi_{\phi}(a|s)](\ln\pi_{\phi}(a|s)-Q_{\theta}(s,a)) + \pi_{\phi}(a|s)\nabla_{\phi}\ln\pi_{\phi}(a|s))da\big] \\[3ex]
& = \underset{s \sim D, a \sim \pi_{\phi}(\cdot|s)}{E}\big[[\nabla_{\phi}\ln\pi_{\phi}(a|s)](\ln\pi_{\phi}(a|s) - Q_{\theta}(s,a) + 1)\big]
\end{aligned}$$

但是这种方法在连续空间是很难收敛的，当我们用估计近似梯度时，会受到 $Q_{\theta}(s,a)$ 的值影响，方差大，需要我们取特别多(尤其是连续空间)才能中和掉偏差

+ 2.重参数化(Reparameterization):

观察到 $J_{\pi}(\phi)$ 中内部的期望并不与求导独立，我们让动作函数为:
$$a = \mu_{\phi}(s) + \sigma_{\phi}(s)\cdot \epsilon,\text{ where }\epsilon \sim N(0,I)$$

简记为:
$$a = f_{\phi}(s,\epsilon)$$

因此我们可以改写:
$$J_{\pi}(\phi) = \underset{s \sim D}{E}\big[\underset{\epsilon \sim N(0,I)}{E}(\ln\pi_{\phi}(f(s,\epsilon)|s) - Q_{\theta}(s,f(s,\epsilon))) + Z_{\theta}(s)\big]$$

因此我们有导数:
$$\nabla_{\phi}J_{\pi}(\phi) = \underset{s \sim D, \epsilon(s) \sim N(0,I)}{E}\big[\nabla_{a}\ln\pi_{\phi}(f(s,\epsilon(s))|s)\nabla_{\phi}f(s,\epsilon(s)) - \nabla_{a}Q_{\theta}(s,f(s,\epsilon(s)))\nabla_{\phi}f(s,\epsilon(s))\big]$$

即:
$$\nabla_{\phi}J_{\pi}(\phi) = \underset{s \sim D,\epsilon(s) \sim N(0,I)}{E}\big\{\nabla_{\phi}f(s,\epsilon(s))\big[\nabla_{a}[\ln\pi_{\phi}(f(s,\epsilon(s))|s) - Q_{\theta}(s,f(s,\epsilon(s)))]\big]\big\}$$

因此，算法步骤可以写成:

1.得到$(s_{t},a_{t},r(s_{t},a_{t}),s_{t+1})$，将其加入$D$

2.$\psi \leftarrow \psi - \lambda_{V}\nabla_{\psi}J_{V}(\psi)$

3.$\theta \leftarrow \theta - \lambda_{Q}\nabla_{\theta}J_{Q}(\theta)$

4.$\phi \leftarrow \phi - \lambda_{\pi}\nabla_{\phi}J_{\pi}(\phi)$

5.$\bar\psi \leftarrow \beta \cdot \psi + (1-\beta) \cdot \bar\psi$

特别的，观察到我们只需要一个探索性的策略去收集数据，只有在状态值函数更新的时候我们要使用我们的目标策略去采样动作

## Chapter2:收敛性证明

**1.soft化之后仍然是收缩映射:**

定义映射:
$$\mathcal{T}^\pi: Q(s,a) \to r(s,a) + \gamma\underset{s' \sim p(s'|(s,a)), a \sim \pi(\cdot|s')}{E}[Q(s',a) - \ln\pi(s'|a)]$$

定义:
$$||Q_{1} - Q_{2}|| = \sup_{(s,a)}|(Q_{1}(s,a) - Q_{2}(s,a)|$$

因此:
$$\begin{aligned}
\mathcal{T}^\pi Q_1(s,a) - \mathcal{T}^\pi Q_2(s,a) & = \gamma \underset{s' \sim p(s'|(s,a)),a \sim \pi(\cdot|s')}{E}[Q_{1}(s',a) - Q_{2}(s',a)] \\[3ex]
& \le \gamma ||Q_{1} - Q_{2}||
\end{aligned}$$

**2.Chapter1策略更新能保证$Q_{\pi_{new}} \ge Q_{\pi_{old}}$:**

假设我们有:
$$J_{\pi}(\phi) = \underset{s \sim D}{E}[D_{KL}(\pi(\cdot|s)||\frac{exp(Q_{\pi_{old}}(\cdot|s))}{Z_{\pi_{old}}(s)})]$$

我们假设:
$$J(\phi) \le J(\phi_{old})$$

因为我们总可以按比例缩小步长使得$\phi = \phi_{old}$

接着，我们有:
$$\underset{s \sim D}{E}\big[\underset{a \sim \pi_{new}(\cdot|s)}{E}[\ln\pi_{new}(a|s) - Q_{\pi_{old}}(s,a) + Z_{\pi_{old}}(s)] - \underset{a \sim \pi_{old}(\cdot|s)}{E}[\ln\pi_{old}(a|s) - Q_{\pi_{old}}(s,a) + Z_{\pi_{old}}(s)]\big] \le 0$$

化简:
$$\underset{s \sim D}{E}\big[\underset{a \sim \pi_{new}(\cdot|s)}{E}[ - \ln\pi_{new}(a|s) + Q_{\pi_{old}}(s,a)]\big] \ge \underset{s \sim D}{E}\big[V_{\pi_{old}}(s)\big]$$

因此我们有:
$$\begin{aligned}
\underset{s \sim D}{E}Q_{\pi_{old}}(s,a) & = \underset{s \sim D}{E}\big[r(s,a) + \gamma \underset{s' \sim p(s'|(s,a))}{E}V_{\pi_{old}}(s')\big] \\
& \le \underset{s \sim D}{E}\big[r(s,a) + \gamma \underset{s' \sim p(s'|(s,a))}{E}[\underset{a' \sim \pi_{new}(\cdot|s')}{E}[Q_{\pi_{old}}(s',a') - \ln\pi_{new}(a'|s')]]\big] \\
& = \underset{s \sim D}{E}\big[r(s,a)+ \gamma \underset{\tau_{\pi_{new}}(s,a)}{E}H_{\pi_{new}}(\cdot|S_1) + \gamma \underset{\tau_{\pi_{new}}(s,a)}{E}Q_{\pi_{old}}(S_1,A_1) \big] \\
& ... \\
& \le \underset{s \sim D}{E}Q_{\pi_{new}}(s,a)
\end{aligned}$$

这是对任意a都成立的，如果是更理想化的，即:
$$\pi_{new}(\cdot|s) = \argmin_{\pi' \in \Pi}D_{KL}\big[\pi'(\cdot|s)||\frac{exp(Q_{\pi_{old}}(s,\cdot))}{Z_{old}(s)}\big]$$

我们还能把外面的对s的期望 $(s \sim D)$ 去掉

**3.收敛性分析:**

我们讨论数学上理想的情况

有 $Q_{\pi_{\phi}}(s,a)$ 单调递增，并且最后 $Q_{\theta}(s,a)$ 会收敛到策略下真实的Q-value

我们知道:
$$V_{\pi}(s) = \underset{\tau(s) \sim \pi}{E}\big[\sum_{t = 0}^{\infty}\gamma^t[r({S_{t},A_{t}}) + H(\pi(\cdot|S_{t}))]\big] = \underset{a \sim \pi(\cdot|s)}{E}\big[Q_{\pi}(s,a) - \ln\pi(a|s)\big]$$

我们构建最优算子，我们记在状态 $s$ 下，有 $Q(a) = Q_{\pi}(s,a)$ ， $\pi(a|s) = \pi(a)$ ， 记最优算子为 $\mathcal{T}^*$

因此我们希望有:
$$\mathcal{T}^*V_{\pi}(s) = \max_{\pi}\underset{a \sim \pi(\cdot|s)}{E}\big[Q(a) - \ln\pi(a)\big]$$

有:
$$\begin{aligned}
& \max_{\pi(\cdot)}\underset{a \sim \pi(\cdot)}{E}\big[Q(a) - \ln\pi(a)\big] = \max_{\pi(\cdot)}\int_a \pi(a)(Q(a) - \ln\pi(a))da \\[2ex]
& \text{where }\int_a\pi(a) = 1
\end{aligned}$$

其中 $\pi(\cdot)$ 指的是在 $s$ 处的动作的所有非负映射 $(\forall a,\pi(a)\ge 0)$ (函数空间)，这很明显是一个凸集

任取两个空间中的映射 $\pi_1,\pi_2$ ，我们构造 $\pi = \theta\cdot\pi_1 + (1- \theta)\cdot\pi_2$，不难验证目标函数是一个凹函数

这是一个凸优化问题

且很明显目标函数是可行的，且满足Slater条件，那么强对偶性成立

现在研究其导数，记 $\eta$ 为空间中的随机扰动，且扰动后仍在该函数空间中

有:
$$\begin{aligned}
& \nabla_{\pi}\int_a \pi(a)da = \lim_{\epsilon \to 0}\frac{\int_a (\pi(a) + \epsilon \eta(s) - \int_a \pi(a))da}{\epsilon}da = \int_a \eta(a)da \\[2ex]
& \nabla_\pi\int_a \pi(a)(Q(a)-\ln\pi(a))da = \lim_{\epsilon \to 0}\int_a\frac{(\pi(a) + \epsilon\eta(a))(Q(a) - \ln(\pi(a)+\epsilon\eta(a)))-\pi(a)(Q(a)-\ln\pi(a))}{\epsilon}da \\[2ex]
& = \int_a (\eta(a)(Q(a)-\ln\pi(a)))da - \int_a \eta(a)da
\end{aligned}$$

因此根据最优解的充要条件KKT条件，需要存在一组 $(\pi,\lambda)$ 满足:
$$\begin{aligned}
& \nabla_\pi L(\pi) = \nabla_\pi (\int_a \pi(a)(Q(a) - \ln\pi(a))da + \lambda\int_a\pi(a)da) = 0 \\[2ex]
& \int_a \pi(a)da = 1
\end{aligned}$$

因此解得:
$$\begin{aligned}
& \int_a (\eta(a)(Q(a)-\ln\pi(a)-1+\lambda)) = 0 \\[2ex]
& Q(a) - \ln\pi(a) - 1 + \lambda = 0 \\[2ex]
& \ln\pi(a) = Q(a) + \lambda - 1 \\[2ex]
& \pi(a) = \frac{e^{Q(a)}}{Z_(s)}
\end{aligned}$$

其中 $Z(s) = \int_aQ(a)da$ ，是归一化系数

这个解明显存在，同时不难发现，这个新的最优算子是压缩映射

同时，我们发现:
$$\argmin_{\pi' \in \Pi}D_{KL}\big[\pi'(\cdot|s)||\frac{exp(Q_{\pi_{old}}(s,\cdot))}{Z_{old}(s)}\big] =  - \argmin_{\pi' \in \Pi}\big[\int_a(\pi'(a)(Q_{\pi_{old}} - \ln\pi'(a))da) - \ln Z(s)\big] \iff \argmax_{\pi' \in \Pi}\underset{a \sim \pi'(s)}{E}\big[Q_{\pi_{old}}(s,a)-\ln\pi'(a|s)\big]$$

因此算法等价于在集合 $\Pi$ 中寻找最优解

同时，我们知道算法的Q-value是单调递增的，后续一定会收敛到一个稳定的解，同时，我们可以验证让最有算子限制在选定集合上，仍然是一个压缩映射，因此该稳定解就是最优解