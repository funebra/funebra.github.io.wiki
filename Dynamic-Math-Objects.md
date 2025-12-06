<html>
<body>
<!--StartFragment--><p data-start="251" data-end="414">Dynamic Math Objects are evolving, algorithm-driven geometries within the <strong data-start="325" data-end="352">Funebra Math-Art Engine</strong> — objects that behave like miniature mathematical life-forms.</p>
<p data-start="416" data-end="536">They move, mutate, remember, orbit, and sometimes <em data-start="466" data-end="503">emerge into entirely new structures</em>, as if driven by internal logic.</p>
<hr data-start="538" data-end="541">
<h2 data-start="543" data-end="573">🔥 Defining Characteristics</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Property | Meaning | Example Behavior
-- | -- | --
Autonomy | Object acts without constant input | Self-oscillation, drift
Responsiveness | Reacts to environment | Cursor gravity, audio beats
Mutation | Actively transforms form | Circle → Flower → Torus
Memory | Shape influenced by past state | Trails, history shadows
Emergence | New structure forms from rules | Particle → organism-like growth

</div></div>
<pre class="overflow-visible!" data-start="1018" data-end="1198"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-title class_">Funebra</span></span><span>.</span><span><span class="hljs-title class_">Dynamic</span></span><span>({
  </span><span><span class="hljs-attr">seed</span></span><span>: </span><span><span class="hljs-number">2741</span></span><span>,
  </span><span><span class="hljs-attr">points</span></span><span>: </span><span><span class="hljs-number">96</span></span><span>,
  </span><span><span class="hljs-title function_">evolve</span></span><span>(</span><span><span class="hljs-params">v</span></span><span>){
    </span><span><span class="hljs-variable language_">this</span></span><span>.</span><span><span class="hljs-property">r</span></span><span> += </span><span><span class="hljs-title class_">Math</span></span><span>.</span><span><span class="hljs-title function_">sin</span></span><span>(v/</span><span><span class="hljs-number">20</span></span><span>) * </span><span><span class="hljs-number">2</span></span><span>;   </span><span><span class="hljs-comment">// breathing radius</span></span><span>
    </span><span><span class="hljs-variable language_">this</span></span><span>.</span><span><span class="hljs-property">a</span></span><span> += </span><span><span class="hljs-number">0.02</span></span><span>;                 </span><span><span class="hljs-comment">// rotation</span></span><span>
  }
});
</span></span></code></div></div></pre>
<blockquote data-start="1200" data-end="1273">
<p data-start="1202" data-end="1273">Dynamic objects don’t exist only in space —<br data-start="1245" data-end="1248">
<strong data-start="1250" data-end="1273">they exist in time.</strong></p>
</blockquote>
<hr data-start="1275" data-end="1278">
<h2 data-start="1280" data-end="1302">🧠 Conceptual Model</h2>
<pre class="overflow-visible!" data-start="1304" data-end="1358"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-selector-tag">Input</span></span><span> → (Math Core) → Output
       ↘ Memory ↗
</span></span></code></div></div></pre>
<p data-start="1360" data-end="1431">A Dynamic Object is <strong data-start="1380" data-end="1388">both</strong> what it <em data-start="1397" data-end="1405">is now</em> and what it <em data-start="1418" data-end="1430">was before</em>.</p>
<p data-start="1433" data-end="1484">It grows from frames like a plant grows from cells.</p>
<hr data-start="1486" data-end="1489">
<h2 data-start="1491" data-end="1514">📈 Four Main Classes</h2>
<h3 data-start="1516" data-end="1545">1) <strong data-start="1523" data-end="1545">Oscillator Objects</strong></h3>
<p data-start="1546" data-end="1625">Breathing forms, smooth like waves.<br data-start="1581" data-end="1584">
Perfect for rhythmic math-life behaviors.</p>
<pre class="overflow-visible!" data-start="1627" data-end="1665"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">radius</span></span><span> = base + sin(t * φ) * Δ
</span></span></code></div></div></pre>
<h3 data-start="1667" data-end="1697">2) <strong data-start="1674" data-end="1697">Morphing Structures</strong></h3>
<p data-start="1698" data-end="1749">Shapes that inherit parameters from previous forms.</p>
<p data-start="1751" data-end="1775">Example evolution chain:</p>
<pre class="overflow-visible!" data-start="1777" data-end="1828"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">Circle</span></span><span> → </span><span><span class="hljs-built_in">Triangle</span></span><span> → </span><span><span class="hljs-built_in">Star</span></span><span> → </span><span><span class="hljs-variable">Flower</span></span><span> → </span><span><span class="hljs-variable">Unknown</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1830" data-end="1861">3) <strong data-start="1837" data-end="1861">Emitters &amp; Streamers</strong></h3>
<p data-start="1862" data-end="1950">These <em data-start="1868" data-end="1880">give birth</em> to new bn-points.<br data-start="1898" data-end="1901">
They can leave trails, sparks, falling particles.</p>
<pre class="overflow-visible!" data-start="1952" data-end="1988"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">if</span></span><span>(t % </span><span><span class="hljs-number">6</span></span><span> == </span><span><span class="hljs-number">0</span></span><span>) </span><span><span class="hljs-built_in">spawnPoint</span></span><span>();
</span></span></code></div></div></pre>
<h3 data-start="1990" data-end="2014">4) <strong data-start="1997" data-end="2014">Self-Orbitals</strong></h3>
<p data-start="2015" data-end="2057">Orbit-in-orbit — fractal celestial bodies.</p>
<pre class="overflow-visible!" data-start="2059" data-end="2126"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>planet rotates center
moon rotates planet
ring rotates moon
</span></span></code></div></div></pre>
<blockquote data-start="2128" data-end="2170">
<p data-start="2130" data-end="2170">Systems like these mimic solar dynamics.</p></blockquote><!--EndFragment-->
</body>
</html>