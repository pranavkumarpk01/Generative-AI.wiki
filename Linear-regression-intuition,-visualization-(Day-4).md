<html>
<body>
<!--StartFragment--><h1 data-start="269" data-end="297">ML Math &amp; Hands-On Intro</h1>
<h2 data-start="298" data-end="364">Linear Regression — Intuition, Math, Diagrams &amp; End-to-End Flow</h2>
<hr data-start="366" data-end="369">
<h2 data-start="371" data-end="403">1. What is Linear Regression?</h2>
<h3 data-start="405" data-end="419">Definition</h3>
<p data-start="420" data-end="660"><strong data-start="420" data-end="441">Linear Regression</strong> is a supervised machine learning algorithm used to model the relationship between one or more independent variables (features) and a continuous dependent variable (target) by fitting a linear equation to observed data.</p>
<hr data-start="662" data-end="665">
<h2 data-start="667" data-end="700">2. Mathematical Representation</h2>
<h3 data-start="702" data-end="730">Simple Linear Regression</h3>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>y</mi><mo>=</mo><mi>m</mi><mi>x</mi><mo>+</mo><mi>b</mi></mrow><annotation encoding="application/x-tex">y = mx + b</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord mathnormal">y</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">m</span><span class="mord mathnormal">x</span><span class="mspace"></span><span class="mbin">+</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">b</span></span></span></span></span>
<p data-start="749" data-end="755">Where:</p>
<ul data-start="756" data-end="864">
<li data-start="756" data-end="779">
<p data-start="758" data-end="779"><code data-start="758" data-end="761">x</code> → Input feature</p>
</li>
<li data-start="780" data-end="814">
<p data-start="782" data-end="814"><code data-start="782" data-end="785">y</code> → Output (target variable)</p>
</li>
<li data-start="815" data-end="839">
<p data-start="817" data-end="839"><code data-start="817" data-end="820">m</code> → Slope (weight)</p>
</li>
<li data-start="840" data-end="864">
<p data-start="842" data-end="864"><code data-start="842" data-end="845">b</code> → Intercept (bias)</p>
</li>
</ul>
<h3 data-start="866" data-end="877">ML Form</h3>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mover accent="true"><mi>y</mi><mo>^</mo></mover><mo>=</mo><mi>w</mi><mi>X</mi><mo>+</mo><mi>b</mi></mrow><annotation encoding="application/x-tex">\hat{y} = wX + b</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord accent"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">y</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="mord">^</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">wX</span><span class="mspace"></span><span class="mbin">+</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">b</span></span></span></span></span>
<hr data-start="902" data-end="905">
<h2 data-start="907" data-end="947">3. Intuition Behind Linear Regression</h2>
<p data-start="949" data-end="975">Linear Regression answers:</p>
<blockquote data-start="977" data-end="1029">
<p data-start="979" data-end="1029">How does the output change when the input changes?</p>
</blockquote>
<h3 data-start="1031" data-end="1052">Intuition Diagram</h3>
<pre class="overflow-visible! px-0!" data-start="1054" data-end="1146"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Y (Output)
│
│            •
│        •
│    •
│  •
│•</span><span><span class="hljs-strong">____</span></span><span><span class="hljs-strong">____</span></span><span><span class="hljs-strong">____</span></span><span><span class="hljs-strong">____</span></span><span><span class="hljs-strong">____</span></span><span>_ X (Input)
</span></span></code></div></div></pre>
<ul data-start="1148" data-end="1255">
<li data-start="1148" data-end="1175">
<p data-start="1150" data-end="1175">Dots → real data points</p>
</li>
<li data-start="1176" data-end="1207">
<p data-start="1178" data-end="1207">Line → learned relationship</p>
</li>
<li data-start="1208" data-end="1255">
<p data-start="1210" data-end="1255">Goal → place the line closest to all points</p>
</li>
</ul>
<hr data-start="1257" data-end="1260">
<h2 data-start="1262" data-end="1289">4. Best Fit Line Concept</h2>
<h3 data-start="1291" data-end="1321">What Does “Best Fit” Mean?</h3>
<pre class="overflow-visible! px-0!" data-start="1323" data-end="1479"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-variable">Actual</span></span><span> </span><span><span class="hljs-built_in">Point</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-variable">y</span></span><span><span class="hljs-punctuation">)</span></span><span>
      </span><span><span class="hljs-operator">|</span></span><span>
      </span><span><span class="hljs-operator">|</span></span><span>     •
      </span><span><span class="hljs-operator">|</span></span><span>    </span><span><span class="hljs-operator">/</span></span><span>
      </span><span><span class="hljs-operator">|</span></span><span>   </span><span><span class="hljs-operator">/</span></span><span>
      </span><span><span class="hljs-operator">|</span></span><span>  </span><span><span class="hljs-operator">/</span></span><span>   ← </span><span><span class="hljs-variable">Best</span></span><span> </span><span><span class="hljs-built_in">Fit</span></span><span> </span><span><span class="hljs-built_in">Line</span></span><span>
      </span><span><span class="hljs-operator">|</span></span><span> </span><span><span class="hljs-operator">/</span></span><span>
      </span><span><span class="hljs-operator">|/________________</span></span><span> </span><span><span class="hljs-variable">X</span></span><span>
     </span><span><span class="hljs-variable">Predicted</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span>ŷ</span><span><span class="hljs-punctuation">)</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1481" data-end="1498">Residual (Error):</p>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>E</mi><mi>r</mi><mi>r</mi><mi>o</mi><mi>r</mi><mo>=</mo><mi>y</mi><mo>−</mo><mover accent="true"><mi>y</mi><mo>^</mo></mover></mrow><annotation encoding="application/x-tex">Error = y - \hat{y}</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord mathnormal">E</span><span class="mord mathnormal">rror</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">y</span><span class="mspace"></span><span class="mbin">−</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord accent"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">y</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="mord">^</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span></span></span></span></span>
<p data-start="1526" data-end="1597">The algorithm minimizes <strong data-start="1550" data-end="1573">total squared error</strong>, not individual errors.</p>
<hr data-start="1599" data-end="1602">
<h2 data-start="1604" data-end="1623">5. Cost Function</h2>
<h3 data-start="1625" data-end="1647">Why Cost Function?</h3>
<p data-start="1648" data-end="1720">We need a mathematical way to measure <strong data-start="1686" data-end="1719">how wrong our predictions are</strong>.</p>
<h3 data-start="1722" data-end="1750">Mean Squared Error (MSE)</h3>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>J</mi><mo stretchy="false">(</mo><mi>w</mi><mo separator="true">,</mo><mi>b</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mn>1</mn><mi>n</mi></mfrac><mo>∑</mo><mo stretchy="false">(</mo><mi>y</mi><mo>−</mo><mover accent="true"><mi>y</mi><mo>^</mo></mover><msup><mo stretchy="false">)</mo><mn>2</mn></msup></mrow><annotation encoding="application/x-tex">J(w,b) = \frac{1}{n} \sum (y - \hat{y})^2</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord mathnormal">J</span><span class="mopen">(</span><span class="mord mathnormal">w</span><span class="mpunct">,</span><span class="mspace"></span><span class="mord mathnormal">b</span><span class="mclose">)</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">n</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord">1</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span><span class="mspace"></span><span class="mop op-symbol large-op">∑</span><span class="mopen">(</span><span class="mord mathnormal">y</span><span class="mspace"></span><span class="mbin">−</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord accent"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">y</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="mord">^</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose"><span class="mclose">)</span><span class="msupsub"><span class="vlist-t"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight">2</span></span></span></span></span></span></span></span></span></span></span></span>
<h3 data-start="1800" data-end="1838">Cost Function Shape (Convex Curve)</h3>
<pre class="overflow-visible! px-0!" data-start="1840" data-end="1946"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Cost (Error)
│          *
│        *
│      *
│    *
│  *
│</span><span><span class="hljs-emphasis">_*<span class="hljs-strong">____</span></span></span><span><span class="hljs-strong">____</span></span><span><span class="hljs-strong">____</span></span><span><span class="hljs-strong">____</span></span><span><span class="hljs-strong">____</span></span><span> Parameters (w,b)
</span></span></code></div></div></pre>
<ul data-start="1948" data-end="2001">
<li data-start="1948" data-end="1971">
<p data-start="1950" data-end="1971">Single global minimum</p>
</li>
<li data-start="1972" data-end="2001">
<p data-start="1974" data-end="2001">Guarantees optimal solution</p>
</li>
</ul>
<hr data-start="2003" data-end="2006">
<h2 data-start="2008" data-end="2051">6. Gradient Descent (Learning Mechanism)</h2>
<h3 data-start="2053" data-end="2067">Definition</h3>
<p data-start="2068" data-end="2190">Gradient Descent is an optimization algorithm used to minimize the cost function by iteratively updating model parameters.</p>
<h3 data-start="2192" data-end="2237">Intuition Diagram (Ball Rolling Downhill)</h3>
<pre class="overflow-visible! px-0!" data-start="2239" data-end="2342"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Cost
│            o
│          o
│        o
│      o
│    o
│</span><span><span class="hljs-strong">__o__</span></span><span><span class="hljs-strong">____</span></span><span><span class="hljs-strong">____</span></span><span><span class="hljs-strong">____</span></span><span><span class="hljs-strong">____</span></span><span>__ Parameters
</span></span></code></div></div></pre>
<ul data-start="2344" data-end="2405">
<li data-start="2344" data-end="2370">
<p data-start="2346" data-end="2370">Each <code data-start="2351" data-end="2354">o</code> → one iteration</p>
</li>
<li data-start="2371" data-end="2405">
<p data-start="2373" data-end="2405">Movement → towards minimum error</p>
</li>
</ul>
<hr data-start="2407" data-end="2410">
<h3 data-start="2412" data-end="2432">Update Equations</h3>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>w</mi><mo>=</mo><mi>w</mi><mo>−</mo><mi>α</mi><mfrac><mrow><mi mathvariant="normal">∂</mi><mi>J</mi></mrow><mrow><mi mathvariant="normal">∂</mi><mi>w</mi></mrow></mfrac></mrow><annotation encoding="application/x-tex">w = w - \alpha \frac{\partial J}{\partial w}</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord mathnormal">w</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">w</span><span class="mspace"></span><span class="mbin">−</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">α</span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">w</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">J</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span></span></span></span></span>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>b</mi><mo>=</mo><mi>b</mi><mo>−</mo><mi>α</mi><mfrac><mrow><mi mathvariant="normal">∂</mi><mi>J</mi></mrow><mrow><mi mathvariant="normal">∂</mi><mi>b</mi></mrow></mfrac></mrow><annotation encoding="application/x-tex">b = b - \alpha \frac{\partial J}{\partial b}</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord mathnormal">b</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">b</span><span class="mspace"></span><span class="mbin">−</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">α</span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">b</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord">∂</span><span class="mord mathnormal">J</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span></span></span></span></span>
<p data-start="2536" data-end="2542">Where:</p>
<ul data-start="2543" data-end="2564">
<li data-start="2543" data-end="2564">
<p data-start="2545" data-end="2564"><code data-start="2545" data-end="2548">α</code> → Learning rate</p>
</li>
</ul>
<hr data-start="2566" data-end="2569">
<h2 data-start="2571" data-end="2594">7. Learning Rate (α)</h2>
<h3 data-start="2596" data-end="2620">Learning Rate Effect</h3>
<pre class="overflow-visible! px-0!" data-start="2622" data-end="2716"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-variable">Too</span></span><span> </span><span><span class="hljs-built_in">Small</span></span><span> α</span><span><span class="hljs-operator">:</span></span><span>     </span><span><span class="hljs-variable">o</span></span><span>   </span><span><span class="hljs-variable">o</span></span><span>   </span><span><span class="hljs-variable">o</span></span><span>   </span><span><span class="hljs-variable">o</span></span><span>
</span><span><span class="hljs-variable">Optimal</span></span><span> α</span><span><span class="hljs-operator">:</span></span><span>      </span><span><span class="hljs-variable">o</span></span><span>  </span><span><span class="hljs-variable">o</span></span><span>  </span><span><span class="hljs-variable">o</span></span><span>
</span><span><span class="hljs-variable">Too</span></span><span> </span><span><span class="hljs-built_in">Large</span></span><span> α</span><span><span class="hljs-operator">:</span></span><span>    </span><span><span class="hljs-variable">o</span></span><span>      </span><span><span class="hljs-variable">o</span></span><span>      </span><span><span class="hljs-variable">o</span></span><span>
</span></span></code></div></div></pre>
<ul data-start="2718" data-end="2804">
<li data-start="2718" data-end="2743">
<p data-start="2720" data-end="2743">Small → slow learning</p>
</li>
<li data-start="2744" data-end="2773">
<p data-start="2746" data-end="2773">Large → unstable learning</p>
</li>
<li data-start="2774" data-end="2804">
<p data-start="2776" data-end="2804">Optimal → fast convergence</p>
</li>
</ul>
<hr data-start="2806" data-end="2809">
<h2 data-start="2811" data-end="2854">8. End-to-End Linear Regression Pipeline</h2>
<h3 data-start="2856" data-end="2880">Full ML Flow Diagram</h3>
<pre class="overflow-visible! px-0!" data-start="2882" data-end="3024"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">Data</span></span><span>
 │
 ▼
</span><span><span class="hljs-keyword">Data</span></span><span> Cleaning
 │
 ▼
Visualization
 │
 ▼
Model Selection
 │
 ▼
Training (Gradient Descent)
 │
 ▼
Evaluation
 │
 ▼
Deployment
</span></span></code></div></div></pre>
<hr data-start="3026" data-end="3029">
<h2 data-start="3031" data-end="3049">9. Data Example</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Size (sqft) | Price (₹ Lakhs)
-- | --
800 | 45
1000 | 55
1200 | 70

</div></div>
<h3 data-start="3214" data-end="3240">Scatter Representation</h3>
<pre class="overflow-visible! px-0!" data-start="3242" data-end="3302"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Price
│        •
│     •
│  •
│</span><span><span class="hljs-strong">____</span></span><span><span class="hljs-strong">____</span></span><span><span class="hljs-strong">____</span></span><span><span class="hljs-strong">____</span></span><span> Size
</span></span></code></div></div></pre>
<hr data-start="3304" data-end="3307">
<h2 data-start="3309" data-end="3334">10. Prediction Example</h2>
<p data-start="3336" data-end="3350">Model learned:</p>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>y</mi><mo>=</mo><mn>0.05</mn><mi>x</mi><mo>+</mo><mn>5</mn></mrow><annotation encoding="application/x-tex">y = 0.05x + 5</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord mathnormal">y</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord">0.05</span><span class="mord mathnormal">x</span><span class="mspace"></span><span class="mbin">+</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord">5</span></span></span></span></span>
<p data-start="3372" data-end="3383">Prediction:</p>
<pre class="overflow-visible! px-0!" data-start="3384" data-end="3424"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">Input</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span>x</span><span><span class="hljs-punctuation">)</span></span><span> </span><span><span class="hljs-punctuation">=</span></span><span> </span><span><span class="hljs-number">1000</span></span><span>
Output </span><span><span class="hljs-punctuation">(</span></span><span>y</span><span><span class="hljs-punctuation">)</span></span><span> </span><span><span class="hljs-punctuation">=</span></span><span> </span><span><span class="hljs-number">55</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3426" data-end="3429">
<h2 data-start="3431" data-end="3456">11. Evaluation Metrics</h2>
<pre class="overflow-visible! px-0!" data-start="3458" data-end="3531"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">Actual Value:</span></span><span>      </span><span><span class="hljs-number">60</span></span><span>
</span><span><span class="hljs-attr">Predicted Value:</span></span><span>   </span><span><span class="hljs-number">55</span></span><span>
</span><span><span class="hljs-attr">Error:</span></span><span>              </span><span><span class="hljs-number">5</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3533" data-end="3541">Metrics:</p>
<ul data-start="3542" data-end="3565">
<li data-start="3542" data-end="3547">
<p data-start="3544" data-end="3547">MSE</p>
</li>
<li data-start="3548" data-end="3554">
<p data-start="3550" data-end="3554">RMSE</p>
</li>
<li data-start="3555" data-end="3565">
<p data-start="3557" data-end="3565">R² Score</p>
</li>
</ul>
<hr data-start="3567" data-end="3570">
<h2 data-start="3572" data-end="3602">12. Real-World Applications</h2>
<h3 data-start="3604" data-end="3619">Real Estate</h3>
<ul data-start="3620" data-end="3662">
<li data-start="3620" data-end="3644">
<p data-start="3622" data-end="3644">House price prediction</p>
</li>
<li data-start="3645" data-end="3662">
<p data-start="3647" data-end="3662">Rent estimation</p>
</li>
</ul>
<h3 data-start="3664" data-end="3675">Finance</h3>
<ul data-start="3676" data-end="3713">
<li data-start="3676" data-end="3697">
<p data-start="3678" data-end="3697">Revenue forecasting</p>
</li>
<li data-start="3698" data-end="3713">
<p data-start="3700" data-end="3713">Cost modeling</p>
</li>
</ul>
<h3 data-start="3715" data-end="3729">Healthcare</h3>
<ul data-start="3730" data-end="3767">
<li data-start="3730" data-end="3750">
<p data-start="3732" data-end="3750">Expense prediction</p>
</li>
<li data-start="3751" data-end="3767">
<p data-start="3753" data-end="3767">Trend analysis</p>
</li>
</ul>
<hr data-start="3769" data-end="3772">
<h2 data-start="3774" data-end="3801">13. Technical Importance</h2>
<pre class="overflow-visible! px-0!" data-start="3803" data-end="3884"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Linear Regression
<span class="hljs-code">        ↓
Logistic Regression
        ↓
Neural Networks
</span></span></span></code></div></div></pre>
<ul data-start="3886" data-end="3992">
<li data-start="3886" data-end="3915">
<p data-start="3888" data-end="3915">Base of supervised learning</p>
</li>
<li data-start="3916" data-end="3954">
<p data-start="3918" data-end="3954">Core building block of deep learning</p>
</li>
<li data-start="3955" data-end="3992">
<p data-start="3957" data-end="3992">Highly interpretable baseline model</p>
</li>
</ul>
<hr data-start="3994" data-end="3997">
<h2 data-start="3999" data-end="4017">14. Limitations</h2>
<ul data-start="4019" data-end="4101">
<li data-start="4019" data-end="4038">
<p data-start="4021" data-end="4038">Assumes linearity</p>
</li>
<li data-start="4039" data-end="4062">
<p data-start="4041" data-end="4062">Sensitive to outliers</p>
</li>
<li data-start="4063" data-end="4101">
<p data-start="4065" data-end="4101">Poor performance on complex patterns</p>
</li>
</ul>
<hr data-start="4103" data-end="4106">
<h2 data-start="4108" data-end="4128">15. Key Takeaways</h2>
<ul data-start="4130" data-end="4296">
<li data-start="4130" data-end="4177">
<p data-start="4132" data-end="4177">Linear Regression models linear relationships</p>
</li>
<li data-start="4178" data-end="4217">
<p data-start="4180" data-end="4217">Uses cost functions to quantify error</p>
</li>
<li data-start="4218" data-end="4257">
<p data-start="4220" data-end="4257">Gradient Descent optimizes parameters</p>
</li>
<li data-start="4258" data-end="4296">
<p data-start="4260" data-end="4296">Simple yet foundational ML algorithm</p>
</li>
</ul>
<hr data-start="4298" data-end="4301">
<h2 data-start="4303" data-end="4326">16. One-Line Summary</h2>
<p data-start="4328" data-end="4434">Linear Regression learns the best-fit straight line by minimizing prediction error using gradient descent.</p>
<!--EndFragment-->
</body>
</html>