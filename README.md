```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Happy New Year 2027, My Dearest Meera ✨</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;600;700&family=Great+Vibes&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    
    <style>
        /* Custom Fonts */
        .font-script { font-family: 'Great Vibes', cursive; }
        .font-bouncy { font-family: 'Fredoka', sans-serif; }
        .font-body { font-family: 'Inter', sans-serif; }

        /* Midnight Romantic Gradient Sky */
        body {
            background: radial-gradient(ellipse at bottom, #1e133a 0%, #0d081d 55%, #05020a 100%);
            min-height: 100vh;
            overflow-x: hidden;
            color: #fff;
            -webkit-tap-highlight-color: transparent;
            user-select: none;
        }

        /* Fullscreen Canvas */
        #fireworksCanvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            pointer-events: auto;
        }

        /* Playful Rubber & Elastic Animations */
        @keyframes rubberBand {
            0% { transform: scale3d(1, 1, 1); }
            30% { transform: scale3d(1.22, 0.78, 1); }
            40% { transform: scale3d(0.82, 1.18, 1); }
            50% { transform: scale3d(1.12, 0.88, 1); }
            65% { transform: scale3d(0.95, 1.05, 1); }
            75% { transform: scale3d(1.03, 0.97, 1); }
            100% { transform: scale3d(1, 1, 1); }
        }

        @keyframes jellyWobble {
            0%, 100% { transform: scale(1, 1); }
            25% { transform: scale(0.94, 1.06); }
            50% { transform: scale(1.05, 0.95); }
            75% { transform: scale(0.98, 1.02); }
        }

        @keyframes elasticPopIn {
            0% { opacity: 0; transform: scale(0.3) translateY(30px); }
            50% { opacity: 1; transform: scale(1.12) translateY(-6px); }
            70% { transform: scale(0.94) translateY(3px); }
            100% { opacity: 1; transform: scale(1) translateY(0); }
        }

        @keyframes letterWave {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-12px) scale(1.08); }
        }

        @keyframes shimmerGold {
            0% { background-position: -200% center; }
            100% { background-position: 200% center; }
        }

        @keyframes floatUp {
            0% { transform: translateY(110vh) scale(0.8) rotate(-6deg); opacity: 0; }
            10% { opacity: 0.9; }
            50% { transform: translateY(50vh) scale(1) rotate(6deg); }
            90% { opacity: 0.9; }
            100% { transform: translateY(-15vh) scale(1.1) rotate(-4deg); opacity: 0; }
        }

        @keyframes popAway {
            0% { transform: scale(1); opacity: 1; }
            40% { transform: scale(1.45, 0.65); opacity: 1; }
            100% { transform: scale(0); opacity: 0; }
        }

        @keyframes gentlePulse {
            0%, 100% { transform: scale(1); box-shadow: 0 0 20px rgba(244, 114, 182, 0.45); }
            50% { transform: scale(1.06); box-shadow: 0 0 35px rgba(251, 191, 36, 0.75); }
        }

        /* Utility Classes for Rubber Feel */
        .rubber-hover {
            transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.3s ease;
        }
        .rubber-hover:hover {
            animation: rubberBand 0.85s ease both;
        }
        .rubber-active:active {
            transform: scale3d(1.18, 0.82, 1) !important;
            transition: transform 0.1s ease;
        }

        .elastic-modal-enter {
            animation: elasticPopIn 0.55s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
        }

        .shimmer-text {
            background: linear-gradient(
                90deg,
                #ffd700 0%,
                #ff9eb5 25%,
                #ffffff 50%,
                #fbbf24 75%,
                #f472b6 100%
            );
            background-size: 200% auto;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: shimmerGold 4s linear infinite;
        }

        .wave-letter {
            display: inline-block;
            animation: letterWave 2.8s ease-in-out infinite;
            text-shadow: 0 0 18px rgba(255, 192, 203, 0.45);
        }

        .note-card {
            background: rgba(255, 255, 255, 0.08);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(255, 255, 255, 0.18);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.25);
            transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1), border-color 0.3s ease, background 0.3s ease;
        }
        .note-card:hover {
            background: rgba(255, 255, 255, 0.14);
            border-color: rgba(251, 191, 36, 0.55);
            transform: translateY(-6px) scale(1.03);
        }
        .note-card:active {
            animation: rubberBand 0.6s ease;
        }

        .balloon-item {
            position: fixed;
            bottom: -100px;
            z-index: 5;
            cursor: pointer;
            animation: floatUp linear forwards;
            filter: drop-shadow(0 6px 12px rgba(0,0,0,0.35));
            transition: transform 0.15s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        .balloon-item:active {
            animation: popAway 0.25s ease forwards !important;
        }

        .fab-glow {
            animation: gentlePulse 2.6s ease-in-out infinite;
        }
    </style>
</head>
<body class="font-body relative selection:bg-pink-500 selection:text-white">

    <!-- Full-Screen Interactive Fireworks Canvas -->
    <canvas id="fireworksCanvas"></canvas>

    <!-- Floating Poppable Hearts & Balloons Container -->
    <div id="floatingItemsContainer" class="fixed inset-0 pointer-events-none z-10 overflow-hidden"></div>

    <!-- Main UI Overlay -->
    <main class="relative z-20 flex flex-col items-center justify-start min-h-screen px-4 sm:px-6 pt-12 pb-28 pointer-events-none">
        
        <!-- Subtle Hint Pill -->
        <div class="pointer-events-auto mb-6 px-4 py-1.5 rounded-full bg-white/10 backdrop-blur-md border border-white/20 text-xs sm:text-sm text-pink-100/90 flex items-center gap-2 rubber-hover cursor-pointer shadow-lg" onclick="launchFinaleBarrage(3)">
            <span class="animate-bounce">✨</span>
            <span>Tap anywhere in the sky for fireworks!</span>
        </div>

        <!-- Hero Greeting Section -->
        <header class="text-center max-w-4xl mx-auto mb-10 sm:mb-14 pointer-events-auto">
            <!-- Bouncy Year Badge -->
            <div class="inline-block mb-3 px-5 py-1.5 rounded-full bg-gradient-to-r from-amber-400/20 via-pink-500/25 to-purple-500/20 border border-amber-300/40 backdrop-blur-md rubber-hover cursor-default">
                <span class="font-bouncy font-bold tracking-widest text-amber-300 text-sm sm:text-base drop-shadow">
                    🎉 WELCOME 2027 🎉
                </span>
            </div>

            <!-- Animated Waving Title -->
            <h1 id="heroTitle" class="font-bouncy font-bold text-4xl sm:text-6xl md:text-7xl leading-tight tracking-wide mb-3 select-none cursor-pointer" onclick="triggerElasticTitle(this)">
                <!-- Populated by JS for individual wave letters -->
            </h1>

            <!-- Romantic Subtitle -->
            <div class="flex items-center justify-center gap-2 sm:gap-3 mb-5">
                <span class="text-2xl sm:text-3xl animate-pulse">💖</span>
                <p class="font-script text-4xl sm:text-5xl md:text-6xl shimmer-text py-1">
                    My Dearest Meera
                </p>
                <span class="text-2xl sm:text-3xl animate-pulse">✨</span>
            </div>

            <!-- Cycling Typewriter Message -->
            <div class="h-10 sm:h-12 flex items-center justify-center">
                <p id="typewriterText" class="text-base sm:text-xl text-pink-100/95 font-light tracking-wide bg-black/25 backdrop-blur-sm px-5 py-2 rounded-full border border-white/10 shadow-inner">
                    Here's to a magical year with you...
                </p>
            </div>
        </header>

        <!-- Tappable Heartfelt Notes Section -->
        <section class="w-full max-w-5xl mx-auto pointer-events-auto">
            <div class="text-center mb-7">
                <h2 class="font-bouncy text-2xl sm:text-3xl font-semibold text-amber-200 drop-shadow flex items-center justify-center gap-2">
                    <span>Little Notes For You</span>
                    <span class="inline-block animate-bounce">💌</span>
                </h2>
                <p class="text-sm sm:text-base text-pink-200/80 mt-1">
                    Tap any glowing envelope to open a note from my heart
                </p>
            </div>

            <!-- 6-Card Responsive Grid -->
            <div id="notesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6">
                <!-- Populated dynamically by JavaScript -->
            </div>
        </section>

        <!-- Sweet Footer -->
        <footer class="mt-16 text-center text-pink-200/70 text-xs sm:text-sm pointer-events-auto">
            <p class="flex items-center justify-center gap-1.5">
                Made with endless love for <strong class="text-amber-300 font-semibold">Meera</strong>
                <span class="text-pink-400 animate-pulse">❤️</span>
                • Happy New Year 2027
            </p>
        </footer>
    </main>

    <!-- Floating Action Button: Grand Finale Fireworks -->
    <div class="fixed bottom-6 left-1/2 -translate-x-1/2 z-30 pointer-events-auto">
        <button id="finaleBtn"
            onclick="handleFinaleButton()"
            class="fab-glow rubber-active font-bouncy font-semibold text-sm sm:text-base px-6 sm:px-8 py-3.5 rounded-full bg-gradient-to-r from-pink-500 via-rose-500 to-amber-400 text-white border-2 border-white/40 shadow-2xl flex items-center gap-2.5 cursor-pointer hover:brightness-110 transition-all whitespace-nowrap">
            <span class="text-lg sm:text-xl">🎆</span>
            <span>Launch More Fireworks!</span>
        </button>
    </div>

    <!-- Heartfelt Note Glassmorphism Modal -->
    <div id="noteModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/65 backdrop-blur-md transition-opacity duration-300" onclick="closeModalOnBackdrop(event)">
        <div id="noteModalCard" class="relative w-full max-w-md rounded-3xl p-6 sm:p-8 bg-gradient-to-br from-[#2a1647]/95 via-[#1c1033]/95 to-[#120a24]/95 border border-pink-300/35 shadow-[0_20px_60px_rgba(0,0,0,0.65)] text-center overflow-hidden">
            
            <!-- Decorative Glow Orbs inside Modal -->
            <div class="absolute -top-12 -right-12 w-32 h-32 rounded-full bg-pink-500/25 blur-2xl pointer-events-none"></div>
            <div class="absolute -bottom-12 -left-12 w-32 h-32 rounded-full bg-amber-400/20 blur-2xl pointer-events-none"></div>

            <!-- Close Button -->
            <button onclick="closeNoteModal()" aria-label="Close note"
                class="absolute top-4 right-4 w-9 h-9 rounded-full bg-white/10 hover:bg-white/25 border border-white/20 flex items-center justify-center text-white text-lg rubber-active transition-all cursor-pointer">
                ✕
            </button>

            <!-- Modal Icon -->
            <div id="modalEmoji" class="text-5xl sm:text-6xl mb-4 drop-shadow-lg inline-block animate-bounce">
                💌
            </div>

            <!-- Modal Title -->
            <h3 id="modalTitle" class="font-bouncy text-2xl sm:text-3xl font-bold text-amber-300 mb-4 leading-snug">
                Title
            </h3>

            <!-- Modal Message Body -->
            <p id="modalMessage" class="text-pink-50/95 text-base sm:text-lg leading-relaxed mb-7 font-light">
                Message
            </p>

            <!-- Signature -->
            <p class="font-script text-3xl text-pink-300 mb-6">
                — Forever Yours ❤️
            </p>

            <!-- Done Button -->
            <button onclick="closeNoteModal()"
                class="rubber-hover rubber-active px-7 py-2.5 rounded-full bg-gradient-to-r from-pink-500 to-amber-400 text-white font-bouncy font-semibold text-sm sm:text-base shadow-lg border border-white/30 cursor-pointer">
                Keep This Close 💖
            </button>
        </div>
    </div>

    <script>
        /* =========================================================
           1. DATA: HEARTFELT NOTES FOR MEERA & TYPEWRITER PHRASES
        ========================================================= */
        const heartfeltNotes = [
            {
                id: 1,
                emoji: "💌",
                teaser: "Open for a Promise",
                title: "My Promise to You",
                message: "No matter how fast time flies or what 2027 brings our way, I promise to always be your biggest cheerleader, your safe place to land, and the one who holds your hand through every high and low.",
                accent: "from-pink-500/30 to-rose-500/15"
            },
            {
                id: 2,
                emoji: "✨",
                teaser: "My Favorite Thing About You",
                title: "Your Magical Smile",
                message: "Out of all the things I adore about you, Meera, my absolute favorite is the way your eyes light up when you laugh. You turn ordinary days into memories I want to replay forever.",
                accent: "from-amber-400/30 to-orange-500/15"
            },
            {
                id: 3,
                emoji: "🥂",
                teaser: "A Wish for Us in 2027",
                title: "To Our Best Year Yet",
                message: "Here is to 365 more days of silly jokes, late-night talks, shared dreams, spontaneous adventures, and growing even closer together. Happy New Year, my love!",
                accent: "from-purple-500/30 to-pink-500/15"
            },
            {
                id: 4,
                emoji: "🌹",
                teaser: "Thank You, Meera",
                title: "For Being You",
                message: "Thank you for your kindness, your patience, and the warmth you bring into my life every single day. Having you by my side is the greatest gift I could ever ask for.",
                accent: "from-rose-500/30 to-red-500/15"
            },
            {
                id: 5,
                emoji: "🌙",
                teaser: "When I Miss You",
                title: "Under the Same Sky",
                message: "Whenever we're apart and I miss you a little extra, I just think about your voice and look up at the stars—knowing we're under the same sky makes my heart feel right at home.",
                accent: "from-cyan-400/30 to-indigo-500/15"
            },
            {
                id: 6,
                emoji: "💖",
                teaser: "One Last Secret",
                title: "I Fall Harder Every Day",
                message: "The secret is... even after all the memories we've already made, I somehow find a brand-new reason to fall in love with you every single morning. You mean the world to me, Meera!",
                accent: "from-fuchsia-500/30 to-amber-400/15"
            }
        ];

        const romanticPhrases = [
            "Here's to more laughter & endless smiles... ✨",
            "More late-night talks under the stars... 🌙",
            "More adventures & silly memories together... 🥂",
            "Every moment with you is my favorite gift... 💖",
            "May 2027 be as bright & lovely as you, Meera... 🌹"
        ];

        /* =========================================================
           2. HERO TITLE WAVE & TYPEWRITER ANIMATION
        ========================================================= */
        function buildHeroTitle() {
            const titleEl = document.getElementById('heroTitle');
            const line1 = "Happy New Year";
            const line2 = "2027";
            
            const wrapLetters = (text, startDelay, extraClass = '') => {
                return text.split('').map((char, i) => {
                    if (char === ' ') return '<span class="inline-block w-2 sm:w-4"></span>';
                    const delay = (startDelay + i * 0.08).toFixed(2);
                    return `<span class="wave-letter shimmer-text ${extraClass}" style="animation-delay: ${delay}s">${char}</span>`;
                }).join('');
            };

            titleEl.innerHTML = `
                <div class="block">${wrapLetters(line1, 0)}</div>
                <div class="block mt-1 text-5xl sm:text-7xl md:text-8xl tracking-widest">${wrapLetters(line2, 0.5)}</div>
            `;
        }

        function triggerElasticTitle(el) {
            el.style.animation = 'none';
            el.offsetHeight; // trigger reflow
            el.style.animation = 'rubberBand 0.8s ease';
            launchFinaleBarrage(4);
        }

        // Cycling Typewriter Logic
        let phraseIndex = 0;
        let charIndex = 0;
        let isDeleting = false;

        function runTypewriter() {
            const el = document.getElementById('typewriterText');
            const currentPhrase = romanticPhrases[phraseIndex];

            if (isDeleting) {
                el.textContent = currentPhrase.substring(0, charIndex - 1);
                charIndex--;
            } else {
                el.textContent = currentPhrase.substring(0, charIndex + 1);
                charIndex++;
            }

            let speed = isDeleting ? 35 : 65;

            if (!isDeleting && charIndex === currentPhrase.length) {
                speed = 2200; // pause at full sentence
                isDeleting = true;
            } else if (isDeleting && charIndex === 0) {
                isDeleting = false;
                phraseIndex = (phraseIndex + 1) % romanticPhrases.length;
                speed = 450;
            }

            setTimeout(runTypewriter, speed);
        }

        /* =========================================================
           3. RENDER TAPPABLE NOTES GRID & MODAL LOGIC
        ========================================================= */
        function renderNotesGrid() {
            const grid = document.getElementById('notesGrid');
            grid.innerHTML = heartfeltNotes.map((note, idx) => `
                <button 
                    onclick="openNoteModal(${note.id}, event)"
                    class="note-card group relative rounded-3xl p-6 text-left flex flex-col items-center text-center cursor-pointer overflow-hidden"
                    style="animation: elasticPopIn 0.6s cubic-bezier(0.34, 1.56, 0.64, 1) ${0.15 * idx}s both;">
                    
                    <div class="absolute inset-0 bg-gradient-to-br ${note.accent} opacity-60 group-hover:opacity-100 transition-opacity duration-300 pointer-events-none"></div>
                    
                    <div class="relative z-10 w-16 h-16 rounded-2xl bg-white/10 border border-white/25 flex items-center justify-center text-3xl sm:text-4xl mb-4 shadow-inner group-hover:scale-110 group-hover:rotate-6 transition-transform duration-300">
                        ${note.emoji}
                    </div>
                    
                    <h3 class="relative z-10 font-bouncy font-semibold
