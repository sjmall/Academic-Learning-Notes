# ppo总结

## 理论回顾:

**我们有三种目标函数的定义:**

**$\bar{V}_{\pi}$:**
$$\bar{V}_{\pi} = \sum_{s}d_{\pi}(s)V_{\pi}(s)$$

**$\bar{r}_{\pi}$:**
$$\bar{r}_{\pi} = \sum_{s}d_{\pi}(s)\sum_{a \in A(s)}\pi(a|s)p(r|s,a)r$$

其中 $d_{\pi}$ 是agent在策略 $\pi$ 下走trajectory中各状态出现的比例形成的状态分布。

**$\bar{V}_{\pi}^0$:**
$$\bar{V}_{\pi}^0 = \sum_{s}d_{0}(s)V_{\pi}(s)$$

其中$d_{0}$是指定的与策略无关的状态分布。

特别的，我们有关系式:
$$\bar{r}_{\pi} = (1-\gamma)\bar{V}_{\pi}$$

可见$\bar{r}_{\pi}$和$\bar{V}_{\pi}$具有等价性。

一般来说，我们会指定初始状态$s_{0}$，也就是我们的目标函数:
$$J(\theta) = V_{\pi}(s_{0})$$

这种情况下，我们有目标函数的梯度:
$$\begin{aligned}
\nabla_{\theta}J(\theta) & = \sum_{s}\rho_{\pi_{\theta}}(s)\sum_{a \in A(s)}\nabla_{\theta}\big(\ln\pi_{\theta}(a|s)\big)Q_{\pi_{\theta}}(s,a) \\
& = \underset{s \sim \rho_{\pi_{\theta}},a \sim \pi_{\theta}(\cdot|s)}{E}\big[\nabla_{\theta}\big(\ln\pi_{\theta}(a|s)\big)Q_{\pi_{\theta}}(s,a)\big]
\end{aligned}$$

因此我们可以设置替代函数为:
$$\eta(\theta_{new}) = \underset{s \sim \rho_{\pi_{\theta}},a \sim \pi_{\theta}(\cdot|s)}{E}\big[\ln\pi_{\theta_{new}}(a|s)Q_{\pi_{\theta}}(s,a)\big]$$

这样子保证了在$\theta_{new} = \theta$处的一阶不变性，从而使我们能得出正确的梯度方向，但是步长却待以商榷。通过这样子进行随机梯度下降的方法叫做策略梯度法。

注意$\rho_{\pi_{\theta}}(s) = \sum_{t = 0}^{\infty}\gamma^t P(S_{t} = s|\pi_{\theta})$，在trpo中有提及。

**回顾trpo:**

我们通过一系列推导，使得我们的策略优化问题转换为:
$$\begin{aligned}
\text{maximize }_{\theta} \underset{s \sim \rho_{\theta_{old}},a \sim q(\cdot|s)}{E}\big[\frac{\theta(a|s)}{q(a|s)}Q_{\theta_{old}}(s,a)\big] \\[3ex] 
\text{subject to }\underset{s \sim \rho_{\theta_{old}}}{E}\big[D_{KL}(\theta(\cdot|s)||\theta_{old}(\cdot|s))] \le \delta
\end{aligned}$$

当然$Q$可以换成优势函数$A$来减小方差。

上述的形式是由惩罚项的形式推导出来的:
$$\text{maximize }_{\theta} \underset{s \sim \rho_{\theta_{old}},a \sim q(\cdot|s)}{E}\big[\frac{\theta(a|s)}{q(a|s)}Q_{\theta_{old}}(s,a)\big] - C \cdot \underset{s \sim \rho_{\theta_{old}}}{E}\big[D_{KL}(\theta(\cdot|s)||\theta_{old}(\cdot|s))]$$

但是由于$C$并不固定难以控制从而选择放弃。

## 论文核心公式:

**Clipped Surrogate Objective:**

回顾trpo，面对连续的情形，我们一般在约束下需要最大化函数:
$$\underset{s \sim \rho_{\theta_{old}},a \sim \theta_{old}(\cdot|s)}{E}\big[\frac{\theta(a|s)}{\theta_{old}(a|s)}Q_{\theta_{old}}(s,a)\big]$$

惩罚项或者硬约束都是为了防止最大化的时候步长太长。

定义:
$$r(\theta,s,a) = \frac{\theta(a|s)}{\theta_{old}(a|s)}$$

那么上述函数可以化简成:
$$\underset{s \sim \rho_{\theta_{old}},a \sim \theta_{old}(\cdot|s)}{E}\big[r(\theta,s,a)Q_{\theta_{old}}(s,a)\big]$$

我们定义:
$$L(\theta) = \underset{s \sim \rho_{\theta_{old}},a \sim \theta_{old}(\cdot|s)}{E}\big[\min(r(\theta,s,a)A_{\theta_{old}}(s,a),\text{clip}(r(\theta,s,a),1-\epsilon,1+\epsilon)A_{\theta_{old}}(s,a))\big]$$

因此，我们不难发现，在 $\theta = \theta_{old}$ 附近小邻域(不触发截断)内，新的函数 $L(\theta)$ 就是原来的目标函数

这种截断的方法使得当梯度想改进一个动作过头的时候会被截断，当梯度想弱化一个动作过头的时候也会截断。

同时实验发现，这样子与原先的trpo算法有很好的近似性，原因是当优化达到峰值的时候期望KL散度大致在0.02左右。

这种方法省略了计算原来的Fisher信息矩阵的逆的麻烦，且与原先的trpo有近似的效果

**Adaptive KL Penalty Coefficient:**

回顾惩罚项的函数:
$$\underset{s \sim \rho_{\theta_{old}},a \sim q(\cdot|s)}{E}\big[\frac{\theta(a|s)}{q(a|s)}Q_{\theta_{old}}(s,a)\big] - C \cdot \underset{s \sim \rho_{\theta_{old}}}{E}\big[D_{KL}(\theta(\cdot|s)||\theta_{old}(\cdot|s))]$$

为了解决$C$不固定的问题，我们初始化一个$C$，同时设置超参数$d_{targ}$，在最大化该函数的时候，我们也计算:
$$d = \underset{s \sim \rho_{\theta_{old}}}{E}\big[D_{KL}(\theta(\cdot|s)||\theta_{old}(\cdot|s))]$$

然后进行如下操作:
$$\begin{aligned}
& \text{if }d \lt \frac{d_{targ}}{1.5},\quad C \to \frac{C}{2} \\
& \text{if }d \gt d_{targ}\times 1.5,\quad C \to C \times 2
\end{aligned}$$

通过这种方法，我们虽然偶尔看见$d$显著的远离$d_{targ}$，但是其很快的就会调整回来，但是这样子方法相对于Clipped Surrogate Objective方法(PPO)略逊。

## 实现算法:

一般来说，对于我们想要有的优势函数，我们需要一个网络去近似state-value函数，同时我们希望我们的神经网络能和这个网络共参数，同时我们也希望agent在更新时保持一定的探索欲，我们可以设置我们的梯度上升目标函数:
$$J(\theta) = L(\theta) - c_{1}\underset{s \sim \rho_{\theta_{old}}}{E}\big[(V_{\theta}(s) - V_{\theta}^{target}(s))^2\big] + c_{2}\underset{s \sim \rho_{\theta_{old}}}{E}\big[S[\theta|s]\big]$$

其中:
$$\begin{aligned}
& V_{\theta}^{target}(s_{t}) = r_{t+1} + \gamma r_{t+2} + ... +  \gamma^{T-1} r_{t+T} + \gamma^{T}V_{\theta_{old}}(s_{t+T}) \\[3ex]
& S[\theta|s] = -\sum_{a \in A(s)}\theta(a|s)\ln\theta(a|s)
\end{aligned}
$$

其中$c_{1},c_{2}$是超参数。

同时，对于优势函数$A_{old}(s_{t},a_{t})$的测量，假设我们有数据$(s_{t},a_{t},r_{t+1},s_{t+1},a_{t+1},r_{t+2},...,s_{t+T-1},a_{t+T-1},r_{t+T})$

那么我们有:
$$A_{old}(s_{t},a_{t}) \approx -V_{\theta_{old}}(s_{t}) + r_{t+1} + \gamma r_{t+2} + ... +  \gamma^{T-1} r_{t+T} + \gamma^{T}V_{\theta_{old}}(s_{t+T})$$

但是这样子方差太大，我们采取妥协的方法，我们定义:
$$\delta_{t+k} = r_{t+k} + \gamma V_{\theta_{old}}(s_{t+k}) - V_{\theta_{old}}(s_{t+k-1})$$

我们取:
$$A_{old}(s_{t},a_{t}) \approx \delta_{t+1} + (\lambda\gamma)\delta_{t+2} + ... + (\lambda\gamma)^{T-1}\delta_{t+T}$$

这样子虽然估计有偏差，但是大大降低了方差，保证了绝大多数情况下估计的优势函数与真实值同号，从而使得梯度方向不变。

一般取$\lambda \approx 0.95$。
