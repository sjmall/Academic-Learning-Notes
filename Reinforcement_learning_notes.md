# 强化学习中的数学原理总结

## Chapter 1: State values and action values

### 1. Char definition

1. **state**: 环境中 agent 可能处于的状态。
2. **action**: agent 在一个状态中可能采取的行动。
   特别地，我们记 state 的集合为 $S$，对于 $s \in S$，我们记它的动作的集合为 $A(s)$。
3. **reward**: 在一个状态 $s$ 中采取行动 $a$ 可能获得的回报，记作 $r$。
   $p(s'|s,a)$: 在状态 $s$ 采取行动 $a$ 到达状态 $s'$ 的概率。
4. **$p(r|s,a)$**: 在状态 $s$ 采取行动 $a$ 获得值为 $r$ 的回报的概率。
5. **$\pi$**: 表示一个 agent 的策略，具体表现在 agent 在不同状态下采取各个行动的概率分布。
6. **$\pi(a|s)$**: 表示在策略 $\pi$ 下状态 $s$ 采取 $a$ 的概率。
7. **trajectory**: $S_{t} \xrightarrow{A_{t}} R_{t+1}, S_{t+1} \xrightarrow{A_{t+1}} R_{t+2}, S_{t+2} \xrightarrow{A_{t+2}}...$
   即表示从时间步 $t$ 开始，走下去的一条路径，可以是有限步，也可以是无限步。
8. **The discounted return**: $G_{t} = R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + ...$
   $G_{t}$ 定义了从状态 $S_{t}$ 开始一条路径的整体回报，其中 $\gamma \in [0,1)$。

### 2. State values and action values

在策略 $\pi$ 下，对于 $s \in S$，定义 $s$ 的 state value:
$$v_{\pi}(s) = E[G_{t}|S_{t} = s]$$

在策略 $\pi$ 下，对于 $s \in S$，$a \in A(s)$，定义 action value:
$$q(a,s) = E[G_{t}|S_{t} = s, A_{t} = a]$$

特别地，我们有:
$$v_{\pi}(s) = E[R_{t+1}|S_{t} = s] + \gamma E[G_{t+1}|S_{t} = s]$$
其中 $E[R_{t+1}|S_{t} = s]$ 被称作及时奖励(immediate rewards)。

## Chapter 2: Bellman equation

现在我们考虑 $S, \forall s \in S, A(s)$ 是有限集的情形。

### 1. The first form

有:
$$E[R_{t+1}|S_{t} = s] = \sum_{a \in A(s)} \pi(a|s) \sum_{r} p(r|s,a)r$$
也有:
$$E[R_{t+1}|S_{t} = s] = \sum_{a \in A(s)} \pi(a|s) \sum_{s'} p(s'|s,a)v_{\pi}(s')$$
则 the Bellman equation 即为:
$$v_{\pi}(s) = \sum_{a \in A(s)} \pi(a|s) \left[ \sum_{r} p(r|s,a)r + \gamma \sum_{s'} p(s'|s,a)v_{\pi}(s') \right]$$

### 2. The second form

首先，记 $p(s'|s)$ 为从状态 $s$ 到状态 $s'$ 的概率。
有:
$$p(s'|s) = \sum_{a \in A(s)} \pi(a|s)p(s'|s,a)$$
给 $S$ 标号，记 $S = \{s_{1}, s_{2}, ..., s_{n}\}$。
记矩阵 $P_{\pi} \in R^n$，有 $[P_{\pi}]_{ij}$ 表示 $p(s_{j}|s_{i})$。
则我们可以得到 Bellman equation 矩阵的形式:
$$v_{\pi} = r_{\pi} + \gamma P_{\pi}v_{\pi}$$
其中 $v_{\pi} = [v_{\pi}(s_{i})] \in R^n$，$r_{\pi} = (E[R_{t+1}|S_{t} = s_{i}])_{n} \in R^n$。
值得注意的是，$P_{\pi}$ 中每个元素都是在 0 到 1 之间的数，且行和为 1，我们可以得到它的特征值的模长不超过 1 (盖尔圆盘定理)。
特别地，$I-\gamma P_{\pi}$ 一定是可逆的，意味着，Bellman equation 一定有唯一解。
特别地，我们有:
$$v_{\pi}(s) = \sum_{a \in A(s)} \pi(a|s)q_{\pi}(s,a)$$

### 3. How to solve Bellman equation

第一种方法自然是求矩阵的逆。
第二种方法是通过迭代法，我们观察到 Bellman equation 实际上是一个压缩映射，有:
$$v_{k+1} = r_{\pi} + \gamma P_{\pi}v_{k}$$
我们有 $v_{k} \rightarrow v_{\pi}$。

## Chapter 3: Bellman optimality equation

首先定义最优策略:
$$\pi^* \text{ 是最优策略当且仅当 } \forall \pi, \forall s \in S \text{ 有 } v_{\pi^*}(s) \ge v_{\pi}(s)$$
现给出 Bellman optimality equation:
$$v(s) = \max_{\pi} \sum_{a \in A(s)} \pi(a|s) \left( \sum_{r} p(r|s,a)r + \gamma \sum_{s'} p(s'|s,a)v(s') \right), \forall s \in S$$
特别需要注意的是:
+ 这里的 $v(s)$ 不同于 $v_{\pi}(s)$，在方程中充当一个与 $\pi$ 无关的状态 $s$ 的函数。
+ 因此 $\sum_{r} p(r|s,a)r + \gamma \sum_{s'} p(s'|s,a)v(s')$ 在方程中与 $\pi$ 无关！
+ 该方程具有唯一解，解即为最优策略下的 $v_{\pi^*}$。
+ 且该方程实际上是一个压缩映射，意味着任意初始值通过迭代可以收敛到 $v_{\pi^*}$。
+ 该方程另一种形式:
$$v(s) = \max_{\pi} \sum_{a \in A(s)} \pi(a|s)q(s,a), \forall s \in S$$
通过该方程我们可以得到最优策略下的性质：
1. 最优策略下 $v_{\pi^*}$ 的值唯一，但是策略不唯一。
2. 最优策略下:
   $$v_{\pi^*}(s) = \max_{a \in A(s)} q_{\pi^*}(s,a)$$
3. 最优策略下:
   $$\pi(a|s) = 1 \text{ if and only if } a = \argmax_{a \in A(s)}(q_{\pi^*}(s,a))$$
   若有极值有多个动作，随机选择一个即可。
4. 如果我们改变所有的 reward $r$ 为 $ar+b (a>0)$，则:
   $$v_{\pi^*}(s) \rightarrow av_{\pi^*}(s) + \frac{b}{1-\gamma}$$
   $$q_{\pi^*}(a,s) \rightarrow aq_{\pi^*}(a,s) + \frac{b}{1-\gamma}$$

## Chapter 4: How to get $\pi^*, v^* (v_{\pi^*})$

### 1. Value iteration

简单来说就是利用压缩映射收敛到唯一不动点的原理。
给定初始的 $v_{0}$，可以是随机取值。
记:
$$q_{k-1}(s,a) = \sum_{r} p(r|s,a)r + \gamma \sum_{s'} p(s'|s,a)v_{k-1}(s')$$

**Step 1: Policy update**
$$\pi_{k}(s) = \argmax_{\pi} \sum_{a \in A(s)} \pi(a|s)q_{k-1}(s,a)$$

**Step 2: Value update**
$$v_{k}(s) = \sum_{a \in A(s)} \pi_{k}(a|s)q_{k-1}(s,a)$$
特别地也有:
$$v_{k}(s) = \max_{a \in A(s)} q_{k-1}(s,a)$$
之后我们有:
$$v_{k} \rightarrow v_{\pi^*}, \pi_{k} \rightarrow \pi^*$$
流程简图为:
$$v_{k-1}(s) \rightarrow q_{k-1}(s,a) \rightarrow \pi_{k}(a|s) \rightarrow v_{k}(s)$$

### 2. Policy iteration

给定一个随机的初始策略 $\pi_{0}$。

**Step 1: Policy evaluation**
$$v_{\pi_{k}} = r_{\pi_{k}} + \gamma P_{\pi_{k}}v_{\pi_{k}}$$

**Step 2: Policy improvement**
$$\pi_{k+1} = \argmax_{\pi} (r_{\pi_{k}} + \gamma P_{\pi_{k}}v_{\pi_{k}})$$
或者可以写成:
$$\pi_{k+1}(s) = \argmax_{\pi} \sum_{a \in A(s)} \pi(a|s)q_{\pi_{k}}(s,a)$$
这里给出策略迭代的一些性质：
1. $\pi_{k+1}$ is better than $\pi_{k}$，即:
   $$v_{\pi_{k+1}} \ge v_{\pi_{k}}$$
2. 如果让值迭代的 $v_{0}$ 等于策略迭代的 $v_{\pi_{0}}$，那么策略迭代收敛速度不慢于值迭代，即:
   $$v_{\pi_{k}} \ge v_{k}$$

### 3. Truncated policy iteration

核心是把 policy iteration 中求解 $v_{\pi_{k}}$ 的过程由求逆变为迭代法。
首先我们有初始策略 $\pi_{0}$ 和迭代次数 $j_{truncate}$ 和选定的初始状态值 $v_{\pi_{0}}^{(0)}$。

**Step 1: Policy evaluation**
$$v_{k}^{(j)}(s) = \sum_{a \in A(s)} \pi(a|s) \left[ \sum_{r} p(r|s,a)r + \gamma \sum_{s'} p(s'|s,a)v_{k}^{(j-1)}(s') \right]$$

**Step 2: Policy improvement**
利用刚刚得到 $v_{k}^{(j_{truncate})}$，有:
$$q_{\pi_{k}}(s,a) = \sum_{r} p(r|s,a)r + \sum_{s'} p(s'|s,a)v_{k}^{(j_{truncate})}(s')$$
得到:
$$\pi_{k+1}(s) = \argmax_{\pi} \sum_{a \in A(s)} \pi(a|s)q_{\pi_{k}}(s,a)$$
于是我们有 $\pi_{k} \rightarrow \pi^*, v_{\pi_{k}}^{(j_{truncate})} \rightarrow v^*$。
特别的 truncated policy iteration 有：
如果 $v_{\pi_{0}}^{(0)} \le v_{\pi_{0}}^{(1)}$，且 $v_{\pi_{0}}^{(0)} = v_{0}$，则有:
$$v_{\pi_{k}}^{(j)} \ge v_{\pi_{k}}^{(j-1)}$$
也有:
$$v_{\pi_{k}}^{(j)} \ge v_{k}$$

**Summary:**
一般情形下我们有收敛速度:
$$V(\text{value iteration}) \le V(\text{truncated policy iteration}) \le V(\text{policy iteration})$$

## Chapter 5: MC ways for model-free cases

引言：上述的方法都是基于我们知道 $q(r|s,a), q(s'|s,a)$ 的情形，但其实一般情况我们很难知道这些，以下的算法还是基于有限的情形。

### 1. 大数定理

对于随机变量 $X$，我们想求出 $E[X]$。
我们通过采样得到了 $\{x_{1}, x_{2}, ..., x_{N}\}$，我们记采样的数据的平均值为 $\bar{x}_{N}$。
于是我们有:
$$E[X] = E[\bar{x}_{N}]$$
$$Var[X] = \frac{1}{N} Var[\bar{x}_{N}]$$
再根据切比雪夫不等式:
$$P(|\bar{x}_{N} - E[\bar{x}_{N}]| \ge \epsilon) \le \frac{Var(\bar{x}_{N})}{\epsilon^2}$$
可知随着 $N$ 趋于无穷大，我们就能以概率 1 逼近 $E[X]$。

### 2. MC-based algorithm iteration

首先选定一个初始策略 $\pi_{0}$，该算法源自于 policy iteration。

**Step 1: Policy evaluation**
让 agent 从每一个 $(s,a)$ 出发，得到一个 trajectory，作为 $E[G_{t}|S_{t} = s, A_{t} = a]$ 的采样，之后我们近似得到了所有的 $q_{\pi_{k}}(s,a)$。

**Step 2: Policy improvement**
接着我们有:
$$\pi_{k+1}(s) = \argmax_{\pi} \sum_{a \in A(s)} \pi(a|s)q_{\pi_{k}}(s,a)$$
注意该算法难以实现因为需要的数据太多。

### 3. MC-exploring starts

是 MC-based algorithm iteration 的优化，具体体现在数据利用率的方面上。
注意看，一个 trajectory 表现为:
$$S_{t} \xrightarrow{A_{t}} R_{t+1}, S_{t+1} \xrightarrow{A_{t+1}} R_{t+2}, S_{t+2} \xrightarrow{A_{t+2}}...$$
从 $S_{t+1}, A_{t+1}$ 往后我们可以看作一个新的 trajectory 来更新 $q_{\pi_{k}}(S_{t+1}, A_{t+1})$。
现在指出值得注意的两个点：
1. 在采集 trajectory 的时候我们不可能从无穷步，由于 $\gamma$ 的存在我们只需要走到 return 大致收敛的时候即可。
2. 在反复利用 trajectory 的时候，如果遇到重复的 $(s,a)$ 应该结束利用，因为我们的策略是 greedy 的，即确定性的，意味着在相同的状态下我们会做出一模一样的选择，这意味着大概率之后的路径与之前差不多相同，效果不明显了。

### 4. $\epsilon$-greedy policy

记在状态 $s$ 下我们选出的最优的动作为 $a^*$，即:
$$q_{\pi_{k}}(s,a^*) = \max_{a \in A(s)} q_{\pi_{k}}(s,a)$$
在上述基础上，在更新策略时，我们从:
$$\pi_{k+1}(s) = \argmax_{\pi} \sum_{a \in A(s)} \pi(a|s)q_{\pi_{k}}(s,a)$$
更改为:
$$\pi(a|s) = \begin{cases} \dfrac{\epsilon}{|A(s)|}, & \text{if } a \ne a^* \\ 1 - \dfrac{\epsilon}{|A(s)|}(|A(s)| - 1), & \text{if } a = a^* \end{cases}$$
这里指出几个性质：
1. 我们在该策略下可以使用 every visit 了，即在反复利用 trajectory 的时候即使遇到重复的 $(s,a)$ 我们也计入。
2. 但是这样的算法只保证收敛到 $\epsilon-greedy$ 下的最优策略，解决它可以让 $\epsilon$ 阶段性变小直至趋于 0。

## Chapter 6: RM Algorithm

本章节旨在为后面的算法学习打下理解的基础。

### 1. Problem statement

我们想要解出方程:
$$g(w) = 0$$
其中 $g$ 是可导函数。
特别的我们在对 $g$ 的函数值测量时可能会有所误差，对于参数 $w$，我们会得到 $g(w)+\eta$，我们记:
$$\hat{g}(w,\eta) = g(w)+\eta$$

### 2. Algorithm introduction

如果我们有:
1. $\{\alpha_{k}\}$ 是一个数列，且:
   $$\sum_{k=1}^{\infty} \alpha_{k} = \infty, \sum_{k=1}^{\infty} \alpha_{k}^2 < \infty$$
2. 有 $\forall w$，都有:
   $$0 < c_{1} \le \nabla_{w}g(w) \le c_{2}$$
3. 对于序列:
   $$w_{k+1} = w_{k} - \alpha_{k}\hat{g}(w_{k}, \eta_{k})$$
   我们有 $\forall k$:
   $$E[\eta_{k}|w_{k}] = 0, E[\eta^2|w_{k}] < \infty$$
那么我们有 $w_{k} \rightarrow w^*$，其中 $g(w^*) = 0$。

## Chapter 7: Stochastic gradient descent (SGD)

本章节就利用到了上一章节的 RM 算法。

### 1. Problem statement

我们想要找到函数 $J(w) = E[f(w,X)]$ 的最小值，其中 $w$ 是参数，$X$ 是随机变量。
即我们要求解:
$$\min_{w} J(w) = E[f(w,X)]$$

### 2. Algorithm introduction

**Method 1: Gradient descent (GD)**
$$w_{k+1} = w_{k} - \alpha_{k}\nabla_{w}E[f(w_{k},X)] = w_{k} - \alpha_{k}E[\nabla_{w}f(w_{k},X)]$$

**Method 2: Batch gradient descent (BGD)**
$$E[\nabla_{w}E[f(w_{k},X)]] \approx \frac{1}{n}\sum_{i=1}^{n} \nabla_{w}f(w_{k},x_{i})$$
$$w_{k+1} = w_{k} - \alpha_{k} \frac{1}{n} \sum_{i=1}^{n} \nabla_{w}f(w_{k},x_{i})$$

**Method 3: Stochastic gradient descent (SGD)**
$$w_{k+1} = w_{k} - \alpha_{k}\nabla_{w}f(w_{k},x_{k})$$

现在给随机梯度下降的收敛条件：
1. $$0 < c_{1} \le \nabla_{w}^2f(w,X) \le c_{2}$$
2. $$\sum_{k=1}^{\infty} \alpha_{k} = \infty, \sum_{k=1}^{\infty} \alpha_{k}^2 < \infty$$
3. $$\{x_{k}\}_{k=1}^{\infty} \quad is \quad iid$$

then, 我们有 $w_{k} \rightarrow w^*$ with probability 1。

### 3. The relative error of stochastic gradient descent

定义相对误差:
$$\xi_{k} = \frac{|\nabla_{w}f(w_{k},x_{k}) - E[\nabla_{w}f(w_{k},X)]|}{|E[\nabla_{w}f(w_{k},X)]|}$$
since $E[\nabla_{w}f(w^*,X)] = 0$，我们有:
$$\xi_{k} = \frac{|\nabla_{w}f(w_{k},x_{k}) - E[\nabla_{w}f(w_{k},X)]|}{|E[\nabla_{w}f(w_{k},X)]|} = \frac{|\nabla_{w}f(w_{k},x_{k}) - E[\nabla_{w}f(w_{k},X)]|}{|E[\nabla_{w}f(w_{k},X)] - E[\nabla_{w}f(w^*,X)]|}$$
接着通过 Lagrange 中值定理，有:
$$\xi_{k} = \frac{|\nabla_{w}f(w_{k},x_{k}) - E[\nabla_{w}f(w_{k},X)]|}{|E[\nabla_{w}^2 f(\hat{w_{k}},X)(w_{k}-w^*)]|}$$
where $\hat{w_{k}}$ 在 $w^*$ 与 $w_{k}$ 之间。
又有:
$$\nabla_{w}^2 f \ge c1 > 0$$
则有:
$$\xi \le \frac{|\nabla_{w}f(w_{k},x_{k}) - E[\nabla_{w}f(w_{k},X)]|}{c_{1}|(w_{k}-w^*)|}$$
所以可见，在 $w_{k}$ 离 $w^*$ 较远的时候，相对误差较小，反之则较大。

## Chapter 8: TD learning

以下算法还是针对有限的情形。
在前面我们发现，如果没有模型支持，我们就需要足够的数据去求解。

### 1. TD learning in state value estimation

**review**: 我们有:
$$v_{\pi}(s) = E[R_{t+1} + \gamma v_{\pi}(S_{t+1})|S_{t} = s]$$
即我们要解出方程:
$$x - E[R_{t+1} + \gamma v_{\pi}(S_{t+1})|S_{t} = s] = 0$$
因此通过 RM Algorithm，我们取递推式:
$$v_{t+1}(s) = v_{t}(s) - \alpha_{t}(s) \big[ v_{t}(s) - [r_{t+1} + \gamma v_{t}(s')] \big]$$
沿用 $S = \{s_{1}, s_{2}, ..., s_{n}\}$，初始我们初始化所有 $v_{\pi}(s)$，当 agent 得到了 $(S_{t}, R_{t+1}, S_{t+1})$ 时，我们可以用它来更新我们的估计，即:
$$v_{t+1}(S_{t}) = v_{t}(S_{t}) - \alpha_{t}(S_{t}) \big[ v_{t}(S_{t}) - [r_{t+1} + \gamma v_{t}(S_{t+1})] \big]$$
我们定义:
1. **TD error**: $\xi_{t} = \big[ v_{t}(S_{t}) - [r_{t+1} + \gamma v_{t}(S_{t+1})] \big]$
2. **TD target**: $\bar{v}_{t} = r_{t+1} + \gamma v_{t}(S_{t+1})$

这意味着:
$$\xi_{t} = v_{t}(S_{t}) - \bar{v}_{t}$$
TD target 表示了我基于未来的当前的回报做出的猜测，TD error 表示了我之前做出的预测和当前的预测的差别大小。

### 2. Sarsa Algorithm

之前我们要得到最优策略还要通过 state value 计算 action value，这里给出直接估计 action value 的算法。
一样的，我们有:
$$q_{\pi}(s,a) = E[R_{t+1} + \gamma q_{\pi}(s',a')|(s,a)]$$
则对于每个 $(s,a)$，我们要解出方程:
$$x - E[R_{t+1} + \gamma q_{\pi}(s',a')|(s,a)] = 0$$
我们先对每个 $q_{0}(s_{i}, a_{j})$ 进行初始化。

当我们的 agent 获取了数据 $(S_{t}, A_{t}, R_{t+1}, S_{t+1}, A_{t+1})$，我们更新估计:
$$q_{t+1}(S_{t}, A_{t}) = q_{t}(S_{t}, A_{t}) - \alpha_{k}(S_{t}, A_{t}) \big[ q_{t}(S_{t}, A_{t}) - [R_{t+1} + \gamma q_{t}(S_{t+1}, A_{t+1})] \big]$$

我们可以得到算法步骤：
* 首先初始化，初始化所有 $q_{0}(s_{i}, a_{j})$，再初始化一个策略 $\pi_{0}$。
* 由 agent 产生 $(S_{t}, A_{t}, R_{t+1}, S_{t+1}, A_{t+1})$ 的数据，然后 update q-value:
  $$q_{t+1}(S_{t}, A_{t}) = q_{t}(S_{t}, A_{t}) - \alpha_{k}(S_{t}, A_{t}) \big[ q_{t}(S_{t}, A_{t}) - [R_{t+1} + \gamma q_{t}(S_{t+1}, A_{t+1})] \big]$$
* 然后更新策略:
  $$\pi_{k+1}(a|S_{t}) = 1 - \frac{\epsilon}{|A(s)|}(|A(s)| - 1)\text{ if }a = \argmax_{a} q_{t+1}(S_{t}, a)$$
  $$\pi_{k+1}(a|S_{t}) = \frac{\epsilon}{|A(s)|} \text{ otherwise}$$
* 如果有多个极大值点，我们随机选一个。

注意 Sarsa 边更新 q-value，边更新策略，这样能防止 q-value 收敛于不好的策略，同时防止 agent 通过不好的策略对差的状态动作做过度的探索。

### 3. Expected Sarsa

我们有:
$$q_{\pi}(s,a) = E[R_{t+1} + \gamma E[q_{\pi}(s',a')|(s,a)]]$$
因此我们的更新公式变为:
$$q_{t+1}(S_{t}, A_{t}) = q_{t}(S_{t}, A_{t}) - \alpha_{k}(S_{t}, A_{t}) \big[ q_{t}(S_{t}, A_{t}) - [R_{t+1} + \gamma E[q_{t}(S_{t+1}, A_{t+1})|(S_{t}, A_{t})] \big]$$
要注意:
$$E[q_{t}(S_{t+1}, A_{t+1})|(S_{t}, A_{t})] = \sum_{a \in A(S_{t+1})} \pi_{t}(a|S_{t+1})q_{t}(S_{t+1}, a) = v_{t}(S_{t+1})$$
之后依然有策略的更新，这里省略。

值得注意的是，expected Sarsa 虽然增加了计算量，但是由于其取期望的行为，导致其收敛得更快更平稳，同时其减少了近似的期望中包含的随机变量，能容忍更高的学习率。

### 4. n-step Sarsa

回顾，在 Sarsa Algorithm 中我们利用:
$$q_{\pi}(s,a) = E[R_{t+1} + \gamma q_{\pi}(S_{t+1}, A_{t+1})|(s,a)]$$
在 MC Algorithm 中我们利用:
$$q_{\pi}(s,a) = E[R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + ... |(s,a)]$$
自然地，n-step Sarsa 利用:
$$q_{\pi}(s,a) = E[R_{t+1} + \gamma R_{t+2} + ... + \gamma^{n-1} R_{t+n} + \gamma^n q_{\pi}(S_{t+n}, A_{t+n}) |(s,a)]$$

那么其更新的递推式就是:
$$q_{t+1}(S_{t}, A_{t}) = q_{t}(S_{t}, A_{t}) - \alpha_{k}(S_{t}, A_{t}) \big[ R_{t+1} + \gamma R_{t+2} + ... + \gamma^{n-1} R_{t+n} + \gamma^n q_{t}(S_{t+n}, A_{t+n}) \big]$$

### 5. Q-learning

回顾，我们有最优策略其实是 Bellman optimality equation 的唯一不动点，在最优策略下，我们有:
$$q_{\pi^*}(s,a) = E[R_{t+1} + \gamma \max_{a' \in A(s')} q_{\pi^*}(s',a')|(s,a)]$$
因此，对任意的 $(s,a)$，我们要求解方程:
$$q(s,a) - E[R_{t+1} + \gamma \max_{a' \in A(s')} q(s',a')|(s,a)] = 0$$
我们得到递推公式:
$$q_{t+1}(S_{t}, A_{t}) = q_{t}(S_{t}, A_{t}) - \alpha_{k}(S_{t}, A_{t}) \big[ q_{t}(S_{t}, A_{t}) - [R_{t+1} + \gamma \max_{a \in A(S_{t+1})} q_{t}(S_{t+1}, a)] \big]$$
特别地，我们发现 $q_{t}(s_{i}, a_{j})$ 直接收敛于最优策略下的 action value。

因此，我们其实不需要边更新 $q_{t}(s_{i}, a_{j})$ 边更新策略，相反，我们可以设置一个 target policy 和一个 behavior policy，我选择具有探索性的 behavior policy 来获取数据，只更新 target policy，这即是 off-policy 的迭代。
所以，之前的算法中，behavior policy 与 target policy 相同，是 on-policy 的迭代。

当然我们也可以把 Q-learning 设计成 on-policy 的形式，即边更新 $q_{t}(s_{i}, a_{j})$ 边更新 policy，但是效果不如 off-policy 的形式。

值得注意的是，该算法的收敛性是不依赖于on-policy更新策略的

## Chapter 9: Value function approximation

在大多数情形，我们常常不得不面对 $S$ 是无限集的情况，在这种状况下，我们想要求出 $v_{\pi}$，我们可以假设它是一个针对状态 $s$ 为变量的函数，我们去进行函数拟合。

则我们有目标函数:
$$J(w) = E[(v_{\pi}(s) - \hat{v}(s,w))^2]$$

我们的目标就是去尽可能 minimize J(w)，让我们自己设置的状态函数 $\hat{v}(s,w)$ 尽可能的接近于真实的状态函数，其中 $w$ 是我们人为设置的调节函数值的参数。

接下来我们回到有限的情形以方便介绍。

### 1. The distribution of s

一般来说我们会想到:
$$J(w) = \frac{1}{|S|} \sum_{s \in S} (v_{\pi}(s) - \hat{v}(s,w))^2$$

但是这样子其实不好，因为在策略 $\pi$ 下，其实有一些状态更容易被访问，相应地，我们也应该要求我们的 $\hat{v}(s,w)$ 在这些状态下的值更加逼近真实值，因此我们应该根据 policy 去得到合适的 distribution of state。

我们在策略 $\pi$ 下，走一个很长的 trajectory，我们定义 $n_{\pi}(s)$ 为状态 $s$ 在这个 trajectory 中出现的次数。
这里，我们定义对状态 $s$ 的概率分布:
$$d_{\pi}(s) \approx \frac{n_{\pi}(s)}{\sum_{s' \in S} n_{\pi}(s')}$$

我们可以证明，在合适的条件下，随着 trajectory 的长度趋于无穷，我们有 $d_{\pi}$ 收敛于确定的值，且保持:
$$\sum_{s \in S} d_{\pi}(s) = 1$$
且有:
$$d_{\pi} = P_{\pi}^T d_{\pi}$$

### 2. How to minimize J(w)

我们有:
$$\begin{aligned} \nabla_{w}J(w) & = \nabla_{w}E[(v_{\pi}(s) - \hat{v}(s,w))^2] \\ & = E[\nabla_{w}(v_{\pi}(s) - \hat{v}(s,w))^2] \\ & = 2E[(v_{\pi}(s) - \hat{v}(s,w))(-\nabla_{w}\hat{v}(s,w))] \\ & = -2E[(v_{\pi}(s) - \hat{v}(s,w))(\nabla_{w}\hat{v}(s,w))] \end{aligned}$$
值得注意的是，这是适用于无限的情形的公式。

接着，by gradient descent algorithm，我们有:
$$w_{k+1} = w_{k} - \alpha_{k}\nabla_{w}J(w_{k})$$

因此我们有:
$$w_{k+1} = w_{k} + \alpha_{k}E[(v_{\pi}(s) - \hat{v}(s,w_{k}))(\nabla_{w}\hat{v}(s,w_{k}))]$$

接着，by SGD，我们记 $s_{t}$ is a sample of S，我们有:
$$w_{k+1} = w_{k} + \alpha_{k}E[(v_{\pi}(s_{t}) - \hat{v}(s_{t},w_{k}))(\nabla_{w}\hat{v}(s_{t},w_{k}))]$$

但是这个算法还是不可解的，因为我们不知道 $v_{\pi}(s_{t})$。

第一种方法，通过 MC，我们有 $g_{t}$ 作为从 $s_{t}$ 出发得到的一个 return，我们有:
$$w_{k+1} = w_{k} + \alpha_{k}(g_{t} - \hat{v}(s_{t},w_{k}))(\nabla_{w}\hat{v}(s_{t},w_{k}))$$

第二种方法，我们通过 TD learning，记 $R_{t+1} + \gamma\hat{v}(s_{t+1},w_{t})$ 为我们的一个近似，我们有:
$$w_{k+1} = w_{k} + \alpha_{k}(R_{t+1} + \gamma\hat{v}(s_{t+1},w_{t}) - \hat{v}(s_{t},w_{k}))(\nabla_{w}\hat{v}(s_{t},w_{k}))$$

值得点出的是，上述的更新公式适用于无限的情形，有限的 $S$ 只是上述的特例。
在无限的情形下，policy $\pi$ 可以当作一个关于 $(s,a)$ 的函数。
但是无限情形下一般只能收敛到局部最优解。

### 3. Sarsa with function approximation

该算法考虑有限的情形。
在上述，我们希望让我们自己的状态函数 $\hat{v}(s,w)$ 接近于真实的 $v_{\pi}$，在本算法下，我们有自己的动作函数 $\hat{q}(s,a,w)$，我们希望它接近于真实的 $q_{\pi}(s,a)$。

我们的目标函数是:
$$J(w) = E[(q_{\pi}(s,a) - \hat{q}(s,a,w))^2]$$

同样的，根据:
$$q_{\pi}(s,a) = E[R_{t+1} + \gamma q_{\pi}(s',a')|(s,a)]$$

我们有更新公式:
$$w_{t+1} = w_{t} - \alpha_{t} \big[ R_{t+1} + \gamma \hat{q}_{t}(S_{t+1}, A_{t+1}, w_{t}) - \hat{q}(S_{t}, A_{t}, w_{t}) \big] \nabla_{w}\hat{q}(S_{t}, A_{t}, w_{t})$$

同样的，根据前面的 Sarsa Algorithm，我们也要同时改进策略:
$$\begin{aligned} & \pi(a|S_{t}) = 1 - \frac{\epsilon}{|A(s)|}(|A(s)| - 1) \text{ if } a = \argmax_{a} \hat{q}(S_{t}, a, w_{t+1}) \\ & \pi(a|S_{t}) = \frac{\epsilon}{|A(s)|} \text{ otherwise } \end{aligned}$$

### 4. Q-learning with function approximation

该算法适用于有限情形。

这里，我们的目标函数是:
$$J(w) = E \big[ (E[R_{t+1} + \gamma \max_{a' \in A(s')} q_{\pi^*}(s',a')|(s,a)] - \hat{q}(s,a,w))^2 \big]$$

我们用:
$$R_{t+1} + \gamma \max_{a \in A(S_{t+1})} \hat{q}(S_{t+1}, a, w_{t})$$
去近似:
$$E[R_{t+1} + \gamma \max_{a' \in A(s')} q_{\pi^*}(s',a')|(S_{t}, A_{t})]$$

因此我们有更新公式:
$$w_{t+1} = w_{t} + \alpha_{k} \big[ R_{t+1} + \gamma \max_{a \in A(S_{t+1})} \hat{q}(S_{t+1}, a, w_{t}) - \hat{q}(S_{t}, A_{t}, w_{t}) \big] (\nabla_{w}\hat{q}(S_{t}, A_{t}, w_{t}))$$

同样的，由前面的 Q-learning 算法我们知道，我们既可以设计它为 on-policy，也可以设计为 off-policy。

现在阐述为什么 3，4 的算法适用于有限情形:
1. 回顾随机梯度下降的收敛条件，它要求我们的取样是 iid 的，但是很明显，在我们这里的取样中我们通过 agent 跑 trajectory 来获取数据，意味着在状态 $s$，其相邻的状态更容易访问到，这样导致随机梯度下降很难收敛到好的解。
2. 为什么有限情形可以，是因为有限情形我们只需要让我们的目标函数在有限个点上足够接近即可，不要求泛化性，这降低了解的要求，且随着数据的增大，每个点都有足够的数据来更新。
3. 尤其是算法中策略的 $\epsilon$-greedy 更新，Q-learning中取max的操作一般只适用于有限情形

### 5. Deep Q-learning

该算法适用于有限的情形。

在本算法中，目标函数有所变化，是:
$$J(w) = E \big[ (E[R_{t+1} + \gamma \max_{a' \in A(s')} \hat{q}(s',a',w)|(s,a)] - \hat{q}(s,a,w))^2 \big]$$

但是这样导致求导函数过于复杂，我们令 $y = E[R_{t+1} + \gamma \max_{a' \in A(s')} \hat{q}(s',a',w)|(s,a)]$ 并假设 $y$ 是一个不关于 $w$ 的函数，即我们采用半梯度。

为了此，我们可以设置两个函数:
1. $\hat{q}(s,a,w)$ 是主网络。
2. $\hat{q}(s,a,w^T)$ 是目标网络。

则我们的目标函数可以写成:
$$J(w) = E \big[ (E[R_{t+1} + \gamma \max_{a' \in A(s')} \hat{q}(s',a',w^T)|(s,a)] - \hat{q}(s,a,w))^2 \big]$$

其实是与刚刚的 Q-learning with function approximation 本质很像。

特别的，我们通过神经网络来表达 $\hat{q}(s,a,w)$，$\hat{q}(s,a,w^T)$，$w$，$w^T$ 是两个网络的参数。

因此，我们的梯度为:
$$\nabla_{w}J(w) = -2E \big[ (E[R_{t+1} + \gamma \max_{a' \in A(s')} \hat{q}(s',a',w^T)|(s,a)] - \hat{q}(s,a,w)) \nabla_{w}\hat{q}(s,a,w) \big]$$

并且，我们设置参数 $M$，当主网络更新了 $M$ 次之后，将 $w$ 赋值给 $w^T$。

同时，为了使用随机梯度下降，我们采用 Experience replay 的技巧:
即我们 agent 获取完数据后，我们将数据依照 $(s,a,r,s')$ 收集起来到集合 $B$，每次我们从 $B$ 中随机抽取一个 batch 来更新。

不难看出来，该算法很容易设计成 off-policy。

值得说明的是，在 Bellman optimality equation 下，我们目标函数里这个期望 $E[R_{t+1} + \gamma \max_{a' \in A(s')} \hat{q}(s',a',w^T)|(s,a)]$ 其实和你当下的 $(s,a)$ 的 distribution 无关，它其实是只和环境有关的，这意味着我们会收敛到最优解。

## Chapter 10: Policy gradient

### 1. Introduction

本章考虑有限的情形。

在之前我们都是根据状态函数或者动作函数求导来更新，有没有可能是根据策略的函数来更新呢?

策略的函数我们可以写成:
$$\pi(a|s,\theta)$$

其中，$\theta$ 是一个参数，可以是高维向量，策略函数的作用是给它一个状态 $s$，它会输出 $(p(a_{1}|s), p(a_{2}|s), ..., p(a_{n}|s))$。

它也可以写成 $\pi(a,s,\theta), \pi_{\theta}(a,s)$ 等形式。

第二步，我们需要设置一些 metrics (or objective function) 来衡量策略的价值，我们记作 $J(\theta)$。

第三步，我们的目标是通过梯度上升来最大化目标函数或指标，即:
$$\theta_{t+1} = \theta_{t} + \alpha \nabla_{\theta}J(\theta)$$

### 2. $\bar{v}_{\pi}$

我们定义:
$$\bar{v}_{\pi} = \sum_{s \in S} d(s)v_{\pi}(s)$$

其中 $d(s)$ 是关于状态 $s$ 的 distribution，关于它的选取有三种情况:
1. $d$ 与 $\pi$ 无关，这种情况我们记 $d$ 为 $d_{0}$，$\bar{v}_{\pi}$ 为 $\bar{v}_{\pi}^0$。
   可以选取 $d_{0}(s) = \frac{1}{|S|}$，也可以选取 only $d_{0}(s_{0}) = 1$，其中 $s_{0}$ 为出发的状态，这种情况适用于每次都从同一个状态出发的情况。

2. $d$ 与 $\pi$ 有关，我们记 $d$ 为 $d_{\pi}$，它一般就是我们之前讨论过的状态在策略下的分布，它满足:
   $$d_{\pi} = P_{\pi}^T d_{\pi}$$
   在上述的 $d_{\pi}$ 下，我们有:
   $$\bar{v} = \sum_{s \in S} d_{\pi}(s)v_{\pi}(s) = E \big[ \sum_{t = 0}^{\infty} \gamma^t R_{t+1} \big]$$

### 3. $\bar{r}_{\pi}$

在这里，我们沿用上述 $d_{\pi}$。

我们有:
$$r_{\pi}(s) = \sum_{a \in A(s)} \pi(a|s) \sum_{r} p(r|s,a)r$$

我们定义:
$$\bar{r}_{\pi} = \sum_{s \in S} d_{\pi}(s)r_{\pi}(s)$$

我们可以证明它有几个等价定义:
$$\begin{aligned} \bar{r}_{\pi} = \sum_{s \in S} d_{\pi}(s)r_{\pi}(s) & = \lim_{n \to \infty} \frac{1}{n} E[R_{t+1} + R_{t+2} + ... + R_{t+n} | S_{t} = s_{0}] \\ & = \lim_{n \to \infty} E \big[ \sum_{k=1}^{n} R_{t+k} | S_{t} = s_{0} \big] = \lim_{n \to \infty} E \big[ \sum_{k=1}^{n} R_{t+k} \big] = \lim_{k \to \infty} E[R_{t+k}] \end{aligned}$$

特别地，我们有:
$$\bar{r}_{\pi} = (1-\gamma)\bar{v}_{\pi}$$

所以说这两个 metric 其实等价。

### 4. Gradients of the metrics

因此我们可以选取 $J(\theta) = \bar{v}_{\pi} \quad or \quad \bar{r}_{\pi} \quad or \quad \bar{v}_{\pi}^{0}$。

则，我们有:
$$\nabla_{\theta}J(\theta) \simeq \sum_{s \in S} \eta(s) \sum_{a \in A(s)} \nabla_{\theta}\pi(a|s,\theta)q_{\pi}(s,a)$$

注意 $\simeq$ 的含义，它可以是等于，也可以是约等于，也可以是成比例等于。

注意 $\eta(s)$ 是关于 $s$ 的某种 distribution，不同的 $J(\theta)$，有不同的具体含义。

在这里先指出 $\gamma$ 也有可能等于 1 的情况，这种情况称为 undiscounted case，之前的称为 discounted case。

先给出具体的情形：
1. 第一种:
   $$\nabla_{\theta}\bar{r}_{\pi} \simeq \sum_{s \in S} d_{\pi}(s) \sum_{a \in A(s)} \nabla_{\theta}\pi(a|s,\theta)q_{\pi}(s,a)$$
   当 $\gamma$ 等于 1 时是严格等于，当 $\gamma$ 小于 1 时是约等于。
   且我们有:
   $$\nabla_{\theta}\bar{v}_{\pi} = \frac{1}{1 - \gamma} \nabla_{\theta}\bar{r}_{\pi}$$

2. 第二种:
   $$\nabla_{\theta}\bar{v}_{\pi}^0 = \sum_{s \in S} \rho_{\pi}(s) \sum_{a \in A(s)} \nabla_{\theta}\pi(a|s,\theta)q_{\pi}(s,a)$$
   这里的 $\rho_\pi$ 就是论文中常出现的折扣状态访问分布

第二种其实更加实用

现在给出关于 $\nabla_{\theta}J(\theta)$ 的一种有用的形式:
$$\nabla_{\theta}J(\theta) = \underset{s \sim \eta, a \sim \pi(s,\theta)}{E} [(\nabla_{\theta} \ln \pi(a|s,\theta))q_{\pi}(s,a)]$$

这种形式很有用，意味着我们能使用随机梯度上升，但是这也要求我们的策略函数的输出不能有 0 分量，我们采取在其输出后加一个 softmax，即:
$$\pi(a|s,\theta) = \frac{e^{h(s,a,\theta)}}{\sum_{a' \in A(s)} e^{h(s,a',\theta)}}$$

### 5. Gradient ascent

我们有:
$$\theta_{t+1} = \theta_{t} + \alpha E \big[ (\nabla_{\theta} \ln \pi(a|s, \theta_{t})) q_{\pi}(s,a) \big]$$

那么通过随机梯度上升，我们有:
$$\theta_{t+1} = \theta_{t} + \alpha (\nabla_{\theta} \ln \pi(A_{t}|S_{t}, \theta_{t})) q_{\pi}(S_{t}, A_{t})$$

当 $\eta \simeq d_{\pi}$ 时，我们就可以通过 agent 在策略 $\pi$ 下获取数据来更新，特别的，我们也应该设计成 on-policy，防止参数收敛于不好的策略等。

特别地，我们不知道 $q_{\pi}(s,a)$，我们也可以通过 agent 跑出的 trajectory 更新路径上所有的 $(s,a)$ 的 q-value。

因此，梯度上升更新公式可以写成:
$$\theta_{t+1} = \theta_{t} + \alpha (\nabla_{\theta}ln\pi(A_{t}|S_{t}, \theta_{t})) (q_{t}(S_{t}, A_{t}))$$

具体流程如下:
* 有数据 $(S_{0}, A_{0}, R_{1}, ..., S_{T-1}, A_{T-1}, R_{T})$
* For $t=0, 1, 2, ..., T-1$:
  1. Value update:
     $$q_{t}(S_{t}, A_{t}) = \sum_{k = t+1}^{T} \gamma^{k-t-1}R_{k}$$
  2. Policy update:
     $$\theta_{t+1} = \theta_{t} + \alpha (\nabla_{\theta}\pi(A_{t}|S_{t}, \theta_{t})) (q_{t}(S_{t}, A_{t}))$$

## Chapter 11: Actor-Critic

### 1. The simplest actor-critic

在上面，我们用 MC 的方法来近似 $q_{\pi}(s,a)$，同样的，我们也可以通过 function approximation 的方法来近似。

我们设置动作函数 $\hat{q}(s,a,w)$。

我们有:
$$\begin{aligned} & w_{t+1} = w_{t} + \alpha_{w}[R_{t+1} + \gamma \hat{q}(S_{t+1}, A_{t+1}, w_{t}) - \hat{q}(S_{t}, A_{t}, w_{t})] \nabla_{w}\hat{q}(S_{t}, A_{t}, w_{t}) \\ & \theta_{t+1} = \theta_{t} + \alpha_{\theta}(\nabla_{\theta} \ln \pi(A_{t}|S_{t}, \theta_{t})) \hat{q}(S_{t}, A_{t}, w_{t+1}) \end{aligned}$$

### 2. Baseline

我们记 $b(s)$ 是一个关于状态 $s$ 的标量函数。

我们有:
$$\begin{aligned} \underset{s \sim \eta, a \sim \pi(s,\theta)}{E} \big[ \nabla_{\theta} \ln \pi(a|s,\theta) b(s) \big] & = \sum_{s \in S} \eta(s) \sum_{a \in A(s)} \pi(a|s,\theta) \nabla_{\theta} \ln \pi(a|s,\theta) b(s) \\ & = \sum_{s \in S} \eta(s) \sum_{a \in A(s)} \nabla_{\theta}\pi(s|a,\theta) b(s) \\ & = \sum_{s \in S} \eta(s) b(s) \sum_{a \in A(s)} \nabla_{\theta}\pi(a|s,\theta) \\ & = \sum_{s \in S} \eta(s) b(s) \nabla_{\theta} \sum_{a \in A(s)} \pi(a|s,\theta) = 0 \end{aligned}$$

因此我们有:
$$\begin{aligned} \nabla_{\theta}J(\theta) & = \underset{s \sim \eta, a \sim \pi(s,\theta)}{E} [(\nabla_{\theta} \ln \pi(a|s,\theta)) q_{\pi}(s,a)] \\ & = \underset{s \sim \eta, a \sim \pi(s,\theta)}{E} [(\nabla_{\theta} \ln \pi(a|s,\theta)) (q_{\pi}(s,a) - b(s))] \end{aligned}$$

我们称 $b(s)$ 为 baseline，虽然其不改变期望，但是它改变方差，能让方差尽可能的小。
the optimal baseline is:
$$b^*(s) = \frac{\underset{a \sim \pi(s)}{E} \big[||\nabla_{\theta} \ln \pi(a|s,\theta)||^2 q_{\pi}(s,a)\big]}{\underset{a \sim \pi(s)}{E} \big[||\nabla_{\theta} \ln \pi(a|s,\theta)||^2\big]}$$

但是其过于复杂，我们一般取:
$$b(s) = \underset{a \sim \pi(s)}{E} [q_{\pi}(s,a)] = v_{\pi}(s)$$

### 3. Advantage function

我们定义优势函数:
$$\xi_{\pi}(s,a) = q_{\pi}(s,a) - v_{\pi}(s)$$

我们有:
$$\xi_{\pi}(s,a) = E[R_{t+1} + \gamma v_{\pi}(s')|(s,a)] - v_{\pi}(s)$$

同样的，我们用函数 $\hat{v}(s,w)$ 来近似 $v_{\pi}(s)$。

则可以用:
$$\xi_{t} = R_{t+1} + \gamma \hat{v}(S_{t+1}, w_{t}) - \hat{v}(S_{t}, w_{t})$$

则算法更新过程可以写作:
1. 得到 $\xi_{t}$
2. Critic (value update):
   $$w_{t+1} = w_{t} + \alpha_{w} \xi_{t} \nabla_{w} \hat{v}(S_{t+1}, w_{t})$$
3. Actor (policy update):
   $$\theta_{t+1} = \theta_{t} + \alpha_{\theta} \xi_{t} (\nabla_{\theta} \ln \pi(A_{t}|S_{t}, \theta_{t}))$$

这是一个 on-policy 算法。

### 4. Importance sampling

根本目的：上述的算法都只能是 on-policy，我们想要 off-policy。

我们想要求出 $\{x_{i}\} \sim p_{0}$ 的 $\underset{x \sim p_{0}}{E}[x]$。
但是我们有 $\{x_{i}\} \sim p_{1}$。
我们可以通过 $\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_{i}$ 来近似 $\underset{x \sim p_{1}}{E}[x]$。
我们在定义:
$$\bar{f} = \frac{1}{n} \sum_{i=1}^{n} \frac{p_{0}(x_{i})}{p_{1}(x_{i})} x_{i}$$
则我们有 $\bar{f}$ 来近似 $\underset{x \sim p_{0}}{E}[x]$，这就是重要性采样。

在重要性采样下，我们的目标函数有所变化，即为:
$$J(\theta) = \sum_{s \in S} d_{\beta}(s) v_{\pi}(s) = \underset{s \sim d_{\beta}}{E}[v_{\pi}(s)]$$

其中，$\beta$ 是我们的 behavior policy，这是一种妥协，我们只能求出在我们的 behavior policy 下的最优解，这种情况我们的指标就是 $\bar{v}_{\pi}^0$。

由于我们通过 $\beta$ 收集数据，目标函数的导数也有所变化:
$$\nabla_{\theta}J(\theta) = \underset{s \sim \rho, a \sim \beta(s)}{E} \left[ \frac{\pi(a|s,\theta)}{\beta(a|s)} \nabla_{\theta} \ln \pi(a|s,\theta) q_{\pi}(s,a) \right]$$

但是我们的 baseline 依旧成立，即:
$$\nabla_{\theta}J(\theta) = \underset{s \sim \rho, a \sim \beta(s)}{E} \left[ \frac{\pi(a|s,\theta)}{\beta(a|s)} \nabla_{\theta} \ln \pi(a|s,\theta) (q_{\pi}(s,a) - v_{\pi}(s)) \right]$$

因此我们的更新公式可以写成:
$$\theta_{t+1} = \theta_{t} + \alpha_{\theta} \frac{\pi(A_{t}|S_{t}, \theta_{t})}{\beta(A_{t}|S_{t})} (\nabla_{\theta} \ln \pi(A_{t}|S_{t}, \theta_{t})) \xi(S_{t}, A_{t})$$

特别的，我们的状态函数的更新也需要变化，这也是因为采样的不同，而我们状态函数的目标函数的期望是基于 $s \sim \pi$ 的:
$$w_{t+1} = w_{t} + \alpha_{w} \frac{\pi(A_{t}|S_{t}, w_{t})}{\beta(A_{t}|S_{t})} \xi_{t} \nabla_{w} \hat{v}(S_{t}, w_{t})$$

更新套路相同。

### 5. Deterministic policy

现在只讨论 $\forall s, A(s)$ 无限的情形，但 $S$ 还是有限集。

这种情况下，$q_{\pi}(s,a)$ 固定第一个分量是一个可导的连续函数。

deterministic policy 意味着 agent 在每个状态下只会做相同的确定性的动作。
我们记这样的策略为 $\mu$。

我们选取状态分布与 $\mu$ 无关，那么我们有目标函数:
$$J(\theta) = \sum_{s \in S} d_{0}(s) v_{\mu}(s)$$

特别的，如果 $\gamma \in (0,1)$，我们有:
$$\nabla_{\theta}J(\theta) = \sum_{s \in S} \rho_{\mu}(s) \nabla_{\theta} \mu(s,\theta) (\nabla_{a} q_{\mu}(s,a))|_{a=\mu(s,\theta)}$$

同样的，我们也可以写成期望的形式，这里省略。

我们可以用随机上升来更新，即:
$$\theta_{t+1} = \theta_{t} + \alpha_{\theta} \nabla_{\theta} \mu(S_{t}, \theta_{t}) (\nabla_{a} q_{\mu}(S_{t}, a))|_{a = \mu(S_{t}, \theta_{t})}$$

当然我们也少不了对我们的动作函数 $\hat{q}(s,a,w)$ 的更新。

我们有:
$$\xi_{t} = R_{t+1} + \gamma \hat{q}(S_{t+1}, \mu(S_{t+1}, \theta_{t}), w_{t}) - \hat{q}(S_{t}, A_{t}, w_{t})$$

那么有:
$$w_{t+1} = w_{t} + \alpha_{w} \xi_{t} \hat{q}(S_{t}, A_{t}, w_{t})$$

接着，我们有:
$$\theta_{t+1} = \theta_{t} + \alpha_{\theta} \nabla_{\theta} \mu(S_{t}, \theta_{t}) (\nabla_{a} \hat{q}(S_{t}, A_{t}, w_{t+1}))|_{a = \mu(S_{t}, \theta_{t})}$$

我们知道TD-target ($R_{t+1} + \gamma q_{\mu}(S_{t+1},\mu(S_{t+1}$) 和当前的Bheavior策略无关，我们更新只需要数据 $(S_t,A_t,R_{t+1},S_{t+1})$ ，因此我们可以采取off-policy更新