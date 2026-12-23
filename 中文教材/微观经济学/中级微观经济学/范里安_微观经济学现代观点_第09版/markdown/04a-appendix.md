# 第 4 章　附录　边际效用与边际替代率的推导

我们首先要弄清楚“边际效用”的含义。与经济学中的其他领域一样，“边际”就是导数的意思。因此，商品 1 的边际效用就是

$$ MU_1 = \lim_{\Delta x_1 \to 0} \frac{u(x_1 + \Delta x_1, x_2) - u(x_1, x_2)}{\Delta x_1} = \frac{\partial u(x_1, x_2)}{\partial x_1} $$

注意，我们在这里使用了偏导数，因为商品 1 的边际效用是在商品 2 的数量保持不变的假设下进行计算的。

现在，我们可以采用微分形式重新表述正文中的边际替代率的推导过程。我们用两种方法进行这种推导，一种是微分，另一种是用隐函数。

在第一种方法中，我们考察效用保持不变时的一种变动（$\mathrm{d}x_1$，$\mathrm{d}x_2$）。因此，我们要求

$$ \mathrm{d}u = \frac{\partial u(x_1, x_2)}{\partial x_1}\mathrm{d}x_1 + \frac{\partial u(x_1, x_2)}{\partial x_2}\mathrm{d}x_2 = 0 $$

第一项度量的是微小变动 $\mathrm{d}x_1$ 所造成的效用增加，第二项度量的是微小变动 $\mathrm{d}x_2$ 所造成的效用增加。我们要对这些变动进行选择以使效用的总变动 $\mathrm{d}u$ 等于零。求解 $\mathrm{d}x_2/\mathrm{d}x_1$，我们得到

$$ \frac{\mathrm{d}x_2}{\mathrm{d}x_1} = -\frac{\partial u(x_1, x_2)/\partial x_1}{\partial u(x_1, x_2)/\partial x_2} $$

这正是正文中方程（4.1）的微分表达形式。

在第二种方法中，我们把无差异曲线看作是由函数 $x_2(x_1)$ 表示的。这就是说，对于每个 $x_1$ 的值，函数 $x_2(x_1)$ 都能告诉我们，为了留在那条特定的无差异曲线上，我们需要的 $x_2$ 是多少。因此，$x_2(x_1)$ 必须满足等式

$$ u(x_1, x_2(x_1)) \equiv k $$

式中的 $k$ 是所讨论的无差异曲线的效用标号。

对这个恒等式两边关于 $x_1$ 求微分，可以得到

$$ \frac{\partial u(x_1, x_2)}{\partial x_1} + \frac{\partial u(x_1, x_2)}{\partial x_2}\frac{\mathrm{d}x_2(x_1)}{\mathrm{d}x_1} = 0 $$

注意，在这个恒等式中有两个地方出现 $x_1$，所以 $x_1$ 的变动将通过两条途径使效用发生变动，因此，我们必须在出现 $x_1$ 的每一处求导。

接下来，求解这个方程并得到关于 $\partial x_2(x_1)/\partial x_1$ 的表达式

$$ \frac{\partial x_2(x_1)}{\partial x_1} = -\frac{\partial u(x_1, x_2)/\partial x_1}{\partial u(x_1, x_2)/\partial x_2} $$

这与我们以前得到的解相同。

虽然隐函数法要稍微严格一些，但只要你不做什么傻事，微分法就显得更为直接。

假设我们对一个效用函数作单调变换，例如，$v(x_1, x_2) = f(u(x_1, x_2))$。我们先计算这个效用函数的边际替代率（MRS）。根据连锁法则，我们可以得到

$$ \mathrm{MRS} = -\frac{\partial v/\partial x_1}{\partial v/\partial x_2} = -\frac{\partial f/\partial u \cdot \partial u/\partial x_1}{\partial f/\partial u \cdot \partial u/\partial x_2} = -\frac{\partial u/\partial x_1}{\partial u/\partial x_2} $$

因为分子分母中的 $\partial f/\partial u$ 可以消去。这表明边际替代率与效用的表示方法无关。

这使我们得到一个识别由不同效用函数表示的偏好的有用办法：已知两个效用函数，只要计算一下边际替代率，看看它们是否相同。如果它们相同，那么这两个效用函数就具有相同的无差异曲线。如果对于每个效用函数来说，偏好递增的方向相同，那么基本偏好也一定相同。

**例子：柯布-道格拉斯偏好**

柯布-道格拉斯偏好的边际替代率很容易用上面推导出的公式来计算。

如果我们选择对数表达式

$$ u(x_1, x_2) = c\ln x_1 + d\ln x_2 $$

那么，我们就会有

$$ \mathrm{MRS} = -\frac{\partial u(x_1, x_2)/\partial x_1}{\partial u(x_1, x_2)/\partial x_2} = -\frac{c/x_1}{d/x_2} = -\frac{cx_2}{dx_1} $$

注意，这里的 MRS 只取决于两个参数的比率和两种商品的数量。

如果我们选择指数表达式

$$ u(x_1, x_2) = x_1^c x_2^d $$

结果又会怎样？这时，我们会有

$$ \mathrm{MRS} = -\frac{\partial u(x_1, x_2)/\partial x_1}{\partial u(x_1, x_2)/\partial x_2} = -\frac{cx_1^{c-1}x_2^d}{dx_1^c x_2^{d-1}} = -\frac{cx_2}{dx_1} $$

这和上面的结果完全一样。当然，你一直知道，单调变换不可能改变边际替代率。