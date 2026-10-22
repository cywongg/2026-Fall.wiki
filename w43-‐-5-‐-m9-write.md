why 0 mod 2 = 0

可以。Question 4(b) 其實包含 兩個相反方向嘅證明任務：

證明 X,Y,ZX,Y,Z pairwise independent
證明 X,Y,ZX,Y,Z not mutually independent

最重要係分清楚：

Pairwise：每次只睇兩個 random variables
Mutual：三個 random variables 一齊睇
Step 0：沿用 4(a) 嘅 master table

由於：

Z=(X+Y) mod 2,Z=(X+Y)\bmod 2,

而 X,Y∈{0,1}X,Y\in\{0,1\}，所以只有四個基本 cases：

XYZProbability0001/40111/41011/41101/4\begin{array}{c|c|c|c} X&Y&Z&\text{Probability}\\ \hline 0&0&0&1/4\\ 0&1&1&1/4\\ 1&0&1&1/4\\ 1&1&0&1/4 \end{array}

每行機率係 1/41/4，因為 X,YX,Y independent，而且：

P(X=x)=P(Y=y)=12P(X=x)=P(Y=y)=\frac12

對所有 x,y∈{0,1}x,y\in\{0,1\} 成立。因此：

P(X=x,Y=y)=P(X=x)P(Y=y)=12⋅12=14.P(X=x,Y=y) = P(X=x)P(Y=y) = \frac12\cdot\frac12 = \frac14.

呢張表可以完成成個 4(b)。

Part 1：證明 pairwise independent

Pairwise independent 意思係要證明以下三對：

X⊥Y,X⊥Z,Y⊥Z.X\perp Y, \qquad X\perp Z, \qquad Y\perp Z.
第一對：X⊥YX\perp Y

呢個唔需要重新證明，因為題目已經講：

Let XX and YY be independent Bernoulli random variables.

所以直接寫：

X⊥YX\perp Y

by assumption。

第二對：證明 X⊥ZX\perp Z
Independence 定義

要證明 X⊥ZX\perp Z，必須證明：

P(X=x,Z=z)=P(X=x)P(Z=z)P(X=x,Z=z) = P(X=x)P(Z=z)

對所有：

x,z∈{0,1}x,z\in\{0,1\}

成立。

請注意，唔可以寫：

P(X)P(Z)=P(X∩Z).P(X)P(Z)=P(X\cap Z).

因為 X,ZX,Z 係 random variables，唔係 events。你要指定值，例如：

P(X=0,Z=1).P(X=0,Z=1).
從 master table 讀出 joint probabilities

由表格：

X=0,Z=0X=0,Z=0 出現一次，probability 1/41/4
X=0,Z=1X=0,Z=1 出現一次，probability 1/41/4
X=1,Z=0X=1,Z=0 出現一次，probability 1/41/4
X=1,Z=1X=1,Z=1 出現一次，probability 1/41/4

所以，對所有 x,z∈{0,1}x,z\in\{0,1\}：

P(X=x,Z=z)=14.P(X=x,Z=z)=\frac14.

另一方面，由 Bernoulli(1/2)(1/2)：

P(X=x)=12.P(X=x)=\frac12.

而你喺 4(a) 已經證明：

Z∼Bernoulli⁡(12),Z\sim\operatorname{Bernoulli}\left(\frac12\right),

所以：

P(Z=z)=12.P(Z=z)=\frac12.

因此：

P(X=x)P(Z=z)=12⋅12=14=P(X=x,Z=z).\begin{aligned} P(X=x)P(Z=z) &=\frac12\cdot\frac12\\ &=\frac14\\ &=P(X=x,Z=z). \end{aligned}

因為呢條式對所有 x,z∈{0,1}x,z\in\{0,1\} 都成立，所以：

X⊥Z.\boxed{X\perp Z}.
你對 P(Z)P(Z) 嘅疑問

你話：

P(Z)P(Z) can be 0.5, can be 0.5, depending on whether Z=0Z=0 or Z=1Z=1.

正確寫法係：

P(Z=0)=12P(Z=0)=\frac12

同：

P(Z=1)=12.P(Z=1)=\frac12.

兩者同時成立，冇矛盾。意思係：

一半機會 Z=0Z=0
一半機會 Z=1Z=1

由於：

P(Z=0)+P(Z=1)=1,P(Z=0)+P(Z=1)=1,

所以係一個完整 distribution。

證明 independence 時，你唔係使用含糊嘅 P(Z)P(Z)，而係根據當時檢查嘅 value，使用：

P(Z=z).P(Z=z).

例如檢查 X=0,Z=1X=0,Z=1 時：

P(X=0,Z=1)=?P(X=0)P(Z=1).P(X=0,Z=1) \stackrel{?}{=} P(X=0)P(Z=1).

兩邊都係 1/41/4。

第三對：證明 Y⊥ZY\perp Z

方法完全相同。

要證明：

P(Y=y,Z=z)=P(Y=y)P(Z=z)P(Y=y,Z=z) = P(Y=y)P(Z=z)

對所有：

y,z∈{0,1}y,z\in\{0,1\}

成立。

由 master table 可以讀出，每個 possible pair：

(Y,Z)=(0,0),(0,1),(1,0),(1,1)(Y,Z)=(0,0),(0,1),(1,0),(1,1)

都恰好出現一次，所以：

P(Y=y,Z=z)=14.P(Y=y,Z=z)=\frac14.

另一方面：

P(Y=y)=12,P(Z=z)=12.P(Y=y)=\frac12, \qquad P(Z=z)=\frac12.

因此：

P(Y=y)P(Z=z)=12⋅12=14=P(Y=y,Z=z).\begin{aligned} P(Y=y)P(Z=z) &=\frac12\cdot\frac12\\ &=\frac14\\ &=P(Y=y,Z=z). \end{aligned}

對所有 y,zy,z 都成立，所以：

Y⊥Z.\boxed{Y\perp Z}.
Pairwise independence 結論

我哋而家有：

X⊥YX\perp Y

由題目給定，

X⊥ZX\perp Z

由 joint probabilities 證明，

以及：

Y⊥Z.Y\perp Z.

因此：

X,Y,Z are pairwise independent.\boxed{X,Y,Z\text{ are pairwise independent}.}
Part 2：證明 not mutually independent

Mutual independence 比 pairwise independence 要求更強。

如果 X,Y,ZX,Y,Z mutually independent，咁對所有 x,y,z∈{0,1}x,y,z\in\{0,1\}，都要有：

P(X=x,Y=y,Z=z)=P(X=x)P(Y=y)P(Z=z).P(X=x,Y=y,Z=z) = P(X=x)P(Y=y)P(Z=z).

要證明 not mutually independent，你只需要搵到一個 triple 唔符合呢條式。

點樣揀 counterexample？

利用：

Z=(X+Y) mod 2.Z=(X+Y)\bmod2.

一旦知道 X,YX,Y，ZZ 就被完全決定。

例如，如果：

X=0,Y=0,X=0,\qquad Y=0,

咁：

Z=(0+0) mod 2=0.Z=(0+0)\bmod2=0.

所以以下三件事冇可能同時發生：

X=0,Y=0,Z=1.X=0,\quad Y=0,\quad Z=1.

因此：

P(X=0,Y=0,Z=1)=0.P(X=0,Y=0,Z=1)=0.

但三個 marginal probabilities 嘅乘積係：

P(X=0)P(Y=0)P(Z=1).P(X=0)P(Y=0)P(Z=1).

由於每一項都係 1/21/2，呢個乘積係一個正數，唔會等於 0。

所以：

P(X=0,Y=0,Z=1)≠P(X=0)P(Y=0)P(Z=1).P(X=0,Y=0,Z=1) \neq P(X=0)P(Y=0)P(Z=1).

因此：

X,Y,Z are not mutually independent.\boxed{X,Y,Z\text{ are not mutually independent}.}
點解兩兩獨立，但三個一齊唔獨立？

呢個係題目真正想你理解嘅地方。

只知道 XX

如果只知道 X=0X=0，你仍然唔知道 ZZ：

Y=0Y=0 時，Z=0Z=0
Y=1Y=1 時，Z=1Z=1

所以 ZZ 仍然各有一半機會係 0 或 1。知道 XX 冇幫你預測 ZZ。

因此 X⊥ZX\perp Z。

只知道 YY

同樣，知道 YY 亦唔足以預測 ZZ。

因此 Y⊥ZY\perp Z。

同時知道 XX 同 YY

如果同時知道 X,YX,Y，就可以完全決定：

Z=(X+Y) mod 2.Z=(X+Y)\bmod2.

所以三個 variables 之間有一個隱藏嘅三方關係。

一句說話記：

單獨知道其中一個，唔會透露 ZZ；但同時知道 X,YX,Y，就完全知道 ZZ。

所以佢哋可以 pairwise independent，但 not mutually independent。

你可以點樣寫成正式答案？

你可以用以下結構，然後自己填入細節：

By assumption, X and Y are independent.

From the table, each possible pair (x,z) in {0,1}^2
occurs with probability 1/4. Also,

P(X=x)=1/2 and P(Z=z)=1/2.

Therefore, for all x,z in {0,1},

P(X=x,Z=z)
= 1/4
= (1/2)(1/2)
= P(X=x)P(Z=z).

Hence X and Z are independent.

Similarly, each possible pair (y,z) occurs with probability
1/4, while P(Y=y)=P(Z=z)=1/2. Therefore Y and Z
are independent.

Thus X,Y,Z are pairwise independent.


然後第二段：

However, Z is completely determined by X and Y.

Choose one triple that is incompatible with
Z=(X+Y) mod 2.

Its joint probability is 0, but the product

P(X=x)P(Y=y)P(Z=z)

is positive. Therefore the mutual-independence equality
fails for this triple.

Hence X,Y,Z are not mutually independent.


最核心嘅 proof pattern係：

Prove independence⇒check product equality for every value combination\boxed{ \text{Prove independence} \Rightarrow \text{check product equality for every value combination} }

但：

Disprove mutual independence⇒find one triple where product equality fails\boxed{ \text{Disprove mutual independence} \Rightarrow \text{find one triple where product equality fails} }


--
<head></head><div style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; font-family: &quot;Segoe UI&quot;; font-size: 14px; line-height: 20px;"><p>當然。以下係你貼出嚟嗰條題目原文，加埋你嘅答案同典型官方答案，放埋一齊方便對照。</p><hr><h1>Question</h1><blockquote><p>Zachary and Nikhila are contestants on a game show called “Spin to Win.”</p><p>They each stand in front of their own large, identical spinning wheel.</p><p>Each wheel is divided into equal sections numbered</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>1</mn><mo separator="true">,</mo><mn>2</mn><mo separator="true">,</mo><mn>3</mn><mo separator="true">,</mo><mo>…</mo><mo separator="true">,</mo><mn>3</mn><mi>n</mi><mo separator="true">,</mo></mrow></semantics></math></span><p>where<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow></semantics></math></span><span class="Apple-converted-space"> </span>is a positive integer.</p><p>Zachary spins his wheel and lands on a number<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi></mrow></semantics></math></span>.</p><p>Independently, Nikhila spins her wheel and lands on a number<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>d</mi></mrow></semantics></math></span>.</p><p>Assume both wheels are fair.</p><p>The game features two different bonus prizes:</p><p><strong>The Sum Bonus (<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>S</mi></mrow></semantics></math></span>)</strong>: awarded if<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mo>+</mo><mi>d</mi></mrow></semantics></math></span><span class="Apple-converted-space"> </span>is divisible by 3.</p><p><strong>The Product Bonus (<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi></mrow></semantics></math></span>)</strong>: awarded if<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mo>⋅</mo><mi>d</mi></mrow></semantics></math></span><span class="Apple-converted-space"> </span>is divisible by 3.</p><p>Are the events of winning the Sum Bonus and the Product Bonus independent?</p><p>Begin by clearly defining the probability space in which you work, and then prove your answer.</p></blockquote><hr><h1>Your Answer</h1><h3>Probability Space</h3><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">Ω</mi><mo>=</mo><mo stretchy="false">{</mo><mn>1</mn><mo separator="true">,</mo><mo>…</mo><mo separator="true">,</mo><mn>3</mn><mi>n</mi><mo stretchy="false">}</mo><mo>×</mo><mo stretchy="false">{</mo><mn>1</mn><mo separator="true">,</mo><mo>…</mo><mo separator="true">,</mo><mn>3</mn><mi>n</mi><mo stretchy="false">}</mo></mrow></semantics></math></span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi mathvariant="normal">Ω</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mo stretchy="false">(</mo><mn>3</mn><mi>n</mi><msup><mo stretchy="false">)</mo><mn>2</mn></msup><mo>=</mo><mn>9</mn><msup><mi>n</mi><mn>2</mn></msup><mi mathvariant="normal">.</mi></mrow></semantics></math></span><p>There are exactly:</p><ul><li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow></semantics></math></span><span class="Apple-converted-space"> </span>numbers congruent to<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>0</mn><mspace></mspace><mspace width="0.4444em"></mspace><mo stretchy="false">(</mo><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">d</mi></mrow><mspace width="0.3333em"></mspace><mn>3</mn><mo stretchy="false">)</mo></mrow></semantics></math></span></li><li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow></semantics></math></span><span class="Apple-converted-space"> </span>numbers congruent to<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn><mspace></mspace><mspace width="0.4444em"></mspace><mo stretchy="false">(</mo><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">d</mi></mrow><mspace width="0.3333em"></mspace><mn>3</mn><mo stretchy="false">)</mo></mrow></semantics></math></span></li><li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow></semantics></math></span><span class="Apple-converted-space"> </span>numbers congruent to<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn><mspace></mspace><mspace width="0.4444em"></mspace><mo stretchy="false">(</mo><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">d</mi></mrow><mspace width="0.3333em"></mspace><mn>3</mn><mo stretchy="false">)</mo></mrow></semantics></math></span></li></ul><hr><h3>Event<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>S</mi></mrow></semantics></math></span></h3><p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mo>+</mo><mi>d</mi></mrow></semantics></math></span><span class="Apple-converted-space"> </span>divisible by 3.</p><p>Possible residue pairs:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mtext> </mtext><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>2</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mtext> </mtext><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow></semantics></math></span><p>Each contributes<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi>n</mi><mn>2</mn></msup></mrow></semantics></math></span><span class="Apple-converted-space"> </span>outcomes.</p><p>Therefore</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>S</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>3</mn><msup><mi>n</mi><mn>2</mn></msup></mrow></semantics></math></span><p>and</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mrow><mn>3</mn><msup><mi>n</mi><mn>2</mn></msup></mrow><mrow><mn>9</mn><msup><mi>n</mi><mn>2</mn></msup></mrow></mfrac><mo>=</mo><mfrac><mn>1</mn><mn>3</mn></mfrac><mi mathvariant="normal">.</mi></mrow></semantics></math></span><hr><h3>Event<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi></mrow></semantics></math></span></h3><p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mi>d</mi></mrow></semantics></math></span><span class="Apple-converted-space"> </span>divisible by 3.</p><p>This happens iff at least one factor is divisible by 3.</p><p>Possible residue pairs:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mtext> </mtext><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mtext> </mtext><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>2</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mtext> </mtext><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mtext> </mtext><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow></semantics></math></span><p>Therefore</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>P</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>5</mn><msup><mi>n</mi><mn>2</mn></msup></mrow></semantics></math></span><p>and</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mrow><mn>5</mn><msup><mi>n</mi><mn>2</mn></msup></mrow><mrow><mn>9</mn><msup><mi>n</mi><mn>2</mn></msup></mrow></mfrac><mo>=</mo><mfrac><mn>5</mn><mn>9</mn></mfrac><mi mathvariant="normal">.</mi></mrow></semantics></math></span><hr><h3>Event<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>S</mi><mo>∩</mo><mi>P</mi></mrow></semantics></math></span></h3><p>Among</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mtext> </mtext><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>2</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mtext> </mtext><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow></semantics></math></span><p>only</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow></semantics></math></span><p>also satisfies the Product Bonus.</p><p>Thus</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>S</mi><mo>∩</mo><mi>P</mi><mi mathvariant="normal">∣</mi><mo>=</mo><msup><mi>n</mi><mn>2</mn></msup></mrow></semantics></math></span><p>and</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><msup><mi>n</mi><mn>2</mn></msup><mrow><mn>9</mn><msup><mi>n</mi><mn>2</mn></msup></mrow></mfrac><mo>=</mo><mfrac><mn>1</mn><mn>9</mn></mfrac><mi mathvariant="normal">.</mi></mrow></semantics></math></span><hr><h3>Independence Test</h3><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>1</mn><mn>3</mn></mfrac><mo>⋅</mo><mfrac><mn>5</mn><mn>9</mn></mfrac><mo>=</mo><mfrac><mn>5</mn><mn>27</mn></mfrac></mrow></semantics></math></span><p>while</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>1</mn><mn>9</mn></mfrac><mi mathvariant="normal">.</mi></mrow></semantics></math></span><p>Since</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mfrac><mn>1</mn><mn>9</mn></mfrac><mo mathvariant="normal">≠</mo><mfrac><mn>5</mn><mn>27</mn></mfrac><mo separator="true">,</mo></mrow></semantics></math></span><p>the events are<span class="Apple-converted-space"> </span><strong>not independent</strong>.</p><hr><h1>Typical Official / Recommended Solution</h1><h3>Define Events</h3><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>S</mi><mo>=</mo><mo stretchy="false">{</mo><mi>c</mi><mo>+</mo><mi>d</mi><mo>≡</mo><mn>0</mn><mspace></mspace><mspace width="1em"></mspace><mo stretchy="false">(</mo><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">d</mi></mrow><mspace width="0.3333em"></mspace><mn>3</mn><mo stretchy="false">)</mo><mo stretchy="false">}</mo></mrow></semantics></math></span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo>=</mo><mo stretchy="false">{</mo><mi>c</mi><mi>d</mi><mo>≡</mo><mn>0</mn><mspace></mspace><mspace width="1em"></mspace><mo stretchy="false">(</mo><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">d</mi></mrow><mspace width="0.3333em"></mspace><mn>3</mn><mo stretchy="false">)</mo><mo stretchy="false">}</mo></mrow></semantics></math></span><p>Since among<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn><mo separator="true">,</mo><mo>…</mo><mo separator="true">,</mo><mn>3</mn><mi>n</mi></mrow></semantics></math></span>, each residue class modulo 3 occurs equally often,</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>c</mi><mo>≡</mo><mn>0</mn><mo stretchy="false">)</mo><mo>=</mo><mi>P</mi><mo stretchy="false">(</mo><mi>c</mi><mo>≡</mo><mn>1</mn><mo stretchy="false">)</mo><mo>=</mo><mi>P</mi><mo stretchy="false">(</mo><mi>c</mi><mo>≡</mo><mn>2</mn><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>1</mn><mn>3</mn></mfrac><mi mathvariant="normal">.</mi></mrow></semantics></math></span><hr><h3>Compute<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo></mrow></semantics></math></span></h3><p>The sum is divisible by 3 when</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mtext> </mtext><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>2</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mtext> </mtext><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo><mi mathvariant="normal">.</mi></mrow></semantics></math></span><p>Therefore</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mn>3</mn><mrow><mo fence="true">(</mo><mfrac><mn>1</mn><mn>3</mn></mfrac><mo fence="true">)</mo></mrow><mrow><mo fence="true">(</mo><mfrac><mn>1</mn><mn>3</mn></mfrac><mo fence="true">)</mo></mrow><mo>=</mo><mfrac><mn>1</mn><mn>3</mn></mfrac><mi mathvariant="normal">.</mi></mrow></semantics></math></span><hr><h3>Compute<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></semantics></math></span></h3><p>The product is divisible by 3 iff at least one factor is divisible by 3.</p><p>Use the complement:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mn>1</mn><mo>−</mo><mi>P</mi><mo stretchy="false">(</mo><mtext>neither divisible by </mtext><mn>3</mn><mo stretchy="false">)</mo><mi mathvariant="normal">.</mi></mrow></semantics></math></span><p>Since</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mtext>not divisible by </mtext><mn>3</mn><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>2</mn><mn>3</mn></mfrac><mo separator="true">,</mo></mrow></semantics></math></span><p>we get</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mn>1</mn><mo>−</mo><msup><mrow><mo fence="true">(</mo><mfrac><mn>2</mn><mn>3</mn></mfrac><mo fence="true">)</mo></mrow><mn>2</mn></msup><mo>=</mo><mn>1</mn><mo>−</mo><mfrac><mn>4</mn><mn>9</mn></mfrac><mo>=</mo><mfrac><mn>5</mn><mn>9</mn></mfrac><mi mathvariant="normal">.</mi></mrow></semantics></math></span><hr><h3>Compute<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></semantics></math></span></h3><p>To satisfy both bonuses:</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>c</mi><mo>+</mo><mi>d</mi><mo>≡</mo><mn>0</mn><mspace></mspace><mspace width="1em"></mspace><mo stretchy="false">(</mo><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">d</mi></mrow><mspace width="0.3333em"></mspace><mn>3</mn><mo stretchy="false">)</mo></mrow></semantics></math></span><p>and</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>c</mi><mi>d</mi><mo>≡</mo><mn>0</mn><mspace></mspace><mspace width="1em"></mspace><mo stretchy="false">(</mo><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">d</mi></mrow><mspace width="0.3333em"></mspace><mn>3</mn><mo stretchy="false">)</mo><mi mathvariant="normal">.</mi></mrow></semantics></math></span><p>The only residue pair satisfying both is</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo><mi mathvariant="normal">.</mi></mrow></semantics></math></span><p>Hence</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><msup><mrow><mo fence="true">(</mo><mfrac><mn>1</mn><mn>3</mn></mfrac><mo fence="true">)</mo></mrow><mn>2</mn></msup><mo>=</mo><mfrac><mn>1</mn><mn>9</mn></mfrac><mi mathvariant="normal">.</mi></mrow></semantics></math></span><hr><h3>Independence</h3><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>1</mn><mn>3</mn></mfrac><mo>⋅</mo><mfrac><mn>5</mn><mn>9</mn></mfrac><mo>=</mo><mfrac><mn>5</mn><mn>27</mn></mfrac><mi mathvariant="normal">.</mi></mrow></semantics></math></span><p>But</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>1</mn><mn>9</mn></mfrac><mi mathvariant="normal">.</mi></mrow></semantics></math></span><p>Since</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mfrac><mn>1</mn><mn>9</mn></mfrac><mo mathvariant="normal">≠</mo><mfrac><mn>5</mn><mn>27</mn></mfrac><mo separator="true">,</mo></mrow></semantics></math></span><p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>S</mi></mrow></semantics></math></span><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi></mrow></semantics></math></span><span class="Apple-converted-space"> </span>are<span class="Apple-converted-space"> </span><strong>not independent</strong>.</p><hr><h1>Side-by-side Comparison</h1>
Quantity | Your Answer | Official
-- | -- | --
P(S) | 1/3 | 1/3
P(P) | 5/9 | 5/9
P(S∩P) | 1/9 | 1/9
Final conclusion | Not independent | Not independent
Method | Counting outcomes | Direct probability/complement

<p>Honestly, if this is exactly what you submitted, the mathematical results match the official solution perfectly. The only difference is<span class="Apple-converted-space"> </span><strong>counting<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi>n</mi><mn>2</mn></msup></mrow></semantics></math></span><span class="Apple-converted-space"> </span>outcomes</strong><span class="Apple-converted-space"> </span>versus<span class="Apple-converted-space"> </span><strong>using probabilities and complements directly</strong>. That's why the deductions for "Incorrect Pr[B]" and "Incorrect Pr[A∩B]" look surprising to me. A regrade request seems quite reasonable.</p></div>


----
<head></head><div style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; font-family: &quot;Segoe UI&quot;; font-size: 14px; line-height: 20px;"><p>當然。我將兩份答案濃縮成最核心嘅部分方便逐行比較。</p><hr><h1>你原本答案</h1><p>定義：</p><ul><li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>S</mi></mrow></semantics></math></span>: Sum Bonus，<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mo>+</mo><mi>d</mi></mrow></semantics></math></span><span class="Apple-converted-space"> </span>可被 3 整除</li><li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi></mrow></semantics></math></span>: Product Bonus，<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mi>d</mi></mrow></semantics></math></span><span class="Apple-converted-space"> </span>可被 3 整除</li></ul><p>樣本空間：</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">Ω</mi><mo>=</mo><mo stretchy="false">{</mo><mn>1</mn><mo separator="true">,</mo><mo>…</mo><mo separator="true">,</mo><mn>3</mn><mi>n</mi><mo stretchy="false">}</mo><mo>×</mo><mo stretchy="false">{</mo><mn>1</mn><mo separator="true">,</mo><mo>…</mo><mo separator="true">,</mo><mn>3</mn><mi>n</mi><mo stretchy="false">}</mo></mrow></semantics></math></span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi mathvariant="normal">Ω</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>9</mn><msup><mi>n</mi><mn>2</mn></msup></mrow></semantics></math></span><hr><h2>Step 1: 求<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo></mrow></semantics></math></span></h2><p>餘數組合可以係：</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>2</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow></semantics></math></span><p>每種有</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msup><mi>n</mi><mn>2</mn></msup></mrow></semantics></math></span><p>個 outcome。</p><p>所以</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>S</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>3</mn><msup><mi>n</mi><mn>2</mn></msup></mrow></semantics></math></span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mrow><mn>3</mn><msup><mi>n</mi><mn>2</mn></msup></mrow><mrow><mn>9</mn><msup><mi>n</mi><mn>2</mn></msup></mrow></mfrac><mo>=</mo><mfrac><mn>1</mn><mn>3</mn></mfrac></mrow></semantics></math></span><hr><h2>Step 2: 求<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></semantics></math></span></h2><p>Product Bonus 要求：</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>3</mn><mo>∣</mo><mi>c</mi><mi>d</mi></mrow></semantics></math></span><p>即至少一個數係 3 的倍數。</p><p>餘數組合：</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>2</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow></semantics></math></span><p>共五種。</p><p>所以</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>P</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>5</mn><msup><mi>n</mi><mn>2</mn></msup></mrow></semantics></math></span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mrow><mn>5</mn><msup><mi>n</mi><mn>2</mn></msup></mrow><mrow><mn>9</mn><msup><mi>n</mi><mn>2</mn></msup></mrow></mfrac><mo>=</mo><mfrac><mn>5</mn><mn>9</mn></mfrac></mrow></semantics></math></span><hr><h2>Step 3: 求<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></semantics></math></span></h2><p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>S</mi></mrow></semantics></math></span><span class="Apple-converted-space"> </span>可能係：</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>2</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow></semantics></math></span><p>其中只有</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow></semantics></math></span><p>同時滿足 Product Bonus。</p><p>所以</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>S</mi><mo>∩</mo><mi>P</mi><mi mathvariant="normal">∣</mi><mo>=</mo><msup><mi>n</mi><mn>2</mn></msup></mrow></semantics></math></span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><msup><mi>n</mi><mn>2</mn></msup><mrow><mn>9</mn><msup><mi>n</mi><mn>2</mn></msup></mrow></mfrac><mo>=</mo><mfrac><mn>1</mn><mn>9</mn></mfrac></mrow></semantics></math></span><hr><h2>Step 4: 檢查 independence</h2><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>1</mn><mn>3</mn></mfrac><mo>⋅</mo><mfrac><mn>5</mn><mn>9</mn></mfrac><mo>=</mo><mfrac><mn>5</mn><mn>27</mn></mfrac></mrow></semantics></math></span><p>但</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>1</mn><mn>9</mn></mfrac><mo>=</mo><mfrac><mn>3</mn><mn>27</mn></mfrac></mrow></semantics></math></span><p>因此</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo><mo mathvariant="normal">≠</mo><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></semantics></math></span><p>所以：</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>S</mi><mo separator="true">,</mo><mi>P</mi></mrow></semantics></math></span><p><strong>not independent</strong>。</p><hr><h1>官方推薦答案（核心內容）</h1><p>官方答案其實用咗另一條路。</p><hr><h2>Step 1: 求<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo></mrow></semantics></math></span></h2><p>利用 modulo 3。</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>2</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow></semantics></math></span><p>三種情況。</p><p>所以</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mn>3</mn><msup><mrow><mo fence="true">(</mo><mfrac><mn>1</mn><mn>3</mn></mfrac><mo fence="true">)</mo></mrow><mn>2</mn></msup><mo>=</mo><mfrac><mn>1</mn><mn>3</mn></mfrac></mrow></semantics></math></span><hr><h2>Step 2: 求<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></semantics></math></span></h2><p>官方用補事件：</p><p>Product Bonus 不發生</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msup><mi>P</mi><mi>c</mi></msup></mrow></semantics></math></span><p>代表：</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>c</mi><mo separator="true">,</mo><mi>d</mi></mrow></semantics></math></span><p>都唔係 3 的倍數。</p><p>每個人有</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mfrac><mn>2</mn><mn>3</mn></mfrac></mrow></semantics></math></span><p>機率抽到非倍數。</p><p>因此</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><msup><mi>P</mi><mi>c</mi></msup><mo stretchy="false">)</mo><mo>=</mo><msup><mrow><mo fence="true">(</mo><mfrac><mn>2</mn><mn>3</mn></mfrac><mo fence="true">)</mo></mrow><mn>2</mn></msup><mo>=</mo><mfrac><mn>4</mn><mn>9</mn></mfrac></mrow></semantics></math></span><p>所以</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mn>1</mn><mo>−</mo><mfrac><mn>4</mn><mn>9</mn></mfrac><mo>=</mo><mfrac><mn>5</mn><mn>9</mn></mfrac></mrow></semantics></math></span><hr><h2>Step 3: 求<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></semantics></math></span></h2><p>同時滿足：</p><ul><li>sum divisible by 3</li><li>product divisible by 3</li></ul><p>唯一可能：</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow></semantics></math></span><p>因此</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><msup><mrow><mo fence="true">(</mo><mfrac><mn>1</mn><mn>3</mn></mfrac><mo fence="true">)</mo></mrow><mn>2</mn></msup><mo>=</mo><mfrac><mn>1</mn><mn>9</mn></mfrac></mrow></semantics></math></span><hr><h2>Step 4: 檢查 independence</h2><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>1</mn><mn>3</mn></mfrac><mo>⋅</mo><mfrac><mn>5</mn><mn>9</mn></mfrac><mo>=</mo><mfrac><mn>5</mn><mn>27</mn></mfrac></mrow></semantics></math></span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>1</mn><mn>9</mn></mfrac></mrow></semantics></math></span><p>唔相等。</p><p>因此：</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>S</mi><mo separator="true">,</mo><mi>P</mi></mrow></semantics></math></span><p><strong>not independent</strong>。</p><hr><h1>我見到嘅分別</h1><p>真正分別只係：</p>
你 | 官方
-- | --
用 counting | 用 probability
數 n2 個 outcome | 用 1/3,2/3 計機率
P(P) 用 5 個 residue pairs | P(P) 用 complement
最終答案同結果完全一樣 | 最終答案同結果完全一樣

<p>所以我之前先會話：</p><blockquote><p>如果你貼出嚟嘅答案就係你交嗰份答案，咁我真係睇唔到點解會因為<span class="Apple-converted-space"> </span><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></semantics></math></span>、<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></semantics></math></span>、或者 independence test 而扣足 6 分。</p></blockquote><p>從數學上睇，你計出：</p><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>1</mn><mn>3</mn></mfrac><mo separator="true">,</mo><mspace width="1em"></mspace><mi>P</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>5</mn><mn>9</mn></mfrac><mo separator="true">,</mo><mspace width="1em"></mspace><mi>P</mi><mo stretchy="false">(</mo><mi>S</mi><mo>∩</mo><mi>P</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>1</mn><mn>9</mn></mfrac></mrow></semantics></math></span><p>全部同官方答案一致。</p><p>我反而好想睇吓 TA 寫咗乜 feedback note，因為單靠 rubric，我覺得有可能係揀錯 rubric item，多過真係你做錯。</p></div>