<html>
<body>
<!--StartFragment--><p data-start="491" data-end="554">.</p>
<hr data-start="556" data-end="559">
<h1 data-start="561" data-end="595">🧑‍🏫 Day 3 – ML &amp; LLM Lifecycle</h1>
<p data-start="597" data-end="922">🔗 <strong data-start="600" data-end="643">Whiteboard Link (Day 3 – ML Lifecycle):</strong><br data-start="643" data-end="646">
👉 <a data-start="649" data-end="922" class="decorated-link" rel="noopener" target="_new" href="https://wbd.ms/share/v2/aHR0cHM6Ly93aGl0ZWJvYXJkLm1pY3Jvc29mdC5jb20vYXBpL3YxLjAvd2hpdGVib2FyZHMvcmVkZWVtLzAwZGQxNGExMWE0YTQzYTA5ODQwZWUwMzhlZDE1MWUwX0JCQTcxNzYyLTEyRTAtNDJFMS1CMzI0LTVCMTMxRjQyNEUzRF9jZDgzYmYyNi1iYzViLTRiZDUtOTEyOC00NTIyOGI3ZGQ4MWM=">Open Day 3 Whiteboard<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-c9exbsc1.svg#304883" fill="currentColor"></use></svg></span></a></p>
<blockquote data-start="924" data-end="1155">
<p data-start="926" data-end="1155">📌 <strong data-start="929" data-end="937">Note</strong><br data-start="937" data-end="940">
This whiteboard visually explains the <strong data-start="980" data-end="1007">end-to-end ML lifecycle</strong> and the <strong data-start="1016" data-end="1083">LLM lifecycle<br data-start="1031" data-end="1034">
(Pretraining → Fine-Tuning → RAG → Inference)</strong>.<br data-start="1084" data-end="1087">
Use it along with the notes below for complete conceptual clarity.</p>
</blockquote>
<hr data-start="1157" data-end="1160">
<h1 data-start="1162" data-end="1207">🔄 Machine Learning (ML) Lifecycle Overview</h1>
<h2 data-start="1209" data-end="1240">1. What is the ML Lifecycle?</h2>
<h3 data-start="1242" data-end="1256">Definition</h3>
<p data-start="1257" data-end="1448">The <strong data-start="1261" data-end="1291">Machine Learning Lifecycle</strong> is the structured, end-to-end process of <strong data-start="1333" data-end="1407">designing, building, deploying, monitoring, and continuously improving</strong> a machine learning system in production.</p>
<h3 data-start="1450" data-end="1494">How ML Differs from Traditional Software</h3>
<ul data-start="1495" data-end="1627">
<li data-start="1495" data-end="1545">
<p data-start="1497" data-end="1545">Logic is <strong data-start="1506" data-end="1527">learned from data</strong>, not hard-coded</p>
</li>
<li data-start="1546" data-end="1586">
<p data-start="1548" data-end="1586">Model behavior <strong data-start="1563" data-end="1584">changes over time</strong></p>
</li>
<li data-start="1587" data-end="1627">
<p data-start="1589" data-end="1627">Continuous monitoring is <strong data-start="1614" data-end="1627">mandatory</strong></p>
</li>
</ul>
<blockquote data-start="1629" data-end="1736">
<p data-start="1631" data-end="1736">The ML lifecycle ensures models remain <strong data-start="1670" data-end="1735">accurate, reliable, scalable, and aligned with business goals</strong>.</p>
</blockquote>
<hr data-start="1738" data-end="1741">
<h2 data-start="1743" data-end="1777">2. High-Level ML Lifecycle Flow</h2>
<div class="no-scrollbar flex min-h-36 flex-nowrap gap-0.5 overflow-auto sm:gap-1 sm:overflow-hidden xl:min-h-44 mt-1 mb-5 [&amp;:not(:first-child)]:mt-4"><div class="border-token-border-default relative w-32 shrink-0 overflow-hidden rounded-xl border-[0.5px] md:shrink max-h-64 sm:w-[calc((100%-0.5rem)/3)] rounded-s-xl"><button class="relative overflow-hidden h-full w-full"><div><img alt="https://i.postimg.cc/XNdgtgxd/machine-learning-life-cycle.png" referrerpolicy="no-referrer" class="bg-token-main-surface-tertiary m-0 h-full w-full object-cover" src="https://i.postimg.cc/XNdgtgxd/machine-learning-life-cycle.png"></div></button></div><div class="border-token-border-default relative w-32 shrink-0 overflow-hidden rounded-xl border-[0.5px] md:shrink max-h-64 sm:w-[calc((100%-0.5rem)/3)]"><button class="relative overflow-hidden h-full w-full"><div><img alt="https://miro.medium.com/v2/resize%3Afit%3A1200/1%2A9GZPmd-bx6kk7BYHkktYIg.png" referrerpolicy="no-referrer" class="bg-token-main-surface-tertiary m-0 h-full w-full object-cover" src="https://miro.medium.com/v2/resize%3Afit%3A1200/1%2A9GZPmd-bx6kk7BYHkktYIg.png"></div></button></div><div class="border-token-border-default relative w-32 shrink-0 overflow-hidden rounded-xl border-[0.5px] md:shrink max-h-64 sm:w-[calc((100%-0.5rem)/3)] rounded-e-xl"><button class="relative overflow-hidden h-full w-full"><div><img alt="https://images.openai.com/static-rsc-3/YuOWQilPfXku4q7Fvehk6uxsvY5ZniJ_nGPdok4UECmRRD9lkSQ6wdz5Bww_7XmqMbaJXcJ2umdO5SQ_I_jYzmNN7vUVQMOA9xFvjvB5nF4?purpose=fullsize&amp;v=1" referrerpolicy="no-referrer" class="bg-token-main-surface-tertiary m-0 h-full w-full object-cover" src="https://images.openai.com/static-rsc-3/YuOWQilPfXku4q7Fvehk6uxsvY5ZniJ_nGPdok4UECmRRD9lkSQ6wdz5Bww_7XmqMbaJXcJ2umdO5SQ_I_jYzmNN7vUVQMOA9xFvjvB5nF4?purpose=fullsize&amp;v=1"></div></button></div></div>
<pre class="overflow-visible! px-0!" data-start="1821" data-end="1982"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Problem Framing
 → Data Collection &amp; Understanding
 → Data Preparation
 → Model Training
 → Model Evaluation
 → Deployment
 → Monitoring &amp; Retraining
</span></span></code></div></div></pre>
<p data-start="1984" data-end="2042">Each stage directly affects the quality of the next stage.</p>
<hr data-start="2044" data-end="2047">
<h2 data-start="2049" data-end="2078">3. Step 1: Problem Framing</h2>
<h3 data-start="2080" data-end="2094">Definition</h3>
<p data-start="2095" data-end="2241"><strong data-start="2095" data-end="2114">Problem framing</strong> converts a <strong data-start="2126" data-end="2146">business problem</strong> into a <strong data-start="2154" data-end="2182">machine-learning problem</strong> with clearly defined inputs, outputs, and success metrics.</p>
<blockquote data-start="2243" data-end="2300">
<p data-start="2245" data-end="2300">This is the <strong data-start="2257" data-end="2279">most critical step</strong> in the ML lifecycle.</p>
</blockquote>
<hr data-start="2302" data-end="2305">
<h3 data-start="2307" data-end="2324">Key Questions</h3>
<ul data-start="2325" data-end="2445">
<li data-start="2325" data-end="2355">
<p data-start="2327" data-end="2355">What problem are we solving?</p>
</li>
<li data-start="2356" data-end="2382">
<p data-start="2358" data-end="2382">Is ML actually required?</p>
</li>
<li data-start="2383" data-end="2413">
<p data-start="2385" data-end="2413">What is the expected output?</p>
</li>
<li data-start="2414" data-end="2445">
<p data-start="2416" data-end="2445">How will success be measured?</p>
</li>
</ul>
<hr data-start="2447" data-end="2450">
<h3 data-start="2452" data-end="2477">Business → ML Mapping</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Business Objective | ML Formulation
-- | --
Predict a number | Regression
Assign a category | Classification
Group similar items | Clustering
Recommend content | Recommendation
Optimize decisions | Reinforcement Learning

</div></div>
<hr data-start="2846" data-end="2849">
<h3 data-start="2851" data-end="2886">Example: Expense Monitoring App</h3>
<p data-start="2888" data-end="2954"><strong data-start="2888" data-end="2908">Business Problem</strong><br data-start="2908" data-end="2911">
Users overspend without realizing patterns.</p>
<p data-start="2956" data-end="2970"><strong data-start="2956" data-end="2970">ML Framing</strong></p>
<ul data-start="2971" data-end="3079">
<li data-start="2971" data-end="3001">
<p data-start="2973" data-end="3001"><strong data-start="2973" data-end="2983">Input:</strong> Expense history</p>
</li>
<li data-start="3002" data-end="3047">
<p data-start="3004" data-end="3047"><strong data-start="3004" data-end="3015">Output:</strong> Overspending alert (Yes / No)</p>
</li>
<li data-start="3048" data-end="3079">
<p data-start="3050" data-end="3079"><strong data-start="3050" data-end="3062">ML Type:</strong> Classification</p>
</li>
</ul>
<hr data-start="3081" data-end="3084">
<h2 data-start="3086" data-end="3131">4. Step 2: Data Collection &amp; Understanding</h2>
<h3 data-start="3133" data-end="3147">Definition</h3>
<p data-start="3148" data-end="3261">This stage involves collecting <strong data-start="3179" data-end="3198">real-world data</strong> and understanding its <strong data-start="3221" data-end="3260">structure, quality, and limitations</strong>.</p>
<blockquote data-start="3263" data-end="3310">
<p data-start="3265" data-end="3310">Models learn <strong data-start="3278" data-end="3309">only what data teaches them</strong>.</p>
</blockquote>
<hr data-start="3312" data-end="3315">
<h3 data-start="3317" data-end="3334">Types of Data</h3>
<ul data-start="3335" data-end="3450">
<li data-start="3335" data-end="3372">
<p data-start="3337" data-end="3372"><strong data-start="3337" data-end="3352">Structured:</strong> Tables, CSV files</p>
</li>
<li data-start="3373" data-end="3408">
<p data-start="3375" data-end="3408"><strong data-start="3375" data-end="3395">Semi-structured:</strong> JSON, logs</p>
</li>
<li data-start="3409" data-end="3450">
<p data-start="3411" data-end="3450"><strong data-start="3411" data-end="3428">Unstructured:</strong> Text, images, audio</p>
</li>
</ul>
<hr data-start="3452" data-end="3455">
<h3 data-start="3457" data-end="3491">Example: Loan Approval Dataset</h3>
<pre class="overflow-visible! px-0!" data-start="3492" data-end="3561"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Age, Income, Credit Score, Employment Type, Past Defaults
</span></span></code></div></div></pre>
<hr data-start="3563" data-end="3566">
<h3 data-start="3568" data-end="3586">Key Activities</h3>
<ul data-start="3587" data-end="3687">
<li data-start="3587" data-end="3617">
<p data-start="3589" data-end="3617">Data source identification</p>
</li>
<li data-start="3618" data-end="3644">
<p data-start="3620" data-end="3644">Missing value analysis</p>
</li>
<li data-start="3645" data-end="3663">
<p data-start="3647" data-end="3663">Bias detection</p>
</li>
<li data-start="3664" data-end="3687">
<p data-start="3666" data-end="3687">Distribution checks</p>
</li>
</ul>
<hr data-start="3689" data-end="3692">
<h2 data-start="3694" data-end="3746">5. Step 3: Data Preparation &amp; Feature Engineering</h2>
<h3 data-start="3748" data-end="3762">Definition</h3>
<p data-start="3763" data-end="3823">Transforms raw data into <strong data-start="3788" data-end="3822">model-ready numerical features</strong>.</p>
<blockquote data-start="3825" data-end="3874">
<p data-start="3827" data-end="3874">Models cannot work with messy, real-world data.</p>
</blockquote>
<hr data-start="3876" data-end="3879">
<h3 data-start="3881" data-end="3895">Core Tasks</h3>
<h4 data-start="3897" data-end="3915">Data Cleaning</h4>
<ul data-start="3916" data-end="3987">
<li data-start="3916" data-end="3941">
<p data-start="3918" data-end="3941">Handle missing values</p>
</li>
<li data-start="3942" data-end="3963">
<p data-start="3944" data-end="3963">Remove duplicates</p>
</li>
<li data-start="3964" data-end="3987">
<p data-start="3966" data-end="3987">Fix invalid entries</p>
</li>
</ul>
<h4 data-start="3989" data-end="4013">Feature Engineering</h4>
<ul data-start="4014" data-end="4102">
<li data-start="4014" data-end="4043">
<p data-start="4016" data-end="4043">Encode categorical values</p>
</li>
<li data-start="4044" data-end="4074">
<p data-start="4046" data-end="4074">Normalize numerical values</p>
</li>
<li data-start="4075" data-end="4102">
<p data-start="4077" data-end="4102">Create derived features</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>.

<html>
<body>
<!--StartFragment--><h3 data-start="4109" data-end="4134">Example: Expense Data</h3>
<p data-start="4136" data-end="4148"><strong data-start="4136" data-end="4148">Raw Data</strong></p>
<pre class="overflow-visible! px-0!" data-start="4149" data-end="4183"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Date, Amount, Category
</span></span></code></div></div></pre>
<p data-start="4185" data-end="4208"><strong data-start="4185" data-end="4208">Engineered Features</strong></p>
<pre class="overflow-visible! px-0!" data-start="4209" data-end="4277"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Day_of_Week, Is_Weekend, Monthly_Total, Category_Encoded
</span></span></code></div></div></pre>
<p data-start="4279" data-end="4319">👉 <strong data-start="4282" data-end="4319">Better features = better learning</strong></p>
<hr data-start="4321" data-end="4324">
<h2 data-start="4326" data-end="4354">6. Step 4: Model Training</h2>
<h3 data-start="4356" data-end="4370">Definition</h3>
<p data-start="4371" data-end="4481">Model training is where an algorithm <strong data-start="4408" data-end="4427">learns patterns</strong> by minimizing prediction error using historical data.</p>
<hr data-start="4483" data-end="4486">
<h3 data-start="4488" data-end="4515">What Happens Internally</h3>
<ol data-start="4516" data-end="4689">
<li data-start="4516" data-end="4556">
<p data-start="4519" data-end="4556">Input features are fed to the model</p>
</li>
<li data-start="4557" data-end="4587">
<p data-start="4560" data-end="4587">Predictions are generated</p>
</li>
<li data-start="4588" data-end="4619">
<p data-start="4591" data-end="4619">Error (loss) is calculated</p>
</li>
<li data-start="4620" data-end="4653">
<p data-start="4623" data-end="4653">Model parameters are updated</p>
</li>
<li data-start="4654" data-end="4689">
<p data-start="4657" data-end="4689">Process repeats multiple times</p>
</li>
</ol>
<hr data-start="4691" data-end="4694">
<h3 data-start="4696" data-end="4726">Example: Salary Prediction</h3>
<pre class="overflow-visible! px-0!" data-start="4727" data-end="4815"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Input: Experience, Skills
Output: Predicted Salary
Loss = Predicted − Actual
</span></span></code></div></div></pre>
<hr data-start="4817" data-end="4820">
<h2 data-start="4822" data-end="4852">7. Step 5: Model Evaluation</h2>
<h3 data-start="4854" data-end="4868">Definition</h3>
<p data-start="4869" data-end="4936">Evaluation measures how well the model performs on <strong data-start="4920" data-end="4935">unseen data</strong>.</p>
<blockquote data-start="4938" data-end="4997">
<p data-start="4940" data-end="4997">A model that memorizes training data fails in production.</p>
</blockquote>
<hr data-start="4999" data-end="5002">
<h3 data-start="5004" data-end="5022">Common Metrics</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Problem Type | Metrics
-- | --
Classification | Accuracy, Precision, Recall
Regression | MAE, RMSE
Ranking | NDCG
NLP | BLEU, ROUGE

</div></div>
<hr data-start="5331" data-end="5334">
<h3 data-start="5336" data-end="5364">Example: Fraud Detection</h3>
<ul data-start="5365" data-end="5441">
<li data-start="5365" data-end="5396">
<p data-start="5367" data-end="5396"><strong data-start="5367" data-end="5382">High recall</strong> is critical</p>
</li>
<li data-start="5397" data-end="5441">
<p data-start="5399" data-end="5441">Missing fraud is worse than false alerts</p>
</li>
</ul>
<hr data-start="5443" data-end="5446">
<h2 data-start="5448" data-end="5472">8. Step 6: Deployment</h2>
<h3 data-start="5474" data-end="5488">Definition</h3>
<p data-start="5489" data-end="5557">Deployment makes the trained model <strong data-start="5524" data-end="5556">available for real-world use</strong>.</p>
<p data-start="5559" data-end="5601">This is where ML meets <strong data-start="5582" data-end="5600">DevOps / MLOps</strong>.</p>
<hr data-start="5603" data-end="5606">
<h3 data-start="5608" data-end="5631">Deployment Patterns</h3>
<ul data-start="5632" data-end="5723">
<li data-start="5632" data-end="5645">
<p data-start="5634" data-end="5645">REST APIs</p>
</li>
<li data-start="5646" data-end="5671">
<p data-start="5648" data-end="5671">Batch prediction jobs</p>
</li>
<li data-start="5672" data-end="5691">
<p data-start="5674" data-end="5691">Edge deployment</p>
</li>
<li data-start="5692" data-end="5723">
<p data-start="5694" data-end="5723">Embedded application models</p>
</li>
</ul>
<hr data-start="5725" data-end="5728">
<h3 data-start="5730" data-end="5746">Example Flow</h3>
<pre class="overflow-visible! px-0!" data-start="5747" data-end="5812"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>User Request → API → ML Model → Prediction → Response
</span></span></code></div></div></pre>
<hr data-start="5814" data-end="5817">
<h2 data-start="5819" data-end="5856">9. Step 7: Monitoring &amp; Retraining</h2>
<h3 data-start="5858" data-end="5888">Why Monitoring is Required</h3>
<p data-start="5889" data-end="5946">Real-world data changes → <strong data-start="5915" data-end="5945">model performance degrades</strong>.</p>
<hr data-start="5948" data-end="5951">
<h3 data-start="5953" data-end="5972">What to Monitor</h3>
<ul data-start="5973" data-end="6064">
<li data-start="5973" data-end="5993">
<p data-start="5975" data-end="5993">Input data drift</p>
</li>
<li data-start="5994" data-end="6019">
<p data-start="5996" data-end="6019">Prediction confidence</p>
</li>
<li data-start="6020" data-end="6039">
<p data-start="6022" data-end="6039">Accuracy trends</p>
</li>
<li data-start="6040" data-end="6064">
<p data-start="6042" data-end="6064">Latency and failures</p>
</li>
</ul>
<hr data-start="6066" data-end="6069">
<h3 data-start="6071" data-end="6094">Retraining Triggers</h3>
<ul data-start="6095" data-end="6170">
<li data-start="6095" data-end="6115">
<p data-start="6097" data-end="6115">Performance drop</p>
</li>
<li data-start="6116" data-end="6137">
<p data-start="6118" data-end="6137">New data patterns</p>
</li>
<li data-start="6138" data-end="6170">
<p data-start="6140" data-end="6170">Business requirement changes</p>
</li>
</ul>
<hr data-start="6172" data-end="6175">
<h1 data-start="6177" data-end="6218">🧠 Large Language Model (LLM) Lifecycle</h1>
<h2 data-start="6220" data-end="6253">10. What is the LLM Lifecycle?</h2>
<h3 data-start="6255" data-end="6269">Definition</h3>
<p data-start="6270" data-end="6330">The <strong data-start="6274" data-end="6291">LLM Lifecycle</strong> defines how large language models are:</p>
<ul data-start="6331" data-end="6429">
<li data-start="6331" data-end="6342">
<p data-start="6333" data-end="6342">Trained</p>
</li>
<li data-start="6343" data-end="6354">
<p data-start="6345" data-end="6354">Adapted</p>
</li>
<li data-start="6355" data-end="6383">
<p data-start="6357" data-end="6383">Augmented with knowledge</p>
</li>
<li data-start="6384" data-end="6403">
<p data-start="6386" data-end="6403">Served to users</p>
</li>
<li data-start="6404" data-end="6429">
<p data-start="6406" data-end="6429">Continuously improved</p>
</li>
</ul>
<hr data-start="6431" data-end="6434">
<h3 data-start="6436" data-end="6475">How LLMs Differ from Traditional ML</h3>
<ul data-start="6476" data-end="6555">
<li data-start="6476" data-end="6493">
<p data-start="6478" data-end="6493">Massive scale</p>
</li>
<li data-start="6494" data-end="6524">
<p data-start="6496" data-end="6524">General-purpose capability</p>
</li>
<li data-start="6525" data-end="6555">
<p data-start="6527" data-end="6555">Language-based interaction</p>
</li>
</ul>
<hr data-start="6557" data-end="6560">
<h2 data-start="6562" data-end="6598">11. High-Level LLM Lifecycle Flow</h2>
<div class="no-scrollbar flex min-h-36 flex-nowrap gap-0.5 overflow-auto sm:gap-1 sm:overflow-hidden xl:min-h-44 mt-1 mb-5 [&amp;:not(:first-child)]:mt-4"><div class="border-token-border-default relative w-32 shrink-0 overflow-hidden rounded-xl border-[0.5px] md:shrink max-h-64 sm:w-[calc((100%-0.5rem)/3)] rounded-s-xl"><button class="relative overflow-hidden h-full w-full"><div><img alt="https://www.researchgate.net/publication/384104029/figure/fig1/AS%3A11431281278440271%401726652225395/Overview-of-Lifecycle-Stages-of-an-LLM-model-31-Life-Cycle-Stages-and-Associated.ppm" referrerpolicy="no-referrer" class="bg-token-main-surface-tertiary m-0 h-full w-full object-cover" src="https://www.researchgate.net/publication/384104029/figure/fig1/AS%3A11431281278440271%401726652225395/Overview-of-Lifecycle-Stages-of-an-LLM-model-31-Life-Cycle-Stages-and-Associated.ppm"></div></button></div><div class="border-token-border-default relative w-32 shrink-0 overflow-hidden rounded-xl border-[0.5px] md:shrink max-h-64 sm:w-[calc((100%-0.5rem)/3)]"><button class="relative overflow-hidden h-full w-full"><div><img alt="https://substackcdn.com/image/fetch/%24s_%21LCQV%21%2Cf_auto%2Cq_auto%3Agood%2Cfl_progressive%3Asteep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcae42815-2e8c-421a-af11-2fd22752a697_560x431.png" referrerpolicy="no-referrer" class="bg-token-main-surface-tertiary m-0 h-full w-full object-cover" src="https://substackcdn.com/image/fetch/%24s_%21LCQV%21%2Cf_auto%2Cq_auto%3Agood%2Cfl_progressive%3Asteep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcae42815-2e8c-421a-af11-2fd22752a697_560x431.png"></div></button></div><div class="border-token-border-default relative w-32 shrink-0 overflow-hidden rounded-xl border-[0.5px] md:shrink max-h-64 sm:w-[calc((100%-0.5rem)/3)] rounded-e-xl"><button class="relative overflow-hidden h-full w-full"><div><img alt="https://images.openai.com/static-rsc-3/e29GmmkEY0cgOZsAnufxLmitXMLQ9zsYJzM69qWPdjjcbFBGxSZkzAbw8gjL97nQ27-L9POSzau1wWpQ5Qe10Uy_WNHmUYvc6cHnSDlNlgU?purpose=fullsize&amp;v=1" referrerpolicy="no-referrer" class="bg-token-main-surface-tertiary m-0 h-full w-full object-cover" src="https://images.openai.com/static-rsc-3/e29GmmkEY0cgOZsAnufxLmitXMLQ9zsYJzM69qWPdjjcbFBGxSZkzAbw8gjL97nQ27-L9POSzau1wWpQ5Qe10Uy_WNHmUYvc6cHnSDlNlgU?purpose=fullsize&amp;v=1"></div></button></div></div>
<pre class="overflow-visible! px-0!" data-start="6642" data-end="6762"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Pretraining
 → Fine-Tuning
 → Retrieval-Augmented Generation (RAG)
 → Inference
 → Monitoring &amp; Optimization
</span></span></code></div></div></pre>
<hr data-start="6764" data-end="6767">
<h2 data-start="6769" data-end="6796">12. Stage 1: Pretraining</h2>
<h3 data-start="6798" data-end="6812">Definition</h3>
<p data-start="6813" data-end="6898">Pretraining teaches the model <strong data-start="6843" data-end="6862">language itself</strong> using massive, unlabeled text data.</p>
<hr data-start="6900" data-end="6903">
<h3 data-start="6905" data-end="6930">What the Model Learns</h3>
<ul data-start="6931" data-end="7017">
<li data-start="6931" data-end="6953">
<p data-start="6933" data-end="6953">Grammar and syntax</p>
</li>
<li data-start="6954" data-end="6974">
<p data-start="6956" data-end="6974">Semantic meaning</p>
</li>
<li data-start="6975" data-end="6994">
<p data-start="6977" data-end="6994">World knowledge</p>
</li>
<li data-start="6995" data-end="7017">
<p data-start="6997" data-end="7017">Reasoning patterns</p>
</li>
</ul>
<hr data-start="7019" data-end="7022">
<h3 data-start="7024" data-end="7035">Example</h3>
<pre class="overflow-visible! px-0!" data-start="7036" data-end="7083"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>"The sun rises in the ___" → "east"
</span></span></code></div></div></pre>
<hr data-start="7085" data-end="7088">
<h3 data-start="7090" data-end="7113">Key Characteristics</h3>
<ul data-start="7114" data-end="7199">
<li data-start="7114" data-end="7137">
<p data-start="7116" data-end="7137">Extremely expensive</p>
</li>
<li data-start="7138" data-end="7162">
<p data-start="7140" data-end="7162">Requires GPUs / TPUs</p>
</li>
<li data-start="7163" data-end="7199">
<p data-start="7165" data-end="7199">Done once by large organizations</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 data-start="7206" data-end="7233">13. Stage 2: Fine-Tuning</h2>
<h3 data-start="7235" data-end="7249">Definition</h3>
<p data-start="7250" data-end="7321">Fine-tuning adapts a pretrained model to a <strong data-start="7293" data-end="7320">specific task or domain</strong>.</p>
<hr data-start="7323" data-end="7326">
<h3 data-start="7328" data-end="7361">Example: Customer Support Bot</h3>
<ul data-start="7362" data-end="7450">
<li data-start="7362" data-end="7399">
<p data-start="7364" data-end="7399"><strong data-start="7364" data-end="7380">Pretraining:</strong> General language</p>
</li>
<li data-start="7400" data-end="7450">
<p data-start="7402" data-end="7450"><strong data-start="7402" data-end="7418">Fine-tuning:</strong> Company tone, FAQs, workflows</p>
</li>
</ul>
<hr data-start="7452" data-end="7455">
<h3 data-start="7457" data-end="7469">Benefits</h3>
<ul data-start="7470" data-end="7537">
<li data-start="7470" data-end="7489">
<p data-start="7472" data-end="7489">Higher accuracy</p>
</li>
<li data-start="7490" data-end="7510">
<p data-start="7492" data-end="7510">Better alignment</p>
</li>
<li data-start="7511" data-end="7537">
<p data-start="7513" data-end="7537">Reduced hallucinations</p>
</li>
</ul>
<hr data-start="7539" data-end="7542">
<h2 data-start="7544" data-end="7596">14. Stage 3: Retrieval-Augmented Generation (RAG)</h2>
<h3 data-start="7598" data-end="7612">Definition</h3>
<p data-start="7613" data-end="7692">RAG combines <strong data-start="7626" data-end="7643">LLM reasoning</strong> with <strong data-start="7649" data-end="7691">external, up-to-date knowledge sources</strong>.</p>
<hr data-start="7694" data-end="7697">
<h3 data-start="7699" data-end="7716">How RAG Works</h3>
<pre class="overflow-visible! px-0!" data-start="7717" data-end="7833"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>User Query
 → Retrieve relevant documents
 → Inject context into prompt
 → LLM generates grounded answer
</span></span></code></div></div></pre>
<hr data-start="7835" data-end="7838">
<h3 data-start="7840" data-end="7851">Example</h3>
<pre class="overflow-visible! px-0!" data-start="7852" data-end="7899"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>"What is our company leave policy?"
</span></span></code></div></div></pre>
<p data-start="7901" data-end="7959">RAG retrieves HR documents and generates a correct answer.</p>
<hr data-start="7961" data-end="7964">
<h3 data-start="7966" data-end="7989">Why RAG is Critical</h3>
<ul data-start="7990" data-end="8055">
<li data-start="7990" data-end="8016">
<p data-start="7992" data-end="8016">No retraining required</p>
</li>
<li data-start="8017" data-end="8035">
<p data-start="8019" data-end="8035">Uses live data</p>
</li>
<li data-start="8036" data-end="8055">
<p data-start="8038" data-end="8055">Enterprise-safe</p>
</li>
</ul>
<hr data-start="8057" data-end="8060">
<h2 data-start="8062" data-end="8087">15. Stage 4: Inference</h2>
<h3 data-start="8089" data-end="8103">Definition</h3>
<p data-start="8104" data-end="8185">Inference is the <strong data-start="8121" data-end="8148">runtime execution phase</strong> where the model generates responses.</p>
<hr data-start="8187" data-end="8190">
<h3 data-start="8192" data-end="8214">Key Considerations</h3>
<ul data-start="8215" data-end="8285">
<li data-start="8215" data-end="8226">
<p data-start="8217" data-end="8226">Latency</p>
</li>
<li data-start="8227" data-end="8247">
<p data-start="8229" data-end="8247">Cost per request</p>
</li>
<li data-start="8248" data-end="8266">
<p data-start="8250" data-end="8266">Context length</p>
</li>
<li data-start="8267" data-end="8285">
<p data-start="8269" data-end="8285">Safety filters</p>
</li>
</ul>
<hr data-start="8287" data-end="8290">
<h2 data-start="8292" data-end="8328">16. Monitoring LLMs in Production</h2>
<h3 data-start="8330" data-end="8349">What to Monitor</h3>
<ul data-start="8350" data-end="8445">
<li data-start="8350" data-end="8372">
<p data-start="8352" data-end="8372">Hallucination rate</p>
</li>
<li data-start="8373" data-end="8395">
<p data-start="8375" data-end="8395">Response relevance</p>
</li>
<li data-start="8396" data-end="8412">
<p data-start="8398" data-end="8412">Bias signals</p>
</li>
<li data-start="8413" data-end="8433">
<p data-start="8415" data-end="8433">Token usage cost</p>
</li>
<li data-start="8434" data-end="8445">
<p data-start="8436" data-end="8445">Latency</p>
</li>
</ul>
<hr data-start="8447" data-end="8450">
<h3 data-start="8452" data-end="8478">Continuous Improvement</h3>
<ul data-start="8479" data-end="8551">
<li data-start="8479" data-end="8496">
<p data-start="8481" data-end="8496">Prompt tuning</p>
</li>
<li data-start="8497" data-end="8517">
<p data-start="8499" data-end="8517">Better retrieval</p>
</li>
<li data-start="8518" data-end="8532">
<p data-start="8520" data-end="8532">Guardrails</p>
</li>
<li data-start="8533" data-end="8551">
<p data-start="8535" data-end="8551">Feedback loops</p>
</li>
</ul>
<hr data-start="8553" data-end="8556">
<h2 data-start="8558" data-end="8597">17. ML vs LLM Lifecycle (Comparison)</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Aspect | Traditional ML | LLM
-- | -- | --
Training | Task-specific | General-purpose
Data | Structured | Unstructured
Updates | Retrain model | Prompt / RAG updates
Cost | Lower | Higher

</div></div>
<hr data-start="8960" data-end="8963">
<h2 data-start="8965" data-end="8996">18. Big Picture Mental Model</h2>
<pre class="overflow-visible! px-0!" data-start="8998" data-end="9149"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>ML Lifecycle
 → Problem → Data → Model → Deployment → Monitoring

LLM Lifecycle
 → Pretraining → Fine-Tuning → RAG → Inference → Monitoring
</span></span></code></div></div></pre>
<hr data-start="9151" data-end="9154">
<h2 data-start="9156" data-end="9189">19. Interview-Ready One-Liners</h2>
<ul data-start="9191" data-end="9463">
<li data-start="9191" data-end="9258">
<p data-start="9193" data-end="9258"><strong data-start="9193" data-end="9210">ML Lifecycle:</strong> End-to-end journey from problem to production</p>
</li>
<li data-start="9259" data-end="9314">
<p data-start="9261" data-end="9314"><strong data-start="9261" data-end="9277">Pretraining:</strong> Teaching the model language itself</p>
</li>
<li data-start="9315" data-end="9362">
<p data-start="9317" data-end="9362"><strong data-start="9317" data-end="9333">Fine-Tuning:</strong> Adapting a model to a task</p>
</li>
<li data-start="9363" data-end="9414">
<p data-start="9365" data-end="9414"><strong data-start="9365" data-end="9373">RAG:</strong> Grounding LLMs with external knowledge</p>
</li>
<li data-start="9415" data-end="9463">
<p data-start="9417" data-end="9463"><strong data-start="9417" data-end="9431">Inference:</strong> Real-time response generation</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>