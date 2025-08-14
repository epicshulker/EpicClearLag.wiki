
<html>
<body>
<!--StartFragment--><h1 data-start="143" data-end="177"><strong data-start="145" data-end="175">EpicClearLag Documentation</strong></h1>
<h2 data-start="179" data-end="195">📌 Overview</h2>
<p data-start="196" data-end="444">EpicClearLag is a lightweight Minecraft performance plugin designed to automatically remove lag-causing entities, provide manual clearing commands, and let you monitor server TPS in real-time. It is fully configurable to suit your server’s needs.</p>
<hr data-start="446" data-end="449">
<h2 data-start="451" data-end="466">⚡ Features</h2>
<ul data-start="467" data-end="817">
<li data-start="467" data-end="540">
<p data-start="469" data-end="540">Automatic scheduled clearing of dropped items, mobs, and projectiles.</p>
</li>
<li data-start="541" data-end="578">
<p data-start="543" data-end="578">Manual clearing with <code data-start="564" data-end="575">/clearlag</code>.</p>
</li>
<li data-start="579" data-end="610">
<p data-start="581" data-end="610">TPS monitoring with <code data-start="601" data-end="607">/tps</code>.</p>
</li>
<li data-start="611" data-end="648">
<p data-start="613" data-end="648">Warning messages before clearing.</p>
</li>
<li data-start="649" data-end="714">
<p data-start="651" data-end="714">Entity exemption list (e.g., Ender Dragon, Wither, Shulkers).</p>
</li>
<li data-start="715" data-end="768">
<p data-start="717" data-end="768">Instant config reloading with <code data-start="747" data-end="765">/clearlag reload</code>.</p>
</li>
<li data-start="769" data-end="817">
<p data-start="771" data-end="817">Fully customizable messages in <code data-start="802" data-end="814">config.yml</code>.</p>
</li>
</ul>
<hr data-start="819" data-end="822">
<h2 data-start="824" data-end="844">📥 Installation</h2>
<ol data-start="845" data-end="1084">
<li data-start="845" data-end="899">
<p data-start="848" data-end="899">Download the latest <strong data-start="868" data-end="884">EpicClearLag</strong> <code data-start="885" data-end="891">.jar</code> file.</p>
</li>
<li data-start="900" data-end="948">
<p data-start="903" data-end="948">Place it in your server’s <code data-start="929" data-end="938">plugins</code> folder.</p>
</li>
<li data-start="949" data-end="973">
<p data-start="952" data-end="973">Restart the server.</p>
</li>
<li data-start="974" data-end="1019">
<p data-start="977" data-end="1019">Edit <code data-start="982" data-end="994">config.yml</code> to customize settings.</p>
</li>
<li data-start="1020" data-end="1084">
<p data-start="1023" data-end="1084">Use <code data-start="1027" data-end="1045">/clearlag reload</code> to apply changes without restarting.</p>
</li>
</ol>
<hr data-start="1086" data-end="1089">
<h2 data-start="1091" data-end="1107">📜 Commands</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Command | Description | Permission
-- | -- | --
/clearlag | Instantly clears entities. | epicclearlag.clearlag
/tps | Displays server TPS. | epicclearlag.tps
/clearlag reload | Reloads configuration. | epicclearlag.reload

</div></div>
<hr data-start="2082" data-end="2085">
<h2 data-start="2087" data-end="2122">⚙ Configuration (<code data-start="2107" data-end="2119">config.yml</code>)</h2>
<pre class="overflow-visible!" data-start="2124" data-end="2499"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yaml"><span><span><span class="hljs-comment"># Time between automatic clears (in seconds)</span></span><span>
</span><span><span class="hljs-attr">clear-interval:</span></span><span> </span><span><span class="hljs-number">300</span></span><span>

</span><span><span class="hljs-comment"># Show warning before clearing</span></span><span>
</span><span><span class="hljs-attr">warning-enabled:</span></span><span> </span><span><span class="hljs-literal">true</span></span><span>
</span><span><span class="hljs-attr">warning-time:</span></span><span> </span><span><span class="hljs-number">10</span></span><span>
</span><span><span class="hljs-attr">warning-message:</span></span><span> </span><span><span class="hljs-string">"&amp;cClearing all entities in {time} seconds!"</span></span><span>

</span><span><span class="hljs-comment"># Message after clearing</span></span><span>
</span><span><span class="hljs-attr">clear-message:</span></span><span> </span><span><span class="hljs-string">"&amp;aCleared {count} entities!"</span></span><span>

</span><span><span class="hljs-comment"># Entities to ignore during clearing</span></span><span>
</span><span><span class="hljs-attr">exempt-entities:</span></span><span>
  </span><span><span class="hljs-bullet">-</span></span><span> </span><span><span class="hljs-string">ENDER_DRAGON</span></span><span>
  </span><span><span class="hljs-bullet">-</span></span><span> </span><span><span class="hljs-string">WITHER</span></span><span>
  </span><span><span class="hljs-bullet">-</span></span><span> </span><span><span class="hljs-string">SHULKER</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2501" data-end="2504">
<h2 data-start="2506" data-end="2518">💡 Tips</h2>
<ul data-start="2519" data-end="2725">
<li data-start="2519" data-end="2609">
<p data-start="2521" data-end="2609">Keep <code data-start="2526" data-end="2542">clear-interval</code> above 120 seconds to avoid removing needed entities too quickly.</p>
</li>
<li data-start="2610" data-end="2672">
<p data-start="2612" data-end="2672">Use <code data-start="2616" data-end="2633">exempt-entities</code> to protect important mobs or bosses.</p>
</li>
<li data-start="2673" data-end="2725">
<p data-start="2675" data-end="2725">Customize messages to match your server’s theme.</p>
</li>
</ul>
<hr data-start="2727" data-end="2730">
<h2 data-start="2732" data-end="2747">📄 License</h2>
<p data-start="2748" data-end="2876">This plugin is <strong data-start="2763" data-end="2787">proprietary software</strong>. You may use it freely but may not modify, decompile, or redistribute the source code.</p><!--EndFragment-->
</body>
</html>