```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>GEM OPO KI WOKK</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=VT323&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-outer: #04070f;
      --bg-frame: #060a14;
      --panel-dark: #0b1224;
      --border-pixel: #94a3b8;
      --accent-gold: #fbbf24;
      --accent-cyan: #22d3ee;
      --accent-green: #22c55e;
      --accent-red: #ef4444;
    }

    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      min-height: 100vh;
      background-color: var(--bg-outer);
      color: #f8fafc;
      font-family: 'VT323', monospace;
      overflow-x: hidden;
    }

    .font-pixel {
      font-family: 'Press Start 2P', monospace;
    }

    .font-retro {
      font-family: 'VT323', monospace;
    }

    /* Vertical mobile/console frame matching 80803.png aesthetic */
    .console-shell {
      width: 100%;
      max-width: 460px;
      min-height: 100dvh;
      margin: 0 auto;
      background-color: var(--bg-frame);
      border-left: 2px solid rgba(148, 163, 184, 0.25);
      border-right: 2px solid rgba(148, 163, 184, 0.25);
      display: flex;
      flex-direction: column;
      position: relative;
      box-shadow: 0 0 50px rgba(0, 0, 0, 0.9);
    }

    .pixel-box {
      background: rgba(11, 18, 36, 0.95);
      border: 3px solid #cbd5e1;
      box-shadow:
        inset 0 0 0 2px #060a14,
        0 6px 0 rgba(0, 0, 0, 0.65);
      border-radius: 6px;
    }

    .pixel-btn {
      font-family: 'Press Start 2P', monospace;
      border: 2px solid #0f172a;
      box-shadow:
        inset 0 2px 0 rgba(255, 255, 255, 0.35),
        0 4px 0 #090d16;
      border-radius: 4px;
      transition: transform 0.06s ease, filter 0.12s ease;
      cursor: pointer;
    }

    .pixel-btn:active,
    .pixel-btn.is-pressed {
      transform: translateY(3px);
      box-shadow:
        inset 0 2px 0 rgba(255, 255, 255, 0.2),
        0 1px 0 #090d16;
    }

    .pixel-btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
      transform: none;
    }

    canvas.pixel-canvas {
      image-rendering: pixelated;
      image-rendering: crisp-edges;
      display: block;
      width: 100%;
    }

    .pixel-sprite-preview {
      image-rendering: pixelated;
      image-rendering: crisp-edges;
    }

    /* Unaltered photo container for opening narrator scene */
    .narrator-photo-frame {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 4.2;
      max-height: 360px;
      background: #05070d;
      border: 2px solid rgba(148, 163, 184, 0.35);
      border-radius: 6px;
      overflow: hidden;
    }

    .narrator-photo-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      /* Strictly unpixelated and unaltered visual filter */
      filter: none;
      image-rendering: auto;
    }

    @keyframes blinkCaret {
      0%, 49% { opacity: 1; }
      50%, 100% { opacity: 0.15; }
    }

    .blink-indicator {
      animation: blinkCaret 0.9s infinite;
    }

    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-4px); }
    }

    .float-slow {
      animation: floatSlow 2.4s ease-in-out infinite;
    }
  </style>
</head>
<body>
  <div id="app" class="console-shell">
    <!-- Top Header Bar matching 80803.png -->
    <header class="w-full px-3 py-2.5 bg-[#080e1c] border-b-2 border-slate-700/80 flex items-center justify-between gap-2 z-20">
      <div class="flex items-center gap-2 min-w-0">
        <span class="inline-block w-3 h-3 bg-emerald-400 border border-emerald-950 shrink-0"></span>
        <h1 class="font-pixel text-[10px] sm:text-[11px] text-amber-300 tracking-tight truncate">
          GEM OPO KI WOKK
        </h1>
      </div>

      <div class="flex items-center gap-1.5 shrink-0">
        <span id="chapterBadge" class="font-pixel text-[9px] px-2 py-1 rounded border border-cyan-400/60 bg-slate-900 text-cyan-300">
          CHAPTER 1
        </span>
        <button
          id="audioToggleBtn"
          type="button"
          class="pixel-btn px-2 py-1 text-[9px] bg-slate-800 text-emerald-300 border border-slate-500 flex items-center gap-1"
          aria-label="Toggle Sound"
        >
          <span id="audioIcon">🔊</span>
          <span id="audioLabel">ON</span>
        </button>
      </div>
    </header>

    <!-- Main Dynamic View Container -->
    <main id="mainView" class="flex-1 flex flex-col justify-between p-3 gap-3 relative z-10"></main>

    <!-- Hidden file input to allow user to load any local photo file directly into the opening scene -->
    <input id="customPhotoInput" type="file" accept="image/*" class="hidden" />

    <!-- Non-blocking Toast / Status Message Box -->
    <div id="toastBox" class="hidden fixed bottom-20 left-1/2 -translate-x-1/2 z-50 px-3 py-2 rounded border-2 border-amber-300 bg-slate-950/95 text-amber-200 font-pixel text-[9px] shadow-xl max-w-[90vw] text-center"></div>
  </div>

  <script>
    /**
     * =========================================================================
     * GEM OPO KI WOKK — 2D PIXEL STORY ADVENTURE ENGINE
     * Single-file runnable game with:
     * - Chapter 1 Narrator Opening (dark room + glowing TV light + 1/4 dialogue)
     * - Character Selection (Ruww, Riss, Zamm) with AI companions & attack styles
     * - Pixel art sprite animations (idle, walk, jump, attack) + Kurcaci Hama boss
     * - 4 Chapters + 2 Endings (Keluar -> Happy End, Tetap -> Bad End)
     * - Web Audio API Chiptune BGM & SFX with ON/OFF toggle
     * - Keyboard + Touch controls (MAJU, MUNDUR, LOMPAT, SERANG)
     * =========================================================================
     */

    // -------------------------------------------------------------------------
    // 1. NON-BLOCKING TOAST UTILITY (Never uses alert/confirm)
    // -------------------------------------------------------------------------
    let toastTimer = null;
    function showToast(msg, duration = 2200) {
      const box = document.getElementById('toastBox');
      if (!box) return;
      box.textContent = msg;
      box.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, duration);
    }

    // -------------------------------------------------------------------------
    // 2. WEB AUDIO API CHIPTUNE ENGINE (BGM + SFX)
    // -------------------------------------------------------------------------
    class ChiptuneAudio {
      constructor() {
        this.ctx = null;
        this.enabled = true;
        this.bgmTimer = null;
        this.stepIndex = 0;
        this.currentMood = 'opening';
      }

      ensureContext() {
        try {
          if (!this.ctx) {
            const AudioCtx = window.AudioContext || window.webkitAudioContext;
            if (AudioCtx) {
              this.ctx = new AudioCtx();
            }
          }
          if (this.ctx && this.ctx.state === 'suspended') {
            this.ctx.resume().catch(() => {});
          }
        } catch (err) {
          console.warn('AudioContext init error:', err);
        }
      }

      setEnabled(val) {
        this.enabled = val;
        if (!this.enabled) {
          this.stopBgm();
        } else {
          this.ensureContext();
          this.startBgm(this.currentMood);
        }
        this.updateHeaderButton();
      }

      toggle() {
        this.setEnabled(!this.enabled);
        this.playSfx('click');
      }

      updateHeaderButton() {
        const icon = document.getElementById('audioIcon');
        const label = document.getElementById('audioLabel');
        if (icon) icon.textContent = this.enabled ? '🔊' : '🔇';
        if (label) label.textContent = this.enabled ? 'ON' : 'OFF';
      }

      playTone(freq, duration = 0.12, type = 'square', volume = 0.05, delay = 0, slideTo = null) {
        if (!this.enabled) return;
        try {
          this.ensureContext();
          if (!this.ctx) return;

          const now = this.ctx.currentTime + delay;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();

          osc.type = type;
          osc.frequency.setValueAtTime(freq, now);
          if (slideTo) {
            osc.frequency.exponentialRampToValueAtTime(Math.max(40, slideTo), now + duration);
          }

          gain.gain.setValueAtTime(0.0001, now);
          gain.gain.linearRampToValueAtTime(volume, now + 0.012);
          gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);

          osc.connect(gain);
          gain.connect(this.ctx.destination);

          osc.start(now);
          osc.stop(now + duration + 0.02);
        } catch (err) {
          // Ignore transient audio errors on locked browsers
        }
      }

      playSfx(kind) {
        if (!this.enabled) return;
        switch (kind) {
          case 'click':
            this.playTone(660, 0.06, 'square', 0.045, 0);
            break;
          case 'dialogue':
            this.playTone(520, 0.05, 'triangle', 0.04, 0);
            this.playTone(780, 0.05, 'triangle', 0.035, 0.04);
            break;
          case 'jump':
            this.playTone(240, 0.14, 'square', 0.05, 0, 560);
            break;
          case 'sword':
            this.playTone(580, 0.08, 'sawtooth', 0.055, 0, 190);
            break;
          case 'arrow':
            this.playTone(920, 0.09, 'triangle', 0.05, 0, 380);
            break;
          case 'slam':
            this.playTone(150, 0.16, 'square', 0.07, 0, 58);
            break;
          case 'hit':
            this.playTone(190, 0.1, 'sawtooth', 0.06, 0, 75);
            break;
          case 'purify':
            [523.25, 659.25, 783.99, 1046.5].forEach((n, idx) => {
              this.playTone(n, 0.18, 'triangle', 0.06, idx * 0.09);
            });
            break;
          case 'bad':
            [311.13, 277.18, 233.08, 155.56].forEach((n, idx) => {
              this.playTone(n, 0.22, 'sawtooth', 0.055, idx * 0.14);
            });
            break;
          default:
            this.playTone(440, 0.07, 'square', 0.04);
        }
      }

      startBgm(mood = 'adventure') {
        this.currentMood = mood;
        this.stopBgm();
        if (!this.enabled) return;

        const patterns = {
          opening: {
            tempoMs: 240,
            notes: [261.63, 0, 329.63, 392.0, 349.23, 0, 293.66, 0, 261.63, 329.63, 392.0, 523.25, 493.88, 392.0, 329.63, 0],
            wave: 'triangle',
            vol: 0.032
          },
          adventure: {
            tempoMs: 175,
            notes: [392.0, 523.25, 659.25, 523.25, 587.33, 659.25, 783.99, 659.25, 523.25, 392.0, 440.0, 523.25, 587.33, 493.88, 392.0, 0],
            wave: 'square',
            vol: 0.026
          },
          boss: {
            tempoMs: 150,
            notes: [220.0, 220.0, 261.63, 220.0, 293.66, 277.18, 220.0, 196.0, 220.0, 311.13, 293.66, 220.0, 185.0, 196.0, 220.0, 0],
            wave: 'sawtooth',
            vol: 0.028
          },
          happy: {
            tempoMs: 185,
            notes: [523.25, 659.25, 783.99, 1046.5, 880.0, 783.99, 659.25, 783.99, 659.25, 587.33, 523.25, 659.25, 783.99, 0, 1046.5, 0],
            wave: 'triangle',
            vol: 0.038
          },
          bad: {
            tempoMs: 260,
            notes: [196.0, 185.0, 174.61, 155.56, 146.83, 0, 130.81, 146.83, 155.56, 0, 146.83, 130.81, 123.47, 0, 110.0, 0],
            wave: 'sawtooth',
            vol: 0.034
          }
        };

        const cfg = patterns[mood] || patterns.adventure;
        this.stepIndex = 0;

        this.bgmTimer = setInterval(() => {
          if (!this.enabled) return;
          const freq = cfg.notes[this.stepIndex % cfg.notes.length];
          if (freq > 0) {
            this.playTone(freq, (cfg.tempoMs / 1000) * 0.85, cfg.wave, cfg.vol, 0);
          }
          this.stepIndex++;
        }, cfg.tempoMs);
      }

      stopBgm() {
        if (this.bgmTimer) {
          clearInterval(this.bgmTimer);
          this.bgmTimer = null;
        }
      }
    }

    const soundEngine = new ChiptuneAudio();

    // -------------------------------------------------------------------------
    // 3. OPENING NARRATOR SCENE PHOTO (Exact Dark Room + Bright Glowing TV Light)
    //    Rendered cleanly without pixelation/filters, with option to swap local file.
    // -------------------------------------------------------------------------
    function createDefaultNarratorPhotoDataUrl() {
      // Faithful photographic mood scene: dark room illuminated by bright glowing TV light
      // with two silhouetted figures seated in the darkened room.
      const svg = `
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 840" width="800" height="840">
          <defs>
            <radialGradient id="tvGlow" cx="52%" cy="34%" r="55%">
              <stop offset="0%" stop-color="#ffffff" stop-opacity="0.98"/>
              <stop offset="16%" stop-color="#eef6ff" stop-opacity="0.72"/>
              <stop offset="45%" stop-color="#64748b" stop-opacity="0.28"/>
              <stop offset="82%" stop-color="#1e293b" stop-opacity="0.12"/>
              <stop offset="100%" stop-color="#090b10" stop-opacity="0"/>
            </radialGradient>
            <linearGradient id="wallGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#1c212b"/>
              <stop offset="52%" stop-color="#2c3340"/>
              <stop offset="100%" stop-color="#101319"/>
            </linearGradient>
            <linearGradient id="leftSil" x1="0" y1="0" x2="1" y2="0.4">
              <stop offset="0%" stop-color="#07080b"/>
              <stop offset="68%" stop-color="#1b2029"/>
              <stop offset="100%" stop-color="#697485"/>
            </linearGradient>
            <linearGradient id="rightSil" x1="1" y1="0" x2="0" y2="0.5">
              <stop offset="0%" stop-color="#07080b"/>
              <stop offset="65%" stop-color="#1f2530"/>
              <stop offset="100%" stop-color="#7c8798"/>
            </linearGradient>
            <filter id="softBeam" x="-25%" y="-25%" width="150%" height="150%">
              <feGaussianBlur stdDeviation="22"/>
            </filter>
          </defs>

          <!-- Dark room wall -->
          <rect width="800" height="840" fill="url(#wallGrad)"/>

          <!-- Wide atmospheric light wash from glowing TV -->
          <ellipse cx="420" cy="295" rx="390" ry="290" fill="url(#tvGlow)"/>
          <polygon points="315,215 535,215 760,640 90,640" fill="#e2e8f0" opacity="0.14" filter="url(#softBeam)"/>

          <!-- Bright glowing TV screen -->
          <g transform="translate(310, 195)">
            <rect x="-8" y="-8" width="216" height="148" rx="6" fill="#11151d" opacity="0.75"/>
            <rect x="0" y="0" width="200" height="132" rx="3" fill="#f8fafc"/>
            <rect x="14" y="12" width="172" height="108" fill="#ffffff"/>
          </g>

          <!-- Low shelf / furniture silhouette under TV -->
          <rect x="240" y="455" width="330" height="24" rx="2" fill="#141820" opacity="0.85"/>
          <rect x="255" y="479" width="22" height="75" fill="#0d1016" opacity="0.85"/>
          <rect x="530" y="479" width="22" height="75" fill="#0d1016" opacity="0.85"/>

          <!-- Bedding / cushion / floor dim highlights -->
          <path d="M0,565 Q230,520 430,610 T800,525 L800,840 L0,840 Z" fill="#181d26"/>
          <path d="M0,630 Q260,575 490,685 T800,590 L800,840 L0,840 Z" fill="#262d3a" opacity="0.65"/>

          <!-- Left silhouetted figure seated in dark room -->
          <path d="M55,235
                   C72,175 128,155 166,182
                   C192,202 195,245 178,282
                   L175,345
                   C215,365 275,405 340,468
                   C365,492 365,522 332,535
                   L240,560
                   C315,585 395,625 450,670
                   C472,688 462,725 425,738
                   L275,785
                   L25,840 L0,840 L0,275 Z" fill="url(#leftSil)"/>

          <!-- Right silhouetted figure seated on right side -->
          <path d="M800,265
                   L800,840 L445,840
                   C470,785 510,730 555,685
                   C515,650 510,605 545,560
                   C585,508 640,465 685,435
                   C710,418 725,385 745,325
                   C760,282 778,265 800,265 Z" fill="url(#rightSil)"/>

          <!-- Subtle grain / film feel -->
          <rect width="800" height="840" fill="#000000" opacity="0.06"/>
        </svg>
      `;
      return 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg.trim());
    }

    const DEFAULT_NARRATOR_PHOTO = createDefaultNarratorPhotoDataUrl();

    // -------------------------------------------------------------------------
    // 4. PIXEL ART SPRITE GENERATOR (Real-World Kids + Pixel Heroes + Boss)
    // -------------------------------------------------------------------------
    function makeCanvas(w, h, drawFn) {
      const c = document.createElement('canvas');
      c.width = w;
      c.height = h;
      const ctx = c.getContext('2d');
      ctx.imageSmoothingEnabled = false;
      drawFn(ctx);
      return c;
    }

    function px(ctx, x, y, w, h, color) {
      ctx.fillStyle = color;
      ctx.fillRect(Math.floor(x), Math.floor(y), Math.floor(w), Math.floor(h));
    }

    /**
     * Real-world kid sprites (24x32 crisp pixel art) matching user descriptions:
     * - Ruww: zipper hoodie biru, rambut halus, celana hitam, tersenyum
     * - Riss: hoodie hitam, rambut halus, celana kain putih, sedikit melet
     * - Zamm: rambut lembut ciri khas mangkuk, jaket tebal hitam zip terbuka, celana jeans pendek, sedikit tertawa
     * - Ferr: hoodie bertuliskan adidas, wajah cemberut, pendek, celana hitam
     */
    function createKidSprite(kidKey) {
      return makeCanvas(24, 32, (ctx) => {
        const skin = '#f3c69f';
        const skinShade = '#d69e74';
        const hairDark = '#231f20';
        const hairSoft = '#3b2f2a';
        const blackPants = '#171a21';
        const shoeDark = '#272c38';

        // Shadow
        px(ctx, 5, 29, 14, 2, 'rgba(0,0,0,0.35)');

        if (kidKey === 'ruww') {
          // Hair (smooth dark hair)
          px(ctx, 6, 2, 12, 3, hairDark);
          px(ctx, 5, 4, 14, 4, hairDark);
          px(ctx, 6, 7, 3, 2, hairDark);
          px(ctx, 15, 7, 3, 2, hairDark);
          // Face + smile
          px(ctx, 6, 7, 12, 7, skin);
          px(ctx, 8, 9, 2, 2, '#111827');
          px(ctx, 14, 9, 2, 2, '#111827');
          px(ctx, 9, 12, 6, 1, '#9f4a4a');
          px(ctx, 8, 11, 1, 1, '#9f4a4a');
          px(ctx, 15, 11, 1, 1, '#9f4a4a');
          // Blue zip hoodie
          px(ctx, 5, 14, 14, 9, '#2563eb');
          px(ctx, 5, 14, 3, 9, '#1d4ed8');
          px(ctx, 16, 14, 3, 9, '#1d4ed8');
          px(ctx, 11, 14, 2, 9, '#93c5fd'); // zipper line
          // Arms
          px(ctx, 3, 15, 2, 6, '#1d4ed8');
          px(ctx, 19, 15, 2, 6, '#1d4ed8');
          px(ctx, 3, 21, 2, 2, skinShade);
          px(ctx, 19, 21, 2, 2, skinShade);
          // Black pants + shoes
          px(ctx, 6, 23, 5, 5, blackPants);
          px(ctx, 13, 23, 5, 5, blackPants);
          px(ctx, 6, 28, 5, 2, shoeDark);
          px(ctx, 13, 28, 5, 2, shoeDark);
        } else if (kidKey === 'riss') {
          // Hair (smooth dark hair)
          px(ctx, 6, 2, 12, 3, hairDark);
          px(ctx, 5, 4, 14, 4, hairDark);
          px(ctx, 14, 2, 3, 2, '#3f3f46');
          // Face + playful tongue out ("sedikit melet")
          px(ctx, 6, 7, 12, 7, skin);
          px(ctx, 8, 9, 2, 2, '#111827');
          px(ctx, 14, 9, 2, 1, '#111827'); // playful wink/squint
          px(ctx, 10, 12, 4, 1, '#7f1d1d');
          px(ctx, 11, 13, 2, 2, '#fb7185'); // little tongue sticking out
          // Black hoodie
          px(ctx, 5, 14, 14, 9, '#18181b');
          px(ctx, 7, 14, 10, 2, '#27272a');
          px(ctx, 9, 16, 1, 3, '#52525b'); // drawstring
          px(ctx, 14, 16, 1, 3, '#52525b');
          // Arms
          px(ctx, 3, 15, 2, 6, '#18181b');
          px(ctx, 19, 15, 2, 6, '#18181b');
          px(ctx, 3, 21, 2, 2, skin);
          px(ctx, 19, 21, 2, 2, skin);
          // White cloth pants ("celana kain putih")
          px(ctx, 6, 23, 5, 5, '#f1f5f9');
          px(ctx, 13, 23, 5, 5, '#e2e8f0');
          px(ctx, 6, 28, 5, 2, shoeDark);
          px(ctx, 13, 28, 5, 2, shoeDark);
        } else if (kidKey === 'zamm') {
          // Soft bowl cut hair ("rambut lembut ciri khas mangkuk")
          px(ctx, 5, 2, 14, 3, hairSoft);
          px(ctx, 4, 4, 16, 4, hairSoft);
          px(ctx, 4, 7, 3, 2, hairSoft);
          px(ctx, 17, 7, 3, 2, hairSoft);
          // Face + slight laugh ("sedikit tertawa")
          px(ctx, 6, 7, 12, 7, skin);
          px(ctx, 8, 9, 2, 2, '#111827');
          px(ctx, 14, 9, 2, 2, '#111827');
          px(ctx, 9, 11, 6, 2, '#991b1b');
          px(ctx, 10, 12, 4, 1, '#fca5a5');
          // Thick black jacket unzipped ("jaket tebal hitam tapi zip di buka")
          px(ctx, 9, 14, 6, 9, '#e2e8f0'); // inner tee
          px(ctx, 4, 14, 5, 9, '#111318'); // left thick jacket panel
          px(ctx, 15, 14, 5, 9, '#111318'); // right thick jacket panel
          px(ctx, 2, 15, 2, 6, '#111318');
          px(ctx, 20, 15, 2, 6, '#111318');
          // Short denim shorts ("celana jeans pendek")
          px(ctx, 6, 23, 5, 3, '#3b6998');
          px(ctx, 13, 23, 5, 3, '#335c85');
          px(ctx, 6, 26, 5, 2, skin);
          px(ctx, 13, 26, 5, 2, skin);
          px(ctx, 6, 28, 5, 2, shoeDark);
          px(ctx, 13, 28, 5, 2, shoeDark);
        } else {
          // Ferr: shorter frame, grumpy face, black hoodie with "adidas" mark
          px(ctx, 6, 5, 12, 3, hairSoft);
          px(ctx, 5, 7, 14, 3, hairSoft);
          // Grumpy face ("wajah cemberut")
          px(ctx, 6, 10, 12, 6, skin);
          px(ctx, 8, 11, 2, 1, '#111827'); // angry brow
          px(ctx, 14, 11, 2, 1, '#111827');
          px(ctx, 8, 12, 2, 2, '#111827');
          px(ctx, 14, 12, 2, 2, '#111827');
          px(ctx, 9, 15, 6, 1, '#7f1d1d'); // frown
          // Hoodie with white "adidas" stripe/letters
          px(ctx, 5, 16, 14, 8, '#172033');
          px(ctx, 7, 19, 10, 2, '#f8fafc');
          px(ctx, 8, 19, 8, 2, '#0f172a');
          px(ctx, 8, 20, 8, 1, '#f8fafc'); // crisp pixel "adidas" bar motif
          px(ctx, 3, 17, 2, 5, '#172033');
          px(ctx, 19, 17, 2, 5, '#172033');
          // Shorter black pants
          px(ctx, 6, 24, 5, 4, blackPants);
          px(ctx, 13, 24, 5, 4, blackPants);
          px(ctx, 6, 28, 5, 2, '#9ca3af');
          px(ctx, 13, 28, 5, 2, '#9ca3af');
        }
      });
    }

    /**
     * Pixel Hero / Boss Sprites (24x24 base pixel art)
     * Supports states: 'idle', 'walk', 'jump', 'attack'
     */
    function createPixelActorSprite(role, state = 'idle', frame = 0) {
      return makeCanvas(28, 28, (ctx) => {
        const bob = state === 'walk' ? (frame % 2 === 0 ? 0 : -1) : (state === 'idle' && frame % 2 === 1 ? -1 : 0);
        const jumpLift = state === 'jump' ? -2 : 0;
        const yOff = 2 + bob + jumpLift;

        // Ground shadow
        px(ctx, 6, 24, 16, 2, 'rgba(0,0,0,0.38)');

        if (role === 'ruww') {
          // Ruww Swordsman: silver knight, red plume on helmet, shield left, sword right
          px(ctx, 9, yOff + 1, 8, 2, '#dc2626'); // red plume
          px(ctx, 7, yOff + 2, 2, 3, '#b91c1c');
          px(ctx, 9, yOff + 3, 9, 7, '#cbd5e1'); // silver helmet
          px(ctx, 14, yOff + 3, 4, 7, '#94a3b8');
          px(ctx, 11, yOff + 6, 1, 3, '#0f172a'); // visor slits
          px(ctx, 13, yOff + 6, 1, 3, '#0f172a');
          px(ctx, 15, yOff + 6, 1, 3, '#0f172a');

          // Body & red sash
          px(ctx, 9, yOff + 10, 9, 7, '#94a3b8');
          px(ctx, 9, yOff + 11, 4, 3, '#dc2626');
          // Shield on left
          px(ctx, 5, yOff + 11, 4, 6, '#e2e8f0');
          px(ctx, 6, yOff + 12, 2, 4, '#d97706');

          // Legs
          const legL = state === 'walk' ? (frame % 2 === 0 ? 0 : -2) : (state === 'jump' ? -1 : 0);
          const legR = state === 'walk' ? (frame % 2 === 0 ? -2 : 0) : (state === 'jump' ? 1 : 0);
          px(ctx, 9, yOff + 17 + legL, 3, 5, '#7f1d1d');
          px(ctx, 14, yOff + 17 + legR, 3, 5, '#450a0a');

          // Sword on right (thrust/swing on attack)
          if (state === 'attack') {
            px(ctx, 18, yOff + 11, 9, 2, '#f8fafc');
            px(ctx, 17, yOff + 10, 2, 4, '#b45309');
            px(ctx, 20, yOff + 9, 6, 1, '#38bdf8'); // slash gleam
          } else {
            px(ctx, 18, yOff + 12, 8, 2, '#e2e8f0');
            px(ctx, 17, yOff + 11, 2, 4, '#92400e');
          }
        } else if (role === 'riss') {
          // Riss Archer: hooded grey/brown cloak, dark tunic, quiver & bow
          px(ctx, 8, yOff + 2, 11, 7, '#64748b'); // hood
          px(ctx, 7, yOff + 4, 2, 4, '#475569');
          px(ctx, 11, yOff + 5, 6, 4, '#f8fafc'); // face
          px(ctx, 14, yOff + 6, 2, 2, '#7c2d12'); // eye

          // Quiver on back
          px(ctx, 6, yOff + 10, 3, 6, '#78350f');
          px(ctx, 6, yOff + 8, 1, 2, '#e2e8f0');
          px(ctx, 8, yOff + 8, 1, 2, '#e2e8f0');

          // Torso
          px(ctx, 9, yOff + 10, 9, 7, '#9a3412');
          px(ctx, 9, yOff + 14, 9, 2, '#451a03');

          // Legs
          const legL = state === 'walk' ? (frame % 2 === 0 ? 0 : -2) : 0;
          const legR = state === 'walk' ? (frame % 2 === 0 ? -2 : 0) : 0;
          px(ctx, 9, yOff + 17 + legL, 3, 5, '#475569');
          px(ctx, 14, yOff + 17 + legR, 3, 5, '#334155');

          // Bow on right
          const pull = state === 'attack' ? 2 : 0;
          px(ctx, 20 - pull, yOff + 8, 2, 2, '#b45309');
          px(ctx, 22 - pull, yOff + 10, 2, 6, '#d97706');
          px(ctx, 20 - pull, yOff + 16, 2, 2, '#b45309');
          if (state === 'attack') {
            px(ctx, 15, yOff + 12, 11, 1, '#fef08a'); // nocked arrow
          }
        } else if (role === 'zamm') {
          // Zamm Tank: heavy boxy silver armor with gold cross & red/gold shield + long spear
          px(ctx, 7, yOff + 2, 11, 8, '#94a3b8');
          px(ctx, 8, yOff + 3, 9, 6, '#cbd5e1');
          px(ctx, 12, yOff + 3, 2, 7, '#facc15'); // gold helm crest
          px(ctx, 8, yOff + 6, 9, 2, '#eab308');
          px(ctx, 10, yOff + 6, 2, 2, '#0f172a');
          px(ctx, 14, yOff + 6, 2, 2, '#0f172a');

          // Heavy armor body
          px(ctx, 8, yOff + 10, 10, 8, '#cbd5e1');
          // Red & gold shield in front
          px(ctx, 5, yOff + 11, 5, 7, '#dc2626');
          px(ctx, 6, yOff + 12, 3, 5, '#facc15');
          px(ctx, 7, yOff + 13, 1, 3, '#dc2626');

          // Sturdy legs
          const legL = state === 'walk' ? (frame % 2 === 0 ? 0 : -1) : 0;
          const legR = state === 'walk' ? (frame % 2 === 0 ? -1 : 0) : 0;
          px(ctx, 9, yOff + 18 + legL, 3, 4, '#64748b');
          px(ctx, 14, yOff + 18 + legR, 3, 4, '#475569');

          // Heavy spear / halberd
          const thrust = state === 'attack' ? 3 : 0;
          px(ctx, 14 + thrust, yOff + 13, 10, 2, '#78350f');
          px(ctx, 23 + thrust, yOff + 11, 3, 6, '#e2e8f0');
          px(ctx, 26 + thrust, yOff + 13, 2, 2, '#f8fafc');
        } else if (role === 'kurcaci_hama') {
          // Kurcaci Hama: dark cloak, curved horns, eerie green face/glow, long scythe
          px(ctx, 8, yOff + 1, 3, 3, '#e2e8f0'); // left horn
          px(ctx, 17, yOff + 1, 3, 3, '#e2e8f0'); // right horn
          px(ctx, 9, yOff + 3, 10, 7, '#475569'); // dark cowl
          px(ctx, 11, yOff + 5, 6, 4, '#22c55e'); // eerie green glow face
          px(ctx, 12, yOff + 6, 1, 2, '#052e16');
          px(ctx, 15, yOff + 6, 1, 2, '#052e16');

          // Tattered dark cloak
          px(ctx, 8, yOff + 10, 12, 10, '#1e293b');
          px(ctx, 9, yOff + 11, 9, 8, '#334155');
          px(ctx, 8, yOff + 20, 3, 2, '#0f172a');
          px(ctx, 13, yOff + 20, 2, 2, '#0f172a');
          px(ctx, 17, yOff + 20, 3, 2, '#0f172a');

          // Scythe on left/front
          const swing = state === 'attack' ? -2 : 0;
          px(ctx, 6 + swing, yOff + 6, 2, 16, '#78350f');
          px(ctx, 2 + swing, yOff + 5, 9, 2, '#cbd5e1');
          px(ctx, 1 + swing, yOff + 7, 3, 3, '#94a3b8');
          px(ctx, 6 + swing, yOff + 7, 4, 1, '#4ade80');
        } else if (role === 'ferr_purified') {
          // Purified Ferr back to normal self after spirits leave in Ch.3
          px(ctx, 8, yOff + 4, 11, 4, '#3b2f2a');
          px(ctx, 9, yOff + 8, 9, 6, skinOr('#f3c69f'));
          px(ctx, 11, yOff + 10, 1, 2, '#111827');
          px(ctx, 15, yOff + 10, 1, 2, '#111827');
          px(ctx, 11, yOff + 12, 4, 1, '#9f4a4a'); // relieved smile
          px(ctx, 8, yOff + 14, 11, 6, '#172033');
          px(ctx, 10, yOff + 17, 7, 1, '#f8fafc');
          px(ctx, 9, yOff + 20, 4, 3, '#171a21');
          px(ctx, 14, yOff + 20, 4, 3, '#171a21');
        }
      });
    }

    function skinOr(hex) {
      return hex;
    }

    // Prebuild sprite cache for smooth 60fps rendering
    const SPRITES = {
      kids: {
        ruww: createKidSprite('ruww'),
        riss: createKidSprite('riss'),
        zamm: createKidSprite('zamm'),
        ferr: createKidSprite('ferr')
      },
      actors: {}
    };

    ['ruww', 'riss', 'zamm', 'kurcaci_hama', 'ferr_purified'].forEach((role) => {
      SPRITES.actors[role] = {};
      ['idle', 'walk', 'jump', 'attack'].forEach((st) => {
        SPRITES.actors[role][st] = [
          createPixelActorSprite(role, st, 0),
          createPixelActorSprite(role, st, 1)
        ];
      });
    });

    // -------------------------------------------------------------------------
    // 5. STORY CHAPTERS & DIALOGUE DATA (All 4 Chapters + 2 Endings)
    // -------------------------------------------------------------------------
    const CHAPTER_1_LINES = [
      {
        speaker: 'NARATOR',
        text: 'Pada suatu hari, ada 4 anak yang sedang berkumpul di ruang tengah - Ruww, Riss, Zamm, dan Ferr.'
      },
      {
        speaker: 'NARATOR',
        text: 'Mereka baru saja membawa pulang sebuah kaset game misterius yang ditemukan dari toko game terbengkalai.'
      },
      {
        speaker: 'RUWW',
        text: '"Game opo iki wokk? Tampilannya retro banget, coba kita nyalakan TV dan masukkan game-nya!"'
      },
      {
        speaker: 'NARATOR',
        text: 'Begitu TV dinyalakan dan kaset dimasukkan, cahaya aneh menyedot mereka berempat masuk ke dalam dunia pixel!'
      }
    ];

    const CHAPTER_2_INTRO_LINES = [
      {
        speaker: 'CHAPTER 2 • FERR DADI JAHAT',
        text: 'Di dunia pixel, Ferr terjerat kekuatan iblis/monster dan berubah menjadi Kurcaci Hama!'
      },
      {
        speaker: 'RISS',
        text: 'Pilih karaktermu (Ruww, Riss, atau Zamm). Teman yang lain akan ikut bertarung bersama AI!'
      }
    ];

    const CHAPTER_3_PREBOSS_LINES = [
      {
        speaker: 'CHAPTER 3 • OPO SENG FERR RASAKNO',
        text: 'Kalian tiba di Kerajaan Kurcaci Hama—kastel gelap bertanduk di tepi laut kelabu berkabut hijau.'
      },
      {
        speaker: 'RUWW',
        text: 'Ferr! Sadarlah! Mengalah saja dan ayo cepat keluar dari game pixel ini bersama!'
      },
      {
        speaker: 'KURCACI HAMA',
        text: 'Heh?! Kalian datang pura-pura peduli padahal hanya ingin merebut kekuatan besarku! Rasakan ini!'
      }
    ];

    const CHAPTER_3_PURIFIED_LINES = [
      {
        speaker: 'NARATOR',
        text: 'Kurcaci Hama tumbang! Roh-roh jahat di tubuhnya keluar dan menghilang ke angkasa.'
      },
      {
        speaker: 'FERR',
        text: 'Ugh... kepalaku... syukurlah kalian menghentikanku. Namaku kembali normal—Ferr!'
      }
    ];

    // -------------------------------------------------------------------------
    // 6. GAME STATE MACHINE
    // -------------------------------------------------------------------------
    const state = {
      screen: 'chapter1_narrator', // 'chapter1_narrator' | 'char_select' | 'gameplay' | 'ending_choice' | 'ending_result'
      chapter: 1,
      ch1Index: 0,
      narratorPhotoSrc: DEFAULT_NARRATOR_PHOTO,
      selectedHero: 'ruww', // 'ruww' | 'riss' | 'zamm'
      endingType: null, // 'happy' | 'bad'
      badEndStep: 0,

      // World & gameplay state
      phase: 'ch2_explore', // 'ch2_explore' | 'ch3_preboss' | 'ch3_boss' | 'ch3_purified'
      worldWidth: 1680,
      cameraX: 0,
      time: 0,
      shakeTimer: 0,

      // Controls
      input: {
        left: false,
        right: false,
        jumpPressed: false,
        attackPressed: false
      },

      // Entities
      player: null,
      companions: [],
      enemies: [],
      boss: null,
      projectiles: [],
      particles: [],
      floatingTexts: [],

      // Chapter 3 dialogue sub-state
      ch3LineIdx: 0,
      ch3AfterBossIdx: 0
    };

    const HERO_INFO = {
      ruww: {
        name: 'Ruww',
        roleTitle: 'Swordsman',
        desc: 'Tebasan pedang & gelombang energi jarak menengah.',
        maxHp: 110,
        atk: 24,
        speed: 195
      },
      riss: {
        name: 'Riss',
        roleTitle: 'Archer',
        desc: 'Panah cepat jarak jauh dengan mobilitas gesit.',
        maxHp: 95,
        atk: 21,
        speed: 220
      },
      zamm: {
        name: 'Zamm',
        roleTitle: 'Tank',
        desc: 'Armor tebal, HP besar, & hantaman tombak berat.',
        maxHp: 145,
        atk: 28,
        speed: 165
      }
    };

    function setChapterBadge(num) {
      state.chapter = num;
      const badge = document.getElementById('chapterBadge');
      if (badge) badge.textContent = `CHAPTER ${num}`;
    }

    // -------------------------------------------------------------------------
    // 7. GAMEPLAY ENTITIES & COMBAT / AI LOGIC
    // -------------------------------------------------------------------------
    function createFighter(id, name, role, x, y, isPlayer = false) {
      const info = HERO_INFO[role] || { maxHp: 100, atk: 20, speed: 180 };
      return {
        id,
        name,
        role,
        x,
        y,
        w: 44,
        h: 44,
        vx: 0,
        vy: 0,
        facing: 1, // 1 right, -1 left
        onGround: true,
        hp: info.maxHp,
        maxHp: info.maxHp,
        atk: info.atk,
        speed: info.speed,
        isPlayer,
        animState: 'idle', // 'idle' | 'walk' | 'jump' | 'attack'
        attackTimer: 0,
        attackCooldown: 0,
        invulnTimer: 0
      };
    }

    function initAdventureWorld() {
      const pRole = state.selectedHero;
      const otherRoles = ['ruww', 'riss', 'zamm'].filter((r) => r !== pRole);

      state.phase = 'ch2_explore';
      state.worldWidth = 1750;
      state.cameraX = 0;
      state.ch3LineIdx = 0;
      state.ch3AfterBossIdx = 0;
      state.projectiles = [];
      state.particles = [];
      state.floatingTexts = [];

      const groundY = 178;

      state.player = createFighter('player', HERO_INFO[pRole].name, pRole, 80, groundY, true);
      state.companions = [
        createFighter('comp1', HERO_INFO[otherRoles[0]].name, otherRoles[0], 42, groundY, false),
        createFighter('comp2', HERO_INFO[otherRoles[1]].name, otherRoles[1], 14, groundY, false)
      ];

      // Chapter 2 scouts/shadow pests along the forest/path leading to the kingdom
      state.enemies = [
        {
          id: 'scout1',
          name: 'Hama Hutan',
          x: 430,
          y: groundY,
          w: 42,
          h: 42,
          vx: -35,
          hp: 50,
          maxHp: 50,
          atk: 10,
          facing: -1,
          patrolMin: 340,
          patrolMax: 540,
          attackCooldown: 0,
          flashTimer: 0
        },
        {
          id: 'scout2',
          name: 'Hama Hutan',
          x: 820,
          y: groundY,
          w: 42,
          h: 42,
          vx: 38,
          hp: 60,
          maxHp: 60,
          atk: 12,
          facing: 1,
          patrolMin: 720,
          patrolMax: 950,
          attackCooldown: 0,
          flashTimer: 0
        }
      ];

      // Chapter 3 Boss: Kurcaci Hama at the kingdom gate/courtyard
      state.boss = {
        id: 'kurcaci_hama',
        name: 'Kurcaci Hama',
        x: 1460,
        y: groundY,
        w: 52,
        h: 52,
        vx: 0,
        hp: 210,
        maxHp: 210,
        atk: 16,
        facing: -1,
        attackCooldown: 1.2,
        attackAnimTimer: 0,
        flashTimer: 0,
        purified: false
      };

      setChapterBadge(2);
      soundEngine.startBgm('adventure');
    }

    function spawnParticles(x, y, color, count = 8, speedScale = 1) {
      for (let i = 0; i < count; i++) {
        const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.5;
        const spd = (35 + Math.random() * 85) * speedScale;
        state.particles.push({
          x,
          y,
          vx: Math.cos(angle) * spd,
          vy: Math.sin(angle) * spd - 30,
          size: 3 + Math.floor(Math.random() * 3),
          color,
          life: 0.35 + Math.random() * 0.25
        });
      }
    }

    function addFloatingText(x, y, text, color = '#fde047') {
      state.floatingTexts.push({
        x,
        y,
        text,
        color,
        life: 0.75
      });
    }

    function performAttack(fighter) {
      if (!fighter || fighter.attackCooldown > 0) return;

      fighter.attackTimer = 0.24;
      fighter.attackCooldown = fighter.role === 'riss' ? 0.36 : fighter.role === 'zamm' ? 0.52 : 0.42;

      if (fighter.role === 'ruww') {
        if (fighter.isPlayer) soundEngine.playSfx('sword');
        // Swordsman slash wave projectile + melee arc
        state.projectiles.push({
          fromPlayerSide: true,
          x: fighter.x + fighter.facing * 24,
          y: fighter.y - 20,
          vx: fighter.facing * 310,
          vy: 0,
          radius: 12,
          dmg: fighter.atk,
          color: '#38bdf8',
          kind: 'slash',
          life: 0.42
        });
        damageEnemiesInRange(fighter.x + fighter.facing * 24, fighter.y - 18, 48, fighter.atk, 90 * fighter.facing);
      } else if (fighter.role === 'riss') {
        if (fighter.isPlayer) soundEngine.playSfx('arrow');
        // Archer ranged arrow
        state.projectiles.push({
          fromPlayerSide: true,
          x: fighter.x + fighter.facing * 20,
          y: fighter.y - 21,
          vx: fighter.facing * 430,
          vy: 0,
          radius: 7,
          dmg: fighter.atk,
          color: '#fde047',
          kind: 'arrow',
          life: 0.85
        });
      } else if (fighter.role === 'zamm') {
        if (fighter.isPlayer) soundEngine.playSfx('slam');
        // Tank heavy spear/shield slam with knockback & shockwave
        state.shakeTimer = Math.max(state.shakeTimer, 0.14);
        spawnParticles(fighter.x + fighter.facing * 26, fighter.y - 8, '#facc15', 10, 1.1);
        damageEnemiesInRange(fighter.x + fighter.facing * 26, fighter.y - 18, 56, fighter.atk, 175 * fighter.facing);
      }
    }

    function damageEnemiesInRange(cx, cy, range, dmg, knockbackX) {
      // Check Chapter 2 enemies
      state.enemies.forEach((en) => {
        if (en.hp <= 0) return;
        const dist = Math.abs(en.x - cx);
        if (dist <= range) {
          en.hp = Math.max(0, en.hp - dmg);
          en.flashTimer = 0.14;
          en.x = Math.max(40, Math.min(state.worldWidth - 60, en.x + knockbackX * 0.25));
          addFloatingText(en.x, en.y - 44, `-${dmg}`, '#fca5a5');
          spawnParticles(en.x, en.y - 20, '#ef4444', 7, 0.9);
          if (state.player && state.player.isPlayer) soundEngine.playSfx('hit');
          if (en.hp <= 0) {
            spawnParticles(en.x, en.y - 20, '#a855f7', 14, 1.3);
            addFloatingText(en.x, en.y - 54, 'KALAH!', '#c084fc');
          }
        }
      });

      // Check Chapter 3 Boss (Kurcaci Hama)
      if (state.phase === 'ch3_boss' && state.boss && !state.boss.purified && state.boss.hp > 0) {
        const dist = Math.abs(state.boss.x - cx);
        if (dist <= range + 14) {
          state.boss.hp = Math.max(0, state.boss.hp - dmg);
          state.boss.flashTimer = 0.15;
          state.boss.x = Math.max(1160, Math.min(state.worldWidth - 70, state.boss.x + knockbackX * 0.15));
          addFloatingText(state.boss.x, state.boss.y - 54, `-${dmg}`, '#fde047');
          spawnParticles(state.boss.x, state.boss.y - 24, '#4ade80', 8, 1.0);
          soundEngine.playSfx('hit');

          if (state.boss.hp <= 0) {
            triggerBossPurification();
          }
        }
      }
    }

    function triggerBossPurification() {
      if (!state.boss || state.boss.purified) return;
      state.boss.purified = true;
      state.phase = 'ch3_purified';
      state.ch3AfterBossIdx = 0;
      state.shakeTimer = 0.35;
      soundEngine.playSfx('purify');

      // Dark spirits exit Ferr's body
      spawnParticles(state.boss.x, state.boss.y - 26, '#c084fc', 24, 1.7);
      spawnParticles(state.boss.x, state.boss.y - 26, '#4ade80', 18, 1.4);
      addFloatingText(state.boss.x, state.boss.y - 62, 'ROH JAHAT KELUAR!', '#86efac');
      renderScreen();
    }

    function updateGameplay(dt) {
      if (state.screen !== 'gameplay') return;
      const groundY = 178;
      const gravity = 760;

      state.time += dt;
      if (state.shakeTimer > 0) state.shakeTimer = Math.max(0, state.shakeTimer - dt);

      const p = state.player;
      if (!p) return;

      // Heal slowly if low between fights so player always has fair fun
      if (p.hp < p.maxHp && state.phase === 'ch2_explore') {
        p.hp = Math.min(p.maxHp, p.hp + dt * 3);
      }

      // Allow movement/combat during active exploration or boss fight
      const canControl = (state.phase === 'ch2_explore' || state.phase === 'ch3_boss');

      if (canControl) {
        let moveDir = 0;
        if (state.input.left) moveDir -= 1;
        if (state.input.right) moveDir += 1;

        p.vx = moveDir * p.speed;
        if (moveDir !== 0) {
          p.facing = moveDir;
        }

        if (state.input.jumpPressed && p.onGround) {
          p.vy = -315;
          p.onGround = false;
          soundEngine.playSfx('jump');
        }
        state.input.jumpPressed = false;

        if (state.input.attackPressed) {
          performAttack(p);
        }
        state.input.attackPressed = false;
      } else {
        p.vx = 0;
        state.input.jumpPressed = false;
        state.input.attackPressed = false;
      }

      // Physics for player
      p.vy += gravity * dt;
      p.x += p.vx * dt;
      p.y += p.vy * dt;

      // Clamp player within active zone
      const minX = state.phase === 'ch3_boss' ? 1140 : 28;
      const maxX = state.worldWidth - 36;
      if (p.x < minX) p.x = minX;
      if (p.x > maxX) p.x = maxX;

      if (p.y >= groundY) {
        p.y = groundY;
        p.vy = 0;
        p.onGround = true;
      }

      if (p.attackTimer > 0) p.attackTimer = Math.max(0, p.attackTimer - dt);
      if (p.attackCooldown > 0) p.attackCooldown = Math.max(0, p.attackCooldown - dt);
      if (p.invulnTimer > 0) p.invulnTimer = Math.max(0, p.invulnTimer - dt);

      if (p.attackTimer > 0) {
        p.animState = 'attack';
      } else if (!p.onGround) {
        p.animState = 'jump';
      } else if (Math.abs(p.vx) > 8) {
        p.animState = 'walk';
      } else {
        p.animState = 'idle';
      }

      // AI Companions following player and helping attack enemies/boss
      state.companions.forEach((comp, idx) => {
        if (comp.attackTimer > 0) comp.attackTimer = Math.max(0, comp.attackTimer - dt);
        if (comp.attackCooldown > 0) comp.attackCooldown = Math.max(0, comp.attackCooldown - dt);

        let targetX = p.x - p.facing * (34 + idx * 24);
        let shouldAttack = false;

        // If enemy or boss is close, AI companion engages
        if (state.phase === 'ch3_boss' && state.boss && !state.boss.purified) {
          const distToBoss = state.boss.x - comp.x;
          if (Math.abs(distToBoss) < 120) {
            targetX = state.boss.x - Math.sign(distToBoss || 1) * (comp.role === 'riss' ? 85 : 38);
            comp.facing = distToBoss >= 0 ? 1 : -1;
            if (Math.abs(distToBoss) < (comp.role === 'riss' ? 150 : 52) && comp.attackCooldown <= 0) {
              shouldAttack = true;
            }
          }
        } else if (state.phase === 'ch2_explore') {
          const activeEnemy = state.enemies.find((e) => e.hp > 0 && Math.abs(e.x - p.x) < 150);
          if (activeEnemy) {
            const dx = activeEnemy.x - comp.x;
            targetX = activeEnemy.x - Math.sign(dx || 1) * (comp.role === 'riss' ? 75 : 34);
            comp.facing = dx >= 0 ? 1 : -1;
            if (Math.abs(dx) < (comp.role === 'riss' ? 140 : 48) && comp.attackCooldown <= 0) {
              shouldAttack = true;
            }
          }
        }

        const dxFollow = targetX - comp.x;
        if (Math.abs(dxFollow) > 10) {
          comp.vx = Math.sign(dxFollow) * (comp.speed * 0.92);
          if (!shouldAttack) comp.facing = Math.sign(dxFollow);
        } else {
          comp.vx = 0;
        }

        // Jump over obstacles / catch up if far
        if (comp.onGround && (Math.abs(dxFollow) > 125 || (!p.onGround && Math.abs(dxFollow) > 45))) {
          comp.vy = -300;
          comp.onGround = false;
        }

        comp.vy += gravity * dt;
        comp.x += comp.vx * dt;
        comp.y += comp.vy * dt;
        if (comp.x < minX) comp.x = minX;
        if (comp.x > maxX) comp.x = maxX;
        if (comp.y >= groundY) {
          comp.y = groundY;
          comp.vy = 0;
          comp.onGround = true;
        }

        if (shouldAttack) {
          performAttack(comp);
        }

        if (comp.attackTimer > 0) {
          comp.animState = 'attack';
        } else if (!comp.onGround) {
          comp.animState = 'jump';
        } else if (Math.abs(comp.vx) > 8) {
          comp.animState = 'walk';
        } else {
          comp.animState = 'idle';
        }
      });

      // Update Chapter 2 enemies
      state.enemies.forEach((en) => {
        if (en.hp <= 0) return;
        if (en.flashTimer > 0) en.flashTimer = Math.max(0, en.flashTimer - dt);
        if (en.attackCooldown > 0) en.attackCooldown = Math.max(0, en.attackCooldown - dt);

        const distPlayer = p.x - en.x;
        if (Math.abs(distPlayer) < 130 && state.phase === 'ch2_explore') {
          en.facing = distPlayer >= 0 ? 1 : -1;
          if (Math.abs(distPlayer) > 34) {
            en.x += en.facing * 52 * dt;
          } else if (en.attackCooldown <= 0 && p.invulnTimer <= 0) {
            en.attackCooldown = 1.1;
            p.hp = Math.max(25, p.hp - en.atk);
            p.invulnTimer = 0.65;
            addFloatingText(p.x, p.y - 44, `-${en.atk}`, '#f87171');
            soundEngine.playSfx('hit');
          }
        } else {
          en.x += en.vx * dt;
          if (en.x < en.patrolMin) {
            en.x = en.patrolMin;
            en.vx = Math.abs(en.vx);
          } else if (en.x > en.patrolMax) {
            en.x = en.patrolMax;
            en.vx = -Math.abs(en.vx);
          }
          en.facing = en.vx >= 0 ? 1 : -1;
        }
      });

      // Transition from Chapter 2 path into Chapter 3 Kurcaci Hama Kingdom
      if (state.phase === 'ch2_explore' && p.x >= 1165) {
        state.phase = 'ch3_preboss';
        state.ch3LineIdx = 0;
        p.x = 1210;
        state.companions[0].x = 1175;
        state.companions[1].x = 1145;
        setChapterBadge(3);
        soundEngine.startBgm('boss');
        renderScreen();
        return;
      }

      // Chapter 3 Boss AI (Kurcaci Hama)
      if (state.phase === 'ch3_boss' && state.boss && !state.boss.purified) {
        const b = state.boss;
        if (b.flashTimer > 0) b.flashTimer = Math.max(0, b.flashTimer - dt);
        if (b.attackAnimTimer > 0) b.attackAnimTimer = Math.max(0, b.attackAnimTimer - dt);
        if (b.attackCooldown > 0) b.attackCooldown = Math.max(0, b.attackCooldown - dt);

        const dx = p.x - b.x;
        b.facing = dx >= 0 ? 1 : -1;

        if (Math.abs(dx) > 54) {
          b.x += b.facing * 64 * dt;
        } else if (b.attackCooldown <= 0) {
          b.attackCooldown = 1.35;
          b.attackAnimTimer = 0.3;
          spawnParticles(b.x + b.facing * 24, b.y - 20, '#4ade80', 8, 1.0);
          if (Math.abs(dx) < 68 && p.invulnTimer <= 0) {
            p.hp = Math.max(20, p.hp - b.atk);
            p.invulnTimer = 0.75;
            state.shakeTimer = 0.16;
            addFloatingText(p.x, p.y - 46, `-${b.atk}`, '#f87171');
            soundEngine.playSfx('hit');
          }
        }
      }

      // Update projectiles
      for (let i = state.projectiles.length - 1; i >= 0; i--) {
        const pr = state.projectiles[i];
        pr.x += pr.vx * dt;
        pr.y += pr.vy * dt;
        pr.life -= dt;

        let hitSomething = false;
        state.enemies.forEach((en) => {
          if (!hitSomething && en.hp > 0 && Math.abs(pr.x - en.x) < 24 && Math.abs(pr.y - (en.y - 20)) < 22) {
            en.hp = Math.max(0, en.hp - pr.dmg);
            en.flashTimer = 0.14;
            addFloatingText(en.x, en.y - 44, `-${pr.dmg}`, '#fde047');
            spawnParticles(en.x, en.y - 20, pr.color, 6, 0.8);
            if (pr.kind === 'arrow') hitSomething = true;
            if (en.hp <= 0) {
              spawnParticles(en.x, en.y - 20, '#a855f7', 14, 1.3);
              addFloatingText(en.x, en.y - 54, 'KALAH!', '#c084fc');
            }
          }
        });

        if (
          !hitSomething &&
          state.phase === 'ch3_boss' &&
          state.boss &&
          !state.boss.purified &&
          Math.abs(pr.x - state.boss.x) < 28 &&
          Math.abs(pr.y - (state.boss.y - 24)) < 26
        ) {
          state.boss.hp = Math.max(0, state.boss.hp - pr.dmg);
          state.boss.flashTimer = 0.15;
          addFloatingText(state.boss.x, state.boss.y - 54, `-${pr.dmg}`, '#fde047');
          spawnParticles(state.boss.x, state.boss.y - 24, pr.color, 7, 1.0);
          soundEngine.playSfx('hit');
          if (pr.kind === 'arrow') hitSomething = true;
          if (state.boss.hp <= 0) {
            triggerBossPurification();
          }
        }

        if (hitSomething || pr.life <= 0) {
          state.projectiles.splice(i, 1);
        }
      }

      // Update particles
      for (let i = state.particles.length - 1; i >= 0; i--) {
        const pt = state.particles[i];
        pt.x += pt.vx * dt;
        pt.y += pt.vy * dt;
        pt.vy += 180 * dt;
        pt.life -= dt;
        if (pt.life <= 0) state.particles.splice(i, 1);
      }

      // Update floating damage texts
      for (let i = state.floatingTexts.length - 1; i >= 0; i--) {
        const ft = state.floatingTexts[i];
        ft.y -= 26 * dt;
        ft.life -= dt;
        if (ft.life <= 0) state.floatingTexts.splice(i, 1);
      }

      // Smooth camera tracking
      const viewW = 360;
      const desiredCam = p.x - viewW * 0.36;
      state.cameraX += (Math.max(0, Math.min(state.worldWidth - viewW, desiredCam)) - state.cameraX) * Math.min(1, dt * 8);
    }

    // -------------------------------------------------------------------------
    // 8. PIXEL CANVAS RENDERER (Chapter 2 Path + Chapter 3 Kurcaci Hama Kingdom)
    // -------------------------------------------------------------------------
    function drawActorOnCanvas(ctx, role, animState, frameIdx, x, y, facing, scale = 1.65, flash = false) {
      const bank = SPRITES.actors[role] || SPRITES.actors.ruww;
      const frames = bank[animState] || bank.idle;
      const img = frames[frameIdx % frames.length];

      ctx.save();
      ctx.translate(Math.round(x), Math.round(y));
      ctx.scale(facing * scale, scale);
      ctx.drawImage(img, -14, -26);

      if (flash) {
        ctx.fillStyle = 'rgba(255, 255, 255, 0.55)';
        ctx.fillRect(-10, -24, 20, 22);
      }
      ctx.restore();
    }

    function renderGameplayCanvas() {
      const canvas = document.getElementById('gameCanvas');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      ctx.imageSmoothingEnabled = false;

      const W = canvas.width;
      const H = canvas.height;
      const groundY = 178;

      ctx.save();
      if (state.shakeTimer > 0) {
        const sx = (Math.random() - 0.5) * 6;
        const sy = (Math.random() - 0.5) * 6;
        ctx.translate(sx, sy);
      }

      // Blend sky/atmosphere from Chapter 2 (forest/day-dusk) into Chapter 3 (Kurcaci Hama Kingdom)
      const kingdomBlend = Math.max(0, Math.min(1, (state.cameraX - 760) / 420));

      // Sky background
      const skyGrad = ctx.createLinearGradient(0, 0, 0, groundY);
      if (kingdomBlend < 0.5) {
        skyGrad.addColorStop(0, '#38bdf8');
        skyGrad.addColorStop(0.65, '#bae6fd');
        skyGrad.addColorStop(1, '#86efac');
      } else {
        skyGrad.addColorStop(0, '#27233a');
        skyGrad.addColorStop(0.55, '#3b3552');
        skyGrad.addColorStop(1, '#1e293b');
      }
      ctx.fillStyle = skyGrad;
      ctx.fillRect(0, 0, W, groundY);

      // Pixel clouds
      const cloudShift = -(state.cameraX * 0.18) % 240;
      for (let cx = cloudShift - 60; cx < W + 120; cx += 120) {
        px(ctx, cx, 24, 38, 10, kingdomBlend > 0.5 ? '#524b6b' : '#ffffff');
        px(ctx, cx + 8, 18, 22, 8, kingdomBlend > 0.5 ? '#655d82' : '#f8fafc');
      }

      // Distant sea & Kurcaci Hama Horned Castle in the kingdom zone
      const seaY = 112;
      px(ctx, 0, seaY, W, groundY - seaY, kingdomBlend > 0.5 ? '#172536' : '#3b82f6');
      // Subtle water shimmer
      for (let wx = 0; wx < W; wx += 28) {
        px(ctx, wx + ((Math.floor(state.time * 12)) % 14), seaY + 12, 12, 2, kingdomBlend > 0.5 ? '#34d39955' : '#93c5fd88');
      }

      // Horned dark castle silhouette in kingdom section
      const castleScreenX = 1450 - state.cameraX * 0.72;
      if (castleScreenX > -140 && castleScreenX < W + 140) {
        const bx = Math.round(castleScreenX);
        const by = seaY - 54;
        // Main towers & keep
        px(ctx, bx - 38, by + 16, 14, 38, '#131622');
        px(ctx, bx + 24, by + 16, 14, 38, '#131622');
        px(ctx, bx - 18, by + 4, 36, 50, '#181c2b');
        // Curved horns on top of main tower
        px(ctx, bx - 16, by - 10, 5, 14, '#334155');
        px(ctx, bx - 20, by - 14, 5, 5, '#475569');
        px(ctx, bx + 11, by - 10, 5, 14, '#334155');
        px(ctx, bx + 15, by - 14, 5, 5, '#475569');
        // Eerie green windows & tower flames
        px(ctx, bx - 3, by + 14, 6, 8, '#22c55e');
        px(ctx, bx - 4, by + 32, 8, 12, '#16a34a');
        px(ctx, bx - 33, by + 10, 4, 6, '#4ade80');
        px(ctx, bx + 29, by + 10, 4, 6, '#4ade80');
      }

      // World-space elements (trees, brambles, kingdom gate sign)
      ctx.save();
      ctx.translate(-Math.round(state.cameraX), 0);

      // Chapter 2 trees & bushes
      [160, 390, 680, 960].forEach((tx) => {
        px(ctx, tx + 10, groundY - 34, 8, 34, '#5c3a21');
        px(ctx, tx, groundY - 52, 28, 20, '#16a34a');
        px(ctx, tx + 4, groundY - 58, 20, 8, '#22c55e');
      });

      // Kingdom border warning / gate archway around x = 1180
      px(ctx, 1175, groundY - 66, 8, 66, '#1e293b');
      px(ctx, 1235, groundY - 66, 8, 66, '#1e293b');
      px(ctx, 1170, groundY - 72, 78, 10, '#334155');
      px(ctx, 1205, groundY - 62, 8, 8, '#22c55e');

      // Thorny brambles & rocks near kingdom
      [1260, 1340, 1520].forEach((rx) => {
        px(ctx, rx, groundY - 12, 24, 12, '#1e293b');
        px(ctx, rx + 4, groundY - 18, 16, 6, '#166534');
      });

      // Ground layer
      px(ctx, -100, groundY, state.worldWidth + 200, H - groundY, kingdomBlend > 0.5 ? '#1c242b' : '#3f6212');
      px(ctx, -100, groundY, state.worldWidth + 200, 7, kingdomBlend > 0.5 ? '#365314' : '#65a30d');

      const animFrame = Math.floor(state.time * 8);

      // Draw Chapter 2 enemies
      state.enemies.forEach((en) => {
        if (en.hp <= 0) return;
        drawActorOnCanvas(ctx, 'kurcaci_hama', 'walk', animFrame, en.x, en.y, en.facing, 1.45, en.flashTimer > 0);
        // Mini HP bar above enemy
        px(ctx, en.x - 16, en.y - 46, 32, 4, '#0f172a');
        px(ctx, en.x - 16, en.y - 46, Math.round(32 * (en.hp / en.maxHp)), 4, '#ef4444');
      });

      // Draw Chapter 3 Boss (Kurcaci Hama -> Purified Ferr)
      if (state.boss && (state.phase === 'ch3_boss' || state.phase === 'ch3_purified')) {
        const bRole = state.boss.purified ? 'ferr_purified' : 'kurcaci_hama';
        const bState = state.boss.purified ? 'idle' : (state.boss.attackAnimTimer > 0 ? 'attack' : 'idle');
        drawActorOnCanvas(ctx, bRole, bState, animFrame, state.boss.x, state.boss.y, state.boss.facing, 1.8, state.boss.flashTimer > 0);

        if (!state.boss.purified) {
          // Boss HP bar
          px(ctx, state.boss.x - 26, state.boss.y - 58, 52, 6, '#090d16');
          px(ctx, state.boss.x - 26, state.boss.y - 58, Math.max(0, Math.round(52 * (state.boss.hp / state.boss.maxHp))), 6, '#22c55e');
          ctx.font = '8px "Press Start 2P", monospace';
          ctx.fillStyle = '#86efac';
          ctx.textAlign = 'center';
          ctx.fillText('KURCACI HAMA', state.boss.x, state.boss.y - 64);
        } else {
          ctx.font = '8px "Press Start 2P", monospace';
          ctx.fillStyle = '#fde047';
          ctx.textAlign = 'center';
          ctx.fillText('FERR', state.boss.x, state.boss.y - 52);
        }
      }

      // Draw AI companions
      state.companions.forEach((comp) => {
        drawActorOnCanvas(ctx, comp.role, comp.animState, animFrame, comp.x, comp.y, comp.facing, 1.55, false);
        ctx.font = '7px "Press Start 2P", monospace';
        ctx.fillStyle = '#cbd5e1';
        ctx.textAlign = 'center';
        ctx.fillText(comp.name.toUpperCase(), comp.x, comp.y - 46);
      });

      // Draw Player character
      if (state.player) {
        const blinkSkip = state.player.invulnTimer > 0 && Math.floor(state.time * 24) % 2 === 0;
        if (!blinkSkip) {
          drawActorOnCanvas(
            ctx,
            state.player.role,
            state.player.animState,
            animFrame,
            state.player.x,
            state.player.y,
            state.player.facing,
            1.65,
            false
          );
        }
        ctx.font = '7px "Press Start 2P", monospace';
        ctx.fillStyle = '#38bdf8';
        ctx.textAlign = 'center';
        ctx.fillText(`★ ${state.player.name.toUpperCase()}`, state.player.x, state.player.y - 49);
      }

      // Draw projectiles (slash waves & arrows)
      state.projectiles.forEach((pr) => {
        if (pr.kind === 'arrow') {
          const dir = pr.vx >= 0 ? 1 : -1;
          px(ctx, pr.x - 8 * dir, pr.y - 1, 16, 2, '#fef08a');
          px(ctx, pr.x + 6 * dir, pr.y - 2, 4, 4, '#f59e0b');
        } else {
          px(ctx, pr.x - 6, pr.y - 10, 12, 20, pr.color);
          px(ctx, pr.x - 2, pr.y - 7, 5, 14, '#ffffff');
        }
      });

      // Draw particles
      state.particles.forEach((pt) => {
        px(ctx, pt.x, pt.y, pt.size, pt.size, pt.color);
      });

      // Draw floating texts
      state.floatingTexts.forEach((ft) => {
        ctx.font = '8px "Press Start 2P", monospace';
        ctx.fillStyle = '#090d16';
        ctx.textAlign = 'center';
        ctx.fillText(ft.text, Math.round(ft.x) + 1, Math.round(ft.y) + 1);
        ctx.fillStyle = ft.color;
        ctx.fillText(ft.text, Math.round(ft.x), Math.round(ft.y));
      });

      ctx.restore();

      // Top-left Player HP HUD inside canvas
      if (state.player) {
        px(ctx, 8, 8, 118, 22, 'rgba(6, 10, 20, 0.85)');
        px(ctx, 8, 8, 118, 2, '#94a3b8');
        ctx.font = '7px "Press Start 2P", monospace';
        ctx.fillStyle = '#f8fafc';
        ctx.textAlign = 'left';
        ctx.fillText(`${state.player.name.toUpperCase()} HP`, 13, 17);
        px(ctx, 13, 20, 108, 6, '#1e293b');
        const hpRatio = Math.max(0, state.player.hp / state.player.maxHp);
        px(ctx, 13, 20, Math.round(108 * hpRatio), 6, hpRatio > 0.35 ? '#22c55e' : '#ef4444');
      }

      // Top-right objective / kingdom meter indicator
      px(ctx, W - 122, 8, 114, 18, 'rgba(6, 10, 20, 0.85)');
      ctx.font = '7px "Press Start 2P", monospace';
      ctx.fillStyle = '#fde047';
      ctx.textAlign = 'right';
      const hintLabel =
        state.phase === 'ch2_explore'
          ? 'KE KERAJAAN →'
          : state.phase === 'ch3_boss'
          ? 'BOSS: HAMA'
          : 'TAMAT CH.3';
      ctx.fillText(hintLabel, W - 13, 20);

      ctx.restore();
    }

    // -------------------------------------------------------------------------
    // 9. SCREEN RENDERERS (Ch.1 Narrator, Char Select, Gameplay, Endings)
    // -------------------------------------------------------------------------
    function renderScreen() {
      const main = document.getElementById('mainView');
      if (!main) return;

      if (state.screen === 'chapter1_narrator') {
        setChapterBadge(1);
        const line = CHAPTER_1_LINES[state.ch1Index] || CHAPTER_1_LINES[0];
        const isLast = state.ch1Index >= CHAPTER_1_LINES.length - 1;

        main.innerHTML = `
          <div class="flex flex-col gap-2.5 flex-1 justify-between">
            <!-- Chapter Title Header matching 80803.png -->
            <div class="text-center pt-1">
              <div class="font-pixel text-[10px] text-cyan-400 tracking-wider">CHAPTER 1</div>
              <div class="font-pixel text-[13px] sm:text-[14px] text-amber-300 mt-1">
                "Game Opo Iki Wokk"
              </div>
            </div>

            <!-- Unaltered Dark Room + Glowing TV Light Scene (click to load custom photo if desired) -->
            <div class="narrator-photo-frame mx-auto w-full" title="Klik untuk memakai foto lokal Anda sendiri">
              <img
                id="narratorSceneImg"
                src="${state.narratorPhotoSrc}"
                alt="Suasana ruang gelap dengan cahaya terang layar TV"
              />
              <button
                id="swapPhotoBtn"
                type="button"
                class="pixel-btn absolute bottom-2 right-2 px-2 py-1 text-[8px] bg-slate-900/85 text-slate-200 border border-slate-500/80"
              >
                GANTI FOTO
              </button>
            </div>

            <!-- Narrator / Dialogue Box matching 80803.png -->
            <div class="pixel-box p-3.5 flex flex-col gap-3">
              <div class="flex items-center justify-between">
                <span class="font-pixel text-[10px] px-2.5 py-1 rounded bg-amber-400 text-slate-950">
                  ${line.speaker}
                </span>
                <span class="font-pixel text-[10px] text-slate-300">
                  ${state.ch1Index + 1} / ${CHAPTER_1_LINES.length}
                </span>
              </div>

              <p class="font-retro text-[22px] leading-snug text-slate-100 min-h-[62px]">
                ${line.text}
              </p>

              <div class="flex items-center justify-between pt-1">
                <button
                  id="skipToSelectBtn"
                  type="button"
                  class="pixel-btn px-2.5 py-2 text-[9px] bg-slate-800 text-slate-300 border border-slate-500"
                >
                  PILIH KARAKTER
                </button>

                <button
                  id="ch1NextBtn"
                  type="button"
                  class="pixel-btn px-4 py-2 text-[10px] bg-amber-400 text-slate-950 border border-amber-200 flex items-center gap-2"
                >
                  <span>${isLast ? 'MASUK GAME' : 'LANJUT'}</span>
                  <span class="blink-indicator">▼</span>
                </button>
              </div>
            </div>
          </div>
        `;

        document.getElementById('ch1NextBtn').addEventListener('click', () => {
          soundEngine.ensureContext();
          soundEngine.playSfx('dialogue');
          if (!isLast) {
            state.ch1Index++;
            renderScreen();
          } else {
            state.screen = 'char_select';
            renderScreen();
          }
        });

        document.getElementById('skipToSelectBtn').addEventListener('click', () => {
          soundEngine.ensureContext();
          soundEngine.playSfx('click');
          state.screen = 'char_select';
          renderScreen();
        });

        document.getElementById('swapPhotoBtn').addEventListener('click', (e) => {
          e.stopPropagation();
          document.getElementById('customPhotoInput').click();
        });
        return;
      }

      if (state.screen === 'char_select') {
        setChapterBadge(2);
        const cards = [
          {
            key: 'ruww',
            title: 'RUWW',
            badge: 'SWORDSMAN',
            desc: 'Pedang & gelombang tebasan. AI lain ikut membantu.',
            color: 'border-sky-400'
          },
          {
            key: 'riss',
            title: 'RISS',
            badge: 'ARCHER',
            desc: 'Panah jarak jauh lincah. AI lain ikut membantu.',
            color: 'border-amber-400'
          },
          {
            key: 'zamm',
            title: 'ZAMM',
            badge: 'TANK',
            desc: 'Armor kuat & hantaman tombak. AI lain ikut membantu.',
            color: 'border-emerald-400'
          }
        ];

        main.innerHTML = `
          <div class="flex flex-col gap-3 flex-1 justify-between">
            <div class="text-center">
              <div class="font-pixel text-[9px] text-rose-400">CHAPTER 2 • FERR DADI JAHAT</div>
              <h2 class="font-pixel text-[12px] text-amber-300 mt-1">PILIH KARAKTER UTAMA</h2>
              <p class="font-retro text-[19px] text-slate-300 leading-tight mt-1">
                Ferr berubah menjadi <span class="text-emerald-400">Kurcaci Hama</span>! Pilih jagoanmu, dua teman lain akan mengikuti & menyerang otomatis lewat AI.
              </p>
            </div>

            <!-- Real-world 4 friends preview strip -->
            <div class="pixel-box p-2 flex items-center justify-around bg-slate-900/80">
              ${['ruww', 'riss', 'zamm', 'ferr']
                .map(
                  (k) => `
                <div class="flex flex-col items-center">
                  <img
                    src="${SPRITES.kids[k].toDataURL()}"
                    alt="${k}"
                    class="w-11 h-14 pixel-sprite-preview float-slow"
                  />
                  <span class="font-pixel text-[8px] ${k === 'ferr' ? 'text-rose-400' : 'text-slate-200'} uppercase mt-0.5">
                    ${k === 'ferr' ? 'FERR!' : k}
                  </span>
                </div>
              `
                )
                .join('')}
            </div>

            <!-- Character choice cards -->
            <div class="flex flex-col gap-2">
              ${cards
                .map((c) => {
                  const active = state.selectedHero === c.key;
                  const spriteUrl = SPRITES.actors[c.key].idle[0].toDataURL();
                  return `
                    <button
                      type="button"
                      data-hero="${c.key}"
                      class="hero-choice-card w-full text-left p-2.5 rounded border-2 flex items-center gap-3 transition ${
                        active
                          ? `${c.color} bg-slate-800/95 shadow-lg`
                          : 'border-slate-700 bg-slate-900/70 hover:border-slate-500'
                      }"
                    >
                      <img src="${spriteUrl}" alt="${c.title}" class="w-12 h-12 pixel-sprite-preview shrink-0" />
                      <div class="flex-1 min-w-0">
                        <div class="flex items-center justify-between gap-2">
                          <span class="font-pixel text-[11px] text-white">${c.title}</span>
                          <span class="font-pixel text-[8px] px-1.5 py-0.5 rounded bg-slate-950 text-cyan-300 border border-cyan-500/40">
                            ${c.badge}
                          </span>
                        </div>
                        <p class="font-retro text-[18px] text-slate-300 leading-tight mt-0.5">${c.desc}</p>
                      </div>
                    </button>
                  `;
                })
                .join('')}
            </div>

            <button
              id="startAdventureBtn"
              type="button"
              class="pixel-btn w-full py-3 text-[11px] bg-emerald-400 text-slate-950 border border-emerald-200"
            >
              MULAI PETUALANGAN ▶
            </button>
          </div>
        `;

        document.querySelectorAll('.hero-choice-card').forEach((btn) => {
          btn.addEventListener('click', () => {
            soundEngine.playSfx('click');
            state.selectedHero = btn.getAttribute('data-hero');
            renderScreen();
          });
        });

        document.getElementById('startAdventureBtn').addEventListener('click', () => {
          soundEngine.ensureContext();
          soundEngine.playSfx('dialogue');
          initAdventureWorld();
          state.screen = 'gameplay';
          renderScreen();
        });
        return;
      }

      if (state.screen === 'gameplay') {
        const isPreBoss = state.phase === 'ch3_preboss';
        const isPurified = state.phase === 'ch3_purified';
        const isDialogueOverlay = isPreBoss || isPurified;

        let dlgSpeaker = '';
        let dlgText = '';
        let dlgBtnText = 'LANJUT';

        if (isPreBoss) {
          const line = CHAPTER_3_PREBOSS_LINES[state.ch3LineIdx] || CHAPTER_3_PREBOSS_LINES[0];
          dlgSpeaker = line.speaker;
          dlgText = line.text;
          dlgBtnText = state.ch3LineIdx >= CHAPTER_3_PREBOSS_LINES.length - 1 ? 'BERTARUNG!' : 'LANJUT';
        } else if (isPurified) {
          const line = CHAPTER_3_PURIFIED_LINES[state.ch3AfterBossIdx] || CHAPTER_3_PURIFIED_LINES[0];
          dlgSpeaker = line.speaker;
          dlgText = line.text;
          dlgBtnText = state.ch3AfterBossIdx >= CHAPTER_3_PURIFIED_LINES.length - 1 ? 'KE CHAPTER 4' : 'LANJUT';
        }

        main.innerHTML = `
          <div class="flex flex-col gap-2.5 flex-1 justify-between">
            <!-- Phase banner -->
            <div class="flex items-center justify-between px-2 py-1 rounded bg-slate-900/90 border border-slate-700">
              <span class="font-pixel text-[8px] text-amber-300">
                ${
                  state.phase === 'ch2_explore'
                    ? 'CH.2: FERR DADI JAHAT'
                    : 'CH.3: OPO SENG FERR RASAKNO'
                }
              </span>
              <span class="font-pixel text-[8px] text-cyan-300">
                AI TIM AKTIF
              </span>
            </div>

            <!-- 2D Pixel Game Viewport -->
            <div class="pixel-box overflow-hidden relative">
              <canvas id="gameCanvas" width="360" height="216" class="pixel-canvas"></canvas>
            </div>

            <!-- Chapter 3 Pre-Boss & Post-Purification Dialogue Box -->
            ${
              isDialogueOverlay
                ? `
              <div class="pixel-box p-3 flex flex-col gap-2 border-emerald-400/80">
                <div class="font-pixel text-[9px] text-emerald-300">${dlgSpeaker}</div>
                <p class="font-retro text-[21px] leading-snug text-slate-100">${dlgText}</p>
                <div class="flex justify-end">
                  <button
                    id="ch3DialogueBtn"
                    type="button"
                    class="pixel-btn px-3.5 py-2 text-[10px] bg-amber-400 text-slate-950 border border-amber-200"
                  >
                    ${dlgBtnText} ▼
                  </button>
                </div>
              </div>
            `
                : `
              <div class="px-2 py-1 rounded bg-slate-900/75 border border-slate-800 font-retro text-[18px] text-slate-300 text-center">
                ${
                  state.phase === 'ch2_explore'
                    ? 'Jalan ke kanan menuju Kerajaan Kurcaci Hama & kalahkan hama penghalang!'
                    : 'Kalahkan Kurcaci Hama hingga roh jahatnya keluar!'
                }
              </div>
            `
            }

            <!-- Touch & Mouse Pixel Controls (MUNDUR, MAJU, LOMPAT, SERANG) -->
            <div class="pixel-box p-2.5 grid grid-cols-2 gap-3 bg-[#090f1f]">
              <!-- Left / Right Movement -->
              <div class="flex items-center gap-2">
                <button
                  id="btnMundur"
                  type="button"
                  class="pixel-btn flex-1 py-3.5 text-[9px] bg-slate-700 text-white border border-slate-400"
                >
                  ◀ MUNDUR
                </button>
                <button
                  id="btnMaju"
                  type="button"
                  class="pixel-btn flex-1 py-3.5 text-[9px] bg-slate-700 text-white border border-slate-400"
                >
                  MAJU ▶
                </button>
              </div>

              <!-- Jump & Attack -->
              <div class="flex items-center gap-2">
                <button
                  id="btnLompat"
                  type="button"
                  class="pixel-btn flex-1 py-3.5 text-[9px] bg-cyan-500 text-slate-950 border border-cyan-200"
                >
                  ▲ LOMPAT
                </button>
                <button
                  id="btnSerang"
                  type="button"
                  class="pixel-btn flex-1 py-3.5 text-[9px] bg-rose-500 text-white border border-rose-200"
                >
                  ⚔ SERANG
                </button>
              </div>
            </div>
          </div>
        `;

        bindControlButton('btnMundur', 'left', false);
        bindControlButton('btnMaju', 'right', false);
        bindControlButton('btnLompat', null, 'jump');
        bindControlButton('btnSerang', null, 'attack');

        if (isDialogueOverlay) {
          document.getElementById('ch3DialogueBtn').addEventListener('click', () => {
            soundEngine.playSfx('dialogue');
            if (isPreBoss) {
              if (state.ch3LineIdx < CHAPTER_3_PREBOSS_LINES.length - 1) {
                state.ch3LineIdx++;
                renderScreen();
              } else {
                state.phase = 'ch3_boss';
                renderScreen();
              }
            } else if (isPurified) {
              if (state.ch3AfterBossIdx < CHAPTER_3_PURIFIED_LINES.length - 1) {
                state.ch3AfterBossIdx++;
                renderScreen();
              } else {
                state.screen = 'ending_choice';
                setChapterBadge(4);
                renderScreen();
              }
            }
          });
        }

        renderGameplayCanvas();
        return;
      }

      if (state.screen === 'ending_choice') {
        setChapterBadge(4);
        main.innerHTML = `
          <div class="flex flex-col gap-3 flex-1 justify-between">
            <div class="text-center pt-1">
              <div class="font-pixel text-[10px] text-emerald-400">CHAPTER 4</div>
              <h2 class="font-pixel text-[12px] text-amber-300 mt-1">
                "Yeyy Ferr Dadi Anak Baik 🥰"
              </h2>
            </div>

            <!-- All 4 friends reunited in normal pixel form -->
            <div class="pixel-box p-3 flex flex-col items-center gap-2 bg-slate-900/90">
              <div class="flex items-end justify-center gap-3">
                ${['ruww', 'riss', 'zamm', 'ferr']
                  .map(
                    (k) => `
                  <div class="flex flex-col items-center">
                    <img src="${SPRITES.kids[k].toDataURL()}" alt="${k}" class="w-12 h-16 pixel-sprite-preview float-slow" />
                    <span class="font-pixel text-[8px] text-amber-200 uppercase mt-1">${k}</span>
                  </div>
                `
                  )
                  .join('')}
              </div>
              <p class="font-retro text-[21px] text-center text-slate-100 leading-snug mt-1">
                Roh jahat telah keluar dan Ferr kembali menjadi anak baik! Kini kalian berempat harus menentukan pilihan terakhir:
              </p>
            </div>

            <!-- Two Ending Choices -->
            <div class="flex flex-col gap-2.5">
              <button
                id="chooseExitBtn"
                type="button"
                class="pixel-btn w-full p-3 text-left bg-emerald-500 text-slate-950 border-2 border-emerald-200 flex flex-col gap-1"
              >
                <span class="font-pixel text-[10px]">1. KELUAR DARI DUNIA PIKSEL</span>
                <span class="font-retro text-[19px] text-slate-900 leading-tight">
                  Kembali ke waktu yang sama sebelum tersedot masuk ke dalam game.
                </span>
              </button>

              <button
                id="chooseStayBtn"
                type="button"
                class="pixel-btn w-full p-3 text-left bg-amber-500 text-slate-950 border-2 border-amber-200 flex flex-col gap-1"
              >
                <span class="font-pixel text-[10px]">2. TETAP DI DUNIA PIKSEL</span>
                <span class="font-retro text-[19px] text-slate-900 leading-tight">
                  Bertahan di dunia pixel dan berkeliling desa bersama.
                </span>
              </button>
            </div>
          </div>
        `;

        document.getElementById('chooseExitBtn').addEventListener('click', () => {
          soundEngine.playSfx('purify');
          soundEngine.startBgm('happy');
          state.endingType = 'happy';
          state.screen = 'ending_result';
          renderScreen();
        });

        document.getElementById('chooseStayBtn').addEventListener('click', () => {
          soundEngine.playSfx('bad');
          soundEngine.startBgm('bad');
          state.endingType = 'bad';
          state.badEndStep = 0;
          state.screen = 'ending_result';
          renderScreen();
        });
        return;
      }

      if (state.screen === 'ending_result') {
        setChapterBadge(4);
        if (state.endingType === 'happy') {
          main.innerHTML = `
            <div class="flex flex-col gap-3 flex-1 justify-between">
              <div class="text-center">
                <span class="font-pixel text-[10px] px-2.5 py-1 rounded bg-emerald-400 text-slate-950">
                  HAPPY END
                </span>
                <h2 class="font-pixel text-[13px] text-emerald-300 mt-2">
                  PULANG KE WAKTU YANG SAMA
                </h2>
              </div>

              <div class="narrator-photo-frame">
                <img src="${state.narratorPhotoSrc}" alt="Kembali ke ruang tengah" />
              </div>

              <div class="pixel-box p-3.5 flex flex-col gap-2.5">
                <p class="font-retro text-[21px] text-slate-100 leading-snug">
                  Ruww, Riss, Zamm, dan Ferr keluar dari dunia pixel dan tiba kembali di waktu yang sama persis sebelum mereka tersedot masuk! Persahabatan mereka makin kompak dan kaset misterius itu pun disimpan aman.
                </p>
                <button
                  id="replayBtn"
                  type="button"
                  class="pixel-btn w-full py-2.5 text-[10px] bg-cyan-400 text-slate-950 border border-cyan-100"
                >
                  MAIN LAGI DARI AWAL ↻
                </button>
              </div>
            </div>
          `;
        } else {
          const badStages = [
            {
              tag: 'AWAL BERTAHAN',
              title: 'BERKELILING DESA BERSAMA',
              desc: 'Ruww, Riss, Zamm, dan Ferr memilih tetap di dunia pixel. Awalnya mereka berempat berkeliling desa dengan penuh tawa dan rasa penasaran.'
            },
            {
              tag: 'BAD END',
              title: 'RAJA EGOIS & DESA HANCUR',
              desc: 'Beberapa hari berlalu, Ferr diangkat menjadi raja di sebuah desa. Namun sifat egois Ferr membuat keputusan seenaknya sendiri—hingga perlahan desa tersebut jatuh dan hancur!'
            }
          ];
          const cur = badStages[state.badEndStep] || badStages[1];
          const isFinalBad = state.badEndStep >= badStages.length - 1;

          main.innerHTML = `
            <div class="flex flex-col gap-3 flex-1 justify-between">
              <div class="text-center">
                <span class="font-pixel text-[10px] px-2.5 py-1 rounded ${
                  isFinalBad ? 'bg-rose-500 text-white' : 'bg-amber-400 text-slate-950'
                }">
                  ${cur.tag}
                </span>
                <h2 class="font-pixel text-[12px] ${isFinalBad ? 'text-rose-400' : 'text-amber-300'} mt-2">
                  ${cur.title}
                </h2>
              </div>

              <div class="pixel-box p-4 flex flex-col items-center gap-3 bg-slate-950">
                <div class="flex items-center justify-center gap-4">
                  <img src="${SPRITES.kids.ferr.toDataURL()}" alt="Ferr" class="w-16 h-20 pixel-sprite-preview" />
                  ${
                    isFinalBad
                      ? `<img src="${SPRITES.actors.kurcaci_hama.idle[0].toDataURL()}" alt="Bayangan Hama" class="w-14 h-14 pixel-sprite-preview opacity-80" />`
                      : `<div class="flex gap-1">
                          <img src="${SPRITES.kids.ruww.toDataURL()}" alt="Ruww" class="w-11 h-14 pixel-sprite-preview" />
                          <img src="${SPRITES.kids.riss.toDataURL()}" alt="Riss" class="w-11 h-14 pixel-sprite-preview" />
                          <img src="${SPRITES.kids.zamm.toDataURL()}" alt="Zamm" class="w-11 h-14 pixel-sprite-preview" />
                        </div>`
                  }
                </div>
                <p class="font-retro text-[21px] text-slate-200 leading-snug text-center">
                  ${cur.desc}
                </p>
              </div>

              <div class="flex gap-2">
                ${
                  !isFinalBad
                    ? `
                  <button
                    id="badNextBtn"
                    type="button"
                    class="pixel-btn flex-1 py-3 text-[10px] bg-rose-500 text-white border border-rose-200"
                  >
                    LANJUTKAN HARI ▼
                  </button>
                `
                    : `
                  <button
                    id="backChoiceBtn"
                    type="button"
                    class="pixel-btn flex-1 py-3 text-[9px] bg-slate-700 text-white border border-slate-400"
                  >
                    COBA PILIHAN LAIN
                  </button>
                  <button
                    id="replayBtn"
                    type="button"
                    class="pixel-btn flex-1 py-3 text-[9px] bg-amber-400 text-slate-950 border border-amber-200"
                  >
                    ULANG DARI CH.1 ↻
                  </button>
                `
                }
              </div>
            </div>
          `;

          const badNext = document.getElementById('badNextBtn');
          if (badNext) {
            badNext.addEventListener('click', () => {
              soundEngine.playSfx('bad');
              state.badEndStep++;
              renderScreen();
            });
          }

          const backChoice = document.getElementById('backChoiceBtn');
          if (backChoice) {
            backChoice.addEventListener('click', () => {
              soundEngine.playSfx('click');
              soundEngine.startBgm('opening');
              state.screen = 'ending_choice';
              renderScreen();
            });
          }
        }

        const replayBtn = document.getElementById('replayBtn');
        if (replayBtn) {
          replayBtn.addEventListener('click', () => {
            soundEngine.playSfx('click');
            soundEngine.startBgm('opening');
            state.screen = 'chapter1_narrator';
            state.ch1Index = 0;
            state.endingType = null;
            state.badEndStep = 0;
            renderScreen();
          });
        }
      }
    }

    function bindControlButton(btnId, holdKey, actionType) {
      const btn = document.getElementById(btnId);
      if (!btn) return;

      const pressDown = (e) => {
        e.preventDefault();
        soundEngine.ensureContext();
        btn.classList.add('is-pressed');
        if (holdKey) {
          state.input[holdKey] = true;
        } else if (actionType === 'jump') {
          state.input.jumpPressed = true;
        } else if (actionType === 'attack') {
          state.input.attackPressed = true;
        }
      };

      const releaseUp = (e) => {
        e.preventDefault();
        btn.classList.remove('is-pressed');
        if (holdKey) {
          state.input[holdKey] = false;
        }
      };

      btn.addEventListener('touchstart', pressDown, { passive: false });
      btn.addEventListener('touchend', releaseUp, { passive: false });
      btn.addEventListener('touchcancel', releaseUp, { passive: false });
      btn.addEventListener('mousedown', pressDown);
      btn.addEventListener('mouseup', releaseUp);
      btn.addEventListener('mouseleave', releaseUp);
    }

    // -------------------------------------------------------------------------
    // 10. KEYBOARD & FILE INPUT LISTENERS + MAIN LOOP
    // -------------------------------------------------------------------------
    document.getElementById('audioToggleBtn').addEventListener('click', () => {
      soundEngine.toggle();
    });

    document.getElementById('customPhotoInput').addEventListener('change', (e) => {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        if (typeof ev.target.result === 'string') {
          state.narratorPhotoSrc = ev.target.result;
          showToast('Foto pembuka berhasil dimuat!');
          renderScreen();
        }
      };
      reader.readAsDataURL(file);
    });

    window.addEventListener('keydown', (e) => {
      if (state.screen !== 'gameplay') return;
      const k = e.key.toLowerCase();
      if (k === 'arrowleft' || k === 'a') {
        state.input.left = true;
      } else if (k === 'arrowright' || k === 'd') {
        state.input.right = true;
      } else if (k === 'arrowup' || k === 'w' || e.code === 'Space') {
        e.preventDefault();
        state.input.jumpPressed = true;
      } else if (k === 'j' || k === 'z' || k === 'enter') {
        e.preventDefault();
        state.input.attackPressed = true;
      }
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowleft' || k === 'a') {
        state.input.left = false;
      } else if (k === 'arrowright' || k === 'd') {
        state.input.right = false;
      }
    });

    let lastTimestamp = performance.now();
    function mainLoop(now) {
      const dt = Math.min(0.05, Math.max(0.001, (now - lastTimestamp) / 1000));
      lastTimestamp = now;

      if (state.screen === 'gameplay') {
        updateGameplay(dt);
        renderGameplayCanvas();
      }

      requestAnimationFrame(mainLoop);
    }

    window.addEventListener('load', () => {
      soundEngine.updateHeaderButton();
      soundEngine.startBgm('opening');
      renderScreen();
      requestAnimationFrame(mainLoop);
    });
  </script>
</body>
</html>
```