# Feliz-navidad-cielito-3
Espero te encante baby 💕!!
```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>¡Feliz Navidad, mi Javiercito! 🎄💙🌸</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Pacifico & Quicksand -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            pastelBlue: '#A8D8EA',
            pastelPink: '#F7C6D9',
            softCream: '#FFF8F0',
            warmGold: '#F4D06F',
            midnight: '#0f172a',
            wineRed: '#5c1421',
            wineLight: '#722f37',
          },
          fontFamily: {
            pacifico: ['Pacifico', 'cursive'],
            quicksand: ['Quicksand', 'sans-serif'],
          },
        },
      },
    };
  </script>

  <style>
    body {
      font-family: 'Quicksand', sans-serif;
      background: linear-gradient(160deg, #2b0810 0%, #5c1421 40%, #722f37 78%, #3d0c16 100%);
      color: #ffffff;
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* Glassmorphism cozy cards - Wine Red, Gold & White */
    .glass-card {
      background: rgba(255, 255, 255, 0.10);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(212, 175, 55, 0.38);
      box-shadow: 0 12px 36px rgba(25, 4, 9, 0.45);
    }

    /* Glassmorphism cozy cards */
    .glass-card {
      background: rgba(255, 248, 240, 0.11);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(255, 255, 255, 0.18);
      box-shadow: 0 12px 36px rgba(0, 0, 0, 0.28);
    }

    /* Snowfall canvas sits gently behind content */
    #snowCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 1;
    }

    /* Christmas string lights garland animation */
    @keyframes bulbGlowA {
      0%, 100% { opacity: 0.65; filter: brightness(0.9); }
      50% { opacity: 1; filter: brightness(1.35) drop-shadow(0 0 8px currentColor); }
    }
    @keyframes bulbGlowB {
      0%, 100% { opacity: 1; filter: brightness(1.3) drop-shadow(0 0 7px currentColor); }
      50% { opacity: 0.55; filter: brightness(0.85); }
    }
    .bulb-a { animation: bulbGlowA 2.2s infinite ease-in-out; }
    .bulb-b { animation: bulbGlowB 2.5s infinite ease-in-out; }

    /* Envelope animation - Wine Red, Gold & White Theme */
    .envelope-wrapper {
      perspective: 1000px;
    }
    .envelope-body {
      position: relative;
      width: 100%;
      max-width: 340px;
      height: 210px;
      margin: 0 auto;
      cursor: pointer;
      transition: transform 0.3s ease;
    }
    .envelope-body:hover {
      transform: translateY(-4px);
    }
    .envelope-base {
      position: absolute;
      inset: 0;
      background: linear-gradient(145deg, #722f37 0%, #5c1421 100%);
      border-radius: 16px;
      box-shadow: 0 14px 32px rgba(0, 0, 0, 0.45);
      overflow: hidden;
      border: 2.5px solid #d4af37;
    }
    .envelope-flap {
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 56%;
      background: linear-gradient(180deg, #8a3640 0%, #5c1421 100%);
      clip-path: polygon(0 0, 100% 0, 50% 100%);
      transform-origin: top;
      transition: transform 0.7s cubic-bezier(0.4, 0, 0.2, 1);
      z-index: 3;
      border-top-left-radius: 16px;
      border-top-right-radius: 16px;
      border-bottom: 1.5px solid #d4af37;
    }
    .envelope-body.opened .envelope-flap {
      transform: rotateX(180deg);
    }
    .envelope-seal {
      position: absolute;
      top: 44%;
      left: 50%;
      transform: translate(-50%, -50%);
      z-index: 4;
      transition: opacity 0.35s ease, transform 0.35s ease;
    }
    .envelope-body.opened .envelope-seal {
      opacity: 0;
      transform: translate(-50%, -50%) scale(0.5);
    }

    /* Confetti particles */
    .confetti-piece {
      position: fixed;
      z-index: 60;
      pointer-events: none;
      animation: fallConfetti 2.8s ease-out forwards;
    }
    @keyframes fallConfetti {
      0% { transform: translateY(-20px) rotate(0deg) scale(1); opacity: 1; }
      100% { transform: translateY(100vh) rotate(720deg) scale(0.8); opacity: 0; }
    }

    /* Smooth tab transition */
    .tab-panel {
      animation: fadeSlide 0.35s ease;
    }
    @keyframes fadeSlide {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Custom scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(212, 175, 55, 0.55);
      border-radius: 999px;
    }
  </style>
</head>
<body class="relative pb-24">

  <!-- Animated Snowfall Canvas -->
  <canvas id="snowCanvas"></canvas>

  <!-- Christmas String Lights Garland (Top Decoration) -->
  <div class="fixed top-0 left-0 right-0 z-40 pointer-events-none overflow-hidden h-12 sm:h-14" aria-hidden="true">
    <svg viewBox="0 0 1200 60" preserveAspectRatio="none" class="w-full h-full">
      <path d="M0,10 Q75,45 150,12 T300,12 T450,12 T600,12 T750,12 T900,12 T1050,12 T1200,10"
            fill="none" stroke="#166534" stroke-width="3.5" />
      <g>
        <rect x="46" y="21" width="8" height="6" rx="2" fill="#14532d" />
        <ellipse cx="50" cy="34" rx="6" ry="9" fill="#ef4444" color="#ef4444" class="bulb-a" />

        <rect x="121" y="24" width="8" height="6" rx="2" fill="#14532d" />
        <ellipse cx="125" cy="37" rx="6" ry="9" fill="#facc15" color="#facc15" class="bulb-b" />

        <rect x="221" y="21" width="8" height="6" rx="2" fill="#14532d" />
        <ellipse cx="225" cy="34" rx="6" ry="9" fill="#22c55e" color="#22c55e" class="bulb-a" />

        <rect x="316" y="14" width="8" height="6" rx="2" fill="#14532d" />
        <ellipse cx="320" cy="27" rx="6" ry="9" fill="#fef3c7" color="#fef3c7" class="bulb-b" />

        <rect x="416" y="18" width="8" height="6" rx="2" fill="#14532d" />
        <ellipse cx="420" cy="31" rx="6" ry="9" fill="#ef4444" color="#ef4444" class="bulb-a" />

        <rect x="516" y="14" width="8" height="6" rx="2" fill="#14532d" />
        <ellipse cx="520" cy="27" rx="6" ry="9" fill="#facc15" color="#facc15" class="bulb-b" />

        <rect x="616" y="14" width="8" height="6" rx="2" fill="#14532d" />
        <ellipse cx="620" cy="27" rx="6" ry="9" fill="#22c55e" color="#22c55e" class="bulb-a" />

        <rect x="716" y="18" width="8" height="6" rx="2" fill="#14532d" />
        <ellipse cx="720" cy="31" rx="6" ry="9" fill="#fef3c7" color="#fef3c7" class="bulb-b" />

        <rect x="816" y="14" width="8" height="6" rx="2" fill="#14532d" />
        <ellipse cx="820" cy="27" rx="6" ry="9" fill="#ef4444" color="#ef4444" class="bulb-a" />

        <rect x="916" y="21" width="8" height="6" rx="2" fill="#14532d" />
        <ellipse cx="920" cy="34" rx="6" ry="9" fill="#facc15" color="#facc15" class="bulb-b" />

        <rect x="1021" y="24" width="8" height="6" rx="2" fill="#14532d" />
        <ellipse cx="1025" cy="37" rx="6" ry="9" fill="#22c55e" color="#22c55e" class="bulb-a" />

        <rect x="1126" y="21" width="8" height="6" rx="2" fill="#14532d" />
        <ellipse cx="1130" cy="34" rx="6" ry="9" fill="#fef3c7" color="#fef3c7" class="bulb-b" />
      </g>
    </svg>
  </div>

  <!-- Main App Container -->
  <div class="relative z-10 max-w-2xl mx-auto px-4 pt-12 sm:pt-14 pb-8">

    <!-- Top Header -->
    <header class="text-center mb-6">
      <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/10 border border-white/20 text-xs font-semibold tracking-wider uppercase text-warmGold mb-3">
        <span>✨ Navidad 2026</span>
        <span>•</span>
        <span>De Avril para Javier</span>
      </div>
      <h1 class="font-pacifico text-3xl sm:text-4xl text-transparent bg-clip-text bg-gradient-to-r from-pastelBlue via-softCream to-pastelPink drop-shadow-md leading-snug">
        ¡Feliz Navidad, mi Javiercito! 🎄💙🌸
      </h1>
      <p class="text-sm sm:text-base text-softCream/85 mt-2">
        Un pequeño rincón hecho con mucho amor para ti, aunque hoy estemos lejitos ✨
      </p>
    </header>

    <!-- Navigation Tabs -->
    <nav class="glass-card rounded-2xl p-1.5 mb-6 grid grid-cols-4 gap-1 sm:gap-2 sticky top-3 z-30">
      <button type="button" data-tab="inicio" class="tab-btn active-tab py-2.5 px-1 sm:px-2 rounded-xl text-xs sm:text-sm font-bold transition-all flex flex-col sm:flex-row items-center justify-center gap-1 bg-gradient-to-r from-pastelPink/80 to-pastelBlue/80 text-midnight shadow">
        <span>🏠</span><span>Inicio</span>
      </button>
      <button type="button" data-tab="quiz" class="tab-btn py-2.5 px-1 sm:px-2 rounded-xl text-xs sm:text-sm font-bold transition-all flex flex-col sm:flex-row items-center justify-center gap-1 text-softCream/90 hover:bg-white/10">
        <span>💌</span><span>Quiz</span>
      </button>
      <button type="button" data-tab="ruleta" class="tab-btn py-2.5 px-1 sm:px-2 rounded-xl text-xs sm:text-sm font-bold transition-all flex flex-col sm:flex-row items-center justify-center gap-1 text-softCream/90 hover:bg-white/10">
        <span>🎡</span><span>Ruleta</span>
      </button>
      <button type="button" data-tab="propositos" class="tab-btn py-2.5 px-1 sm:px-2 rounded-xl text-xs sm:text-sm font-bold transition-all flex flex-col sm:flex-row items-center justify-center gap-1 text-softCream/90 hover:bg-white/10">
        <span>✨</span><span>2027</span>
      </button>
    </nav>

    <!-- ==================== TAB 1: INICIO ==================== -->
    <section id="tab-inicio" class="tab-panel space-y-5">

      <!-- Live Anniversary Counter Card -->
      <div class="glass-card rounded-3xl p-5 sm:p-6 text-center relative overflow-hidden">
        <!-- Decorative Christmas holly & pine SVGs in corners -->
        <svg class="absolute top-2.5 left-3 w-7 h-7 opacity-90" viewBox="0 0 36 36" aria-hidden="true">
          <path d="M18 18 C12 8, 4 10, 6 18 C4 26, 12 28, 18 18 Z" fill="#15803d" />
          <path d="M18 18 C24 8, 32 10, 30 18 C32 26, 24 28, 18 18 Z" fill="#16a34a" />
          <circle cx="18" cy="18" r="3" fill="#dc2626" />
          <circle cx="15" cy="15" r="2.3" fill="#ef4444" />
          <circle cx="21" cy="15" r="2.3" fill="#ef4444" />
        </svg>
        <svg class="absolute top-2.5 right-3 w-7 h-7 opacity-90 scale-x-[-1]" viewBox="0 0 36 36" aria-hidden="true">
          <path d="M18 18 C12 8, 4 10, 6 18 C4 26, 12 28, 18 18 Z" fill="#15803d" />
          <path d="M18 18 C24 8, 32 10, 30 18 C32 26, 24 28, 18 18 Z" fill="#16a34a" />
          <circle cx="18" cy="18" r="3" fill="#dc2626" />
          <circle cx="15" cy="15" r="2.3" fill="#ef4444" />
          <circle cx="21" cy="15" r="2.3" fill="#ef4444" />
        </svg>

        <h2 class="font-pacifico text-xl sm:text-2xl text-warmGold mb-1">
          Nuestro tiempo juntos
        </h2>
        <p class="text-xs sm:text-sm text-softCream/80 mb-5">
          Desde el <span class="font-bold text-pastelPink">17 de febrero de 2025</span> cada día contigo vale oro ❤️
        </p>

        <div class="grid grid-cols-3 sm:grid-cols-6 gap-2.5 sm:gap-3">
          <div class="bg-white/10 rounded-2xl p-3 border border-white/15">
            <div id="cnt-years" class="text-2xl sm:text-3xl font-bold text-pastelBlue">0</div>
            <div class="text-[11px] uppercase tracking-wide text-softCream/80">Años</div>
          </div>
          <div class="bg-white/10 rounded-2xl p-3 border border-white/15">
            <div id="cnt-months" class="text-2xl sm:text-3xl font-bold text-pastelPink">0</div>
            <div class="text-[11px] uppercase tracking-wide text-softCream/80">Meses</div>
          </div>
          <div class="bg-white/10 rounded-2xl p-3 border border-white/15">
            <div id="cnt-days" class="text-2xl sm:text-3xl font-bold text-warmGold">0</div>
            <div class="text-[11px] uppercase tracking-wide text-softCream/80">Días</div>
          </div>
          <div class="bg-white/10 rounded-2xl p-3 border border-white/15">
            <div id="cnt-hours" class="text-2xl sm:text-3xl font-bold text-pastelBlue">00</div>
            <div class="text-[11px] uppercase tracking-wide text-softCream/80">Horas</div>
          </div>
          <div class="bg-white/10 rounded-2xl p-3 border border-white/15">
            <div id="cnt-minutes" class="text-2xl sm:text-3xl font-bold text-pastelPink">00</div>
            <div class="text-[11px] uppercase tracking-wide text-softCream/80">Min</div>
          </div>
          <div class="bg-white/10 rounded-2xl p-3 border border-white/15">
            <div id="cnt-seconds" class="text-2xl sm:text-3xl font-bold text-warmGold">00</div>
            <div class="text-[11px] uppercase tracking-wide text-softCream/80">Seg</div>
          </div>
        </div>
      </div>

      <!-- Music Section Card -->
      <div class="glass-card rounded-3xl p-5 sm:p-6">
        <div class="flex items-center justify-between gap-3 mb-3">
          <h2 class="font-pacifico text-xl text-pastelPink">
            Dale play a nuestra canción 🎵
          </h2>
          <span class="text-2xl">🎧</span>
        </div>
        <p class="text-sm text-softCream/85 mb-4">
          Mientras exploras tu regalito navideño, puedes escuchar nuestra canción o activar la cajita musical suave que puse aquí mismo.
        </p>

        <div class="flex flex-col sm:flex-row gap-3 mb-2">
          <a id="songExternalLink"
             href="https://open.spotify.com/track/5rohUzwEoRsUvAA1Bf3DLo?si=Z2GQVyx6Rc6OYgDlhvdcew&utm_source=copy-link&sci=spotify%3Acard-config%3A2kXGsQT99bwoRFeYEPzH9I"
             target="_blank" rel="noopener noreferrer"
             class="flex-1 py-3 px-4 rounded-2xl bg-gradient-to-r from-[#1DB954] to-[#1aa34a] hover:brightness-110 text-white font-bold text-sm text-center shadow-lg transition transform active:scale-95 flex items-center justify-center gap-2">
            <span>🎵</span>
            <span>Dale play a nuestra canción</span>
          </a>

          <button type="button" id="musicBoxBtn"
                  class="flex-1 py-3 px-4 rounded-2xl bg-gradient-to-r from-pastelBlue to-pastelPink text-midnight font-bold text-sm shadow-lg transition transform active:scale-95 flex items-center justify-center gap-2">
            <span id="musicBoxIcon">▶️</span>
            <span id="musicBoxText">Cajita musical</span>
          </button>
        </div>
      </div>

      <!-- Quick Guide Card -->
      <div class="glass-card rounded-3xl p-5 text-center">
        <p class="text-sm text-softCream/90 leading-relaxed">
          Explora las pestañas de arriba: primero responde el <strong class="text-pastelPink">Quiz</strong> para abrir tu carta secreta 💌, luego gira la <strong class="text-pastelBlue">Ruleta</strong> (tienes 4 vueltas) 🎡, y al final revisa nuestros <strong class="text-warmGold">Propósitos 2027</strong> ✨.
        </p>
      </div>
    </section>

    <!-- ==================== TAB 2: QUIZ & SECRET LETTER ==================== -->
    <section id="tab-quiz" class="tab-panel hidden space-y-5">

      <!-- Quiz Form Card -->
      <div id="quizCard" class="glass-card rounded-3xl p-5 sm:p-6">
        <h2 class="font-pacifico text-2xl text-pastelPink text-center mb-1">
          Quiz de Pareja 💌
        </h2>
        <p class="text-xs sm:text-sm text-center text-softCream/80 mb-5">
          Responde las 4 preguntas para desbloquear tu carta secreta de Navidad 🌸
        </p>

        <form id="quizForm" class="space-y-4">
          <!-- Question 1: Multiple choice -->
          <div class="bg-white/5 rounded-2xl p-4 border border-white/10">
            <p class="font-bold text-sm sm:text-base text-warmGold mb-3">
              1. ¿Qué es lo que más me gusta hacer contigo?
            </p>
            <div class="space-y-2 text-sm">
              <label class="flex items-center gap-2.5 p-2.5 rounded-xl bg-white/5 hover:bg-white/10 cursor-pointer transition">
                <input type="radio" name="q1" value="Jugar Minecraft juntos 🎮" required class="accent-pink-400" />
                <span>Jugar Minecraft juntos 🎮</span>
              </label>
              <label class="flex items-center gap-2.5 p-2.5 rounded-xl bg-white/5 hover:bg-white/10 cursor-pointer transition">
                <input type="radio" name="q1" value="Platicar de todo y reírnos 💬" class="accent-pink-400" />
                <span>Platicar de todo y reírnos 💬</span>
              </label>
              <label class="flex items-center gap-2.5 p-2.5 rounded-xl bg-white/5 hover:bg-white/10 cursor-pointer transition">
                <input type="radio" name="q1" value="¡Todas las anteriores! ❤️" class="accent-pink-400" />
                <span>¡Todas las anteriores! ❤️</span>
              </label>
            </div>
          </div>

          <!-- Question 2: Open-ended -->
          <div class="bg-white/5 rounded-2xl p-4 border border-white/10">
            <label for="q2" class="block font-bold text-sm sm:text-base text-pastelPink mb-2">
              2. ¿Cuál ha sido tu anécdota o recuerdo más chistoso conmigo este año?
            </label>
            <textarea id="q2" rows="2" required placeholder="Escribe tu recuerdo favorito aquí..."
                      class="w-full rounded-xl p-3 bg-black/25 border border-white/20 text-sm text-white placeholder-white/40 focus:outline-none focus:border-pastelPink"></textarea>
          </div>

          <!-- Question 3: Open-ended -->
          <div class="bg-white/5 rounded-2xl p-4 border border-white/10">
            <label for="q3" class="block font-bold text-sm sm:text-base text-pastelBlue mb-2">
              3. ¿Qué fue lo primero que te llamó la atención de mí?
            </label>
            <textarea id="q3" rows="2" required placeholder="Cuéntame la verdad..."
                      class="w-full rounded-xl p-3 bg-black/25 border border-white/20 text-sm text-white placeholder-white/40 focus:outline-none focus:border-pastelBlue"></textarea>
          </div>

          <!-- Question 4: Open-ended -->
          <div class="bg-white/5 rounded-2xl p-4 border border-white/10">
            <label for="q4" class="block font-bold text-sm sm:text-base text-warmGold mb-2">
              4. ¿Qué es lo que más te gusta de nuestra relación?
            </label>
            <textarea id="q4" rows="2" required placeholder="Lo que sientas en tu corazoncito..."
                      class="w-full rounded-xl p-3 bg-black/25 border border-white/20 text-sm text-white placeholder-white/40 focus:outline-none focus:border-warmGold"></textarea>
          </div>

          <button type="submit"
                  class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-pastelPink via-warmGold to-pastelBlue text-midnight font-bold text-base shadow-xl transition transform active:scale-95">
            Desbloquear mi carta 💌
          </button>
        </form>
      </div>

      <!-- Unlocked Secret Envelope & Letter (Wine Red, Gold & White Theme) -->
      <div id="letterSection" class="hidden space-y-5">
        <div class="glass-card rounded-3xl p-6 text-center">
          <h2 class="font-pacifico text-2xl text-warmGold mb-2">
            ¡Lo lograste, mi amor! 🎉❤️
          </h2>
          <p class="text-sm text-softCream/85 mb-6">
            Toca el sobre para abrir tu carta secreta de Navidad:
          </p>

          <!-- Animated Envelope -->
          <div class="envelope-wrapper mb-4">
            <div id="envelopeBody" class="envelope-body" onclick="toggleEnvelope()">
              <div class="envelope-base flex items-end justify-center pb-5 relative">
                <!-- Decorative gold inner border -->
                <div class="absolute inset-2 rounded-xl border border-[#d4af37]/60 pointer-events-none"></div>
                <span class="text-white font-bold text-sm tracking-wide drop-shadow">
                  Para: Mi Javiercito <span class="text-[#d4af37]">✨</span>
                </span>
              </div>
              <div class="envelope-flap"></div>
              <div class="envelope-seal w-12 h-12 rounded-full bg-gradient-to-br from-[#f1d37a] via-[#d4af37] to-[#9b7a1f] border-2 border-white flex items-center justify-center text-xl shadow-lg">
                💌
              </div>
            </div>
          </div>

          <!-- Revealed Exact Letter (White paper framed in Wine Red & Gold) -->
          <div id="secretLetterBox" class="hidden mt-6 text-left bg-[#ffffff] text-[#5c1421] rounded-3xl p-6 sm:p-8 shadow-2xl border-4 border-[#5c1421] ring-2 ring-[#d4af37] relative">
            <div class="flex justify-between items-center mb-3 text-lg">
              <span class="text-[#d4af37]">✨</span>
              <span class="font-pacifico text-[#722f37] text-xl">Para ti, cielo</span>
              <span class="text-[#d4af37]">✨</span>
            </div>
            <p class="text-base sm:text-lg leading-relaxed font-medium text-[#5c1421] whitespace-pre-line">Mi Javiercito, cielito este año ha estado pesado pero quiero que sepas que a pesar de eso te amo, no te puedo pedir perdón por todo lo que hago y tampoco quisiera reclamarte por todo, aún así, estoy orgullosa de lo que haces y en lo que harás mi pequeñito, que tengas una hermosa navidad, i miss you, honey ;(❤️</p>
            <div class="mt-5 text-right font-pacifico text-lg text-[#722f37] border-t border-[#d4af37]/40 pt-3">
              — Tu Avril <span class="text-[#5c1421]">❤️</span>
            </div>
          </div>
        </div>

        <!-- Copyable Open Answers Card -->
        <div class="glass-card rounded-3xl p-5">
          <h3 class="font-bold text-base text-pastelBlue mb-2">
            Tus respuestas para enviarme 💬
          </h3>
          <p class="text-xs text-softCream/75 mb-3">
            Copia tus respuestas y mándamelas por mensaje, ¡me encantará leerlas!
          </p>
          <div id="savedAnswersPreview" class="bg-black/25 rounded-2xl p-4 text-xs sm:text-sm text-softCream/90 space-y-2 mb-3 whitespace-pre-line"></div>
          <button type="button" id="copyAnswersBtn" class="w-full py-2.5 rounded-xl bg-pastelBlue text-midnight font-bold text-sm hover:brightness-105 transition active:scale-95">
            📋 Copiar mis respuestas
          </button>
          <button type="button" id="redoQuizBtn" class="w-full mt-2 py-2 rounded-xl bg-white/10 text-softCream/80 text-xs hover:bg-white/20 transition">
            Volver a ver preguntas
          </button>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 3: RULETA NAVIDEÑA ==================== -->
    <section id="tab-ruleta" class="tab-panel hidden space-y-5">
      <div class="glass-card rounded-3xl p-5 sm:p-6 text-center">
        <h2 class="font-pacifico text-2xl text-warmGold mb-1">
          Ruleta Navideña 🎡
        </h2>
        <p class="text-xs sm:text-sm text-softCream/80 mb-3">
          Tienes <strong class="text-pastelPink">4 vueltas</strong> para ganar vales especiales. ¡Tómale captura a tus premios!
        </p>

        <!-- Remaining Spins Badge -->
        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/10 border border-white/20 text-sm font-bold mb-5">
          <span>🎟️ Vueltas restantes:</span>
          <span id="spinsLeftBadge" class="text-warmGold text-lg">4</span>
        </div>

        <!-- Wheel Container -->
        <div class="relative mx-auto w-[280px] h-[280px] sm:w-[320px] sm:h-[320px] mb-6">
          <!-- Top Pointer -->
          <div class="absolute -top-3 left-1/2 -translate-x-1/2 z-20 text-3xl drop-shadow-md">
            🔻
          </div>
          <canvas id="wheelCanvas" width="320" height="320" class="w-full h-full rounded-full shadow-2xl border-4 border-warmGold/80 bg-midnight"></canvas>
          <!-- Center Pin -->
          <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-10 h-10 rounded-full bg-softCream border-4 border-warmGold flex items-center justify-center shadow-lg z-10 text-base">
            🎁
          </div>
        </div>

        <button type="button" id="spinBtn"
                class="w-full max-w-xs mx-auto py-3.5 rounded-2xl bg-gradient-to-r from-pastelBlue via-pastelPink to-warmGold text-midnight font-bold text-base shadow-xl transition transform active:scale-95 disabled:opacity-50 disabled:cursor-not-allowed">
          ¡Girar la ruleta! ✨
        </button>

        <p id="noSpinsMsg" class="hidden mt-3 text-sm font-semibold text-pastelPink">
          ¡Ya usaste tus 4 vueltas, mi cielo! Disfruta muchísimo tus premios 🥰
        </p>
      </div>

      <!-- Won Prizes List -->
      <div class="glass-card rounded-3xl p-5">
        <div class="flex items-center justify-between mb-3">
          <h3 class="font-bold text-base text-pastelBlue">
            🏆 Mis Premios Ganados
          </h3>
          <span id="wonCountBadge" class="text-xs px-2.5 py-1 rounded-full bg-white/10 text-warmGold font-bold">0 / 4</span>
        </div>
        <ul id="wonPrizesList" class="space-y-2 text-sm text-softCream/90">
          <li class="text-xs text-softCream/55 italic text-center py-3">
            Aún no has girado la ruleta. ¡Presiona el botón de arriba!
          </li>
        </ul>
      </div>
    </section>

    <!-- ==================== TAB 4: PROPÓSITOS 2027 ==================== -->
    <section id="tab-propositos" class="tab-panel hidden space-y-5">
      <div class="glass-card rounded-3xl p-5 sm:p-6">
        <h2 class="font-pacifico text-2xl text-pastelBlue text-center mb-1">
          Propósitos 2027 ✨
        </h2>
        <p class="text-xs sm:text-sm text-center text-softCream/80 mb-5">
          Nuestra cápsula del tiempo. Marca los que más quieras cumplir conmigo y agrega los tuyos 💛
        </p>

        <!-- Goals Checklist -->
        <div id="goalsList" class="space-y-2.5 mb-5"></div>

        <!-- Add Custom Goal -->
        <form id="addGoalForm" class="flex gap-2">
          <input id="newGoalInput" type="text" placeholder="Escribe un nuevo propósito juntos..."
                 class="flex-1 rounded-2xl px-4 py-3 bg-black/25 border border-white/20 text-sm text-white placeholder-white/45 focus:outline-none focus:border-pastelPink" />
          <button type="submit"
                  class="px-4 py-3 rounded-2xl bg-gradient-to-r from-pastelPink to-warmGold text-midnight font-bold text-sm shadow transition active:scale-95">
            + Agregar
          </button>
        </form>
      </div>
    </section>

  </div>

  <!-- Prize Pop-up Modal -->
  <div id="prizeModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/65 backdrop-blur-sm">
    <div class="glass-card bg-slate-900/95 rounded-3xl p-6 max-w-sm w-full text-center border-2 border-warmGold/70 shadow-2xl transform transition">
      <div class="text-5xl mb-3">🎉</div>
      <h3 class="font-pacifico text-2xl text-warmGold mb-2">¡Felicidades, amor!</h3>
      <p class="text-xs uppercase tracking-wider text-pastelBlue font-bold mb-2">Tu premio ganado es:</p>
      <div id="modalPrizeText" class="bg-white/10 rounded-2xl p-4 text-base sm:text-lg font-bold text-softCream border border-white/15 mb-5"></div>
      <button type="button" id="closeModalBtn" class="w-full py-3 rounded-2xl bg-gradient-to-r from-pastelPink to-pastelBlue text-midnight font-bold text-sm shadow">
        ¡Guardar mi premio! ❤️
      </button>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden px-5 py-2.5 rounded-full bg-softCream text-midnight font-bold text-sm shadow-2xl">
    ¡Listo!
  </div>

  <script>
    // =========================================================================
    // 1. TOAST & CONFETTI HELPERS
    // =========================================================================
    function showToast(msg) {
      const toast = document.getElementById('toast');
      toast.textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(toast._t);
      toast._t = setTimeout(() => toast.classList.add('hidden'), 2600);
    }

    function launchConfetti(count = 35) {
      const colors = ['#A8D8EA', '#F7C6D9', '#F4D06F', '#FFFFFF', '#722f37'];
      for (let i = 0; i < count; i++) {
        const piece = document.createElement('div');
        piece.className = 'confetti-piece';
        piece.style.left = Math.random() * 100 + 'vw';
        piece.style.top = '-12px';
        piece.style.width = (6 + Math.random() * 7) + 'px';
        piece.style.height = (6 + Math.random() * 10) + 'px';
        piece.style.borderRadius = Math.random() > 0.5 ? '50%' : '2px';
        piece.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
        piece.style.animationDuration = (2 + Math.random() * 1.8) + 's';
        piece.style.animationDelay = (Math.random() * 0.4) + 's';
        document.body.appendChild(piece);
        setTimeout(() => piece.remove(), 4200);
      }
    }

    // =========================================================================
    // 2. TAB NAVIGATION
    // =========================================================================
    const tabButtons = document.querySelectorAll('.tab-btn');
    const tabPanels = {
      inicio: document.getElementById('tab-inicio'),
      quiz: document.getElementById('tab-quiz'),
      ruleta: document.getElementById('tab-ruleta'),
      propositos: document.getElementById('tab-propositos'),
    };

    tabButtons.forEach((btn) => {
      btn.addEventListener('click', () => {
        const target = btn.getAttribute('data-tab');
        Object.keys(tabPanels).forEach((key) => {
          tabPanels[key].classList.toggle('hidden', key !== target);
        });
        tabButtons.forEach((b) => {
          const isActive = b === btn;
          b.classList.toggle('active-tab', isActive);
          b.classList.toggle('bg-gradient-to-r', isActive);
          b.classList.toggle('from-pastelPink/80', isActive);
          b.classList.toggle('to-pastelBlue/80', isActive);
          b.classList.toggle('text-midnight', isActive);
          b.classList.toggle('shadow', isActive);
          b.classList.toggle('text-softCream/90', !isActive);
        });
        if (target === 'ruleta' && typeof drawWheel === 'function') {
          drawWheel();
        }
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });
    });

    // =========================================================================
    // 3. ANIMATED SNOWFALL
    // =========================================================================
    const snowCanvas = document.getElementById('snowCanvas');
    const sCtx = snowCanvas.getContext('2d');
    let snowflakes = [];

    function resizeSnow() {
      snowCanvas.width = window.innerWidth;
      snowCanvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resizeSnow);
    resizeSnow();

    for (let i = 0; i < 65; i++) {
      snowflakes.push({
        x: Math.random() * window.innerWidth,
        y: Math.random() * window.innerHeight,
        r: 1.5 + Math.random() * 3,
        speed: 0.5 + Math.random() * 1.4,
        drift: (Math.random() - 0.5) * 0.6,
        alpha: 0.35 + Math.random() * 0.55,
      });
    }

    function animateSnow() {
      sCtx.clearRect(0, 0, snowCanvas.width, snowCanvas.height);
      for (const f of snowflakes) {
        sCtx.beginPath();
        sCtx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
        sCtx.fillStyle = `rgba(255, 250, 245, ${f.alpha})`;
        sCtx.fill();
        f.y += f.speed;
        f.x += f.drift;
        if (f.y > snowCanvas.height + 5) {
          f.y = -5;
          f.x = Math.random() * snowCanvas.width;
        }
        if (f.x > snowCanvas.width + 5) f.x = -5;
        if (f.x < -5) f.x = snowCanvas.width + 5;
      }
      requestAnimationFrame(animateSnow);
    }
    animateSnow();

    // =========================================================================
    // 4. LIVE ANNIVERSARY COUNTER (Since Feb 17, 2025)
    // =========================================================================
    const startDate = new Date(2025, 1, 17, 0, 0, 0); // Months are 0-indexed (1 = Feb)

    function updateCounter() {
      const now = new Date();
      let years = now.getFullYear() - startDate.getFullYear();
      let months = now.getMonth() - startDate.getMonth();
      let days = now.getDate() - startDate.getDate();

      if (days < 0) {
        months -= 1;
        const prevMonth = new Date(now.getFullYear(), now.getMonth(), 0);
        days += prevMonth.getDate();
      }
      if (months < 0) {
        years -= 1;
        months += 12;
      }

      const hours = now.getHours();
      const minutes = now.getMinutes();
      const seconds = now.getSeconds();

      document.getElementById('cnt-years').textContent = Math.max(0, years);
      document.getElementById('cnt-months').textContent = Math.max(0, months);
      document.getElementById('cnt-days').textContent = Math.max(0, days);
      document.getElementById('cnt-hours').textContent = String(hours).padStart(2, '0');
      document.getElementById('cnt-minutes').textContent = String(minutes).padStart(2, '0');
      document.getElementById('cnt-seconds').textContent = String(seconds).padStart(2, '0');
    }
    updateCounter();
    setInterval(updateCounter, 1000);

    // =========================================================================
    // 5. MUSIC SECTION (Web Audio Music Box)
    // =========================================================================
    let audioCtx = null;
    let musicBoxPlaying = false;
    let musicBoxTimer = null;

    const melody = [
      [523.25, 420], [659.25, 420], [659.25, 220], [698.46, 220], [659.25, 220], [587.33, 220],
      [523.25, 420], [523.25, 420], [523.25, 220], [659.25, 220], [783.99, 220], [698.46, 220],
      [659.25, 420], [587.33, 420], [587.33, 220], [587.33, 220], [659.25, 220], [587.33, 220],
      [523.25, 700]
    ];

    function playNote(freq, dur) {
      if (!audioCtx) return;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = 'sine';
      osc.frequency.value = freq;
      gain.gain.setValueAtTime(0.001, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.08, audioCtx.currentTime + 0.03);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur / 1000);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + dur / 1000 + 0.05);
    }

    function loopMelody(idx = 0) {
      if (!musicBoxPlaying) return;
      const [freq, dur] = melody[idx];
      playNote(freq, dur);
      musicBoxTimer = setTimeout(() => {
        loopMelody((idx + 1) % melody.length);
      }, dur + 80);
    }

    document.getElementById('musicBoxBtn').addEventListener('click', () => {
      if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      musicBoxPlaying = !musicBoxPlaying;
      const icon = document.getElementById('musicBoxIcon');
      const text = document.getElementById('musicBoxText');
      if (musicBoxPlaying) {
        if (audioCtx.state === 'suspended') audioCtx.resume();
        icon.textContent = '⏸️';
        text.textContent = 'Pausar cajita';
        loopMelody(0);
      } else {
        icon.textContent = '▶️';
        text.textContent = 'Cajita musical';
        clearTimeout(musicBoxTimer);
      }
    });

    // =========================================================================
    // 6. QUIZ & SECRET ENVELOPE LETTER
    // =========================================================================
    const quizForm = document.getElementById('quizForm');
    const quizCard = document.getElementById('quizCard');
    const letterSection = document.getElementById('letterSection');
    const savedAnswersPreview = document.getElementById('savedAnswersPreview');

    quizForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const q1 = document.querySelector('input[name="q1"]:checked')?.value || '';
      const q2 = document.getElementById('q2').value.trim();
      const q3 = document.getElementById('q3').value.trim();
      const q4 = document.getElementById('q4').value.trim();

      const summary =
        `1. ¿Qué es lo que más me gusta hacer contigo?\n→ ${q1}\n\n` +
        `2. Mi recuerdo más chistoso contigo:\n→ ${q2}\n\n` +
        `3. Lo primero que me llamó la atención de ti:\n→ ${q3}\n\n` +
        `4. Lo que más me gusta de nuestra relación:\n→ ${q4}`;

      savedAnswersPreview.textContent = summary;
      try {
        localStorage.setItem('avril_javier_quiz_answers', summary);
      } catch (err) {}

      quizCard.classList.add('hidden');
      letterSection.classList.remove('hidden');
      launchConfetti(45);
      showToast('¡Carta secreta desbloqueada! 💌');
    });

    window.toggleEnvelope = function() {
      const env = document.getElementById('envelopeBody');
      const box = document.getElementById('secretLetterBox');
      env.classList.toggle('opened');
      if (env.classList.contains('opened')) {
        setTimeout(() => {
          box.classList.remove('hidden');
          launchConfetti(25);
        }, 350);
      }
    };

    document.getElementById('copyAnswersBtn').addEventListener('click', () => {
      const text = savedAnswersPreview.textContent;
      const temp = document.createElement('textarea');
      temp.value = text;
      document.body.appendChild(temp);
      temp.select();
      try {
        document.execCommand('copy');
        showToast('¡Respuestas copiadas! Mándamelas ❤️');
      } catch (err) {
        showToast('Mantén presionado el texto para copiarlo');
      }
      document.body.removeChild(temp);
    });

    document.getElementById('redoQuizBtn').addEventListener('click', () => {
      letterSection.classList.add('hidden');
      quizCard.classList.remove('hidden');
    });

    // =========================================================================
    // 7. RULETA NAVIDEÑA (EXACTLY 4 SPINS, 6 PRIZES)
    // =========================================================================
    const prizes = [
      "Una tarde jugando Minecraft juntos 🎮",
      "Un abrazo enorme en cuanto nos veamos 🤗",
      "Un dulce favorito tuyo 🍬",
      "Mándame un mensaje donde sea diciendo *Gordita* 💌",
      "Una salida para usarse cuando tú quieras 🥰",
      "Una foto tuya en este momento 📸"
    ];

    const shortLabels = [
      "Minecraft 🎮",
      "Abrazo enorme 🤗",
      "Dulce favorito 🍬",
      "Msg: *Gordita* 💌",
      "Salida especial 🥰",
      "Foto tuya ahora 📸"
    ];

    const segmentColors = ['#A8D8EA', '#F7C6D9', '#FFF8F0', '#F4D06F', '#A8D8EA', '#F7C6D9'];
    const wheelCanvas = document.getElementById('wheelCanvas');
    const wCtx = wheelCanvas.getContext('2d');
    const arc = (Math.PI * 2) / prizes.length;
    let currentAngle = 0;
    let isSpinning = false;

    const MAX_SPINS = 4;
    let wonPrizes = [];
    try {
      wonPrizes = JSON.parse(localStorage.getItem('avril_javier_prizes') || '[]');
    } catch (err) {
      wonPrizes = [];
    }
    let spinsLeft = Math.max(0, MAX_SPINS - wonPrizes.length);

    function drawWheel() {
      const cx = wheelCanvas.width / 2;
      const cy = wheelCanvas.height / 2;
      const radius = cx - 4;
      wCtx.clearRect(0, 0, wheelCanvas.width, wheelCanvas.height);

      for (let i = 0; i < prizes.length; i++) {
        const angle = currentAngle + i * arc;
        wCtx.beginPath();
        wCtx.moveTo(cx, cy);
        wCtx.arc(cx, cy, radius, angle, angle + arc);
        wCtx.closePath();
        wCtx.fillStyle = segmentColors[i];
        wCtx.fill();
        wCtx.lineWidth = 2;
        wCtx.strokeStyle = '#1e293b';
        wCtx.stroke();

        wCtx.save();
        wCtx.translate(cx, cy);
        wCtx.rotate(angle + arc / 2);
        wCtx.textAlign = 'right';
        wCtx.fillStyle = '#0f172a';
        wCtx.font = 'bold 13px Quicksand, sans-serif';
        wCtx.fillText(shortLabels[i], radius - 16, 5);
        wCtx.restore();
      }
    }

    function renderPrizes() {
      document.getElementById('spinsLeftBadge').textContent = spinsLeft;
      document.getElementById('wonCountBadge').textContent = `${wonPrizes.length} / ${MAX_SPINS}`;
      const spinBtn = document.getElementById('spinBtn');
      const noSpinsMsg = document.getElementById('noSpinsMsg');
      const list = document.getElementById('wonPrizesList');

      if (spinsLeft <= 0) {
        spinBtn.disabled = true;
        noSpinsMsg.classList.remove('hidden');
      } else {
        spinBtn.disabled = false;
        noSpinsMsg.classList.add('hidden');
      }

      if (wonPrizes.length === 0) {
        list.innerHTML = `<li class="text-xs text-softCream/55 italic text-center py-3">Aún no has girado la ruleta. ¡Presiona el botón de arriba!</li>`;
      } else {
        list.innerHTML = wonPrizes.map((p, idx) => `
          <li class="flex items-center gap-3 p-3 rounded-2xl bg-white/10 border border-white/15">
            <span class="w-6 h-6 rounded-full bg-warmGold text-midnight font-bold text-xs flex items-center justify-center shrink-0">${idx + 1}</span>
            <span class="font-semibold">${p}</span>
          </li>
        `).join('');
      }
    }

    document.getElementById('spinBtn').addEventListener('click', () => {
      if (isSpinning || spinsLeft <= 0) return;
      isSpinning = true;

      const extraSpins = 5 + Math.random() * 4;
      const targetAngle = currentAngle + extraSpins * Math.PI * 2;
      const startAngle = currentAngle;
      const duration = 3800;
      const startTime = performance.now();

      function animateSpin(now) {
        const elapsed = now - startTime;
        const t = Math.min(elapsed / duration, 1);
        const easeOut = 1 - Math.pow(1 - t, 3);
        currentAngle = startAngle + (targetAngle - startAngle) * easeOut;
        drawWheel();

        if (t < 1) {
          requestAnimationFrame(animateSpin);
        } else {
          isSpinning = false;
          const normalized = ((Math.PI * 1.5 - (currentAngle % (Math.PI * 2))) + Math.PI * 2) % (Math.PI * 2);
          const winningIdx = Math.floor(normalized / arc) % prizes.length;
          const wonPrize = prizes[winningIdx];

          wonPrizes.push(wonPrize);
          spinsLeft = Math.max(0, MAX_SPINS - wonPrizes.length);
          try {
            localStorage.setItem('avril_javier_prizes', JSON.stringify(wonPrizes));
          } catch (err) {}
          renderPrizes();

          document.getElementById('modalPrizeText').textContent = wonPrize;
          const modal = document.getElementById('prizeModal');
          modal.classList.remove('hidden');
          modal.classList.add('flex');
          launchConfetti(40);
        }
      }
      requestAnimationFrame(animateSpin);
    });

    document.getElementById('closeModalBtn').addEventListener('click', () => {
      const modal = document.getElementById('prizeModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    });

    drawWheel();
    renderPrizes();

    // =========================================================================
    // 8. PROPÓSITOS 2027 (LOCAL STORAGE)
    // =========================================================================
    const defaultGoals = [
      { id: 1, text: "Pasar más tiempo juntos y vernos más seguido", done: false },
      { id: 2, text: "Seguir avanzando en nuestro mundo de Minecraft", done: false },
      { id: 3, text: "Tener una cita súper bonita", done: false },
      { id: 4, text: "Seguir apoyándonos en las buenas y en las malas", done: false },
      { id: 5, text: "Celebrar nuestro aniversario el 17 de febrero", done: false }
    ];

    let goals = defaultGoals;
    try {
      goals = JSON.parse(localStorage.getItem('avril_javier_goals_2027') || 'null') || defaultGoals;
    } catch (err) {
      goals = defaultGoals;
    }

    function saveAndRenderGoals() {
      try {
        localStorage.setItem('avril_javier_goals_2027', JSON.stringify(goals));
      } catch (err) {}
      const container = document.getElementById('goalsList');
      container.innerHTML = goals.map(g => `
        <label class="flex items-center gap-3 p-3.5 rounded-2xl bg-white/10 hover:bg-white/15 border border-white/15 cursor-pointer transition">
          <input type="checkbox" ${g.done ? 'checked' : ''} onchange="toggleGoal(${g.id})" class="w-5 h-5 accent-pink-400 shrink-0" />
          <span class="text-sm sm:text-base flex-1 ${g.done ? 'line-through text-softCream/50' : 'text-softCream font-medium'}">${g.text}</span>
          ${g.id > 5 ? `<button type="button" onclick="deleteGoal(${g.id})" class="text-xs text-rose-300 hover:text-rose-400 px-1">✕</button>` : ''}
        </label>
      `).join('');
    }

    window.toggleGoal = function(id) {
      goals = goals.map(g => g.id === id ? { ...g, done: !g.done } : g);
      saveAndRenderGoals();
    };

    window.deleteGoal = function(id) {
      goals = goals.filter(g => g.id !== id);
      saveAndRenderGoals();
    };

    document.getElementById('addGoalForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const input = document.getElementById('newGoalInput');
      const val = input.value.trim();
      if (!val) return;
      goals.push({ id: Date.now(), text: val, done: false });
      input.value = '';
      saveAndRenderGoals();
      showToast('¡Propósito agregado! ✨');
    });

    saveAndRenderGoals();
  </script>
</body>
</html>
```
