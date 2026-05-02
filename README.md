# dunyo_tour
<!DOCTYPE html>
<html lang="uz">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dunyo Tour — Premium Sayohat Agentligi | Dunyo bo'ylab Luxury Turlar</title>
    <meta name="description"
        content="Dunyo Tour — dunyo bo'ylab unutilmas premium sayohatlar. Luxury turlar, vizalar, mehmonxonalar va aviachiptalar. O'zbekistonning eng ishonchli turizm agentligi.">
    <meta name="keywords"
        content="turizm, sayohat, dunyo tour, luxury travel, premium turlar, aviachiptalar, viza xizmati, mehmonxona, O'zbekiston turizm">
    <meta name="author" content="Dunyo Tour">
    <meta property="og:title" content="Dunyo Tour — Premium Sayohat Agentligi">
    <meta property="og:description" content="Dunyo bo'ylab unutilmas luxury sayohatlar. Biz bilan dunyoni kashf eting.">
    <meta property="og:type" content="website">
    <link rel="icon" type="image/png" href="logo.png">
    <link
        href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&family=Inter:wght@300;400;500;600&display=swap"
        rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        midnight: { 900: '#0a0a14', 800: '#0f0f1e', 700: '#161628', 600: '#1e1e34' },
                        gold: { 300: '#f5d98e', 400: '#e8c45a', 500: '#d4a634', 600: '#b8922e' },
                    },
                    fontFamily: { display: ['Playfair Display', 'serif'], body: ['Inter', 'sans-serif'] },
                }
            }
        }
    </script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box
        }

        body {
            background: #0a0a14;
            color: #e2e2e2;
            font-family: 'Inter', sans-serif;
            overflow-x: hidden
        }

        ::selection {
            background: #d4a63480;
            color: #fff
        }

        ::-webkit-scrollbar {
            width: 6px
        }

        ::-webkit-scrollbar-track {
            background: #0a0a14
        }

        ::-webkit-scrollbar-thumb {
            background: #d4a63480;
            border-radius: 3px
        }

        @keyframes float {

            0%,
            100% {
                transform: translateY(0)
            }

            50% {
                transform: translateY(-12px)
            }
        }

        @keyframes shimmer {
            0% {
                background-position: -200% center
            }

            100% {
                background-position: 200% center
            }
        }

        @keyframes fadeUp {
            from {
                opacity: 0;
                transform: translateY(30px)
            }

            to {
                opacity: 1;
                transform: translateY(0)
            }
        }

        @keyframes pulse-gold {

            0%,
            100% {
                box-shadow: 0 0 20px #d4a63440
            }

            50% {
                box-shadow: 0 0 40px #d4a63460
            }
        }

        @keyframes spin-slow {
            from {
                transform: rotate(0deg)
            }

            to {
                transform: rotate(360deg)
            }
        }

        @keyframes fadeIn {
            from {
                opacity: 0
            }

            to {
                opacity: 1
            }
        }

        .animate-float {
            animation: float 5s ease-in-out infinite
        }

        .animate-shimmer {
            background: linear-gradient(90deg, #d4a634 0%, #f5d98e 50%, #d4a634 100%);
            background-size: 200% auto;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: shimmer 4s linear infinite
        }

        .animate-fadeUp {
            animation: fadeUp .8s ease-out forwards
        }

        .animate-pulse-gold {
            animation: pulse-gold 3s ease-in-out infinite
        }

        .animate-spin-slow {
            animation: spin-slow 20s linear infinite
        }

        .delay-1 {
            animation-delay: .2s;
            opacity: 0
        }

        .delay-2 {
            animation-delay: .4s;
            opacity: 0
        }

        .delay-3 {
            animation-delay: .6s;
            opacity: 0
        }

        .delay-4 {
            animation-delay: .8s;
            opacity: 0
        }

        .gold-border {
            border: 1px solid #d4a63430
        }

        .gold-glow {
            box-shadow: 0 0 30px #d4a63415, 0 0 60px #d4a63408
        }

        .glass {
            background: rgba(15, 15, 30, .6);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px)
        }

        .btn-premium {
            position: relative;
            overflow: hidden;
            transition: all .4s cubic-bezier(.25, .8, .25, 1)
        }

        .btn-premium::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, .1), transparent);
            transition: left .6s
        }

        .btn-premium:hover::before {
            left: 100%
        }

        .btn-premium:hover {
            transform: scale(1.05);
            box-shadow: 0 8px 30px #d4a63440
        }

        .btn-premium:active {
            transform: scale(.97)
        }

        .hero-bg {
            position: relative;
            min-height: 100vh;
            background: radial-gradient(ellipse at 50% 0%, #1e1e3480 0%, #0a0a14 70%)
        }

        .hero-bg::before {
            content: '';
            position: absolute;
            inset: 0;
            background: url('hero-bg.png') center/cover no-repeat;
            opacity: .15;
            z-index: 0
        }

        .hero-bg::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            height: 200px;
            background: linear-gradient(to top, #0a0a14, transparent);
            z-index: 1
        }

        .ornament {
            position: absolute;
            border: 1px solid #d4a63415;
            border-radius: 50%;
            pointer-events: none
        }

        .divider {
            height: 1px;
            background: linear-gradient(90deg, transparent, #d4a63440, transparent)
        }

        .contact-card {
            transition: all .3s ease
        }

        .contact-card:hover {
            transform: translateY(-4px);
            border-color: #d4a63460
        }

        @media(max-width:640px) {
            .hero-title {
                font-size: 2rem !important;
                line-height: 1.2 !important
            }

            .hero-sub {
                font-size: .95rem !important
            }
        }
    </style>
</head>

<body>

    <!-- Floating Ornaments -->
    <div class="ornament w-72 h-72 -top-20 -right-20 animate-spin-slow opacity-30"></div>
    <div class="ornament w-96 h-96 top-1/3 -left-48 animate-spin-slow opacity-20"
        style="animation-direction:reverse;animation-duration:30s"></div>

    <!-- HEADER -->
    <header class="fixed top-0 left-0 right-0 z-50 glass gold-border border-t-0 border-x-0">
        <div class="max-w-5xl mx-auto px-4 py-3 flex items-center justify-between">
            <div class="flex items-center gap-3">
                <div class="w-11 h-11 rounded-full overflow-hidden gold-border animate-pulse-gold p-0.5">
                    <img src="logo.png" alt="Dunyo Tour logotipi" class="w-full h-full rounded-full object-cover">
                </div>
                <span class="font-display text-xl font-semibold tracking-wide animate-shimmer">Dunyo Tour</span>
            </div>
            <a href="https://t.me/dunyo_tour" target="_blank" rel="noopener"
                class="text-xs sm:text-sm text-gold-400 border border-gold-500/30 px-3 py-1.5 rounded-full hover:bg-gold-500/10 transition-all duration-300 hover:scale-105">
                Bog'lanish
            </a>
        </div>
    </header>

    <!-- HERO SECTION -->
    <main class="hero-bg flex items-center justify-center relative" id="hero">
        <div class="relative z-10 text-center px-6 max-w-2xl mx-auto pt-24 pb-20">

            <!-- Decorative Ring -->
            <div class="mx-auto mb-8 w-28 h-28 sm:w-32 sm:h-32 relative animate-float">
                <div class="absolute inset-0 rounded-full border border-gold-500/30 animate-spin-slow"></div>
                <div class="absolute inset-2 rounded-full border border-gold-500/20"
                    style="animation:spin-slow 15s linear infinite reverse"></div>
                <div class="absolute inset-4 rounded-full overflow-hidden gold-border p-0.5">
                    <img src="logo.png" alt="Dunyo Tour" class="w-full h-full rounded-full object-cover">
                </div>
            </div>

            <!-- Title -->
            <h1
                class="hero-title font-display text-3xl sm:text-4xl md:text-5xl font-bold leading-tight mb-5 animate-fadeUp">
                <span class="animate-shimmer">Dunyo bo'ylab</span><br>
                <span class="text-white/90">unutilmas sayohatlar</span>
            </h1>

            <!-- Subtitle -->
            <p
                class="hero-sub text-sm sm:text-base md:text-lg text-white/50 max-w-md mx-auto mb-10 animate-fadeUp delay-1 leading-relaxed">
                Premium xizmat, hashamatli mehmonxonalar va individual yondashuv — barchasi sizning orzuingizdagi
                sayohat uchun.
            </p>

            <!-- CTA Buttons -->
            <div class="flex flex-col sm:flex-row gap-4 justify-center items-center animate-fadeUp delay-2">

                <!-- Telegram -->
                <a href="https://t.me/dunyo_tour" target="_blank" rel="noopener" id="btn-telegram"
                    class="btn-premium flex items-center gap-3 bg-gradient-to-r from-[#2AABEE] to-[#1e96d1] text-white px-7 py-3.5 rounded-full font-medium text-sm sm:text-base shadow-lg shadow-[#2AABEE]/20">
                    <svg class="w-5 h-5 flex-shrink-0" viewBox="0 0 24 24" fill="currentColor">
                        <path
                            d="M11.944 0A12 12 0 1 0 24 12.056A12.014 12.014 0 0 0 11.944 0ZM16.906 7.224c.1-.002.321.039.465.178a.66.66 0 0 1 .193.443c0 .073-.005.145-.015.216-.185 1.94-.987 6.653-1.394 8.827-.172.92-.512 1.227-.84 1.258-.714.065-1.256-.472-1.948-.926-1.082-.71-1.694-1.152-2.745-1.844-1.214-.8-.427-1.24.265-1.958.181-.19 3.327-3.048 3.389-3.308.008-.032.015-.152-.057-.215s-.174-.042-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.479.329-.913.49-1.302.48-.428-.009-1.252-.242-1.865-.441-.751-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.015 3.332-1.386 4.025-1.627 4.476-1.635Z" />
                    </svg>
                    Telegram
                </a>

                <!-- Instagram -->
                <a href="https://www.instagram.com/dunyo_tour?igsh=eTA4Ymp6aXoyaG02" target="_blank" rel="noopener"
                    id="btn-instagram"
                    class="btn-premium flex items-center gap-3 bg-gradient-to-r from-[#f09433] via-[#dc2743] to-[#bc1888] text-white px-7 py-3.5 rounded-full font-medium text-sm sm:text-base shadow-lg shadow-[#dc2743]/20">
                    <svg class="w-5 h-5 flex-shrink-0" viewBox="0 0 24 24" fill="currentColor">
                        <path
                            d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069ZM12 0C8.741 0 8.333.014 7.053.072 2.695.272.273 2.69.073 7.052.014 8.333 0 8.741 0 12c0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98C8.333 23.986 8.741 24 12 24c3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98C15.668.014 15.259 0 12 0Zm0 5.838a6.162 6.162 0 1 0 0 12.324 6.162 6.162 0 0 0 0-12.324ZM12 16a4 4 0 1 1 0-8 4 4 0 0 1 0 8Zm6.406-11.845a1.44 1.44 0 1 0 0 2.881 1.44 1.44 0 0 0 0-2.881Z" />
                    </svg>
                    Instagram
                </a>
            </div>

            <!-- Trust Badge -->
            <div class="mt-12 animate-fadeUp delay-3">
                <div class="inline-flex items-center gap-2 glass gold-border rounded-full px-5 py-2">
                    <div class="flex -space-x-1.5">
                        <span class="w-2 h-2 rounded-full bg-gold-400"></span>
                        <span class="w-2 h-2 rounded-full bg-gold-500"></span>
                        <span class="w-2 h-2 rounded-full bg-gold-600"></span>
                    </div>
                    <span class="text-xs text-white/40">Premium Sayohat Xizmati</span>
                </div>
            </div>
        </div>
    </main>

    <!-- SERVICES -->
    <section class="relative py-16 sm:py-20 px-4">
        <div class="max-w-4xl mx-auto">
            <div class="divider mb-14"></div>
            <h2 class="font-display text-2xl sm:text-3xl text-center font-semibold mb-12">
                <span class="animate-shimmer">Xizmatlarimiz</span>
            </h2>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 sm:gap-6">
                <!-- Service Cards -->
                <div
                    class="glass gold-border rounded-2xl p-5 text-center hover:border-gold-500/40 transition-all duration-300 hover:-translate-y-1 group">
                    <div class="text-3xl mb-3 group-hover:scale-110 transition-transform duration-300">✈️</div>
                    <h3 class="text-sm font-medium text-gold-300">Aviachiptalar</h3>
                </div>
                <div
                    class="glass gold-border rounded-2xl p-5 text-center hover:border-gold-500/40 transition-all duration-300 hover:-translate-y-1 group">
                    <div class="text-3xl mb-3 group-hover:scale-110 transition-transform duration-300">🏨</div>
                    <h3 class="text-sm font-medium text-gold-300">Mehmonxonalar</h3>
                </div>
                <div
                    class="glass gold-border rounded-2xl p-5 text-center hover:border-gold-500/40 transition-all duration-300 hover:-translate-y-1 group">
                    <div class="text-3xl mb-3 group-hover:scale-110 transition-transform duration-300">📋</div>
                    <h3 class="text-sm font-medium text-gold-300">Viza xizmati</h3>
                </div>
                <div
                    class="glass gold-border rounded-2xl p-5 text-center hover:border-gold-500/40 transition-all duration-300 hover:-translate-y-1 group">
                    <div class="text-3xl mb-3 group-hover:scale-110 transition-transform duration-300">🌍</div>
                    <h3 class="text-sm font-medium text-gold-300">Turpaketlar</h3>
                </div>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer class="relative py-12 px-4">
        <div class="divider mb-12"></div>
        <div class="max-w-4xl mx-auto">
            <div class="grid sm:grid-cols-2 gap-8 mb-10">

                <!-- Contact Info -->
                <div class="space-y-4">
                    <h3 class="font-display text-lg font-semibold text-gold-400 mb-4">Aloqa</h3>
                    <a href="tel:+998998747741"
                        class="contact-card glass gold-border rounded-xl p-4 flex items-center gap-3 group">
                        <span class="text-xl">📞</span>
                        <div>
                            <p class="text-xs text-white/40">Telefon raqam</p>
                            <p class="text-sm text-white/80 group-hover:text-gold-300 transition-colors">+998 99 874 77
                                41</p>
                        </div>
                    </a>
                    <a href="tel:+998999274141"
                        class="contact-card glass gold-border rounded-xl p-4 flex items-center gap-3 group">
                        <span class="text-xl">📞</span>
                        <div>
                            <p class="text-xs text-white/40">Telefon raqam</p>
                            <p class="text-sm text-white/80 group-hover:text-gold-300 transition-colors">+998 99 927 41
                                41</p>
                        </div>
                    </a>
                    <a href="https://www.google.com/maps?q=41.325234,69.212102" target="_blank" rel="noopener"
                        class="contact-card glass gold-border rounded-xl p-4 flex items-center gap-3 group">
                        <span class="text-xl">📍</span>
                        <div>
                            <p class="text-xs text-white/40">Manzil</p>
                            <p class="text-sm text-white/80 group-hover:text-gold-300 transition-colors">Обводная улица Нурафшан, 1</p>
                        </div>
                    </a>
                </div>

                <!-- Social -->
                <div>
                    <h3 class="font-display text-lg font-semibold text-gold-400 mb-4">Ijtimoiy tarmoqlar</h3>
                    <div class="space-y-3">
                        <a href="https://t.me/dunyo_tour" target="_blank" rel="noopener"
                            class="contact-card glass gold-border rounded-xl p-4 flex items-center gap-3 group">
                            <span class="text-xl">💬</span>
                            <div>
                                <p class="text-xs text-white/40">Telegram</p>
                                <p class="text-sm text-white/80 group-hover:text-gold-300 transition-colors">@dunyo_tour
                                </p>
                            </div>
                        </a>
                        <a href="https://www.instagram.com/dunyo_tour?igsh=eTA4Ymp6aXoyaG02" target="_blank"
                            rel="noopener"
                            class="contact-card glass gold-border rounded-xl p-4 flex items-center gap-3 group">
                            <span class="text-xl">📸</span>
                            <div>
                                <p class="text-xs text-white/40">Instagram</p>
                                <p class="text-sm text-white/80 group-hover:text-gold-300 transition-colors">@dunyo_tour
                                </p>
                            </div>
                        </a>
                    </div>
                </div>
            </div>

            <div class="divider mb-6"></div>
            <div class="text-center">
                <p class="text-xs text-white/30">&copy; 2026 Dunyo Tour. Barcha huquqlar himoyalangan.</p>
            </div>
        </div>
    </footer>

</body>

</html>
