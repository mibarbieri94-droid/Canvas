---
marp: true
theme: default
paginate: true
math: mathjax
style: |
  section {
    background-color: #fafafa;
    color: #1e293b;
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    font-size: 25px;
    padding: 52px 64px;
    justify-content: flex-start;
  }
  section.lead {
    justify-content: center;
    text-align: center;
  }
  h1 {
    color: #0f172a;
    font-size: 2.1em;
    font-weight: 700;
    letter-spacing: -0.02em;
    margin-bottom: 0.25em;
  }
  h2 {
    color: #0f172a;
    font-size: 1.45em;
    font-weight: 700;
    letter-spacing: -0.01em;
    border-bottom: 2px solid #e2e8f0;
    padding-bottom: 10px;
    margin-top: 0;
    margin-bottom: 24px;
  }
  strong {
    color: #2563eb;
  }
  .subtitle {
    color: #64748b;
    font-size: 1.05em;
    margin-top: 0;
  }
  .box {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-left: 4px solid #2563eb;
    border-radius: 8px;
    padding: 16px 22px;
    margin: 16px 0;
  }
  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
    align-items: start;
  }
  .grid-3 {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 18px;
  }
  .card {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 10px;
    padding: 18px;
  }
  .muted {
    color: #64748b;
    font-size: 0.85em;
  }
  .tag {
    display: inline-block;
    background: #eff6ff;
    color: #2563eb;
    font-size: 0.72em;
    font-weight: 600;
    padding: 4px 10px;
    border-radius: 999px;
    margin-bottom: 10px;
    text-transform: uppercase;
    letter-spacing: 0.04em;
  }
  /* Componenti interattive */
  .interactive-panel {
    background: #ffffff;
    border: 1px solid #cbd5e1;
    border-radius: 10px;
    padding: 16px 20px;
    font-size: 0.78em;
  }
  .ctrl-row {
    display: flex;
    align-items: center;
    gap: 12px;
    margin: 8px 0;
  }
  .ctrl-row label {
    min-width: 125px;
    font-weight: 600;
    color: #334155;
  }
  .ctrl-row input[type="range"] {
    flex: 1;
    accent-color: #2563eb;
    cursor: pointer;
  }
  .val-pill {
    min-width: 78px;
    text-align: right;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-weight: 600;
    color: #0f172a;
  }
  .btn {
    background: #2563eb;
    color: #ffffff;
    border: none;
    border-radius: 6px;
    padding: 7px 14px;
    font-size: 0.92em;
    font-weight: 600;
    cursor: pointer;
  }
  .btn.secondary {
    background: #e2e8f0;
    color: #1e293b;
  }
  .btn:hover {
    opacity: 0.9;
  }
  .quiz-opt {
    display: block;
    width: 100%;
    text-align: left;
    background: #f8fafc;
    border: 1px solid #cbd5e1;
    border-radius: 6px;
    padding: 8px 12px;
    margin: 6px 0;
    cursor: pointer;
    font-size: 0.92em;
    color: #1e293b;
  }
  .quiz-opt:hover {
    background: #eff6ff;
    border-color: #93c5fd;
  }
  .quiz-opt.correct {
    background: #dcfce7;
    border-color: #16a34a;
    color: #14532d;
    font-weight: 600;
  }
  .quiz-opt.wrong {
    background: #fee2e2;
    border-color: #dc2626;
    color: #7f1d1d;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.85em;
  }
  th, td {
    border-bottom: 1px solid #e2e8f0;
    padding: 10px 12px;
    text-align: left;
  }
  th {
    color: #475569;
    font-weight: 600;
  }
---

<!-- _class: lead -->
<!-- _paginate: false -->

<span class="tag">Fisica · Classe Seconda Liceo</span>

# L'Accelerazione
### Come cambia la velocità nel tempo

<p class="subtitle">Partenze, frenate, grafici e leggi del moto rettilineo</p>

---

## 1. Dal moto uniforme al moto vario

Nel **moto rettilineo uniforme (MRU)** la velocità è **costante**:

- In intervalli di tempo uguali si percorrono distanze uguali.
- Nella realtà, però, quasi nessun moto ha velocità costante:
  - Un'auto **parte** al semaforo (la velocità aumenta).
  - Un ciclista **frena** prima di uno stop (la velocità diminuisce).
  - Un sasso **cade** verso terra sempre più velocemente.

<div class="box">
Per descrivere <strong>quanto rapidamente cambia la velocità</strong> introduciamo una nuova grandezza: l'<strong>accelerazione</strong>.
</div>

---

## 2. L'accelerazione media

Consideriamo un corpo che all'istante $t_1$ ha velocità $v_1$ e all'istante $t_2$ ha velocità $v_2$.

$$a_m = \frac{\Delta v}{\Delta t} = \frac{v_2 - v_1}{t_2 - t_1}$$

<div class="grid-2">
<div class="card">
<strong>$\Delta v = v_2 - v_1$</strong><br>
<span class="muted">Variazione di velocità (in $\text{m/s}$)</span>
</div>
<div class="card">
<strong>$\Delta t = t_2 - t_1$</strong><br>
<span class="muted">Intervallo di tempo (in $\text{s}$)</span>
</div>
</div>

L'accelerazione media indica **di quanto varia la velocità, in media, ogni secondo**.

---

## 3. Unità di misura e significato fisico

Nel Sistema Internazionale (SI) l'accelerazione si misura in:

$$[a] = \frac{\text{m/s}}{\text{s}} = \frac{\text{m}}{\text{s}^2}$$

<div class="box">
<strong>Cosa significa $a = 3\ \text{m/s}^2$?</strong><br>
Vuol dire che la velocità del corpo aumenta di <strong>$3\ \text{m/s}$ ogni secondo</strong>.
</div>

**Promemoria rapido per gli esercizi:**
Per passare da $\text{km/h}$ a $\text{m/s}$ si divide per **$3{,}6$**:

$$\text{esempio: } 72\ \text{km/h} = \frac{72}{3{,}6} = 20\ \text{m/s}$$

---

## 4. Il segno dell'accelerazione

L'accelerazione può essere **positiva**, **negativa** o **nulla**:

<div class="grid-3">
<div class="card">
<strong>$a > 0$</strong><br>
<span class="muted">La velocità aumenta nel verso positivo del moto.</span>
</div>
<div class="card">
<strong>$a = 0$</strong><br>
<span class="muted">La velocità non cambia (moto uniforme o corpo fermo).</span>
</div>
<div class="card">
<strong>$a < 0$</strong><br>
<span class="muted">La velocità diminuisce rispetto al verso positivo (<em>decelerazione</em> se $v > 0$).</span>
</div>
</div>

<p class="muted" style="margin-top: 20px;">
Attenzione: il segno dipende sempre dal <strong>sistema di riferimento</strong> scelto (verso positivo dell'asse).
</p>

---

## 5. Il grafico velocità-tempo ($v$-$t$)

Nel grafico $v$-$t$, l'accelerazione media tra $t_1$ e $t_2$ è la **pendenza della retta secante** tra i due punti.

<div class="interactive-panel" id="slope-app">
  <div class="grid-2" style="align-items: center;">
    <div>
      <svg id="slope-svg" viewBox="0 0 380 220" style="width:100%; height:auto; background:#f8fafc; border-radius:8px; border:1px solid #e2e8f0;"></svg>
    </div>
    <div>
      <div class="ctrl-row">
        <label for="s-t1">Istante $t_1$:</label>
        <input id="s-t1" type="range" min="0" max="5" step="0.5" value="1">
        <span class="val-pill" id="s-t1-val">1.0 s</span>
      </div>
      <div class="ctrl-row">
        <label for="s-t2">Istante $t_2$:</label>
        <input id="s-t2" type="range" min="1" max="6" step="0.5" value="5">
        <span class="val-pill" id="s-t2-val">5.0 s</span>
      </div>
      <div class="box" style="margin:12px 0 0 0; padding:12px 14px;">
        <div>$\Delta t$ = <strong id="s-dt">4.0 s</strong> &nbsp;|&nbsp; $\Delta v$ = <strong id="s-dv">12.0 m/s</strong></div>
        <div style="margin-top:6px;">Accelerazione media: <strong id="s-am">3.00 m/s²</strong></div>
      </div>
      <p class="muted" style="margin-top:8px;">Avvicinando $t_2$ a $t_1$, la secante tende alla tangente (<strong>accelerazione istantanea</strong>).</p>
    </div>
  </div>
</div>

<script>
(function() {
  const svg = document.getElementById('slope-svg');
  const t1In = document.getElementById('s-t1');
  const t2In = document.getElementById('s-t2');
  const t1Val = document.getElementById('s-t1-val');
  const t2Val = document.getElementById('s-t2-val');
  const dtEl = document.getElementById('s-dt');
  const dvEl = document.getElementById('s-dv');
  const amEl = document.getElementById('s-am');

  // Curva di esempio: v(t) = 2 + 0.5 * t^2 (moto con accelerazione crescente)
  function vFunc(t) { return 2 + 0.5 * t * t; }

  const padL = 42, padB = 30, padT = 18, padR = 18;
  const W = 380, H = 220;
  const maxT = 6.5, maxV = 22;
  const mapX = t => padL + (t / maxT) * (W - padL - padR);
  const mapY = v => (H - padB) - (v / maxV) * (H - padT - padB);

  function render() {
    let t1 = parseFloat(t1In.value);
    let t2 = parseFloat(t2In.value);
    if (t2 <= t1) {
      t2 = Math.min(6, t1 + 0.5);
      t2In.value = t2;
    }
    const v1 = vFunc(t1), v2 = vFunc(t2);
    const dt = t2 - t1, dv = v2 - v1, am = dv / dt;

    t1Val.textContent = t1.toFixed(1) + ' s';
    t2Val.textContent = t2.toFixed(1) + ' s';
    dtEl.textContent = dt.toFixed(1) + ' s';
    dvEl.textContent = dv.toFixed(1) + ' m/s';
    amEl.textContent = am.toFixed(2) + ' m/s²';

    let pathD = '';
    for (let t = 0; t <= 6.2; t += 0.1) {
      pathD += (t === 0 ? 'M' : 'L') + mapX(t).toFixed(1) + ',' + mapY(vFunc(t)).toFixed(1) + ' ';
    }

    const x1 = mapX(t1), y1 = mapY(v1);
    const x2 = mapX(t2), y2 = mapY(v2);

    svg.innerHTML = `
      <line x1="${padL}" y1="${H-padB}" x2="${W-padR}" y2="${H-padB}" stroke="#64748b" stroke-width="1.5"/>
      <line x1="${padL}" y1="${padT}" x2="${padL}" y2="${H-padB}" stroke="#64748b" stroke-width="1.5"/>
      <text x="${W-padR-8}" y="${H-10}" font-size="11" fill="#475569">t (s)</text>
      <text x="8" y="${padT+8}" font-size="11" fill="#475569">v (m/s)</text>
      <path d="${pathD}" fill="none" stroke="#94a3b8" stroke-width="2.5"/>
      <line x1="${x1}" y1="${y1}" x2="${x2}" y2="${y1}" stroke="#cbd5e1" stroke-dasharray="4 3" stroke-width="1.5"/>
      <line x1="${x2}" y1="${y1}" x2="${x2}" y2="${y2}" stroke="#cbd5e1" stroke-dasharray="4 3" stroke-width="1.5"/>
      <line x1="${x1}" y1="${y1}" x2="${x2}" y2="${y2}" stroke="#2563eb" stroke-width="2.5"/>
      <circle cx="${x1}" cy="${y1}" r="5" fill="#2563eb"/>
      <circle cx="${x2}" cy="${y2}" r="5" fill="#2563eb"/>
      <text x="${(x1+x2)/2}" y="${y1+14}" font-size="10" fill="#64748b" text-anchor="middle">Δt</text>
      <text x="${x2+6}" y="${(y1+y2)/2}" font-size="10" fill="#64748b">Δv</text>
    `;
  }
  t1In.addEventListener('input', render);
  t2In.addEventListener('input', render);
  render();
})();
</script>

---

## 6. Moto rettilineo uniformemente accelerato (MRUA)

Quando l'accelerazione è **costante** nel tempo ($a_m = a$), la velocità varia in modo lineare:

$$v(t) = v_0 + a \cdot t$$

- $v_0$ = velocità iniziale (all'istante $t = 0$)
- $a$ = accelerazione costante
- $t$ = istante di tempo considerato

Nel grafico $v$-$t$, questa legge rappresenta **una retta** di pendenza $a$ e intercetta $v_0$.

---

## 7. Simulatore interattivo del MRUA

Modifica $v_0$ e $a$ e premi **Play** per osservare il moto e il grafico $v(t)$ in tempo reale.

<div class="interactive-panel" id="sim-app">
  <div class="grid-2" style="align-items:center;">
    <div>
      <div class="ctrl-row">
        <label for="sim-v0">Velocità $v_0$:</label>
        <input id="sim-v0" type="range" min="-10" max="20" step="1" value="4">
        <span class="val-pill" id="sim-v0-val">4 m/s</span>
      </div>
      <div class="ctrl-row">
        <label for="sim-a">Accelerazione $a$:</label>
        <input id="sim-a" type="range" min="-5" max="5" step="0.5" value="2">
        <span class="val-pill" id="sim-a-val">2.0 m/s²</span>
      </div>
      <div style="margin: 12px 0; display:flex; gap:10px; align-items:center;">
        <button class="btn" id="sim-play">Play</button>
        <button class="btn secondary" id="sim-reset">Reset</button>
        <span class="muted" id="sim-readout" style="margin-left:auto; font-family:monospace;">t=0.0s | v=4.0m/s | s=0.0m</span>
      </div>
      <svg id="sim-track" viewBox="0 0 380 65" style="width:100%; background:#f8fafc; border:1px solid #e2e8f0; border-radius:8px;"></svg>
    </div>
    <div>
      <svg id="sim-graph" viewBox="0 0 360 205" style="width:100%; background:#f8fafc; border:1px solid #e2e8f0; border-radius:8px;"></svg>
    </div>
  </div>
</div>

<script>
(function() {
  const v0In = document.getElementById('sim-v0');
  const aIn = document.getElementById('sim-a');
  const v0Val = document.getElementById('sim-v0-val');
  const aVal = document.getElementById('sim-a-val');
  const playBtn = document.getElementById('sim-play');
  const resetBtn = document.getElementById('sim-reset');
  const readout = document.getElementById('sim-readout');
  const trackSvg = document.getElementById('sim-track');
  const graphSvg = document.getElementById('sim-graph');

  let t = 0, playing = false, rafId = null, lastTs = null;
  const maxT = 6;

  function getParams() {
    return { v0: parseFloat(v0In.value), a: parseFloat(aIn.value) };
  }

  function draw() {
    const { v0, a } = getParams();
    v0Val.textContent = v0 + ' m/s';
    aVal.textContent = a.toFixed(1) + ' m/s²';

    const v = v0 + a * t;
    const s = v0 * t + 0.5 * a * t * t;
    readout.textContent = `t=${t.toFixed(1)}s | v=${v.toFixed(1)}m/s | s=${s.toFixed(1)}m`;

    // Pista: s da -30 a +120 m
    const mapTrackX = pos => 24 + ((pos + 30) / 150) * 332;
    const cx = Math.max(16, Math.min(364, mapTrackX(s)));
    const zeroX = mapTrackX(0);
    trackSvg.innerHTML = `
      <line x1="16" y1="42" x2="364" y2="42" stroke="#94a3b8" stroke-width="2"/>
      <line x1="${zeroX}" y1="34" x2="${zeroX}" y2="50" stroke="#64748b" stroke-width="1.5"/>
      <text x="${zeroX}" y="60" font-size="9" fill="#64748b" text-anchor="middle">0 m</text>
      <rect x="${cx-12}" y="22" width="24" height="16" rx="4" fill="#2563eb"/>
      <circle cx="${cx-7}" cy="40" r="3.5" fill="#0f172a"/>
      <circle cx="${cx+7}" cy="40" r="3.5" fill="#0f172a"/>
    `;

    // Grafico v(t): t in [0, 6], v in [-20, 40]
    const pL = 38, pR = 14, pT = 16, pB = 26, W = 360, H = 205;
    const mx = tt => pL + (tt / maxT) * (W - pL - pR);
    const my = vv => (H - pB) - ((vv + 20) / 60) * (H - pT - pB);
    const yZero = my(0);

    const xEnd = mx(t), yStart = my(v0), yEnd = my(v);
    const xFull = mx(maxT), yFull = my(v0 + a * maxT);

    graphSvg.innerHTML = `
      <line x1="${pL}" y1="${yZero}" x2="${W-pR}" y2="${yZero}" stroke="#94a3b8" stroke-width="1.2"/>
      <line x1="${pL}" y1="${pT}" x2="${pL}" y2="${H-pB}" stroke="#64748b" stroke-width="1.5"/>
      <text x="${W-pR-4}" y="${yZero-5}" font-size="10" fill="#475569" text-anchor="end">t (s)</text>
      <text x="6" y="${pT+8}" font-size="10" fill="#475569">v</text>
      <line x1="${mx(0)}" y1="${yStart}" x2="${xFull}" y2="${yFull}" stroke="#cbd5e1" stroke-dasharray="4 3" stroke-width="1.5"/>
      <line x1="${mx(0)}" y1="${yStart}" x2="${xEnd}" y2="${yEnd}" stroke="#2563eb" stroke-width="2.5"/>
      <circle cx="${xEnd}" cy="${yEnd}" r="4.5" fill="#2563eb"/>
    `;
  }

  function step(ts) {
    if (!playing) return;
    if (lastTs !== null) {
      t += (ts - lastTs) / 1000;
      if (t >= maxT) {
        t = maxT;
        playing = false;
        playBtn.textContent = 'Play';
      }
    }
    lastTs = ts;
    draw();
    if (playing) rafId = requestAnimationFrame(step);
  }

  playBtn.addEventListener('click', () => {
    if (t >= maxT) t = 0;
    playing = !playing;
    playBtn.textContent = playing ? 'Pausa' : 'Play';
    lastTs = null;
    if (playing) rafId = requestAnimationFrame(step);
  });

  resetBtn.addEventListener('click', () => {
    playing = false;
    if (rafId) cancelAnimationFrame(rafId);
    t = 0;
    playBtn.textContent = 'Play';
    draw();
  });

  [v0In, aIn].forEach(el => el.addEventListener('input', () => {
    if (!playing) draw();
  }));

  draw();
})();
</script>

---

## 8. Legge oraria del MRUA

Nel grafico $v$-$t$, lo **spazio percorso** $\Delta s$ corrisponde all'**area** compresa tra la retta e l'asse dei tempi (un trapezio o un triangolo + rettangolo):

$$s(t) = s_0 + v_0 t + \frac{1}{2} a t^2$$

<div class="grid-2">
<div class="box">
<strong>Se il corpo parte da fermo ($v_0 = 0$, $s_0 = 0$):</strong>
$$s(t) = \frac{1}{2} a t^2$$
</div>
<div class="card">
<strong>Forma grafica:</strong><br>
<span class="muted">Nel piano $s$-$t$, la legge oraria del MRUA è una <strong>parabola</strong> (non più una retta).</span>
</div>
</div>

---

## 9. Un caso reale: la caduta libera

In assenza di aria, tutti i corpi vicino alla superficie terrestre cadono con la stessa accelerazione costante, chiamata **accelerazione di gravità**:

$$g \approx 9{,}81\ \text{m/s}^2$$

<div class="box">
<strong>Significato:</strong> un oggetto lasciato cadere da fermo aumenta la propria velocità di circa <strong>$9{,}8\ \text{m/s}$</strong> (quasi $35\ \text{km/h}$) ogni secondo di caduta!
</div>

- Scegliendo l'asse verticale verso il basso: $v(t) = g \cdot t$ e $s(t) = \frac{1}{2} g t^2$.
- Scegliendo l'asse verso l'alto: $a = -g$.

---

## 10. Mini-verifica interattiva

Metti alla prova quello che abbiamo visto finora (clicca su una risposta):

<div class="interactive-panel" id="quiz-app">
  <div class="grid-2">
    <div>
      <p style="margin-top:0;"><strong>1.</strong> Un'auto passa da $0$ a $20\ \text{m/s}$ in $4\ \text{s}$. Quanto vale $a_m$?</p>
      <button class="quiz-opt" data-q="1" data-ok="0">$80\ \text{m/s}^2$</button>
      <button class="quiz-opt" data-q="1" data-ok="1">$5\ \text{m/s}^2$</button>
      <button class="quiz-opt" data-q="1" data-ok="0">$0{,}2\ \text{m/s}^2$</button>
      <p class="muted" id="q1-fb" style="min-height:1.4em; margin-bottom:0;"></p>
    </div>
    <div>
      <p style="margin-top:0;"><strong>2.</strong> Nel grafico $v$-$t$, una retta inclinata verso il basso indica:</p>
      <button class="quiz-opt" data-q="2" data-ok="0">Velocità costante</button>
      <button class="quiz-opt" data-q="2" data-ok="1">Accelerazione negativa ($a < 0$)</button>
      <button class="quiz-opt" data-q="2" data-ok="0">Corpo fermo</button>
      <p class="muted" id="q2-fb" style="min-height:1.4em; margin-bottom:0;"></p>
    </div>
  </div>
  <div style="margin-top:10px; border-top:1px solid #e2e8f0; padding-top:10px;">
    <p style="margin:0 0 6px 0;"><strong>3.</strong> Un sasso parte da fermo e cade per $2\ \text{s}$ ($g \approx 10\ \text{m/s}^2$). Quanta strada percorre?</p>
    <div style="display:flex; gap:10px;">
      <button class="quiz-opt" data-q="3" data-ok="0" style="margin:0;">$10\ \text{m}$</button>
      <button class="quiz-opt" data-q="3" data-ok="1" style="margin:0;">$20\ \text{m}$</button>
      <button class="quiz-opt" data-q="3" data-ok="0" style="margin:0;">$40\ \text{m}$</button>
    </div>
    <p class="muted" id="q3-fb" style="min-height:1.4em; margin:6px 0 0 0;"></p>
  </div>
</div>

<script>
(function() {
  const explanations = {
    1: { ok: 'Esatto! a = Δv / Δt = 20 / 4 = 5 m/s².', no: 'Riprova: ricorda che a = Δv / Δt.' },
    2: { ok: 'Corretto! Pendenza negativa nel grafico v-t significa a < 0.', no: 'Non proprio: guarda come cambia v al crescere di t.' },
    3: { ok: 'Esatto! s = ½ · g · t² = ½ · 10 · 2² = 20 m.', no: 'Attenzione: nella legge oraria il tempo t è al quadrato!' }
  };
  document.querySelectorAll('#quiz-app .quiz-opt').forEach(btn => {
    btn.addEventListener('click', () => {
      const q = btn.dataset.q;
      const isOk = btn.dataset.ok === '1';
      document.querySelectorAll(`#quiz-app .quiz-opt[data-q="${q}"]`).forEach(b => {
        b.classList.remove('correct', 'wrong');
      });
      btn.classList.add(isOk ? 'correct' : 'wrong');
      const fb = document.getElementById(`q${q}-fb`);
      fb.textContent = isOk ? explanations[q].ok : explanations[q].no;
      fb.style.color = isOk ? '#15803d' : '#b91c1c';
    });
  });
})();
</script>

---

## 11. Riepilogo visivo

| Grandezza / Legge | Formula (MRUA) | Grafico nel tempo |
| :--- | :--- | :--- |
| **Accelerazione** | $a = \text{costante}$ | Retta **orizzontale** ($a$-$t$) |
| **Velocità** | $v(t) = v_0 + a t$ | Retta **inclinata** ($v$-$t$) |
| **Posizione** | $s(t) = s_0 + v_0 t + \frac{1}{2} a t^2$ | **Parabola** ($s$-$t$) |

<div class="grid-3" style="margin-top: 20px;">
  <div class="card" style="text-align:center; padding:12px;">
    <svg viewBox="0 0 160 90" style="width:100%; max-width:160px;">
      <line x1="20" y1="75" x2="145" y2="75" stroke="#64748b" stroke-width="1.5"/>
      <line x1="20" y1="15" x2="20" y2="75" stroke="#64748b" stroke-width="1.5"/>
      <line x1="20" y1="40" x2="140" y2="40" stroke="#2563eb" stroke-width="2.5"/>
      <text x="140" y="86" font-size="10" fill="#475569">t</text>
      <text x="8" y="20" font-size="10" fill="#475569">a</text>
    </svg>
  </div>
  <div class="card" style="text-align:center; padding:12px;">
    <svg viewBox="0 0 160 90" style="width:100%; max-width:160px;">
      <line x1="20" y1="75" x2="145" y2="75" stroke="#64748b" stroke-width="1.5"/>
      <line x1="20" y1="15" x2="20" y2="75" stroke="#64748b" stroke-width="1.5"/>
      <line x1="20" y1="65" x2="140" y2="20" stroke="#2563eb" stroke-width="2.5"/>
      <text x="140" y="86" font-size="10" fill="#475569">t</text>
      <text x="8" y="20" font-size="10" fill="#475569">v</text>
    </svg>
  </div>
  <div class="card" style="text-align:center; padding:12px;">
    <svg viewBox="0 0 160 90" style="width:100%; max-width:160px;">
      <line x1="20" y1="75" x2="145" y2="75" stroke="#64748b" stroke-width="1.5"/>
      <line x1="20" y1="15" x2="20" y2="75" stroke="#64748b" stroke-width="1.5"/>
      <path d="M 20 75 Q 80 72 140 18" fill="none" stroke="#2563eb" stroke-width="2.5"/>
      <text x="140" y="86" font-size="10" fill="#475569">t</text>
      <text x="8" y="20" font-size="10" fill="#475569">s</text>
    </svg>
  </div>
</div>
