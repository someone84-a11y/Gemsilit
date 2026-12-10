<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<title>GEM OPO KI WOKK</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=VT323&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0;user-select:none;-webkit-user-select:none;-webkit-tap-highlight-color:transparent}
html,body{min-height:100%;background:#04070f;color:#f8fafc;font-family:'VT323',monospace;overflow-x:hidden}
body{background:radial-gradient(ellipse at 50% 0,#14203d 0,#04070f 65%) fixed}
.shell{max-width:460px;min-height:100vh;min-height:100dvh;margin:0 auto;background:#060a14;border-inline:2px solid #94a3b833;display:flex;flex-direction:column;position:relative;box-shadow:0 0 60px #000e}
.px{font-family:'Press Start 2P',monospace}
header{display:flex;align-items:center;justify-content:space-between;gap:8px;padding:10px 12px;background:#080e1c;border-bottom:2px solid #334155}
header h1{font-size:10px;color:#fcd34d;font-weight:400;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;min-width:0;text-shadow:2px 2px 0 #7c2d12}
.hgroup{display:flex;gap:6px;align-items:center;flex-shrink:0}
.badge{font-size:8px;padding:6px;border:1px solid #22d3ee88;border-radius:3px;color:#67e8f9;background:#0f172a}
main{flex:1;display:flex;flex-direction:column;justify-content:space-between;gap:10px;padding:12px}
.box{background:linear-gradient(#101a33,#0a1022);border:3px solid #cbd5e1;border-radius:6px;box-shadow:inset 0 0 0 2px #060a14,0 6px 0 #000a}
button{font-family:'Press Start 2P',monospace;font-size:9px;line-height:1.5;color:#fff;background:#334155;border:2px solid #0f172a;border-radius:5px;padding:10px;cursor:pointer;box-shadow:inset 0 2px 0 #fff5,0 4px 0 #090d16;touch-action:none;transition:filter .12s,transform .06s}
button:hover{filter:brightness(1.1)}
button:active,button.down{transform:translateY(3px);box-shadow:inset 0 2px 0 #fff3,0 1px 0 #090d16}
button:focus-visible{outline:2px solid #fde047;outline-offset:2px}
.gold{background:#fbbf24;color:#0f172a}.green{background:#34d399;color:#0f172a}.cyan{background:#22d3ee;color:#0f172a}.red{background:#f43f5e}.mini{padding:6px;font-size:8px}
.center{text-align:center}
.kicker{font-size:9px;color:#22d3ee;line-height:1.6}
h2{font-weight:400;font-size:12px;line-height:1.7;color:#fcd34d;margin-top:4px;text-shadow:2px 2px 0 #7c2d12}
.sub{font-size:19px;line-height:1.1;color:#cbd5e1;margin-top:4px}
canvas{display:block;image-rendering:pixelated;image-rendering:crisp-edges}
.stage{position:relative;overflow:hidden;line-height:0}
.stage canvas.view{width:100%;height:auto}
.stage img.photo{width:100%;aspect-ratio:4/3;object-fit:cover}
.stage .corner{position:absolute;left:50%;top:6px;translate:-50% 0;opacity:.85;line-height:1.5}
.dlg{padding:12px;display:flex;flex-direction:column;gap:10px}
.dlg-head{display:flex;gap:10px;align-items:center}
.portrait{width:48px;height:48px;flex-shrink:0;border:2px solid #475569;border-radius:4px;background:#1e293b}
.who{font-size:9px;line-height:1.6;color:#fcd34d;flex:1}
.count{font-size:8px;color:#94a3b8}
.text{font-size:22px;line-height:1.15;min-height:3.5em;cursor:pointer}
.row{display:flex;gap:8px;align-items:center;justify-content:space-between;flex-wrap:wrap}
.blink{animation:blink .9s steps(2,start) infinite}
@keyframes blink{50%{opacity:.15}}
.hero{display:flex;gap:10px;align-items:center;text-align:left;width:100%;background:#0f172a;border-color:#334155;padding:8px 10px}
.hero.on{border-color:var(--c);background:#1e293b;box-shadow:0 0 14px -2px var(--c),0 4px 0 #090d16}
.hero canvas{width:64px;height:58px;flex-shrink:0}
.hero .info{flex:1;min-width:0;font-family:'VT323',monospace;font-size:18px;line-height:1.05;color:#cbd5e1}
.hero .name{display:flex;justify-content:space-between;gap:6px;font:10px/1.6 'Press Start 2P',monospace;color:#fff;margin-bottom:2px}
.hero .name em{font-style:normal;font-size:7px;color:var(--c)}
.bar{height:5px;background:#020617;margin-top:3px;display:grid;grid-template-columns:48px 1fr;align-items:center;background:none;height:11px;font:13px/11px 'VT323',monospace;color:#94a3b8}
.bar i{display:block;height:5px;background:#1e293b}.bar b{display:block;height:5px;background:var(--c)}
.pads{padding:10px;display:grid;grid-template-columns:1fr 1fr;gap:12px}
.pads>div{display:flex;gap:8px}
.pads button{flex:1;min-width:0;padding:16px 0;font-size:8px}
.pads button span{display:block;font-size:15px;margin-bottom:3px}
.hint{font-size:18px;line-height:1.1;text-align:center;color:#cbd5e1;border:1px solid #1e293b;background:#0f172acc;border-radius:5px;padding:8px}
.choice{display:flex;flex-direction:column;gap:6px;text-align:left;width:100%;padding:12px;color:#0f172a}
.choice small{font:19px/1.05 'VT323',monospace}
.tag{display:inline-block;font-size:10px;padding:6px 10px;border-radius:3px;color:#0f172a}
#toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%);z-index:60;font-size:9px;line-height:1.6;padding:10px 12px;border:2px solid #fcd34d;border-radius:5px;background:#020617f2;color:#fde68a;max-width:90vw;text-align:center}
#toast[hidden],#card[hidden]{display:none}
#card{position:fixed;inset:0;z-index:50;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:16px;padding:24px;text-align:center;background:#02040bf5;animation:card 2.2s forwards;cursor:pointer}
#card b{font-weight:400;font-size:11px;color:#22d3ee}
#card strong{font-weight:400;font-size:15px;line-height:1.8;color:#fcd34d;text-shadow:3px 3px 0 #7c2d12;max-width:380px}
#card::before,#card::after{content:'';width:min(70%,300px);height:4px;background:repeating-linear-gradient(90deg,#fcd34d 0 8px,transparent 8px 14px);order:-1}
#card::after{order:9}
@keyframes card{0%{opacity:0}10%,85%{opacity:1}100%{opacity:0}}
.fade{animation:fade .35s ease-out}
@keyframes fade{from{opacity:0;transform:translateY(6px)}}
@media (prefers-reduced-motion:reduce){.fade,.blink{animation:none}}
</style>
</head>
<body>
<div class="shell">
  <header>
    <h1 class="px">GEM OPO KI WOKK</h1>
    <div class="hgroup">
      <span id="badge" class="px badge">CHAPTER 1</span>
      <button id="voiceBtn" class="mini" type="button" aria-label="Suara narator">🗣 OFF</button>
      <button id="audioBtn" class="mini" type="button" aria-label="Musik dan efek">🔊 ON</button>
    </div>
  </header>
  <main id="view"></main>
</div>
<input id="photoInput" type="file" accept="image/*" hidden>
<div id="toast" class="px" hidden></div>
<div id="card" class="px" hidden></div>
<script>
'use strict';
/* =====================================================================
   GEM OPO KI WOKK — petualangan piksel 4 chapter, 2 ending (satu file)
   ===================================================================== */
const $ = (id) => document.getElementById(id);
const clamp = (v, a, b) => Math.max(a, Math.min(b, v));
const lerp = (a, b, t) => a + (b - a) * t;
const rnd = (a, b) => a + Math.random() * (b - a);

let toastTimer;
function showToast(msg, ms = 2200) {
  $('toast').textContent = msg; $('toast').hidden = false;
  clearTimeout(toastTimer); toastTimer = setTimeout(() => ($('toast').hidden = true), ms);
}

/* ---------- AUDIO: melodi + bass + perkusi chiptune ---------- */
const SONGS = {
  opening:  { ms: 240, wave: 'triangle', vol: .04,  lead: [261.6,0,329.6,392,349.2,0,293.7,0,261.6,329.6,392,523.3,493.9,392,329.6,0], bass: [130.8,174.6,130.8,98], drums: false },
  adventure:{ ms: 165, wave: 'square',   vol: .025, lead: [392,523.3,659.3,523.3,587.3,659.3,784,659.3,523.3,392,440,523.3,587.3,493.9,392,0], bass: [130.8,146.8,110,98], drums: true },
  boss:     { ms: 140, wave: 'sawtooth', vol: .026, lead: [220,220,261.6,220,293.7,277.2,220,196,220,311.1,293.7,220,185,196,220,0], bass: [55,55,58.3,49], drums: true },
  happy:    { ms: 185, wave: 'triangle', vol: .042, lead: [523.3,659.3,784,1046.5,880,784,659.3,784,659.3,587.3,523.3,659.3,784,0,1046.5,0], bass: [130.8,174.6,196,130.8], drums: true },
  bad:      { ms: 270, wave: 'sawtooth', vol: .03,  lead: [196,185,174.6,155.6,146.8,0,130.8,146.8,155.6,0,146.8,130.8,123.5,0,110,0], bass: [49,46.2,43.7,41.2], drums: false }
};
const audio = {
  ctx: null, on: true, timer: null, mood: 'opening', step: 0,
  wake() {
    try {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (!this.ctx && AC) this.ctx = new AC();
      if (this.ctx && this.ctx.state === 'suspended') this.ctx.resume().catch(() => {});
    } catch (e) { /* browser tanpa audio */ }
  },
  tone(freq, dur = .12, type = 'square', vol = .05, delay = 0, slide = null) {
    if (!this.on || !this.ctx) return;
    try {
      const t = this.ctx.currentTime + delay, o = this.ctx.createOscillator(), g = this.ctx.createGain();
      o.type = type; o.frequency.setValueAtTime(freq, t);
      if (slide) o.frequency.exponentialRampToValueAtTime(Math.max(30, slide), t + dur);
      g.gain.setValueAtTime(.0001, t); g.gain.linearRampToValueAtTime(vol, t + .012);
      g.gain.exponentialRampToValueAtTime(.0001, t + dur);
      o.connect(g).connect(this.ctx.destination); o.start(t); o.stop(t + dur + .02);
    } catch (e) { /* abaikan */ }
  },
  sfx(k) {
    const seq = (ns, d, w, v, gap) => ns.forEach((n, i) => this.tone(n, d, w, v, i * gap));
    if (k === 'click') this.tone(660, .06, 'square', .045);
    else if (k === 'type') this.tone(rnd(420, 520), .025, 'square', .012);
    else if (k === 'jump') this.tone(240, .14, 'square', .05, 0, 560);
    else if (k === 'sword') this.tone(580, .09, 'sawtooth', .055, 0, 190);
    else if (k === 'arrow') this.tone(920, .09, 'triangle', .05, 0, 380);
    else if (k === 'slam') this.tone(150, .18, 'square', .07, 0, 50);
    else if (k === 'hit') this.tone(190, .1, 'sawtooth', .055, 0, 70);
    else if (k === 'warn') seq([740, 740], .07, 'square', .035, .1);
    else if (k === 'warp') { this.tone(110, 1.2, 'sawtooth', .05, 0, 1400); this.tone(116, 1.2, 'square', .03, .05, 1300); }
    else if (k === 'purify') seq([523.3, 659.3, 784, 1046.5, 1318.5], .22, 'triangle', .06, .09);
    else if (k === 'bad') seq([311.1, 277.2, 233.1, 155.6], .24, 'sawtooth', .05, .14);
  },
  music(mood) {
    this.mood = mood; clearInterval(this.timer); this.step = 0;
    if (!this.on) return;
    const s = SONGS[mood];
    this.timer = setInterval(() => {
      if (!this.ctx || this.ctx.state !== 'running') return;
      const i = this.step++, len = s.ms / 1000;
      if (s.lead[i % 16]) this.tone(s.lead[i % 16], len * .85, s.wave, s.vol);
      if (i % 2 === 0) this.tone(s.bass[Math.floor(i / 4) % 4], len * 1.5, 'triangle', .055);
      if (s.drums) {
        if (i % 4 === 0) this.tone(130, .09, 'sine', .09, 0, 40);
        if (i % 4 === 2) this.tone(3200, .03, 'square', .01, 0, 900);
      }
    }, s.ms);
  },
  toggle() {
    this.on = !this.on;
    $('audioBtn').textContent = this.on ? '🔊 ON' : '🔇 OFF';
    if (this.on) { this.wake(); this.music(this.mood); this.sfx('click'); }
    else clearInterval(this.timer);
  }
};

/* ---------- NARATOR BERSUARA (opsional, suara bawaan perangkat) ---------- */
const voice = {
  on: false,
  say(speaker, text) {
    if (!('speechSynthesis' in window)) return;
    speechSynthesis.cancel();
    if (!this.on) return;
    const u = new SpeechSynthesisUtterance(text.replace(/["“”]/g, ''));
    u.lang = 'id-ID'; u.rate = .95;
    u.pitch = { 'KURCACI HAMA': .5, RUWW: 1.15, RISS: 1.3, FERR: 1 }[speaker] || .9;
    const v = speechSynthesis.getVoices().find((x) => x.lang.startsWith('id'));
    if (v) u.voice = v;
    speechSynthesis.speak(u);
  },
  stop() { if ('speechSynthesis' in window) speechSynthesis.cancel(); }
};
/* ---------- SPRITE PIKSEL (dibuat lewat kode, diberi garis tepi) ---------- */
const SW = 48, SH = 40, FX = 22, FY = 36; // ukuran kanvas sprite & titik kaki
function mk(w, h) { const c = document.createElement('canvas'); c.width = w; c.height = h; return c; }
function R(g, x, y, w, h, c) { g.fillStyle = c; g.fillRect(Math.round(x), Math.round(y), Math.round(w), Math.round(h)); }

function outline(src, color = '#0b0d17') {
  const sil = mk(src.width, src.height), s = sil.getContext('2d');
  s.drawImage(src, 0, 0); s.globalCompositeOperation = 'source-in'; R(s, 0, 0, SW, SH, color);
  const out = mk(src.width, src.height), o = out.getContext('2d');
  [[1, 0], [-1, 0], [0, 1], [0, -1]].forEach(([dx, dy]) => o.drawImage(sil, dx, dy));
  o.drawImage(src, 0, 0);
  return out;
}

/* Empat anak: Ruww hoodie biru, Riss hoodie hitam & celana putih,
   Zamm rambut mangkuk & jaket tebal terbuka, Ferr hoodie adidas & cemberut */
function drawKid(g, k, anim, f) {
  const walk = anim === 'walk';
  const bob = walk ? (f % 3 === 1 ? -1 : 0) : (anim === 'idle' && f >= 2 ? 1 : 0);
  const blink = anim === 'idle' && f === 3;
  const step = walk ? [0, 2, 1, 0, -2, -1][f % 6] : 0;
  const short = k === 'ferr' ? 2 : 0;
  const y = 7 + bob + short, x = 14;
  const skin = '#f3c69f', shade = '#d69e74', eye = '#111827';
  const top = { ruww: ['#2563eb', '#1d4ed8'], riss: ['#232329', '#131316'], zamm: ['#17191f', '#0d0f13'], ferr: ['#1f2c47', '#152038'] }[k];
  const pants = { ruww: '#20232d', riss: '#eef2f7', zamm: '#3b6998', ferr: '#1c1f29' }[k];
  // kaki
  [[x + 4 + step, -1], [x + 11 - step, 1]].forEach(([lx], i) => {
    const lift = walk && ((i === 0 && step > 0) || (i === 1 && step < 0)) ? 1 : 0;
    const t = 29 + bob + (k === 'ferr' ? 1 : 0);
    R(g, lx, t, 4, 34 - t - lift, pants);
    if (k === 'zamm') R(g, lx, 32 - lift, 4, 2, skin);
    R(g, lx - (i ? 0 : 1), 34 - lift, 5, 2, k === 'ferr' ? '#a8b0bd' : '#39404f');
  });
  // badan & lengan
  const by = y + 13, bh = 30 + bob - by + (k === 'ferr' ? 1 : 0);
  R(g, x + 3, by, 13, bh, top[0]); R(g, x + 3, by, 3, bh, top[1]);
  const sw = anim === 'cheer' ? -9 : 0, a = walk ? Math.sign(step) : 0;
  [[x + 1, a], [x + 16, -a]].forEach(([ax, s]) => {
    R(g, ax, by + 1 + sw + s, 2, 7, top[1]); R(g, ax, by + (sw ? sw - 1 : 8 + s), 2, 2, shade);
  });
  if (k === 'ruww') { R(g, x + 9, by, 1, bh, '#bfdbfe'); R(g, x + 7, by, 5, 1, '#60a5fa'); }
  if (k === 'riss') { R(g, x + 6, by, 7, 2, '#3f3f46'); R(g, x + 7, by + 2, 1, 3, '#a1a1aa'); R(g, x + 11, by + 2, 1, 3, '#a1a1aa'); }
  if (k === 'zamm') { R(g, x + 7, by, 5, bh, '#e2e8f0'); R(g, x + 6, by, 1, bh, '#4b5563'); R(g, x + 12, by, 1, bh, '#4b5563'); }
  if (k === 'ferr') { [7, 9, 11].forEach((dx, i) => R(g, x + dx, by + 3 - i, 1, 2 + i, '#f8fafc')); R(g, x + 6, by + 6, 8, 1, '#f8fafc'); }
  // kepala
  R(g, x + 4, y + 3, 11, 10, skin); R(g, x + 3, y + 7, 1, 3, shade); R(g, x + 15, y + 7, 1, 3, shade);
  const hair = k === 'ruww' || k === 'riss' ? '#231f20' : '#3b2f2a', hi = k === 'ruww' || k === 'riss' ? '#46414a' : '#624c40';
  if (k === 'zamm') { R(g, x + 3, y, 13, 6, hair); R(g, x + 2, y + 2, 15, 5, hair); R(g, x + 5, y - 1, 9, 1, hair); }
  else { R(g, x + 4, y, 11, 4, hair); R(g, x + 3, y + 2, 13, 3, hair); R(g, x + 3, y + 5, 2, 3, hair); R(g, x + 14, y + 5, 2, 3, hair); }
  R(g, x + 6, y + 1, 5, 1, hi);
  const ey = y + 7;
  if (blink) { R(g, x + 6, ey + 1, 2, 1, eye); R(g, x + 11, ey + 1, 2, 1, eye); }
  else if (k === 'riss') { R(g, x + 6, ey, 2, 2, eye); R(g, x + 11, ey + 1, 2, 1, eye); }
  else { R(g, x + 6, ey, 2, 2, eye); R(g, x + 11, ey, 2, 2, eye); R(g, x + 6, ey, 1, 1, '#fff'); R(g, x + 11, ey, 1, 1, '#fff'); }
  if (k === 'ruww') { R(g, x + 7, ey + 4, 5, 1, '#9f4a4a'); R(g, x + 6, ey + 3, 1, 1, '#9f4a4a'); R(g, x + 12, ey + 3, 1, 1, '#9f4a4a'); }
  if (k === 'riss') { R(g, x + 8, ey + 3, 4, 1, '#7f1d1d'); R(g, x + 9, ey + 4, 2, 2, '#fb7185'); }
  if (k === 'zamm') { R(g, x + 7, ey + 3, 5, 2, '#991b1b'); R(g, x + 8, ey + 4, 3, 1, '#fca5a5'); }
  if (k === 'ferr') {
    R(g, x + 5, ey - 2, 2, 1, eye); R(g, x + 7, ey - 1, 2, 1, eye); R(g, x + 12, ey - 2, 2, 1, eye); R(g, x + 10, ey - 1, 2, 1, eye);
    R(g, x + 8, ey + 3, 3, 1, '#7f1d1d'); R(g, x + 7, ey + 4, 1, 1, '#7f1d1d'); R(g, x + 11, ey + 4, 1, 1, '#7f1d1d');
  }
}

/* Kostum dunia piksel: ksatria Ruww, pemanah Riss, tank Zamm, Kurcaci Hama */
function drawHero(g, role, anim, f) {
  const walk = anim === 'walk', atk = anim === 'attack', air = anim === 'jump' || anim === 'fall';
  const bob = walk ? (f % 3 === 1 ? -1 : 0) : (anim === 'idle' && f >= 2 ? 1 : 0);
  const s = walk ? [0, 2, 3, 0, -2, -3][f % 6] : 0;
  const lean = atk ? [-1, 2, 2, 0][f] : 0;
  const x = 14 + lean, y = 11 + bob;
  const legs = (c1, c2, boot) => {
    const L = air ? [[x + 2, 31], [x + 11, anim === 'jump' ? 29 : 33]] : [[x + 3 + s, 34 - (s > 0 && f % 3 ? 2 : 0)], [x + 10 - s, 34 - (s < 0 && f % 3 ? 2 : 0)]];
    L.forEach(([lx, foot], i) => { R(g, lx, 27 + bob, 4, foot - 27 - bob, i ? c2 : c1); R(g, lx, foot, 5, 2, boot); });
  };
  const flap = walk || air ? (f % 2) + 2 : (f >= 2 ? 1 : 0);

  if (role === 'ruww') {
    R(g, x - 1 - flap, y + 10, 6, 11, '#991b1b'); R(g, x - flap, y + 18, 3, 4, '#7f1d1d');   // jubah merah
    legs('#7f1d1d', '#5c1414', '#64748b');
    R(g, x + 3, y + 10, 11, 8, '#94a3b8'); R(g, x + 3, y + 10, 4, 8, '#cbd5e1'); R(g, x + 6, y + 11, 5, 3, '#dc2626'); R(g, x + 3, y + 16, 11, 1, '#b45309');
    R(g, x + 3, y, 11, 10, '#cbd5e1'); R(g, x + 4, y, 6, 2, '#f1f5f9'); R(g, x + 11, y + 1, 3, 9, '#94a3b8');
    R(g, x + 8, y + 4, 6, 2, '#0f172a'); R(g, x + 9, y + 6, 1, 3, '#0f172a'); R(g, x + 11, y + 6, 1, 3, '#0f172a');
    R(g, x + 5, y - 3, 7, 3, '#dc2626'); R(g, x + 2 - flap, y - 2, 4, 3, '#ef4444'); R(g, x + 1 - flap, y, 3, 3, '#b91c1c');
    R(g, x, y + 11, 5, 8, '#e2e8f0'); R(g, x + 1, y + 19, 3, 1, '#94a3b8'); R(g, x + 2, y + 12, 1, 6, '#d97706'); R(g, x + 1, y + 14, 3, 1, '#d97706');
    const hx = x + 14;
    if (atk && f === 0) { R(g, x + 12, y - 7, 2, 14, '#f8fafc'); R(g, x + 10, y + 7, 6, 2, '#b45309'); R(g, x + 12, y + 9, 2, 3, '#f3c69f'); }
    else if (atk) { const dy = f === 3 ? 3 : 0; R(g, hx + 3, y + 13 + dy, 12, 3, '#f8fafc'); R(g, hx + 3, y + 15 + dy, 12, 1, '#7dd3fc'); R(g, hx + 2, y + 11 + dy, 2, 7, '#b45309'); R(g, hx - 1, y + 13 + dy, 3, 3, '#f3c69f'); }
    else { R(g, hx + 1, y + 3, 2, 11, '#e2e8f0'); R(g, hx + 1, y + 2, 1, 2, '#fff'); R(g, hx - 1, y + 14, 6, 2, '#b45309'); R(g, hx, y + 16, 3, 3, '#f3c69f'); }
  } else if (role === 'riss') {
    R(g, x - flap, y + 9, 7, 12, '#475569'); R(g, x - 1 - flap, y + 18, 4, 4, '#334155');
    R(g, x, y + 8, 4, 10, '#78350f'); [0, 2].forEach((d) => { R(g, x + d, y + 4, 1, 4, '#e2e8f0'); R(g, x + d - 1, y + 3, 3, 2, '#f87171'); });
    legs('#475569', '#334155', '#78350f');
    R(g, x + 4, y + 10, 10, 9, '#9a3412'); R(g, x + 4, y + 10, 3, 9, '#b45309'); R(g, x + 4, y + 15, 10, 2, '#451a03'); R(g, x + 9, y + 15, 2, 2, '#fbbf24');
    R(g, x + 3, y, 12, 11, '#64748b'); R(g, x + 5, y - 2, 8, 2, '#64748b'); R(g, x + 3, y + 1, 3, 10, '#475569'); R(g, x + 6, y - 1, 5, 1, '#94a3b8');
    R(g, x + 8, y + 3, 7, 7, '#f3c69f'); R(g, x + 8, y + 3, 7, 2, '#231f20'); R(g, x + 12, y + 6, 2, 2, '#7c2d12'); R(g, x + 12, y + 8, 2, 1, '#9f4a4a');
    const pull = atk ? [3, 6, 0, 0][f] : 0, bx = x + 19;
    R(g, bx - 3, y + 6, 3, 2, '#b45309'); R(g, bx, y + 8, 2, 4, '#d97706'); R(g, bx + 1, y + 12, 2, 4, '#f59e0b'); R(g, bx, y + 16, 2, 4, '#d97706'); R(g, bx - 3, y + 20, 3, 2, '#b45309');
    if (pull) { for (let i = 0; i < 7; i++) { R(g, bx - 3 - Math.round(pull * i / 7), y + 7 + i, 1, 1, '#e2e8f0'); R(g, bx - 3 - Math.round(pull * i / 7), y + 20 - i, 1, 1, '#e2e8f0'); } R(g, bx - 3 - pull, y + 13, 10 + pull, 1, '#fef08a'); R(g, bx + 7, y + 12, 2, 3, '#e2e8f0'); }
    else R(g, bx - 3, y + 8, 1, 12, '#e2e8f0');
    R(g, x + 14, y + 12, 5, 3, '#9a3412'); R(g, x + 18 - (atk ? 1 : 0), y + 12, 3, 3, '#f3c69f');
  } else if (role === 'zamm') {
    legs('#64748b', '#475569', '#334155');
    R(g, x + 1, y + 9, 15, 11, '#cbd5e1'); R(g, x + 1, y + 9, 15, 2, '#f1f5f9'); R(g, x + 12, y + 11, 4, 9, '#94a3b8'); R(g, x + 1, y + 17, 15, 2, '#64748b');
    R(g, x - 1, y + 9, 4, 4, '#94a3b8'); R(g, x + 14, y + 9, 4, 4, '#94a3b8');
    R(g, x + 3, y - 1, 12, 10, '#94a3b8'); R(g, x + 4, y - 1, 8, 8, '#cbd5e1'); R(g, x + 8, y - 4, 3, 5, '#facc15'); R(g, x + 3, y + 3, 12, 2, '#eab308');
    R(g, x + 7, y + 5, 7, 3, '#0f172a'); R(g, x + 8, y + 5, 2, 2, '#fde68a'); R(g, x + 12, y + 5, 2, 2, '#fde68a');
    const t = atk ? [-5, 7, 8, 2][f] : 0;
    R(g, x + 6 + t, y + 15, 17, 2, '#92400e'); R(g, x + 22 + t, y + 13, 3, 6, '#94a3b8'); R(g, x + 25 + t, y + 14, 3, 4, '#e2e8f0'); R(g, x + 28 + t, y + 15, 2, 2, '#fff'); R(g, x + 20 + t, y + 14, 2, 4, '#dc2626');
    R(g, x + 12 + Math.min(t, 3), y + 14, 4, 4, '#cbd5e1');
    R(g, x - 3, y + 11, 8, 11, '#dc2626'); R(g, x - 2, y + 22, 6, 2, '#991b1b'); R(g, x - 2, y + 12, 6, 9, '#facc15'); R(g, x, y + 13, 2, 7, '#dc2626'); R(g, x - 1, y + 15, 4, 2, '#dc2626');
  } else if (role === 'hama') {
    const hunch = atk && f === 0 ? -2 : 0, yy = y + hunch;
    R(g, x + 1 - flap, yy + 10, 15 + flap, 12, '#1e293b'); R(g, x + 4, yy + 11, 10, 10, '#334155'); R(g, x + 8, yy + 11, 2, 10, '#14532d');
    [0, 5, 10, 14].forEach((d, i) => R(g, x + 1 + d - (i === 0 ? flap : 0), 33 + bob, 3, 2 + ((i + f) % 2), '#111827'));
    R(g, x + 2, yy + 1, 14, 10, '#475569'); R(g, x + 4, yy - 1, 10, 2, '#475569'); R(g, x + 2, yy + 7, 3, 5, '#334155');
    R(g, x + 6, yy + 3, 9, 7, '#052e16'); R(g, x + 7, yy + 4, 8, 5, '#22c55e'); R(g, x + 8, yy + 5, 2, 2, '#fef9c3'); R(g, x + 12, yy + 5, 2, 2, '#fef9c3'); R(g, x + 8, yy + 4, 2, 1, '#052e16'); R(g, x + 12, yy + 4, 2, 1, '#052e16'); R(g, x + 9, yy + 8, 5, 1, '#052e16');
    [[x + 1, yy - 1], [x + 14, yy - 1]].forEach(([hx, hy], i) => { R(g, hx, hy, 3, 4, '#cbd5e1'); R(g, hx + (i ? 2 : -2), hy - 3, 3, 4, '#e2e8f0'); R(g, hx + (i ? 3 : -2), hy - 5, 2, 2, '#fff'); });
    if (atk && f > 0) { R(g, x + 8, yy + 15, 18, 2, '#78350f'); R(g, x + 25, yy + 9, 2, 14, '#cbd5e1'); R(g, x + 21, yy + 21, 5, 3, '#cbd5e1'); R(g, x + 18, yy + 23, 4, 2, '#94a3b8'); R(g, x + 23, yy + 10, 2, 11, '#4ade80'); }
    else { const bx = x + 18 - (atk ? 12 : 0), top = yy - (atk ? 4 : 0); R(g, bx, top, 2, 31 - top + bob, '#78350f'); R(g, bx - 8, top - 1, 11, 3, '#cbd5e1'); R(g, bx - 10, top + 1, 4, 4, '#94a3b8'); R(g, bx - 7, top + 2, 7, 1, '#4ade80'); }
    R(g, x + 14 - (atk && f === 0 ? 7 : 0), yy + 15, 4, 3, '#22c55e');
  }
}

const KIDS = ['ruww', 'riss', 'zamm', 'ferr'];
const cache = new Map();
function sprite(set, who, anim = 'idle', f = 0) {
  const n = anim === 'walk' ? 6 : anim === 'idle' || anim === 'attack' || anim === 'cheer' ? 4 : 2;
  f = ((f % n) + n) % n;
  const key = `${set}|${who}|${anim}|${f}`;
  let c = cache.get(key);
  if (!c) {
    c = mk(SW, SH);
    (set === 'kid' ? drawKid : drawHero)(c.getContext('2d'), who, anim, f);
    c = outline(c);
    const w = mk(SW, SH), g = w.getContext('2d');
    g.drawImage(c, 0, 0); g.globalCompositeOperation = 'source-in'; R(g, 0, 0, SW, SH, '#fff');
    c.white = w; cache.set(key, c);
  }
  return c;
}
/* gambar sprite dengan titik kaki di (x,y) */
function put(g, img, x, y, o = {}) {
  const { s = 1.5, face = 1, flash = false, sx = 1, sy = 1, alpha = 1, rot = 0, shadow = true, ground = y } = o;
  g.save(); g.globalAlpha = alpha;
  if (shadow) { const k = clamp(1 - (ground - y) / 140, .35, 1); g.fillStyle = 'rgba(0,0,0,.35)'; g.beginPath(); g.ellipse(x, ground, 11 * s * k, 2.4 * s * k, 0, 0, 7); g.fill(); }
  g.translate(Math.round(x), Math.round(y)); g.rotate(rot); g.scale(face * s * sx, s * sy);
  g.drawImage(img, -FX, -FY);
  if (flash) { g.globalAlpha = alpha * .55; g.drawImage(img.white, -FX, -FY); }
  g.restore();
}
function portrait(cv, speaker) {
  const g = cv.getContext('2d'); g.imageSmoothingEnabled = false; g.clearRect(0, 0, 48, 48);
  const kid = speaker.toLowerCase();
  if (KIDS.includes(kid)) g.drawImage(sprite('kid', kid), 12, 4, 24, 24, 0, 0, 48, 48);
  else if (speaker === 'KURCACI HAMA') g.drawImage(sprite('hero', 'hama'), 9, 2, 28, 28, 0, 0, 48, 48);
  else { // kaset misterius = ikon narator
    R(g, 8, 8, 32, 34, '#475569'); R(g, 11, 11, 26, 20, '#fbbf24'); R(g, 14, 14, 20, 14, '#7c2d12');
    R(g, 20, 17, 8, 3, '#fde68a'); R(g, 26, 19, 3, 3, '#fde68a'); R(g, 22, 21, 4, 3, '#fde68a'); R(g, 22, 25, 4, 2, '#fde68a');
    for (let i = 0; i < 5; i++) R(g, 12 + i * 5, 35, 3, 7, '#94a3b8');
  }
}
/* ---------- CERITA ---------- */
const CH1 = [
  ['NARATOR', 'Pada suatu malam, ada 4 anak yang sedang berkumpul di ruang tengah: Ruww, Riss, Zamm, dan Ferr.'],
  ['NARATOR', 'Mereka baru saja membawa pulang sebuah kaset game misterius, ditemukan di toko game terbengkalai yang sudah lama berdebu.'],
  ['RUWW', '"Game opo iki wokk? Tampilannya retro banget! Coba kita nyalakan TV dan masukkan game-nya!"'],
  ['NARATOR', 'Begitu TV menyala dan kaset dimasukkan... ZRRTT! Cahaya aneh menyedot mereka berempat masuk ke dalam dunia pixel!']
];
const CH3_PRE = [
  ['NARATOR', 'Kalian tiba di Kerajaan Kurcaci Hama: kastel gelap bertanduk di tepi laut kelabu berkabut hijau.'],
  ['RUWW', 'Ferr! Sadarlah! Mengalah saja, dan ayo cepat keluar dari game pixel ini bersama!'],
  ['KURCACI HAMA', 'Heh?! Kalian datang pura-pura peduli, padahal hanya ingin merebut kekuatan besarku! Rasakan ini!']
];
const CH3_POST = [
  ['NARATOR', 'Kurcaci Hama tumbang! Roh-roh jahat di tubuhnya keluar, berputar, lalu menghilang ke angkasa.'],
  ['FERR', 'Ugh... kepalaku... Syukurlah kalian menghentikanku. Namaku kembali normal: Ferr!']
];
const HEROES = {
  ruww: { name: 'Ruww', cls: 'SWORDSMAN', c: '#38bdf8', desc: 'Pedang & gelombang tebasan.', hp: 110, atk: 24, speed: 175, cd: .42, bars: [3, 3, 3] },
  riss: { name: 'Riss', cls: 'ARCHER',    c: '#fbbf24', desc: 'Panah jarak jauh lincah.',    hp: 95,  atk: 21, speed: 198, cd: .36, bars: [2, 2, 4] },
  zamm: { name: 'Zamm', cls: 'TANK',      c: '#34d399', desc: 'Armor kuat & hantaman tombak.', hp: 145, atk: 30, speed: 150, cd: .54, bars: [4, 4, 2] }
};

/* ---------- STATE ---------- */
const W = 360, H = 240, GY = 198, WORLD = 1750, ATK = .28;
const state = {
  screen: 'intro', phase: 'explore', line: 0, hero: 'ruww', badStep: 0, photo: null,
  t: 0, sceneT: 0, warp: -1, cam: 0, shake: 0, stop: 0, pause: 0, banner: null,
  input: { left: false, right: false, jump: false, attack: false },
  player: null, team: [], foes: [], boss: null, shots: [], parts: [], texts: [], rings: []
};
function clearInput() {
  Object.assign(state.input, { left: false, right: false, jump: false, attack: false });
  document.querySelectorAll('.pads button').forEach((b) => b.classList.remove('down'));
}
const setBadge = (n) => ($('badge').textContent = 'CHAPTER ' + n);
function chapterCard(n, title) {
  setBadge(n);
  const c = $('card');
  c.innerHTML = `<b>CHAPTER ${n}</b><strong>${title}</strong>`;
  c.hidden = true; void c.offsetWidth; c.hidden = false;
  state.pause = 2.1; clearInput();
}
$('card').addEventListener('click', () => { $('card').hidden = true; state.pause = 0; });
$('card').addEventListener('animationend', () => ($('card').hidden = true));

/* ---------- KOTAK DIALOG dengan efek ketik ---------- */
const typer = { timer: null, full: '', el: null,
  start(el, speaker, text) {
    clearInterval(this.timer); this.el = el; this.full = text; let i = 0; el.textContent = '';
    this.timer = setInterval(() => {
      i += 1; el.textContent = text.slice(0, i);
      if (i % 3 === 0 && !voice.on) audio.sfx('type');
      if (i >= text.length) this.finish();
    }, 24);
    voice.say(speaker, text);
  },
  finish() { if (!this.timer) return false; clearInterval(this.timer); this.timer = null; this.el.textContent = this.full; return true; }
};
const dlgHTML = () => `<div class="box dlg fade">
  <div class="dlg-head"><canvas class="portrait" id="dPort" width="48" height="48"></canvas><span class="px who" id="dWho"></span><span class="px count" id="dCount"></span></div>
  <p class="text" id="dText" aria-live="polite"></p>
  <div class="row"><span id="dExtra"></span><button id="dNext" class="gold" type="button"></button></div></div>`;
function showLine(lines, i, lastLabel, onDone) {
  const [who, text] = lines[i];
  portrait($('dPort'), who);
  $('dWho').textContent = who; $('dCount').textContent = `${i + 1} / ${lines.length}`;
  $('dNext').innerHTML = `${i === lines.length - 1 ? lastLabel : 'LANJUT'} <span class="blink">▼</span>`;
  typer.start($('dText'), who, text);
  $('dText').onclick = () => typer.finish();
  $('dNext').onclick = () => {
    audio.wake();
    if (typer.finish()) return;           // tekan pertama: tampilkan teks penuh
    audio.sfx('click'); onDone(i);
  };
}

/* ---------- LAYAR ---------- */
const view = $('view');
function go(screen) {
  clearInterval(typer.timer); typer.timer = null; voice.stop(); clearInput();
  state.screen = screen; state.sceneT = 0; state.warp = -1;
  SCREENS[screen]();
}
const sceneHTML = (extra = '') => `<div class="box stage"><canvas class="view" id="scene" width="720" height="540"></canvas>${extra}</div>`;
const restart = () => { audio.sfx('click'); audio.music('opening'); state.line = 0; go('intro'); };

const SCREENS = {
  intro() {
    setBadge(1);
    const media = state.photo
      ? `<div class="box stage"><img class="photo" src="${state.photo}" alt="Ruang tengah"><button id="swap" class="mini corner" type="button">GANTI FOTO</button></div>`
      : sceneHTML('<button id="swap" class="mini corner" type="button">GANTI FOTO</button>');
    view.innerHTML = `<div class="center fade"><div class="px kicker">CHAPTER 1</div><h2 class="px">"Game Opo Iki Wokk"</h2></div>${media}${dlgHTML()}`;
    $('swap').onclick = () => $('photoInput').click();
    $('dExtra').innerHTML = '<button id="skip" class="mini" type="button">PILIH KARAKTER ⏩</button>';
    $('skip').onclick = () => { audio.wake(); audio.sfx('click'); go('select'); };
    const step = () => {
      showLine(CH1, state.line, 'MASUK GAME', (i) => {
        if (i < CH1.length - 1) { state.line++; state.sceneT = 0; if (state.line === 3) audio.sfx('warp'); step(); }
        else { if (state.photo) return go('select'); state.warp = 0; audio.sfx('warp'); $('dNext').disabled = true; $('skip').disabled = true; }
      });
    };
    step();
  },

  select() {
    chapterCard(2, 'Ferr Dadi Jahat');
    view.innerHTML = `<div class="center fade"><div class="px kicker" style="color:#fb7185">CHAPTER 2 • FERR DADI JAHAT</div><h2 class="px">PILIH KARAKTER UTAMA</h2>
      <p class="sub">Ferr terjerat kekuatan iblis dan berubah menjadi <span style="color:#4ade80">Kurcaci Hama</span>! Pilih jagoanmu, dua teman lain ikut bertarung bersama AI.</p></div>
      <div class="box stage"><canvas class="view" id="scene" width="720" height="264"></canvas></div>
      <div style="display:flex;flex-direction:column;gap:9px" id="list"></div>
      <button id="start" class="green" type="button">MULAI PETUALANGAN ▶</button>`;
    const labels = ['HP', 'ATK', 'GESIT'];
    Object.entries(HEROES).forEach(([key, h]) => {
      const b = document.createElement('button');
      b.type = 'button'; b.className = 'hero' + (state.hero === key ? ' on' : ''); b.dataset.hero = key; b.style.setProperty('--c', h.c);
      b.innerHTML = `<canvas width="48" height="44"></canvas><span class="info"><span class="name">${h.name.toUpperCase()}<em>${h.cls}</em></span>${h.desc}
        ${[h.bars[1], h.bars[0], h.bars[2]].map((v, i) => `<span class="bar">${labels[i]}<i><b style="width:${v * 25}%"></b></i></span>`).join('')}</span>`;
      b.onclick = () => { audio.wake(); audio.sfx('click'); state.hero = key; document.querySelectorAll('.hero').forEach((x) => x.classList.toggle('on', x === b)); };
      const pg = b.querySelector('canvas').getContext('2d'); pg.imageSmoothingEnabled = false;
      pg.drawImage(sprite('hero', key), 0, 0, SW, SH, 0, 2, SW, SH);
      $('list').appendChild(b);
    });
    $('start').onclick = () => { audio.wake(); audio.sfx('purify'); initWorld(); go('play'); chapterCard(2, 'Ferr Dadi Jahat'); };
  },

  play() {
    view.innerHTML = `<div class="row px" style="font-size:8px;line-height:1.6"><span id="phase" style="color:#fcd34d"></span><span style="color:#67e8f9">● AI TIM AKTIF</span></div>
      <div class="box stage"><canvas class="view" id="game" width="720" height="480"></canvas></div>
      <div id="under"></div>
      <div class="box pads">
        <div><button data-hold="left" type="button"><span>◀</span>MUNDUR</button><button data-hold="right" type="button"><span>▶</span>MAJU</button></div>
        <div><button data-tap="jump" class="cyan" type="button"><span>▲</span>LOMPAT</button><button data-tap="attack" class="red" type="button"><span>⚔</span>SERANG</button></div>
      </div>`;
    view.querySelectorAll('.pads button').forEach(bindPad);
    refreshPlayUI();
  },

  choice() {
    chapterCard(4, 'Yeyy Ferr Dadi Anak Baik 🥰'); audio.music('opening');
    view.innerHTML = `<div class="center fade"><div class="px kicker" style="color:#4ade80">CHAPTER 4</div><h2 class="px">"Yeyy Ferr Dadi Anak Baik 🥰"</h2></div>
      ${sceneHTML()}
      <p class="sub center">Roh jahat telah keluar dan Ferr kembali menjadi anak baik! Kini kalian berempat harus menentukan pilihan terakhir:</p>
      <div style="display:flex;flex-direction:column;gap:12px">
        <button id="exit" class="choice green" type="button">1. KELUAR DARI DUNIA PIKSEL<small>Kembali ke waktu yang sama sebelum tersedot masuk ke dalam game.</small></button>
        <button id="stay" class="choice gold" type="button">2. TETAP DI DUNIA PIKSEL<small>Bertahan di dunia pixel dan berkeliling desa bersama.</small></button>
      </div>`;
    $('exit').onclick = () => { audio.sfx('purify'); audio.music('happy'); go('happy'); };
    $('stay').onclick = () => { audio.sfx('bad'); audio.music('adventure'); state.badStep = 0; go('bad'); };
  },

  happy() {
    setBadge(4);
    view.innerHTML = `<div class="center fade"><span class="px tag green">HAPPY END</span><h2 class="px" style="color:#6ee7b7">PULANG KE WAKTU YANG SAMA</h2></div>
      ${sceneHTML()}${dlgHTML()}`;
    $('dExtra').innerHTML = '';
    showLine([['NARATOR', 'Ruww, Riss, Zamm, dan Ferr tiba kembali di waktu yang sama persis sebelum mereka tersedot masuk! Persahabatan mereka makin kompak, dan kaset misterius itu disimpan aman.']], 0, 'MAIN LAGI', restart);
  },

  bad() {
    setBadge(4);
    const last = state.badStep === 1;
    if (last) audio.music('bad');
    view.innerHTML = `<div class="center fade"><span class="px tag ${last ? 'red' : 'gold'}">${last ? 'BAD END' : 'AWAL BERTAHAN'}</span>
      <h2 class="px" ${last ? 'style="color:#fb7185"' : ''}>${last ? 'RAJA EGOIS & DESA HANCUR' : 'BERKELILING DESA BERSAMA'}</h2></div>
      ${sceneHTML()}${dlgHTML()}`;
    const text = last
      ? 'Beberapa hari berlalu, Ferr diangkat menjadi raja di sebuah desa. Namun sifat egois Ferr membuatnya mengambil keputusan seenaknya sendiri, hingga perlahan desa itu jatuh dan hancur!'
      : 'Ruww, Riss, Zamm, dan Ferr memilih tetap di dunia pixel. Awalnya mereka berempat berkeliling desa dengan penuh tawa dan rasa penasaran.';
    showLine([['NARATOR', text]], 0, last ? 'ULANG DARI CH.1' : 'LANJUTKAN HARI', () => {
      if (last) return restart();
      audio.sfx('bad'); state.badStep = 1; go('bad');
    });
    $('dCount').textContent = '';
    $('dExtra').innerHTML = last ? '<button id="back" class="mini" type="button">COBA PILIHAN LAIN</button>' : '';
    if (last) $('back').onclick = () => { audio.sfx('click'); go('choice'); };
  }
};
/* ---------- GAMEPLAY ---------- */
function fighter(role, x, isPlayer) {
  const h = HEROES[role];
  return { role, name: h.name, x, y: GY, vx: 0, vy: 0, face: 1, ground: true, hp: h.hp, max: h.hp, isPlayer,
    anim: 'idle', clock: Math.random() * 3, atkT: 0, cd: 0, inv: 0, land: 0 };
}
const foe = (x, hp, atk, a, b) => ({ x, y: GY, vx: 36, hp, max: hp, atk, face: 1, a, b, cd: 0, flash: 0, die: 0, half: 15 });
function initWorld() {
  const others = Object.keys(HEROES).filter((r) => r !== state.hero);
  Object.assign(state, { phase: 'explore', line: 0, cam: 0, shake: 0, stop: 0, banner: null, shots: [], parts: [], texts: [], rings: [] });
  state.player = fighter(state.hero, 80, true);
  state.team = [fighter(others[0], 50, false), fighter(others[1], 22, false)];
  state.foes = [foe(430, 72, 10, 340, 540), foe(820, 96, 12, 720, 950), foe(1040, 96, 12, 990, 1100)];
  state.boss = { x: 1360, y: GY, hp: 720, max: 720, atk: 16, face: -1, cd: 1.4, wind: 0, swing: 0, flash: 0, purified: false, half: 20 };
  audio.music('adventure');
}

function refreshPlayUI() {
  const p = state.phase, talking = p === 'preboss' || p === 'purified';
  $('phase').textContent = p === 'explore' ? 'CH.2: FERR DADI JAHAT' : 'CH.3: OPO SENG FERR RASAKNO';
  const under = $('under');
  if (!talking) {
    under.innerHTML = `<div class="hint">${p === 'explore' ? 'Jalan ke kanan menuju Kerajaan Kurcaci Hama & kalahkan hama penghalang!' : 'Serang Kurcaci Hama! Saat muncul tanda <b style="color:#fde047">!</b> cepat LOMPAT atau mundur.'}</div>`;
    return;
  }
  clearInput();
  under.innerHTML = dlgHTML();
  const pre = p === 'preboss', lines = pre ? CH3_PRE : CH3_POST;
  const step = () => showLine(lines, state.line, pre ? 'BERTARUNG!' : 'KE CHAPTER 4', (i) => {
    if (i < lines.length - 1) { state.line++; step(); }
    else if (pre) { state.phase = 'boss'; state.banner = { text: 'BERTARUNG!', t: 1.1 }; refreshPlayUI(); }
    else go('choice');
  });
  step();
}

function burst(x, y, color, n = 8, speed = 1, grav = 220) {
  for (let i = 0; i < n; i++) {
    const a = (Math.PI * 2 * i) / n + rnd(-.3, .3), v = rnd(35, 120) * speed;
    state.parts.push({ x, y, vx: Math.cos(a) * v, vy: Math.sin(a) * v - 30, size: Math.round(rnd(2, 4)), color, life: rnd(.3, .6), g: grav });
  }
}
const dust = (x, n = 4) => { for (let i = 0; i < n; i++) state.parts.push({ x: x + rnd(-8, 8), y: GY - 2, vx: rnd(-30, 30), vy: rnd(-30, -5), size: 3, color: '#d6d3d1aa', life: rnd(.2, .4), g: 40 }); };
const say = (x, y, text, color = '#fde047') => state.texts.push({ x: x + rnd(-6, 6), y, text, color, life: .8 });

/* satu serangan hanya boleh mengenai tiap target SEKALI (memakai Set "hit") */
function hurt(target, dmg, push, hit, color) {
  if (hit.has(target) || target.hp <= 0) return false;
  const isBoss = target === state.boss;
  if (isBoss && state.phase !== 'boss') return false;
  hit.add(target);
  target.hp = Math.max(0, target.hp - dmg); target.flash = .14;
  target.x = clamp(target.x + push * (isBoss ? .04 : .09), isBoss ? 1170 : 40, WORLD - 70);
  say(target.x, target.y - (isBoss ? 62 : 48), '-' + dmg, color);
  burst(target.x, target.y - 22, isBoss ? '#4ade80' : '#f87171', 7, .9);
  audio.sfx('hit');
  if (target.hp <= 0) {
    if (isBoss) purify();
    else { target.die = .5; say(target.x, target.y - 60, 'KALAH!', '#c084fc'); burst(target.x, target.y - 22, '#a855f7', 16, 1.3); }
  }
  return true;
}
const targets = () => state.phase === 'boss' ? [state.boss] : state.foes;
function meleeHit(f, reach, dmg, push, hit) {
  targets().forEach((t) => {
    const d = (t.x - f.x) * f.face;
    if (d > -14 && d < reach + t.half && Math.abs(f.y - t.y) < 50 && hurt(t, dmg, push * f.face, hit) && f.isPlayer) state.stop = .05;
  });
}
function attack(f) {
  if (f.cd > 0) return;
  const h = HEROES[f.role];
  f.atkT = ATK; f.cd = h.cd * (f.isPlayer ? 1 : 1.8);
  const dmg = f.isPlayer ? h.atk : Math.round(h.atk * .5), hit = new Set();
  if (f.role === 'ruww') {
    if (f.isPlayer) audio.sfx('sword');
    meleeHit(f, 40, dmg, 90, hit);
    state.shots.push({ kind: 'slash', x: f.x + f.face * 22, y: f.y - 20, vx: f.face * 290, life: .36, dmg, hit });
  } else if (f.role === 'riss') {
    if (f.isPlayer) audio.sfx('arrow');
    state.shots.push({ kind: 'arrow', x: f.x + f.face * 22, y: f.y - 20, vx: f.face * 430, life: .8, dmg, hit });
  } else {
    if (f.isPlayer) { audio.sfx('slam'); state.shake = .14; }
    meleeHit(f, 58, dmg, 175, hit);
    burst(f.x + f.face * 40, f.y - 12, '#facc15', 10, 1.1);
    state.rings.push({ x: f.x + f.face * 38, y: GY - 2, r: 6, life: .3, color: '#fde68a' });
  }
}

function purify() {
  const b = state.boss;
  b.purified = true; b.wind = b.swing = 0; b.y = GY;
  state.phase = 'purified'; state.line = 0; state.shake = .45;
  state.shots.length = 0;
  audio.sfx('purify'); audio.music('opening');
  for (let i = 0; i < 14; i++) state.parts.push({ x: b.x + rnd(-16, 16), y: b.y - rnd(8, 40), vx: rnd(-26, 26), vy: rnd(-60, -20), size: Math.round(rnd(4, 7)), color: i % 2 ? '#c084fc' : '#4ade80', life: rnd(1.4, 2.8), g: -30, ghost: true });
  state.rings.push({ x: b.x, y: b.y - 22, r: 8, life: .6, color: '#d9f99d' });
  say(b.x, b.y - 70, 'ROH JAHAT KELUAR!', '#86efac');
  state.team.forEach((c) => (c.atkT = 0));
  refreshPlayUI();
}

function physics(f, dt, minX) {
  f.vy += 760 * dt; f.x = clamp(f.x + f.vx * dt, minX, WORLD - 36); f.y += f.vy * dt;
  if (f.y >= GY) {
    if (!f.ground) { f.land = .12; dust(f.x, 5); }
    f.y = GY; f.vy = 0; f.ground = true;
  }
  const walked = f.ground && Math.abs(f.vx) > 8;
  const prev = Math.floor(f.clock * 11 / 3);
  f.anim = f.atkT > 0 ? 'attack' : !f.ground ? (f.vy < 0 ? 'jump' : 'fall') : walked ? 'walk' : 'idle';
  f.clock += dt;
  if (walked && Math.floor(f.clock * 11 / 3) !== prev) dust(f.x - f.face * 8, 2);
  ['atkT', 'cd', 'inv', 'land'].forEach((k) => (f[k] = Math.max(0, f[k] - dt)));
}
function damagePlayer(dmg, floor, from) {
  const p = state.player;
  p.hp = Math.max(floor, p.hp - dmg); p.inv = .75; state.shake = .16;
  p.x += p.x >= from ? 10 : -10;
  say(p.x, p.y - 50, '-' + dmg, '#f87171'); audio.sfx('hit');
}

function update(dt) {
  const p = state.player, b = state.boss;
  if (state.shake > 0) state.shake -= dt;
  if (state.banner && (state.banner.t -= dt) <= 0) state.banner = null;
  if (state.stop > 0) { state.stop -= dt; return; }       // hit-stop singkat

  const active = state.phase === 'explore' || state.phase === 'boss';
  const minX = state.phase === 'explore' ? 28 : 1140;
  if (state.phase === 'explore' && p.hp < p.max) p.hp = Math.min(p.max, p.hp + dt * 3);

  const dir = active ? (state.input.right ? 1 : 0) - (state.input.left ? 1 : 0) : 0;
  p.vx = dir * HEROES[p.role].speed;
  if (dir) p.face = dir;
  if (active && state.input.jump && p.ground) { p.vy = -330; p.ground = false; audio.sfx('jump'); dust(p.x, 6); }
  if (active && state.input.attack) attack(p);
  state.input.jump = state.input.attack = false;
  physics(p, dt, minX);

  state.team.forEach((c, i) => {
    const ranged = c.role === 'riss';
    let tx = p.x - p.face * (42 + i * 38), wantAtk = false, look = 0;
    const t = active && targets().find((e) => e.hp > 0 && Math.abs(e.x - p.x) < 150);
    if (t) {
      const dx = t.x - c.x; look = Math.sign(dx) || 1;
      tx = t.x - look * (ranged ? 96 : 34 + i * 12);
      wantAtk = Math.abs(dx) < (ranged ? 160 : 56);
    }
    const d = tx - c.x;
    c.vx = Math.abs(d) > 8 ? Math.sign(d) * Math.min(HEROES[c.role].speed * .95, Math.abs(d) * 7) : 0;
    c.face = look || (c.vx ? Math.sign(c.vx) : p.face);
    if (c.ground && (Math.abs(d) > 130 || (!p.ground && Math.abs(d) > 45))) { c.vy = -300; c.ground = false; }
    if (wantAtk) attack(c);
    physics(c, dt, minX - 30);
  });

  state.foes.forEach((e) => {
    e.flash = Math.max(0, e.flash - dt);
    if (e.hp <= 0) { e.die = Math.max(0, e.die - dt); return; }
    e.cd = Math.max(0, e.cd - dt);
    const d = p.x - e.x;
    if (active && Math.abs(d) < 130) {
      e.face = Math.sign(d) || 1;
      if (Math.abs(d) > 34) e.x += e.face * 52 * dt;
      else if (e.cd <= 0 && p.inv <= 0 && p.y > GY - 30) { e.cd = 1.1; damagePlayer(e.atk, 25, e.x); }
    } else {
      e.x += e.vx * dt;
      if (e.x < e.a) { e.x = e.a; e.vx = Math.abs(e.vx); }
      if (e.x > e.b) { e.x = e.b; e.vx = -Math.abs(e.vx); }
      e.face = Math.sign(e.vx);
    }
  });

  if (state.phase === 'explore' && p.x >= 1165) {
    state.phase = 'preboss'; state.line = 0; state.shots.length = 0;
    p.x = 1220; p.face = 1;
    state.team.forEach((c, i) => { c.x = 1180 - i * 40; c.face = 1; });
    audio.music('boss'); chapterCard(3, 'Opo Seng Ferr Rasakno'); refreshPlayUI();
    return;
  }

  b.flash = Math.max(0, b.flash - dt);
  if (state.phase === 'boss') {
    const d = p.x - b.x;
    b.cd = Math.max(0, b.cd - dt); b.swing = Math.max(0, b.swing - dt);
    if (b.wind > 0) {                                      // ancang-ancang, bisa dihindari
      b.wind -= dt;
      if (b.wind <= 0) {
        b.swing = .3; audio.sfx('slam'); state.shake = .14;
        state.rings.push({ x: b.x + b.face * 34, y: GY - 2, r: 8, life: .35, color: '#4ade80' });
        burst(b.x + b.face * 36, GY - 14, '#4ade80', 12, 1.1);
        const ahead = (p.x - b.x) * b.face;
        if (ahead > -20 && ahead < 84 && p.y > GY - 28 && p.inv <= 0) damagePlayer(b.atk, 20, b.x);
      }
    } else if (b.swing <= 0) {
      b.face = Math.sign(d) || 1;
      if (Math.abs(d) > 58) b.x += b.face * (b.hp < b.max / 2 ? 80 : 62) * dt;
      else if (b.cd <= 0) { b.wind = .5; b.cd = b.hp < b.max / 2 ? 1.25 : 1.7; audio.sfx('warn'); }
    }
  } else if (state.phase !== 'purified') b.face = -1;

  for (let i = state.shots.length - 1; i >= 0; i--) {
    const s = state.shots[i];
    s.x += s.vx * dt; s.life -= dt;
    let stopped = false;
    for (const t of targets()) {
      if (Math.abs(s.x - t.x) < t.half + 10 && Math.abs(s.y - (t.y - 20)) < 28 && hurt(t, s.dmg, Math.sign(s.vx) * 60, s.hit, '#fde047')) {
        if (s.kind === 'arrow') { stopped = true; break; }
      }
    }
    if (stopped || s.life <= 0) state.shots.splice(i, 1);
  }
}

function updateFx(dt) {
  const keep = (arr, fn) => { for (let i = arr.length - 1; i >= 0; i--) { const o = arr[i]; o.life -= dt; if (o.life <= 0) arr.splice(i, 1); else fn(o); } };
  keep(state.parts, (o) => { o.x += o.vx * dt; o.y += o.vy * dt; o.vy += o.g * dt; });
  keep(state.texts, (o) => (o.y -= 26 * dt));
  keep(state.rings, (o) => (o.r += 150 * dt));
  if (state.screen === 'play') {
    const p = state.player, talking = state.phase === 'preboss' || state.phase === 'purified';
    const want = talking ? (p.x + state.boss.x) / 2 - W / 2 : p.x - W * .38;
    state.cam = lerp(state.cam, clamp(want, 0, WORLD - W), Math.min(1, dt * 6));
  }
}
/* ---------- LATAR & RENDER ---------- */
const mix = (a, b, t) => {
  const p = (h, i) => parseInt(h.slice(1 + i * 2, 3 + i * 2), 16);
  return '#' + [0, 1, 2].map((i) => Math.round(lerp(p(a, i), p(b, i), t)).toString(16).padStart(2, '0')).join('');
};
const seeded = (i) => { const v = Math.sin(i * 127.1) * 43758.5453; return v - Math.floor(v); };
function glow(g, x, y, r, color, alpha = .6) {
  const gr = g.createRadialGradient(x, y, 0, x, y, r);
  gr.addColorStop(0, color); gr.addColorStop(1, 'transparent');
  g.save(); g.globalAlpha = alpha; g.fillStyle = gr; g.fillRect(x - r, y - r, r * 2, r * 2); g.restore();
}
function label(g, text, x, y, color = '#fff', size = 7, align = 'center') {
  g.font = `${size}px "Press Start 2P", monospace`; g.textAlign = align; g.lineJoin = 'round';
  g.lineWidth = 3; g.strokeStyle = '#050814'; g.strokeText(text, Math.round(x), Math.round(y));
  g.fillStyle = color; g.fillText(text, Math.round(x), Math.round(y));
}
function cloud(g, x, y, c) { R(g, x, y, 44, 9, c); R(g, x + 8, y - 6, 24, 6, c); R(g, x + 14, y - 10, 12, 4, c); R(g, x + 6, y + 9, 30, 3, c); }
function hills(g, offset, base, amp, color) {
  for (let x = 0; x < W; x += 4) {
    const wx = x + offset, h = Math.round((Math.sin(wx / 53) + Math.sin(wx / 23) * .4 + 1.5) * amp / 4) * 4;
    R(g, x, base - h, 4, h, color);
  }
}
function tree(g, x, y, t, s = 1) {
  const sw = Math.round(Math.sin(t * 1.6 + x) * 1.5);
  R(g, x - 4 * s, y - 34 * s, 8 * s, 34 * s, '#5c3a21'); R(g, x - 4 * s, y - 34 * s, 3 * s, 34 * s, '#7c4f2c');
  R(g, x - 20 * s + sw, y - 52 * s, 40 * s, 20 * s, '#15803d'); R(g, x - 15 * s + sw, y - 64 * s, 30 * s, 14 * s, '#16a34a');
  R(g, x - 8 * s + sw, y - 72 * s, 16 * s, 9 * s, '#22c55e'); R(g, x - 15 * s + sw, y - 58 * s, 9 * s, 5 * s, '#4ade80'); R(g, x + 6 * s + sw, y - 42 * s, 8 * s, 5 * s, '#166534');
}
function flame(g, x, y, t, c1 = '#22c55e', c2 = '#d9f99d') {
  const k = Math.floor(t * 12 + x) % 3;
  R(g, x - 3, y - 6 - k, 6, 6 + k, c1); R(g, x - 1, y - 9 - ((k + 1) % 3), 3, 4, c1); R(g, x - 1, y - 4, 3, 4, c2);
}
function castle(g, x, y, t) {
  const D = '#12131f', M = '#1b1e30';
  R(g, x - 52, y - 44, 18, 44, D); R(g, x + 34, y - 44, 18, 44, D); R(g, x - 36, y - 34, 72, 34, M); R(g, x - 20, y - 70, 40, 70, M);
  [-52, -44, -36, 34, 42, 50].forEach((d) => R(g, x + d, y - 49, 5, 5, D));
  [[-20, -1], [14, 1]].forEach(([d, s]) => { R(g, x + d, y - 82, 6, 13, '#3f475c'); R(g, x + d + s * 4, y - 90, 5, 10, '#59627a'); R(g, x + d + s * 7, y - 94, 4, 5, '#7b849c'); });
  const gl = .35 + Math.sin(t * 3) * .1;
  [[-3, -54, 6, 9], [-43, -34, 4, 7], [41, -34, 4, 7], [-24, -22, 4, 6], [20, -22, 4, 6]].forEach(([dx, dy, w, h]) => { glow(g, x + dx + w / 2, y + dy + h / 2, 11, '#4ade80', gl); R(g, x + dx, y + dy, w, h, '#4ade80'); });
  R(g, x - 8, y - 18, 16, 18, '#07080f'); R(g, x - 6, y - 15, 12, 15, '#14532d');
}

function drawWorld(g) {
  const t = state.t, cam = state.cam, k = clamp((cam - 700) / 380, 0, 1), HZ = 146;
  const sky = g.createLinearGradient(0, 0, 0, HZ);
  sky.addColorStop(0, mix('#2f9ee8', '#171330', k)); sky.addColorStop(.65, mix('#a5def9', '#3b3158', k)); sky.addColorStop(1, mix('#fde9b8', '#2f5d50', k));
  g.fillStyle = sky; g.fillRect(-8, -8, W + 16, HZ + 16);
  if (k > 0) for (let i = 0; i < 34; i++) { g.globalAlpha = k * (.4 + .6 * Math.abs(Math.sin(t * 1.5 + i))); R(g, seeded(i) * W, seeded(i + 40) * 90, 1, 1, '#fff'); } g.globalAlpha = 1;
  const sx = 292, sy = 52 + k * 8;
  glow(g, sx, sy, 38, k > .5 ? '#a7f3d0' : '#fff7c2', .7);
  g.fillStyle = mix('#fff3a3', '#d6f5e3', k); g.beginPath(); g.arc(sx, sy, 13, 0, 7); g.fill();
  if (k > .5) { R(g, sx - 6, sy - 4, 4, 4, '#a7c4bc'); R(g, sx + 3, sy + 3, 3, 3, '#a7c4bc'); }
  for (let i = 0; i < 4; i++) cloud(g, ((i * 131 - cam * .15 + t * 5) % 480 + 480) % 480 - 60, 42 + seeded(i) * 40, mix('#ffffff', '#4d4570', k));
  hills(g, cam * .2, HZ, 22, mix('#7cb8c9', '#282548', k));
  // laut
  R(g, -8, HZ, W + 16, GY - HZ, mix('#2f86d6', '#223246', k));
  for (let i = 0; i < 40; i++) {
    const y = HZ + 3 + seeded(i) * (GY - HZ - 8), x = ((seeded(i + 7) * W + Math.sin(t + i) * 8 - cam * .3) % W + W) % W;
    R(g, x, y, 4 + seeded(i + 3) * 10, 1, mix('#bfdbfe', '#34d399', k));
  }
  const cx = 1180 - cam * .78;
  if (cx < W + 90) { R(g, cx - 74, HZ + 4, 148, 10, '#10111c'); R(g, cx - 60, HZ + 14, 120, 6, '#0c0d16'); castle(g, cx, HZ + 6, t); }
  if (k < 1) { g.globalAlpha = 1 - k; hills(g, cam * .5 + 90, GY, 12, '#4d9a52'); g.globalAlpha = 1; }

  g.save(); g.translate(-Math.round(cam), 0);
  [150, 300, 470, 690, 880, 1010].forEach((x, i) => tree(g, x, GY, t, i % 2 ? .8 : 1.05));
  // gerbang kerajaan
  [1128, 1190].forEach((x) => { R(g, x, GY - 74, 10, 74, '#1e293b'); R(g, x + 2, GY - 74, 3, 74, '#334155'); R(g, x - 3, GY - 82, 16, 8, '#334155'); flame(g, x + 5, GY - 83, t); glow(g, x + 5, GY - 88, 20, '#4ade80', .5); });
  R(g, 1128, GY - 68, 72, 8, '#334155'); label(g, 'KERAJAAN', 1164, GY - 74, '#86efac', 6);
  [1262, 1330, 1468, 1560, 1660].forEach((x, i) => {
    R(g, x, GY - 10, 26, 10, '#232c3d'); R(g, x + 4, GY - 16, 16, 6, '#334155'); R(g, x + 6, GY - 16, 7, 2, '#475569');
    R(g, x - 4, GY - 14 - (i % 2) * 4, 3, 14 + (i % 2) * 4, '#14532d'); R(g, x + 29, GY - 20, 3, 20, '#14532d'); R(g, x + 25, GY - 17, 5, 2, '#166534');
    if (i % 2 === 0) { R(g, x + 40, GY - 26, 3, 26, '#1e293b'); flame(g, x + 41, GY - 26, t); glow(g, x + 41, GY - 30, 18, '#4ade80', .45); }
  });
  g.restore();

  // tanah
  const kg = clamp((cam - 800) / 340, 0, 1);
  R(g, -8, GY, W + 16, H - GY + 8, mix('#4a3220', '#161b25', kg));
  R(g, -8, GY, W + 16, 7, mix('#65a30d', '#31522b', kg)); R(g, -8, GY, W + 16, 2, mix('#a3e635', '#4d7c45', kg));
  for (let i = Math.floor(cam / 12) - 1; i < (cam + W) / 12 + 1; i++) {
    const x = i * 12 - cam, r = seeded(i);
    R(g, x + r * 8, GY - 2 - (r > .6 ? 2 : 0), 2, 4, mix('#84cc16', '#3f6b39', kg));
    R(g, x + seeded(i + 5) * 9, GY + 12 + seeded(i + 9) * 24, 5, 3, mix('#6b4a2f', '#252d3b', kg));
    if (r > .86 && kg < .5) { R(g, x + 4, GY - 5, 2, 5, '#4d7c0f'); R(g, x + 3, GY - 7, 4, 3, i % 2 ? '#f9a8d4' : '#fde047'); }
  }

  g.save(); g.translate(-Math.round(cam), 0);
  const frame = (a) => Math.floor(a.clock * (a.anim === 'walk' ? 11 : 4));
  const atkFrame = (a) => Math.floor((1 - a.atkT / ATK) * 4);
  state.foes.forEach((e) => {
    if (e.hp <= 0) { if (e.die > 0) put(g, sprite('hero', 'hama', 'idle', 0), e.x, e.y, { s: 1.2, face: e.face, rot: (.5 - e.die) * 3 * -e.face, alpha: e.die * 2, flash: e.die > .35 }); return; }
    put(g, sprite('hero', 'hama', 'walk', Math.floor(t * 8 + e.a)), e.x, e.y, { s: 1.2, face: e.face, flash: e.flash > 0 });
    R(g, e.x - 17, e.y - 50, 34, 5, '#0f172a'); R(g, e.x - 16, e.y - 49, 32 * e.hp / e.max, 3, '#ef4444');
  });

  const b = state.boss;
  if (state.phase !== 'explore') {
    if (!b.purified) {
      glow(g, b.x, b.y - 26, 46 + Math.sin(t * 4) * 5, '#22c55e', .45);
      if (Math.random() < .25) state.parts.push({ x: b.x + rnd(-18, 18), y: b.y - rnd(0, 20), vx: 0, vy: rnd(-40, -20), size: 2, color: '#4ade80', life: .8, g: 0 });
      const anim = b.wind > 0 || b.swing > 0 ? 'attack' : state.phase === 'boss' && Math.abs(state.player.x - b.x) > 58 ? 'walk' : 'idle';
      put(g, sprite('hero', 'hama', anim, anim === 'attack' ? (b.wind > 0 ? 0 : 1) : Math.floor(t * (anim === 'walk' ? 8 : 3))), b.x, b.y, { s: 2, face: b.face, flash: b.flash > 0 });
      R(g, b.x - 33, b.y - 78, 66, 7, '#050814'); R(g, b.x - 32, b.y - 77, 64 * b.hp / b.max, 5, '#22c55e'); R(g, b.x - 32, b.y - 77, 64 * b.hp / b.max, 2, '#86efac');
      label(g, 'KURCACI HAMA', b.x, b.y - 83, '#86efac');
      if (b.wind > 0) label(g, '!', b.x + b.face * 28, b.y - 52, '#fde047', 16);
    } else {
      glow(g, b.x, b.y - 22, 34, '#fef9c3', .5);
      put(g, sprite('kid', 'ferr', 'idle', Math.floor(t * 3)), b.x, b.y, { s: 1.5 });
      label(g, 'FERR', b.x, b.y - 52, '#fde047');
    }
  }

  const drawFighter = (f) => {
    const sq = f.land > 0 ? f.land / .12 : 0;
    const hidden = f.inv > 0 && Math.floor(t * 24) % 2 === 0;
    put(g, sprite('hero', f.role, f.anim, f.anim === 'attack' ? atkFrame(f) : frame(f)), f.x, f.y,
      { face: f.face, ground: GY, alpha: hidden ? .35 : 1, sx: 1 + sq * .14, sy: 1 - sq * .14 });
    if (f.atkT > 0 && f.role === 'ruww') {                  // busur tebasan
      const q = 1 - f.atkT / ATK;
      g.save(); g.translate(f.x + f.face * 8, f.y - 22); g.scale(f.face, 1); g.lineCap = 'round';
      [['#38bdf8', 8], ['#fff', 3]].forEach(([c, w]) => { g.strokeStyle = c; g.lineWidth = w * (1 - q); g.beginPath(); g.arc(0, 0, 30, -1.7 + q, .2 + q * 1.2); g.stroke(); });
      g.restore();
    }
    label(g, (f.isPlayer ? '▼ ' : '') + f.name.toUpperCase(), f.x, f.y - (f.isPlayer ? 52 : 47), f.isPlayer ? '#7dd3fc' : '#cbd5e1', 6);
  };
  state.team.forEach(drawFighter);
  drawFighter(state.player);

  state.shots.forEach((s) => {
    const d = Math.sign(s.vx);
    if (s.kind === 'arrow') {
      for (let i = 1; i <= 4; i++) { g.globalAlpha = .5 - i * .1; R(g, s.x - d * i * 10 - 4, s.y - 1, 8, 1, '#fef08a'); }
      g.globalAlpha = 1; R(g, s.x - 9, s.y - 1, 18, 2, '#fde68a'); R(g, s.x + d * 8 - 2, s.y - 2, 4, 4, '#f8fafc'); R(g, s.x - d * 9 - 2, s.y - 3, 4, 6, '#f87171');
    } else {
      g.save(); g.translate(s.x, s.y); g.scale(d, 1); glow(g, 0, 0, 20, '#38bdf8', .6);
      g.globalAlpha = Math.min(1, s.life * 5);
      [['#38bdf8', 7], ['#fff', 3]].forEach(([c, w]) => { g.strokeStyle = c; g.lineWidth = w; g.beginPath(); g.arc(-8, 0, 14, -1.1, 1.1); g.stroke(); });
      g.restore();
    }
  });
  drawFx(g);
  g.restore();

  // atmosfer depan
  for (let i = 0; i < 22; i++) {
    const x = ((seeded(i + 11) * W + Math.sin(t * .8 + i) * 14 - cam * 1.1 + (k < .5 ? t * 14 : 0)) % W + W) % W;
    const y = k < .5 ? (seeded(i + 90) * 180 + t * 16) % 190 : 90 + seeded(i + 90) * 100 + Math.sin(t * 2 + i) * 6;
    if (k < .5) { if (i < 10) R(g, x, y, 3, 2, i % 2 ? '#bef264' : '#fde047'); }
    else { g.globalAlpha = .3 + .7 * Math.abs(Math.sin(t * 2 + i * 3)); R(g, x, y, 2, 2, '#bbf7d0'); g.globalAlpha = 1; }
  }
  if (k > 0) for (let i = 0; i < 6; i++) { const x = ((i * 90 + t * (6 + i)) % 460) - 60; g.globalAlpha = .09 * k; R(g, x, 172 + (i % 3) * 12, 90, 10, '#4ade80'); R(g, x + 16, 168 + (i % 3) * 12, 52, 4, '#4ade80'); } g.globalAlpha = 1;
  const vg = g.createRadialGradient(W / 2, H / 2, 90, W / 2, H / 2, 240);
  vg.addColorStop(0, 'transparent'); vg.addColorStop(1, 'rgba(2,4,12,.5)'); g.fillStyle = vg; g.fillRect(-8, -8, W + 16, H + 16);
}
function drawFx(g) {
  state.rings.forEach((r) => { g.strokeStyle = r.color; g.globalAlpha = clamp(r.life * 3, 0, 1); g.lineWidth = 2; g.beginPath(); g.ellipse(r.x, r.y, r.r, r.r * .35, 0, 0, 7); g.stroke(); });
  state.parts.forEach((p) => {
    g.globalAlpha = clamp(p.life * 3, 0, 1);
    if (p.ghost) { glow(g, p.x, p.y, p.size * 2.4, p.color, .5); R(g, p.x - p.size / 2, p.y - p.size / 2, p.size, p.size + 2, p.color); R(g, p.x - 2, p.y - 1, 1, 2, '#111'); R(g, p.x + 1, p.y - 1, 1, 2, '#111'); }
    else R(g, p.x, p.y, p.size, p.size, p.color);
  });
  g.globalAlpha = 1;
  state.texts.forEach((x) => label(g, x.text, x.x, x.y, x.color, 8));
}
function drawHud(g) {
  const p = state.player, ratio = p.hp / p.max;
  R(g, 7, 7, 142, 28, 'rgba(5,8,20,.82)'); R(g, 7, 7, 142, 1, '#94a3b8');
  g.drawImage(sprite('hero', p.role), 12, 8, 24, 22, 9, 9, 26, 24);
  label(g, `${p.name.toUpperCase()} ${Math.ceil(p.hp)}`, 40, 18, '#fff', 7, 'left');
  R(g, 40, 23, 102, 7, '#1e293b'); R(g, 40, 23, 102 * ratio, 7, ratio > .35 ? '#22c55e' : '#ef4444'); R(g, 40, 23, 102 * ratio, 2, '#ffffff66');
  const goal = state.phase === 'explore' ? 'KE KERAJAAN →' : state.phase === 'boss' ? 'BOSS: HAMA' : state.phase === 'preboss' ? 'KERAJAAN' : 'TAMAT CH.3';
  R(g, W - 112, 7, 105, 17, 'rgba(5,8,20,.82)'); label(g, goal, W - 13, 19, '#fde047', 7, 'right');
  if (state.phase === 'explore') { R(g, W - 108, 28, 98, 3, '#0f172a'); R(g, W - 108, 28, 98 * clamp((p.x - 80) / 1085, 0, 1), 3, '#fde047'); }
  if (state.banner) label(g, state.banner.text, W / 2, 96, '#fde047', 18);
}

/* ---------- ADEGAN CERITA (360 x 270) ---------- */
function room(g, t, on) {
  R(g, 0, 0, 360, 270, '#10131f'); R(g, 0, 196, 360, 74, '#1a1520');
  for (let y = 204; y < 270; y += 16) R(g, 0, y, 360, 1, '#231c2a');
  for (let x = 12; x < 360; x += 30) R(g, x, 0, 1, 196, '#141828');
  R(g, 24, 26, 62, 54, '#334155'); R(g, 28, 30, 54, 46, '#0b1535'); R(g, 54, 30, 2, 46, '#334155');
  R(g, 66, 38, 9, 9, '#fef9c3'); [[36, 40], [44, 62], [71, 66]].forEach(([x, y]) => R(g, x, y, 1, 1, '#fff'));
  g.fillStyle = '#e2e8f0'; g.beginPath(); g.arc(306, 50, 18, 0, 7); g.fill(); g.strokeStyle = '#475569'; g.lineWidth = 3; g.stroke();
  R(g, 305, 39, 2, 12, '#0f172a'); R(g, 306, 49, 9, 2, '#0f172a');
  R(g, 112, 168, 136, 12, '#3b2a24'); R(g, 120, 180, 8, 24, '#2a1d19'); R(g, 232, 180, 8, 24, '#2a1d19');
  R(g, 128, 82, 104, 86, '#262b38'); R(g, 132, 86, 96, 78, '#3a4152'); R(g, 140, 94, 70, 56, '#05070d');
  R(g, 215, 100, 8, 8, '#64748b'); R(g, 215, 114, 8, 8, '#64748b'); R(g, 217, 142, 4, 4, on ? '#4ade80' : '#7f1d1d');
  R(g, 160, 66, 2, 16, '#64748b'); R(g, 196, 66, 2, 16, '#64748b'); R(g, 162, 78, 34, 4, '#475569');
  R(g, 156, 170, 48, 9, '#475569'); R(g, 164, 170, 20, 3, '#0f172a');
}
function screenGlow(g, t) {
  for (let y = 94; y < 150; y += 3) for (let x = 140; x < 210; x += 5) R(g, x, y, 5, 3, ['#e2e8f0', '#94a3b8', '#f8fafc', '#7dd3fc'][Math.floor(Math.random() * 4)]);
  glow(g, 175, 122, 170, '#bfdbfe', .28 + Math.sin(t * 9) * .03);
}
function drawIntro(g) {
  const line = state.line, T = state.sceneT, t = state.t;
  const warpT = state.warp >= 0 ? state.warp : line === 3 ? 0 : -1;
  const on = line >= 2;
  room(g, t, on);
  if (on) screenGlow(g, t); else glow(g, 175, 190, 130, '#fbbf24', .16);
  const spots = [[58, 232, 1], [112, 250, 1], [248, 250, -1], [304, 232, -1]];
  // cuplikan: berkumpul -> kaset -> TV menyala -> tersedot
  const pull = line === 3 ? (state.warp >= 0 ? clamp(state.warp / 1.3, 0, 1) : clamp(T / 3, 0, .35)) : 0;
  KIDS.forEach((k, i) => {
    const [x, y, face] = spots[i];
    const e = pull * pull, ang = t * 6 + i * 1.57, r = Math.sin(pull * Math.PI) * 34;
    const px = lerp(x, 175, e) + (pull ? Math.cos(ang) * r : 0), py = lerp(y, 134, e) + (pull ? Math.sin(ang) * r * .6 : 0);
    const anim = line === 2 && k === 'ruww' ? 'cheer' : 'idle';
    put(g, sprite('kid', k, anim, Math.floor(t * 2.5 + i)), px, py,
      { s: 2 * (1 - e * .9), face, rot: pull * pull * 9 * face, shadow: !pull, flash: pull > .85, alpha: pull > .97 ? 0 : 1 });
    if (!pull) label(g, k.toUpperCase(), x, y + 14, '#e2e8f0', 7);
  });
  if (line === 1) {
    const y = 130 + Math.sin(t * 2.5) * 5;
    glow(g, 74, y, 46, '#fde047', .55);
    R(g, 60, y - 18, 28, 34, '#475569'); R(g, 63, y - 15, 22, 21, '#fbbf24'); label(g, '?', 75, y, '#7c2d12', 12);
    for (let i = 0; i < 4; i++) R(g, 62 + i * 7, y + 10, 4, 8, '#94a3b8');
    for (let i = 0; i < 6; i++) R(g, 74 + Math.cos(t * 2 + i) * 30, y + Math.sin(t * 2 + i) * 24, 2, 2, '#fef9c3');
  }
  if (line === 3) {
    g.save(); g.translate(175, 122);
    for (let i = 0; i < 60; i++) {
      const a = i * .5 + t * 5, r = ((i * 7 - t * 90) % 120 + 120) % 120;
      R(g, Math.cos(a) * r, Math.sin(a) * r * .7, 3, 3, ['#67e8f9', '#c084fc', '#fff'][i % 3]);
    }
    g.restore();
    glow(g, 175, 122, 70 + pull * 200, '#ffffff', .35 + pull * .5);
    if (state.warp > 1.2) { g.globalAlpha = clamp((state.warp - 1.2) * 3, 0, 1); R(g, 0, 0, 360, 270, '#fff'); g.globalAlpha = 1; }
  }
}
function drawFriends(g) { // layar pilih karakter (360 x 132)
  const t = state.t;
  const gr = g.createLinearGradient(0, 0, 0, 132); gr.addColorStop(0, '#1b1640'); gr.addColorStop(1, '#245149');
  g.fillStyle = gr; g.fillRect(0, 0, 360, 132);
  for (let i = 0; i < 40; i++) R(g, (seeded(i) * 360 + t * 4) % 360, seeded(i + 9) * 90, 1, 1, '#fff');
  R(g, 0, 108, 360, 24, '#162032'); R(g, 0, 108, 360, 3, '#3f6b39');
  ['ruww', 'riss', 'zamm'].forEach((r, i) => {
    const x = 46 + i * 68, on = state.hero === r;
    if (on) { glow(g, x, 90, 42, HEROES[r].c, .6); label(g, '▼', x, 36 + Math.sin(t * 5) * 3, HEROES[r].c, 9); }
    put(g, sprite('hero', r, on ? 'walk' : 'idle', Math.floor(t * (on ? 9 : 3) + i)), x, 108, { s: 1.7 });
    label(g, r.toUpperCase(), x, 124, on ? '#fff' : '#94a3b8', 7);
  });
  glow(g, 296, 84, 48, '#22c55e', .55 + Math.sin(t * 3) * .1);
  put(g, sprite('hero', 'hama', 'idle', Math.floor(t * 3)), 296, 108, { s: 2, face: -1 });
  label(g, 'FERR!', 296, 124, '#fb7185', 7);
}
function drawChoice(g) {
  const t = state.t;
  const gr = g.createLinearGradient(0, 0, 0, 270); gr.addColorStop(0, '#2f6fd6'); gr.addColorStop(.7, '#fdba74'); gr.addColorStop(1, '#fde68a');
  g.fillStyle = gr; g.fillRect(0, 0, 360, 270);
  glow(g, 180, 190, 120, '#fff7c2', .8);
  cloud(g, (t * 8) % 440 - 60, 52, '#fff'); cloud(g, (t * 5 + 220) % 440 - 60, 88, '#ffedd5');
  R(g, 0, 214, 360, 56, '#3f6212'); R(g, 0, 214, 360, 7, '#84cc16');
  tree(g, 26, 214, t, 1.2); tree(g, 334, 214, t, 1.2);
  KIDS.forEach((k, i) => {
    const jump = Math.max(0, Math.sin(t * 4 + i * 1.3)) * 14, x = 92 + i * 59;
    put(g, sprite('kid', k, jump > 3 ? 'cheer' : 'idle', Math.floor(t * 2 + i)), x, 224 - jump, { s: 2, ground: 224 });
    label(g, k.toUpperCase(), x, 244, '#fff', 7);
  });
  confetti(g, t);
}
function confetti(g, t) {
  for (let i = 0; i < 46; i++) R(g, (seeded(i) * 360 + Math.sin(t * 2 + i) * 12 + 360) % 360, (seeded(i + 60) * 270 + t * (24 + seeded(i + 5) * 30)) % 270, 3, 5, ['#f472b6', '#fde047', '#4ade80', '#67e8f9'][i % 4]);
}
function drawHappy(g) {
  const t = state.t;
  room(g, t, false); glow(g, 175, 150, 220, '#fbbf24', .32);
  R(g, 266, 176, 48, 28, '#7c4f2c'); R(g, 266, 176, 48, 6, '#a16207'); label(g, 'AMAN', 290, 196, '#fde68a', 6);
  KIDS.forEach((k, i) => {
    const x = [52, 108, 246, 316][i], jump = Math.max(0, Math.sin(t * 3 + i * 1.6)) * 8;
    put(g, sprite('kid', k, jump > 3 ? 'cheer' : 'idle', Math.floor(t * 2 + i)), x, 250 - jump, { s: 2, ground: 250 });
    label(g, k === 'ferr' ? 'FERR ♥' : k.toUpperCase(), x, 264, '#fde68a', 7);
  });
  label(g, 'WAKTU YANG SAMA', 306, 84, '#67e8f9', 6);
}
function house(g, x, y, roof, ruined) {
  if (!ruined) {
    R(g, x, y - 42, 58, 42, '#d6b48c'); for (let i = 0; i < 5; i++) R(g, x - 6 + i * 7, y - 46 - i * 6, 70 - i * 14, 6, roof);
    R(g, x + 23, y - 24, 13, 24, '#5c3a21'); R(g, x + 6, y - 30, 11, 11, '#fde68a'); R(g, x + 42, y - 30, 11, 11, '#fde68a');
  } else {
    R(g, x, y - 26, 20, 26, '#4b4038'); R(g, x + 20, y - 14, 20, 14, '#3a322d'); R(g, x + 40, y - 34, 18, 34, '#4b4038');
    R(g, x + 6, y - 32, 8, 6, '#292524'); R(g, x + 30, y - 6, 34, 6, '#292524'); R(g, x + 5, y - 18, 9, 9, '#0c0a09');
  }
}
function drawVillage(g) {
  const t = state.t, bad = state.badStep === 1;
  const gr = g.createLinearGradient(0, 0, 0, 220);
  gr.addColorStop(0, bad ? '#1c0a12' : '#38bdf8'); gr.addColorStop(1, bad ? '#9a3412' : '#d9f99d');
  g.fillStyle = gr; g.fillRect(0, 0, 360, 270);
  hills(g, 40, 214, 26, bad ? '#2a1418' : '#65a30d');
  if (!bad) { cloud(g, (t * 9) % 440 - 60, 46, '#fff'); cloud(g, (t * 6 + 200) % 440 - 60, 78, '#f0f9ff'); }
  house(g, 14, 214, '#b91c1c', bad); house(g, 140, 206, '#1d4ed8', bad); house(g, 284, 214, '#b45309', bad);
  R(g, 0, 214, 360, 56, bad ? '#27201d' : '#a16207'); R(g, 0, 214, 360, 5, bad ? '#44403c' : '#65a30d');
  if (bad) {
    [30, 60, 160, 306, 340].forEach((x, i) => {
      for (let j = 0; j < 7; j++) { const q = (t * .25 + j / 7 + i * .13) % 1; g.globalAlpha = (1 - q) * .45; const s = 8 + q * 20; R(g, x + Math.sin(q * 5 + i) * 10 - s / 2, 190 - q * 150, s, s, '#44403c'); } g.globalAlpha = 1;
      flame(g, x, 212, t, '#f97316', '#fde047'); flame(g, x + 8, 214, t + .3, '#dc2626', '#fb923c'); glow(g, x, 200, 34, '#f97316', .4);
    });
    R(g, 150, 188, 60, 60, '#7c2d12'); R(g, 144, 168, 12, 80, '#b45309'); R(g, 204, 168, 12, 80, '#b45309'); R(g, 150, 176, 60, 14, '#991b1b');
    put(g, sprite('kid', 'ferr'), 180, 246, { s: 2.4 });
    R(g, 163, 181, 34, 8, '#facc15'); [163, 178, 192].forEach((x) => R(g, x, 173, 5, 9, '#facc15')); R(g, 178, 183, 5, 4, '#dc2626');
    [['ruww', 54, 1], ['riss', 100, 1], ['zamm', 290, -1]].forEach(([k, x, face]) => put(g, sprite('kid', k, 'idle', 0), x, 258, { s: 1.7, face, sy: .94, rot: .06 * face }));
    label(g, 'RAJA FERR', 180, 262, '#fde047', 8);
    for (let i = 0; i < 24; i++) R(g, (seeded(i) * 360 + Math.sin(t + i) * 10 + 360) % 360, 260 - ((seeded(i + 8) * 250 + t * 30) % 250), 2, 2, '#fb923c');
  } else {
    tree(g, 108, 214, t, .9); tree(g, 250, 214, t, 1);
    KIDS.forEach((k, i) => {
      const x = ((t * 30 + i * 46) % 460) - 50;
      put(g, sprite('kid', k, 'walk', Math.floor(t * 9 + i)), x, 246, { s: 1.8 });
      label(g, k.toUpperCase(), x, 260, '#fff', 6);
    });
  }
}

/* ---------- INPUT ---------- */
function bindPad(btn) {
  const hold = btn.dataset.hold, tap = btn.dataset.tap;
  const up = () => { btn.classList.remove('down'); if (hold) state.input[hold] = false; };
  btn.addEventListener('pointerdown', (e) => {
    e.preventDefault(); audio.wake(); btn.classList.add('down');
    try { btn.setPointerCapture(e.pointerId); } catch (err) { /* abaikan */ }
    state.input[hold || tap] = true;
  });
  ['pointerup', 'pointercancel', 'lostpointercapture'].forEach((ev) => btn.addEventListener(ev, up));
  btn.addEventListener('contextmenu', (e) => e.preventDefault());
}
const KEYS = { arrowleft: 'left', a: 'left', arrowright: 'right', d: 'right', arrowup: 'jump', w: 'jump', ' ': 'jump', j: 'attack', z: 'attack', enter: 'attack' };
window.addEventListener('keydown', (e) => {
  audio.wake();
  const key = e.key.toLowerCase();
  if (state.screen !== 'play' || state.phase === 'preboss' || state.phase === 'purified') {
    if ((key === 'enter' || key === ' ') && !e.repeat && $('dNext') && e.target.tagName !== 'BUTTON') { e.preventDefault(); $('dNext').click(); }
    return;
  }
  const a = KEYS[key];
  if (!a) return;
  e.preventDefault();
  if (a === 'left' || a === 'right') state.input[a] = true;
  else if (!e.repeat) state.input[a] = true;
});
window.addEventListener('keyup', (e) => { const a = KEYS[e.key.toLowerCase()]; if (a === 'left' || a === 'right') state.input[a] = false; });
window.addEventListener('blur', clearInput);
window.addEventListener('pointerdown', () => audio.wake(), { once: true });
$('audioBtn').onclick = () => audio.toggle();
$('voiceBtn').onclick = () => {
  if (!('speechSynthesis' in window)) return showToast('Perangkat ini tidak mendukung suara narator.');
  voice.on = !voice.on; $('voiceBtn').textContent = voice.on ? '🗣 ON' : '🗣 OFF';
  if (!voice.on) voice.stop(); else showToast('Suara narator aktif');
};
$('photoInput').onchange = (e) => {
  const file = e.target.files && e.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = () => { state.photo = reader.result; showToast('Foto pembuka berhasil dimuat!'); if (state.screen === 'intro') go('intro'); };
  reader.readAsDataURL(file);
};

/* ---------- LOOP UTAMA ---------- */
function context(id) {
  const cv = $(id); if (!cv) return null;
  const g = cv.getContext('2d'); g.setTransform(2, 0, 0, 2, 0, 0); g.imageSmoothingEnabled = false; return g;
}
let last = performance.now();
function loop(now) {
  const dt = clamp((now - last) / 1000, .001, .05); last = now;
  state.t += dt; state.sceneT += dt;
  if (state.pause > 0) state.pause -= dt;
  if (state.screen === 'play') {
    if (state.pause <= 0) { update(dt); }
    if (state.screen === 'play') {
      updateFx(dt);
      const g = context('game');
      if (g) {
        g.save();
        if (state.shake > 0) g.translate(Math.round(rnd(-3, 3)), Math.round(rnd(-3, 3)));
        drawWorld(g); g.restore(); drawHud(g);
      }
    }
  } else {
    if (state.warp >= 0) { state.warp += dt; if (state.warp > 1.8) go('select'); }
    const g = context('scene');
    if (g) ({ intro: drawIntro, select: drawFriends, choice: drawChoice, happy: drawHappy, bad: drawVillage })[state.screen](g);
  }
  requestAnimationFrame(loop);
}
audio.music('opening');
go('intro');
requestAnimationFrame(loop);
</script>
</body>
</html>
