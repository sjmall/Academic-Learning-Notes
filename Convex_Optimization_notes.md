# 凸优化学习笔记

## Chapter1: 凸集相关基础知识

### 仿射，凸，超平面

**1.仿射集合**

有 $C \in R^n$ ， $C$ 是仿射集合当前仅当:
$$\forall x_1,x_2 \in C,\ \theta \in R,\ \theta x_1 + (1-\theta)x_2 \in C$$

我们可以证明， $C$ 是仿射集合等价于:
$$\forall x_1,x_2,...,x_k \in C,\ \theta_1,\theta_2,...,\theta_k \in R,\ \text{且}\ \theta_1+\theta_2+...+\theta_k=1,\ \text{有}\ \theta_1 x_1 + \theta_2 x_2 + ... + \theta_k x_k \in C$$


>**证明**

有 $\theta_1 x_1 + ... + \theta_k x_k = \theta_1 x_1 + (1-\theta_1)\big(\frac{\theta_2}{1-\theta_1}x_2 + ... + \frac{\theta_k}{1-\theta_1}x_k)$

通过归纳法，我们假设在变量个数小于等于k-1时( $k\ge2$ )成立

>**得证**

我们可以证明， $C$ 是仿射集合当且仅当:
$$\forall x_0 \in C,\ 令\ V_{x_0} = \left\{x-x_0|x \in C \right\} ,\ 有\ V_{x_0}\ 是线性空间$$

>**证明**

**当 $C$ 是仿射集合时:**

$$\begin{aligned}
& \forall v_1,v_2 \in C,\ \forall \alpha,\beta \in R,\ 我们有: \\[2ex]
& \alpha(v_1 - x_0) + \beta(v_2 - x_0) = \alpha v_1 + \beta v_2 + (1 - \alpha - \beta)x_0 - x_0 \in V_{x_0}
\end{aligned}$$

**当等价条件满足时:**

$$\begin{aligned}
& \forall v_1,v_2 \in C,\ \theta_1,\theta_2 \in R\ 且\ \theta_1+\theta_2 = 1 \\[2ex]
& 有\ \theta_1(v_1 - x_0)+\theta_2(v_2-x_0) \in V_{x_0},\ 则\ \theta_1 v_1 + \theta_2 v_2 \in C
\end{aligned}$$

>**得证**

特别的， $V_{x_0}$ 与 $x_0$ 的选取无关，我们记 $\forall V_x,\ V = V_x$ ，我们称 $V$ 是仿射集合 $C$ 的仿射子空间，它的维数定义成仿射集合的维数

**2.仿射组合，仿射包，相对内部**

如果 $\theta_1 + \theta_2 + ... + \theta_k = 1$ ，则称 $\theta_1 x_1 + \theta_2 x_2 + ... + \theta_k x_k $ 是 $ x_1,x_2,...,x_k$ 的仿射组合

记集合 $C$ 的仿射包为 $affC$ ，它的定义是集合C中任意有限点的所有仿射组合构成的集合

+ $C \subseteq affC$

+ $affC$ 是包含集合 $C$ 的最小的仿射集合

记集合 $C$ 的相对内部为 $relintC$ ，它的定义是:
$$relintC = \left\{x \in C|\exists r \gt 0,\ s.t.\ B(x,r)\cap affC \subseteq C\right\}$$

可以理解为在 $relintC$ 的视角下，集合 $C$ 的内点的集合

对于一个集合 $C$ ，它的仿射维数就是其仿射包 $affC$ 的维数

值得注意的是，如果集合 $C$ 中存在有限个点的仿射组合是原点，那么 $affC$ 就是一个线性空间

**3.凸集**

有 $C \in R^n$ ，集合 $C$ 是凸集当且仅当:
$$\forall x_1,x_2 \in C,\ \forall \theta_1 + \theta_2 = 1\ 且\ \theta_1,\theta_2 \ge 0,\ 有\ \theta_1 x_1 + \theta_2 x_2 \in C$$

同样的，我们可以把等价条件扩展为:
$$\forall x_1,x_2,...,x_k \in C,\ \theta_1,\theta_2,...,\theta_k \in R,\ \text{且}\ \theta_1+\theta_2+...+\theta_k=1(\theta_1,\theta_2,...,\theta_k\ge 0),\ \text{有}\ \theta_1 x_1 + \theta_2 x_2 + ... + \theta_k x_k \in C$$

**4.凸组合，凸包**

如果 $\theta_1 + \theta_2 + ... + \theta_k = 1$ 且 $\theta_1,\theta_2,...,\theta_k \ge 0$ ，那么称 $\theta_1 x_1 + \theta_2 x_2 + ... \theta_k x_k$ 是 $x_1,x_2,...,x_k$ 的凸组合

同样的，我们记集合 $C$ 的凸包为 $convC$ ，其定义为:
$$convC = \left\{\theta_1 x_1 + ... + \theta_k x_k|x_i \in C,\theta_i \ge 0,\theta_1 + \theta_2 + ... + \theta_k = 1,k \in Z^+\right\}$$

同样的，凸包 $convC$ 是包含集合 $C$ 的最小的凸集

**5.超平面**

超平面 $A$ 的定义为:
$$A = \left\{x|a^Tx = b,a \ne 0,b \in R\right\}$$

超平面的等价表示为:
$$A = \left\{x|a^T(x - x_0) = b,a \ne 0,b \in R,a^T x_0 = b\right\} = \left\{x_0 + \left\{v|a^Tv = 0\right\}|a \ne 0,b \in R,a^T x_0 = b\right\}$$

半空间 $D$ 形如:
$$D = \left\{x|a^T x \le b,a \ne 0,b \in R\right\}$$

### 凸集相关定理

**1.闭凸集超平面分离定理**

>**定理:** 如果 $C \in R^n $ 是闭凸集且非空，且 $x_0 \notin C$ ，则存在超平面 $A$ 使得闭凸集 $C$ 与 $x_0$ 分离

>**证明**

记 $d = \inf_{x \in C}||x - x_0||$ ，那么能取得收敛点列 ${x_k}$ 使得:
$$\lim_{k \to +\infty}||x_k - x_0|| = d,\ \lim_{k\to+\infty}x_k = \mu$$

根据闭集的特性，有 $a \in C$ ，那么有 $||\mu - x_0|| = d \gt 0$

那么， $\forall x \in C,\ \forall \theta \in (0,1]$ ，我们有:
$$||\mu + \theta(x - \mu) - x_0||^2 \ge ||\mu - x_0||^2$$

展开后我们得到:
$$2(\mu - x_0)^T(x - \mu) + \theta||x - \mu||^2 \ge 0$$

令 $\theta \to 0^+$ ，令 $a = \mu - x_0,\ b_0 = (\mu - x_0)^T\mu$ ，我们有:
$$\forall x \in C,\ a^T x \ge b_0,\ 且\ a^T x_0 \lt b_0$$

并且我们有 $a \ne 0$

那么之后再让 $b$ 在区间 $[a^T x_0, b_0]$ 间取值，我们就可以得到想要的超平面实现分离或者严格分离

>**得证**

>**推论:** 如果 $X$ 是闭凸集 $C$ 中的随机变量，且 $E[X]$ 存在，那么有 $E[X] \in C$

>**证明**

如果 $E[X] \notin C$ ，那么存在 $a \ne 0,b\in R$ 使得 $\forall x\in C,a^T x \gt b,\ a^T E[X] \lt b$

那么我们有:
$$a^T E[X] = a^T \cdot \int_C x p(x)dx = \int_C a^T x\cdot p(x)dx \gt \int_C b\cdot p(x)dx = b$$

矛盾！

>**得证**

**2.严格凸组合扰动保持定理**

>**定理:** 设 $v_1,v_2,...,v_{n+1}\in R^n$ 仿射无关，且 $\theta_1+...+\theta_{n+1}=1,\ \theta_i>0$ 有 $p=\sum_{i=1}^{n+1}\theta_i v_i$ ， 则存在 $\epsilon>0$ ，使得：
$$
\forall w_i\in R^n,\ ||w_i-v_i||<\epsilon
$$
有存在 $\lambda_i>0$ 且 $\lambda_1+...+\lambda_{n+1}=1$ 使:
$$
p=\sum_{i=1}^{n+1}\lambda_i w_i
$$

>**证明**

因为 $v_1,...,v_{n+1}$ 仿射无关，所以 $v_1-v_{n+1},...,v_n-v_{n+1}$ 线性无关。
记：
$$
V=[v_1-v_{n+1},...,v_n-v_{n+1}]
$$

则：
$$
det(V)\neq0
$$

又因为行列式是连续函数，因此存在 $\epsilon>0$，使得 $\forall w_i\in R^n,\ ||w_i-v_i||\lt\epsilon$ , 有 $det(W)\neq0$

其中:
$$
W=[w_1-w_{n+1},...,w_n-w_{n+1}]
$$

那么存在 $\lambda_1,\lambda_2,...,\lambda_n$ 有
$$
p-w_{n+1} = \sum_{i=1}^{n}\lambda_i(w_i-w_{n+1})$$

因此: 
$$
\lambda=W^{-1}(p-w_{n+1})$$

又因为矩阵求逆连续，故:
$$
\lim_{\epsilon\rightarrow0^+}\lambda = V^{-1}(p-v_{n+1})$$

又有:
$$
p-v_{n+1} = \sum_{i=1}^{n}\theta_i(v_i-v_{n+1})
$$

因此存在足够小的 $\epsilon$ ，使得
$$
\lambda_i>0,\quad i=1,...,n
$$

令 $\lambda_{n+1}=1-\sum_{i=1}^{n}\lambda_i$ ，那么有 $p=\sum_i\lambda_iw_i$ ，且随着 $\epsilon$ 足够小，有 $\lambda_{n+1}\rightarrow\theta_{n+1}>0$

故不妨令 $\lambda_{n+1}>0$ ，那么我们有:
$$
\lambda_i>0,\sum_i\lambda_i=1,\ p=\sum_i\lambda_iw_i
$$

>**得证**

**3.凸集 $C$ 的闭包 $\bar{C}$ 的内点属于原凸集 $C$**

>**证明**

凸集的闭包是闭凸集，那么对于 $p \in int\bar{C}$ ，有 $\exists r \gt 0,\ s.t.\ \bar{B_r(p)} \subseteq \bar{C}$

记 $\epsilon_i$ 为 $R^n$ 中的 n 个标准正交基，得到一组 n+1 个仿射无关的向量:
$$p,\ p+r\epsilon_1,\ p+r\epsilon_2,\ ...\ ,\ p+r\epsilon_n$$

并且我们有:
$$p = \sum_{i=1}^{n}\frac{1}{n+1}(p+r\epsilon_i) + \frac{1}{n+1}p$$

因此，存在 $\epsilon \gt 0$ ，使得任意 $||w_1 - p|| \lt \epsilon,||w_i - p - r\epsilon_i||\lt\epsilon$ ，有 $p$ 是 $w_1,w_2,...,w_{n+1}$ 的凸组合

又有 $p,\ p+r\epsilon_1,\ ...,\ p+\epsilon_n$ 属于凸集 $C$ 或其边界

则我们可以取 $w_i$ 充分接近

>**得证**

**4.弱分离定理**

>**定理:** 如果有凸集 $C,D$ ，且 $C\cap D = \varnothing$ ，那么存在超平面至少将两个凸集弱分离，即:
$$\exists a \ne 0,b \in R,\ s.t.\ \forall c \in C,d \in D,\ 有\ a^T c \le b \le a^T d$$

>**证明**

记 $S = \left\{c - d|c \in C,d \in D\right\}$ ，那么有 $0 \notin S$ ，且 $S$ 是凸集

**case1: 如果 $0 \notin \bar{S}$**

那么根据闭凸集超平面分离定理，存在 $a \ne 0,b \in R$ ，使得 $\forall s \in S,\ a^T s + b \lt b$ ，因此我们有:
$$a^T c \lt a^T d$$

**case2:如果 $0 \in \bar{S}$**

那么我们有 $0 \ne int\bar{S}$ ，因此我们能找到点列 ${w_k} \notin \bar{S}$ 使得:
$$\lim_{k \to +\infty}w_k = 0$$

那么根据闭凸集超平面分离定理，我们可以取到 ${\alpha_k}$ 满足:
$$||\alpha_k|| = 1,\ 且\ \forall s \in S,\ 有\ \alpha_k^T w_k \gt \alpha_k^T s$$

又有 ${alpha_k}$ 是有界点列，那么其存在收敛子列，不妨记其中一个收敛子列收敛到 $\alpha$

我们有 $\alpha \ne 0$ ，且满足:
$$\forall s \in S,\ \lim_{k \to +\infty}a_k^T w_k = 0 \ge \alpha^T s$$

因此我们有:
$$\alpha^T c \le \alpha^T d$$

>**得证**

**5.凸函数的局部最小值即为全局最小值**

>**证明**

记 $f:R^n \to R$ ，如果 $x_0$ 是该函数的局部极小值点，则有:
$$\exists r \gt 0,\ s.t.\ \forall x \in B_r(x_0),\ f(x) \ge f(x_0)$$

此时，如果存在 $y_0$ 使得 $f(y_0) \lt f(x_0)$ ，那么有取 $t \in [0,1]$ ，令 $x = (1-t)x_0 + t y_0$ ，那么我们有:
$$f(x) \le (1-t)f(x_0)+tf(y_0)$$

那么我们有:
$$f(x) - f(x_0) \le t(f(y_0) - f(x_0))$$

因此 $x_0$ 的邻域内总有函数值更小的点

**6.凸函数梯度不等式**

>**定理:** 如果 $f:R^n \to R$ 是可导的凸函数，那么:
$$\forall x,y \in domf,\ f(x) \ge f(y) + {\nabla f(y)}^T(x - y)$$

**证明**

记 $z = (1-\theta)x + \theta y$ ，当 $n=1$ 时，同上我们有:
$$f(y) - f(x) \ge \frac{f(z) - f(x)}{\theta}$$

让 $\theta \to 0^+$ ，我们有:
$$f(y) - f(x) \ge f'(x)(y-x)$$

当 $n\ge2$ 时，我们令 $g(\theta) = f((1-\theta)x+\theta y)$ ，那么我们有:
$$g(1) - g(0) \ge g'(0)$$

展开即可

>**得证**

>**推论:** 可导凸函数的驻点一定是其全局最小值点

**6.二阶连续可微凸函数的等价定义**

>**定理:** 如果函数 $f:R^n \to R$ 是二阶连续可微函数，那么 $f$ 是凸函数的等条件就是 $H(f) \succeq 0$ 

>**证明**

我们知道 $H(f)$ 是对称矩阵

那么函数 $f$ 是凸函数等价成 $\forall x_1,x_2 \in domf$ ，我们都有$g(t) = f((1-t)x_1+tx_2)$ 在 $[0,1]$ 上是一个凸函数

我们已知一维下二阶连续可微函数是凸函数等价于其二阶导大于等于 0 ，我们记 $x = (1-t)x_1+tx_2$

我们又有:
$$g'(t) = \nabla f(x)^T(x_2 - x_1),\ g''(t) = (x_2-x_1)^T H(f)(x_2-x_1)$$

>**得证**
 
## Chapter2: 对偶

### 共轭函数

有函数 $f: R^n \to R$ ，那么其共轭函数的定义为:
$$f^*(y) = \sup_{x \in domf}(y^T x - f(x))$$

有共轭函数都是凸函数

>**证明**

$\forall \theta \in [0,1],\ y_1,y_2 \in domf^*$ ，我们有:
$$(\theta y_1 + (1-\theta) y_2)^Tx - f(x) = \theta(y_1^T x - f(x)) + (1-\theta)(y_2^Tx - f(x))$$

因此我们有:
$$\sup_{x\in domf}\big((\theta y_1 + (1-\theta)y_2)x - f(x)\big) \le \sup_{x \in domf}\theta(y_1^T x - f(x)) + \sup_{x \in domf} (1-\theta)(y_2^T x - f(x))$$

因此我们有:
$$f^*(\theta y_1 + (1 - \theta)y_2) \le \theta f*(y_1) + (1-\theta)f^*(y_2)$$

>**得证**

>**例子1:**
$$f(x) = e^x,\ 则\ f^*(y) = y\ln y - y(y \gt 0)$$

>**例子2:**
$$\begin{aligned}
&f(x) = \ln(\sum_{i=1}^{n}e^{x_i}),\ 则\ f^*(y) = \sum_{i}^{n}y_i\ln y_i(y \ge 0\ 且\ 1^T y = 1) \\[2ex]
& 我们记 0\ln 0 = \lim_{x \to 0^+}x\ln x = 0
\end{aligned}$$

>**例子2的证明**

首先我们记 $p_i = \frac{e^{x_i}}{e^{x_1}+ ... +e^{x_n}}$ ，那么我们有:
$$\begin{aligned}
& \frac{\partial f}{\partial x_i} = p_i \\[2ex]
& \frac{\partial^2 f}{\partial x_i \partial x_j}(j \ne i) = -p_i p_j,\ \frac{\partial^2 f}{\partial x_i^2} = p_i - p_i^2
\end{aligned}$$

因此我们有:
$$H(f) = diag(p_1,p_2,...,p_n) - [p_1,p_2,...,p_n]^T[p_1,p_2,...,p_n]$$

那么对于 $\forall v \in R^n$ ，我们有:
$$v^TH(f)v = E[v_i^2] - E^2[v_i] = Var(v_i) \ge 0$$

那么我们有 $H(f)$ 是半正定对称矩阵，因此原函数 $f$ 是一个凸函数

那么记 $g(x) = y^T x - f(x)$ ，我们有 $g(x)$ 是一个凹函数，有:
$$\nabla g(x) = y - \nabla f(x)$$

当 $1^T y \ne 1$ 时，我们令 $x_1 = x_2 = ... = x_n = t$ ，因此我们有:
$$g(x) = t \sum_{i=1}^{n}y_i - t -\ln n$$

明显无上界

当 $1^T y = 1,\ 且\ \exists y_k \lt 0$ 时，那么我们有 $\sum_{i\ne k}^{n}y_i \gt 1$ ，因此我们令 $x_k = 0,\ x_1 = x_2 = ... = x_{k-1} = x_{k+1} = ... = x_n = t$ ，那么:
$$g(x) = t\sum_{i\ne k}^{n}y_i - \ln((n-1)e^t + 1) \ge t\sum_{i\ne k}^{n}y_i - \ln(n-1) - t$$

明显无上界

因此我们令 $1^T y  = 1,\ y \succeq 0$

如果 $y \succ 0$ ，那么极值点能取到，此时有 $p_i = y_i$ ，我们可以得到 $y_i = e^{x_i^*}$ ，因此我们有
$$g(x^*) = \sum_{i=1}^{n}y_i\ln y_i - \ln(\sum_{i=1}^{n}y_i) = \sum_{i=1}^{n}y_i\ln y_i$$

如果存在 $y_k = 0$ ，我们有:
$$\begin{aligned}
\sum_{i=1}^{n}y_i\ln y_i - (y^T x - \ln(\sum_{i=1}^{n}e^{x_i})) = & \sum_{i=1}^{n}y_i(\ln y_i - \ln e^{x_i} + \ln(\sum_{i=1}^{n} e^{x_i})) \\[2ex]
& = \sum_{i=1}^{n}y_i\ln\frac{y_i}{p_i} = D_{KL}(y||p) \\[2ex]
& = -\sum_{i=1}^{n}y_i\ln\frac{p_i}{y_i} \ge - \ln(y_1\frac{p_1}{y_1}+ ...+y_n\frac{p_n}{y_n}) = 0
\end{aligned}$$

因此，我们不难知道 $\sum_{i=1}^{n}y_i\ln y_i$ 是上界，同时也是上确界

>**得证**

### 对偶函数

**对偶函数引入**

标准形式的优化问题:
$$\begin{aligned}
& \text{minimize}_x f_0(x), \\[2ex]
& \text{subject to }f_i(x) \le 0,\ i=1,2,...,m\quad h_i(x) = 0,\ i=1,2,...,p
\end{aligned}$$

我们记 $D = \bigcap_{i=0}^{m}domf_i\cap\bigcap_{i=1}^{p}domh_i$ ， 我们是在 $D$ 中寻找最优的可行点

因此，我们可以定义 $Lagrange$ 函数 $L:R^n\times R^m\times R^p \to R$ :
$$L(x,\lambda,\nu) = f_0(x)+\sum_{i=1}^{m}\lambda_i f_i(x) + \sum_{i=1}^{p}\nu_{i}h_i(x)$$

因此我们得到对偶函数，其定义为 $g:R^m \times R^p \to R$ :
$$g(\lambda, \nu) = \inf_{x\in D}L(x,\lambda,\nu)$$

有对偶函数一定是凹函数，证明略

如果 $(\lambda,\nu)$ 满足: $\lambda \succeq 0,\ 且\ (\lambda,\nu) \in domg$ ，那么我们称 $(\lambda,\nu)$ 是对偶可行的

记原问题的最优值为 $p^*$ ，那么在对偶可行点下，我们有 $g(\lambda,\nu) \le p^*$

>**证明**

注意 $p^*$ 可以等于 $-\infty$

我们考虑原问题最优值不可达的情形

那么我们可以取得原问题可行点点列 $\left\{x_k \right\} \subseteq D$ 使得有:
$$\lim_{k \to +\infty}f_0(x_k) = p^*$$

且有: $\forall k \in Z^+,\ f_i(x_k) \le 0,\ i=1,2,...,m,\quad h_i(x_k) = 0,\ i = 1,2,...,p$

那么当 $(\lambda,\nu)$ 对偶可行下，我们有:
$$g(\lambda,\nu) \le L(x_k,\lambda,\nu) \le f_0(x_k)$$

即我们得到:
$$g(\lambda,\nu) \le p^*$$

特别的，如果 $p^* = -\infty$ ，那么我们有任意的对偶可行点下， $g(\lambda,\nu) = -\infty$

>**得证**

**对偶问题**

我们转而优化原问题的下界，即对偶问题:
$$\begin{aligned}
& \text{maximize}_{(\lambda,\nu)}g(\lambda,\nu) \\[2ex]
& \text{subject to }\lambda \succeq 0
\end{aligned}$$

该问题是一个凹优化问题，即目标函数是凹函数不等式约束 $(f_i(x) \ge 0)$ 的函数都是凹函数，等式约束 $(h_i(x) = 0)$ 的函数都是仿射函数(线性函数)

我们也可以将其转换为凸优化问题，凹优化与凸优化等价，相差一个负号

我们记该对偶问题的最优值为 $d^*$

因此我们有:
$$d^* \le p^*$$

如果 $d^* = p^*$ ，那么我们称原问题具有强对偶性

如果 $d^* \lt p^*$ ，那么我们称原问题具有弱对偶性

特别的，这里给出凸优化问题的标准形式:
$$\begin{aligned}
& \text{minimize}_{x \in D}f_0(x) \\[2ex]
& \text{subject to }f_i(x) \le 0,\ i=1,2,...,m,\quad Ax = b,\ A \in R^{p \times n} \\[2ex]
& 且\ f_i(x)\ 是凸函数,\ i=0,1,2,...,m
\end{aligned}$$

### 凸优化问题下的 Slater 条件

**Slater 条件介绍**

我们希望判断原问题的强对偶性是否成立

如果 $x$ 满足:
$$x \in D,\ f_i(x) \lt 0,\ Ax = b$$

则我们称 $x$ 是严格可行点

>**Slater 条件**
case1: 如果存在严格可行点 $x \in relintD$ ，那么原问题的强对偶性成立
case2: 如果原问题中的不等式约束函数有一部分是仿射函数，不妨记其顺序为:
$$f_1(x),\ f_(x),\ ...,\ f_k(x)$$
那么如果存在 $x \in relint D$ ，且满足:
$$f_i(x) \le 0,\ i=1,2,...,k,\ f_i(x) \lt 0,\ i=k+1,k+2,...,m,\quad Ax = b$$
那么原问题强对偶性成立

且满足 Slater 的条件下，一定有 $p^* \lt + \infty$

且如果 $p^* \gt -\infty$ ，那么 $d^*$ 可以被取到，即存在最优的 $(\lambda^*,\nu^*)$ 使得:
$$g(\lambda^*,\nu^*) = d^* = p^*$$

特别的，我们指出如果不等式约束函数都是仿射函数，那么 $D = domf_0$ ，如果又有 $domf_0$ 是一个仿射集合，那么 Slater 条件就是原问题的可行性条件

**Slater条件的证明**

>**case1: 所有不等式约束都不是仿射函数**

取集合:
$$G = \left\{(u,v,t)|\exists x \in D,\ s.t.\ f_i(x) \le u_i,\ i=1,2,...,\ m,\ h_i(x) = v_i,\ i=1,2,...,\ p,\ f_0(x)\le t\right\}$$

注意，有:
$$\forall x \in D,\ \big([f_i(x)]_{i=1}^{m},\ [h_i(x)]_{i=1}^{p},\ f_0(x)\big) \in G$$

因此我们有:
$$p^* = \inf\left\{t|(0,0,t)\in G\right\}$$

我们不妨假设等式约束矩阵 $A$ 满足 $rank(A) = p$ ，且最优值 $p^*$ 有限

定义:
$$B = \left\{(0,0,s)|s \lt p^*\right\}$$

我们有 $B \cap G = \varnothing$

并且，我们有集合 $B,G$ 都是凸集，那么根据弱分离定理，存在 $(\lambda,\nu,\gamma_1)\ne 0,\ \alpha \in R$ 满足:
$$\begin{aligned}
& \forall (u,v,t) \in G,\ \lambda^T u + \nu^T v + \gamma_1 t \ge \alpha \\[2ex]
& \forall (0,0,s) \in B,\ \gamma_1 s \le \alpha
\end{aligned}$$

因此我们有:
$$\gamma_1 p^* \le \alpha$$

注意 Slater 条件下，原凸优化问题具备 $relintD$ 内的严格可行点

那么我们必然有 $\lambda \succeq 0,\ \gamma_1 \ge 0$ ，不然 $\lambda^T u + \nu^T v + \gamma_1 t \ge \alpha$ 无法做到

如果 $\gamma_1 \gt 0$ ，则存在 $x$ 满足:
$$L(x,\frac{\lambda}{\gamma_1},\frac{\nu}{\gamma_1}) \ge \frac{\alpha}{\gamma_1} \ge p^*$$

因此我们有:
$$d^* \ge g(\lambda,\nu) \ge p^*$$

因此强对偶性成立，且对偶最优性可达

如果 $\gamma_1 = 0$ ，那么假设 $x_0$ 是满足 Slater 条件的点，那么有:
$$\sum_{i=1}^{m}\lambda_i f_i(x_0) \ge \alpha \ge 0$$

那么必然有 $\lambda = 0$ ，因此我们有 $\nu \ne 0$

因此我们有:
$$\forall x \in D,\ \nu^T(Ax - b) \ge \alpha \ge 0$$

那么我们有 $\forall x \in D,\ \nu^T(Ax - b) = 0$ ，不然，有 $\nu^T(Ax-b)\gt 0$，连接 $x,x_0$ 的线，由于 $x_0$ 在 $relintD$ 中，我们总能找到点 $z = x_0 - \epsilon(x - x_0) \in D$ 满足 $\nu^T(Az-b) \lt 0$

那么如果 $\nu \ne 0$ ，则等式约束存在非平凡的线性组合使得 $\nu^T(Ax - b) = 0$ 恒成立

因此等式约束有冗余，我们不考虑这种情况

因此 $\nu = 0$ ，矛盾！

>**case2: 存在不等式约束是仿射函数**

证明的关键在于我们要证明从式:
$$\sum_{i=1}^{m}\lambda_i f_i(x_0) \ge \alpha \ge 0$$

推导出 $\lambda = 0$ ，此时我们已经可以推出 $\sum_{i=1}^{m}\lambda_i f_i(x_0) = 0$ ，这里不妨记 $f_1(x)$ 是仿射函数，且有 $f_1(x_0) = 0$

那么在 $D$ 中存在点 $y_0$ 满足 $f_1(y_0) \lt 0$ ，不然该不等式约束退化成等式约束，没有意义

那么又根据 $x_0 \in relintD$ ，我们通过构造足够接近 $x_0$ 的 $z = x_0 + \epsilon(y_0 - x_0)$ ，我们就可以使得 $f_1(y_0) \gt 0$ ，那么我们还是有 $\lambda_1 = 0$

>**得证**

### 凸优化问题的 KKT 条件

**互补松弛条件**

注意，一旦出现可行点 $x$ ，对偶可行点 $(\lambda,\nu)$ 满足:
$$f_0(x) = g(\lambda,\nu)$$

那么我们可以确认原凸优化问题具备强对偶性，且原凸优化问题最优解，对偶最优解可达， $x,\ (\lambda, \nu)$ 即为所求解

因为:
$$g(\lambda,\nu) \le d^* \le p^* \le f_0(x)$$

接着，我们有:
$$f_0(x) = g(\lambda,\nu) \le L(x,\lambda,\nu) = f_0(x) + \sum_{i=1}^{m}\lambda_i f_i(x) + \sum_{i=1}^{p}\nu_i h_i(x) \le f_0(x)$$

因此我们有:
$$\sum_{i=1}^{m}\lambda_i f_i(x) = 0,\quad \forall i \in [1,m],\ \lambda_i f_i(x) = 0$$

这就是互补松弛条件

如果原凸优化问题强对偶性成立，且具备原问题最优解 $x^*$ ，对偶问题最优解 $(\lambda^*,\nu^*)$ ，那么满足互补松弛条件

**KKT 条件**

我们假设 $f_0,f_1,...,f_m,h_1,h_2,...,h_p$ 都是可微函数，且 $D$ 为开集

那么在非凸问题下，如果原问题强对偶性成立，且存在原问题最优解 $x^*$ ，对偶问题最优解 $(\lambda^*,\nu^*)$

那么这些最优解满足:
$$\begin{aligned}
& \lambda^* \succeq 0 \\[2ex]
& f_i(x^*) \le 0,\ i=1,2,...,m \\[2ex]
& h_i(x^*) = 0,\ i=1,2,...,p \\[2ex]
&\\[1ex]
& \lambda^*_i f_i(x^*) = 0,\ i=1,2,...,m \\[2ex]
& \nabla f_0(x^*) + \sum_{i=1}^{m}\nabla f_i(x^*) + \sum_{i=1}^{p}\nabla h_i(x^*) = 0
\end{aligned}$$

这是 KKT 条件，它是这些最优解存在的必要条件

具体由于最后的梯度等式不一定能保证 $L(x^*,\lambda^*,\nu^*) = g(\lambda^*,\nu^*)$ ，因此 KKT 条件不是这些最优解存在的充分条件

如果是在凸优化问题下，因为 $\lambda^* \succeq 0$ ，因此 $Lagrange$ 函数是一个凸函数

那么根据凸函数的驻点就是全局最小值点，我们就有 $L(x^*,\lambda^*,\nu^*) = g(\lambda^*,\nu^*)$

因此在凸优化问题下， KKT 条件就是原问题强对偶性成立，原问题最优解，对偶问题最优解存在的充要条件

特别的，如果我们已知原问题满足Slater条件，那么原问题强对偶性成立，对偶最优可达，那么， KKT 条件就是原问题最优解的充要条件

### 扰动后的最优值

我们有扰动后的问题:
$$\begin{aligned}
&\text{minimize}_{x \in D}f_(x) \\[2ex]
&\text{subject to }f_i(x) \le u_i,\ i=1,2,...,m,\quad h_i(x) = v_i,\ i=1,2,...,p
\end{aligned}$$

记 $u = [u_1,u_2,...,u_m],\ v = [v_1,v_2,...,v_p]$ ，那么我们记扰动后的最优值为:
$$p^*(u,v)$$

特别的，在凸优化问题下， $p^*(u,v)$ 是凸函数

并且，在原凸优化问题下，如果强对偶性成立，对偶最优可达(记对偶最优解 $(\lambda,\nu)$ )，我们有全局不等式:
$$p^*(u,v) \ge p^*(0,0) - \lambda^Tu - \nu^T v$$

>**证明**

令 $x_0$ 是在 $(u,v)$ 扰动下的可行解，注意我们有 $\lambda \succeq 0$

因此我们有:
$$\begin{aligned}
p^*(0,0) & = g(\lambda,\nu) = \inf_{x}L(x,\lambda,\nu) \le L(x_0,\lambda,\nu) \\[2ex]
& = f_0(x_0) + \sum_{i=1}^{m}\lambda_i f_i(x_0) + \sum_{i=1}^{p}\nu_i h_i(x_0) \\[3ex]
& \le f_0(x_0) + \lambda^T u + \nu^T v
\end{aligned}$$

因此，我们有:
$$p^*(u,v) \ge p^*(0,0) - \lambda^Tu - \nu^T v$$

>**得证**

## 无约束凸优化

### 下水平集，闭函数，强凸函数

**下水平集与闭函数**

对于函数 $f:R^n \to R$ ，我们记集合 $S_a = \left\{x \in domf| f(x) \le a\right\}$ 是 $f$ 的一个下水平集

而如果函数 $f$ 的所有下水平集都是闭集，那么我们称 $f$ 是闭函数

如果 $f \in C$ ，且 $domf$ 是闭集，那么函数 $f$ 是闭函数

>**证明**

$\forall S_a,\ 记\ z \in S_a'$ ，那么存在 $\left\{x_k\right\} \in S_a,\ s.t.\ \lim_{k \to +\infty}x_k = z,\ 且\ f(x_k) \le a\ 恒成立$

那么我们有 $f(z) \le a$ ，并且由于 $domf$ 是闭集，因此我们有 $z \in domf$

那么 $z \in S_a$

>**得证**

**二次凸优化问题**

二次凸优化问题形如:
$$\text{minimize}_{x}\ \frac{1}{2}x^T Px + q^T x + r\ (P \in S_+^n)$$

它的梯度为:
$$\nabla f = Px+q$$

它的解分三种情况:

>**case1: $P\in S_{++}^n$**

那么我们知道最优解存在，其为:
$$x^* = -P^{-1}q$$

>**case2: $P$ 不可逆，但 $Px + q = 0$ 有解**

那么 $Px+q = 0$ 的解集就是最优解的解集

>**case3: $P$ 不可逆，且 $Px + q = 0$ 无解**

此时必然存在 $d \in null(P),\ 且\ q^T d \ne 0$

不然则有 $q \in (null(P))^T$ ，那么 $q \in row(P) = col(P)$ ，这与 $Px+q=0$ 无解矛盾

因此有:
$$f(td) = t\cdot q^T d + r$$

这明显无下界

**强凸函数**

如果函数 $f:R^n \to R$ 满足 $f \in C^2$ ，且存在 $m \gt 0,\ s.t.\ \nabla_2 f \ge mI$ 恒成立，那么我们称函数 $f$ 是强凸函数

注意一般情况下我们默认可导函数的定义域都是开集

强凸函数具有很好的性质

>**性质1:** 如果函数 $f$ 是强凸函数，那么有 $\forall y,x \in domf$ ，我们有:
$$f(y) \ge f(x) + \nabla f(x)^T(y-x) + \frac{m}{2}||y-x||_2^2$$

证明:

通过泰勒展开，我们有:
$$f(y) = f(x) + \nabla f(x)^T (y-x) + (y-x)^T \nabla^2 f(z) (y-x)$$

其中 $z$ 在点 $x,y$ 之间的连线

>**性质2:** 如果函数 $f$ 是强凸函数，那么 $\forall y,x \in domf$ ，我们有:
$$f(y) \ge f(x) - \frac{1}{2m}||\nabla f(x)||_2^2$$

证明:

我们记:
$$g(y) = f(x) + \nabla f(x)^T(y-x) + \frac{m}{2}||y-x||_2^2$$

我们有 $g(y)$ 是一个凸函数，且明显存在最优解，其梯度为 $\nabla f(x) + m(y-x)$

因此带入得:
$$g(y) \ge f(x) - \frac{1}{2m}||\nabla f(x)||_2^2$$

>**性质3:** 在无约束优化问题中，如果目标函数是强凸函数，那么我们必然有最优值存在，且满足:
$$\forall x \in domf,\ p^* \ge f(x) - \frac{1}{2m}||\nabla f(x)||_2^2$$


>**性质4:** 强凸函数的最优解如果存在，那么其必定唯一

特别的，如果我们在一个闭的下水平集 $S = \left\{x \in domf|f(x) \le f(x_0)\right\}$ 上，强凸函数还会具备额外的性质

>**性质5:** 强凸函数 $f(x)$ 在该下水平集上有界

>**性质6:** 该下水平集 $S$ 有界

证明:

$\forall x \in S$ ，我们有:
$$f(x_0) \ge f(x) \ge f(x_0) + \nabla f(x_0)^T (x - x_0) + \frac{m}{2}||x - x_0||_2^2 \ge f(x_0) - ||\nabla f(x_0)||_2 \cdot ||x-x_0||_2 + \frac{m}{2}||x - x_0||_2^2$$

因此我们有:
$$||\nabla f(x_0)||_2 \cdot ||x-x_0||_2 \ge \frac{m}{2}||x - x_0||_2^2$$

所以有:
$$||x-x_0||_2 \le \frac{2}{m}||\nabla f(x_0)||_2$$

>**性质6:** 在该下水平集上，强凸函数 $f$ 满足:
$$\exists M \ge 0,\ s.t.\ \nabla^2 f(x) \le MI$$

证明:

已经知道强凸函数的 $\nabla^2 f(x)$ 是一个正定矩阵，那么记其最大特征值为 $\lambda_{max}$

我们有:
$$\lambda_{max} = \max_{||v||_2^2 = 1}v^T \nabla^2 f(x) v$$

因此有 $\lambda_{max}$ 是 $x$ 的连续函数

又有 $S$ 是有界闭集，因此连续函数在有界闭集上存在最大值，我们不妨记其为 $M$

>**性质7:** 在该下水平集下，强凸函数 $f$ 满足:
$$f(y) \le f(x) + \nabla f(x)^T(y-x) + \frac{M}{2}||y-x||_2^2$$

### 两种搜索

我们一般需要通过迭代 $x_{k+1} = x_k + t_k \Delta x_k$ 来得到或者接近最优值

我们考虑目标函数是凸函数，根据不等式:
$$f(x_{k+1}) \ge f(x_k) + \nabla f(x_k)^T (x_{k+1} - x_k)$$

因此我们需要至少需要:
$$\nabla f(x_k)\Delta x_k \lt 0$$

我们称满足这样的 $\Delta x_k$ 为下降方向

对于步长我们有考量

**精确直线搜索**

我们令:
$$t = \argmin_{s \ge 0}f(x_k + s\Delta x_k)$$

**回溯直线搜索**

我们先给定初始超参数 $\alpha \in (0,0.5),\ \beta \in (0,1),\ t=1$

我们有如下确定步长的策略:
$$\text{if }f(x_k + t\Delta x_k) \gt f(x_k) + \alpha \cdot t\cdot \nabla f(x_k)^T \Delta x_k,\ 则令\ t \leftarrow \beta t$$

特别的，一般我们选取 $\alpha \in (0.01,0.3)$

**梯度下降**

梯度下降即我们选取 $\Delta x_k = -\nabla f(x_k)$

**基于目标函数是强凸函数的两种搜索策略的梯度下降的收敛性分析**

同样的，我们在下水平集 $S = \left\{x \in domf|f(x) \le f(x_0)\right\}$

我们有 $\Delta x_k = -\nabla f(x_k)$

>**精确直线搜索分析**

我们有:
$$f(x_k + t\Delta x_k) \le f(x_k) - t||\nabla f(x_k)||_2^2 + \frac{M}{2}t^2||\nabla f(x_k)||_2^2$$

因此我们有:
$$\inf_{t\ge 0}f(x_k + \Delta x_k) = f(x_{k+1}) \le \inf_{t \ge 0}f(x_k) - t||\nabla f(x_k)||_2^2 + \frac{M}{2}t^2||\nabla f(x_k)||_2^2 = f(x_k) - \frac{1}{2M}||\nabla f(x_k)||_2^2$$

我们又有:
$$p^* \ge f(x_k) - \frac{1}{2m}||\nabla f(x_k)||_2^2$$

因此我们得到:
$$||\nabla f(x_k)||_2^2 \ge 2m(f(x_k) - p^*)$$

那么根据 $f(x_{k+1}) \le f(x_k) - \frac{1}{2M}||\nabla f(x_k)||_2^2$ ，我们有:
$$f(x_{k+1}) - p^* \le f(x_k) - p^* - \frac{m}{M}(f(x_k) - p^*)$$

即我们有:
$$f(x_k+1) - p^* \le (1-\frac{m}{M})(f(x_k)-p^*) \le (1-\frac{m}{M})^{k+1}(f(x_0) - p^*)$$

因此收敛速度和强凸函数 $f$ 在下水平集上的表现: $m,M$ 相关

>**回溯直线搜索分析**

梯度下降下，我们有回溯直线搜索的终止条件是:
$$f(x_{k+1}) \le f(x_k) - \alpha t ||\nabla f(x_k)||_2^2,\ \alpha \in (0,0.5)$$

并且我们有:
$$f(x_k + t\Delta x_k) \le f(x_k) - t||\nabla f(x_k)||_2^2 + \frac{M}{2}t^2||\nabla f(x_k)||_2^2$$

特别的，我们有不等式:
$$\text{when }0 \le t \le \frac{1}{M},\quad -t + \frac{M}{2}t^2 \le -\frac{t}{2}$$

因此当 $\text{when }0 \le t \le \frac{1}{M}$ ，我们有:
$$f(x_{k+1}) \le f(x_k) - \frac{t}{2} ||\nabla f(x_k)||_2^2 \le  f(x_k) -\alpha t ||\nabla f(x_k)||_2^2$$

因此回溯直线搜索在 $t = 1$ 或者 $1 \ge t \gt \frac{\beta}{M}$ 的某处终止

因此我们有:
$$t \ge \min\left\{1,\frac{\beta}{M}\right\}$$

那么我们根据终止条件我们有:
$$f(x_{k+1}) \le f(x_k) - \min\left\{\alpha,\frac{\beta\alpha}{M}\right\}||\nabla f(x_k)||_2^2$$

因此同理有:
$$f(x_{k+1}) - p^* \le (1-\min\left\{2m\alpha,\frac{2m\beta\alpha}{M}\right\})(f(x_k) - p^*)$$

### 最速下降

**对偶范数**

对于范数 $||\cdot||$ ，我们定义其的对偶范数为 $||\cdot||_*$ :
$$\forall z \in R^n,\ ||z||_* = \max_{||x||=1}z^T x$$

>**例子1:** $l2$ 范数的对偶范数还是 $l2$ 范数

证明:

我们有:
$$||z||_{2,*} = \max_{||x||_2 = 1}z^T x = z^T\cdot\frac{z}{||z||_2} = z^T z$$

>**例子2:** $l1$ 范数的对偶范数是 $l_\infty$ 范数

证明:

我们有:
$$||z||_{1,*} = \max_{\sum_{i=1}^{n}|x_i|=1}z^T x = \max_{\sum_{i=1}^{n}|x_i|=1}\sum_{i=1}^{n}z_i x_i \le \max_{\sum_{i=1}^{n}|x_i|=1}\sum_{i=1}^{n}|z_i|\cdot |x_i| \le \max |z_i|$$

可以去等

因此有:
$$||z||_{1,*} = ||z||_{\infty}$$

>**对偶范数具有不等式，即为:**
$$\forall x,y \in R^n,\ |x^T y| \le ||x||\cdot||y||_*$$

>特别的，对偶范数在任何范数下都是**连续函数**

**规范化最速下降方向**

我们定义:
$$\Delta x_{snd} = \argmin_{v}\left\{\nabla f(x)^T v\ \big|\ ||v|| = 1\right\}$$

因此我们有:
$$\nabla f(x)^T \Delta x_{snd} = -||\nabla f(x)||_*$$

我们也定义非规范化最速下降方向，其为:
$$\Delta x_{sd} = ||\nabla f(x)||_* \Delta x_{snd}$$

因此我们有:
$$\nabla f(x)^T \Delta x_{nd} = -||\nabla f(x)||_*^2$$

**基于强凸函数的任意范数下最速下降的收敛性分析**

我们采用回溯直线搜索

我们有:
$$ \forall 范数 ||\cdot|| ,\ \exists \gamma_2,\gamma_1 \gt 0,\ s.t.\ \gamma_2||\cdot||_*\ge||\cdot|| \ge \gamma_1||\cdot||_2$$

我们有:
$$f(x + t\Delta x_{sd}) \le f(x) + t \nabla f(x)^T \Delta x_{sd} + \frac{M}{2}||\Delta x_{sd}||_2^2 t^2 \le f(x) - ||\nabla f(x)||_*^2 t + \frac{M}{2\gamma_1^2}||\Delta x_{sd}||^2 t^2$$

又有:
$$||\Delta x_{sd}|| = ||\nabla f(x)||_*\cdot||\Delta x_{snd}|| = ||\nabla f(x)||_*$$

因此我们有:
$$f(x + t\Delta x_{sd}) \le f(x) - ||\nabla f(x)||_*^2 t + \frac{M}{2\gamma_1^2}||\nabla f(x)||_*^2 t^2$$

仿照对回溯直线搜索收敛的证明，我们有终止条件为:
$$f(x + t\Delta x_{sd}) \le f(x) + \alpha t \nabla f(x)^T \Delta x_{sd} = f(x) - \alpha t ||f(x)||_*^2$$

当 $t \le \frac{\gamma_1^2}{M}$ ，我们有:
$$- ||\nabla f(x)||_*^2 t + \frac{M}{2\gamma_1^2}||\nabla f(x)||_*^2 t^2 \le -\frac{1}{2}|\nabla f(x)||_*^2 t$$

因此我们有步长 $t$ 终止后满足:
$$t \ge \min\left\{1,\frac{\beta\gamma_1^2}{M}\right\}$$

因此同理我们有:
$$f(x_{k+1}) \le f(x_k) - \alpha \min\left\{1,\frac{\beta\gamma_1^2}{M}\right\}||\nabla f(x)||_*^2 \le f(x_k) - \min\left\{\frac{\alpha\gamma_1^2}{\gamma_2^2},\frac{\alpha\beta\gamma_1^4}{M\gamma_2^2}\right\}||\nabla f(x)||_2^2$$

同理我们可以继续得到:
$$f(x_{k+1}) - p^* \le (1 - \min\left\{\frac{2m\alpha\gamma_1^2}{\gamma_2^2},\frac{2m\alpha\beta\gamma_1^4}{M\gamma_2^2}\right\})(f(x_k) - p^*)$$

值得注意的是 $0 \lt 0\min\left\{\frac{2m\alpha\gamma_1^2}{\gamma_2^2},\frac{2m\alpha\beta\gamma_1^4}{M\gamma_2^2}\right\} \le 1$

**二次范数下最速下降与梯度下降的联系**

我们有正定矩阵 $P$ ，其定义了一个二次范数 $||\cdot||$ :
$$||z|| = \sqrt{z^T P z}$$

因此我们有规范化最速下降的下降方向 $\Delta x_{snd}$ 为:

$$\Delta x_{snd} = \argmin_{v}\left\{\nabla f(x)^Tv\ \big|\ ||v|| = 1\right\}$$

我们令 $P = Q^T Q$ ， $Q$ 是可逆矩阵

因此我们有:
$$\Delta x_{snd} = Q^{-1}\argmin_{u}\left\{\nabla f(x)^T Q^{-1}u\ \big|\ ||u||_2 = 1\right\} = -\frac{P^{-1}\cdot \nabla f(x)}{||Q^{-T}\cdot \nabla f(x)||_2}$$

而特别的，如果我们定义 $y = Qx$ ，函数 $g(\cdot) = f(Q^{-1}\cdot)$

因此我们有函数 $g$ 在 $y$ 处的梯度为:
$$\nabla g(y) = Q^{-T}\cdot\nabla f(Q^{-1}y) = Q^{-T} \cdot \nabla f(x)$$

特别的，我们有二次范数的对偶范数是 $||\cdot||_*$ :
$$||z||_* = \max_{x^TPx=1}z^Tx = \max_{||u||_2=1}z^TQ^{-1}u = ||Q^{-T}z||_2$$

因此我们有 $||\nabla f(x)||_* = ||Q^{-T}\nabla f(x)||_2$

因此我们有:
$$\Delta x_{sd} = P^{-1}\cdot \nabla f(x)$$

这与 $\nabla g(y)$ 完全相同

以精确直线搜索为例

我们有 $\nabla^2 g(y) = Q^{-T} \nabla^2 f(x) Q^{-1}$

因此选取好的 $P$ ，能够让函数 $g$ 的 $Hesian$ 矩阵变得很简单，从而加快收敛速度

而我们基于精确直线搜索的最速梯度下降，有:
$$f(x_k + t\Delta s_{sd}) = f(Q^{-1}y_k + t Q^{-1}Q^{-T}\nabla f(x)) = g(y_k + t\nabla g(y))$$

因此二者下降的步长 $t$ 也会完全一样

>**Summary**
+ 二次范数下的最速下降，和对应的线性变换后的梯度下降，在初始点满足线性变换等价下，二者下降通过线性变换完全等价完全相同
+ 且可能由于选取好的线性变换矩阵，能让收敛速度上界大大提高

### $Newton$ 方法

我们假设目标凸函数的 $\nabla^2 f(x)$ 是正定矩阵

**$Newton$ 步径**

在点 $x$ 上，我们定义 $Newton$ 步径 $\Delta x_{nt}$ :
$$\Delta x_{nt} = - \nabla^2 f(x)^{-1} \nabla f(x)$$

如果 $\nabla^2 f(x) \succ 0$ ，那么 $Newton$ 步径必定是合理的下降方向

它可以从对目标函数在 $x$ 处采用二阶近似来得出:
$$\begin{aligned}
& f(x+v) \approx g(v) = f(x) + \nabla f(x)^T v + v^T \nabla^2 f(x) v \\[2ex]
& \Delta x_{nt} = \argmin_{v}g(v) = -\nabla^2 f(x)^{-1} \nabla f(x)
\end{aligned}$$

特别的，如果目标函数是强凸函数，在一次迭代过程中，从 $x_k$ 出发， $Newton$ 法等价于基于 $\nabla^2 f(x_k)$ 的二次范数下最速下降方法，也等价于对应的线性变换后的梯度下降方法

特别的，线性变换后的梯度下降方法中，我们有其 $Hessian$ 矩阵正好为单位矩阵 $I$

因此 $Newton$ 方法应该具备更好的收敛性，待证明

>**$Newton$ 步径的仿射不变性:**
令 $T \in R^{n\times n}$ 可逆， $g(y) = f(Ty)$ 且 $Ty_k = x_k$ ，那么我们有:
$$\Delta x_{nt} = T\Delta y_{nt},\ x+\Delta x_{nt} = T(y_k+\Delta y_{nt})$$

证明:
有:
$$\nabla^2 g(y_k)=T^T \nabla^2 f(x_k) T,\ \nabla g(y_k) = T^T f(x_k)$$

因此我们有:
$$\Delta y_{nt} = -\nabla^2 g(y_k)^{-1} \nabla g(y_k) = T^{-1} \Delta x_{nt}$$

**$Newton$ 减量**

在点 $x$ 处，我们有 $Newton$ 减量 $\lambda(x)$ :
$$\lambda(x) = \sqrt{\nabla f(x)^T \nabla^2 f(x)^{-1}\nabla f(x)}$$

特别的，我们也有:
$$\lambda(x) = \sqrt{\Delta x_{nt}^T \nabla^2f(x)\Delta x_{nt}}$$

也有:
$$\nabla f(x)^T \Delta x_{nt} = -\lambda(x)^2$$

承上， $Newton$ 减量是为了衡量目标函数 $f(x)$ 和在 $x$ 处的二阶近似 $g(v)$ 的最小值 $\min_{v}g(v)$ 的关系

我们有:
$$f(x) - \min_{v}g(v) = \frac{1}{2}\lambda(x)^2$$

特别的，根据 $\nabla^2 f(x)$ 的正定性，我们有当 $\lambda(x_k) \to 0^+$ 时:
$$\Delta x_{nt} \to 0,\ \nabla f(x_k) \to 0$$

>**$Newton$ 减量的仿射不变性:**
令 $T \in R^{n\times n}$ 可逆， $g(y) = f(Ty)$ 且 $Ty_k = x_k$ ，那么我们有:
$$\lambda_f(x_k) = \lambda_g(y_k)$$

证明:

我们有:
$$\lambda_g(y_k)^2 = \nabla g(y_k)^T \nabla^2 g(y_k)^{-1} \nabla g(y_k) = \nabla f(x_k)^T T\cdot T^{-1} \nabla^2 f(x_k) T^{-T}\cdot T^T \nabla f(x_k) = \lambda_f(x_k)^2$$

**$Newton$ 方法步骤**

$$
\begin{array}{l}
\textbf{Given: }x^{(0)}\in domf,\ \epsilon \gt 0\\[2ex]

\textbf{Repeat:}\\[2ex]
\quad
\textbf{Compute: }\Delta x_{nt} = -\nabla^2 f(x_k)^{-1}\nabla f(x_k),\ \lambda(x_k) = -\nabla f(x_k)^T \Delta x_{nt} \\[2ex]
\quad
\textbf{Judge: }\text{if }\frac{\lambda(x_k)^2}{2} \lt \epsilon,\ \text{break}\\[2ex]
\quad
\textbf{Take Stride: } \text{通过回溯直线搜索确认步长 }t\\[2ex]
\quad
\textbf{Update: } x_{k+1} = x_{k} + t\Delta x_{nt}
\end{array}
$$

**$Newton$ 方法的收敛性分析**

这里假设目标函数是强凸函数，且 $domf$ 是闭集，并且存在 $L \gt 0$ ，使得:
$$\forall x,y \in domf,\ ||\nabla^2 f(x) - \nabla^2 f(y)||_2 \le L||x-y||_2$$

那么我们有:
$$\exists 0\lt m\le M,\ MI \succeq \nabla^2 f(x) \succeq mI$$

因此我们可以证明，存在 $0 \lt \eta \lt \frac{m^2}{L},\ \gamma \gt 0$ 使得:
$$\begin{aligned}
&\textbf{case1: }\text{when }||\nabla f(x_k)||_2 \ge \eta,\ 有\ f(x_{k+1}) - f(x_k) \le -\gamma \\[2ex]
&\textbf{case2: }\text{when }||\nabla f(x_k)||_2 \lt \eta,\ 有回溯直线搜索确认的步长\ t =1,\ 且\ \frac{L}{2m^2}||\nabla f(x_{k+1})||_2 \le (\frac{L}{2m^2}||\nabla f(x_k)||_2)^2
\end{aligned}$$

并且我们可以发现，一旦满足 case2 的情况，我们就有:
$$||\nabla f(x_{k+1})||_2 \lt \frac{2m^2}{L} (\frac{L}{2m^2}\eta)^2 = \frac{L}{2m^2}\eta^2 \lt \frac{L}{2m^2} \cdot \frac{m^2}{L} \cdot \eta = \frac{\eta}{2}$$

因此一旦 $x_k$ 满足 case2 ，那么 $x_k,x_{k+1},...$ 都会满足 case2

因此，我们可以把满足假设的 $Newton$ 方法的收敛分为两个阶段

>**阻尼阶段**
即对应 case1 中的迭代，在阻尼阶段下，每次函数值只至少保证减少 $\gamma$ ，收敛速度可能比较慢，随迭代次数线性下降

>**二次收敛阶段**
即对应 case2 中的迭代，当 $x_k$ 满足case2 ，我们有:
$$\frac{L}{2m^2}||\nabla f(x_{k+l})||_2 \le (\frac{L}{2m^2}||\nabla f(x_k)||_2)^{2^l} \lt (\frac{1}{2})^{2^l}$$
此时收敛速度特别快

但是一般情况下，我们在假设下很难研究 $Newton$ 方法的迭代次数上界，因为对于一个目标函数，我们很难知道我们假设的 $L$ ，以及 $\eta,\gamma$ 的取值

### 自和谐函数

**$R$ 中的自和谐函数**

一个凸函数 $f:R \to R$ 如果满足:
$$|f'''(x)| \le 2 f''(x)^{\frac{3}{2}}$$

那么我们称函数 $f$ 是自和谐的

>**例子:**
函数 $f(x) = -\ln x$ 是自和谐的

证明:

我们有 $f'''(x) = -\frac{2}{x^3},\ f''(x) = \frac{1}{x^2}$ ，且 $x \gt 0$ ，因此我们不难看出该函数是自和谐的函

**子和谐条件的等价性**

如果我们有凸函数 $f:R \to R$ 满足:
$$|f'''(x)| \le k\cdot f''(x)^{\frac{3}{2}},\ k \gt 0$$

那么我们令 $g(x) = \frac{k^2}{4}f(x)$ ，因此我们有可以验证 $g(x)$ 是自和谐函数

那我们不妨就让 $g(x)$ 作为目标函数

**$R^n$ 中的自和谐函数**

如果有凸函数 $f:R^n \to R$ 满足:
$$\forall x\in domf,\ v \in R^n,\ g(t) = f(x + tv)\ 是自和谐函数$$

那么我们称 $f$ 也是自和谐函数

**自和谐函数在 $Newton$ 方法中的收敛作用**

我们重新假设 $Newton$ 方法(无约束凸优化问题)的收敛条件

我们假设目标函数 $f$ 是严格凸的自和谐函数，并且 $f$ 有下界，即 $p^*$ 存在

那么我们存在 $\gamma,\ \eta \in (0,\frac{1}{4}]$ 并且只依赖于回溯直线搜索的 $\alpha,\beta$

使得我们有:
$$\begin{aligned}
&\textbf{case1: }\text{when }\lambda(x_k) \gt \eta,\ 有\ f(x_{k+1}) - f(x_k) \le -\gamma \\[2ex]
&\textbf{case2: }\text{when }\lambda(x_k) \le \eta,\ 有\ 2\lambda(x_{k+1}) \le (2\lambda(x_k))^2
\end{aligned}$$

## 有约束凸优化

### 等式约束下的 $Newton$ 方法

**KKT 条件引入**

我们考虑以下等式约束的凸优化问题:

我们有: $f:R^n \to R \in C^2,\ A \in R^{p\times n},\ rank(A) = p \lt n$

$$\begin{aligned}
&\text{minimize}_{x}f(x) \\[2ex]
&\text{subject to }Ax = b \\[2ex]
\end{aligned}$$

注意，我们对可导的函数我们都假设其定义域为开集

显然，这里存在可行点即满足 Slater 条件，我们也假设存在可行点

因此我们有 $x^*$ 是最优解，等价于 $x^*$ 满足 KKT 条件

即，我们有:
$$x^*\text{ is optimal}\iff \exists \nu^*\in R^n,\ s.t.\ Ax^*=b,\ \nabla f(x^*) + A^T\nu^* = 0$$

**等式约束下的 $Newton$ 方法**

原问题即上述

我们给定初始的可行点 $x_0$

在 $x_k$ 处，我们优化二阶近似:
$$\begin{aligned}
&\text{minimize}_{v}g(v) = f(x_k) + \nabla f(x_k)^T v + \frac{1}{2}v^T \nabla^2 f(x_k)v \\[2ex]
&\text{subject to }Av = 0
\end{aligned}$$

因此，我们进一步假设这个问题满足 Slater 条件(这个假设其实很弱，因为该问题肯定一般来说会存在可行点，且线性约束 $A$ 对 $v$ 的空间一般来说不会有冗余)

因此我们有:
$$v^* \text{ is optimal}\iff \exists w^* \in R^n,\ s.t.\ Av^* = 0,\ \nabla f(x_k) + \nabla^2 f(x_k) v^* +A^Tw^* = 0$$

即:

$$\begin{bmatrix}
\nabla^2 f(x_k) & A^T\\
  A & 0
\end{bmatrix}
\begin{bmatrix}
v^*\\
w^*
\end{bmatrix}
=
-
\begin{bmatrix}
\nabla f(x_k)\\
0
\end{bmatrix}$$

我们让解出来的 $v^* = \Delta x_{nt}$

**等式约束下的 $Newton$ 减量**

我们也有 $Newton$ 减量，即:
$$\lambda(x_k) = (\Delta x_{nt}^T\nabla^2 f(x_k)\Delta x_{nt})^{\frac{1}{2}}$$

并且我们仍有:
$$f(x_k) - \inf_{v}\left\{g(v)|Av = 0\right\} = \frac{\lambda(x)^2}{2}$$

证明:

我们有 $\inf_{v}\left\{g(v)|Av = 0\right\} = g(\Delta x_{nt})$ ，因此有:
$$\begin{aligned}
f(x_k) - \inf_{v}\left\{g(v)|Av = 0\right\}& = f(x_k) - g(\Delta x_{nt}) \\[2ex]
& = - \nabla^T f(x_k) \Delta x_{nt} - \frac{1}{2}\Delta x_{nt}^T \nabla^2 f(x_k) \Delta x_{nt} \\[2ex]
& = (\Delta x_{nt}^T \nabla^2 f(x_k) + {w^*}^TA)\Delta x_{nt} - \frac{1}{2}\Delta x_{nt}^T \nabla^2 f(x_k) \Delta x_{nt} \\[2ex]
& = \frac{\lambda(x_k)^2}{2}
\end{aligned}$$

### 障碍方法

**对数障碍**

我们考虑以下的凸优化问题

有 $f: R^n \to R \in C^2$ ，且 $A \in R^{p \times n}$ ，且 $rank(A) = p \lt n$

$$\begin{aligned}
&\text{minimize}_x f_0(x) \\[2ex]
&\text{subject to }f_i(x) \le 0,\ i=1,2,...,m,\ Ax = b
\end{aligned}$$

我们想把不等式约束放到目标函数中从而得到等式约束下的凸优化问题

我们也许会采用示性函数，即在规定范围内为 0 ，其它范围内为 $\infty$ 的函数，但是其不可导

因此我们采用对数障碍来近似示性函数

一般示性函数为:
$$I_-:R \to R,\ I_-(u) = 0(u \le 0)\ \text{or}\ +\infty(u \gt 0)$$

我们设计对数障碍函数，给定 $t gt 0$ ，我们有:
$$\hat{I}_-(u) = -\frac{1}{t}\ln (-u)$$

并且我们有这个函数是凸函数，注意凸函数复合凸函数还是凸函数

因此我们把问题转换为等式约束下的凸优化问题:
$$\begin{aligned}
&\text{minimize}_xf_0(x) + \sum_{i=1}^{m}-\frac{1}{t}\ln(-f_i(x))\\[2ex]
&\text{subject to }Ax = b
\end{aligned}$$

我们记对数障碍函数 $\phi(x)$ :
$$\phi(x) = -\sum_{i=1}^{m}\ln(f_i(x))$$

因此我们有:

$$
\begin{cases}
\nabla\phi(x) = -\displaystyle\sum_{i=1}^{m}\frac{1}{f_i(x)}\nabla f_i(x)
\\[2ex]
\nabla^2\phi(x) = \displaystyle\sum_{i=1}^{m}
\left(
\frac{1}{f_i(x)^2}
\nabla f_i(x)\nabla f_i(x)^T - \frac{1}{f_i(x)} \nabla^2 f_i(x)
\right)
\end{cases}
$$

**中心路径**

特别的，我们对数障碍下的问题进一步等价为:
$$\begin{aligned}
&\text{minimize}_x tf_0(x) + \phi(x)\\[2ex]
&\text{subject to }Ax = b
\end{aligned}$$

并且我们假设 $\forall t \gt 0$ ，我们都有问题能用 $Newton$ 法求解，并且都存在唯一最优解 $x^*(t)\in relintD$

则我们称 $x^*(t)$ 为中心点，这些点的集合组成中心路径

中心点首先满足:
$$Ax^*(t) = b,\ f_i(x^*(t)) \lt 0,\ i=,1,2,...,m$$

其次中心点满足:
$$\exists \bar{\nu} \in R^n,\ t\nabla f_0(x^*(t)) + \nabla \phi (x^*(t)) + A^T\bar{\nu} = 0$$

**中心点处原目标函数函数值与原问题最优值的关系**

我们有:
$$\exists \bar{\nu} \in R^n,\ t\nabla f_0(x^*(t)) + \sum_{i=1}^{m}\frac{1}{-f_i(x^*(t))}\nabla f_i(x^*(t)) + A^T\bar{\nu} = 0$$

因此我们令 $\lambda_i^*(t) = \frac{1}{-t f_i(x^*(t))},\ \nu^*(t) = \frac{\bar{\nu}}{t}$ ，因此我们有:
$$\nabla f_0(x^*(t)) + \sum_{i=1}^{m}\lambda_i^*(t)\nabla f_i(x^*(t)) + A^T \nu^*(t) = 0$$

因此对于原问题，我们有对偶函数满足:
$$g(\lambda^*(t),\nu^*(t)) = L(x^*(t),\lambda^*(t),\nu^*(t)) = f_0(x^*(t)) + \sum_{i=1}^{m}\lambda_i^*(t)f_i(x^*(t)) = f_0(x^*(t)) - \frac{m}{t}$$

因此我们有:
$$f_0(x^*(t)) - p^* \le \frac{m}{t}$$

**基于 KKT 条件解释中心点的条件**

中心点的条件可以翻译称:
$$\begin{aligned}
&\lambda \succeq 0 \\[2ex]
&f_i(x) \le 0,\ i=1,2,...,m \\[2ex]
&Ax = b \\[2ex]
\quad \\[2ex]
&-\lambda_i f_i(x) = \frac{1}{t} \\[2ex]
&\nabla f_0(x) + \sum_{i=1}^{m}\lambda_i \nabla f_i(x) + A^T \nu = 0
\end{aligned}$$

**障碍方法的算法步骤**

>**规定终止条件:**

给定 $\epsilon \gt 0$ ，当 $\frac{m}{t} \lt \epsilon$ 时，我们终止

>**初始化:**

我们给定初始的严格可行点 $x_0$ ，以及 $t_0 = 1,\ u \gt 1$

从 $x_k$ 开始，我们在 $Ax = b$ 的约束下极小化 $t_kf_0 + \phi$

>**迭代:**

对于 $x_k,\ t_k$ ，我们的问题是:
$$\text{minimize}_x t_k f_0(x) + \phi(x),\ \text{subject to }Ax = b$$

我们通过等式约束下的 $Newton$ 方法快速迭代出最优点 $x_{k+1}$

注意我们在此内部迭代中，有下降方向通过求解方程组得到:

$$\begin{bmatrix}
t_k\nabla^2 f(x_k) + \nabla^2 \phi(x_k) & A^T\\
  A & 0
\end{bmatrix}
\begin{bmatrix}
\Delta x_{nt}\\
\bar{\nu}
\end{bmatrix}
=
-
\begin{bmatrix}
t_k\nabla f(x_k)+\nabla \phi(x_k)\\
0
\end{bmatrix}$$

>**判断:**

如果 $\frac{m}{t} \lt \epsilon$ ，我们终止，反之，我们令 $t \leftarrow ut$

### 原对偶内点法

**引入**

回顾障碍方法的算法，本质上是找出中心点-改进 $t$ 的循环

在这里，我们进一步通过近似的 KKT 条件来寻找中心点，我们有近似的 KKT 条件为:
$$\begin{aligned}
&\lambda \succeq 0 \\[2ex]
&f_i(x) \le 0,\ i=1,2,...,m \\[2ex]
&Ax = b \\[2ex]
\quad \\[2ex]
&-\lambda_i f_i(x) = \frac{1}{t} \\[2ex]
&\nabla f_0(x) + \sum_{i=1}^{m}\lambda_i \nabla f_i(x) + A^T \nu = 0
\end{aligned}$$

因此，我们定义:

$$
r_t(x,\lambda,\nu)
=
\begin{bmatrix}
r_{\mathrm{dual}}\\
r_{\mathrm{pri}}\\
r_{\mathrm{cent}}
\end{bmatrix}
=
\begin{bmatrix}
\underbrace{\nabla f_0(x)+\sum_{i=1}^{m}\lambda_i\nabla f_i(x)+A^T\nu}_{\text{对偶残差}}
\\[3ex]
\underbrace{-\operatorname{diag}(\lambda)f(x)-\frac1t\mathbf1}_{\text{中心残差}} \\[3ex]
\underbrace{Ax-b}_{\text{原始残差}}
\\[3ex]
\end{bmatrix}
$$

其中:

$$
f(x)
=
\begin{bmatrix}
f_1(x)\\
\vdots\\
f_m(x)
\end{bmatrix}
$$

$$
Df(x)
=
\begin{bmatrix}
\nabla f_1(x)^T\\
\vdots\\
\nabla f_m(x)^T
\end{bmatrix}
$$

我们的目标就是找到 $\lambda \succ 0,\ f_i(x) \lt 0,\ i=1,2,...,m$ ，使得 $r_t(x,\lambda,\nu)$ 能尽可能近似于 0

我们记 $y = (x,\lambda,\nu)$ ，记 $\Delta y = (\Delta x,\Delta\lambda,\Delta\nu)$ ，我们运用传统的 $Newton$ 法来求解方向，我们有:
$$r_t(y+\Delta y) \approx r_t(y) + Dr_t(y)\cdot\Delta y$$

令二阶近似为0，我们得到方向:

$$
\begin{bmatrix}
\nabla^2 f_0(x)+\sum_{i=1}^{m}\lambda_i\nabla^2 f_i(x)
&
Df(x)^T
&
A^T
\\[2ex]

-\operatorname{diag}(\lambda)Df(x)
&
-\operatorname{diag}(f(x))
&
0
\\[2ex]

A
&
0
&
0
\end{bmatrix}
\begin{bmatrix}
\Delta x\\
\Delta\lambda\\
\Delta\nu
\end{bmatrix}
=
-
\begin{bmatrix}
r_{\mathrm{dual}}\\[2ex]
r_{\mathrm{cent}}\\[2ex]
r_{\mathrm{pri}}
\end{bmatrix}
$$

特别的，我们在一次更新后，就会调整 $t$ 的值，而不是要求现在当前 $t$ 下 $r_t(x,\lambda,\nu)$ 收敛到 0

**代理对偶间隙**

因此我们会发现，算法收敛前， $x_k$ 不一定是可行点，以及，我们不能很好的衡量我们到最优值的距离

于是我们定义代理对偶间隙，当 $f_i(x) \lt 0,\ i=1,2,...,m,\ \lambda \succeq 0$ 时，我们定义:
$$\hat{\eta}(x,\lambda) = -f(x)^T\lambda$$

我们有如果 $r_{pri},\ r_{dual} = 0$ ，我们就有 $\hat{\eta}(x,\lambda)$ 是 $(\lambda,\nu)$ 下的对偶间隙

**算法步骤**

>**初始化:**

给定$\lambda_0 \succ 0,\ u \gt 1,\ \epsilon_{feas}\gt0,\ \epsilon \gt 0$

给定初始点 $x_0$ 满足:
$$f_1(x_0),f_2(x_0),...,f_m(x_0) \lt 0$$

>**改变 $t$ 值:**

我们令 $t_{k+1} = \frac{um}{\hat{\eta}(x_{k},\lambda_{k})}$

这样的目的是:

我们知道，代理对偶间隙和 $\frac{m}{t}$ 一定程度上衡量了算法在当前 $t$ 下的收敛程度，我们不想让下一次更新算法的收敛程度太弱，因此只让 $t_{k+1} = \frac{um}{\hat{\eta}(x_{k},\lambda_{k})}$ ，这样使得下一次更新我们的 $\frac{m}{t_{k+1}}$ 只是上一次更新所得的代理对偶间隙缩小 $u$ 倍

>**计算:**

我们计算得出 $\Delta y$

>**确定步长 $s$ :**

我们要使我们的更新不会让更新后的 $\lambda$ 出现小于等于 0 的分量，并且确保我们的 $r_t(x,\lambda,\nu)$ 真的有在趋向 0

那么我们定义 $\alpha,\beta\in (0,1)$

我们取:
$$s_{max} = \sup\left\{s \in [0,1]|\lambda + s\Delta \lambda \succeq 0\right\}$$

然后我们定义 $s = 0.99s_{max}$ ，这样确保初始步长不会让 $\lambda$ 出现等于 0 的分量

接着，我们反复做 $s \leftarrow \beta s$ ，直到:
$$f_i(x_k+s\Delta x) \lt 0,\ i=1,2,...,m,\ ||r_t(x_k+s\Delta x,\lambda_k + s\Delta\lambda,\nu_k+s\Delta\nu)||_2 \le (1-\alpha s)||r_t(x_k,\lambda_k,\nu_k)||_2$$

一般来说取 $\alpha \in (0.01,0.1),\ \beta \in(0.3,0.8)$

>**迭代:**

我们让: $y_{k+1} = y_{k} + s\Delta y$

>**判断:**

计算出 $\hat{\eta}(x_{k+1},\lambda_{k+1})$

如果: $||r_{pri}||_2,||r_{dual}||_2 \lt \epsilon_{feas},\ \hat{\eta}(x_{k+1},\lambda_{k+1})\lt \epsilon$ ，我们终止

注意， $\epsilon_{feas}$ 控制可行性条件， $\epsilon$ 控制最优性
