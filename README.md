```html
<!DOCTYPE html>
<html lang="bn" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>মোঃ সিদ্দিক আলী (ব্যবসায়ী) | মেম্বার পদপ্রার্থী - ৪ নং ওয়ার্ড, ৬ নং চর শৌলমারী ইউনিয়ন</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Hind Siliguri -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Hind Siliguri"', 'sans-serif'],
                    },
                    colors: {
                        emeraldDeep: '#0a4f2c',
                        emeraldRich: '#0f6b3a',
                        royalGold: '#eab308',
                        goldLight: '#facc15',
                        crimsonDeep: '#7f1d1d',
                        crimsonRich: '#991b1b',
                    },
                    boxShadow: {
                        goldGlow: '0 0 25px rgba(234, 179, 8, 0.35)',
                        cardElevated: '0 10px 30px -5px rgba(10, 79, 44, 0.14)',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            font-family: 'Hind Siliguri', sans-serif;
            background-color: #f8fafc;
            color: #1e293b;
        }
        /* Hero Gradient with Festive Dot Pattern */
        .hero-bg {
            background: linear-gradient(135deg, rgba(6, 54, 30, 0.94) 0%, rgba(10, 79, 44, 0.88) 50%, rgba(15, 107, 58, 0.92) 100%);
            position: relative;
        }
        .hero-bg::before {
            content: '';
            position: absolute;
            inset: 0;
            background-image: radial-gradient(rgba(234, 179, 8, 0.16) 1px, transparent 1px);
            background-size: 26px 26px;
            pointer-events: none;
        }
        /* Subtle Full-Page Football Watermark */
        .watermark-layer {
            position: fixed;
            inset: 0;
            z-index: 0;
            pointer-events: none;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }
        .watermark-layer img {
            width: 72vw;
            max-width: 660px;
            height: auto;
            opacity: 0.045;
            transform: rotate(-12deg);
            user-select: none;
        }
        .gold-text-gradient {
            background: linear-gradient(to right, #fef08a, #eab308, #facc15);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-7px); }
        }
        .animate-float {
            animation: float 4s ease-in-out infinite;
        }
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(14px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-fade-in {
            animation: fadeInUp 0.4s ease-out forwards;
        }
        /* Print Styles for Voter Slip */
        @media print {
            body * {
                visibility: hidden;
            }
            #printable-slip, #printable-slip * {
                visibility: visible;
            }
            #printable-slip {
                position: fixed;
                left: 50%;
                top: 20px;
                transform: translateX(-50%);
                width: 95%;
                max-width: 680px;
                box-shadow: none !important;
                border: 3px solid #0a4f2c !important;
                background: #ffffff !important;
                color: #000000 !important;
            }
            .print\:hidden, .no-print {
                display: none !important;
            }
        }
    </style>
</head>
<body class="antialiased selection:bg-royalGold selection:text-emeraldDeep relative">

    <!-- Full-Page Subtle Watermark Background -->
    <div class="watermark-layer print:hidden" aria-hidden="true">
        <img src="football.png" alt="" onerror="this.style.display='none'">
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-5 right-5 z-50 hidden transform transition-all duration-300 translate-y-4 opacity-0 bg-emeraldDeep text-white px-5 py-3.5 rounded-2xl shadow-2xl border-l-4 border-royalGold flex items-center gap-3 max-w-sm print:hidden">
        <i class="fa-solid fa-circle-check text-goldLight text-xl"></i>
        <div>
            <h4 class="font-bold text-sm" id="toast-title">সফল হয়েছে!</h4>
            <p class="text-xs text-emerald-100" id="toast-msg">আপনার তথ্য সফলভাবে জমা হয়েছে।</p>
        </div>
    </div>

    <!-- 1. Sticky Navigation Bar -->
    <header class="sticky top-0 z-40 bg-emeraldDeep/95 backdrop-blur-md border-b border-royalGold/35 shadow-lg print:hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <!-- Brand with football.png -->
                <a href="#home" class="flex items-center gap-3 group">
                    <div class="w-12 h-12 rounded-full bg-white p-1 shadow-md ring-2 ring-royalGold overflow-hidden flex items-center justify-center shrink-0">
                        <img src="football.png" alt="ফুটবল মার্কা" class="w-full h-full object-contain rounded-full" onerror="this.onerror=null; this.src='https://placehold.co/100x100/ffffff/0a4f2c?text=⚽';">
                    </div>
                    <div>
                        <div class="font-bold text-lg sm:text-xl text-white leading-tight group-hover:text-goldLight transition-colors">মোঃ সিদ্দিক আলী</div>
                        <div class="text-xs text-goldLight font-medium">মেম্বার পদপ্রার্থী • ৪ নং ওয়ার্ড</div>
                    </div>
                </a>

                <!-- Desktop Navigation -->
                <nav class="hidden lg:flex items-center gap-7 font-medium text-emerald-50">
                    <a href="#home" class="hover:text-goldLight transition-colors">হোম</a>
                    <a href="#about" class="hover:text-goldLight transition-colors">পরিচিতি</a>
                    <a href="#manifesto" class="hover:text-goldLight transition-colors">ইশতেহার</a>
                    <a href="#voter-slip" class="hover:text-goldLight transition-colors">ভোটার স্লিপ</a>
                    <a href="#volunteer" class="hover:text-goldLight transition-colors">যুক্ত হোন</a>
                    <a href="#contact" class="hover:text-goldLight transition-colors">যোগাযোগ</a>
                </nav>

                <!-- Call Button & Mobile Menu Toggle -->
                <div class="flex items-center gap-3">
                    <a href="tel:01930994257" class="hidden sm:inline-flex items-center gap-2 bg-crimsonRich hover:bg-crimsonDeep text-white font-bold px-5 py-2.5 rounded-full shadow-lg border border-royalGold/60 transition-all text-sm">
                        <i class="fa-solid fa-phone-volume animate-pulse"></i>
                        ০১৯৩০৯৯৪২৫৭
                    </a>
                    <button id="mobile-menu-btn" class="lg:hidden p-2 rounded-lg text-goldLight hover:bg-emeraldRich/50 transition-colors" aria-label="মেনু খুলুন">
                        <i class="fa-solid fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Dropdown Menu -->
        <div id="mobile-menu" class="hidden lg:hidden bg-emeraldDeep border-t border-royalGold/20 px-4 pt-3 pb-5 shadow-xl">
            <div class="flex flex-col space-y-2 font-medium text-white">
                <a href="#home" class="mobile-link py-2.5 px-4 rounded-xl hover:bg-emeraldRich/60 hover:text-goldLight">হোম</a>
                <a href="#about" class="mobile-link py-2.5 px-4 rounded-xl hover:bg-emeraldRich/60 hover:text-goldLight">পরিচিতি ও লক্ষ্য</a>
                <a href="#manifesto" class="mobile-link py-2.5 px-4 rounded-xl hover:bg-emeraldRich/60 hover:text-goldLight">নির্বাচনী ইশতেহার</a>
                <a href="#voter-slip" class="mobile-link py-2.5 px-4 rounded-xl hover:bg-emeraldRich/60 hover:text-goldLight">ভোটার স্লিপ অনুসন্ধান</a>
                <a href="#volunteer" class="mobile-link py-2.5 px-4 rounded-xl hover:bg-emeraldRich/60 hover:text-goldLight">যুক্ত হোন</a>
                <a href="#contact" class="mobile-link py-2.5 px-4 rounded-xl hover:bg-emeraldRich/60 hover:text-goldLight">যোগাযোগ</a>
                <a href="tel:01930994257" class="mt-2 flex items-center justify-center gap-2 bg-crimsonRich text-white font-bold py-3 rounded-xl border border-royalGold/60 shadow">
                    <i class="fa-solid fa-phone"></i> কল করুন: ০১৯৩০৯৯৪২৫৭
                </a>
            </div>
        </div>
    </header>

    <!-- 2. Hero Section -->
    <section id="home" class="hero-bg text-white overflow-hidden print:hidden">
        <!-- Decorative Hero Background Football Watermark -->
        <img src="football.png" alt="" aria-hidden="true" class="pointer-events-none select-none absolute -right-24 -bottom-24 w-96 h-96 object-contain opacity-10 rotate-12" onerror="this.style.display='none'">

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 lg:py-20 relative z-10">
            <!-- Top Greeting -->
            <div class="text-center mb-8">
                <span class="inline-block bg-black/25 backdrop-blur-sm border border-royalGold/50 text-goldLight font-semibold px-6 py-1.5 rounded-full text-base sm:text-lg tracking-wide shadow">
                    বিসমিল্লাহির রাহমানির রাহিম
                </span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
                <!-- Left Column -->
                <div class="lg:col-span-7 text-center lg:text-left space-y-6">
                    <div class="inline-flex items-center gap-2 bg-crimsonDeep/90 border border-royalGold/60 px-4 py-1.5 rounded-full text-xs sm:text-sm font-semibold text-amber-200 shadow-md">
                        <i class="fa-solid fa-bullhorn"></i>
                        ৬ নং চর শৌলমারী ইউনিয়ন পরিষদ নির্বাচন
                    </div>

                    <div>
                        <p class="text-goldLight font-semibold text-lg sm:text-xl mb-1">
                            ৪ নং ওয়ার্ডের মেম্বার পদপ্রার্থী
                        </p>
                        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold gold-text-gradient drop-shadow-md leading-tight">
                            মোঃ সিদ্দিক আলী (ব্যবসায়ী)
                        </h1>
                    </div>

                    <div class="bg-crimsonDeep/85 border-l-4 border-royalGold rounded-r-2xl p-4 sm:p-5 shadow-lg max-w-2xl mx-auto lg:mx-0">
                        <p class="text-lg sm:text-xl font-bold text-white leading-snug">
                            “সততা, উন্নয়ন ও সেবার অঙ্গীকারে, ফুটবল মার্কায় ভোট দিন।”
                        </p>
                        <p class="text-xs sm:text-sm text-amber-200 mt-1">
                            আপনার মূল্যবান ভোট দিয়ে জয়যুক্ত করুন
                        </p>
                    </div>

                    <!-- Live Countdown Timer -->
                    <div class="pt-2">
                        <div class="flex items-center justify-center lg:justify-start gap-2 text-goldLight text-sm font-semibold mb-3">
                            <i class="fa-regular fa-calendar-check"></i>
                            <span>ভোটের তারিখ: ৪ই ফেব্রুয়ারি ২০২৭ (সকাল ৮:০০ টা) — বাকি আর:</span>
                        </div>
                        <div id="countdown" class="grid grid-cols-4 gap-3 max-w-md mx-auto lg:mx-0">
                            <div class="bg-black/30 backdrop-blur-md border border-royalGold/40 rounded-2xl p-3 text-center shadow-lg">
                                <div id="cd-days" class="text-2xl sm:text-3xl font-bold text-goldLight">০</div>
                                <div class="text-xs text-emerald-100 font-medium">দিন</div>
                            </div>
                            <div class="bg-black/30 backdrop-blur-md border border-royalGold/40 rounded-2xl p-3 text-center shadow-lg">
                                <div id="cd-hours" class="text-2xl sm:text-3xl font-bold text-goldLight">০</div>
                                <div class="text-xs text-emerald-100 font-medium">ঘণ্টা</div>
                            </div>
                            <div class="bg-black/30 backdrop-blur-md border border-royalGold/40 rounded-2xl p-3 text-center shadow-lg">
                                <div id="cd-minutes" class="text-2xl sm:text-3xl font-bold text-goldLight">০</div>
                                <div class="text-xs text-emerald-100 font-medium">মিনিট</div>
                            </div>
                            <div class="bg-black/30 backdrop-blur-md border border-royalGold/40 rounded-2xl p-3 text-center shadow-lg">
                                <div id="cd-seconds" class="text-2xl sm:text-3xl font-bold text-goldLight">০</div>
                                <div class="text-xs text-emerald-100 font-medium">সেকেন্ড</div>
                            </div>
                        </div>
                    </div>

                    <!-- CTA Buttons -->
                    <div class="flex flex-col sm:flex-row gap-3.5 justify-center lg:justify-start pt-3">
                        <a href="#voter-slip" class="inline-flex items-center justify-center gap-2 bg-royalGold hover:bg-amber-400 text-emeraldDeep font-bold px-7 py-3.5 rounded-xl shadow-goldGlow transition-all text-base">
                            <i class="fa-solid fa-magnifying-glass"></i>
                            ভোটার স্লিপ খুঁজুন
                        </a>
                        <a href="tel:01930994257" class="inline-flex items-center justify-center gap-2 bg-crimsonRich hover:bg-crimsonDeep text-white font-bold px-6 py-3.5 rounded-xl border border-royalGold/60 shadow-lg transition-all text-base">
                            <i class="fa-solid fa-phone"></i>
                            কল করুন
                        </a>
                        <a href="https://wa.me/8801930994257" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 bg-emerald-600 hover:bg-emerald-500 text-white font-bold px-6 py-3.5 rounded-xl border border-emerald-400/50 shadow-lg transition-all text-base">
                            <i class="fa-brands fa-whatsapp text-xl"></i>
                            হোয়াটসঅ্যাপ
                        </a>
                    </div>
                </div>

                <!-- Right Column: Candidate Portrait & Football Symbol -->
                <div class="lg:col-span-5 flex justify-center">
                    <div class="relative w-full max-w-sm">
                        <div class="absolute -inset-3 bg-gradient-to-tr from-royalGold via-crimsonRich to-emeraldRich rounded-3xl opacity-35 blur-xl"></div>
                        <div class="relative bg-gradient-to-b from-emeraldDeep to-slate-900 rounded-3xl p-6 border-2 border-royalGold shadow-2xl text-center">
                            
                            <!-- Candidate Portrait Frame (candidate.jpg) -->
                            <div class="w-48 h-48 mx-auto rounded-full p-1.5 bg-gradient-to-tr from-royalGold via-amber-200 to-royalGold shadow-xl mb-5 ring-4 ring-royalGold/30 overflow-hidden">
                                <img src="candidate.jpg" alt="মোঃ সিদ্দিক আলী (ব্যবসায়ী)" class="w-full h-full object-cover object-top rounded-full bg-emeraldDeep" onerror="this.onerror=null; this.src='https://placehold.co/300x300/0a4f2c/facc15?text=মোঃ+সিদ্দিক+আলী';">
                            </div>

                            <!-- Football Symbol Box (football.png) -->
                            <div class="w-full bg-white/95 rounded-2xl p-5 shadow-inner border border-royalGold/40">
                                <div class="w-28 h-28 mx-auto animate-float drop-shadow-xl flex items-center justify-center">
                                    <img src="football.png" alt="ফুটবল মার্কা" class="w-full h-full object-contain" onerror="this.onerror=null; this.src='https://placehold.co/200x200/ffffff/0a4f2c?text=ফুটবল';">
                                </div>
                                <div class="mt-3">
                                    <span class="inline-block bg-crimsonDeep text-white text-xs font-bold px-3 py-1 rounded-full mb-1">নির্বাচনী প্রতীক</span>
                                    <h2 class="text-3xl font-bold text-emeraldDeep">ফুটবল মার্কা</h2>
                                </div>
                            </div>

                            <div class="mt-4 flex items-center justify-center gap-2 text-goldLight text-sm font-semibold">
                                <i class="fa-solid fa-phone-volume"></i>
                                <span>যোগাযোগ: ০১৯৩০৯৯৪২৫৭</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 3. About & Vision Section -->
    <section id="about" class="py-16 lg:py-24 bg-white relative z-10 print:hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-12">
                <span class="inline-block bg-emerald-50 text-emeraldDeep border border-emerald-200 font-bold text-xs px-4 py-1 rounded-full mb-3">
                    পরিচিতি ও লক্ষ্য
                </span>
                <h2 class="text-3xl sm:text-4xl font-bold text-emeraldDeep">জনগণের সেবক হিসেবে আমার অঙ্গীকার</h2>
                <div class="w-24 h-1 bg-royalGold mx-auto mt-4 rounded-full"></div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
                <!-- Left: Candidate Photo Card + Quote -->
                <div class="lg:col-span-6 space-y-5">
                    <div class="bg-white p-5 rounded-3xl shadow-cardElevated border-2 border-royalGold/50 flex flex-col sm:flex-row items-center gap-5">
                        <div class="w-32 h-32 shrink-0 rounded-2xl p-1 bg-gradient-to-tr from-royalGold via-amber-200 to-royalGold shadow-md overflow-hidden">
                            <img src="candidate.jpg" alt="মোঃ সিদ্দিক আলী" class="w-full h-full object-cover object-top rounded-xl bg-emeraldDeep" onerror="this.onerror=null; this.src='https://placehold.co/200x200/0a4f2c/facc15?text=মোঃ+সিদ্দিক+আলী';">
                        </div>
                        <div class="text-center sm:text-left">
                            <h3 class="text-xl font-bold text-emeraldDeep">মোঃ সিদ্দিক আলী (ব্যবসায়ী)</h3>
                            <p class="text-sm font-semibold text-crimsonRich mt-0.5">মেম্বার পদপ্রার্থী • ৪ নং ওয়ার্ড</p>
                            <p class="text-xs text-gray-500 mt-1">৬ নং চর শৌলমারী ইউনিয়ন পরিষদ নির্বাচন</p>
                            <div class="mt-2 inline-flex items-center gap-1.5 bg-emerald-50 text-emeraldDeep text-xs font-bold px-3 py-1 rounded-full border border-emerald-200">
                                <i class="fa-solid fa-futbol text-crimsonRich"></i> মার্কা: ফুটবল
                            </div>
                        </div>
                    </div>

                    <div class="bg-gradient-to-br from-emeraldDeep to-emeraldRich text-white p-7 rounded-3xl shadow-cardElevated border-b-4 border-royalGold relative overflow-hidden">
                        <i class="fa-solid fa-quote-left text-royalGold/30 text-5xl absolute top-4 right-5"></i>
                        <p class="text-xl sm:text-2xl font-semibold leading-relaxed relative z-10">
                            “আপনাদের দোয়া ও সমর্থনই আমার পথচলার মূল শক্তি।”
                        </p>
                        <div class="mt-4 text-sm text-goldLight font-medium">— মোঃ সিদ্দিক আলী (ব্যবসায়ী)</div>
                    </div>
                </div>

                <!-- Right: Bio -->
                <div class="lg:col-span-6 space-y-5">
                    <h3 class="text-2xl font-bold text-gray-900">
                        মোঃ সিদ্দিক আলী — একজন নিবেদিতপ্রাণ ব্যবসায়ী ও সমাজসেবক
                    </h3>
                    <p class="text-gray-600 text-base sm:text-lg leading-relaxed">
                        ৬ নং চর শৌলমারী ইউনিয়নের ৪ নং ওয়ার্ডের সকল মানুষের পরিচিত ও বিশ্বস্ত মুখ <strong>মোঃ সিদ্দিক আলী (ব্যবসায়ী)</strong>। দীর্ঘদিন ধরে তিনি এলাকার মানুষের সুখ-দুঃখে পাশে থেকে নিঃস্বার্থভাবে সামাজিক ও মানবিক কাজ করে যাচ্ছেন।
                    </p>
                    <p class="text-gray-600 text-base sm:text-lg leading-relaxed">
                        আসন্ন <strong>৪ই ফেব্রুয়ারি ২০২৭</strong> তারিখের ইউনিয়ন পরিষদ নির্বাচনে ৪ নং ওয়ার্ডকে একটি আধুনিক, নিরাপদ, দুর্নীতিমুক্ত এবং উন্নত আদর্শ ওয়ার্ড হিসেবে গড়ে তুলতে তিনি <strong>ফুটবল মার্কা</strong> নিয়ে আপনাদের দোয়া ও মূল্যবান ভোট প্রত্যাশী।
                    </p>

                    <div class="grid grid-cols-3 gap-4 pt-3">
                        <div class="bg-slate-50 border border-emerald-100 p-4 rounded-2xl text-center">
                            <i class="fa-solid fa-handshake-angle text-2xl text-emeraldRich mb-2"></i>
                            <div class="font-bold text-sm text-emeraldDeep">সদা পাশে</div>
                        </div>
                        <div class="bg-slate-50 border border-emerald-100 p-4 rounded-2xl text-center">
                            <i class="fa-solid fa-scale-balanced text-2xl text-royalGold mb-2"></i>
                            <div class="font-bold text-sm text-emeraldDeep">ন্যায় ও সততা</div>
                        </div>
                        <div class="bg-slate-50 border border-emerald-100 p-4 rounded-2xl text-center">
                            <i class="fa-solid fa-seedling text-2xl text-crimsonRich mb-2"></i>
                            <div class="font-bold text-sm text-emeraldDeep">টেকসই উন্নয়ন</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 4. Election Manifesto -->
    <section id="manifesto" class="py-16 lg:py-24 bg-slate-50/90 border-y border-emerald-100 relative z-10 print:hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-14">
                <span class="inline-block bg-crimsonDeep text-white font-bold text-xs px-4 py-1 rounded-full mb-3">
                    নির্বাচনী ইশতেহার ২০২৭
                </span>
                <h2 class="text-3xl sm:text-4xl font-bold text-emeraldDeep">৪ নং ওয়ার্ডের উন্নয়নে ৬টি অঙ্গীকার</h2>
                <p class="text-gray-600 mt-3">ফুটবল মার্কায় আপনার একটি ভোট আমাদের এলাকার সার্বিক উন্নয়নের পথ প্রশস্ত করবে।</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <div class="bg-white p-7 rounded-2xl shadow-cardElevated border-t-4 border-emeraldRich hover:-translate-y-1 transition-transform">
                    <div class="w-14 h-14 rounded-2xl bg-emerald-50 text-emeraldRich flex items-center justify-center text-2xl mb-5"><i class="fa-solid fa-road"></i></div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">রাস্তাঘাট উন্নয়ন</h3>
                    <p class="text-gray-600 text-sm leading-relaxed">৪ নং ওয়ার্ডের সকল কাঁচা ও ক্ষতিগ্রস্ত রাস্তা অগ্রাধিকার ভিত্তিতে সংস্কার, কালভার্ট নির্মাণ ও নিরাপদ সড়ক বাতির ব্যবস্থা করা।</p>
                </div>
                <div class="bg-white p-7 rounded-2xl shadow-cardElevated border-t-4 border-royalGold hover:-translate-y-1 transition-transform">
                    <div class="w-14 h-14 rounded-2xl bg-amber-50 text-amber-600 flex items-center justify-center text-2xl mb-5"><i class="fa-solid fa-book-open-reader"></i></div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">শিক্ষা ও স্বাস্থ্য</h3>
                    <p class="text-gray-600 text-sm leading-relaxed">মেধাবী ও দরিদ্র শিক্ষার্থীদের সহায়তা, শিক্ষা প্রতিষ্ঠানের উন্নয়ন এবং সাধারণ মানুষের জন্য সহজলভ্য প্রাথমিক স্বাস্থ্যসেবা নিশ্চিত করা।</p>
                </div>
                <div class="bg-white p-7 rounded-2xl shadow-cardElevated border-t-4 border-crimsonRich hover:-translate-y-1 transition-transform">
                    <div class="w-14 h-14 rounded-2xl bg-rose-50 text-crimsonRich flex items-center justify-center text-2xl mb-5"><i class="fa-solid fa-shield-halved"></i></div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">মাদক ও দুর্নীতিমুক্ত সমাজ</h3>
                    <p class="text-gray-600 text-sm leading-relaxed">মাদক, জুয়া ও সকল প্রকার অসামাজিক কার্যকলাপের বিরুদ্ধে জিরো টলারেন্স এবং ঘুষ-হয়রানিমুক্ত স্বচ্ছ ইউনিয়ন পরিষদ সেবা।</p>
                </div>
                <div class="bg-white p-7 rounded-2xl shadow-cardElevated border-t-4 border-emeraldRich hover:-translate-y-1 transition-transform">
                    <div class="w-14 h-14 rounded-2xl bg-emerald-50 text-emeraldRich flex items-center justify-center text-2xl mb-5"><i class="fa-solid fa-futbol"></i></div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">তরুণদের ক্রীড়া ও কর্মসংস্থান</h3>
                    <p class="text-gray-600 text-sm leading-relaxed">যুব সমাজকে সুস্থ রাখতে খেলাধুলার মাঠ সংরক্ষণ, ক্রীড়া সামগ্রী বিতরণ এবং কারিগরি প্রশিক্ষণ ও কর্মসংস্থানে সহায়তা প্রদান।</p>
                </div>
                <div class="bg-white p-7 rounded-2xl shadow-cardElevated border-t-4 border-royalGold hover:-translate-y-1 transition-transform">
                    <div class="w-14 h-14 rounded-2xl bg-amber-50 text-amber-600 flex items-center justify-center text-2xl mb-5"><i class="fa-solid fa-hands-holding-child"></i></div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">প্রবীণ ও অসহায়দের সহায়তা</h3>
                    <p class="text-gray-600 text-sm leading-relaxed">বয়স্ক ভাতা, বিধবা ভাতা, প্রতিবন্ধী ভাতা ও সরকারি ত্রাণসামগ্রী কোনো স্বজনপ্রীতি ছাড়াই প্রকৃত অসহায়দের ঘরে পৌঁছে দেওয়া।</p>
                </div>
                <div class="bg-white p-7 rounded-2xl shadow-cardElevated border-t-4 border-crimsonRich hover:-translate-y-1 transition-transform">
                    <div class="w-14 h-14 rounded-2xl bg-rose-50 text-crimsonRich flex items-center justify-center text-2xl mb-5"><i class="fa-solid fa-droplet"></i></div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">সুপেয় পানি ও স্যানিটেশন</h3>
                    <p class="text-gray-600 text-sm leading-relaxed">প্রতিটি পাড়া-মহল্লায় নিরাপদ ও আর্সেনিকমুক্ত টিউবওয়েল স্থাপন এবং শতভাগ স্বাস্থ্যসম্মত স্যানিটেশন ব্যবস্থা গড়ে তোলা।</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 5. Interactive Voter Slip Finder -->
    <section id="voter-slip" class="py-16 lg:py-24 bg-white relative z-10">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-10 print:hidden">
                <span class="inline-block bg-emerald-50 text-emeraldDeep border border-emerald-200 font-bold text-xs px-4 py-1 rounded-full mb-3">
                    <i class="fa-solid fa-id-card mr-1"></i> ডিজিটাল সেবা
                </span>
                <h2 class="text-3xl sm:text-4xl font-bold text-emeraldDeep">ভোটার স্লিপ অনুসন্ধান</h2>
                <p class="text-gray-600 mt-2">আপনার নাম, পিতার নাম অথবা ভোটার নম্বর লিখে ডিজিটাল ভোটার স্লিপ খুঁজুন ও প্রিন্ট করুন।</p>
            </div>

            <!-- Search Box -->
            <div class="bg-emerald-50/70 border border-emerald-200 rounded-2xl p-5 sm:p-8 shadow-sm print:hidden">
                <div class="flex flex-col sm:flex-row gap-3">
                    <div class="relative flex-1">
                        <i class="fa-solid fa-magnifying-glass absolute left-4 top-1/2 -translate-y-1/2 text-emeraldRich"></i>
                        <input id="voter-search-input" type="text" placeholder="নাম, পিতার নাম বা ভোটার নং লিখুন (যেমন: রফিকুল, শাহীন, ফাতেমা)..." 
                               class="w-full pl-11 pr-4 py-3.5 rounded-xl border border-emerald-300 focus:ring-2 focus:ring-emeraldRich focus:border-emeraldRich outline-none bg-white text-gray-800 shadow-sm">
                    </div>
                    <button id="voter-search-btn" class="bg-emeraldDeep hover:bg-emeraldRich text-white font-bold px-8 py-3.5 rounded-xl shadow-md transition-all flex items-center justify-center gap-2 whitespace-nowrap">
                        <i class="fa-solid fa-search"></i> খুঁজুন
                    </button>
                </div>

                <!-- Sample Demo Quick Buttons -->
                <div class="mt-4 flex flex-wrap items-center gap-2 text-xs sm:text-sm text-gray-700">
                    <span class="font-semibold">নমুনা ভোটার দেখুন:</span>
                    <button onclick="quickSearch('মোঃ রফিকুল ইসলাম')" class="px-3 py-1 bg-white border border-emerald-200 rounded-full hover:bg-emeraldDeep hover:text-white transition-colors">মোঃ রফিকুল ইসলাম</button>
                    <button onclick="quickSearch('মোঃ শাহীন মিয়া')" class="px-3 py-1 bg-white border border-emerald-200 rounded-full hover:bg-emeraldDeep hover:text-white transition-colors">মোঃ শাহীন মিয়া</button>
                    <button onclick="quickSearch('মোসাঃ ফাতেমা খাতুন')" class="px-3 py-1 bg-white border border-emerald-200 rounded-full hover:bg-emeraldDeep hover:text-white transition-colors">মোসাঃ ফাতেমা খাতুন</button>
                </div>
            </div>

            <!-- Result Area -->
            <div id="voter-result-area" class="mt-8"></div>
        </div>
    </section>

    <!-- 6. Volunteer / Supporter Form -->
    <section id="volunteer" class="py-16 lg:py-24 bg-emeraldDeep text-white relative z-10 print:hidden">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-10">
                <span class="inline-block bg-crimsonDeep text-goldLight font-bold text-xs px-4 py-1 rounded-full mb-3 border border-royalGold/40">
                    আমাদের সাথে থাকুন
                </span>
                <h2 class="text-3xl sm:text-4xl font-bold gold-text-gradient">সমর্থক ও স্বেচ্ছাসেবক হিসেবে যুক্ত হোন</h2>
                <p class="text-emerald-100 mt-3 max-w-xl mx-auto">
                    ৪ নং ওয়ার্ডের উন্নয়নে মোঃ সিদ্দিক আলী ভাইয়ের হাতকে শক্তিশালী করতে নিচের ফর্মটি পূরণ করে আমাদের প্রচারণায় যুক্ত হোন।
                </p>
            </div>

            <form id="volunteer-form" class="bg-white text-gray-800 rounded-3xl p-6 sm:p-10 shadow-2xl border-t-4 border-royalGold">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                        <label class="block text-sm font-bold text-emeraldDeep mb-1.5">আপনার নাম *</label>
                        <input type="text" required placeholder="যেমন: মোঃ জহিরুল ইসলাম" class="w-full px-4 py-3 rounded-xl border border-gray-300 focus:ring-2 focus:ring-emeraldRich focus:border-emeraldRich outline-none">
                    </div>
                    <div>
                        <label class="block text-sm font-bold text-emeraldDeep mb-1.5">মোবাইল নম্বর *</label>
                        <input type="tel" required placeholder="01XXXXXXXXX" class="w-full px-4 py-3 rounded-xl border border-gray-300 focus:ring-2 focus:ring-emeraldRich focus:border-emeraldRich outline-none">
                    </div>
                    <div class="sm:col-span-2">
                        <label class="block text-sm font-bold text-emeraldDeep mb-1.5">গ্রাম / পাড়া *</label>
                        <input type="text" required placeholder="যেমন: চর শৌলমারী, ৪ নং ওয়ার্ড" class="w-full px-4 py-3 rounded-xl border border-gray-300 focus:ring-2 focus:ring-emeraldRich focus:border-emeraldRich outline-none">
                    </div>
                </div>
                <div class="mt-6">
                    <button type="submit" class="w-full bg-crimsonRich hover:bg-crimsonDeep text-white font-bold py-3.5 rounded-xl shadow-lg border border-royalGold/50 transition-all flex items-center justify-center gap-2 text-lg">
                        <i class="fa-solid fa-paper-plane"></i> যুক্ত হওয়ার আবেদন পাঠান
                    </button>
                </div>
            </form>
        </div>
    </section>

    <!-- 7. Contact & Footer -->
    <footer id="contact" class="bg-slate-950 text-gray-300 pt-16 pb-10 border-t-4 border-royalGold relative z-10 print:hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-10 pb-12 border-b border-gray-800">
                <div>
                    <div class="flex items-center gap-3 mb-4">
                        <div class="w-11 h-11 rounded-full bg-white p-1 overflow-hidden flex items-center justify-center shrink-0">
                            <img src="football.png" alt="মার্কা" class="w-full h-full object-contain rounded-full" onerror="this.onerror=null; this.src='https://placehold.co/100x100/ffffff/0a4f2c?text=⚽';">
                        </div>
                        <div>
                            <h3 class="text-xl font-bold text-white">মোঃ সিদ্দিক আলী (ব্যবসায়ী)</h3>
                            <p class="text-xs text-goldLight font-medium">মেম্বার পদপ্রার্থী • ৪ নং ওয়ার্ড</p>
                        </div>
                    </div>
                    <p class="text-sm text-gray-400 leading-relaxed">
                        ৬ নং চর শৌলমারী ইউনিয়ন পরিষদ নির্বাচন। <br>
                        “সততা, উন্নয়ন ও সেবার অঙ্গীকারে, ফুটবল মার্কায় ভোট দিন।”
                    </p>
                </div>

                <div>
                    <h4 class="text-white font-bold text-lg mb-4 border-l-4 border-royalGold pl-3">সরাসরি যোগাযোগ</h4>
                    <div class="space-y-3">
                        <a href="tel:01930994257" class="flex items-center gap-3 text-xl font-bold text-goldLight hover:text-amber-300 transition-colors">
                            <span class="w-10 h-10 rounded-full bg-crimsonRich text-white flex items-center justify-center text-base">
                                <i class="fa-solid fa-phone"></i>
                            </span>
                            ০১৯৩০৯৯৪২৫৭
                        </a>
                        <a href="https://wa.me/8801930994257" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 bg-emerald-700 hover:bg-emerald-600 text-white text-sm font-semibold px-4 py-2 rounded-lg transition-colors">
                            <i class="fa-brands fa-whatsapp text-lg"></i> হোয়াটসঅ্যাপে মেসেজ দিন
                        </a>
                    </div>
                </div>

                <div>
                    <h4 class="text-white font-bold text-lg mb-4 border-l-4 border-crimsonRich pl-3">ভোটের তারিখ মনে রাখুন</h4>
                    <div class="bg-emeraldDeep/60 border border-royalGold/40 rounded-2xl p-5 text-center">
                        <div class="text-2xl font-bold text-goldLight">৪ই ফেব্রুয়ারি ২০২৭</div>
                        <div class="text-sm text-emerald-100 mt-1">সকাল ৮:০০ টা থেকে বিকাল ৪:০০ টা</div>
                        <div class="mt-3 inline-block bg-crimsonDeep text-white text-xs font-bold px-4 py-1.5 rounded-full">
                            মার্কা: ফুটবল ⚽
                        </div>
                    </div>
                </div>
            </div>
            <div class="pt-8 text-center text-xs text-gray-500">
                <p>প্রচারে: ৪ নং ওয়ার্ডের সর্বস্তরের জনগণ • &copy; ২০২৭ মোঃ সিদ্দিক আলী নির্বাচনী প্রচারণা সেল</p>
            </div>
        </div>
    </footer>

    <!-- JavaScript Logic -->
    <script>
        // Toast Notification Helper
        function showToast(title, msg) {
            const t = document.getElementById('toast');
            document.getElementById('toast-title').innerText = title;
            document.getElementById('toast-msg').innerText = msg;
            t.classList.remove('hidden');
            setTimeout(() => t.classList.remove('translate-y-4', 'opacity-0'), 10);
            setTimeout(() => {
                t.classList.add('translate-y-4', 'opacity-0');
                setTimeout(() => t.classList.add('hidden'), 300);
            }, 3500);
        }

        // Convert English digits to Bengali digits
        function toBanglaDigits(str) {
            const digits = ['০', '১', '২', '৩', '৪', '৫', '৬', '৭', '৮', '৯'];
            return String(str).replace(/\d/g, d => digits[d]);
        }

        // Mobile Menu Toggle
        const mobileBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        mobileBtn.addEventListener('click', () => mobileMenu.classList.toggle('hidden'));
        document.querySelectorAll('.mobile-link').forEach(link => {
            link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
        });

        // Live Countdown Timer to 4 February 2027 08:00 AM (+06:00)
        const targetDate = new Date('2027-02-04T08:00:00+06:00').getTime();
        function updateCountdown() {
            const now = new Date().getTime();
            const diff = targetDate - now;

            if (diff <= 0) {
                document.getElementById('countdown').innerHTML = 
                    '<div class="col-span-4 bg-crimsonRich border border-royalGold text-white py-3 px-4 rounded-xl font-bold text-center">আজ নির্বাচনের দিন! ফুটবল মার্কায় আপনার ভোট দিন।</div>';
                return;
            }

            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((diff % (1000 * 60)) / 1000);

            document.getElementById('cd-days').innerText = toBanglaDigits(days);
            document.getElementById('cd-hours').innerText = toBanglaDigits(String(hours).padStart(2, '0'));
            document.getElementById('cd-minutes').innerText = toBanglaDigits(String(minutes).padStart(2, '0'));
            document.getElementById('cd-seconds').innerText = toBanglaDigits(String(seconds).padStart(2, '0'));
        }
        updateCountdown();
        setInterval(updateCountdown, 1000);

        // Demo Voter List Data (Replace with full list anytime)
        const sampleVoters = [
            {
                serial: '১০১',
                ward: '৪',
                name: 'মোঃ রফিকুল ইসলাম',
                father: 'মৃত আঃ রহমান',
                mother: 'রহিমা বেগম',
                voterNo: '৪৯০৫১৮০০১০১',
                dob: '১২/০৩/১৯৮৫',
                address: 'চর শৌলমারী, ৪ নং ওয়ার্ড'
            },
            {
                serial: '১৪২',
                ward: '৪',
                name: 'মোঃ শাহীন মিয়া',
                father: 'মোঃ আজিজুল হক',
                mother: 'সালমা খাতুন',
                voterNo: '৪৯০৫১৮০০১৪২',
                dob: '০৫/০৮/১৯৯২',
                address: 'চর শৌলমারী, ৪ নং ওয়ার্ড'
            },
            {
                serial: '২০৫',
                ward: '৪',
                name: 'মোসাঃ ফাতেমা খাতুন',
                father: 'মোঃ নূর ইসলাম',
                mother: 'জাহানারা বেগম',
                voterNo: '৪৯০৫১৮০০২০৫',
                dob: '২০/১১/১৯৯৫',
                address: 'চর শৌলমারী, ৪ নং ওয়ার্ড'
            }
        ];

        const searchInput = document.getElementById('voter-search-input');
        const searchBtn = document.getElementById('voter-search-btn');
        const resultArea = document.getElementById('voter-result-area');

        function renderSlip(v) {
            return `
                <div class="animate-fade-in">
                    <div id="printable-slip" class="max-w-2xl mx-auto bg-white border-2 border-emeraldDeep rounded-xl overflow-hidden shadow-xl">
                        <div class="bg-emeraldDeep text-white px-5 py-3 flex flex-wrap justify-between items-center gap-2 border-b-4 border-royalGold">
                            <span class="font-bold text-lg">ভোটার স্লিপ</span>
                            <span class="text-xs sm:text-sm text-goldLight font-medium">৬ নং চর শৌলমারী ইউনিয়ন পরিষদ নির্বাচন</span>
                        </div>
                        <div class="p-5 grid grid-cols-1 sm:grid-cols-12 gap-5 items-center">
                            <div class="sm:col-span-8 space-y-3">
                                <div class="grid grid-cols-2 gap-3">
                                    <div class="border border-emeraldDeep rounded-lg text-center overflow-hidden">
                                        <div class="bg-emeraldDeep text-white text-xs py-0.5 font-semibold">ক্রমিক নং</div>
                                        <div class="py-1 font-bold text-xl text-emeraldDeep">${v.serial}</div>
                                    </div>
                                    <div class="border border-emeraldDeep rounded-lg text-center overflow-hidden">
                                        <div class="bg-emeraldDeep text-white text-xs py-0.5 font-semibold">ওয়ার্ড নং</div>
                                        <div class="py-1 font-bold text-xl text-emeraldDeep">${v.ward}</div>
                                    </div>
                                </div>
                                <table class="w-full text-sm text-gray-900">
                                    <tbody>
                                        <tr><td class="font-bold w-24 py-0.5">নাম</td><td class="py-0.5">: <span class="font-bold text-base">${v.name}</span></td></tr>
                                        <tr><td class="font-semibold py-0.5">পিতা/স্বামী</td><td class="py-0.5">: ${v.father}</td></tr>
                                        <tr><td class="font-semibold py-0.5">মাতা</td><td class="py-0.5">: ${v.mother}</td></tr>
                                        <tr><td class="font-semibold py-0.5">ভোটার নং</td><td class="py-0.5 font-semibold">: ${v.voterNo}</td></tr>
                                        <tr><td class="font-semibold py-0.5">জন্ম তারিখ</td><td class="py-0.5">: ${v.dob}</td></tr>
                                        <tr><td class="font-semibold py-0.5">ঠিকানা</td><td class="py-0.5">: ${v.address}</td></tr>
                                    </tbody>
                                </table>
                            </div>
                            <div class="sm:col-span-4 border-2 border-royalGold rounded-xl overflow-hidden text-center bg-emerald-50/50 p-3">
                                <div class="flex items-center justify-center gap-2 mb-2">
                                    <div class="w-16 h-16 rounded-full p-0.5 bg-royalGold shadow-md overflow-hidden shrink-0">
                                        <img src="candidate.jpg" alt="মোঃ সিদ্দিক আলী" class="w-full h-full object-cover object-top rounded-full bg-emeraldDeep" onerror="this.onerror=null; this.src='https://placehold.co/150x150/0a4f2c/facc15?text=প্রার্থী';">
                                    </div>
                                    <div class="w-14 h-14 shrink-0 flex items-center justify-center">
                                        <img src="football.png" alt="ফুটবল মার্কা" class="w-full h-full object-contain" onerror="this.onerror=null; this.src='https://placehold.co/100x100/ffffff/0a4f2c?text=⚽';">
                                    </div>
                                </div>
                                <div class="bg-crimsonDeep text-white rounded-lg py-1.5 px-2">
                                    <div class="font-bold text-sm leading-tight">মোঃ সিদ্দিক আলী</div>
                                    <div class="text-[11px] text-goldLight">মার্কা: ফুটবল</div>
                                </div>
                                <div class="text-[11px] font-bold text-emeraldDeep mt-2">
                                    <i class="fa-solid fa-phone mr-1"></i>০১৯৩০৯৯৪২৫৭
                                </div>
                            </div>
                        </div>
                        <div class="bg-emerald-50 border-t-2 border-emeraldDeep px-5 py-2.5 flex flex-wrap justify-between items-center gap-2 text-xs font-bold text-emeraldDeep">
                            <span>সততা, উন্নয়ন ও সেবার অঙ্গীকারে, ফুটবল মার্কায় ভোট দিন।</span>
                            <span class="text-crimsonRich">নির্বাচনের তারিখ: ৪ই ফেব্রুয়ারি ২০২৭</span>
                        </div>
                    </div>
                    <div class="text-center mt-5 print:hidden">
                        <button onclick="window.print()" class="inline-flex items-center gap-2 bg-emeraldDeep hover:bg-emeraldRich text-white font-bold px-6 py-2.5 rounded-xl shadow-md transition-all">
                            <i class="fa-solid fa-print"></i> প্রিন্ট করুন
                        </button>
                    </div>
                </div>
            `;
        }

        function doSearch() {
            const q = searchInput.value.trim().toLowerCase();
            if (!q) {
                resultArea.innerHTML = `<div class="text-center bg-amber-50 border border-amber-200 text-amber-800 rounded-xl p-4 text-sm font-medium">অনুগ্রহ করে নাম, পিতার নাম বা ভোটার নম্বর লিখুন।</div>`;
                return;
            }
            const found = sampleVoters.find(v =>
                v.name.toLowerCase().includes(q) ||
                v.father.toLowerCase().includes(q) ||
                v.voterNo.includes(q) ||
                v.serial.includes(q)
            );
            if (found) {
                resultArea.innerHTML = renderSlip(found);
            } else {
                resultArea.innerHTML = `
                    <div class="text-center bg-rose-50 border border-rose-200 text-crimsonRich rounded-xl p-6 max-w-xl mx-auto">
                        <i class="fa-solid fa-circle-exclamation text-2xl mb-2"></i>
                        <p class="font-bold">দুঃখিত, এই তথ্যে কোনো ভোটার পাওয়া যায়নি।</p>
                        <p class="text-xs mt-1">উপরের নমুনা ভোটার বাটনগুলোতে ক্লিক করে ডেমো দেখতে পারেন।</p>
                    </div>
                `;
            }
        }

        function quickSearch(name) {
            searchInput.value = name;
            doSearch();
        }

        searchBtn.addEventListener('click', doSearch);
        searchInput.addEventListener('keypress', e => {
            if (e.key === 'Enter') doSearch();
        });

        // Volunteer Form Submission
        document.getElementById('volunteer-form').addEventListener('submit', function(e) {
            e.preventDefault();
            showToast('ধন্যবাদ!', 'স্বেচ্ছাসেবক হিসেবে আপনার আবেদন সফলভাবে জমা হয়েছে।');
            this.reset();
        });

        // Load one sample voter slip initially
        window.addEventListener('DOMContentLoaded', () => {
            resultArea.innerHTML = renderSlip(sampleVoters[0]);
        });
    </script>
</body>
</html>
```