# Agénor (2023) 基础设施、女性时间配置与增长模型

## Section 0: Overview

### One-sentence Summary

基础设施通过替代女性家务时间释放女性进入市场劳动，从而提高家庭收入、储蓄和增长；但当歧视、议价、生育和育儿时间内生化后，这条链条会被拥堵和家庭内部再配置所削弱。

### Why This Model Matters

这篇模型最值得形式化的地方，不是“基础设施有生产率效应”这一点本身，而是它把女性时间配置放在增长机制的中心。政策问题并不是单纯的“多修路会不会更富”，而是“基础设施节省出来的女性时间究竟流向哪里”。如果流向市场劳动，那么它会改善家庭收入和长期增长；如果流向生育和照护，则女性就业未必显著上升，但家庭福利的改善可能转而体现在代际投资上。

从理论结构看，这类问题很难用一个纯粹静态的劳动供给模型来解释，因为基础设施与私人资本都要跨期积累，家庭的当期选择会影响下一期的生产能力。因此，原文采用两期 OLG 框架是合理的：成年期做消费、储蓄、家务投入和女性时间分配决策，老年期消费；同时政府把税收转化为基础设施资本，家庭把储蓄转化为私人资本，两类资本共同决定下一期产出。

### Logical Chain

主链：
`v_I ↑ -> k^I ↑ -> ell^{f,P} ↓ -> ell^{f,W} ↑ -> household income ↑ -> savings ↑ -> K^P_{t+1} ↑ -> growth ↑`

反馈链 1：
`ell^{f,W} ↑ -> discrimination ↓ -> bargaining power ↑ -> savings rate ↑ -> congestion on k^I ↑ -> main chain weakened`

反馈链 2：
`infrastructure-saved time ↑ -> fertility/childcare time ↑ -> ell^{f,W} response weakened`

### Scope Choice For This Skill Run

本轮 `$econ-model` 测试分为两层：

1. 文档层面完整推导基础模型，并把扩展模型写成可继续推导的结构。
2. YAML 校验层面使用“基础模型的最小闭式系统”进行自动验证，以保证 `S2` 的方程平衡和比较静态检查能跑通。

这意味着文档会保留经济学推导的细节，而 `model_spec.yaml` 会把基础模型压缩成几个关键 reduced-form 方程。

## Section 1: Economic Environment

### 1.1 Goods and Their Properties

模型中有两种商品。

1. 市场品 `Y_t`：可用于当期消费，也可储蓄并在下一期转化为私人资本；同时它也是家务生产的中间投入。
2. 家务品 `Q_t`：家庭内部生产、只在当期消费、不可储蓄。

基础设施服务不是单独消费的商品，而是进入家务生产和市场生产的公共投入。把基础设施写成公共资本与私人资本的比率 `k_t^I = K_t^I / K_t^P`，可以把“拥堵”直接写进模型：公共资本增加并不保证单位私人活动可享受的基础设施服务同步增加。

### 1.2 Agents

经济中有三类主体。

1. 家庭：每个家庭由一男一女组成，成年期联合决策，老年期只消费。男性把全部时间投入市场劳动；女性必须在家务生产与市场劳动之间分配时间。
2. 企业：竞争性企业，使用私人资本、男性劳动、女性劳动和基础设施生产市场品。
3. 政府：对工资收入征税，并把税收在基础设施投资和非生产性支出之间分配。

### 1.3 Timing and Horizon

时间离散，每个个体活两期。

1. 成年期：劳动、生产、家务、消费、储蓄和政府投资发生在这一期。
2. 老年期：家庭消费上一期储蓄带来的回报，不再工作。

私人资本和公共资本都在期末形成，并在下一期参与生产，因此这是一个典型的 OLG 增长结构。

### 1.4 Markets and Institutions

市场品市场和要素市场是竞争性的。劳动力市场允许对女性工资存在歧视性折扣；政府预算是当期平衡的，税收收入被拆分为基础设施投资和无生产性支出。家庭内部不是单一代表性个体，而是 collective household，这一点在扩展模型中尤其重要，因为女性议价权会影响储蓄倾向。

### 1.5 Load-Bearing Assumptions

以下假设是本模型结果真正依赖的假设。

1. 女性时间是稀缺的枢纽资源：`ell_t^{f,P} + ell_t^{f,W} = 1`。
2. 家务生产中基础设施与女性家务时间可替代：基础设施改善释放女性时间。
3. 男性劳动供给固定为 1：女性时间调整成为唯一关键劳动力边际。
4. 私人资本和公共资本都通过跨期积累决定增长：这使得基础设施政策进入长期增长率，而不仅是静态产出。
5. 基础模型先处理“内点解”，然后再用最低家务时间约束 `ell_m^{f,P}` 把结果截断成角点解。

## Section 2: Household Decision Problem

### 2.1 Objective Function

为便于推导，我们把夫妻的加权偏好压缩成一个“家庭层面的当前消费权重”：

$$
\eta_C \equiv \kappa \eta_C^f + (1-\kappa)\eta_C^m. \tag{H1}
$$

这一步保留了原文的核心含义：女性议价权 `\kappa` 越高，家庭偏好越接近女性，而在原文设定下女性更看重未来消费，因此更高的 `\kappa` 会提高储蓄倾向。

在该压缩表示下，家庭目标函数写为

$$
U_t = \eta_Q \ln Q_t + \eta_C \ln C_t + \frac{1-\eta_C}{1+\rho} \ln C_{t+1}. \tag{H2}
$$

这里 `C_t` 是家庭总当期市场消费，`C_{t+1}` 是老年期总消费。这个压缩不改变模型的主链，只是把四个个体消费变量聚合为两个家庭消费变量，以便把注意力集中在“家务时间 versus 市场劳动”这一核心边际。

### 2.2 Constraints

女性时间约束为

$$
\ell_t^{f,P} + \ell_t^{f,W} = 1. \tag{H3}
$$

其经济含义是：女性每增加一单位市场劳动，就必须减少一单位家务时间；因此基础设施的作用，实质上是改变这个权衡的技术条件。

家庭当期预算约束为

$$
C_t + m_t + s_t = (1-\tau) w_t. \tag{H4}
$$

老年期预算约束为

$$
C_{t+1} = (1+r_{t+1}) s_t. \tag{H5}
$$

家务生产函数为

$$
Q_t = \left(\ell_t^{f,P} + \zeta_Q k_t^I\right)^{\pi_Q} m_t, \qquad
k_t^I \equiv \frac{K_t^I}{K_t^P}. \tag{H6}
$$

这条生产函数体现了本文最核心的机制：基础设施服务与女性家务时间是可替代的。若 `k_t^I` 上升，则同一水平的家务品 `Q_t` 可以用更少的女性家务时间来生产。

最后，把对称均衡下的工资关系压缩为

$$
w_t = \Gamma w_t^f \ell_t^{f,W}, \qquad \Gamma \equiv 1 + b^{-1}. \tag{H7}
$$

这里 `\Gamma` 衡量“女性进入市场后带来的家庭总工资收入倍率”。`b` 越低，歧视越严重，女性每单位市场劳动转化为家庭收入的效率越低。

### 2.3 Lagrangian

把 `(H3)` 到 `(H6)` 放进家庭问题，拉格朗日函数为

$$
\begin{aligned}
\mathcal{L} =
&\ \eta_Q \ln Q_t + \eta_C \ln C_t + \frac{1-\eta_C}{1+\rho} \ln C_{t+1} \\
&+ \lambda_1 \left[(1-\tau)\Gamma w_t^f \ell_t^{f,W} - C_t - m_t - s_t\right] \\
&+ \lambda_2 \left[(1+r_{t+1})s_t - C_{t+1}\right] \\
&+ \lambda_3 \left[1 - \ell_t^{f,P} - \ell_t^{f,W}\right] \\
&+ \lambda_4 \left[\left(\ell_t^{f,P} + \zeta_Q k_t^I\right)^{\pi_Q} m_t - Q_t\right].
\end{aligned} \tag{H8}
$$

### 2.4 First-Order Conditions

对 `C_t` 求偏导，

$$
\frac{\partial \mathcal{L}}{\partial C_t}
= \frac{\eta_C}{C_t} - \lambda_1 = 0
\quad \Longrightarrow \quad
\lambda_1 = \frac{\eta_C}{C_t}. \tag{H9}
$$

`λ_1` 是家庭当期资源的边际价值。当前消费越低，额外一单位当期资源越有价值，因此 `λ_1` 越高。

对 `C_{t+1}` 求偏导，

$$
\frac{\partial \mathcal{L}}{\partial C_{t+1}}
= \frac{1-\eta_C}{(1+\rho) C_{t+1}} - \lambda_2 = 0
\quad \Longrightarrow \quad
\lambda_2 = \frac{1-\eta_C}{(1+\rho) C_{t+1}}. \tag{H10}
$$

对 `m_t` 求偏导，

$$
\frac{\partial \mathcal{L}}{\partial m_t}
= -\lambda_1 + \lambda_4 \left(\ell_t^{f,P} + \zeta_Q k_t^I\right)^{\pi_Q} = 0. \tag{H11}
$$

对 `Q_t` 求偏导，

$$
\frac{\partial \mathcal{L}}{\partial Q_t}
= \frac{\eta_Q}{Q_t} - \lambda_4 = 0
\quad \Longrightarrow \quad
\lambda_4 = \frac{\eta_Q}{Q_t}. \tag{H12}
$$

把 `(H6)` 和 `(H12)` 代入 `(H11)`：

$$
\lambda_1
= \lambda_4 \left(\ell_t^{f,P} + \zeta_Q k_t^I\right)^{\pi_Q}
= \frac{\eta_Q}{Q_t}\left(\ell_t^{f,P} + \zeta_Q k_t^I\right)^{\pi_Q}
= \frac{\eta_Q}{m_t}. \tag{H13}
$$

再把 `(H9)` 代入 `(H13)`，

$$
\frac{\eta_C}{C_t} = \frac{\eta_Q}{m_t}
\quad \Longrightarrow \quad
m_t = \frac{\eta_Q}{\eta_C} C_t. \tag{H14}
$$

这说明家务投入 `m_t` 和当期市场消费 `C_t` 之间存在固定支出比率：家务品偏好 `\eta_Q` 越高，家庭愿意用更多市场品去支持家务生产。

对 `s_t` 求偏导，

$$
\frac{\partial \mathcal{L}}{\partial s_t}
= -\lambda_1 + \lambda_2 (1+r_{t+1}) = 0. \tag{H15}
$$

把 `(H9)`、`(H10)` 和 `(H5)` 代入 `(H15)`，

$$
\frac{\eta_C}{C_t}
= \frac{1-\eta_C}{(1+\rho) C_{t+1}} (1+r_{t+1})
= \frac{1-\eta_C}{(1+\rho)(1+r_{t+1})s_t}(1+r_{t+1})
= \frac{1-\eta_C}{(1+\rho)s_t}. \tag{H16}
$$

因此，

$$
s_t = \frac{1-\eta_C}{(1+\rho)\eta_C} C_t. \tag{H17}
$$

这个式子把“偏好当前消费 versus 偏好未来消费”的冲突直接变成了储蓄行为：`η_C` 越低，家庭越重视未来消费，储蓄越高。

对 `\ell_t^{f,W}` 求偏导，

$$
\frac{\partial \mathcal{L}}{\partial \ell_t^{f,W}}
= \lambda_1 (1-\tau)\Gamma w_t^f - \lambda_3 = 0
\quad \Longrightarrow \quad
\lambda_3 = \lambda_1 (1-\tau)\Gamma w_t^f. \tag{H18}
$$

对 `\ell_t^{f,P}` 求偏导，

$$
\frac{\partial \mathcal{L}}{\partial \ell_t^{f,P}}
= -\lambda_3 + \lambda_4 \pi_Q
\left(\ell_t^{f,P} + \zeta_Q k_t^I\right)^{\pi_Q-1} m_t = 0. \tag{H19}
$$

把 `(H12)` 和 `(H6)` 代入 `(H19)`，

$$
\lambda_3
= \frac{\eta_Q}{Q_t}\pi_Q
\left(\ell_t^{f,P} + \zeta_Q k_t^I\right)^{\pi_Q-1} m_t
= \frac{\eta_Q \pi_Q}{\ell_t^{f,P} + \zeta_Q k_t^I}. \tag{H20}
$$

再把 `(H18)`、`(H9)` 代入 `(H20)`，

$$
\frac{\eta_Q \pi_Q}{\ell_t^{f,P} + \zeta_Q k_t^I}
= \frac{\eta_C}{C_t}(1-\tau)\Gamma w_t^f. \tag{H21}
$$

### 2.5 Optimal Decision Rules

先利用 `(H14)` 和 `(H17)` 回到预算约束 `(H4)`：

$$
C_t + \frac{\eta_Q}{\eta_C} C_t
+ \frac{1-\eta_C}{(1+\rho)\eta_C} C_t
= (1-\tau)\Gamma w_t^f \ell_t^{f,W}. \tag{H22}
$$

定义

$$
B \equiv 1 + \frac{\eta_Q}{\eta_C}
+ \frac{1-\eta_C}{(1+\rho)\eta_C}, \tag{H23}
$$

则

$$
C_t = \frac{(1-\tau)\Gamma w_t^f \ell_t^{f,W}}{B}
= \frac{(1-\tau)\Gamma w_t^f (1-\ell_t^{f,P})}{B}. \tag{H24}
$$

把 `(H24)` 代入 `(H21)`，

$$
\frac{\eta_Q \pi_Q}{\ell_t^{f,P} + \zeta_Q k_t^I}
= \frac{\eta_C}{(1-\tau)\Gamma w_t^f (1-\ell_t^{f,P})/B}
(1-\tau)\Gamma w_t^f. \tag{H25}
$$

约去公共项 `(1-\tau)\Gamma w_t^f` 后，

$$
\frac{\eta_Q \pi_Q}{\ell_t^{f,P} + \zeta_Q k_t^I}
= \frac{\eta_C B}{1-\ell_t^{f,P}}. \tag{H26}
$$

交叉相乘得到

$$
\eta_Q \pi_Q (1-\ell_t^{f,P})
= \eta_C B (\ell_t^{f,P} + \zeta_Q k_t^I). \tag{H27}
$$

展开右侧，

$$
\eta_Q \pi_Q - \eta_Q \pi_Q \ell_t^{f,P}
= \eta_C B \ell_t^{f,P} + \eta_C B \zeta_Q k_t^I. \tag{H28}
$$

把含 `\ell_t^{f,P}` 的项移到右边，

$$
\eta_Q \pi_Q - \eta_C B \zeta_Q k_t^I
= (\eta_Q \pi_Q + \eta_C B)\ell_t^{f,P}. \tag{H29}
$$

从而，

$$
\ell_t^{f,P}
= \frac{\eta_Q \pi_Q}{\eta_Q \pi_Q + \eta_C B}
- \frac{\eta_C B \zeta_Q}{\eta_Q \pi_Q + \eta_C B} k_t^I. \tag{H30}
$$

定义

$$
\widetilde{\Lambda}
\equiv \frac{\eta_Q \pi_Q}{\eta_Q \pi_Q + \eta_C B},
\qquad
\widetilde{\zeta}
\equiv \frac{\eta_C B \zeta_Q}{\eta_Q \pi_Q + \eta_C B}, \tag{H31}
$$

则内点解可写成

$$
\ell_t^{f,P} = \widetilde{\Lambda} - \widetilde{\zeta} k_t^I, \qquad
\ell_t^{f,W} = 1 - \widetilde{\Lambda} + \widetilde{\zeta} k_t^I. \tag{H32}
$$

这已经复现了原文最重要的结构性质：女性家务时间随基础设施比率线性下降，而女性市场劳动线性上升。原文的 `\Lambda` 和 `\zeta` 是在更细的消费分配和最低家务时间约束下得到的对应参数；这里的 `\widetilde{\Lambda}`、`\widetilde{\zeta}` 是压缩家庭表示下的同类对象。

如果进一步加入最低家务时间约束 `\ell_m^{f,P}`，则解被截断为

$$
\ell_t^{f,P} = \max\left\{\ell_m^{f,P}, \widetilde{\Lambda} - \widetilde{\zeta} k_t^I \right\}, \qquad
\ell_t^{f,W} = \min\left\{1-\ell_m^{f,P}, 1-\widetilde{\Lambda} + \widetilde{\zeta} k_t^I \right\}. \tag{H33}
$$

## Section 3: Firms and Production

### 3.1 Production Technology

采用原文的聚合生产关系：

$$
Y_t = A_0 (k_t^I)^\alpha (\ell_t^{f,W})^\beta K_t^P, \qquad A_0 \equiv 0.5^{2\beta}. \tag{F1}
$$

这个式子保留了三条核心边际。

1. `k_t^I` 上升提高市场生产率。
2. `\ell_t^{f,W}` 上升扩大有效女性劳动投入。
3. `K_t^P` 决定经济规模并承接跨期积累。

### 3.2 Wage Relation

由竞争定价和原文的歧视楔子，可把家庭总劳动收入压缩成

$$
w_t^f \ell_t^{f,W} + w_t^m = \beta(1+b)Y_t. \tag{F2}
$$

这意味着基础设施改善一旦推动女性市场劳动上升，就会通过更高的劳动收入进入储蓄和资本积累。

## Section 4: Government and Capital Accumulation

政府预算平衡并把税收分配给基础设施投资与非生产性支出：

$$
G_t^I = v_I \tau \beta(1+b)Y_t, \qquad
G_t^U = (1-v_I)\tau \beta(1+b)Y_t. \tag{G1}
$$

公共资本完全由基础设施投资形成：

$$
K_{t+1}^I = G_t^I. \tag{G2}
$$

私人资本由家庭储蓄形成。定义储蓄率

$$
\sigma \equiv \frac{s_t}{(1-\tau)\Gamma w_t^f \ell_t^{f,W}}. \tag{G3}
$$

由 `(H17)` 和 `(H24)`，

$$
\sigma
= \frac{\frac{1-\eta_C}{(1+\rho)\eta_C} C_t}
{(1-\tau)\Gamma w_t^f \ell_t^{f,W}}
= \frac{\frac{1-\eta_C}{(1+\rho)\eta_C}}
{1 + \frac{\eta_Q}{\eta_C} + \frac{1-\eta_C}{(1+\rho)\eta_C}}. \tag{G4}
$$

因此，储蓄率在基础模型中由偏好和议价结构决定。女性议价权提高若降低 `η_C`，则 `σ` 上升。

私人资本积累满足

$$
K_{t+1}^P = \sigma(1-\tau)\beta(1+b)Y_t. \tag{G5}
$$

## Section 5: Equilibrium

### 5.1 Equilibrium Definition

一个竞争均衡由下列对象构成：

1. 家庭最优选择 `C_t, C_{t+1}, m_t, s_t, \ell_t^{f,P}, \ell_t^{f,W}`。
2. 企业生产与工资定价满足 `(F1)` 和 `(F2)`。
3. 政府预算和资本积累满足 `(G1)` 到 `(G5)`。
4. 公共资本与私人资本都按其积累方程演化。

### 5.2 Aggregation and the Infrastructure Ratio

把 `(G2)` 与 `(G5)` 相除，

$$
\frac{K_{t+1}^I}{K_{t+1}^P}
= \frac{v_I \tau \beta(1+b)Y_t}
{\sigma(1-\tau)\beta(1+b)Y_t}
= \frac{v_I \tau}{\sigma(1-\tau)}. \tag{E1}
$$

在平衡增长路径上，`K_{t+1}^I/K_{t+1}^P = K_t^I/K_t^P = k^I`，所以

$$
k^I = \frac{v_I \tau}{\sigma(1-\tau)}. \tag{E2}
$$

这个式子清楚地表明：提高基础设施投资份额 `v_I` 会提高基础设施相对可得性，但更高储蓄率 `σ` 会加快私人资本积累，从而压低 `k^I`。这正是扩展模型里“拥堵反馈”能够削弱政策效果的入口。

### 5.3 Balanced-Growth Characterization

将 `(F1)` 代入 `(G5)`，

$$
K_{t+1}^P
= \sigma(1-\tau)\beta(1+b) A_0 (k_t^I)^\alpha (\ell_t^{f,W})^\beta K_t^P. \tag{E3}
$$

因此，

$$
\frac{K_{t+1}^P}{K_t^P}
= \sigma(1-\tau)\beta(1+b) A_0 (k_t^I)^\alpha (\ell_t^{f,W})^\beta. \tag{E4}
$$

定义平衡增长因子 `1+\gamma` 为 `K_{t+1}^P / K_t^P`，得到

$$
1+\gamma
= A_0 (k^I)^\alpha (\ell^{f,W})^\beta \sigma\beta(1-\tau)(1+b). \tag{E5}
$$

把 `(E2)` 和 `(H32)` 代入上式，可见基础设施政策影响增长有两条路径。

1. 直接路径：`v_I ↑ -> k^I ↑ -> market productivity ↑`。
2. 间接路径：`v_I ↑ -> k^I ↑ -> ell^{f,W} ↑ -> labor income and output ↑`。

## Section 6: Results and Propositions

### Proposition 1: Infrastructure Raises Female Market Work in the Interior Regime

**Formal statement**：
在内点区域 `\widetilde{\Lambda} - \widetilde{\zeta} k^I > \ell_m^{f,P}` 中，若 `\widetilde{\zeta} > 0`，则

$$
\frac{\partial \ell^{f,W}}{\partial v_I} > 0. \tag{P1}
$$

**Proof**：
由 `(H32)`，

$$
\ell^{f,W} = 1-\widetilde{\Lambda} + \widetilde{\zeta} k^I. \tag{P2}
$$

由 `(E2)`，

$$
k^I = \frac{v_I \tau}{\sigma(1-\tau)}. \tag{P3}
$$

把 `(P3)` 代入 `(P2)`，

$$
\ell^{f,W}
= 1-\widetilde{\Lambda}
+ \widetilde{\zeta}\frac{v_I\tau}{\sigma(1-\tau)}. \tag{P4}
$$

对 `v_I` 求导，

$$
\frac{\partial \ell^{f,W}}{\partial v_I}
= \widetilde{\zeta}\frac{\tau}{\sigma(1-\tau)} > 0. \tag{P5}
$$

不等号成立，因为 `\widetilde{\zeta} > 0`、`\tau > 0`、`\sigma > 0` 且 `1-\tau > 0`。

**Economic interpretation**：
基础设施投资份额上升提高了单位私人资本可获得的基础设施服务，从而用公共投入替代家务时间。只要女性仍处于内点区域，节省出来的时间就会被重新配置到市场劳动。

### Proposition 2: Infrastructure Raises Growth Through a Productivity Channel and a Female-Labor Channel

**Formal statement**：
在基础模型内点区域中，

$$
\frac{\partial \gamma}{\partial v_I} > 0. \tag{P6}
$$

**Proof**：
由 `(E5)`，

$$
1+\gamma
= A_0 (k^I)^\alpha (\ell^{f,W})^\beta \sigma\beta(1-\tau)(1+b). \tag{P7}
$$

取对数，

$$
\ln(1+\gamma)
= \ln A_0 + \alpha \ln k^I + \beta \ln \ell^{f,W}
+ \ln\left[\sigma\beta(1-\tau)(1+b)\right]. \tag{P8}
$$

对 `v_I` 求导，

$$
\frac{1}{1+\gamma}\frac{\partial \gamma}{\partial v_I}
= \alpha \frac{1}{k^I}\frac{\partial k^I}{\partial v_I}
+ \beta \frac{1}{\ell^{f,W}}\frac{\partial \ell^{f,W}}{\partial v_I}. \tag{P9}
$$

由 `(E2)`，

$$
\frac{\partial k^I}{\partial v_I}
= \frac{\tau}{\sigma(1-\tau)} > 0. \tag{P10}
$$

由命题 1，

$$
\frac{\partial \ell^{f,W}}{\partial v_I} > 0. \tag{P11}
$$

因为 `\alpha > 0`、`\beta > 0`、`k^I > 0`、`\ell^{f,W} > 0`，所以 `(P9)` 右边为正，从而

$$
\frac{\partial \gamma}{\partial v_I} > 0. \tag{P12}
$$

**Economic interpretation**：
增长效应来自两条同时运作的路径。第一条路径是“资本品位效应”：更高的基础设施比率直接提高市场生产率。第二条路径是“女性时间重配效应”：基础设施释放女性时间，扩大市场劳动，从而提高劳动收入和资本积累。

## Section 7: Extensions

### 7.1 Endogenous Discrimination and Bargaining

扩展一把下列关系内生化：

$$
b_t = b_m (\ell_t^{f,W})^{\mu_S}, \qquad
\kappa_t = \kappa_m b_t^{\mu_B}. \tag{X1}
$$

于是，基础设施改善不再只是通过 `k^I` 影响 `\ell_t^{f,W}`，还会通过 `\ell_t^{f,W}` 反过来影响 `b_t`、`\kappa_t` 和 `\sigma`。若储蓄率因议价改善而显著上升，则 `(E2)` 中分母增长会削弱 `k^I` 的提升，比较静态可能不再单调。

### 7.2 Fertility and Childcare Time

扩展二把女性时间约束改为

$$
\ell_t^{f,P} + \ell_t^{f,W} + n_t \ell_t^{f,R} = 1. \tag{X2}
$$

这样，基础设施节省出来的时间不再只在家务和市场劳动之间分配，也可能流向生育或对每个孩子的照护时间。因此，“基础设施提升女性就业”在扩展模型中只是一种可能结果，而不是必然结果。

## Section 8: Synthesis

### 8.1 Complete Mechanism Map

Main chain:
`v_I -> k^I -> ell^{f,P} down -> ell^{f,W} up -> labor income up -> savings up -> growth up`

Feedback 1:
`ell^{f,W} up -> discrimination down -> bargaining up -> savings rate up -> k^I diluted by faster K^P growth`

Feedback 2:
`time saved from housework -> fertility/childcare up -> ell^{f,W} response dampened`

### 8.2 Robustness and Limitation

基础模型中，“基础设施改善降低女性家务时间”这一结论相当稳健，因为它直接来自家务生产中的替代结构。更脆弱的是“节省出来的时间全部流向市场劳动”这一结论，它依赖于没有把生育和育儿写入时间约束，也依赖于更高储蓄不会过快拉高私人资本并削弱公共资本比率。

### 8.3 Verification Note

为保证自动化校验链路可运行，`model_spec.yaml` 编码的是基础模型的最小闭式系统，而不是上文全部 household FOC。换言之，文档负责呈现经济推导，YAML 负责验证最核心的 reduced-form 关系与比较静态方向。
