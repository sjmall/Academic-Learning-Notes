# trpo总结

## 算法推导思路

**先给出trajectory的一般形式:**
$$\tau = (S_{0},A_{0},R_{1},...,S_{n},A_{n},R_{n+1},...)$$

**我们回顾强化学习的定义，我们有:**
$$\begin{aligned}
& V_{\pi}(s) = \underset{\tau(s) \sim \pi}{E}[R_{1} + \gamma R_{2} + \gamma^2 R_{3} + ...] \\[2ex]
& Q_{\pi}(s,a) = \underset{\tau(s,a) \sim \pi}{E}[{1} + \gamma R_{2} + \gamma^2 R_{3} + ...] \\[2ex]
& A_{\pi}(s,a) = Q_{\pi}(s,a) - V_{\pi}(s)
\end{aligned}$$

其中，$A_{\pi}(s,a)$是优势函数，$\tau(\cdot)$表示以 $\cdot$ 开始的trajectory。

定义$s_{0}$是每次任务开始的状态，我们定义$\eta(\pi) = V_{\pi}(s_{0})$表示任务的优化目标(object)。

**那么，对于两个不同的策略($\tilde{\pi},\pi$)，我们有以下关系式:**
$$\eta(\tilde{\pi}) = \eta(\pi) + \underset{\tau(s_{0}) \sim \tilde{\pi}}{E}\big[\sum_{t = 0}^{\infty}\gamma^t A_{\pi}(S_{t},A_{t})\big]$$

See the proof:
$$\begin{aligned}
\underset{\tau(s_{0}) \sim \tilde{\pi}}{E}\big[\sum_{t}^{\infty}\gamma^t A_{\pi}(S_{t},A_{t})\big] & = \underset{\tau(s_{0}) \sim \tilde{\pi}}{E}\big[\sum_{t}^{\infty}\gamma^t(R_{t+1} + \gamma V_{\pi}(S_{t+1}) - V_{\pi}(S_{t}))\big] \\
& = \underset{\tau(s_{0}) \sim \tilde{\pi}}{E}\big[-V_{\pi}(S_{0}) + \sum_{t = 0}^{\infty}(\gamma^t R_{t+1})\big] \\ 
& = -\eta(\pi) + \eta(\tilde{\pi})
\end{aligned}$$

**这里指出一个性质:**
$$\underset{a \sim \pi(\cdot | s)}{E}[A_{\pi}(s,a)] = \sum_{a \in A(s)}\pi(a|s)A_{\pi}(s,a) =  0$$

**接着，我们定义:**
$$\rho_{\pi}(s) = P(S_{0} = s|\pi) + \gamma P(S_{1} = s|\pi) + ...$$

**那么我们可以化简$\eta(\pi),\eta(\tilde{\pi})$，我们有:**
$$\begin{aligned}
\eta(\tilde{\pi}) = & \eta(\pi) + \sum_{t = 0}^{\infty} \gamma^t \underset{\tau(s_{0} \sim \tilde{\pi})}{E}[A_{\pi}(S_{t},A_{t})] \\
& = \eta(\pi) + \sum_{t = 0}^{\infty}\gamma^t \sum_{s}P(S_{t} = s|\tilde{\pi})\sum_{a \in A(s)}\tilde{\pi}(a|s)A_{\pi}(s,a) \\
& = \eta(\pi) + \sum_{s}\sum_{t = 0}^{\infty}\gamma^t P(S_{t} = s|\tilde{\pi})\sum_{a \in A(s)}\tilde{\pi}(a|s)A_{\pi}(s,a) \\
& = \eta(\pi) + \sum_{s}\rho_{\tilde{\pi}}(s)\sum_{a \in A(s)}\tilde{\pi}(a|s)A_{\pi}(s,a)
\end{aligned}$$

**这里指出怎么计算$\rho_{\pi}(s)$:**

首先我们知道对于不同的策略$\pi$，初始的状态都是根据我们自己定义的，也就是说初始状态分布对于不同的策略我们可以认为是相同的。

我们定义初始状态分布$s \sim \rho_{0}$

那么我们有:
$$\begin{aligned}
\rho_{\pi}(s) = & \rho_{0}(s) + \sum_{t = 1}^{\infty}\gamma^t P(S_{t} = s|\pi) = \rho_{0}(s) + \gamma\sum_{t = 0}^{\infty}\gamma^t P(S_{t+1} = s|\pi) \\
& = \rho_{0}(s) + \gamma\sum_{t = 0}^{\infty}\gamma^t (\sum_{s'}P(S_{t} = s|\pi)P_{\pi}(s|s')) \\
& = \rho_{0}(s) + \gamma \sum_{s'}\rho_{\pi}(s')P_{\pi}(s|s')
\end{aligned}$$

特别的，如果状态空间是有限的，我们可以写成矩阵的形式:
$$\rho_{\pi} = \rho_{0} + \gamma P_{\pi}^T \rho_{\pi}$$

则我们可以解得:
$$\rho_{\pi} = (I - \gamma P_{\pi}^T)^{-1}\rho_{0}$$

因此，如果仅有上述关于$\eta(\tilde{\pi})$的表达式，我们很难获取$\rho_{\tilde{\pi}}$，从而导致问题很难求解。

**这里给出替代函数:**
$$L_{\pi}(\tilde{\pi}) = \eta(\pi) + \sum_{s} \rho_{\pi}(s)\sum_{a \in A(s)}\tilde{\pi}(a|s)A_{\pi}(s,a)$$

**这里给出替代函数的几个性质:**

+ 1.局部相等性:
$$L_{\pi}(\pi) = \eta(\pi)$$

+ 2.一阶局部相等性:
$$\nabla_{\theta}L_{\pi_{\theta_{0}}}(\pi_{\theta})|_{\theta = \theta_{0}} = \nabla_{\theta}\eta(\pi_{\theta})|_{\theta = \theta_{0}}$$

这里:
$$\begin{aligned}
&  L_{\pi_{\theta_{0}}}(\pi_{\theta}) = \eta(\pi_{\theta_{0}}) + \sum_{s}\rho_{\pi_{\theta_{0}}}(s)\sum_{a \in A(s)}\pi_{\theta}(a|s)A_{\pi_{\theta_{0}}}(s,a) \\
& \eta(\pi_{\theta}) = \eta(\pi_{\theta_{0}}) + \sum_{s}\rho_{\pi_{\theta}}(s)\sum_{a \in A(s)}\pi_{\theta}(a|s)A_{\pi_{\theta_{0}}}(s,a)
\end{aligned}$$

因此，只要我们优化替代函数的步长足够小，我们就能间接的优化我们的目标函数，但是这个步长的上限待以商榷。

**这里给出一种步长的设置:**

令$\pi' = \argmax_{\pi}L_{\pi_{\theta_{0}}}(\pi)$，取$\pi_{new}(a|s) = (1 - \alpha)\pi_{\theta_{0}}(a|s) + \alpha\pi'(a|s)$，则我们有:
$$\eta(\pi_{new}) \ge L_{\pi_{\theta_{0}}}(\pi_{new}) - \frac{2 \epsilon \gamma}{(1 - \gamma)^2}\alpha^2$$

where $\epsilon = \max_{s}\big|(\underset{a \sim \pi'(\cdot|s)}{E}A_{\pi}(s,a))\big|$

但是我们不难看出来，这样子的步长特别小，难以达到工程上的要求。我们对上述方法进行一些改造。

**使用$D_{TV}$:**

对于两个概率分布$p,q$，有:
$$D_{TV}(p||q) = \frac{1}{2}\sum_{i}|p_{i} - q_{i}|$$

我们定义:
$$D_{TV}^{max}(\pi,\tilde{\pi}) = \max_{s}D_{TV}(\pi(\cdot|s)||\tilde{\pi}(\cdot|s))$$

那么，对于一个新的策略$\tilde{\pi}$，我们定义:
$$\alpha = D_{TV}^{max}(\pi||\tilde{\pi})$$

则我们有:
$$\eta(\tilde{\pi}) \ge L_{\pi}(\tilde{\pi}) - \frac{4\epsilon\gamma}{(1-\gamma)^2}\alpha^2$$

where $\epsilon = \max_{(s,a)}|A_{\pi}(s,a)|$

但是$D_{TV}$有0点不可导的缺点，我们继续做转换。

**转换到KL散度:**

我们又知道:
$$D_{TV}^2(p||q) \le D_{KL}(p||q)$$

我们令$D_{KL}^{max}(\pi,\tilde{\pi}) = \max_{s}D_{KL}(\pi(\cdot|s)||\tilde{\pi}(\cdot|s))$，则我们可以有:
$$\eta(\tilde{\pi}) \ge L_{\pi}(\tilde{\pi}) - C \cdot D_{KL}^{max}(\pi||\tilde{\pi})$$

where $C = \frac{4\epsilon\gamma}{(1-\gamma)^2}$

我们记:
$$M_{i}(\pi) = L_{\pi_{i}}(\pi) - C \cdot D_{KL}^{max}(\pi_{i},\pi)$$

那么我们有几个性质:

+ $M_{i}(\pi_{i}) = L_{\pi_{i}}(\pi_{i}) = \eta(\pi_{i})$

+ $\eta(\pi_{i+1}) \ge M_{i}(\pi_{i+1})$

因此我们有:
$$\eta(\pi_{i+1}) - \eta(\pi_{i}) \ge M_{i}(\pi_{i+1}) - M_{i}(\pi_{i})$$

因此我们可以通过优化$M_{i}(\pi)$来得到更好的策略从而保证策略至少会变好。具体可以通过递推式:
$$\pi_{i+1}  = \argmax_{\pi}[M_{i}(\pi)]$$

但是由于常数$C$的存在，我们的步长还是特别小，我们可以发现这样子的下界是预防了极端情况的。

同时由于我们还要对KL散度求max，这样子特别是在很大的甚至连续的空间是难以接受的，

**将惩罚项转换成硬约束:**

我们把优化目标从取$\max_{\theta}L_{\theta_{old}}(\theta) - C\cdot D_{KL}^{max}(\theta_{old}||\theta)$转换到$\text{maximize}_{\theta}L_{\theta_{old}}(\theta)$ subject to $D_{KL}^{max}(\theta_{old}||\theta) \le \delta$，这里从lagrange的角度简略地给出等价性:

特别的，我们称满足$D_{KL}^{max}(\theta_{old}||\theta) \le \delta$的参数范围称作信赖域。

我们构造lagrange函数:
$$L(\theta) = L_{\theta_{old}}(\theta) - \lambda (D_{KL}^{max}(\theta_{old}||\theta) - \delta)$$

那么如果$L_{\theta_{old}}(\theta)$能在边界上取到极大值点，自然有$L(\theta)$取到驻点，其对$\theta$求偏导，正好是$$\nabla_{\theta}L_{\theta}(\theta) - \lambda \nabla_{\theta}D_{KL}^{max}(\theta_{old}||\theta)$$

因此我们可以简单地认为$\lambda$对应了$C$，硬约束和惩罚项一定程度上等价。

当然这样子我们可能失去下界的保证，因此如果$\eta(\theta_{new}) \le \eta(\theta_{old})$，或者有$D_{KL}^{max}(\theta_{old}||\theta) \gt \delta$，我们就按比例缩小更新步长。

**将最大KL散度替换成期望KL散度:**

定义:
$$\bar{D_{KL}}^{\rho_{\theta_{old}}}(\theta_{old},\theta_{new}) = (1-\gamma)\underset{s \sim \rho_{\theta_{old}}}{E}[D_{KL}(\theta_{old}(\cdot|s)||\theta_{new}(\cdot|s))]$$

我们用$\bar{D_{KL}}^{\rho_{\theta_{old}}}(\theta_{old},\theta_{new})$代替$D_{TV}^{max}(\theta_{old},\theta_{new})$

注意$\rho_{\theta_{old}}$并未归一化。

这是一种工程的妥协。

**重要性采样:**

这是因为一般来说求出$\sum_{a \in A(s)}\theta_{new}(a|s)A_{\theta_{old}}(s,a)$还是比较复杂的。

注意到:
$$\sum_{a \in A(s)}\theta_{new}(a|s)A_{\theta_{old}}(s,a) = \sum_{a \in A(s)}\theta_{new}(a|s)Q_{\theta_{old}}(s,a) - V_{\theta_{old}}(s)$$

在求max的时候我们可以把常数舍去减小复杂度。

我们有:
$$\underset{a \in \theta_{new}(\cdot|s)}{E}[Q_{\theta_{old}}(s,a)] = \underset{a \in q(\cdot|s)}{E}[\frac{\theta_{new}(a|s)}{q(a|s)}Q_{\theta_{old}(s,a)}]$$

当然，这要求策略$q$的支撑集包含$\theta_{new}$的支撑集。

同时注意到$L_{\theta_{old}}(\theta)$中的$\eta(\theta_{old})$也是常数项，我们可以舍去。

则$\text{max}_{\theta}L_{\theta_{old}}(\theta)$的问题可以简化成:
$$\text{max}_{\theta}\underset{s \sim \rho_{\theta_{old}},a \in q(\cdot|s)}{E}[\frac{\theta_{new}(a|s)}{q(a|s)}Q_{\theta_{old}(s,a)}]$$

对于连续的问题，我们可以取$q = \theta_{old}$效果比较好，对于离散的问题，我们可以取$q = uniform$效果比较好。

**渐近无偏采样:**

对于状态s，我们定义:
$$L_{s}(\theta_{new}) = \underset{a \in q(\cdot|s)}{E}[\frac{\theta_{new}(a|s)}{q(a|s)}Q_{\theta_{old}(s,a)}]$$

基于大数定理，我们有:
$$L_{s}(\theta_{new}) \approx \frac{1}{K}\sum_{k = 1}^{K}\frac{\theta_{new}(a_{k}|s)}{q(a_{k}|s)}\theta_{old}(s,{a_{k}})$$

但是这样子可能出现初始方差过大，导致收敛很慢，对K的要求高。比如出现$q(a_{k}|s)$很小，但是$\theta_{new}(a_{k}|s)$很大的情况。

因此我们采取渐近无偏采样:
$$L_{s}(\theta) \approx \frac{\sum_{k = 1}^{K}\frac{\theta_{new}(a_{k}|s)}{q(a_{k}|s)}\theta_{old}(s,a_{k})}{\sum_{k=1}^{K}\frac{\theta_{new}(a_{k}|s)}{q(a_{k}|s)}}$$

为什么是渐近无偏:

分子分母同时除以$K$，分子趋于$L_{s}(\theta)$，分母$\frac{1}{K}\sum_{k=1}^{K}\frac{\theta_{new}(a_{k}|s)}{q(a_{k}|s)} \to \underset{a \sim q(\cdot|s)}{E}[\frac{\theta_{new}(a_{k}|s)}{q(a_{k}|s)}] = 1$

## 具体求$L_{\theta_{old}}(\theta)$

**得到fisher矩阵:**

我们记$\rho_{\theta_{old}}(1-\gamma) = d_{_{\theta_{old}}}$

那么有:
$$\begin{aligned}
\bar{{D}_{KL}}^{\rho_{\theta_{old}}}(\theta_{old}||\theta) = & \sum_{s}d_{\theta_{old}}(s)\sum_{a \in A(s)}\theta_{old}(a|s)\ln\frac{\theta_{old}(a|s)}{\theta(a|s)} \\
& = \sum_{s}d_{\theta_{old}}(s)\sum_{a \in A(s)}\theta_{old}(a|s)\ln\theta_{old}(a|s) - \underbrace{\sum_{s}d_{\theta_{old}}(s)\sum_{a \in A(s)}\theta_{old}(a|s)\ln\theta(a|s)}_{\displaystyle f(\theta)}
\end{aligned}$$

观察到表达式只与$f(\theta)$有关。

我们要考虑期望KL散度的导数，以便我们之后求最大步长。

考虑$\theta = \theta_{old} + d\theta$，那么对于$f(x)$有:
$$f(\theta_{old}+d\theta) \approx f(\theta_{old}) + (\nabla_{\theta}f(\theta)|_{\theta = \theta_{old}})^Td\theta + \frac{1}{2}d{\theta}^T(H_{f(\theta)}|_{\theta = \theta_{old}})d\theta$$

特别的，我们有:
$$\begin{aligned}
\frac{\partial f(\theta)}{\partial \theta_{i}}|_{\theta = \theta_{old}} = & \big(\sum_{s}d_{\theta_{old}}(s)\sum_{a \in A(s)}\frac{\theta_{old}(a|s)}{\theta(a|s)}\frac{\partial \theta(a|s)}{\partial \theta_{i}}\big)|_{\theta = \theta_{old}} \\
& = \sum_{s}d_{\theta_{old}}(s)\sum_{a \in A(s)}\frac{\partial \theta(a|s)}{\partial \theta_{i}}|_{\theta = \theta_{old}} \\
& = \sum_{s}d_{\theta_{old}}(s)\frac{\partial \sum_{a \in A(s)}\theta(a|s)}{\partial \theta_{i}}|_{\theta = \theta_{old}} = 0
\end{aligned}$$

我们又有:
$$\begin{aligned}
\frac{\partial f(\theta)}{\partial \theta_{i} \partial \theta_{j}} = & \sum_{s}d_{\theta_{old}}(s)\sum_{a \in A(s)}\theta_{old}(a|s)\big(\frac{\partial}{\partial \theta_{j}}(\frac{1}{\theta(a|s)}\cdot\frac{\partial \theta(a|s)}{\partial \theta_{i}})\big) \\
& = \sum_{s}d_{\theta_{old}}(s)\sum_{a \in A(s)}\theta_{old}(a|s)\big(-\frac{1}{\theta^2(a|s)}\frac{\partial \theta(a|s)}{\theta_{i}}\frac{\partial \theta(a|s)}{\theta_{j}} + \frac{1}{\theta(a|s)}\frac{\partial^2\theta(a|s)}{\partial\theta_{i}\partial\theta_{j}})
\end{aligned}$$

我们又有:
$$\big(\sum_{a \in A(s)}\theta_{old}(a|s)\frac{1}{\theta(a|s)}\frac{\partial^2\theta(a|s)}{\partial\theta_{i}\partial\theta_{j}}\big)|_{\theta = \theta_{old}} = \big(\frac{\partial^2}{\partial\theta_{i}\partial\theta_{j}}\sum_{a \in A(s)}\theta(a|s)\big)|_{\theta = \theta_{old}} = 0$$

因此我们有:
$$\frac{\partial f(\theta)}{\partial \theta_{i} \partial \theta_{j}}|_{\theta = \theta_{old}} = -\sum_{s}d_{\theta_{old}}(s)\sum_{a \in A(s)}\theta_{old}(a|s)(\frac{\partial\ln\theta(a|s)}{\partial \theta_{i}})|_{\theta = \theta_{old}}(\frac{\partial\ln\theta(a|s)}{\partial \theta_{j}})|_{\theta = \theta_{old}}$$

因此我们记fisher矩阵:
$$F = -H_{f(\theta)}|_{\theta = \theta_{old}}$$

因此我们有:
$$\bar{{D}_{KL}}^{\rho_{\theta_{old}}}(\theta_{old}||\theta_{old} + d\theta) \approx \frac{1}{2}d\theta^TFd\theta$$

特别的，我们记:
$$F_{ij} = \underset{s \sim d_{\theta_{old}}, a \sim \theta_{old}(\cdot|s)}{E}\big[(\frac{\partial\ln\theta(a|s)}{\partial \theta_{i}})|_{\theta = \theta_{old}}(\frac{\partial\ln\theta(a|s)}{\partial \theta_{j}})|_{\theta = \theta_{old}}\big]$$

因此我们有:
$$F = \underset{s \sim d_{\theta_{old}}, a \sim \theta_{old}(\cdot|s)}{E}\big[(\nabla_{\theta}\ln\theta(a|s))(\nabla_{\theta}\ln\theta(a|s))^T\big]$$

所以我们有:
$$\bar{{D}_{KL}}^{\rho_{\theta_{old}}}(\theta_{old}||\theta_{old} + d\theta) \approx \underset{s \sim d_{\theta_{old}}, a \sim \theta_{old}(\cdot|s)}{E}\big[d\theta^T(\nabla_{\theta}\ln\theta(a|s))(\nabla_{\theta}\ln\theta(a|s))^Td\theta\big] \ge 0$$

可知F至少是半正定矩阵。接下来我们默认其可逆。

**求出最大步长:**

我们记$\nabla_{\theta}L_{\theta_{old}}(\theta)|_{\theta = \theta_{old}} = g$，定义lagrange函数:
$$L(\theta_{old} + d\theta,\lambda) = L_{\theta_{old}}(\theta_{old}+d\theta) - \lambda(\bar{{D}_{KL}}^{\rho_{\theta_{old}}}(\theta_{old}||\theta_{old} + d\theta) - \delta)$$

那么我们有:
$$L(\theta_{old} + d\theta,\lambda) \approx g^T d\theta - \lambda(\frac{1}{2}d\theta^T F d\theta - \delta)$$

根据取驻点条件我们有:
$$g - \lambda F d\theta = 0,\frac{1}{2}d\theta^T F d\theta = \delta$$

那么我们有:
$$d\theta = \frac{1}{\lambda}F^{-1}g,\frac{1}{2}(\frac{1}{\lambda}F^{-1}g)^T F (\frac{1}{\lambda}F^{-1}g) = \delta$$

我们解得:
$$\lambda = \sqrt{\frac{g^T f^{-1} g}{2\delta}},d\theta = \sqrt{\frac{2\delta}{g^T f^{-1} g}}F^{-1}g$$