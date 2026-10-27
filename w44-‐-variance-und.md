你個理解已經接近，但要修正一個核心位：

「先檢查 independence，再拆 variance」主要適用於加法同減法。
 對 random variables 相乘或相除，即使 independent，variance 通常都唔可以簡單拆開。

可以將 variance 題分成以下幾類。

1. 單一 random variable 嘅 variance

假設要計：

Var⁡(f(X)).\operatorname{Var}(f(X)).

第一步唔係即刻睇 independence，因為只涉及一個 random variable。你要先辨認 f(X)f(X) 嘅 possible values 或 distribution。

如果 f(X)f(X) 仍然係 Bernoulli

如果：

f(X)∼Bernoulli⁡(q),f(X)\sim\operatorname{Bernoulli}(q),

咁：

Var⁡(f(X))=q(1−q).\operatorname{Var}(f(X))=q(1-q).

留意 parameter 未必仍然係原本嘅 pp。

例子：X2X^2

若：

X∼Bernoulli⁡(p),X\sim\operatorname{Bernoulli}(p),

因為：

02=0,12=1,0^2=0,\qquad 1^2=1,

所以：

X2=X.X^2=X.

因此：

X2∼Bernoulli⁡(p)X^2\sim\operatorname{Bernoulli}(p)

同：

Var⁡(X2)=p(1−p).\operatorname{Var}(X^2)=p(1-p).
例子：1−X1-X
1−X∼Bernoulli⁡(1−p),1-X\sim\operatorname{Bernoulli}(1-p),

所以：

Var⁡(1−X)=(1−p)p=p(1−p).\operatorname{Var}(1-X) = (1-p)p = p(1-p).
反例：2X2X
2X∈{0,2},2X\in\{0,2\},

所以 2X2X 唔係 Bernoulli，唔可以直接當成 Bernoulli 套 p(1−p)p(1-p)。

但可以用 scalar rule：

Var⁡(2X)=22Var⁡(X)=4p(1−p).\operatorname{Var}(2X) = 2^2\operatorname{Var}(X) = 4p(1-p).
2. Constant 乘 random variable

呢個同「兩個 random variables 相乘」完全不同。

如果 a,ba,b 係 constants：

Var⁡(aX+b)=a2Var⁡(X)\boxed{ \operatorname{Var}(aX+b)=a^2\operatorname{Var}(X) }

所以：

Var⁡(−Y2)=(−1)2Var⁡(Y2)=Var⁡(Y2).\operatorname{Var}(-Y^2) = (-1)^2\operatorname{Var}(Y^2) = \operatorname{Var}(Y^2).

呢度完全唔需要 independence，因為 −1-1 只係 constant。

要特別分清楚：

Var⁡(2X)\operatorname{Var}(2X)

係 constant 22 乘 XX，有簡單公式；但：

Var⁡(XY)\operatorname{Var}(XY)

係兩個 random variables 相乘，冇同樣嘅簡單公式。

3. 多個 random variables 相加或相減

假設：

X⊥Y.X\perp Y.

咁：

Var⁡(X+Y)=Var⁡(X)+Var⁡(Y).\operatorname{Var}(X+Y) = \operatorname{Var}(X)+\operatorname{Var}(Y).

減法可以視為：

X−Y=X+(−Y).X-Y=X+(-Y).

因此：

Var⁡(X−Y)=Var⁡(X)+Var⁡(−Y)=Var⁡(X)+(−1)2Var⁡(Y)=Var⁡(X)+Var⁡(Y),\begin{aligned} \operatorname{Var}(X-Y) &=\operatorname{Var}(X)+\operatorname{Var}(-Y)\\ &=\operatorname{Var}(X)+(-1)^2\operatorname{Var}(Y)\\ &=\operatorname{Var}(X)+\operatorname{Var}(Y), \end{aligned}

前提係 XX 同 YY independent，或者至少 uncorrelated。

留意，減法唔會令第二個 variance 變成負數。Variance 永遠非負，而且負號平方後消失。

一般情況

如果 X,YX,Y 未必 independent：

Var⁡(X+Y)=Var⁡(X)+Var⁡(Y)+2Cov⁡(X,Y),\operatorname{Var}(X+Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) + 2\operatorname{Cov}(X,Y),

而：

Var⁡(X−Y)=Var⁡(X)+Var⁡(Y)−2Cov⁡(X,Y).\operatorname{Var}(X-Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) - 2\operatorname{Cov}(X,Y).

所以 independence 嘅作用係令：

Cov⁡(X,Y)=0.\operatorname{Cov}(X,Y)=0.
4. Functions of independent variables 相加

如果：

X⊥Y,X\perp Y,

咁由課堂 lemma：

f(X)⊥g(Y).f(X)\perp g(Y).

因此：

Var⁡(f(X)+g(Y))=Var⁡(f(X))+Var⁡(g(Y)).\operatorname{Var}(f(X)+g(Y)) = \operatorname{Var}(f(X)) + \operatorname{Var}(g(Y)).

例如：

Var⁡(X2−Y2).\operatorname{Var}(X^2-Y^2).

你可以分兩步理解。

第一步：處理每一項自己嘅 variance

因為 X,YX,Y 係 Bernoulli：

X2=X,Y2=Y.X^2=X,\qquad Y^2=Y.

所以：

Var⁡(X2)=p(1−p),\operatorname{Var}(X^2)=p(1-p), Var⁡(Y2)=p(1−p).\operatorname{Var}(Y^2)=p(1-p).

而：

Var⁡(−Y2)=(−1)2Var⁡(Y2).\operatorname{Var}(-Y^2) = (-1)^2\operatorname{Var}(Y^2).
第二步：判斷能否相加

由：

X⊥YX\perp Y

可得：

X2⊥−Y2.X^2\perp -Y^2.

因此：

Var⁡(X2−Y2)=Var⁡(X2)+Var⁡(−Y2).\operatorname{Var}(X^2-Y^2) = \operatorname{Var}(X^2) + \operatorname{Var}(-Y^2).

所以你講嘅「兩部分」概念確實適用：

分別計每一項嘅 variance；
檢查各項 independent，決定 variance 能否相加。

但呢個 workflow 主要係針對 sum/difference。

5. 兩個 random variables 相乘

對：

Var⁡(XY),\operatorname{Var}(XY),

即使：

X⊥Y,X\perp Y,

都唔可以寫：

Var⁡(XY)=Var⁡(X)Var⁡(Y).\operatorname{Var}(XY) = \operatorname{Var}(X)\operatorname{Var}(Y).

呢條一般係錯嘅。

你要用 alternative formula：

Var⁡(XY)=E[X2Y2]−(E[XY])2.\operatorname{Var}(XY) = E[X^2Y^2]-(E[XY])^2.

如果 X,YX,Y independent，咁：

X2⊥Y2,X^2\perp Y^2,

所以：

E[X2Y2]=E[X2]E[Y2].E[X^2Y^2] = E[X^2]E[Y^2].

另外：

E[XY]=E[X]E[Y].E[XY]=E[X]E[Y].

因此：

Var⁡(XY)=E[X2]E[Y2]−(E[X])2(E[Y])2\boxed{ \operatorname{Var}(XY) = E[X^2]E[Y^2] - (E[X])^2(E[Y])^2 }

呢個仍然唔係兩個 variances 直接相乘。

亦可以再整理成：

Var⁡(XY)=Var⁡(X)Var⁡(Y)+Var⁡(X)(E[Y])2+Var⁡(Y)(E[X])2,\operatorname{Var}(XY) = \operatorname{Var}(X)\operatorname{Var}(Y) + \operatorname{Var}(X)(E[Y])^2 + \operatorname{Var}(Y)(E[X])^2,

前提係 X,YX,Y independent。

Bernoulli 嘅特殊情況

如果：

X,Y∼Bernoulli⁡(p)X,Y\sim\operatorname{Bernoulli}(p)

而且 independent，咁：

XY={1,X=1 and Y=1,0,otherwise.XY= \begin{cases} 1,&X=1\text{ and }Y=1,\\ 0,&\text{otherwise}. \end{cases}

所以：

Pr⁡(XY=1)=p2.\Pr(XY=1)=p^2.

因此：

XY∼Bernoulli⁡(p2).XY\sim\operatorname{Bernoulli}(p^2).

呢個時候先可以用 Bernoulli variance：

Var⁡(XY)=p2(1−p2).\operatorname{Var}(XY) = p^2(1-p^2).

注意原因唔係「X,YX,Y independent，所以 variance 可以乘」。真正原因係：

Independence 令： P(XY=1)=P(X=1,Y=1)=p2;P(XY=1)=P(X=1,Y=1)=p^2;
XYXY 只取 0 或 1；
因此 XY∼Bernoulli⁡(p2)XY\sim\operatorname{Bernoulli}(p^2)；
再用 Bernoulli variance。
6. 兩個 random variables 相除

對：

Var⁡(XY),\operatorname{Var}\left(\frac{X}{Y}\right),

一般亦冇簡單公式。

即使 X,YX,Y independent，都唔可以寫：

Var⁡(XY)=Var⁡(X)Var⁡(Y).\operatorname{Var}\left(\frac XY\right) = \frac{\operatorname{Var}(X)}{\operatorname{Var}(Y)}.

呢條一般係錯嘅。

你首先要確保：

P(Y=0)=0P(Y=0)=0

或者至少清楚處理 Y=0Y=0 嘅情況，否則 X/YX/Y 可能根本冇定義。

跟住通常要用：

Var⁡(XY)=E[X2Y2]−(E[XY])2.\operatorname{Var}\left(\frac XY\right) = E\left[\frac{X^2}{Y^2}\right] - \left(E\left[\frac XY\right]\right)^2.

如果 X,YX,Y independent，而且所需 expectations 存在：

E[XY]=E[X]E[1Y],E\left[\frac XY\right] = E[X]E\left[\frac1Y\right],

以及：

E[X2Y2]=E[X2]E[1Y2].E\left[\frac{X^2}{Y^2}\right] = E[X^2]E\left[\frac1{Y^2}\right].

所以：

Var⁡(XY)=E[X2]E[1Y2]−(E[X])2(E[1Y])2.\operatorname{Var}\left(\frac XY\right) = E[X^2]E\left[\frac1{Y^2}\right] - (E[X])^2\left(E\left[\frac1Y\right]\right)^2.

但你目前 Module 9 通常唔會要求用到咁複雜嘅 division formula。

最實用 decision tree
情況 A：Var⁡(f(X))\operatorname{Var}(f(X))

問：

f(X)f(X) 可以取咩值？
f(X)f(X) 係咪 Bernoulli？
如果係 Bernoulli(q)(q)： Var⁡(f(X))=q(1−q).\operatorname{Var}(f(X))=q(1-q).
如果係 affine transformation aX+baX+b： Var⁡(aX+b)=a2Var⁡(X).\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X).
否則用： E[f(X)2]−(E[f(X)])2.E[f(X)^2]-(E[f(X)])^2.
情況 B：Var⁡(f(X)+g(Y))\operatorname{Var}(f(X)+g(Y))
先分別計： Var⁡(f(X)),Var⁡(g(Y)).\operatorname{Var}(f(X)),\qquad \operatorname{Var}(g(Y)).
再檢查： f(X)⊥g(Y)?f(X)\perp g(Y)?
如果 independent： Var⁡(f(X)+g(Y))=Var⁡(f(X))+Var⁡(g(Y)).\operatorname{Var}(f(X)+g(Y)) = \operatorname{Var}(f(X)) + \operatorname{Var}(g(Y)).
情況 C：Var⁡(f(X)g(Y))\operatorname{Var}(f(X)g(Y))

唔可以直接將 variances 相乘。

通常用：

Var⁡(f(X)g(Y))=E[f(X)2g(Y)2]−(E[f(X)g(Y)])2.\operatorname{Var}(f(X)g(Y)) = E[f(X)^2g(Y)^2] - (E[f(X)g(Y)])^2.

如果 X⊥YX\perp Y，先利用：

f(X)⊥g(Y)f(X)\perp g(Y)

拆 expectations。

情況 D：Var⁡(f(X)/g(Y))\operatorname{Var}(f(X)/g(Y))
先確認 denominator 唔會係 0；
唔可以直接將 variances 相除；
用 alternative formula；
Independence 只可以幫你拆 expectation products，唔會直接產生 variance division rule。
最核心修正版

你原本概念可以修正成：

對一個 transformed random variable，我先找出佢嘅 distribution。如果佢仍然係 Bernoulli(q)(q)，就用 q(1−q)q(1-q)；如果係 constant scaling，就用 Var⁡(aX+b)=a2Var⁡(X)\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)；否則用 alternative variance formula。

對多個 random variables 嘅加法或減法，我先分別計每一項 variance，然後檢查佢哋係咪 independent 或 uncorrelated，先決定可唔可以將 variances 相加。

對 multiplication 或 division，independence 唔代表可以將 variances 直接相乘或相除。Independence只可以幫我拆開 product expectations，通常仍然要使用 alternative variance formula。

一句 cheat-sheet 口訣：

Sum or difference:
check independence, then add variances.

Constant multiplication:
square the constant.

Random-variable multiplication or division:
do not multiply or divide variances;
use E[U²] - (E[U])².

如果 a,ba,b 係 constants，你做：

Var⁡(aX+b)=a2Var⁡(X)\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)

應該引用：

the scalar multiplication and translation rules for variance

或者簡潔寫：

By the linear transformation rule for variance,

留意，呢度有時會口語稱為 linearity of variance，但 variance 並非真正 linear，因為 aa 會變成 a2a^2。

功課推薦寫法
Since $a$ and $b$ are constants, by the linear
transformation rule for variance,
\[
\operatorname{Var}(aX+b)
=
a^2\operatorname{Var}(X).
\]


Rendered：

Since aa and bb are constants, by the linear transformation rule for variance,

Var⁡(aX+b)=a2Var⁡(X).\operatorname{Var}(aX+b) = a^2\operatorname{Var}(X).
如果想分開引用兩條 rules

你亦可以寫得詳細少少：

Using the scalar multiplication rule and the fact that adding
a constant does not change variance,
\[
\operatorname{Var}(aX+b)
=
a^2\operatorname{Var}(X).
\]


背後係兩條 rule：

Var⁡(aX)=a2Var⁡(X)\operatorname{Var}(aX)=a^2\operatorname{Var}(X)

同：

Var⁡(X+b)=Var⁡(X).\operatorname{Var}(X+b)=\operatorname{Var}(X).

因此：

Var⁡(aX+b)=Var⁡(aX)=a2Var⁡(X).\operatorname{Var}(aX+b) = \operatorname{Var}(aX) = a^2\operatorname{Var}(X).
套返 −Y2-Y^2

因為 −1-1 係 constant：

By the scalar multiplication rule for variance,
\[
\operatorname{Var}(-Y^2)
=
(-1)^2\operatorname{Var}(Y^2)
=
\operatorname{Var}(Y^2).
\]


呢一步唔需要 independence。Independence 係下一步將兩項 variance 相加時先用：

Since $X^2$ and $-Y^2$ are independent,
\[
\operatorname{Var}(X^2-Y^2)
=
\operatorname{Var}(X^2)
+
\operatorname{Var}(-Y^2).
\]


所以完整邏輯係：

Functions lemma

X⊥Y⟹X2⊥−Y2.X\perp Y\Longrightarrow X^2\perp -Y^2.

Variance addition for independent variables

Var⁡(X2−Y2)=Var⁡(X2)+Var⁡(−Y2).\operatorname{Var}(X^2-Y^2) = \operatorname{Var}(X^2)+\operatorname{Var}(-Y^2).

Scalar multiplication rule

Var⁡(−Y2)=(−1)2Var⁡(Y2).\operatorname{Var}(-Y^2) = (-1)^2\operatorname{Var}(Y^2).

Bernoulli variance

X2=X,Y2=YX^2=X,\quad Y^2=Y

所以：

Var⁡(X2)=Var⁡(Y2)=p(1−p).\operatorname{Var}(X^2)=\operatorname{Var}(Y^2)=p(1-p).

最值得記住嘅一句係：

Constant multiplication: square the constant. Adding a constant: no change to variance.

即：

Var⁡(aX+b)=a2Var⁡(X).\boxed{\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)}.