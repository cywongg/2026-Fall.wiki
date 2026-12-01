<html contenteditable="false"><head><meta content="text/html; charset=us-ascii" http-equiv="Content-Type"><style>
a {
    text-decoration: none;
    color: #464feb;
}
tr th, tr td {
    border: 1px solid #e6e6e6;
}
tr th {
    background-color: #f5f5f5;
}
</style></head><body><div style="font-family:'Segoe UI';font-size:14px;font-style:normal;font-weight:400;line-height:20px"><p>你不需要把 Module 10 當成一大堆互不相關的題目逐題背。其實這些題目主要可以整理成 <strong>7 個概念組別</strong>，其中最重要的是：</p>
<ol>
<li><strong>Handshaking Lemma（握手定理）與 degree counting</strong></li>
<li><strong>Regular graph</strong></li>
<li><strong>Connected components 與最少 edges</strong></li>
<li><strong>固定 connected components 數目時的最多 edges</strong></li>
<li><strong>刪除 edges 但保持 connected</strong></li>
<li><strong>計算 edges、證明 connected、建構 cycle</strong></li>
<li><strong>Graph isomorphism</strong></li>
</ol>
<p>我對教授要求的理解是：</p>
<ul>
<li>溫習 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/MCIT_5920__Fall_2026_HW10_QUES.pdf?EntityRepresentationId=c5deb9ad-0c41-411f-8e44-6ae1ff306b2a">MCIT_5920__Fall_2026_HW10_QUES.pdf</a> 的 <strong>Solved Problems C 和 D</strong></li>
<li>溫習 Homework 10 的 <strong>全部五題</strong></li>
<li>溫習 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/5920_Mod10-6.pdf?EntityRepresentationId=25055e2f-a867-40f3-b179-c5bee6bf56df">5920_Mod10-6.pdf</a> 中的 solved problems，但不包括<strong>“Another One about Regular Graphs”</strong></li>
<li>用 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/module10_updated_Su26.pptx%20%282%29.pdf?EntityRepresentationId=95843397-1eae-4d42-b8e5-df1b152a9508">module10_updated_Su26.pptx (2).pdf</a> 溫習 Module 10 的整體概念和 recitation questions <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/5920_Mod10-6.pdf">[5920_Mod10-6.pdf | PDF]</a>, <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/MCIT_5920__Fall_2026_HW10_QUES.pdf">[MCIT_5920_...0_QUES.pdf | PDF]</a>, <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/module10_updated_Su26.pptx%20(2).pdf">[module10_u...tx (2).pdf | PDF]</a></li>
</ul>
<hr>
<h1>第一組：Degree counting 與 Handshaking Lemma</h1>
<h2>1. 最核心的概念</h2>
<p>每一條 edge 都有兩個端點。</p>
<p>所以當我們把所有 vertex 的 degree 加起來時，每條 edge 都會被計算兩次：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><munder><mo>∑</mo><mrow><mi>v</mi><mo>∈</mo><mi>V</mi></mrow></munder><mi>deg</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi>v</mi><mo stretchy="false">)</mo><mo>=</mo><mn>2</mn><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow></mstyle></mstyle></mstyle></menclose></mrow><annotation encoding="application/x-tex">\boxed{\sum_{v\in V}\deg(v)=2|E|}</annotation></semantics></math></span>
<p>你可以很直觀地想：</p>
<blockquote>
<p>每條 edge 會向左右兩端的 vertex 各貢獻 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span> degree，所以總共貢獻 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn></mrow><annotation encoding="application/x-tex">2</annotation></semantics></math></span>。</p>
</blockquote>
<p>因此：</p>
<ul>
<li>已知所有 vertex 的 degrees，可以求 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">|E|</annotation></semantics></math></span></li>
<li>已知 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">|E|</annotation></semantics></math></span>，就知道總 degree 是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">2|E|</annotation></semantics></math></span></li>
<li>所有 degrees 的總和一定是偶數</li>
<li>如果 graph 是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>r</mi></mrow><annotation encoding="application/x-tex">r</annotation></semantics></math></span>-regular，就有：</li>
</ul>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><mi>r</mi><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>2</mn><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow></mstyle></mstyle></mstyle></menclose></mrow><annotation encoding="application/x-tex">\boxed{r|V|=2|E|}</annotation></semantics></math></span>
<p>Recitation Question 1 中，所有 degrees 加起來是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>38</mn></mrow><annotation encoding="application/x-tex">38</annotation></semantics></math></span>，而 graph 有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>19</mn></mrow><annotation encoding="application/x-tex">19</annotation></semantics></math></span> 條 edges，所以：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>38</mn><mo>=</mo><mn>2</mn><mo stretchy="false">(</mo><mn>19</mn><mo stretchy="false">)</mo><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">38=2(19).</annotation></semantics></math></span>
<p>這就是直接驗證 Handshaking Lemma。 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/module10_updated_Su26.pptx%20(2).pdf">[module10_u...tx (2).pdf | PDF]</a></p>
<hr>
<h2>2. 這一組應該做哪些題目？</h2>
<h3>Solved Problem A：足球</h3>
<p>題目說每個 vertex 的 degree 都是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>3</mn></mrow><annotation encoding="application/x-tex">3</annotation></semantics></math></span>。</p>
<p>解答先計算總 degree：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>5</mn><mo>⋅</mo><mn>12</mn><mo>⋅</mo><mn>3</mn><mo>=</mo><mn>180.</mn></mrow><annotation encoding="application/x-tex">5\cdot12\cdot3=180.</annotation></semantics></math></span>
<p>然後使用 Handshaking Lemma：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>2</mn><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>180</mn><mo separator="true">,</mo></mrow><annotation encoding="application/x-tex">2|E|=180,</annotation></semantics></math></span>
<p>所以：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>90.</mn></mrow><annotation encoding="application/x-tex">|E|=90.</annotation></semantics></math></span>
<p>這是最直接的 Handshaking Lemma 題目。 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/MCIT_5920__Fall_2026_HW10_QUES.pdf">[MCIT_5920_...0_QUES.pdf | PDF]</a></p>
<hr>
<h3>Solved Problem D：有 degree <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>4</mn></mrow><annotation encoding="application/x-tex">4</annotation></semantics></math></span> 和 degree <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn></mrow><annotation encoding="application/x-tex">2</annotation></semantics></math></span> 的 vertex</h3>
<p>題目有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>5</mn></mrow><annotation encoding="application/x-tex">5</annotation></semantics></math></span> 個 vertices，其中：</p>
<ul>
<li>一個 vertex 的 degree 是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>4</mn></mrow><annotation encoding="application/x-tex">4</annotation></semantics></math></span></li>
<li>一個 vertex 的 degree 是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn></mrow><annotation encoding="application/x-tex">2</annotation></semantics></math></span></li>
<li>剩下三個 vertices 都與 degree-<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>4</mn></mrow><annotation encoding="application/x-tex">4</annotation></semantics></math></span> 的 vertex 相連，因此它們的 degree 至少是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span></li>
</ul>
<p>所以：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mtable rowspacing="0.25em" columnalign="right left" columnspacing="0em"><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mn>2</mn><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>=</mo><munder><mo>∑</mo><mrow><mi>v</mi><mo>∈</mo><mi>V</mi></mrow></munder><mi>deg</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi>v</mi><mo stretchy="false">)</mo></mrow></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow></mrow></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>≥</mo><mn>4</mn><mo>+</mo><mn>2</mn><mo>+</mo><mn>1</mn><mo>+</mo><mn>1</mn><mo>+</mo><mn>1</mn></mrow></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow></mrow></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>=</mo><mn>9.</mn></mrow></mstyle></mtd></mtr></mtable><annotation encoding="application/x-tex">\begin{aligned}
2|E|
&amp;=\sum_{v\in V}\deg(v)\\
&amp;\geq 4+2+1+1+1\\
&amp;=9.
\end{aligned}</annotation></semantics></math></span>
<p>因此：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>≥</mo><mfrac><mn>9</mn><mn>2</mn></mfrac><mo>=</mo><mn>4.5.</mn></mrow><annotation encoding="application/x-tex">|E|\geq \frac92=4.5.</annotation></semantics></math></span>
<p>但 edges 的數量必須是整數，所以：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>≥</mo><mn>5</mn></mrow></mstyle></mstyle></mstyle></menclose><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">\boxed{|E|\geq5}.</annotation></semantics></math></span>
<p>這題最重要的技巧是：</p>
<blockquote>
<p>如果我們不知道所有 vertex 的確切 degree，就先使用它們可能的最小 degree，從而求出一個 lower bound。</p>
</blockquote>
<p>例如題目沒有告訴我們最後三個 vertices 的確切 degree，但我們知道它們每一個都至少是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span>。 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/MCIT_5920__Fall_2026_HW10_QUES.pdf">[MCIT_5920_...0_QUES.pdf | PDF]</a></p>
<hr>
<h3>Homework Question 1：每個 vertex 的 degree 是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span> 或 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>3</mn></mrow><annotation encoding="application/x-tex">3</annotation></semantics></math></span></h3>
<p>已知：</p>
<ul>
<li>graph 有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>10</mn></mrow><annotation encoding="application/x-tex">10</annotation></semantics></math></span> 條 edges</li>
<li>正好有兩個 degree-<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>3</mn></mrow><annotation encoding="application/x-tex">3</annotation></semantics></math></span> vertices</li>
<li>其他 vertices 全部都是 degree <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span></li>
</ul>
<p>首先：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><munder><mo>∑</mo><mrow><mi>v</mi><mo>∈</mo><mi>V</mi></mrow></munder><mi>deg</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi>v</mi><mo stretchy="false">)</mo><mo>=</mo><mn>2</mn><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>20.</mn></mrow><annotation encoding="application/x-tex">\sum_{v\in V}\deg(v)=2|E|=20.</annotation></semantics></math></span>
<p>兩個 degree-<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>3</mn></mrow><annotation encoding="application/x-tex">3</annotation></semantics></math></span> vertices 一共貢獻：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>3</mn><mo>+</mo><mn>3</mn><mo>=</mo><mn>6.</mn></mrow><annotation encoding="application/x-tex">3+3=6.</annotation></semantics></math></span>
<p>所以 degree-<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span> vertices 一共要貢獻：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>20</mn><mo>−</mo><mn>6</mn><mo>=</mo><mn>14.</mn></mrow><annotation encoding="application/x-tex">20-6=14.</annotation></semantics></math></span>
<p>因為每一個的 degree 都是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span>，所以共有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>14</mn></mrow><annotation encoding="application/x-tex">14</annotation></semantics></math></span> 個 degree-<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span> vertices。</p>
<p>因此總 vertex 數是：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>2</mn><mo>+</mo><mn>14</mn><mo>=</mo><mn>16.</mn></mrow><annotation encoding="application/x-tex">|V|=2+14=16.</annotation></semantics></math></span>
<p>然後使用 connected component inequality：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>C</mi><mi>C</mi><mi mathvariant="normal">∣</mi><mo>≥</mo><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>−</mo><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">|CC|\geq |V|-|E|.</annotation></semantics></math></span>
<p>代入：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>C</mi><mi>C</mi><mi mathvariant="normal">∣</mi><mo>≥</mo><mn>16</mn><mo>−</mo><mn>10</mn><mo>=</mo><mn>6.</mn></mrow><annotation encoding="application/x-tex">|CC|\geq16-10=6.</annotation></semantics></math></span>
<p>所以 graph 至少有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>6</mn></mrow><annotation encoding="application/x-tex">6</annotation></semantics></math></span> 個 connected components，不可能正好有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>5</mn></mrow><annotation encoding="application/x-tex">5</annotation></semantics></math></span> 個。 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/MCIT_5920__Fall_2026_HW10_QUES.pdf">[MCIT_5920_...0_QUES.pdf | PDF]</a></p>
<p>這題是非常典型的<strong>兩步題</strong>：</p>
<ol>
<li>Handshaking Lemma 求 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">|V|</annotation></semantics></math></span></li>
<li>Connected component inequality 求 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>C</mi><mi>C</mi><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">|CC|</annotation></semantics></math></span></li>
</ol>
<hr>
<h3>Homework Question 3：<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn><mi>k</mi></mrow><annotation encoding="application/x-tex">2k</annotation></semantics></math></span> 個 vertices，<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>k</mi></mrow><annotation encoding="application/x-tex">k</annotation></semantics></math></span> 條 edges</h3>
<p>已知：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>2</mn><mi>k</mi><mo separator="true">,</mo><mspace width="2em"></mspace><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mi>k</mi><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">|V|=2k,\qquad |E|=k.</annotation></semantics></math></span>
<p>由 Handshaking Lemma：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><munder><mo>∑</mo><mrow><mi>v</mi><mo>∈</mo><mi>V</mi></mrow></munder><mi>deg</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi>v</mi><mo stretchy="false">)</mo><mo>=</mo><mn>2</mn><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>2</mn><mi>k</mi><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">\sum_{v\in V}\deg(v)=2|E|=2k.</annotation></semantics></math></span>
<p>題目又說沒有 isolated vertex，所以每一個 vertex 的 degree 至少是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span>。</p>
<p>現在有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn><mi>k</mi></mrow><annotation encoding="application/x-tex">2k</annotation></semantics></math></span> 個 vertices。如果每一個 vertex 都只拿到最低要求的 degree <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span>，總 degree 已經是：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><munder><munder><mrow><mn>1</mn><mo>+</mo><mn>1</mn><mo>+</mo><mo>⋯</mo><mo>+</mo><mn>1</mn></mrow><mo stretchy="true">⏟</mo></munder><mrow><mn>2</mn><mi>k</mi><mtext>&nbsp;個</mtext></mrow></munder><mo>=</mo><mn>2</mn><mi>k</mi><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">\underbrace{1+1+\cdots+1}_{2k\text{ 個}}=2k.</annotation></semantics></math></span>
<p>但實際總 degree 也正好是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn><mi>k</mi></mrow><annotation encoding="application/x-tex">2k</annotation></semantics></math></span>。</p>
<p>所以沒有多餘的 degree 可以分給任何 vertex。每一個 vertex 都必須正好有：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>deg</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi>v</mi><mo stretchy="false">)</mo><mo>=</mo><mn>1.</mn></mrow><annotation encoding="application/x-tex">\deg(v)=1.</annotation></semantics></math></span>
<p>因此不可能有 degree 大於或等於 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn></mrow><annotation encoding="application/x-tex">2</annotation></semantics></math></span> 的 vertex。 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/MCIT_5920__Fall_2026_HW10_QUES.pdf">[MCIT_5920_...0_QUES.pdf | PDF]</a></p>
<p>這題要記住一個很有用的邏輯：</p>
<blockquote>
<p>如果所有變數的 minimum 加起來，已經等於實際總數，那麼每一個變數都必須等於自己的 minimum。</p>
</blockquote>
<hr>
<h2>3. 這一組應做的練習</h2>
<h3>練習 1</h3>
<p>一個 graph 的 degree sequence 是：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>4</mn><mo separator="true">,</mo><mn>4</mn><mo separator="true">,</mo><mn>3</mn><mo separator="true">,</mo><mn>3</mn><mo separator="true">,</mo><mn>2</mn><mo separator="true">,</mo><mn>2.</mn></mrow><annotation encoding="application/x-tex">4,4,3,3,2,2.</annotation></semantics></math></span>
<p>求 edges 數目。</p>
<p>提示：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mfrac><mrow><mn>4</mn><mo>+</mo><mn>4</mn><mo>+</mo><mn>3</mn><mo>+</mo><mn>3</mn><mo>+</mo><mn>2</mn><mo>+</mo><mn>2</mn></mrow><mn>2</mn></mfrac><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">|E|=\frac{4+4+3+3+2+2}{2}.</annotation></semantics></math></span>
<hr>
<h3>練習 2</h3>
<p>一個 graph 有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>20</mn></mrow><annotation encoding="application/x-tex">20</annotation></semantics></math></span> 條 edges。五個 vertices 的 degree 是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>4</mn></mrow><annotation encoding="application/x-tex">4</annotation></semantics></math></span>，其餘所有 vertices 的 degree 都是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span>。</p>
<p>找出 degree-<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span> vertices 的數目。</p>
<hr>
<h3>練習 3</h3>
<p>一個 graph 有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow><annotation encoding="application/x-tex">n</annotation></semantics></math></span> 個 vertices、沒有 isolated vertices，而且正好有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mi mathvariant="normal">/</mi><mn>2</mn></mrow><annotation encoding="application/x-tex">n/2</annotation></semantics></math></span> 條 edges。</p>
<p>證明每一個 vertex 的 degree 都是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span>。</p>
<p>這題和 Homework Question 3 是同一個核心概念。</p>
<hr>
<h1>第二組：Regular graphs</h1>
<h2>1. 最核心的公式</h2>
<p>如果 graph 是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>r</mi></mrow><annotation encoding="application/x-tex">r</annotation></semantics></math></span>-regular，就代表每一個 vertex 的 degree 都是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>r</mi></mrow><annotation encoding="application/x-tex">r</annotation></semantics></math></span>。</p>
<p>如果有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">|V|</annotation></semantics></math></span> 個 vertices，總 degree 就是：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>r</mi><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">r|V|.</annotation></semantics></math></span>
<p>再使用 Handshaking Lemma：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><mi>r</mi><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>2</mn><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow></mstyle></mstyle></mstyle></menclose><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">\boxed{r|V|=2|E|}.</annotation></semantics></math></span>
<p>Module 10 的 regular graph 問題，幾乎全部都是從這條公式開始。 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/5920_Mod10-6.pdf">[5920_Mod10-6.pdf | PDF]</a></p>
<hr>
<h2>2. Regular Graphs I：connected <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span>-regular graph</h2>
<p>在 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span>-regular graph 中，每個 vertex 都只有一個 neighbor。</p>
<p>因此 vertices 只能兩兩配對：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo>∙</mo><mo>−</mo><mo>∙</mo></mrow><annotation encoding="application/x-tex">\bullet-\bullet</annotation></semantics></math></span>
<p>當兩個 vertices 已經相連，它們各自的 degree 已經是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span>，不能再連接第三個 vertex。</p>
<p>所以，每一個 connected component 只能有兩個 vertices。</p>
<p>因此：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><mtext>不存在有至少三個&nbsp;vertices&nbsp;的&nbsp;connected&nbsp;</mtext><mstyle scriptlevel="0" displaystyle="false"><mn>1</mn></mstyle><mtext>-regular&nbsp;graph。</mtext></mrow></mstyle></mstyle></mstyle></menclose></mrow><annotation encoding="application/x-tex">\boxed{\text{不存在有至少三個 vertices 的 connected \(1\)-regular graph。}}</annotation></semantics></math></span>
<p>這題不要急著用公式。最直觀的重點是：</p>
<blockquote>
<p>Degree <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span> 表示每個 vertex 只能有一個 partner。兩個 vertices 配對後，就不能再接其他 vertex。 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/5920_Mod10-6.pdf">[5920_Mod10-6.pdf | PDF]</a></p>
</blockquote>
<hr>
<h2>3. Regular Graphs II：<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn></mrow><annotation encoding="application/x-tex">2</annotation></semantics></math></span>-regular graph</h2>
<p>如果 graph 是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn></mrow><annotation encoding="application/x-tex">2</annotation></semantics></math></span>-regular：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>2</mn><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>2</mn><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">2|V|=2|E|.</annotation></semantics></math></span>
<p>兩邊除以 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn></mrow><annotation encoding="application/x-tex">2</annotation></semantics></math></span>：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow></mstyle></mstyle></mstyle></menclose><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">\boxed{|V|=|E|}.</annotation></semantics></math></span>
<p>直觀上，finite <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn></mrow><annotation encoding="application/x-tex">2</annotation></semantics></math></span>-regular graph 是由一個或多個 cycles 組成。</p>
<p>每一個 cycle 都是：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mtext>vertices&nbsp;數</mtext><mo>=</mo><mtext>edges&nbsp;數</mtext><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">\text{vertices 數}=\text{edges 數}.</annotation></semantics></math></span>
<p>所以整個 graph 也有：</p>
<span class="katex-error" title="ParseError: KaTeX parse error: Can't use function '\]' in math mode at position 10: |V|=|E|.
\̲]̲【1-4c9f1e】

---…" style="color:#cc0000">|V|=|E|.
\]【1-4c9f1e】

---

## 4. Regular Graphs III：如果 \(|V|=|E|\)，是否一定 \(2\)-regular？

答案是：**不一定。**

筆記的反例是：

- 一個正方形加一條 diagonal
- 再加一個 isolated vertex

這個 graph 有：

\[
|V|=5,\qquad |E|=5,</span>
<p>但 vertices 的 degrees 並不全部是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn></mrow><annotation encoding="application/x-tex">2</annotation></semantics></math></span>，其中包括 degree <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>0</mn></mrow><annotation encoding="application/x-tex">0</annotation></semantics></math></span>、<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn></mrow><annotation encoding="application/x-tex">2</annotation></semantics></math></span> 和 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>3</mn></mrow><annotation encoding="application/x-tex">3</annotation></semantics></math></span>。 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/5920_Mod10-6.pdf">[5920_Mod10-6.pdf | PDF]</a></p>
<p>所以：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mrow><mstyle scriptlevel="0" displaystyle="false"><mn>2</mn></mstyle><mtext>-regular</mtext></mrow><mo>⟹</mo><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo separator="true">,</mo></mrow><annotation encoding="application/x-tex">\text{\(2\)-regular}\Longrightarrow |V|=|E|,</annotation></semantics></math></span>
<p>但：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mstyle mathcolor="#cc0000"><mtext>\centernot</mtext></mstyle><mo>⟹</mo><mrow><mstyle scriptlevel="0" displaystyle="false"><mn>2</mn></mstyle><mtext>-regular</mtext></mrow><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">|V|=|E|\centernot\Longrightarrow \text{\(2\)-regular}.</annotation></semantics></math></span>
<p>也就是：</p>
<blockquote>
<p>「如果 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>A</mi></mrow><annotation encoding="application/x-tex">A</annotation></semantics></math></span>，那麼 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>B</mi></mrow><annotation encoding="application/x-tex">B</annotation></semantics></math></span>」成立，不代表「如果 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>B</mi></mrow><annotation encoding="application/x-tex">B</annotation></semantics></math></span>，那麼 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>A</mi></mrow><annotation encoding="application/x-tex">A</annotation></semantics></math></span>」也成立。</p>
</blockquote>
<hr>
<h2>5. Regular Graphs IV：如果 graph 已知是 regular 呢？</h2>
<p>如果我們已經知道 graph 是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>r</mi></mrow><annotation encoding="application/x-tex">r</annotation></semantics></math></span>-regular，而且：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo separator="true">,</mo></mrow><annotation encoding="application/x-tex">|V|=|E|,</annotation></semantics></math></span>
<p>那麼：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>r</mi><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>2</mn><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">r|V|=2|E|.</annotation></semantics></math></span>
<p>代入 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">|E|=|V|</annotation></semantics></math></span>：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>r</mi><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>2</mn><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">r|V|=2|V|.</annotation></semantics></math></span>
<p>除以 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">|V|</annotation></semantics></math></span>：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>r</mi><mo>=</mo><mn>2.</mn></mrow><annotation encoding="application/x-tex">r=2.</annotation></semantics></math></span>
<p>所以：</p>
<span class="katex-error" title="ParseError: KaTeX parse error: Can't use function '\]' in math mode at position 70: …2\)-regular。}}
\̲]̲【1-4c9f1e】

這裡最…" style="color:#cc0000">\boxed{\text{如果一個 regular graph 滿足 \(|V|=|E|\)，它一定是 \(2\)-regular。}}
\]【1-4c9f1e】

這裡最重要的是：題目額外提供了 **regular** 這個條件。

---

## 6. Homework Question 4：不存在有 \(42\) 條 edges 的 \(9\)-regular graph

假設這個 graph 存在。

因為它是 \(9\)-regular：

\[
9|V|=2|E|.</span>
<p>又知道：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>42.</mn></mrow><annotation encoding="application/x-tex">|E|=42.</annotation></semantics></math></span>
<p>所以：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>9</mn><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>84.</mn></mrow><annotation encoding="application/x-tex">9|V|=84.</annotation></semantics></math></span>
<p>因此：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mfrac><mn>84</mn><mn>9</mn></mfrac><mo>=</mo><mfrac><mn>28</mn><mn>3</mn></mfrac><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">|V|=\frac{84}{9}=\frac{28}{3}.</annotation></semantics></math></span>
<p>但 vertex 數目不可能是分數。</p>
<p>因此假設矛盾，所以：</p>
<span class="katex-error" title="ParseError: KaTeX parse error: Can't use function '\]' in math mode at position 59: …gular graph。}}
\̲]̲【2-bc5aa6】

Rec…" style="color:#cc0000">\boxed{\text{不存在有 \(42\) 條 edges 的 \(9\)-regular graph。}}
\]【2-bc5aa6】

Recitation Question 5 中的 \(7\)-coalition 和 \(39\) 條 bridges，也是完全相同的解題模式。【3-fa5a84】

---

## 7. Regular graph 的標準解題步驟

每次看到「\(r\)-regular」，立刻寫：

\[
r|V|=2|E|.</span>
<p>然後：</p>
<ol>
<li>代入已知數值</li>
<li>求未知數</li>
<li>檢查結果是否為非負整數</li>
<li>如果是 simple graph，再檢查：</li>
</ol>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>r</mi><mo>≤</mo><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>−</mo><mn>1.</mn></mrow><annotation encoding="application/x-tex">r\leq |V|-1.</annotation></semantics></math></span>
<p>因為一個 vertex 最多只可以連到其餘 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>−</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">|V|-1</annotation></semantics></math></span> 個 vertices。</p>
<hr>
<h2>8. 這一組應做的練習</h2>
<ol>
<li>是否可能有一個 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>6</mn></mrow><annotation encoding="application/x-tex">6</annotation></semantics></math></span>-regular graph，正好有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>21</mn></mrow><annotation encoding="application/x-tex">21</annotation></semantics></math></span> 條 edges？</li>
<li>是否可能有一個 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>5</mn></mrow><annotation encoding="application/x-tex">5</annotation></semantics></math></span>-regular graph，正好有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>30</mn></mrow><annotation encoding="application/x-tex">30</annotation></semantics></math></span> 條 edges？</li>
<li>證明一個有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>15</mn></mrow><annotation encoding="application/x-tex">15</annotation></semantics></math></span> 個 vertices 的 regular graph 不可能有 odd degree。</li>
<li>一個 regular graph 有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>18</mn></mrow><annotation encoding="application/x-tex">18</annotation></semantics></math></span> 個 vertices 和 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>27</mn></mrow><annotation encoding="application/x-tex">27</annotation></semantics></math></span> 條 edges。求它的 degree。</li>
<li>給出一個反例，證明 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">|V|=|E|</annotation></semantics></math></span> 不代表 graph 一定是 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn></mrow><annotation encoding="application/x-tex">2</annotation></semantics></math></span>-regular。</li>
</ol>
<p>按照你所說的教授要求，可以跳過<strong>“Another One about Regular Graphs”</strong> 的 prism construction；不過你仍然必須熟悉：</p>
<span class="katex-error" title="ParseError: KaTeX parse error: Can't use function '\]' in math mode at position 12: r|V|=2|E|.
\̲]̲【1-4c9f1e】

---…" style="color:#cc0000">r|V|=2|E|.
\]【1-4c9f1e】

---

# 第三組：Connected components 與最少 edges

## 1. 最核心的 inequality

如果一個 graph 有：

- \(n=|V|\) 個 vertices
- \(c=|CC|\) 個 connected components

那麼：

\[
\boxed{|E|\geq |V|-|CC|=n-c}.</span>
<p>等價地：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><mi mathvariant="normal">∣</mi><mi>C</mi><mi>C</mi><mi mathvariant="normal">∣</mi><mo>≥</mo><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>−</mo><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow></mstyle></mstyle></mstyle></menclose><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">\boxed{|CC|\geq |V|-|E|}.</annotation></semantics></math></span>
<hr>
<h2>2. 為甚麼？</h2>
<p>想像一開始有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow><annotation encoding="application/x-tex">n</annotation></semantics></math></span> 個 isolated vertices：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mo>∙</mo><mspace width="2em"></mspace><mo>∙</mo><mspace width="2em"></mspace><mo>∙</mo><mspace width="2em"></mspace><mo>⋯</mo></mrow><annotation encoding="application/x-tex">\bullet\qquad\bullet\qquad\bullet\qquad\cdots</annotation></semantics></math></span>
<p>這時有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow><annotation encoding="application/x-tex">n</annotation></semantics></math></span> 個 connected components。</p>
<p>每加一條連接兩個不同 components 的 edge，最多只可以令 component 數目減少 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span>。</p>
<p>所以要由 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow><annotation encoding="application/x-tex">n</annotation></semantics></math></span> 個 components 變成 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi></mrow><annotation encoding="application/x-tex">c</annotation></semantics></math></span> 個 components，至少需要：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>n</mi><mo>−</mo><mi>c</mi></mrow><annotation encoding="application/x-tex">n-c</annotation></semantics></math></span>
<p>條 edges。</p>
<p>因此：</p>
<span class="katex-error" title="ParseError: KaTeX parse error: Can't use function '\]' in math mode at position 14: |E|\geq n-c.
\̲]̲【3-fa5a84】

---…" style="color:#cc0000">|E|\geq n-c.
\]【3-fa5a84】

---

## 3. Recitation Question 4：七個 vertices、三個 components

使用：

\[
|E|\geq |V|-|CC|.</span>
<p>代入：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>≥</mo><mn>7</mn><mo>−</mo><mn>3</mn><mo>=</mo><mn>4.</mn></mrow><annotation encoding="application/x-tex">|E|\geq7-3=4.</annotation></semantics></math></span>
<p>而且確實可以用 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>4</mn></mrow><annotation encoding="application/x-tex">4</annotation></semantics></math></span> 條 edges 建造出有三個 connected components 的 graph，所以最少是：</p>
<span class="katex-error" title="ParseError: KaTeX parse error: Can't use function '\]' in math mode at position 12: \boxed{4}.
\̲]̲【3-fa5a84】

---…" style="color:#cc0000">\boxed{4}.
\]【3-fa5a84】

---

## 4. Homework Question 1 再次出現這個概念

我們先用 Handshaking Lemma 得到：

\[
|V|=16.</span>
<p>由於：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>10</mn><mo separator="true">,</mo></mrow><annotation encoding="application/x-tex">|E|=10,</annotation></semantics></math></span>
<p>所以：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>C</mi><mi>C</mi><mi mathvariant="normal">∣</mi><mo>≥</mo><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>−</mo><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>16</mn><mo>−</mo><mn>10</mn><mo>=</mo><mn>6.</mn></mrow><annotation encoding="application/x-tex">|CC|\geq |V|-|E|=16-10=6.</annotation></semantics></math></span>
<p>因此不可能只有五個 connected components。 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/MCIT_5920__Fall_2026_HW10_QUES.pdf">[MCIT_5920_...0_QUES.pdf | PDF]</a></p>
<hr>
<h2>5. CCs that Contain Edges</h2>
<p>筆記把 connected components 分成兩類：</p>
<ul>
<li>只有一個 vertex 的 component</li>
<li>至少有兩個 vertices 的 component</li>
</ul>
<p>只有一個 vertex 的 component，就是 isolated vertex。</p>
<p>因此：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mtext>單一&nbsp;vertex&nbsp;的&nbsp;components&nbsp;數目</mtext><mo>=</mo><mrow><mtext>degree-</mtext><mstyle scriptlevel="0" displaystyle="false"><mn>0</mn></mstyle><mtext>&nbsp;vertices&nbsp;數目</mtext></mrow><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">\text{單一 vertex 的 components 數目}
=
\text{degree-\(0\) vertices 數目}.</annotation></semantics></math></span>
<p>筆記再把這個事實與：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>C</mi><mi>C</mi><mi mathvariant="normal">∣</mi><mo>≥</mo><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>−</mo><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">|CC|\geq |V|-|E|</annotation></semantics></math></span>
<p>結合，推導與 degree 至少為 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn></mrow><annotation encoding="application/x-tex">2</annotation></semantics></math></span> 的 vertices 有關的 inequality。 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/5920_Mod10-6.pdf">[5920_Mod10-6.pdf | PDF]</a></p>
<p>考試溫習時，最重要是理解這兩件事：</p>
<ol>
<li>Singleton component 就是 isolated vertex</li>
<li>任何有至少兩個 vertices 的 connected component，一定至少有一條 edge</li>
</ol>
<hr>
<h2>6. 這一組應做的練習</h2>
<ol>
<li>Graph 有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>12</mn></mrow><annotation encoding="application/x-tex">12</annotation></semantics></math></span> 個 vertices 和 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>4</mn></mrow><annotation encoding="application/x-tex">4</annotation></semantics></math></span> 個 connected components。最少可以有多少條 edges？</li>
</ol>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>12</mn><mo>−</mo><mn>4</mn><mo>=</mo><mn>8.</mn></mrow><annotation encoding="application/x-tex">12-4=8.</annotation></semantics></math></span>
<ol start="2">
<li>Graph 有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>20</mn></mrow><annotation encoding="application/x-tex">20</annotation></semantics></math></span> 個 vertices 和 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>13</mn></mrow><annotation encoding="application/x-tex">13</annotation></semantics></math></span> 條 edges。證明它至少有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>7</mn></mrow><annotation encoding="application/x-tex">7</annotation></semantics></math></span> 個 connected components。</li>
</ol>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>C</mi><mi>C</mi><mi mathvariant="normal">∣</mi><mo>≥</mo><mn>20</mn><mo>−</mo><mn>13</mn><mo>=</mo><mn>7.</mn></mrow><annotation encoding="application/x-tex">|CC|\geq20-13=7.</annotation></semantics></math></span>
<ol start="3">
<li>
<p>建構一個有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>9</mn></mrow><annotation encoding="application/x-tex">9</annotation></semantics></math></span> 個 vertices、<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>6</mn></mrow><annotation encoding="application/x-tex">6</annotation></semantics></math></span> 條 edges，而且正好有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>3</mn></mrow><annotation encoding="application/x-tex">3</annotation></semantics></math></span> 個 connected components 的 graph。</p>
</li>
<li>
<p>解釋為甚麼加入一條 edge，connected component 的數目只可能：</p>
<ul>
<li>保持不變，或</li>
<li>減少 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span></li>
</ul>
</li>
</ol>
<p>不可能一次減少 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn></mrow><annotation encoding="application/x-tex">2</annotation></semantics></math></span>。</p>
<hr>
<h1>第四組：固定 connected components 數目時的最多 edges</h1>
<p>這個概念和「最少 edges」不同。</p>
<h2>最少 edges</h2>
<p>每一個 component 只保留足夠令它 connected 的 edges。</p>
<h2>最多 edges</h2>
<p>把盡量多的 vertices 放入同一個 component，再把這個 component 變成 complete graph。</p>
<hr>
<h2>1. 最大值公式</h2>
<p>如果一個 simple graph 有：</p>
<ul>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow><annotation encoding="application/x-tex">n</annotation></semantics></math></span> 個 vertices</li>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi></mrow><annotation encoding="application/x-tex">c</annotation></semantics></math></span> 個 connected components</li>
</ul>
<p>要令 edges 最多，就應該：</p>
<ul>
<li>用 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mo>−</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">c-1</annotation></semantics></math></span> 個 isolated vertices</li>
<li>把剩下的</li>
</ul>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>n</mi><mo>−</mo><mo stretchy="false">(</mo><mi>c</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo>=</mo><mi>n</mi><mo>−</mo><mi>c</mi><mo>+</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">n-(c-1)=n-c+1</annotation></semantics></math></span>
<p>個 vertices 全部放進一個大 component</p>
<ul>
<li>把這個大 component 變成 complete graph</li>
</ul>
<p>因此：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><msub><mi mathvariant="normal">∣</mi><mi>max</mi><mo>⁡</mo></msub><mo>=</mo><mrow><mo fence="true">(</mo><mfrac linethickness="0px"><mrow><mi>n</mi><mo>−</mo><mi>c</mi><mo>+</mo><mn>1</mn></mrow><mn>2</mn></mfrac><mo fence="true">)</mo></mrow></mrow></mstyle></mstyle></mstyle></menclose><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">\boxed{|E|_{\max}=\binom{n-c+1}{2}}.</annotation></semantics></math></span>
<p>直觀上：</p>
<blockquote>
<p>把 vertices 集中在一個大的 complete component，比平均分散到幾個小 components 能產生更多 edges。</p>
</blockquote>
<hr>
<h2>2. Recitation Question 4：七個 vertices、三個 components</h2>
<p>要有三個 components，又想 edges 最多，可以把 component sizes 分為：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>1</mn><mo separator="true">,</mo><mtext>&nbsp;</mtext><mn>1</mn><mo separator="true">,</mo><mtext>&nbsp;</mtext><mn>5.</mn></mrow><annotation encoding="application/x-tex">1,\ 1,\ 5.</annotation></semantics></math></span>
<p>前兩個是 isolated vertices，最後五個 vertices 組成 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>K</mi><mn>5</mn></msub></mrow><annotation encoding="application/x-tex">K_5</annotation></semantics></math></span>。</p>
<p>所以：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><msub><mi mathvariant="normal">∣</mi><mi>max</mi><mo>⁡</mo></msub><mo>=</mo><mrow><mo fence="true">(</mo><mfrac linethickness="0px"><mn>5</mn><mn>2</mn></mfrac><mo fence="true">)</mo></mrow><mo>=</mo><mn>10.</mn></mrow><annotation encoding="application/x-tex">|E|_{\max}=\binom52=10.</annotation></semantics></math></span>
<p>Recitation 也比較了其他分配方式，例如 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn><mo separator="true">,</mo><mn>2</mn><mo separator="true">,</mo><mn>4</mn></mrow><annotation encoding="application/x-tex">1,2,4</annotation></semantics></math></span> 和 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn><mo separator="true">,</mo><mn>2</mn><mo separator="true">,</mo><mn>3</mn></mrow><annotation encoding="application/x-tex">2,2,3</annotation></semantics></math></span>，最後發現 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn><mo separator="true">,</mo><mn>1</mn><mo separator="true">,</mo><mn>5</mn></mrow><annotation encoding="application/x-tex">1,1,5</annotation></semantics></math></span> 給出的 edges 最多。 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/module10_updated_Su26.pptx%20(2).pdf">[module10_u...tx (2).pdf | PDF]</a></p>
<hr>
<h2>3. Solved Problem C：<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow><annotation encoding="application/x-tex">n</annotation></semantics></math></span> 個 vertices、<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo>−</mo><mn>2</mn></mrow><annotation encoding="application/x-tex">n-2</annotation></semantics></math></span> 個 components</h2>
<p>套用公式：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>n</mi><mo>−</mo><mi>c</mi><mo>+</mo><mn>1</mn><mo>=</mo><mi>n</mi><mo>−</mo><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>2</mn><mo stretchy="false">)</mo><mo>+</mo><mn>1</mn><mo>=</mo><mn>3.</mn></mrow><annotation encoding="application/x-tex">n-c+1=n-(n-2)+1=3.</annotation></semantics></math></span>
<p>所以最大的 component 最多有三個 vertices，其餘 vertices 都應該是 isolated。</p>
<p>把這三個 vertices 組成 triangle：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><msub><mi mathvariant="normal">∣</mi><mi>max</mi><mo>⁡</mo></msub><mo>=</mo><mrow><mo fence="true">(</mo><mfrac linethickness="0px"><mn>3</mn><mn>2</mn></mfrac><mo fence="true">)</mo></mrow><mo>=</mo><mn>3.</mn></mrow><annotation encoding="application/x-tex">|E|_{\max}=\binom32=3.</annotation></semantics></math></span>
<p>因此答案是：</p>
<span class="katex-error" title="ParseError: KaTeX parse error: Can't use function '\]' in math mode at position 12: \boxed{3}.
\̲]̲【2-bc5aa6】

---…" style="color:#cc0000">\boxed{3}.
\]【2-bc5aa6】

---

## 4. 更直觀的理解

我們需要 \(n-2\) 個 components。

先給每個 component 一個 vertex，已經用掉：

\[
n-2</span>
<p>個 vertices。</p>
<p>但總共有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow><annotation encoding="application/x-tex">n</annotation></semantics></math></span> 個 vertices，所以還剩下：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>n</mi><mo>−</mo><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>2</mn><mo stretchy="false">)</mo><mo>=</mo><mn>2</mn></mrow><annotation encoding="application/x-tex">n-(n-2)=2</annotation></semantics></math></span>
<p>個「額外 vertices」。</p>
<p>為了令 edges 最多，應該把這兩個額外 vertices 放進同一個 component。</p>
<p>這樣其中一個 component 就有：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>1</mn><mo>+</mo><mn>2</mn><mo>=</mo><mn>3</mn></mrow><annotation encoding="application/x-tex">1+2=3</annotation></semantics></math></span>
<p>個 vertices。</p>
<p>三個 vertices 最多形成：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mrow><mo fence="true">(</mo><mfrac linethickness="0px"><mn>3</mn><mn>2</mn></mfrac><mo fence="true">)</mo></mrow><mo>=</mo><mn>3</mn></mrow><annotation encoding="application/x-tex">\binom32=3</annotation></semantics></math></span>
<p>條 edges，也就是一個 triangle。</p>
<hr>
<h2>5. 這一組應做的練習</h2>
<h3>練習 1</h3>
<p>有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>10</mn></mrow><annotation encoding="application/x-tex">10</annotation></semantics></math></span> 個 vertices 和 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>4</mn></mrow><annotation encoding="application/x-tex">4</annotation></semantics></math></span> 個 connected components。求最少和最多 edges。</p>
<p>最少：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><msub><mi mathvariant="normal">∣</mi><mi>min</mi><mo>⁡</mo></msub><mo>=</mo><mn>10</mn><mo>−</mo><mn>4</mn><mo>=</mo><mn>6.</mn></mrow><annotation encoding="application/x-tex">|E|_{\min}=10-4=6.</annotation></semantics></math></span>
<p>最多：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><msub><mi mathvariant="normal">∣</mi><mi>max</mi><mo>⁡</mo></msub><mo>=</mo><mrow><mo fence="true">(</mo><mfrac linethickness="0px"><mrow><mn>10</mn><mo>−</mo><mn>4</mn><mo>+</mo><mn>1</mn></mrow><mn>2</mn></mfrac><mo fence="true">)</mo></mrow><mo>=</mo><mrow><mo fence="true">(</mo><mfrac linethickness="0px"><mn>7</mn><mn>2</mn></mfrac><mo fence="true">)</mo></mrow><mo>=</mo><mn>21.</mn></mrow><annotation encoding="application/x-tex">|E|_{\max}
=\binom{10-4+1}{2}
=\binom72
=21.</annotation></semantics></math></span>
<h3>練習 2</h3>
<p>求一個有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow><annotation encoding="application/x-tex">n</annotation></semantics></math></span> 個 vertices 和 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo>−</mo><mn>3</mn></mrow><annotation encoding="application/x-tex">n-3</annotation></semantics></math></span> 個 components 的 graph，最多可以有多少條 edges。</p>
<p>提示：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>n</mi><mo>−</mo><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>3</mn><mo stretchy="false">)</mo><mo>+</mo><mn>1</mn><mo>=</mo><mn>4.</mn></mrow><annotation encoding="application/x-tex">n-(n-3)+1=4.</annotation></semantics></math></span>
<p>所以最大 component 有四個 vertices。</p>
<h3>練習 3</h3>
<p>解釋為甚麼 component sizes：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>1</mn><mo separator="true">,</mo><mn>1</mn><mo separator="true">,</mo><mn>6</mn></mrow><annotation encoding="application/x-tex">1,1,6</annotation></semantics></math></span>
<p>可以比：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>1</mn><mo separator="true">,</mo><mn>2</mn><mo separator="true">,</mo><mn>5</mn></mrow><annotation encoding="application/x-tex">1,2,5</annotation></semantics></math></span>
<p>產生更多 edges。</p>
<hr>
<h1>第五組：刪除 edges 但保持 connected</h1>
<h2>1. 核心概念</h2>
<p>一個 connected graph 如果有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow><annotation encoding="application/x-tex">n</annotation></semantics></math></span> 個 vertices，至少需要：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>n</mi><mo>−</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">n-1</annotation></semantics></math></span>
<p>條 edges 才可以保持 connected。</p>
<p>所以如果一個 connected graph 原本有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>m</mi></mrow><annotation encoding="application/x-tex">m</annotation></semantics></math></span> 條 edges，最多可以刪除：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><mi>m</mi><mo>−</mo><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo></mrow></mstyle></mstyle></mstyle></menclose></mrow><annotation encoding="application/x-tex">\boxed{m-(n-1)}</annotation></semantics></math></span>
<p>條 edges。</p>
<p>但有一個重要條件：</p>
<blockquote>
<p>剩下的 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo>−</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">n-1</annotation></semantics></math></span> 條 edges 必須真的仍然連接所有 vertices。</p>
</blockquote>
<p>不是隨便留下 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo>−</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">n-1</annotation></semantics></math></span> 條 edges 就一定 connected。</p>
<hr>
<h2>2. Homework Question 2：<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>m</mi><mo>×</mo><mi>n</mi></mrow><annotation encoding="application/x-tex">m\times n</annotation></semantics></math></span> grid</h2>
<p>Grid graph 有：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mi>m</mi><mi>n</mi></mrow><annotation encoding="application/x-tex">|V|=mn</annotation></semantics></math></span>
<p>個 vertices，以及：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>2</mn><mi>m</mi><mi>n</mi><mo>−</mo><mi>m</mi><mo>−</mo><mi>n</mi></mrow><annotation encoding="application/x-tex">|E|=2mn-m-n</annotation></semantics></math></span>
<p>條 edges。</p>
<p>要保持 connected，至少要保留：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>m</mi><mi>n</mi><mo>−</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">mn-1</annotation></semantics></math></span>
<p>條 edges。</p>
<p>所以最多可以刪除：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mtable rowspacing="0.25em" columnalign="right left" columnspacing="0em"><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mi>D</mi></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>=</mo><mo stretchy="false">(</mo><mn>2</mn><mi>m</mi><mi>n</mi><mo>−</mo><mi>m</mi><mo>−</mo><mi>n</mi><mo stretchy="false">)</mo><mo>−</mo><mo stretchy="false">(</mo><mi>m</mi><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo></mrow></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow></mrow></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>=</mo><mi>m</mi><mi>n</mi><mo>−</mo><mi>m</mi><mo>−</mo><mi>n</mi><mo>+</mo><mn>1</mn></mrow></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow></mrow></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>=</mo><mo stretchy="false">(</mo><mi>m</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mi mathvariant="normal">.</mi></mrow></mstyle></mtd></mtr></mtable><annotation encoding="application/x-tex">\begin{aligned}
D
&amp;=(2mn-m-n)-(mn-1)\\
&amp;=mn-m-n+1\\
&amp;=(m-1)(n-1).
\end{aligned}</annotation></semantics></math></span>
<p>所以：</p>
<span class="katex-error" title="ParseError: KaTeX parse error: Can't use function '\]' in math mode at position 23: …D=(m-1)(n-1)}.
\̲]̲【2-bc5aa6】

---…" style="color:#cc0000">\boxed{D=(m-1)(n-1)}.
\]【2-bc5aa6】

---

## 3. 應該保留哪些 edges？

一個簡單方法是保留：

- 每一行的所有 horizontal edges
- 第一欄的所有 vertical edges

### Horizontal edges

每一行有 \(n-1\) 條 horizontal edges，共有 \(m\) 行：

\[
m(n-1).</span>
<h3>Vertical edges</h3>
<p>第一欄需要 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>m</mi><mo>−</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">m-1</annotation></semantics></math></span> 條 vertical edges：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>m</mi><mo>−</mo><mn>1.</mn></mrow><annotation encoding="application/x-tex">m-1.</annotation></semantics></math></span>
<p>因此保留的 edges 總數是：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mtable rowspacing="0.25em" columnalign="right left" columnspacing="0em"><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mi>m</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo>+</mo><mo stretchy="false">(</mo><mi>m</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo></mrow></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>=</mo><mi>m</mi><mi>n</mi><mo>−</mo><mi>m</mi><mo>+</mo><mi>m</mi><mo>−</mo><mn>1</mn></mrow></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow></mrow></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>=</mo><mi>m</mi><mi>n</mi><mo>−</mo><mn>1.</mn></mrow></mstyle></mtd></mtr></mtable><annotation encoding="application/x-tex">\begin{aligned}
m(n-1)+(m-1)
&amp;=mn-m+m-1\\
&amp;=mn-1.
\end{aligned}</annotation></semantics></math></span>
<p>而且 graph 仍然 connected，因為：</p>
<ol>
<li>你可以沿每一行左右移動</li>
<li>到達第一欄之後，可以沿第一欄上下移動</li>
<li>因此任何 vertex 都可以去到任何其他 vertex</li>
</ol>
<hr>
<h2>4. 這一組應做的練習</h2>
<h3>練習 1</h3>
<p>一個 connected graph 有 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>15</mn></mrow><annotation encoding="application/x-tex">15</annotation></semantics></math></span> 個 vertices 和 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>27</mn></mrow><annotation encoding="application/x-tex">27</annotation></semantics></math></span> 條 edges。</p>
<p>最多可以刪除：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>27</mn><mo>−</mo><mo stretchy="false">(</mo><mn>15</mn><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo>=</mo><mn>13</mn></mrow><annotation encoding="application/x-tex">27-(15-1)=13</annotation></semantics></math></span>
<p>條 edges。</p>
<h3>練習 2</h3>
<p>對於 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>3</mn><mo>×</mo><mn>4</mn></mrow><annotation encoding="application/x-tex">3\times4</annotation></semantics></math></span> grid：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>12</mn><mo separator="true">,</mo></mrow><annotation encoding="application/x-tex">|V|=12,</annotation></semantics></math></span>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>2</mn><mo stretchy="false">(</mo><mn>3</mn><mo stretchy="false">)</mo><mo stretchy="false">(</mo><mn>4</mn><mo stretchy="false">)</mo><mo>−</mo><mn>3</mn><mo>−</mo><mn>4</mn><mo>=</mo><mn>17.</mn></mrow><annotation encoding="application/x-tex">|E|=2(3)(4)-3-4=17.</annotation></semantics></math></span>
<p>最多刪除：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mn>17</mn><mo>−</mo><mo stretchy="false">(</mo><mn>12</mn><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo>=</mo><mn>6.</mn></mrow><annotation encoding="application/x-tex">17-(12-1)=6.</annotation></semantics></math></span>
<h3>練習 3</h3>
<p>畫出一個 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>3</mn><mo>×</mo><mn>3</mn></mrow><annotation encoding="application/x-tex">3\times3</annotation></semantics></math></span> grid，保留八條 edges，使所有九個 vertices 仍然 connected。</p>
<hr>
<h1>第六組：計算 edges、證明 connected、建構 cycle</h1>
<h2>1. 常見 graph 的公式</h2>




































Graph 類型 | Vertices | Edges
-- | -- | --
Edgeless graph | nn | 00
Path graph PnP_n | nn | n−1n-1
Cycle graph CnC_n | nn | nn
Complete graph KnK_n | nn | (n2)\binom n2
m×nm\times n grid | mnmn | 2mn−m−n2mn-m-n


<hr>
<h1>建議溫習次序</h1>
<h2>第一輪：先真正理解四條公式</h2>
<h3>公式 1：Handshaking Lemma</h3>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><munder><mo>∑</mo><mrow><mi>v</mi><mo>∈</mo><mi>V</mi></mrow></munder><mi>deg</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi>v</mi><mo stretchy="false">)</mo><mo>=</mo><mn>2</mn><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow></mstyle></mstyle></mstyle></menclose></mrow><annotation encoding="application/x-tex">\boxed{\sum_{v\in V}\deg(v)=2|E|}</annotation></semantics></math></span>
<h3>公式 2：Regular graph</h3>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><mi>r</mi><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>2</mn><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow></mstyle></mstyle></mstyle></menclose></mrow><annotation encoding="application/x-tex">\boxed{r|V|=2|E|}</annotation></semantics></math></span>
<h3>公式 3：Connected components</h3>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>≥</mo><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>−</mo><mi mathvariant="normal">∣</mi><mi>C</mi><mi>C</mi><mi mathvariant="normal">∣</mi></mrow></mstyle></mstyle></mstyle></menclose></mrow><annotation encoding="application/x-tex">\boxed{|E|\geq |V|-|CC|}</annotation></semantics></math></span>
<p>或者：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><mi mathvariant="normal">∣</mi><mi>C</mi><mi>C</mi><mi mathvariant="normal">∣</mi><mo>≥</mo><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>−</mo><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow></mstyle></mstyle></mstyle></menclose></mrow><annotation encoding="application/x-tex">\boxed{|CC|\geq |V|-|E|}</annotation></semantics></math></span>
<h3>公式 4：固定 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi></mrow><annotation encoding="application/x-tex">c</annotation></semantics></math></span> 個 components 時的最大 edges</h3>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><msub><mi mathvariant="normal">∣</mi><mi>max</mi><mo>⁡</mo></msub><mo>=</mo><mrow><mo fence="true">(</mo><mfrac linethickness="0px"><mrow><mi>n</mi><mo>−</mo><mi>c</mi><mo>+</mo><mn>1</mn></mrow><mn>2</mn></mfrac><mo fence="true">)</mo></mrow></mrow></mstyle></mstyle></mstyle></menclose></mrow><annotation encoding="application/x-tex">\boxed{|E|_{\max}=\binom{n-c+1}{2}}</annotation></semantics></math></span>
<p>另外要知道：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mrow><mtext>Connected&nbsp;graph&nbsp;with&nbsp;</mtext><mstyle scriptlevel="0" displaystyle="false"><mi>n</mi></mstyle><mtext>&nbsp;vertices&nbsp;至少需要&nbsp;</mtext><mstyle scriptlevel="0" displaystyle="false"><mi>n</mi><mo>−</mo><mn>1</mn></mstyle><mtext>&nbsp;edges。</mtext></mrow></mstyle></mstyle></mstyle></menclose></mrow><annotation encoding="application/x-tex">\boxed{\text{Connected graph with \(n\) vertices 至少需要 \(n-1\) edges。}}</annotation></semantics></math></span>
<hr>
<h2>第二輪：練習辨認題型</h2>
<p>在正式計算之前，先寫一句：</p>
<ul>
<li>「題目給了 degrees 和 edges，所以我要用 Handshaking Lemma。」</li>
<li>「題目說 regular，所以我要用 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>r</mi><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>=</mo><mn>2</mn><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">r|V|=2|E|</annotation></semantics></math></span>。」</li>
<li>「題目給了 connected components，所以我要考慮 <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">∣</mi><mi>E</mi><mi mathvariant="normal">∣</mi><mo>≥</mo><mi mathvariant="normal">∣</mi><mi>V</mi><mi mathvariant="normal">∣</mi><mo>−</mo><mi mathvariant="normal">∣</mi><mi>C</mi><mi>C</mi><mi mathvariant="normal">∣</mi></mrow><annotation encoding="application/x-tex">|E|\geq|V|-|CC|</annotation></semantics></math></span>。」</li>
<li>「題目問 maximum edges，所以要把大部分 vertices 集中在一個 complete component。」</li>
<li>「題目要證明 connected，所以我要為任意兩個 vertices 建構 path。」</li>
<li>「題目問 longest cycle，所以我要先找 upper bound，再建構一個達到 upper bound 的 cycle。」</li>
</ul>
<hr>
<h2>第三輪：按這個順序重做題目</h2>
<ol>
<li>
<p><strong>Solved Problem D</strong><br>
練習用最低 degrees 建立 lower bound。</p>
</li>
<li>
<p><strong>Homework Question 3</strong><br>
練習「所有 minimum 的總和已經等於實際總和」。</p>
</li>
<li>
<p><strong>Homework Question 4</strong><br>
練習 regular graph 和整數矛盾。</p>
</li>
<li>
<p><strong>Homework Question 1</strong><br>
練習結合 Handshaking 和 connected components。</p>
</li>
<li>
<p><strong>Recitation Question 4</strong><br>
練習固定 vertices 和 components 時的 minimum／maximum edges。</p>
</li>
<li>
<p><strong>Solved Problem C</strong><br>
練習把 vertices 集中到一個 complete component。</p>
</li>
<li>
<p><strong>Homework Question 2</strong><br>
練習算可以刪除多少 edges，並描述實際保留哪些 edges。</p>
</li>
<li>
<p><strong>Homework Question 5(a)、(b)、(c)</strong><br>
練習 edge counting、connected proof 和 cycle construction。</p>
</li>
<li>
<p><strong>Regular Graphs I–IV</strong><br>
練習理解 implication、converse 和 counterexample。</p>
</li>
<li>
<p><strong>Graph Isomorphism recitation question</strong><br>
練習先比較 invariants，再提供 mapping。</p>
</li>
</ol>
<p>最值得優先重做的是：</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><menclose notation="box"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="false"><mstyle scriptlevel="0" displaystyle="true"><mtext>Homework&nbsp;1、Homework&nbsp;2、Solved&nbsp;C、Homework&nbsp;5</mtext></mstyle></mstyle></mstyle></menclose></mrow><annotation encoding="application/x-tex">\boxed{\text{Homework 1、Homework 2、Solved C、Homework 5}}</annotation></semantics></math></span>
<p>因為這幾題不只是代公式，而是要求你判斷應該選用哪一個概念，或者把兩個概念結合起來。 <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/5920_Mod10-6.pdf">[5920_Mod10-6.pdf | PDF]</a>, <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/MCIT_5920__Fall_2026_HW10_QUES.pdf">[MCIT_5920_...0_QUES.pdf | PDF]</a>, <a href="https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/module10_updated_Su26.pptx%20(2).pdf">[module10_u...tx (2).pdf | PDF]</a></p></div></body></html>你不需要把 Module 10 當成一大堆互不相關的題目逐題背。其實這些題目主要可以整理成 7 個概念組別，其中最重要的是：

Handshaking Lemma（握手定理）與 degree counting
Regular graph
Connected components 與最少 edges
固定 connected components 數目時的最多 edges
刪除 edges 但保持 connected
計算 edges、證明 connected、建構 cycle
Graph isomorphism

我對教授要求的理解是：

溫習 [MCIT_5920__Fall_2026_HW10_QUES.pdf](https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/MCIT_5920__Fall_2026_HW10_QUES.pdf?EntityRepresentationId=c5deb9ad-0c41-411f-8e44-6ae1ff306b2a) 的 Solved Problems C 和 D
溫習 Homework 10 的 全部五題
溫習 [5920_Mod10-6.pdf](https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/5920_Mod10-6.pdf?EntityRepresentationId=25055e2f-a867-40f3-b179-c5bee6bf56df) 中的 solved problems，但不包括“Another One about Regular Graphs”
用 [module10_updated_Su26.pptx (2).pdf](https://penno365-my.sharepoint.com/personal/jcywong_upenn_edu/Documents/Microsoft%20Copilot%20Chat%20Files/module10_updated_Su26.pptx%20%282%29.pdf?EntityRepresentationId=95843397-1eae-4d42-b8e5-df1b152a9508) 溫習 Module 10 的整體概念和 recitation questions
第一組：Degree counting 與 Handshaking Lemma
1. 最核心的概念

每一條 edge 都有兩個端點。

所以當我們把所有 vertex 的 degree 加起來時，每條 edge 都會被計算兩次：

∑v∈Vdeg⁡(v)=2∣E∣\boxed{\sum_{v\in V}\deg(v)=2|E|}

你可以很直觀地想：

每條 edge 會向左右兩端的 vertex 各貢獻 11 degree，所以總共貢獻 22。

因此：

已知所有 vertex 的 degrees，可以求 ∣E∣|E|
已知 ∣E∣|E|，就知道總 degree 是 2∣E∣2|E|
所有 degrees 的總和一定是偶數
如果 graph 是 rr-regular，就有：
r∣V∣=2∣E∣\boxed{r|V|=2|E|}

Recitation Question 1 中，所有 degrees 加起來是 3838，而 graph 有 1919 條 edges，所以：

38=2(19).38=2(19).

這就是直接驗證 Handshaking Lemma。

2. 這一組應該做哪些題目？
Solved Problem A：足球

題目說每個 vertex 的 degree 都是 33。

解答先計算總 degree：

5⋅12⋅3=180.5\cdot12\cdot3=180.

然後使用 Handshaking Lemma：

2∣E∣=180,2|E|=180,

所以：

∣E∣=90.|E|=90.

這是最直接的 Handshaking Lemma 題目。

Solved Problem D：有 degree 44 和 degree 22 的 vertex

題目有 55 個 vertices，其中：

一個 vertex 的 degree 是 44
一個 vertex 的 degree 是 22
剩下三個 vertices 都與 degree-44 的 vertex 相連，因此它們的 degree 至少是 11

所以：

2∣E∣=∑v∈Vdeg⁡(v)≥4+2+1+1+1=9.\begin{aligned} 2|E| &=\sum_{v\in V}\deg(v)\\ &\geq 4+2+1+1+1\\ &=9. \end{aligned}

因此：

∣E∣≥92=4.5.|E|\geq \frac92=4.5.

但 edges 的數量必須是整數，所以：

∣E∣≥5.\boxed{|E|\geq5}.

這題最重要的技巧是：

如果我們不知道所有 vertex 的確切 degree，就先使用它們可能的最小 degree，從而求出一個 lower bound。

例如題目沒有告訴我們最後三個 vertices 的確切 degree，但我們知道它們每一個都至少是 11。

Homework Question 1：每個 vertex 的 degree 是 11 或 33

已知：

graph 有 1010 條 edges
正好有兩個 degree-33 vertices
其他 vertices 全部都是 degree 11

首先：

∑v∈Vdeg⁡(v)=2∣E∣=20.\sum_{v\in V}\deg(v)=2|E|=20.

兩個 degree-33 vertices 一共貢獻：

3+3=6.3+3=6.

所以 degree-11 vertices 一共要貢獻：

20−6=14.20-6=14.

因為每一個的 degree 都是 11，所以共有 1414 個 degree-11 vertices。

因此總 vertex 數是：

∣V∣=2+14=16.|V|=2+14=16.

然後使用 connected component inequality：

∣CC∣≥∣V∣−∣E∣.|CC|\geq |V|-|E|.

代入：

∣CC∣≥16−10=6.|CC|\geq16-10=6.

所以 graph 至少有 66 個 connected components，不可能正好有 55 個。

這題是非常典型的兩步題：

Handshaking Lemma 求 ∣V∣|V|
Connected component inequality 求 ∣CC∣|CC|
Homework Question 3：2k2k 個 vertices，kk 條 edges

已知：

∣V∣=2k,∣E∣=k.|V|=2k,\qquad |E|=k.

由 Handshaking Lemma：

∑v∈Vdeg⁡(v)=2∣E∣=2k.\sum_{v\in V}\deg(v)=2|E|=2k.

題目又說沒有 isolated vertex，所以每一個 vertex 的 degree 至少是 11。

現在有 2k2k 個 vertices。如果每一個 vertex 都只拿到最低要求的 degree 11，總 degree 已經是：

1+1+⋯+1⏟2k 個=2k.\underbrace{1+1+\cdots+1}_{2k\text{ 個}}=2k.

但實際總 degree 也正好是 2k2k。

所以沒有多餘的 degree 可以分給任何 vertex。每一個 vertex 都必須正好有：

deg⁡(v)=1.\deg(v)=1.

因此不可能有 degree 大於或等於 22 的 vertex。

這題要記住一個很有用的邏輯：

如果所有變數的 minimum 加起來，已經等於實際總數，那麼每一個變數都必須等於自己的 minimum。

3. 這一組應做的練習
練習 1

一個 graph 的 degree sequence 是：

4,4,3,3,2,2.4,4,3,3,2,2.

求 edges 數目。

提示：

∣E∣=4+4+3+3+2+22.|E|=\frac{4+4+3+3+2+2}{2}.
練習 2

一個 graph 有 2020 條 edges。五個 vertices 的 degree 是 44，其餘所有 vertices 的 degree 都是 11。

找出 degree-11 vertices 的數目。

練習 3

一個 graph 有 nn 個 vertices、沒有 isolated vertices，而且正好有 n/2n/2 條 edges。

證明每一個 vertex 的 degree 都是 11。

這題和 Homework Question 3 是同一個核心概念。

第二組：Regular graphs
1. 最核心的公式

如果 graph 是 rr-regular，就代表每一個 vertex 的 degree 都是 rr。

如果有 ∣V∣|V| 個 vertices，總 degree 就是：

r∣V∣.r|V|.

再使用 Handshaking Lemma：

r∣V∣=2∣E∣.\boxed{r|V|=2|E|}.

Module 10 的 regular graph 問題，幾乎全部都是從這條公式開始。

2. Regular Graphs I：connected 11-regular graph

在 11-regular graph 中，每個 vertex 都只有一個 neighbor。

因此 vertices 只能兩兩配對：

∙−∙\bullet-\bullet

當兩個 vertices 已經相連，它們各自的 degree 已經是 11，不能再連接第三個 vertex。

所以，每一個 connected component 只能有兩個 vertices。

因此：

不存在有至少三個 vertices 的 connected 1-regular graph。\boxed{\text{不存在有至少三個 vertices 的 connected \(1\)-regular graph。}}

這題不要急著用公式。最直觀的重點是：

Degree 11 表示每個 vertex 只能有一個 partner。兩個 vertices 配對後，就不能再接其他 vertex。

3. Regular Graphs II：22-regular graph

如果 graph 是 22-regular：

2∣V∣=2∣E∣.2|V|=2|E|.

兩邊除以 22：

∣V∣=∣E∣.\boxed{|V|=|E|}.

直觀上，finite 22-regular graph 是由一個或多個 cycles 組成。

每一個 cycle 都是：

vertices 數=edges 數.\text{vertices 數}=\text{edges 數}.

所以整個 graph 也有：

|V|=|E|. \]【1-4c9f1e】 --- ## 4. Regular Graphs III：如果 \(|V|=|E|\)，是否一定 \(2\)-regular？ 答案是：**不一定。** 筆記的反例是： - 一個正方形加一條 diagonal - 再加一個 isolated vertex 這個 graph 有： \[ |V|=5,\qquad |E|=5,

但 vertices 的 degrees 並不全部是 22，其中包括 degree 00、22 和 33。

所以：

2-regular⟹∣V∣=∣E∣,\text{\(2\)-regular}\Longrightarrow |V|=|E|,

但：

∣V∣=∣E∣\centernot⟹2-regular.|V|=|E|\centernot\Longrightarrow \text{\(2\)-regular}.

也就是：

「如果 AA，那麼 BB」成立，不代表「如果 BB，那麼 AA」也成立。

5. Regular Graphs IV：如果 graph 已知是 regular 呢？

如果我們已經知道 graph 是 rr-regular，而且：

∣V∣=∣E∣,|V|=|E|,

那麼：

r∣V∣=2∣E∣.r|V|=2|E|.

代入 ∣E∣=∣V∣|E|=|V|：

r∣V∣=2∣V∣.r|V|=2|V|.

除以 ∣V∣|V|：

r=2.r=2.

所以：

\boxed{\text{如果一個 regular graph 滿足 \(|V|=|E|\)，它一定是 \(2\)-regular。}} \]【1-4c9f1e】 這裡最重要的是：題目額外提供了 **regular** 這個條件。 --- ## 6. Homework Question 4：不存在有 \(42\) 條 edges 的 \(9\)-regular graph 假設這個 graph 存在。 因為它是 \(9\)-regular： \[ 9|V|=2|E|.

又知道：

∣E∣=42.|E|=42.

所以：

9∣V∣=84.9|V|=84.

因此：

∣V∣=849=283.|V|=\frac{84}{9}=\frac{28}{3}.

但 vertex 數目不可能是分數。

因此假設矛盾，所以：

\boxed{\text{不存在有 \(42\) 條 edges 的 \(9\)-regular graph。}} \]【2-bc5aa6】 Recitation Question 5 中的 \(7\)-coalition 和 \(39\) 條 bridges，也是完全相同的解題模式。【3-fa5a84】 --- ## 7. Regular graph 的標準解題步驟 每次看到「\(r\)-regular」，立刻寫： \[ r|V|=2|E|.

然後：

代入已知數值
求未知數
檢查結果是否為非負整數
如果是 simple graph，再檢查：
r≤∣V∣−1.r\leq |V|-1.

因為一個 vertex 最多只可以連到其餘 ∣V∣−1|V|-1 個 vertices。

8. 這一組應做的練習
是否可能有一個 66-regular graph，正好有 2121 條 edges？
是否可能有一個 55-regular graph，正好有 3030 條 edges？
證明一個有 1515 個 vertices 的 regular graph 不可能有 odd degree。
一個 regular graph 有 1818 個 vertices 和 2727 條 edges。求它的 degree。
給出一個反例，證明 ∣V∣=∣E∣|V|=|E| 不代表 graph 一定是 22-regular。

按照你所說的教授要求，可以跳過“Another One about Regular Graphs” 的 prism construction；不過你仍然必須熟悉：

r|V|=2|E|. \]【1-4c9f1e】 --- # 第三組：Connected components 與最少 edges ## 1. 最核心的 inequality 如果一個 graph 有： - \(n=|V|\) 個 vertices - \(c=|CC|\) 個 connected components 那麼： \[ \boxed{|E|\geq |V|-|CC|=n-c}.

等價地：

∣CC∣≥∣V∣−∣E∣.\boxed{|CC|\geq |V|-|E|}.
2. 為甚麼？

想像一開始有 nn 個 isolated vertices：

∙∙∙⋯\bullet\qquad\bullet\qquad\bullet\qquad\cdots

這時有 nn 個 connected components。

每加一條連接兩個不同 components 的 edge，最多只可以令 component 數目減少 11。

所以要由 nn 個 components 變成 cc 個 components，至少需要：

n−cn-c

條 edges。

因此：

|E|\geq n-c. \]【3-fa5a84】 --- ## 3. Recitation Question 4：七個 vertices、三個 components 使用： \[ |E|\geq |V|-|CC|.

代入：

∣E∣≥7−3=4.|E|\geq7-3=4.

而且確實可以用 44 條 edges 建造出有三個 connected components 的 graph，所以最少是：

\boxed{4}. \]【3-fa5a84】 --- ## 4. Homework Question 1 再次出現這個概念 我們先用 Handshaking Lemma 得到： \[ |V|=16.

由於：

∣E∣=10,|E|=10,

所以：

∣CC∣≥∣V∣−∣E∣=16−10=6.|CC|\geq |V|-|E|=16-10=6.

因此不可能只有五個 connected components。

5. CCs that Contain Edges

筆記把 connected components 分成兩類：

只有一個 vertex 的 component
至少有兩個 vertices 的 component

只有一個 vertex 的 component，就是 isolated vertex。

因此：

單一 vertex 的 components 數目=degree-0 vertices 數目.\text{單一 vertex 的 components 數目} = \text{degree-\(0\) vertices 數目}.

筆記再把這個事實與：

∣CC∣≥∣V∣−∣E∣|CC|\geq |V|-|E|

結合，推導與 degree 至少為 22 的 vertices 有關的 inequality。

考試溫習時，最重要是理解這兩件事：

Singleton component 就是 isolated vertex
任何有至少兩個 vertices 的 connected component，一定至少有一條 edge
6. 這一組應做的練習
Graph 有 1212 個 vertices 和 44 個 connected components。最少可以有多少條 edges？
12−4=8.12-4=8.
Graph 有 2020 個 vertices 和 1313 條 edges。證明它至少有 77 個 connected components。
∣CC∣≥20−13=7.|CC|\geq20-13=7.

建構一個有 99 個 vertices、66 條 edges，而且正好有 33 個 connected components 的 graph。

解釋為甚麼加入一條 edge，connected component 的數目只可能：

保持不變，或
減少 11

不可能一次減少 22。

第四組：固定 connected components 數目時的最多 edges

這個概念和「最少 edges」不同。

最少 edges

每一個 component 只保留足夠令它 connected 的 edges。

最多 edges

把盡量多的 vertices 放入同一個 component，再把這個 component 變成 complete graph。

1. 最大值公式

如果一個 simple graph 有：

nn 個 vertices
cc 個 connected components

要令 edges 最多，就應該：

用 c−1c-1 個 isolated vertices
把剩下的
n−(c−1)=n−c+1n-(c-1)=n-c+1

個 vertices 全部放進一個大 component

把這個大 component 變成 complete graph

因此：

∣E∣max⁡=(n−c+12).\boxed{|E|_{\max}=\binom{n-c+1}{2}}.

直觀上：

把 vertices 集中在一個大的 complete component，比平均分散到幾個小 components 能產生更多 edges。

2. Recitation Question 4：七個 vertices、三個 components

要有三個 components，又想 edges 最多，可以把 component sizes 分為：

1, 1, 5.1,\ 1,\ 5.

前兩個是 isolated vertices，最後五個 vertices 組成 K5K_5。

所以：

∣E∣max⁡=(52)=10.|E|_{\max}=\binom52=10.

Recitation 也比較了其他分配方式，例如 1,2,41,2,4 和 2,2,32,2,3，最後發現 1,1,51,1,5 給出的 edges 最多。

3. Solved Problem C：nn 個 vertices、n−2n-2 個 components

套用公式：

n−c+1=n−(n−2)+1=3.n-c+1=n-(n-2)+1=3.

所以最大的 component 最多有三個 vertices，其餘 vertices 都應該是 isolated。

把這三個 vertices 組成 triangle：

∣E∣max⁡=(32)=3.|E|_{\max}=\binom32=3.

因此答案是：

\boxed{3}. \]【2-bc5aa6】 --- ## 4. 更直觀的理解 我們需要 \(n-2\) 個 components。 先給每個 component 一個 vertex，已經用掉： \[ n-2

個 vertices。

但總共有 nn 個 vertices，所以還剩下：

n−(n−2)=2n-(n-2)=2

個「額外 vertices」。

為了令 edges 最多，應該把這兩個額外 vertices 放進同一個 component。

這樣其中一個 component 就有：

1+2=31+2=3

個 vertices。

三個 vertices 最多形成：

(32)=3\binom32=3

條 edges，也就是一個 triangle。

5. 這一組應做的練習
練習 1

有 1010 個 vertices 和 44 個 connected components。求最少和最多 edges。

最少：

∣E∣min⁡=10−4=6.|E|_{\min}=10-4=6.

最多：

∣E∣max⁡=(10−4+12)=(72)=21.|E|_{\max} =\binom{10-4+1}{2} =\binom72 =21.
練習 2

求一個有 nn 個 vertices 和 n−3n-3 個 components 的 graph，最多可以有多少條 edges。

提示：

n−(n−3)+1=4.n-(n-3)+1=4.

所以最大 component 有四個 vertices。

練習 3

解釋為甚麼 component sizes：

1,1,61,1,6

可以比：

1,2,51,2,5

產生更多 edges。

第五組：刪除 edges 但保持 connected
1. 核心概念

一個 connected graph 如果有 nn 個 vertices，至少需要：

n−1n-1

條 edges 才可以保持 connected。

所以如果一個 connected graph 原本有 mm 條 edges，最多可以刪除：

m−(n−1)\boxed{m-(n-1)}

條 edges。

但有一個重要條件：

剩下的 n−1n-1 條 edges 必須真的仍然連接所有 vertices。

不是隨便留下 n−1n-1 條 edges 就一定 connected。

2. Homework Question 2：m×nm\times n grid

Grid graph 有：

∣V∣=mn|V|=mn

個 vertices，以及：

∣E∣=2mn−m−n|E|=2mn-m-n

條 edges。

要保持 connected，至少要保留：

mn−1mn-1

條 edges。

所以最多可以刪除：

D=(2mn−m−n)−(mn−1)=mn−m−n+1=(m−1)(n−1).\begin{aligned} D &=(2mn-m-n)-(mn-1)\\ &=mn-m-n+1\\ &=(m-1)(n-1). \end{aligned}

所以：

\boxed{D=(m-1)(n-1)}. \]【2-bc5aa6】 --- ## 3. 應該保留哪些 edges？ 一個簡單方法是保留： - 每一行的所有 horizontal edges - 第一欄的所有 vertical edges ### Horizontal edges 每一行有 \(n-1\) 條 horizontal edges，共有 \(m\) 行： \[ m(n-1).
Vertical edges

第一欄需要 m−1m-1 條 vertical edges：

m−1.m-1.

因此保留的 edges 總數是：

m(n−1)+(m−1)=mn−m+m−1=mn−1.\begin{aligned} m(n-1)+(m-1) &=mn-m+m-1\\ &=mn-1. \end{aligned}

而且 graph 仍然 connected，因為：

你可以沿每一行左右移動
到達第一欄之後，可以沿第一欄上下移動
因此任何 vertex 都可以去到任何其他 vertex
4. 這一組應做的練習
練習 1

一個 connected graph 有 1515 個 vertices 和 2727 條 edges。

最多可以刪除：

27−(15−1)=1327-(15-1)=13

條 edges。

練習 2

對於 3×43\times4 grid：

∣V∣=12,|V|=12, ∣E∣=2(3)(4)−3−4=17.|E|=2(3)(4)-3-4=17.

最多刪除：

17−(12−1)=6.17-(12-1)=6.
練習 3

畫出一個 3×33\times3 grid，保留八條 edges，使所有九個 vertices 仍然 connected。

第六組：計算 edges、證明 connected、建構 cycle
1. 常見 graph 的公式
Graph 類型	Vertices	EdgesEdgeless graph	nn	00
Path graph PnP_n	nn	n−1n-1
Cycle graph CnC_n	nn	nn
Complete graph KnK_n	nn	(n2)\binom n2
m×nm\times n grid	mnmn	2mn−m−n2mn-m-n

這些是 Module 10 recitation 中需要辨認的基本 graph 類型。

2. Walk、path 和 cycle
Walk：可以重複 vertices 或 edges
Path：vertices 不重複
Cycle：回到起點，中間的 vertices 不重複
Length 是使用的 edges 數目，不是 vertices 數目
3. Homework Question 5

題目有三個互不重疊的集合：

A, B, C,A,\ B,\ C,

而且每個集合都有 nn 個 vertices。

Edges 的規則是：

每一個 AA-vertex 都與每一個 BB-vertex 相連
每一個 BB-vertex 都與每一個 CC-vertex 相連
每一個 CC-vertex 都與每一個 AA-vertex 相連
同一集合內沒有 edges
Part (a)：計算 edges

在 AA 和 BB 之間：

有 nn 個 AA-vertices
每一個都有 nn 個 BB-vertices 可以連接

所以：

∣E(A,B)∣=n⋅n=n2.|E(A,B)|=n\cdot n=n^2.

同樣地：

∣E(B,C)∣=n2,|E(B,C)|=n^2, ∣E(C,A)∣=n2.|E(C,A)|=n^2.

三類 edges 沒有重複，所以：

∣E∣=3n2.\boxed{|E|=3n^2}.
Part (b)：證明 connected

任取兩個 vertices xx 和 yy。

Case 1：它們位於不同集合

例如：

x∈A,y∈B.x\in A,\qquad y\in B.

根據題目的 edge 規則，它們直接相連：

x−y.x-y.
Case 2：它們位於同一集合

例如：

x,y∈A.x,y\in A.

選擇任何一個 b∈Bb\in B。

因為 AA 和 BB 之間所有可能的 edges 都存在，所以：

x−b−yx-b-y

是一條 path。

因此任意兩個 vertices 之間都有 path，所以：

G 是 connected。\boxed{G\text{ 是 connected。}}
Part (c)：最長 cycle

總 vertex 數是：

∣V∣=3n.|V|=3n.

一個 cycle 不可能使用超過全部 3n3n 個 vertices，所以 cycle 的 length 最多是：

3n.3n.

現在建構一個真的使用全部 vertices 的 cycle：

a1−b1−c1−a2−b2−c2−⋯−an−bn−cn−a1.a_1-b_1-c_1-a_2-b_2-c_2-\cdots-a_n-b_n-c_n-a_1.

檢查每一對相鄰 vertices：

ai−bia_i-b_i：連接 AA 和 BB，存在
bi−cib_i-c_i：連接 BB 和 CC，存在
ci−ai+1c_i-a_{i+1}：連接 CC 和 AA，存在
最後 cn−a1c_n-a_1：連接 CC 和 AA，也存在

所以這確實是一個 cycle，而且使用全部 3n3n 個 vertices。

因此最長 cycle 的 length 是：

3n.\boxed{3n}.
4. 這一組應做的練習
Complete bipartite graph 的兩部分分別有 pp 和 qq 個 vertices。證明：
∣E∣=pq.|E|=pq.
假設：
∣A∣=2,∣B∣=3,∣C∣=4,|A|=2,\qquad |B|=3,\qquad |C|=4,

不同集合之間全部相連，同一集合內沒有 edges。計算：

2⋅3+3⋅4+4⋅2=26.2\cdot3+3\cdot4+4\cdot2=26.

當每個集合有三個 vertices 時，建構一條使用全部 vertices 的 path。

解釋為甚麼以下不能成為合法 path 的一部分：

a1−a2−b1.a_1-a_2-b_1.

原因是 a1a_1 和 a2a_2 都在 AA，而同一集合內沒有 edge。

每次建構 cycle 時，特別檢查 最後一個 vertex 是否與第一個 vertex 相連。
第七組：Graph isomorphism

雖然這不是 Homework 10 的主要部分，但它有出現在 Module 10 recitation。

兩個 graphs isomorphic，意思是我們可以重新命名 vertices，同時保留所有 adjacency relationships。

1. 快速判斷不可能 isomorphic

如果兩個 graphs 在以下任何一項不同，就一定不是 isomorphic：

vertices 數目
edges 數目
sorted degree sequence
connected components 數目
triangles 數目
isolated vertices 數目

但是：

Degree sequence 相同，只能表示「仍然有可能 isomorphic」，不能直接證明 isomorphic。

2. 如何真正證明 isomorphic？

要提供一個 vertex mapping，並證明 edges 被保留。

Recitation 的五個 vertices 例子使用：

1↦A,1\mapsto A, 2↦D,2\mapsto D, 3↦B,3\mapsto B, 4↦E,4\mapsto E, 5↦C.5\mapsto C.

兩邊其實都是五個 vertices 組成的 cycle。

3. 練習

比較：

C6C_6

和兩個分開的 triangles。

兩邊：

都有六個 vertices
都有六條 edges
每個 vertex 的 degree 都是 22

但是它們不是 isomorphic，因為：

C6C_6 有一個 connected component
兩個 triangles 有兩個 connected components

這也說明：

相同 degree sequence 並不足以證明兩個 graphs isomorphic。

題目與概念對照表
題目	主要概念	第二概念				Solved A	Handshaking Lemma	Degree counting				
Solved B	Pigeonhole Principle	可能的 degree 數值				
Solved C	Maximum edges	Connected components				
Solved D	Handshaking lower bound	整數限制				
Homework 1	Handshaking	Component inequality				
Homework 2	Connected graph 最少 edges	Grid edge formula				
Homework 3	Handshaking	Minimum 總和等於實際總和				
Homework 4	Regular graph	整除性／整數限制				
Homework 5(a)	Edge counting	分類計數				
Homework 5(b)	Connectivity	建構 path				
Homework 5(c)	Longest cycle	建構 Hamiltonian cycle				
Regular Graphs I	Degree 11 的意義	Connectivity				
Regular Graphs II–IV	(r	V	=2	E	)	Implication 與 converse
CCs containing edges	Connected components	Degree categories				
Recitation Q1	Handshaking	從圖中讀取 degrees				
Recitation Q2	Isomorphism	Degree preservation				
Recitation Q3	Connectivity	常見 graph types				
Recitation Q4	最少／最多 edges	分配 vertices				
Recitation Q5	Regular graph	Contradiction				
建議溫習次序
第一輪：先真正理解四條公式
公式 1：Handshaking Lemma
∑v∈Vdeg⁡(v)=2∣E∣\boxed{\sum_{v\in V}\deg(v)=2|E|}
公式 2：Regular graph
r∣V∣=2∣E∣\boxed{r|V|=2|E|}
公式 3：Connected components
∣E∣≥∣V∣−∣CC∣\boxed{|E|\geq |V|-|CC|}

或者：

∣CC∣≥∣V∣−∣E∣\boxed{|CC|\geq |V|-|E|}
公式 4：固定 cc 個 components 時的最大 edges
∣E∣max⁡=(n−c+12)\boxed{|E|_{\max}=\binom{n-c+1}{2}}

另外要知道：

Connected graph with n vertices 至少需要 n−1 edges。\boxed{\text{Connected graph with \(n\) vertices 至少需要 \(n-1\) edges。}}
第二輪：練習辨認題型

在正式計算之前，先寫一句：

「題目給了 degrees 和 edges，所以我要用 Handshaking Lemma。」
「題目說 regular，所以我要用 r∣V∣=2∣E∣r|V|=2|E|。」
「題目給了 connected components，所以我要考慮 ∣E∣≥∣V∣−∣CC∣|E|\geq|V|-|CC|。」
「題目問 maximum edges，所以要把大部分 vertices 集中在一個 complete component。」
「題目要證明 connected，所以我要為任意兩個 vertices 建構 path。」
「題目問 longest cycle，所以我要先找 upper bound，再建構一個達到 upper bound 的 cycle。」
第三輪：按這個順序重做題目

Solved Problem D
 練習用最低 degrees 建立 lower bound。

Homework Question 3
 練習「所有 minimum 的總和已經等於實際總和」。

Homework Question 4
 練習 regular graph 和整數矛盾。

Homework Question 1
 練習結合 Handshaking 和 connected components。

Recitation Question 4
 練習固定 vertices 和 components 時的 minimum／maximum edges。

Solved Problem C
 練習把 vertices 集中到一個 complete component。

Homework Question 2
 練習算可以刪除多少 edges，並描述實際保留哪些 edges。

Homework Question 5(a)、(b)、(c)
 練習 edge counting、connected proof 和 cycle construction。

Regular Graphs I–IV
 練習理解 implication、converse 和 counterexample。

Graph Isomorphism recitation question
 練習先比較 invariants，再提供 mapping。

最值得優先重做的是：

Homework 1、Homework 2、Solved C、Homework 5\boxed{\text{Homework 1、Homework 2、Solved C、Homework 5}}

因為這幾題不只是代公式，而是要求你判斷應該選用哪一個概念，或者把兩個概念結合起來。