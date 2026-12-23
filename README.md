```html
<!DOCTYPE html>
<html lang="my">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>စိတ်ဆိုးနေတာလား? 🥺</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Noto Sans Myanmar -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Myanmar:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Canvas Confetti for Celebration -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

    <style>
        * {
            font-family: 'Noto Sans Myanmar', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background: linear-gradient(135deg, #ffe4e6 0%, #fff1f2 40%, #f3e8ff 100%);
            min-height: 100vh;
            overflow: hidden;
            position: relative;
        }

        /* Floating Background Elements */
        .bg-particle {
            position: fixed;
            pointer-events: none;
            z-index: 0;
            animation: floatUp linear infinite;
            opacity: 0.6;
        }

        @keyframes floatUp {
            0% {
                transform: translateY(105vh) rotate(0deg) scale(0.8);
                opacity: 0;
            }
            20% { opacity: 0.7; }
            80% { opacity: 0.7; }
            100% {
                transform: translateY(-10vh) rotate(360deg) scale(1.2);
                opacity: 0;
            }
        }

        /* Gentle Bounce for Cute Character */
        @keyframes gentleBounce {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }

        .character-bounce {
            animation: gentleBounce 2.5s ease-in-out infinite;
        }

        /* Heartbeat animation */
        @keyframes heartbeat {
            0%, 100% { transform: scale(1); }
            25% { transform: scale(1.08); }
            50% { transform: scale(1); }
            75% { transform: scale(1.08); }
        }

        .heart-beat {
            animation: heartbeat 1.5s infinite;
        }

        /* Glassmorphism Card */
        .glass-card {
            background: rgba(255, 255, 255, 0.78);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 2px solid rgba(255, 255, 255, 0.9);
            box-shadow: 0 20px 50px rgba(244, 114, 182, 0.2), 0 8px 20px rgba(192, 132, 252, 0.15);
        }

        /* Dodging button smooth transition */
        #no-btn {
            transition: left 0.25s cubic-bezier(0.34, 1.56, 0.64, 1), top 0.25s cubic-bezier(0.34, 1.56, 0.64, 1), transform 0.2s;
            z-index: 50;
        }

        /* Yes button smooth scaling */
        #yes-btn {
            transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.3s ease;
        }

        /* Coupon shimmer effect */
        .coupon-card {
            background: linear-gradient(135deg, #fff5f7 0%, #ffffff 50%, #f5f3ff 100%);
            border: 2px dashed #f472b6;
            position: relative;
            overflow: hidden;
        }

        .coupon-claimed {
            background: linear-gradient(135deg, #fce7f3 0%, #ede9fe 100%);
            border: 2px solid #ec4899;
            animation: popIn 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        @keyframes popIn {
            0% { transform: scale(0.9); opacity: 0.7; }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); opacity: 1; }
        }

        /* Fade transition between screens */
        .screen {
            transition: opacity 0.5s ease, transform 0.5s ease;
        }
        .screen.hidden-screen {
            display: none;
            opacity: 0;
            transform: scale(0.95);
        }
    </style>
</head>
<body class="flex items-center justify-center p-4">

    <!-- Floating Background Hearts Container -->
    <div id="particles-container"></div>

    <!-- Main Container -->
    <main class="relative z-10 w-full max-w-md mx-auto">

        <!-- ================= SCREEN 1: INITIAL APOLOGY CARD ================= -->
        <section id="initial-screen" class="screen glass-card rounded-3xl p-6 sm:p-8 text-center">
            
            <!-- Cute Shy Bunny Holding Heart (Inline SVG) -->
            <div class="character-bounce flex justify-center mb-4">
                <svg width="130" height="130" viewBox="0 0 140 140" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <!-- Left Ear -->
                    <ellipse cx="48" cy="36" rx="12" ry="26" transform="rotate(-12 48 36)" fill="#FFFFFF" stroke="#F9A8D4" stroke-width="3"/>
                    <ellipse cx="48" cy="38" rx="6" ry="17" transform="rotate(-12 48 38)" fill="#FCE7F3"/>
                    <!-- Right Ear -->
                    <ellipse cx="92" cy="36" rx="12" ry="26" transform="rotate(12 92 36)" fill="#FFFFFF" stroke="#F9A8D4" stroke-width="3"/>
                    <ellipse cx="92" cy="38" rx="6" ry="17" transform="rotate(12 92 38)" fill="#FCE7F3"/>
                    <!-- Head -->
                    <circle cx="70" cy="78" r="36" fill="#FFFFFF" stroke="#F9A8D4" stroke-width="3"/>
                    <!-- Blush Cheeks -->
                    <ellipse cx="47" cy="84" rx="7" ry="4.5" fill="#FBCFE8" opacity="0.85"/>
                    <ellipse cx="93" cy="84" rx="7" ry="4.5" fill="#FBCFE8" opacity="0.85"/>
                    <!-- Shy Pleading Eyes -->
                    <circle cx="56" cy="74" r="4.5" fill="#4B5563"/>
                    <circle cx="54.5" cy="72.5" r="1.5" fill="#FFFFFF"/>
                    <circle cx="84" cy="74" r="4.5" fill="#4B5563"/>
                    <circle cx="82.5" cy="72.5" r="1.5" fill="#FFFFFF"/>
                    <!-- Tiny Sad/Shy Mouth -->
                    <path d="M65 86 Q70 82 75 86" stroke="#6B7280" stroke-width="2.5" stroke-linecap="round" fill="none"/>
                    <!-- Little Heart Held in Front -->
                    <g class="heart-beat" style="transform-origin: 70px 110px;">
                        <path d="M70 124C70 124 50 112 50 99C50 93.5 54.5 89 60 89C63.5 89 66.5 91 70 94.5C73.5 91 76.5 89 80 89C85.5 89 90 93.5 90 99C90 112 70 124 70 124Z" fill="#F43F5E"/>
                        <path d="M58 95 C56 97 56 99 57 101" stroke="#FFE4E6" stroke-width="2" stroke-linecap="round"/>
                    </g>
                    <!-- Tiny Paws -->
                    <ellipse cx="52" cy="108" rx="8" ry="6" fill="#FFFFFF" stroke="#F9A8D4" stroke-width="2.5"/>
                    <ellipse cx="88" cy="108" rx="8" ry="6" fill="#FFFFFF" stroke="#F9A8D4" stroke-width="2.5"/>
                </svg>
            </div>

            <!-- Dynamic Pleading Message Bubble (Appears when dodging) -->
            <div id="pleading-bubble" class="min-h-[2rem] mb-2 flex items-center justify-center">
                <span id="pleading-text" class="inline-block px-3 py-1 rounded-full bg-pink-100 text-pink-600 text-sm font-medium opacity-0 transition-opacity duration-300">
                    <!-- Dynamic text will appear here -->
                </span>
            </div>

            <!-- Heading -->
            <h1 class="text-2xl sm:text-3xl font-bold text-rose-500 mb-3 leading-snug">
                စိတ်ဆိုးနေတာလား?
            </h1>

            <!-- Subtext -->
            <p class="text-gray-600 text-base sm:text-lg leading-relaxed mb-8 px-2">
                ငါ့ကို စိတ်မဆိုးပါနဲ့တော့နော်... <br class="hidden sm:block">နည်းနည်းလေးတော့ စကားပြန်ပြောပါဦး 🥺
            </p>

            <!-- Buttons Area -->
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 min-h-[110px]">
                <!-- Primary Button: Forgive -->
                <button id="yes-btn"
                    class="w-full sm:w-auto px-6 py-3.5 rounded-2xl bg-gradient-to-r from-pink-400 via-rose-400 to-purple-400 text-white font-semibold text-base sm:text-lg shadow-lg shadow-pink-300/50 hover:shadow-pink-400/70 active:scale-95 cursor-pointer">
                    မစိတ်ဆိုးတော့ဘူး 😊
                </button>

                <!-- Secondary Button: Still Mad (Dodges away) -->
                <button id="no-btn"
                    class="w-full sm:w-auto px-6 py-3.5 rounded-2xl bg-white text-gray-500 border-2 border-pink-200 font-medium text-base sm:text-lg shadow-sm hover:bg-pink-50 cursor-pointer">
                    စိတ်ဆိုးသေးတယ် 😤
                </button>
            </div>
        </section>

        <!-- ================= SCREEN 2: FORGIVENESS CELEBRATION ================= -->
        <section id="celebration-screen" class="screen hidden-screen glass-card rounded-3xl p-6 sm:p-8 text-center">
            
            <!-- Happy Bunny with Sparkles SVG -->
            <div class="character-bounce flex justify-center mb-4">
                <svg width="130" height="130" viewBox="0 0 140 140" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <!-- Sparkles -->
                    <path d="M25 40 L28 47 L35 50 L28 53 L25 60 L22 53 L15 50 L22 47 Z" fill="#FBBF24"/>
                    <path d="M115 35 L117 40 L122 42 L117 44 L115 49 L113 44 L108 42 L113 40 Z" fill="#EC4899"/>
                    <path d="M110 90 L112 94 L116 96 L112 98 L110 102 L108 98 L104 96 L108 94 Z" fill="#A855F7"/>
                    <!-- Ears -->
                    <ellipse cx="48" cy="34" rx="12" ry="26" transform="rotate(-18 48 34)" fill="#FFFFFF" stroke="#F472B6" stroke-width="3"/>
                    <ellipse cx="48" cy="36" rx="6" ry="17" transform="rotate(-18 48 36)" fill="#FCE7F3"/>
                    <ellipse cx="92" cy="34" rx="12" ry="26" transform="rotate(18 92 34)" fill="#FFFFFF" stroke="#F472B6" stroke-width="3"/>
                    <ellipse cx="92" cy="36" rx="6" ry="17" transform="rotate(18 92 36)" fill="#FCE7F3"/>
                    <!-- Head -->
                    <circle cx="70" cy="78" r="36" fill="#FFFFFF" stroke="#F472B6" stroke-width="3"/>
                    <!-- Happy Blush -->
                    <ellipse cx="46" cy="84" rx="8" ry="5" fill="#F9A8D4" opacity="0.8"/>
                    <ellipse cx="94" cy="84" rx="8" ry="5" fill="#F9A8D4" opacity="0.8"/>
                    <!-- Happy Curved Eyes -->
                    <path d="M49 74 Q56 66 63 74" stroke="#4B5563" stroke-width="3" stroke-linecap="round" fill="none"/>
                    <path d="M77 74 Q84 66 91 74" stroke="#4B5563" stroke-width="3" stroke-linecap="round" fill="none"/>
                    <!-- Happy Smile -->
                    <path d="M62 84 Q70 94 78 84" stroke="#EC4899" stroke-width="3" stroke-linecap="round" fill="none"/>
                    <!-- Floating Heart Above -->
                    <path class="heart-beat" style="transform-origin: 70px 18px;" d="M70 28C70 28 58 20 58 13C58 9.5 60.5 7 64 7C66 7 68 8.2 70 10.5C72 8.2 74 7 76 7C79.5 7 82 9.5 82 13C82 20 70 28 70 28Z" fill="#EC4899"/>
                </svg>
            </div>

            <!-- Celebration Heading -->
            <h1 class="text-xl sm:text-2xl font-bold text-rose-500 mb-3 leading-relaxed">
                ယေးးး! ခွင့်လွှတ်ပေးလို့ <br>ကျေးဇူးအများကြီးတင်ပါတယ် 💖
            </h1>

            <!-- Sweet Message -->
            <p class="text-gray-600 text-sm sm:text-base leading-relaxed mb-6 px-1">
                စိတ်ဆိုးပြေသွားလို့ အရမ်းပျော်တာပဲ။ နောက်ဆို ဒီထက်ပိုပြီး ဂရုစိုက်ပါ့မယ်နော်။ မုန့်စားချင်တာရှိရင်လည်း ပြော၊ ဝယ်ကျွေးဖို့ အသင့်ပဲ! ✨
            </p>

            <!-- Interactive Treat Coupon Card -->
            <div id="coupon-box" class="coupon-card rounded-2xl p-4 sm:p-5 mb-4 cursor-pointer transition-all hover:scale-[1.02] active:scale-95">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-semibold uppercase tracking-wider text-pink-500 bg-pink-100 px-2.5 py-0.5 rounded-full">
                        အထူးလက်ဆောင်
                    </span>
                    <span class="text-xl">🧋🍰</span>
                </div>
                <h2 class="text-lg font-bold text-gray-800 mb-1">
                    မုန့်ဝယ်ကျွေးမယ့် လက်မှတ်
                </h2>
                <p id="coupon-desc" class="text-xs sm:text-sm text-gray-500 mb-3">
                    စားချင်တာ တစ်ခုခု တောင်းဆိုလို့ရမယ့် ကူပွန်လေး (နှိပ်ပြီး ရယူလိုက်ပါ!)
                </p>
                <div id="coupon-status" class="inline-block w-full py-2 rounded-xl bg-gradient-to-r from-pink-400 to-purple-400 text-white text-sm font-semibold shadow-sm">
                    လက်မှတ် ရယူမယ် 🎁
                </div>
            </div>

            <!-- Screenshot Reminder (Hidden until claimed) -->
            <div id="claimed-message" class="hidden mt-2 p-3 rounded-xl bg-rose-50 border border-rose-200 text-rose-600 text-sm font-medium animate-pulse">
                Screenshot ရိုက်ပြီး ပြန်ပို့လိုက်နော်! 📸✨
            </div>
        </section>

    </main>

    <script>
        // ================= BACKGROUND FLOATING PARTICLES =================
        const particlesContainer = document.getElementById('particles-container');
        const symbols = ['💖', '💕', '✨', '🌸', '💗', '🩷', '⭐'];

        function createParticle() {
            const el = document.createElement('div');
            el.className = 'bg-particle';
            el.innerText = symbols[Math.floor(Math.random() * symbols.length)];
            el.style.left = Math.random() * 100 + 'vw';
            el.style.fontSize = (Math.random() * 16 + 14) + 'px';
            el.style.animationDuration = (Math.random() * 5 + 6) + 's';
            particlesContainer.appendChild(el);

            setTimeout(() => {
                el.remove();
            }, 11000);
        }

        // Initial burst of particles & continuous generation
        for (let i = 0; i < 10; i++) {
            setTimeout(createParticle, i * 350);
        }
        setInterval(createParticle, 800);

        // ================= DODGING BUTTON MECHANIC =================
        const noBtn = document.getElementById('no-btn');
        const yesBtn = document.getElementById('yes-btn');
        const pleadingText = document.getElementById('pleading-text');

        const pleadingMessages = [
            "ဟဲ့ မနှိပ်နဲ့လေ! 😜",
            "တကယ်ကြီး စိတ်ဆိုးနေတုန်းလား? 🥺",
            "မုန့်ဝယ်ကျွေးမယ်လေနော်! 🧋",
            "တောင်းပန်ပါတယ်ဆို 😭",
            "ခွင့်လွှတ်ပေးပါတော့... 🙏",
            "နော်... နော်... နော်လို့! 💕",
            "စိတ်မဆိုးတော့ပါနဲ့နော် 🌸"
        ];

        let dodgeCount = 0;
        let yesScale = 1;

        function moveNoButton(e) {
            if (e) {
                e.preventDefault();
                e.stopPropagation();
            }

            // Show playful pleading message
            const msg = pleadingMessages[dodgeCount % pleadingMessages.length];
            pleadingText.innerText = msg;
            pleadingText.classList.remove('opacity-0');
            pleadingText.classList.add('opacity-100');

            // Grow the "Yes / Forgive" button slightly each time
            dodgeCount++;
            yesScale = Math.min(yesScale + 0.1, 1.55);
            yesBtn.style.transform = `scale(${yesScale})`;

            // Switch to fixed positioning on first move so it can jump freely across the screen
            if (noBtn.style.position !== 'fixed') {
                noBtn.style.position = 'fixed';
            }

            // Calculate safe viewport boundaries so button doesn't go off-screen
            const padding = 20;
            const btnWidth = noBtn.offsetWidth;
            const btnHeight = noBtn.offsetHeight;
            const maxX = window.innerWidth - btnWidth - padding;
            const maxY = window.innerHeight - btnHeight - padding;

            const randomX = Math.max(padding, Math.floor(Math.random() * maxX));
            const randomY = Math.max(padding, Math.floor(Math.random() * maxY));

            noBtn.style.left = `${randomX}px`;
            noBtn.style.top = `${randomY}px`;
        }

        // Desktop hover
        noBtn.addEventListener('mouseover', moveNoButton);
        // Mobile touch (fires before click)
        noBtn.addEventListener('touchstart', moveNoButton, { passive: false });
        // Fallback click just in case
        noBtn.addEventListener('click', moveNoButton);

        // ================= CELEBRATION SCREEN TRANSITION =================
        const initialScreen = document.getElementById('initial-screen');
        const celebrationScreen = document.getElementById('celebration-screen');

        function launchConfetti() {
            const duration = 3000;
            const end = Date.now() + duration;

            const frame = () => {
                confetti({
                    particleCount: 5,
                    angle: 60,
                    spread: 55,
                    origin: { x: 0 },
                    colors: ['#f472b6', '#fb7185', '#c084fc', '#fde047', '#ffffff']
                });
                confetti({
                    particleCount: 5,
                    angle: 120,
                    spread: 55,
                    origin: { x: 1 },
                    colors: ['#f472b6', '#fb7185', '#c084fc', '#fde047', '#ffffff']
                });

                if (Date.now() < end) {
                    requestAnimationFrame(frame);
                }
            };
            frame();
        }

        yesBtn.addEventListener('click', () => {
            // Hide dodging button immediately if it was floating around
            noBtn.style.display = 'none';

            // Transition screens
            initialScreen.classList.add('hidden-screen');
            setTimeout(() => {
                celebrationScreen.classList.remove('hidden-screen');
                launchConfetti();
            }, 250);
        });

        // ================= TREAT COUPON INTERACTION =================
        const couponBox = document.getElementById('coupon-box');
        const couponStatus = document.getElementById('coupon-status');
        const couponDesc = document.getElementById('coupon-desc');
        const claimedMessage = document.getElementById('claimed-message');
        let isClaimed = false;

        couponBox.addEventListener('click', () => {
            if (isClaimed) return;
            isClaimed = true;

            couponBox.classList.add('coupon-claimed');
            couponDesc.innerText = "ဒီလက်မှတ်လေးကို အသုံးပြုခွင့် ရရှိသွားပါပြီ! 🎉";
            couponStatus.innerText = "ရယူပြီးပါပြီ! ✅";
            couponStatus.className = "inline-block w-full py-2 rounded-xl bg-emerald-500 text-white text-sm font-semibold shadow-sm";
            claimedMessage.classList.remove('hidden');

            // Mini confetti burst on coupon claim
            confetti({
                particleCount: 60,
                spread: 70,
                origin: { y: 0.7 },
                colors: ['#f472b6', '#ec4899', '#a855f7', '#fbbf24']
            });
        });
    </script>
</body>
</html>
```
