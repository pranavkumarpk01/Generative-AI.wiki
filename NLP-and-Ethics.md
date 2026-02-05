🧑‍🏫 Day 2 – Whiteboard Session (Live Notes)

🔗 Whiteboard Link (Day 2):
👉 [Open Day 2 Whiteboard](https://wbd.ms/share/v2/aHR0cHM6Ly93aGl0ZWJvYXJkLm1pY3Jvc29mdC5jb20vYXBpL3YxLjAvd2hpdGVib2FyZHMvcmVkZWVtLzVlODRkZDQyMzFmYzRhYTQ4NTBhZDQ3ZmI0M2E4N2UzX0JCQTcxNzYyLTEyRTAtNDJFMS1CMzI0LTVCMTMxRjQyNEUzRF9lMzhiNjdhNy1hYzVlLTRiYWItYmM3My1iYTAxNzkwZjM0OWQ=)

📌 Note:
This whiteboard contains the conceptual flow and diagrams from the Day 2 session — refer to it while reading the notes below.

<html>
<body>
<!--StartFragment--><h2 data-start="522" data-end="570">1. What is Natural Language Processing (NLP)?</h2>
<h3 data-start="572" data-end="595">Detailed Definition</h3>
<p data-start="596" data-end="806"><strong data-start="596" data-end="633">Natural Language Processing (NLP)</strong> is a branch of Artificial Intelligence that focuses on enabling computers to <strong data-start="711" data-end="774">understand, interpret, process, and generate human language</strong> in a meaningful and useful way.</p>
<p data-start="808" data-end="826">Human language is:</p>
<ul data-start="827" data-end="906">
<li data-start="827" data-end="838">
<p data-start="829" data-end="838">Ambiguous</p>
</li>
<li data-start="839" data-end="858">
<p data-start="841" data-end="858">Context-dependent</p>
</li>
<li data-start="859" data-end="882">
<p data-start="861" data-end="882">Grammatically complex</p>
</li>
<li data-start="883" data-end="906">
<p data-start="885" data-end="906">Culturally influenced</p>
</li>
</ul>
<p data-start="908" data-end="990">NLP bridges the gap between <strong data-start="936" data-end="959">human communication</strong> and <strong data-start="964" data-end="989">machine understanding</strong>.</p>
<blockquote data-start="992" data-end="1077">
<p data-start="994" data-end="1077">NLP allows machines to move from <strong data-start="1027" data-end="1046">data processing</strong> to <strong data-start="1050" data-end="1076">language understanding</strong>.</p>
</blockquote>
<hr data-start="1079" data-end="1082">
<h3 data-start="1084" data-end="1103">Why NLP is Hard</h3>
<ul data-start="1104" data-end="1204">
<li data-start="1104" data-end="1138">
<p data-start="1106" data-end="1138">Same word → different meanings</p>
</li>
<li data-start="1139" data-end="1173">
<p data-start="1141" data-end="1173">Different words → same meaning</p>
</li>
<li data-start="1174" data-end="1204">
<p data-start="1176" data-end="1204">Context changes everything</p>
</li>
</ul>
<p data-start="1206" data-end="1214">Example:</p>
<pre class="overflow-visible! px-0!" data-start="1215" data-end="1243"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>"I saw her duck"
</span></span></code></div></div></pre>
<ul data-start="1245" data-end="1278">
<li data-start="1245" data-end="1260">
<p data-start="1247" data-end="1260">Duck = bird ❓</p>
</li>
<li data-start="1261" data-end="1278">
<p data-start="1263" data-end="1278">Duck = action ❓</p>
</li>
</ul>
<p data-start="1280" data-end="1363">Humans infer meaning naturally.<br data-start="1311" data-end="1314">
Machines need <strong data-start="1328" data-end="1351">explicit techniques</strong> to do this.</p>
<hr data-start="1365" data-end="1368">
<h3 data-start="1370" data-end="1402">Real-World Importance of NLP</h3>
<ul data-start="1403" data-end="1528">
<li data-start="1403" data-end="1419">
<p data-start="1405" data-end="1419">Search engines</p>
</li>
<li data-start="1420" data-end="1445">
<p data-start="1422" data-end="1445">Chatbots and assistants</p>
</li>
<li data-start="1446" data-end="1466">
<p data-start="1448" data-end="1466">Email spam filters</p>
</li>
<li data-start="1467" data-end="1487">
<p data-start="1469" data-end="1487">Sentiment analysis</p>
</li>
<li data-start="1488" data-end="1506">
<p data-start="1490" data-end="1506">Voice assistants</p>
</li>
<li data-start="1507" data-end="1528">
<p data-start="1509" data-end="1528">Translation systems</p>
</li>
</ul>
<hr data-start="1530" data-end="1533">
<h2 data-start="1535" data-end="1576">2. How NLP Works – High-Level Pipeline</h2>
<div class="no-scrollbar flex min-h-36 flex-nowrap gap-0.5 overflow-auto sm:gap-1 sm:overflow-hidden xl:min-h-44 mt-1 mb-5 [&amp;:not(:first-child)]:mt-4"><div class="border-token-border-default relative w-32 shrink-0 overflow-hidden rounded-xl border-[0.5px] md:shrink max-h-64 sm:w-[calc((100%-0.5rem)/3)] rounded-s-xl"><button class="relative overflow-hidden h-full w-full"><div><img alt="https://media.licdn.com/dms/image/v2/D5612AQH-AcQSsJT7Wg/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1722023278165?e=2147483647&amp;t=W9khkDqas5ZQKLvmpUEDf4hA8PB61BDpvfN1ahfcI-M&amp;v=beta" referrerpolicy="no-referrer" class="bg-token-main-surface-tertiary m-0 h-full w-full object-cover" src="https://media.licdn.com/dms/image/v2/D5612AQH-AcQSsJT7Wg/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1722023278165?e=2147483647&amp;t=W9khkDqas5ZQKLvmpUEDf4hA8PB61BDpvfN1ahfcI-M&amp;v=beta"></div></button></div><div class="border-token-border-default relative w-32 shrink-0 overflow-hidden rounded-xl border-[0.5px] md:shrink max-h-64 sm:w-[calc((100%-0.5rem)/3)]"><button class="relative overflow-hidden h-full w-full"><div><img alt="https://miro.medium.com/1%2AVzhvZVKGVGynlsU0AZZQww.jpeg" referrerpolicy="no-referrer" class="bg-token-main-surface-tertiary m-0 h-full w-full object-cover" src="https://miro.medium.com/1%2AVzhvZVKGVGynlsU0AZZQww.jpeg"></div></button></div><div class="border-token-border-default relative w-32 shrink-0 overflow-hidden rounded-xl border-[0.5px] md:shrink max-h-64 sm:w-[calc((100%-0.5rem)/3)] rounded-e-xl"><button class="relative overflow-hidden h-full w-full"><div><img alt="https://miro.medium.com/v2/resize%3Afit%3A1128/1%2AHLQgkMt5-g5WO5VpNuTl_g.jpeg" referrerpolicy="no-referrer" class="bg-token-main-surface-tertiary m-0 h-full w-full object-cover" src="https://miro.medium.com/v2/resize%3Afit%3A1128/1%2AHLQgkMt5-g5WO5VpNuTl_g.jpeg"></div></button></div></div>
<hr data-start="1620" data-end="1623">
<h3 data-start="1625" data-end="1659">NLP Pipeline (Conceptual Flow)</h3>
<pre class="overflow-visible! px-0!" data-start="1661" data-end="1809"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Raw Text
 → Text Cleaning
 → Tokenization
 → Normalization
 → Feature Extraction
 → Model Processing
 → Output (Prediction / Generation)
</span></span></code></div></div></pre>
<p data-start="1811" data-end="1858">Each step reduces ambiguity and adds structure.</p>
<hr data-start="1860" data-end="1863">
<h2 data-start="1865" data-end="1909">3. Text Preprocessing (Foundation of NLP)</h2>
<h3 data-start="1911" data-end="1944">Why Preprocessing is Required</h3>
<p data-start="1945" data-end="1972">Machines do not understand:</p>
<ul data-start="1973" data-end="2002">
<li data-start="1973" data-end="1982">
<p data-start="1975" data-end="1982">Grammar</p>
</li>
<li data-start="1983" data-end="1992">
<p data-start="1985" data-end="1992">Meaning</p>
</li>
<li data-start="1993" data-end="2002">
<p data-start="1995" data-end="2002">Context</p>
</li>
</ul>
<p data-start="2004" data-end="2037">They only understand <strong data-start="2025" data-end="2036">numbers</strong>.</p>
<p data-start="2039" data-end="2083">So text must be <strong data-start="2055" data-end="2082">cleaned and transformed</strong>.</p>
<hr data-start="2085" data-end="2088">
<h3 data-start="2090" data-end="2110">3.1 Tokenization</h3>
<h4 data-start="2112" data-end="2127">Definition</h4>
<p data-start="2128" data-end="2214"><strong data-start="2128" data-end="2144">Tokenization</strong> is the process of breaking text into smaller units called <strong data-start="2203" data-end="2213">tokens</strong>.</p>
<h4 data-start="2216" data-end="2228">Example</h4>
<pre class="overflow-visible! px-0!" data-start="2229" data-end="2319"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Sentence: "I love cloud computing"
Tokens: ["I", "love", "cloud", "computing"]
</span></span></code></div></div></pre>
<p data-start="2321" data-end="2336">Why it matters:</p>
<ul data-start="2337" data-end="2399">
<li data-start="2337" data-end="2369">
<p data-start="2339" data-end="2369">Helps analyze individual words</p>
</li>
<li data-start="2370" data-end="2399">
<p data-start="2372" data-end="2399">Base step for all NLP tasks</p>
</li>
</ul>
<hr data-start="2401" data-end="2404">
<h3 data-start="2406" data-end="2431">3.2 Stop Word Removal</h3>
<h4 data-start="2433" data-end="2448">Definition</h4>
<p data-start="2449" data-end="2503">Stop words are common words that carry little meaning.</p>
<p data-start="2505" data-end="2514">Examples:</p>
<pre class="overflow-visible! px-0!" data-start="2515" data-end="2550"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>is, the, and, a, an, to
</span></span></code></div></div></pre>
<h4 data-start="2552" data-end="2564">Example</h4>
<pre class="overflow-visible! px-0!" data-start="2565" data-end="2647"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Input: "This is a very good course"
Output: ["very", "good", "course"]
</span></span></code></div></div></pre>
<p data-start="2649" data-end="2693">This improves efficiency and signal quality.</p>
<hr data-start="2695" data-end="2698">
<h3 data-start="2700" data-end="2716">3.3 Stemming</h3>
<h4 data-start="2718" data-end="2733">Definition</h4>
<p data-start="2734" data-end="2801">Stemming reduces words to their <strong data-start="2766" data-end="2779">root form</strong> by chopping suffixes.</p>
<h4 data-start="2803" data-end="2815">Example</h4>
<pre class="overflow-visible! px-0!" data-start="2816" data-end="2855"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>running → run
played → play
</span></span></code></div></div></pre>
<p data-start="2857" data-end="2924">⚠️ May produce grammatically incorrect words, but useful for speed.</p>
<hr data-start="2926" data-end="2929">
<h3 data-start="2931" data-end="2952">3.4 Lemmatization</h3>
<h4 data-start="2954" data-end="2969">Definition</h4>
<p data-start="2970" data-end="3052">Lemmatization reduces words to their <strong data-start="3007" data-end="3031">dictionary base form</strong> using grammar rules.</p>
<h4 data-start="3054" data-end="3066">Example</h4>
<pre class="overflow-visible! px-0!" data-start="3067" data-end="3106"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>better → good
running → run
</span></span></code></div></div></pre>
<p data-start="3108" data-end="3173">✔️ More accurate than stemming<br data-start="3138" data-end="3141">
❌ More computationally expensive</p>
<hr data-start="3175" data-end="3178">
<h2 data-start="3180" data-end="3211">4. Feature Extraction in NLP</h2>
<p data-start="3213" data-end="3301">Machines cannot work with raw text.<br data-start="3248" data-end="3251">
Text must be converted into <strong data-start="3279" data-end="3300">numerical vectors</strong>.</p>
<hr data-start="3303" data-end="3306">
<h3 data-start="3308" data-end="3334">4.1 Bag of Words (BoW)</h3>
<h4 data-start="3336" data-end="3348">Concept</h4>
<ul data-start="3349" data-end="3400">
<li data-start="3349" data-end="3372">
<p data-start="3351" data-end="3372">Counts word frequency</p>
</li>
<li data-start="3373" data-end="3400">
<p data-start="3375" data-end="3400">Ignores grammar and order</p>
</li>
</ul>
<h4 data-start="3402" data-end="3414">Example</h4>
<pre class="overflow-visible! px-0!" data-start="3415" data-end="3492"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Sentence: "Cloud is powerful"
Vector: {cloud:1, is:1, powerful:1}
</span></span></code></div></div></pre>
<p data-start="3494" data-end="3505">Limitation:</p>
<ul data-start="3506" data-end="3547">
<li data-start="3506" data-end="3518">
<p data-start="3508" data-end="3518">No context</p>
</li>
<li data-start="3519" data-end="3531">
<p data-start="3521" data-end="3531">No meaning</p>
</li>
<li data-start="3532" data-end="3547">
<p data-start="3534" data-end="3547">Order ignored</p>
</li>
</ul>
<hr data-start="3549" data-end="3552">
<h3 data-start="3554" data-end="3614">4.2 TF-IDF (Term Frequency – Inverse Document Frequency)</h3>
<h4 data-start="3616" data-end="3625">Idea</h4>
<ul data-start="3626" data-end="3701">
<li data-start="3626" data-end="3670">
<p data-start="3628" data-end="3670">Important words appear often in a document</p>
</li>
<li data-start="3671" data-end="3701">
<p data-start="3673" data-end="3701">But not across all documents</p>
</li>
</ul>
<p data-start="3703" data-end="3739">This reduces impact of common words.</p>
<h4 data-start="3741" data-end="3760">Real-World Use</h4>
<ul data-start="3761" data-end="3815">
<li data-start="3761" data-end="3777">
<p data-start="3763" data-end="3777">Search engines</p>
</li>
<li data-start="3778" data-end="3796">
<p data-start="3780" data-end="3796">Document ranking</p>
</li>
<li data-start="3797" data-end="3815">
<p data-start="3799" data-end="3815">Resume screening</p>
</li>
</ul>
<hr data-start="3817" data-end="3820">
<h3 data-start="3822" data-end="3845">4.3 Word Embeddings</h3>
<h4 data-start="3847" data-end="3862">Definition</h4>
<p data-start="3863" data-end="3950">Word embeddings represent words as <strong data-start="3898" data-end="3915">dense vectors</strong> that capture <strong data-start="3929" data-end="3949">semantic meaning</strong>.</p>
<h4 data-start="3952" data-end="3964">Example</h4>
<pre class="overflow-visible! px-0!" data-start="3965" data-end="4003"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>King - Man + Woman ≈ Queen
</span></span></code></div></div></pre>
<p data-start="4005" data-end="4060">Words with similar meanings are closer in vector space.</p>
<hr data-start="4062" data-end="4065">
<h2 data-start="4067" data-end="4106">5. NLP Tasks with Explained Examples</h2>
<hr data-start="4108" data-end="4111">
<h3 data-start="4113" data-end="4140">5.1 Text Classification</h3>
<h4 data-start="4142" data-end="4157">Definition</h4>
<p data-start="4158" data-end="4198">Assigning predefined categories to text.</p>
<h4 data-start="4200" data-end="4228">Example: Spam Detection</h4>
<pre class="overflow-visible! px-0!" data-start="4230" data-end="4289"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Email: "Win a free iPhone now"
Prediction: Spam
</span></span></code></div></div></pre>
<p data-start="4291" data-end="4303">Explanation:</p>
<ul data-start="4304" data-end="4389">
<li data-start="4304" data-end="4332">
<p data-start="4306" data-end="4332">Model learns spam patterns</p>
</li>
<li data-start="4333" data-end="4361">
<p data-start="4335" data-end="4361">Detects suspicious phrases</p>
</li>
<li data-start="4362" data-end="4389">
<p data-start="4364" data-end="4389">Outputs probability score</p>
</li>
</ul>
<hr data-start="4391" data-end="4394">
<h3 data-start="4396" data-end="4422">5.2 Sentiment Analysis</h3>
<h4 data-start="4424" data-end="4439">Definition</h4>
<p data-start="4440" data-end="4475">Determining emotional tone of text.</p>
<h4 data-start="4477" data-end="4489">Example</h4>
<pre class="overflow-visible! px-0!" data-start="4490" data-end="4562"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Review: "The service was extremely slow"
Sentiment: Negative
</span></span></code></div></div></pre>
<p data-start="4564" data-end="4572">Used in:</p>
<ul data-start="4573" data-end="4645">
<li data-start="4573" data-end="4590">
<p data-start="4575" data-end="4590">Product reviews</p>
</li>
<li data-start="4591" data-end="4616">
<p data-start="4593" data-end="4616">Social media monitoring</p>
</li>
<li data-start="4617" data-end="4645">
<p data-start="4619" data-end="4645">Customer feedback analysis</p>
</li>
</ul>
<hr data-start="4647" data-end="4650">
<h3 data-start="4652" data-end="4690">5.3 Named Entity Recognition (NER)</h3>
<h4 data-start="4692" data-end="4707">Definition</h4>
<p data-start="4708" data-end="4768">Identifying important entities like names, locations, dates.</p>
<h4 data-start="4770" data-end="4782">Example</h4>
<pre class="overflow-visible! px-0!" data-start="4783" data-end="4883"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>"Google was founded in California"
Entities:
Google → Organization
California → Location
</span></span></code></div></div></pre>
<p data-start="4885" data-end="4893">Used in:</p>
<ul data-start="4894" data-end="4953">
<li data-start="4894" data-end="4910">
<p data-start="4896" data-end="4910">Resume parsing</p>
</li>
<li data-start="4911" data-end="4936">
<p data-start="4913" data-end="4936">Legal document analysis</p>
</li>
<li data-start="4937" data-end="4953">
<p data-start="4939" data-end="4953">News analytics</p>
</li>
</ul>
<hr data-start="4955" data-end="4958">
<h3 data-start="4960" data-end="4987">5.4 Machine Translation</h3>
<h4 data-start="4989" data-end="5004">Definition</h4>
<p data-start="5005" data-end="5065">Automatically translating text from one language to another.</p>
<h4 data-start="5067" data-end="5079">Example</h4>
<pre class="overflow-visible! px-0!" data-start="5080" data-end="5133"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>English: "Good morning"
French: "Bonjour"
</span></span></code></div></div></pre>
<p data-start="5135" data-end="5182">Modern systems use <strong data-start="5154" data-end="5181">deep learning + context</strong>.</p>
<hr data-start="5184" data-end="5187">
<h3 data-start="5189" data-end="5212">5.5 Text Generation</h3>
<h4 data-start="5214" data-end="5229">Definition</h4>
<p data-start="5230" data-end="5273">Producing human-like text based on prompts.</p>
<h4 data-start="5275" data-end="5287">Example</h4>
<pre class="overflow-visible! px-0!" data-start="5288" data-end="5360"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Prompt: "Explain Docker"
Output: Paragraph explaining Docker
</span></span></code></div></div></pre>
<p data-start="5362" data-end="5370">Used in:</p>
<ul data-start="5371" data-end="5418">
<li data-start="5371" data-end="5381">
<p data-start="5373" data-end="5381">Chatbots</p>
</li>
<li data-start="5382" data-end="5399">
<p data-start="5384" data-end="5399">Code assistants</p>
</li>
<li data-start="5400" data-end="5418">
<p data-start="5402" data-end="5418">Content creation</p>
</li>
</ul>
<hr data-start="5420" data-end="5423">
<h2 data-start="5425" data-end="5444">6. Ethics in NLP</h2>
<h3 data-start="5446" data-end="5467">Why Ethics Matter</h3>
<p data-start="5468" data-end="5494">Language models influence:</p>
<ul data-start="5495" data-end="5541">
<li data-start="5495" data-end="5505">
<p data-start="5497" data-end="5505">Opinions</p>
</li>
<li data-start="5506" data-end="5517">
<p data-start="5508" data-end="5517">Decisions</p>
</li>
<li data-start="5518" data-end="5541">
<p data-start="5520" data-end="5541">Access to information</p>
</li>
</ul>
<p data-start="5543" data-end="5561">Unethical NLP can:</p>
<ul data-start="5562" data-end="5633">
<li data-start="5562" data-end="5585">
<p data-start="5564" data-end="5585">Spread misinformation</p>
</li>
<li data-start="5586" data-end="5609">
<p data-start="5588" data-end="5609">Reinforce stereotypes</p>
</li>
<li data-start="5610" data-end="5633">
<p data-start="5612" data-end="5633">Cause real-world harm</p>
</li>
</ul>
<hr data-start="5635" data-end="5638">
<h3 data-start="5640" data-end="5664">Ethical Risks in NLP</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Risk | Explanation
-- | --
Bias | Model favors certain groups
Hallucination | Generates false information
Manipulation | Influences user behavior
Lack of transparency | Hard to explain decisions

</div></div>
<hr data-start="5884" data-end="5887">
<h2 data-start="5889" data-end="5914">7. Bias in NLP Systems</h2>
<div class="no-scrollbar flex min-h-36 flex-nowrap gap-0.5 overflow-auto sm:gap-1 sm:overflow-hidden xl:min-h-44 mt-1 mb-5 [&amp;:not(:first-child)]:mt-4"><div class="border-token-border-default relative w-32 shrink-0 overflow-hidden rounded-xl border-[0.5px] md:shrink max-h-64 sm:w-[calc((100%-0.5rem)/3)] rounded-s-xl"><button class="relative overflow-hidden h-full w-full"><div><img alt="https://images.openai.com/static-rsc-3/ZlKigxU5xgfWil9BiKNEPUyDOzQBna5Vtfqq30Va0tnHWEUA-QYk_vRO1f9OnKNIXVivwKOS-j3R70s9TblWnrZcQNshJqvrGld6Q4ONxQQ?purpose=fullsize&amp;v=1" referrerpolicy="no-referrer" class="bg-token-main-surface-tertiary m-0 h-full w-full object-cover" src="https://images.openai.com/static-rsc-3/ZlKigxU5xgfWil9BiKNEPUyDOzQBna5Vtfqq30Va0tnHWEUA-QYk_vRO1f9OnKNIXVivwKOS-j3R70s9TblWnrZcQNshJqvrGld6Q4ONxQQ?purpose=fullsize&amp;v=1"></div></button></div><div class="border-token-border-default relative w-32 shrink-0 overflow-hidden rounded-xl border-[0.5px] md:shrink max-h-64 sm:w-[calc((100%-0.5rem)/3)]"><button class="relative overflow-hidden h-full w-full"><div><img alt="https://miro.medium.com/v2/resize%3Afit%3A1400/1%2A54YfaLtedfVSdjdebbHVNQ.jpeg" referrerpolicy="no-referrer" class="bg-token-main-surface-tertiary m-0 h-full w-full object-cover" src="https://miro.medium.com/v2/resize%3Afit%3A1400/1%2A54YfaLtedfVSdjdebbHVNQ.jpeg"></div></button></div><div class="border-token-border-default relative w-32 shrink-0 overflow-hidden rounded-xl border-[0.5px] md:shrink max-h-64 sm:w-[calc((100%-0.5rem)/3)] rounded-e-xl"><button class="relative overflow-hidden h-full w-full"><div><img alt="https://media.licdn.com/dms/image/v2/D5612AQEkCaFCBIiQHw/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1712492665450?e=2147483647&amp;t=ydXlVjv7l6FVLguBtrRke-Qk80JI16f3mDY9xT8gqm8&amp;v=beta" referrerpolicy="no-referrer" class="bg-token-main-surface-tertiary m-0 h-full w-full object-cover" src="https://media.licdn.com/dms/image/v2/D5612AQEkCaFCBIiQHw/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1712492665450?e=2147483647&amp;t=ydXlVjv7l6FVLguBtrRke-Qk80JI16f3mDY9xT8gqm8&amp;v=beta"></div></button></div></div>
<hr data-start="5958" data-end="5961">
<h3 data-start="5963" data-end="5980">What is Bias?</h3>
<p data-start="5981" data-end="6006">Bias occurs when a model:</p>
<ul data-start="6007" data-end="6096">
<li data-start="6007" data-end="6033">
<p data-start="6009" data-end="6033">Produces unfair outcomes</p>
</li>
<li data-start="6034" data-end="6065">
<p data-start="6036" data-end="6065">Favors one group over another</p>
</li>
<li data-start="6066" data-end="6096">
<p data-start="6068" data-end="6096">Reflects societal prejudices</p>
</li>
</ul>
<hr data-start="6098" data-end="6101">
<h3 data-start="6103" data-end="6122">Example of Bias</h3>
<pre class="overflow-visible! px-0!" data-start="6123" data-end="6216"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Input: "Doctor"
Model associates → Male

Input: "Nurse"
Model associates → Female
</span></span></code></div></div></pre>
<p data-start="6218" data-end="6269">This bias comes from <strong data-start="6239" data-end="6256">training data</strong>, not intent.</p>
<hr data-start="6271" data-end="6274">
<h3 data-start="6276" data-end="6293">Types of Bias</h3>
<ul data-start="6294" data-end="6353">
<li data-start="6294" data-end="6307">
<p data-start="6296" data-end="6307">Gender bias</p>
</li>
<li data-start="6308" data-end="6321">
<p data-start="6310" data-end="6321">Racial bias</p>
</li>
<li data-start="6322" data-end="6337">
<p data-start="6324" data-end="6337">Cultural bias</p>
</li>
<li data-start="6338" data-end="6353">
<p data-start="6340" data-end="6353">Language bias</p>
</li>
</ul>
<hr data-start="6355" data-end="6358">
<h2 data-start="6360" data-end="6392">8. Bias Mitigation Techniques</h2>
<h3 data-start="6394" data-end="6423">8.1 Data-Level Mitigation</h3>
<ul data-start="6424" data-end="6497">
<li data-start="6424" data-end="6442">
<p data-start="6426" data-end="6442">Balance datasets</p>
</li>
<li data-start="6443" data-end="6466">
<p data-start="6445" data-end="6466">Remove biased samples</p>
</li>
<li data-start="6467" data-end="6497">
<p data-start="6469" data-end="6497">Include diverse data sources</p>
</li>
</ul>
<hr data-start="6499" data-end="6502">
<h3 data-start="6504" data-end="6534">8.2 Model-Level Mitigation</h3>
<ul data-start="6535" data-end="6618">
<li data-start="6535" data-end="6557">
<p data-start="6537" data-end="6557">Fairness constraints</p>
</li>
<li data-start="6558" data-end="6585">
<p data-start="6560" data-end="6585">Regularization techniques</p>
</li>
<li data-start="6586" data-end="6618">
<p data-start="6588" data-end="6618">Bias-aware training objectives</p>
</li>
</ul>
<hr data-start="6620" data-end="6623">
<h3 data-start="6625" data-end="6659">8.3 Post-Processing Mitigation</h3>
<ul data-start="6660" data-end="6719">
<li data-start="6660" data-end="6676">
<p data-start="6662" data-end="6676">Adjust outputs</p>
</li>
<li data-start="6677" data-end="6695">
<p data-start="6679" data-end="6695">Add human review</p>
</li>
<li data-start="6696" data-end="6719">
<p data-start="6698" data-end="6719">Apply ethical filters</p>
</li>
</ul>
<hr data-start="6721" data-end="6724">
<h2 data-start="6726" data-end="6754">9. Privacy in NLP Systems</h2>
<h3 data-start="6756" data-end="6783">Why Privacy is Critical</h3>
<p data-start="6784" data-end="6809">NLP models often process:</p>
<ul data-start="6810" data-end="6870">
<li data-start="6810" data-end="6818">
<p data-start="6812" data-end="6818">Emails</p>
</li>
<li data-start="6819" data-end="6834">
<p data-start="6821" data-end="6834">Chat messages</p>
</li>
<li data-start="6835" data-end="6852">
<p data-start="6837" data-end="6852">Medical records</p>
</li>
<li data-start="6853" data-end="6870">
<p data-start="6855" data-end="6870">Legal documents</p>
</li>
</ul>
<p data-start="6872" data-end="6899">Mishandling data can cause:</p>
<ul data-start="6900" data-end="6947">
<li data-start="6900" data-end="6918">
<p data-start="6902" data-end="6918">Legal violations</p>
</li>
<li data-start="6919" data-end="6931">
<p data-start="6921" data-end="6931">Data leaks</p>
</li>
<li data-start="6932" data-end="6947">
<p data-start="6934" data-end="6947">Loss of trust</p>
</li>
</ul>
<hr data-start="6949" data-end="6952">
<h3 data-start="6954" data-end="6971">Privacy Risks</h3>
<ul data-start="6972" data-end="7062">
<li data-start="6972" data-end="7004">
<p data-start="6974" data-end="7004">Memorization of sensitive data</p>
</li>
<li data-start="7005" data-end="7032">
<p data-start="7007" data-end="7032">Data leakage in responses</p>
</li>
<li data-start="7033" data-end="7062">
<p data-start="7035" data-end="7062">Training on private content</p>
</li>
</ul>
<hr data-start="7064" data-end="7067">
<h3 data-start="7069" data-end="7085">Example Risk</h3>
<pre class="overflow-visible! px-0!" data-start="7086" data-end="7140"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>Model outputs real phone numbers or emails
</span></span></code></div></div></pre>
<p data-start="7142" data-end="7172">This is a <strong data-start="7152" data-end="7171">privacy failure</strong>.</p>
<hr data-start="7174" data-end="7177">
<h2 data-start="7179" data-end="7217">10. Privacy Preservation Techniques</h2>
<h3 data-start="7219" data-end="7246">10.1 Data Anonymization</h3>
<ul data-start="7247" data-end="7300">
<li data-start="7247" data-end="7261">
<p data-start="7249" data-end="7261">Remove names</p>
</li>
<li data-start="7262" data-end="7272">
<p data-start="7264" data-end="7272">Mask IDs</p>
</li>
<li data-start="7273" data-end="7300">
<p data-start="7275" data-end="7300">Tokenize sensitive fields</p>
</li>
</ul>
<hr data-start="7302" data-end="7305">
<h3 data-start="7307" data-end="7336">10.2 Differential Privacy</h3>
<ul data-start="7337" data-end="7420">
<li data-start="7337" data-end="7359">
<p data-start="7339" data-end="7359">Add controlled noise</p>
</li>
<li data-start="7360" data-end="7389">
<p data-start="7362" data-end="7389">Prevent data reconstruction</p>
</li>
<li data-start="7390" data-end="7420">
<p data-start="7392" data-end="7420">Used in large-scale training</p>
</li>
</ul>
<hr data-start="7422" data-end="7425">
<h3 data-start="7427" data-end="7460">10.3 On-Prem / Private Models</h3>
<ul data-start="7461" data-end="7540">
<li data-start="7461" data-end="7492">
<p data-start="7463" data-end="7492">Keep data inside organization</p>
</li>
<li data-start="7493" data-end="7516">
<p data-start="7495" data-end="7516">No external API calls</p>
</li>
<li data-start="7517" data-end="7540">
<p data-start="7519" data-end="7540">Strong access control</p>
</li>
</ul>
<hr data-start="7542" data-end="7545">
<h2 data-start="7547" data-end="7586">11. Responsible NLP – Best Practices</h2>
<ul data-start="7588" data-end="7711">
<li data-start="7588" data-end="7616">
<p data-start="7590" data-end="7616">Transparent model behavior</p>
</li>
<li data-start="7617" data-end="7643">
<p data-start="7619" data-end="7643">Human-in-the-loop review</p>
</li>
<li data-start="7644" data-end="7664">
<p data-start="7646" data-end="7664">Ethical guidelines</p>
</li>
<li data-start="7665" data-end="7686">
<p data-start="7667" data-end="7686">Regular bias audits</p>
</li>
<li data-start="7687" data-end="7711">
<p data-start="7689" data-end="7711">Clear usage boundaries</p>
</li>
</ul>
<hr data-start="7713" data-end="7716">
<h2 data-start="7718" data-end="7760">12. NLP + Ethics – Real-World Scenarios</h2>
<h3 data-start="7762" data-end="7780">Hiring Systems</h3>
<ul data-start="7781" data-end="7822">
<li data-start="7781" data-end="7822">
<p data-start="7783" data-end="7822">Resume screening must avoid gender bias</p>
</li>
</ul>
<h3 data-start="7824" data-end="7842">Healthcare NLP</h3>
<ul data-start="7843" data-end="7881">
<li data-start="7843" data-end="7881">
<p data-start="7845" data-end="7881">Must protect patient confidentiality</p>
</li>
</ul>
<h3 data-start="7883" data-end="7896">Legal NLP</h3>
<ul data-start="7897" data-end="7938">
<li data-start="7897" data-end="7938">
<p data-start="7899" data-end="7938">Must ensure explainability and fairness</p>
</li>
</ul>
<hr data-start="7940" data-end="7943">
<h2 data-start="7945" data-end="7976">13. Big Picture Mental Model</h2>
<pre class="overflow-visible! px-0!" data-start="7978" data-end="8149"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>NLP
 ├── Text Processing
 ├── Feature Extraction
 ├── Models
 ├── Applications
 └── Responsible AI
      ├── Ethics
      ├── Privacy
      └── Bias Mitigation
</span></span></code></div></div></pre>
<hr data-start="8151" data-end="8154">
<h2 data-start="8156" data-end="8189">14. Interview-Ready One-Liners</h2>
<ul data-start="8191" data-end="8390">
<li data-start="8191" data-end="8250">
<p data-start="8193" data-end="8250"><strong data-start="8193" data-end="8200">NLP</strong>: Teaching machines to understand human language</p>
</li>
<li data-start="8251" data-end="8298">
<p data-start="8253" data-end="8298"><strong data-start="8253" data-end="8261">Bias</strong>: Unfair patterns learned from data</p>
</li>
<li data-start="8299" data-end="8342">
<p data-start="8301" data-end="8342"><strong data-start="8301" data-end="8311">Ethics</strong>: Ensuring responsible AI use</p>
</li>
<li data-start="8343" data-end="8390">
<p data-start="8345" data-end="8390"><strong data-start="8345" data-end="8356">Privacy</strong>: Protecting sensitive user data</p></li></ul><!--EndFragment-->
</body>
</html>