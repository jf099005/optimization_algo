## EX1.
#### a.
for any $u,v\in\mathbb R^d$
1. $v_A(v)\ge 0, v_A(v)=0\iff v=0$ from the definition of positive-definite
2. $(u-v)^TA(u-v)=u^T Au+v^T Av - 2 u^T Av \ge 0$
$\implies u^TAu+v^T Av \ge 2u^T Av$
$\implies v_A(u+v)^2=u^T Au+v^T Av + 2 u^T Av \le 2u^T Au+v^T Av$

#### b.
Assume $A$ is positive definite,
if $A$ is not invertible, then $\exists x\neq 0$ s.t. $Ax=0$
$\implies x^T Ax =0$ for some $x\neq0$, contradiction

#### c.
$v_A^*(v)=\sup_{u: u^T Au=1} u^T v$
$=sup_{u: u^T R^T Ru=1}u^T v \stackrel{y=Ru}= \sup_{y^T y=1} (R^{-1}y)^T v=\sup_{y^T y=1}y^T (R^{-1} v)=\frac{(R^{-1} v)^T}{\sqrt{\|R^{-1} v\|_2}}R^{-1} v=\sqrt{v^T R^{-T}R^{-1}v}= \sqrt {v^T A^{-1}v}=v_{A^{-1}}(v)$

## EX2.
#### a.
Let $B=\{x: \|x\|\le 1\}$
for any $x,y\in B$, $\|(1-\alpha)x + \alpha y\|\le \|(1-\alpha)x\| + \|\alpha y\|\le (1-\alpha)\|x\|+\alpha\|y\|\le 1-\alpha+\alpha=1\implies (1-\alpha)x+\alpha y \in B$

#### b.
Let $A,B$ be the matrix satisfied the description, then
- $\overline{[(1-\alpha)A+\alpha B]_{ij}} = (1-\alpha)\overline{A_{ij}} + \alpha \overline{B_{ij}} = (1-\alpha)A_{ji} + \alpha B_{ji} = [(1-\alpha)A+\alpha B]_{ji}$
- $tr([(1-\alpha)A+\alpha B]) = \sum_{j=1}^d [(1-\alpha)A+\alpha B]_{jj}=(1-\alpha)\sum_{j=1}^d A_{jj} + \alpha \sum_{j=1}^d B_{jj} = \alpha \times 1 + (1-\alpha)\times 1 = 1$

$\implies (1-\alpha)A+\alpha B$ satisfy the description

## EX3.
#### a.
Assume $P(y_i=k)=\frac {e^{-\lambda_i}(\lambda_i)^k}{k!}$ for any $k\in\mathbb N$
from the basic property of Poisson distribution, $\lambda_i = \mathbb E[y_i] = e^{<x_i, w^{\natural}>}$

$\implies \log P(y_1,...,y_n)=\sum_{i=1}^N \log \frac {e^{-\lambda_i}(\lambda_i)^{y_i}}{y_i!} = \sum_{i=1}^N -\lambda_i + y_i \log \lambda_i - \log y_i!$
$= \sum_{i=1}^n -e^{<x_i, w>} + y_i <x_i, w> - \underbrace{\sum_{i=1}^n \log y_i!}_{independent\ of\ w}$

therefore, $\hat w_n = \argmax_{w} \log P(y_1,...,y_n) \implies \hat w_n = \argmax_w \frac 1n\sum_{i=1}^n -e^{<x_i, w>} + y_i <x_i, w>$
$\implies \hat w_n = \argmin_w \frac 1n\sum_{i=1}^n e^{<x_i, w>} - y_i <x_i, w>$

#### b.
$\nabla f_n(w) = \frac 1n \sum_{i=1}^n e^{x_i^T w}\times x_i w - y_i x_i$

$\implies \mathbb E[\nabla f_n(w)] = \frac 1n \sum_{i=1}^n e^{x_i^T w}\times x_i - \mathbb E[y_i] x_i$

from $\mathbb E[y_i] = e^{x_i^T w^\natural}$, we can obtain

$\mathbb E[\nabla f_n(w)] = \frac 1n \sum_{i=1}^n e^{x_i^T w}\times x_i - \mathbb E[y_i] x_i = \frac 1n \sum_{i=1}^n e^{x_i^T w}\times x_i - e^{x_i^T w^\natural} x_i = 0$


#### c.
we will use the additive property of semi-positive definite matrics:
- if $A,B$ are semi-positive definite, then $\forall u\in \mathbb R^d, u^T(A+B)u=u^TAu+u^T Bu \ge 0+0=0\implies A+B$ is also semi-positive definite

first, we discuss the case that $n=1$
when $n=1$, let $x=x_1=(x^1, x^2, x^3,...), x^j\in \mathbb R$ be the only data, $w=(w_1,w_2,...,w_d)$, then

$[\nabla^2 f_1(w)]_{m,k}= \frac{\partial}{\partial w_m \partial w_k} [e^{<x, w>} - y_1 <x, w>]= x^m x^k e^{<x,w>}$
$\implies [\nabla^2 f_1(w)] = e^{<x, w>}\cdot (x\times x^T)$, here $x\times x^T$ is the matrics product
obviously, this matrix is semi-positive definite.

when $n>1$, we have $\nabla^2 f_n(w) = \frac 1n\sum_{i=1}^n e^{<x_i, w>}\cdot (x_i\times x_i^T)$
<!-- each $e^{<x_i, w>}\cdot (x_i\times x_i^T)$ are semi-positive definite,  -->
from the additive property of semi-positive definite matrics, we can conclude that $\nabla^2 f_n(w) = \sum_{i=1}^n e^{<x_i, w>}\cdot (x_i\times x_i^T)$ is also semi-positive definite.

$\implies f_n$ is convex

#### d.
Prove by contradiction
if not, then $\exists L$ s.t. all eigenvalues of $\nabla^2 f_n(w)$ are less than $L$ for any $w$.
Because $\nabla^2 f_n(w)$ is semi-positive definite, it is also normal.
Therefore, $\forall v\in \mathbb R^d$ with $\|v\|_2 = 1$, we have $\|(\nabla^2 f_n (w))v\|_2\le L^2 \forall w$

<!-- let $rank([x_1\ x_2\ ...\ x_n])=m$, $rank([x_{k+1}\ x_{k+1}\ ...\ x_n])=m-1$($k$ might be $n$ and $m-1$ might be 0), WLOG suppose $x_1=\argmax_{x\in [x_1,x_2,...,x_k]} \|x\|_2$, then
 -->

Choose $\ell = \argmax_i \|x_i\|_2, M=\|x_\ell\|^2_2>0$ from the title

Let $K= \{i:1\le i\le n,x_i=x_\ell\}$ and $d = (\max_{x\in \{x_1,...,x_n\}, x\neq x_\ell} \|x_\ell\|^2_2 - <x_\ell, x>)$, we have $d>0$

Then we have
$\nabla^2 f_n(c x_\ell)x_\ell = \frac 1n \sum_{i=1}^\infty e^{x_i^T x_\ell} x_i x_i^T x_\ell = \frac 1n \left[\|K\| \times e^{cM}cM x_\ell - \sum_{i\notin K} e^{c<x_\ell, x_j>}x_i <x_i, x_\ell>\right]$

$\implies n\|\nabla^2 f_n(c x_\ell)x_\ell\|\ge \|K\| e^{cM}cM \|x_\ell\| - \sum_{i\notin K} e^{c(M-d)}\|x_i\|c(M-d)$
$\ge e^{cM}cM\sqrt M - \sum_{i=1}^n e^{c(M-d)} \sqrt M c(M-d)=e^{cM}cM\sqrt M - ne^{c(M-d)}cM\sqrt M = cM\sqrt M [e^{cM} - e^{c(M-d)}]$

$\implies \frac{\|\nabla^2 f_n(cx_\ell)\|}{\|x_\ell\|}\ge \frac cnM[e^{cM} - e^{c(M-d)}]\to\infty$ as $c\to\infty$, which cause a contradiction
Therefore, $f_n$ is not L-smooth
<!-- However,  -->

#### e.
$\frac d{dt} \phi_w(t;u) = \frac d{dt} f_n(w+ut) = (\nabla f_n(w+ut))^T u$
$\implies \frac{d^2}{d t^2} \phi_w(t;u) = u^T \nabla^2 (w+ut)u$
$=u^T\frac 1n \sum_{i=1}^n e^{x_i^T (w+ut)} x_ix_i^Tu = \frac 1n\sum_{i=1}e^{x_i^T (w+ut)} (u^T x_i)^2 = \|u\|_{w}$
$\implies \frac{d^3}{dt^3}\phi_w(t;u)|_{t=0} = \frac 1n\sum_{i=1}e^{x_i^T (w+ut)} (u^T x_i)^2 \frac{d}{dt}(x_i^T(w+ut))|_{t=0}$
$=\frac 1n\sum_{i=1}e^{x_i^T (w+ut)} (u^T x_i)^2\times (u^T x_i)\le \frac 1n\sum_{i=1}e^{x_i^T (w+ut)} (u^T x_i)^2{\|u\|\times \|x_i\|}$
$\le \frac 1n\sum_{i=1}e^{x_i^T (w+ut)} (u^T x_i)^2{\|u\|\times c} = \|u\|\times c\times \left[\frac 1n\sum_{i=1}e^{x_i^T (w+ut)} (u^T x_i)^2\right]$
$ = c\|u\|\|u\|_w^2$
