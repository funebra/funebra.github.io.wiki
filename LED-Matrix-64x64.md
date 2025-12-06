<html>
<body>
<hr>
<h1>🧬 <strong>Funebra Matrix Organisms (v3.1)</strong></h1>
<blockquote>
<p>Every bn-pixel can behave like a <em>cell</em>, capable of state, reproduction, mutation, memory &amp; death.</p>
</blockquote>
<h3>Base Life Rules (Conway-compatible)</h3>
<pre><code class="language-js">function stepLife(){
  const next=[];
  for(let y=0;y&lt;64;y++){
    for(let x=0;x&lt;64;x++){
      let id=y*64+x;
      let neighbors=0;

      for(let dy=-1;dy&lt;=1;dy++){
        for(let dx=-1;dx&lt;=1;dx++){
          if(dx||dy){
            let ny=(y+dy+64)%64;
            let nx=(x+dx+64)%64;
            let nid=ny*64+nx;
            if(state[nid]) neighbors++;
          }
        }
      }

      next[id] = state[id]
        ? (neighbors==2||neighbors==3) // survives
        : (neighbors==3);              // birth
    }
  }
  state = next;
  renderState();
}
</code></pre>
<p><strong>Features:</strong></p>

Trait | Behaviour
-- | --
💠 Birth | 3 illuminated neighbors
🔥 Death | under/over-population
🌀 Mutation | probability + shader offset
🌿 Growth cycle | generations layered w/ color aging




</body>
</html>