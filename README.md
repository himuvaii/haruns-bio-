# haruns-bio-
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Md Harun or Roshid Hammad | Cadet, Debater & Scholar</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        navy: {
                            850: '#10192d',
                            900: '#0a101f',
                            950: '#060a14',
                        },
                        emerald: {
                            450: '#10b981',
                        },
                        gold: {
                            400: '#fbbf24',
                            500: '#f59e0b',
                            600: '#d97706',
                        }
                    },
                    animation: {
                        'float': 'float 6s ease-in-out infinite',
                        'pulse-slow': 'pulse 4s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0px)' },
                            '50%': { transform: 'translateY(-10px)' },
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom subtle scrollbar & reveal transitions */
        .reveal {
            opacity: 0;
            transform: translateY(24px);
            transition: all 0.7s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }
        .glass-card {
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-navy-950 dark:text-slate-100 transition-colors duration-300 antialiased selection:bg-emerald-500 selection:text-white overflow-x-hidden">

    <!-- Decorative Ambient Background Blobs -->
    <div class="fixed inset-0 -z-10 overflow-hidden pointer-events-none">
        <div class="absolute -top-40 -right-32 w-96 h-96 rounded-full bg-emerald-500/10 dark:bg-emerald-500/15 blur-3xl"></div>
        <div class="absolute top-1/3 -left-32 w-80 h-80 rounded-full bg-amber-500/10 dark:bg-amber-500/10 blur-3xl"></div>
        <div class="absolute bottom-10 right-1/4 w-96 h-96 rounded-full bg-sky-500/10 dark:bg-emerald-700/10 blur-3xl"></div>
    </div>

    <!-- Navigation Bar -->
    <header class="sticky top-0 z-50 bg-white/80 dark:bg-navy-950/80 glass-card border-b border-slate-200/80 dark:border-slate-800/80 transition-colors duration-300">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 sm:h-20">
                <!-- Brand Logo -->
                <a href="#home" class="flex items-center gap-2.5 group">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-emerald-600 to-teal-800 flex items-center justify-center text-white font-display font-bold text-lg shadow-md shadow-emerald-600/20 group-hover:scale-105 transition-transform">
                        H
                    </div>
                    <div class="flex flex-col">
                        <span class="font-display font-bold text-base sm:text-lg tracking-tight text-slate-900 dark:text-white leading-none">
                            Hammad<span class="text-emerald-600 dark:text-emerald-400">.</span>
                        </span>
                        <span class="text-[11px] font-medium text-slate-500 dark:text-slate-400 tracking-wider uppercase mt-0.5">
                            Cadet &bull; Scholar
                        </span>
                    </div>
                </a>

                <!-- Desktop Navigation Links -->
                <nav class="hidden md:flex items-center gap-1 lg:gap-2">
                    <a href="#about" class="px-3.5 py-2 rounded-lg text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-emerald-600 dark:hover:text-emerald-400 hover:bg-slate-100/70 dark:hover:bg-slate-800/50 transition">About</a>
                    <a href="#education" class="px-3.5 py-2 rounded-lg text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-emerald-600 dark:hover:text-emerald-400 hover:bg-slate-100/70 dark:hover:bg-slate-800/50 transition">Education</a>
                    <a href="#leadership" class="px-3.5 py-2 rounded-lg text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-emerald-600 dark:hover:text-emerald-400 hover:bg-slate-100/70 dark:hover:bg-slate-800/50 transition">Leadership</a>
                    <a href="#hobbies" class="px-3.5 py-2 rounded-lg text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-emerald-600 dark:hover:text-emerald-400 hover:bg-slate-100/70 dark:hover:bg-slate-800/50 transition">Passions</a>
                    <a href="#contact" class="px-3.5 py-2 rounded-lg text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-emerald-600 dark:hover:text-emerald-400 hover:bg-slate-100/70 dark:hover:bg-slate-800/50 transition">Contact</a>
                </nav>

                <!-- Right Controls: Theme Toggle & Mobile Menu Button -->
                <div class="flex items-center gap-2 sm:gap-3">
                    <button id="theme-toggle" aria-label="Toggle Dark Mode" class="p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800/80 text-slate-700 dark:text-amber-400 hover:bg-slate-200 dark:hover:bg-slate-700 transition focus:outline-none focus:ring-2 focus:ring-emerald-500">
                        <i data-lucide="sun" class="w-5 h-5 hidden dark:block"></i>
                        <i data-lucide="moon" class="w-5 h-5 block dark:hidden"></i>
                    </button>

                    <a href="#contact" class="hidden sm:inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold shadow-sm shadow-emerald-600/20 transition">
                        <span>Connect</span>
                        <i data-lucide="arrow-up-right" class="w-4 h-4"></i>
                    </a>

                    <button id="mobile-menu-btn" aria-label="Open Menu" class="md:hidden p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200 hover:bg-slate-200 dark:hover:bg-slate-700 transition">
                        <i data-lucide="menu" id="menu-icon-open" class="w-5 h-5"></i>
                        <i data-lucide="x" id="menu-icon-close" class="w-5 h-5 hidden"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Dropdown Navigation -->
        <div id="mobile-menu" class="hidden md:hidden border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-navy-900 px-4 pt-3 pb-5 space-y-1.5">
            <a href="#about" class="mobile-link block px-4 py-3 rounded-xl text-base font-medium text-slate-700 dark:text-slate-200 hover:bg-emerald-50 dark:hover:bg-slate-800 hover:text-emerald-600">About Me</a>
            <a href="#education" class="mobile-link block px-4 py-3 rounded-xl text-base font-medium text-slate-700 dark:text-slate-200 hover:bg-emerald-50 dark:hover:bg-slate-800 hover:text-emerald-600">Education & Milestones</a>
            <a href="#leadership" class="mobile-link block px-4 py-3 rounded-xl text-base font-medium text-slate-700 dark:text-slate-200 hover:bg-emerald-50 dark:hover:bg-slate-800 hover:text-emerald-600">Activities & Leadership</a>
            <a href="#hobbies" class="mobile-link block px-4 py-3 rounded-xl text-base font-medium text-slate-700 dark:text-slate-200 hover:bg-emerald-50 dark:hover:bg-slate-800 hover:text-emerald-600">Passions & Hobbies</a>
            <a href="#contact" class="mobile-link block px-4 py-3 rounded-xl text-base font-semibold text-white bg-emerald-600 hover:bg-emerald-700 text-center mt-2">Get in Touch</a>
        </div>
    </header>

    <main>
        <!-- HERO SECTION -->
        <section id="home" class="relative pt-10 pb-16 sm:pt-16 sm:pb-24 lg:pt-20 lg:pb-28">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
                    
                    <!-- Left Content Column -->
                    <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                        <!-- Status Pill -->
                        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-emerald-500/10 dark:bg-emerald-500/15 border border-emerald-500/20 text-emerald-700 dark:text-emerald-300 text-xs sm:text-sm font-medium">
                            <span class="w-2 h-2 rounded-full bg-emerald-500 animate-ping"></span>
                            <span>Class 11 &bull; Rajshahi Cantonment Public School & College</span>
                        </div>

                        <!-- Main Headline -->
                        <h1 class="font-display font-extrabold text-3xl sm:text-5xl lg:text-[3.4rem] tracking-tight text-slate-900 dark:text-white leading-[1.15]">
                            Hi, I'm <br class="hidden sm:inline">
                            <span class="bg-gradient-to-r from-emerald-600 via-teal-600 to-amber-500 dark:from-emerald-400 dark:via-teal-300 dark:to-amber-400 bg-clip-text text-transparent">
                                Md Harun or Roshid Hammad
                            </span>
                        </h1>

                        <!-- Bio Lead -->
                        <p class="text-base sm:text-lg text-slate-600 dark:text-slate-300 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                            An 18-year-old student, disciplined <strong class="text-slate-900 dark:text-white font-semibold">BNCC Cadet</strong>, articulate <strong class="text-slate-900 dark:text-white font-semibold">Debater</strong>, and active humanitarian volunteer with the <strong class="text-slate-900 dark:text-white font-semibold">Bangladesh Red Crescent Society</strong> & <strong class="text-slate-900 dark:text-white font-semibold">BSCF</strong>. Driven by curiosity, service, and the open road.
                        </p>

                        <!-- Quick Badges -->
                        <div class="flex flex-wrap items-center justify-center lg:justify-start gap-2.5 pt-1">
                            <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-white dark:bg-navy-850 border border-slate-200 dark:border-slate-800 text-xs sm:text-sm font-medium shadow-sm">
                                <i data-lucide="award" class="w-4 h-4 text-amber-500"></i>
                                SSC '26 GPA 5.00
                            </span>
                            <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-white dark:bg-navy-850 border border-slate-200 dark:border-slate-800 text-xs sm:text-sm font-medium shadow-sm">
                                <i data-lucide="shield" class="w-4 h-4 text-emerald-500"></i>
                                BNCC Cadet
                            </span>
                            <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-white dark:bg-navy-850 border border-slate-200 dark:border-slate-800 text-xs sm:text-sm font-medium shadow-sm">
                                <i data-lucide="mic" class="w-4 h-4 text-sky-500"></i>
                                Debater
                            </span>
                            <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-white dark:bg-navy-850 border border-slate-200 dark:border-slate-800 text-xs sm:text-sm font-medium shadow-sm">
                                <i data-lucide="heart-pulse" class="w-4 h-4 text-rose-500"></i>
                                Red Crescent
                            </span>
                        </div>

                        <!-- CTA Buttons -->
                        <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-3.5 pt-3">
                            <a href="#leadership" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold text-sm sm:text-base shadow-lg shadow-emerald-600/25 transition-all hover:-translate-y-0.5">
                                <span>Explore My Journey</span>
                                <i data-lucide="compass" class="w-4 h-4"></i>
                            </a>
                            <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white dark:bg-navy-850 hover:bg-slate-50 dark:hover:bg-slate-800 text-slate-800 dark:text-slate-100 border border-slate-200 dark:border-slate-700 font-semibold text-sm sm:text-base transition-all hover:-translate-y-0.5">
                                <i data-lucide="send" class="w-4 h-4 text-emerald-600 dark:text-emerald-400"></i>
                                <span>Say Hello</span>
                            </a>
                        </div>
                    </div>

                    <!-- Right Profile Photo Column -->
                    <div class="lg:col-span-5 flex justify-center">
                        <div class="relative w-72 sm:w-80 md:w-[340px] animate-float">
                            <!-- Gold & Emerald Offset Decorative Frame -->
                            <div class="absolute -inset-3 rounded-3xl bg-gradient-to-tr from-emerald-600 via-teal-500 to-amber-400 opacity-30 dark:opacity-40 blur-lg"></div>
                            <div class="absolute inset-0 translate-x-3 translate-y-3 rounded-3xl border-2 border-amber-500/40 dark:border-amber-400/30"></div>
                            
                            <!-- Main Portrait Card -->
                            <div class="relative rounded-3xl overflow-hidden bg-slate-200 dark:bg-navy-850 border-2 border-white dark:border-slate-700/80 shadow-2xl aspect-[3/4]">
                                <img 
                                    src="image_a1bd7e.png" 
                                    alt="Md Harun or Roshid Hammad" 
                                    class="w-full h-full object-cover object-top hover:scale-105 transition-transform duration-700"
                                    onerror="this.onerror=null; this.src='https://placehold.co/600x800/0f172a/10b981?text=Md+Harun+or+Roshid+Hammad';"
                                >
                                <!-- Bottom Gradient Overlay Tag -->
                                <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-navy-950/90 via-navy-950/50 to-transparent p-5 pt-12 text-white">
                                    <div class="flex items-center justify-between">
                                        <div>
                                            <p class="font-display font-bold text-base leading-tight">Md Harun or Roshid Hammad</p>
                                            <p class="text-xs text-emerald-300 mt-0.5 flex items-center gap-1">
                                                <i data-lucide="map-pin" class="w-3.5 h-3.5"></i> Rajshahi, Bangladesh &bull; Age 18
                                            </p>
                                        </div>
                                        <span class="px-2.5 py-1 rounded-lg bg-amber-500/20 border border-amber-400/40 text-amber-300 text-xs font-bold">
                                            HSC '28
                                        </span>
                                    </div>
                                </div>
                            </div>

                            <!-- Floating Achievement Badge -->
                            <div class="hidden sm:flex items-center gap-2.5 absolute -left-8 top-8 px-4 py-2.5 rounded-2xl bg-white/95 dark:bg-navy-900/95 glass-card border border-slate-200 dark:border-slate-700 shadow-xl">
                                <div class="w-9 h-9 rounded-xl bg-amber-500/15 text-amber-600 dark:text-amber-400 flex items-center justify-center">
                                    <i data-lucide="star" class="w-5 h-5 fill-current"></i>
                                </div>
                                <div>
                                    <p class="text-[11px] uppercase tracking-wider text-slate-500 dark:text-slate-400 font-semibold">SSC 2026</p>
                                    <p class="text-sm font-bold text-slate-900 dark:text-white">GPA 5.00</p>
                                </div>
                            </div>

                            <!-- Floating Role Badge -->
                            <div class="hidden sm:flex items-center gap-2.5 absolute -right-6 bottom-20 px-4 py-2.5 rounded-2xl bg-white/95 dark:bg-navy-900/95 glass-card border border-slate-200 dark:border-slate-700 shadow-xl">
                                <div class="w-9 h-9 rounded-xl bg-emerald-500/15 text-emerald-600 dark:text-emerald-400 flex items-center justify-center">
                                    <i data-lucide="shield-check" class="w-5 h-5"></i>
                                </div>
                                <div>
                                    <p class="text-[11px] uppercase tracking-wider text-slate-500 dark:text-slate-400 font-semibold">Discipline</p>
                                    <p class="text-sm font-bold text-slate-900 dark:text-white">BNCC Cadet</p>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- ABOUT ME SECTION -->
        <section id="about" class="py-16 sm:py-24 border-t border-slate-200/70 dark:border-slate-800/70 bg-white/60 dark:bg-navy-900/40">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 reveal">
                <div class="max-w-3xl mx-auto text-center mb-12">
                    <span class="text-xs font-bold uppercase tracking-widest text-emerald-600 dark:text-emerald-400">Who I Am</span>
                    <h2 class="font-display font-bold text-2xl sm:text-4xl text-slate-900 dark:text-white mt-2">
                        Discipline, Discourse & Service
                    </h2>
                    <p class="text-slate-600 dark:text-slate-300 mt-4 text-base sm:text-lg leading-relaxed">
                        At 18 years old, I believe true education extends far beyond textbooks. Currently studying in Class 11 at <span class="font-semibold text-slate-900 dark:text-white">Rajshahi Cantonment Public School & College (RCPSC)</span>, I balance strong academic focus with cadet training, competitive debating, and youth humanitarian work.
                    </p>
                </div>

                <!-- 4 Key Personal Stats / Pillars -->
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-6">
                    <div class="p-6 rounded-2xl bg-white dark:bg-navy-850 border border-slate-200/80 dark:border-slate-800 shadow-sm hover:border-emerald-500/50 transition">
                        <div class="w-11 h-11 rounded-xl bg-amber-500/10 text-amber-600 dark:text-amber-400 flex items-center justify-center mb-4">
                            <i data-lucide="graduation-cap" class="w-6 h-6"></i>
                        </div>
                        <p class="font-display font-extrabold text-2xl sm:text-3xl text-slate-900 dark:text-white">GPA 5.00</p>
                        <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">SSC 2026 Merit Result</p>
                    </div>

                    <div class="p-6 rounded-2xl bg-white dark:bg-navy-850 border border-slate-200/80 dark:border-slate-800 shadow-sm hover:border-emerald-500/50 transition">
                        <div class="w-11 h-11 rounded-xl bg-emerald-500/10 text-emerald-600 dark:text-emerald-400 flex items-center justify-center mb-4">
                            <i data-lucide="shield" class="w-6 h-6"></i>
                        </div>
                        <p class="font-display font-extrabold text-2xl sm:text-3xl text-slate-900 dark:text-white">BNCC</p>
                        <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">Active Cadet & Leader</p>
                    </div>

                    <div class="p-6 rounded-2xl bg-white dark:bg-navy-850 border border-slate-200/80 dark:border-slate-800 shadow-sm hover:border-emerald-500/50 transition">
                        <div class="w-11 h-11 rounded-xl bg-rose-500/10 text-rose-600 dark:text-rose-400 flex items-center justify-center mb-4">
                            <i data-lucide="users" class="w-6 h-6"></i>
                        </div>
                        <p class="font-display font-extrabold text-2xl sm:text-3xl text-slate-900 dark:text-white">2 Orgs</p>
                        <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">Red Crescent & BSCF YN</p>
                    </div>

                    <div class="p-6 rounded-2xl bg-white dark:bg-navy-850 border border-slate-200/80 dark:border-slate-800 shadow-sm hover:border-emerald-500/50 transition">
                        <div class="w-11 h-11 rounded-xl bg-sky-500/10 text-sky-600 dark:text-sky-400 flex items-center justify-center mb-4">
                            <i data-lucide="calendar" class="w-6 h-6"></i>
                        </div>
                        <p class="font-display font-extrabold text-2xl sm:text-3xl text-slate-900 dark:text-white">Age 18</p>
                        <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">HSC Batch 2028</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- EDUCATION & MILESTONES TIMELINE -->
        <section id="education" class="py-16 sm:py-24">
            <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 reveal">
                <div class="text-center mb-14">
                    <span class="text-xs font-bold uppercase tracking-widest text-emerald-600 dark:text-emerald-400">Academic Path</span>
                    <h2 class="font-display font-bold text-2xl sm:text-4xl text-slate-900 dark:text-white mt-2">
                        Education & Milestones
                    </h2>
                </div>

                <!-- Vertical Timeline -->
                <div class="relative border-l-2 border-emerald-500/30 dark:border-emerald-500/20 ml-4 sm:ml-8 space-y-10">
                    
                    <!-- Milestone 1: Current Class 11 -->
                    <div class="relative pl-8 sm:pl-10">
                        <span class="absolute -left-[11px] top-1.5 w-5 h-5 rounded-full bg-emerald-600 ring-4 ring-emerald-500/20"></span>
                        <div class="p-6 sm:p-7 rounded-2xl bg-white dark:bg-navy-850 border border-slate-200/80 dark:border-slate-800 shadow-sm hover:shadow-md transition">
                            <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
                                <span class="px-3 py-1 rounded-full text-xs font-semibold bg-emerald-500/10 text-emerald-700 dark:text-emerald-300">
                                    Present &bull; Class 11
                                </span>
                                <span class="text-xs font-medium text-slate-500 dark:text-slate-400 flex items-center gap-1">
                                    <i data-lucide="map-pin" class="w-3.5 h-3.5"></i> Rajshahi
                                </span>
                            </div>
                            <h3 class="font-display font-bold text-lg sm:text-xl text-slate-900 dark:text-white">
                                Rajshahi Cantonment Public School & College (RCPSC)
                            </h3>
                            <p class="text-sm sm:text-base text-slate-600 dark:text-slate-300 mt-2 leading-relaxed">
                                Pursuing Higher Secondary education in an environment renowned for discipline, leadership, and academic rigor. Actively representing the institution in BNCC and debating forums.
                            </p>
                        </div>
                    </div>

                    <!-- Milestone 2: SSC 2026 -->
                    <div class="relative pl-8 sm:pl-10">
                        <span class="absolute -left-[11px] top-1.5 w-5 h-5 rounded-full bg-amber-500 ring-4 ring-amber-500/20"></span>
                        <div class="p-6 sm:p-7 rounded-2xl bg-white dark:bg-navy-850 border border-slate-200/80 dark:border-slate-800 shadow-sm hover:shadow-md transition">
                            <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
                                <span class="px-3 py-1 rounded-full text-xs font-semibold bg-amber-500/15 text-amber-700 dark:text-amber-300">
                                    2026 &bull; Milestone Achieved
                                </span>
                                <span class="inline-flex items-center gap-1 text-xs font-bold text-amber-600 dark:text-amber-400">
                                    <i data-lucide="award" class="w-4 h-4"></i> GPA 5.00
                                </span>
                            </div>
                            <h3 class="font-display font-bold text-lg sm:text-xl text-slate-900 dark:text-white">
                                Secondary School Certificate (SSC 2026)
                            </h3>
                            <p class="text-sm sm:text-base text-slate-600 dark:text-slate-300 mt-2 leading-relaxed">
                                Graduated with the highest distinction, achieving a perfect <strong class="text-slate-900 dark:text-white">GPA 5.00</strong>—setting a strong academic foundation for future higher studies.
                            </p>
                        </div>
                    </div>

                    <!-- Milestone 3: HSC 2028 Target -->
                    <div class="relative pl-8 sm:pl-10">
                        <span class="absolute -left-[11px] top-1.5 w-5 h-5 rounded-full bg-sky-500 ring-4 ring-sky-500/20"></span>
                        <div class="p-6 sm:p-7 rounded-2xl bg-white dark:bg-navy-850 border border-slate-200/80 dark:border-slate-800 shadow-sm hover:shadow-md transition">
                            <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
                                <span class="px-3 py-1 rounded-full text-xs font-semibold bg-sky-500/10 text-sky-700 dark:text-sky-300">
                                    Upcoming &bull; Batch 2028
                                </span>
                            </div>
                            <h3 class="font-display font-bold text-lg sm:text-xl text-slate-900 dark:text-white">
                                Higher Secondary Certificate (HSC 2028) Candidate
                            </h3>
                            <p class="text-sm sm:text-base text-slate-600 dark:text-slate-300 mt-2 leading-relaxed">
                                Preparing for the HSC 2028 board examinations while honing critical thinking, leadership skills, and community service initiatives.
                            </p>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- ACTIVITIES & LEADERSHIP SECTION -->
        <section id="leadership" class="py-16 sm:py-24 border-t border-slate-200/70 dark:border-slate-800/70 bg-white/60 dark:bg-navy-900/40">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 reveal">
                <div class="text-center max-w-2xl mx-auto mb-14">
                    <span class="text-xs font-bold uppercase tracking-widest text-emerald-600 dark:text-emerald-400">Co-Curricular & Service</span>
                    <h2 class="font-display font-bold text-2xl sm:text-4xl text-slate-900 dark:text-white mt-2">
                        Activities & Leadership
                    </h2>
                    <p class="text-slate-600 dark:text-slate-300 mt-3 text-sm sm:text-base">
                        Building character, resilience, and civic responsibility through active participation.
                    </p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <!-- Card 1: BNCC -->
                    <div class="group p-7 rounded-3xl bg-white dark:bg-navy-850 border border-slate-200/80 dark:border-slate-800 hover:border-emerald-500/50 shadow-sm hover:shadow-xl transition-all duration-300">
                        <div class="flex items-start justify-between mb-5">
                            <div class="w-13 h-13 p-3 rounded-2xl bg-emerald-600/10 text-emerald-600 dark:text-emerald-400 group-hover:scale-110 transition-transform">
                                <i data-lucide="shield-check" class="w-7 h-7"></i>
                            </div>
                            <span class="px-3 py-1 rounded-full text-xs font-semibold bg-emerald-500/10 text-emerald-700 dark:text-emerald-300">
                                Discipline & Drill
                            </span>
                        </div>
                        <h3 class="font-display font-bold text-xl text-slate-900 dark:text-white">
                            BNCC Cadet
                        </h3>
                        <p class="text-xs font-medium text-emerald-600 dark:text-emerald-400 mt-0.5">
                            Bangladesh National Cadet Corps
                        </p>
                        <p class="text-slate-600 dark:text-slate-300 text-sm sm:text-base mt-3 leading-relaxed">
                            Trained in leadership, physical endurance, parade discipline, and national service. Embracing the core motto of <em>Knowledge, Discipline, and Unity</em>.
                        </p>
                    </div>

                    <!-- Card 2: Debating -->
                    <div class="group p-7 rounded-3xl bg-white dark:bg-navy-850 border border-slate-200/80 dark:border-slate-800 hover:border-amber-500/50 shadow-sm hover:shadow-xl transition-all duration-300">
                        <div class="flex items-start justify-between mb-5">
                            <div class="w-13 h-13 p-3 rounded-2xl bg-amber-500/10 text-amber-600 dark:text-amber-400 group-hover:scale-110 transition-transform">
                                <i data-lucide="mic-2" class="w-7 h-7"></i>
                            </div>
                            <span class="px-3 py-1 rounded-full text-xs font-semibold bg-amber-500/10 text-amber-700 dark:text-amber-300">
                                Public Speaking
                            </span>
                        </div>
                        <h3 class="font-display font-bold text-xl text-slate-900 dark:text-white">
                            Debater & Public Speaker
                        </h3>
                        <p class="text-xs font-medium text-amber-600 dark:text-amber-400 mt-0.5">
                            Logic, Rhetoric & Critical Analysis
                        </p>
                        <p class="text-slate-600 dark:text-slate-300 text-sm sm:text-base mt-3 leading-relaxed">
                            Passionate about structured argumentation, parliamentary debating, and exploring contemporary social, national, and global issues with clarity and conviction.
                        </p>
                    </div>

                    <!-- Card 3: Red Crescent -->
                    <div class="group p-7 rounded-3xl bg-white dark:bg-navy-850 border border-slate-200/80 dark:border-slate-800 hover:border-rose-500/50 shadow-sm hover:shadow-xl transition-all duration-300">
                        <div class="flex items-start justify-between mb-5">
                            <div class="w-13 h-13 p-3 rounded-2xl bg-rose-500/10 text-rose-600 dark:text-rose-400 group-hover:scale-110 transition-transform">
                                <i data-lucide="heart-handshake" class="w-7 h-7"></i>
                            </div>
                            <span class="px-3 py-1 rounded-full text-xs font-semibold bg-rose-500/10 text-rose-700 dark:text-rose-300">
                                Humanitarian
                            </span>
                        </div>
                        <h3 class="font-display font-bold text-xl text-slate-900 dark:text-white">
                            Red Crescent Member
                        </h3>
                        <p class="text-xs font-medium text-rose-600 dark:text-rose-400 mt-0.5">
                            Bangladesh Red Crescent Society (BDRCS)
                        </p>
                        <p class="text-slate-600 dark:text-slate-300 text-sm sm:text-base mt-3 leading-relaxed">
                            Dedicated to humanitarian aid, first-aid preparedness, blood donation awareness, and community welfare initiatives across Rajshahi.
                        </p>
                    </div>

                    <!-- Card 4: BSCF YN Member -->
                    <div class="group p-7 rounded-3xl bg-white dark:bg-navy-850 border border-slate-200/80 dark:border-slate-800 hover:border-sky-500/50 shadow-sm hover:shadow-xl transition-all duration-300">
                        <div class="flex items-start justify-between mb-5">
                            <div class="w-13 h-13 p-3 rounded-2xl bg-sky-500/10 text-sky-600 dark:text-sky-400 group-hover:scale-110 transition-transform">
                                <i data-lucide="sparkles" class="w-7 h-7"></i>
                            </div>
                            <span class="px-3 py-1 rounded-full text-xs font-semibold bg-sky-500/10 text-sky-700 dark:text-sky-300">
                                Youth Network
                            </span>
                        </div>
                        <h3 class="font-display font-bold text-xl text-slate-900 dark:text-white">
                            YN Member, BSCF
                        </h3>
                        <p class="text-xs font-medium text-sky-600 dark:text-sky-400 mt-0.5">
                            Youth Network Leadership & Collaboration
                        </p>
                        <p class="text-slate-600 dark:text-slate-300 text-sm sm:text-base mt-3 leading-relaxed">
                            Engaging with fellow young changemakers through BSCF's Youth Network to foster creative problem-solving, peer mentorship, and social impact.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- PASSIONS & HOBBIES SECTION -->
        <section id="hobbies" class="py-16 sm:py-24">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 reveal">
                <div class="text-center max-w-2xl mx-auto mb-14">
                    <span class="text-xs font-bold uppercase tracking-widest text-emerald-600 dark:text-emerald-400">Beyond Academics</span>
                    <h2 class="font-display font-bold text-2xl sm:text-4xl text-slate-900 dark:text-white mt-2">
                        Passions & Hobbies
                    </h2>
                    <p class="text-slate-600 dark:text-slate-300 mt-3 text-sm sm:text-base">
                        How I recharge my mind and explore the world around me.
                    </p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    <!-- Hobby 1: Bike Riding -->
                    <div class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-slate-900 to-navy-950 text-white p-8 sm:p-10 border border-slate-800 shadow-xl group">
                        <div class="absolute -right-8 -bottom-8 text-emerald-500/10 group-hover:text-emerald-500/20 transition-colors">
                            <i data-lucide="bike" class="w-48 h-48"></i>
                        </div>
                        <div class="relative z-10">
                            <div class="w-12 h-12 rounded-2xl bg-emerald-500/20 border border-emerald-400/30 text-emerald-400 flex items-center justify-center mb-6">
                                <i data-lucide="bike" class="w-6 h-6"></i>
                            </div>
                            <span class="text-xs font-bold uppercase tracking-wider text-emerald-400">Freedom & Focus</span>
                            <h3 class="font-display font-bold text-2xl sm:text-3xl mt-1">
                                Bike Riding & Moto-Touring
                            </h3>
                            <p class="text-slate-300 mt-4 leading-relaxed text-sm sm:text-base">
                                Riding a bike is my favorite way to clear my mind and embrace adventure. From breezy rides along the Padma riverbanks in Rajshahi to discovering scenic routes, every ride teaches balance, situational awareness, and safe road discipline.
                            </p>
                        </div>
                    </div>

                    <!-- Hobby 2: Reading Books -->
                    <div class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-amber-50 to-orange-50/70 dark:from-navy-850 dark:to-slate-900 p-8 sm:p-10 border border-amber-200/80 dark:border-slate-800 shadow-xl group">
                        <div class="absolute -right-8 -bottom-8 text-amber-500/10 group-hover:text-amber-500/20 transition-colors">
                            <i data-lucide="book-open" class="w-48 h-48"></i>
                        </div>
                        <div class="relative z-10">
                            <div class="w-12 h-12 rounded-2xl bg-amber-500/15 border border-amber-500/30 text-amber-600 dark:text-amber-400 flex items-center justify-center mb-6">
                                <i data-lucide="book-open" class="w-6 h-6"></i>
                            </div>
                            <span class="text-xs font-bold uppercase tracking-wider text-amber-600 dark:text-amber-400">Knowledge & Perspective</span>
                            <h3 class="font-display font-bold text-2xl sm:text-3xl text-slate-900 dark:text-white mt-1">
                                Reading Books
                            </h3>
                            <p class="text-slate-600 dark:text-slate-300 mt-4 leading-relaxed text-sm sm:text-base">
                                Books are my constant companions—fueling my debating arguments, expanding my worldview, and offering timeless lessons in history, biography, leadership, and literature.
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- CONTACT & CONNECT SECTION -->
        <section id="contact" class="py-16 sm:py-24 border-t border-slate-200/70 dark:border-slate-800/70 bg-white/60 dark:bg-navy-900/40">
            <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 reveal">
                <div class="rounded-3xl bg-white dark:bg-navy-850 border border-slate-200/80 dark:border-slate-800 shadow-xl overflow-hidden">
                    <div class="grid grid-cols-1 lg:grid-cols-12">
                        
                        <!-- Left Info Panel -->
                        <div class="lg:col-span-5 bg-gradient-to-br from-emerald-700 via-teal-800 to-navy-900 text-white p-8 sm:p-10 flex flex-col justify-between">
                            <div>
                                <span class="inline-block px-3 py-1 rounded-full bg-white/10 text-emerald-200 text-xs font-semibold mb-4">
                                    Let's Connect
                                </span>
                                <h2 class="font-display font-bold text-2xl sm:text-3xl leading-tight">
                                    Get in Touch with Hammad
                                </h2>
                                <p class="text-emerald-100/85 text-sm sm:text-base mt-3 leading-relaxed">
                                    Whether it's regarding debating tournaments, BNCC & youth volunteering collaborations, book recommendations, or a friendly chat—feel free to drop a message!
                                </p>
                            </div>

                            <div class="space-y-4 mt-8 pt-8 border-t border-white/15">
                                <div class="flex items-center gap-3.5">
                                    <div class="w-10 h-10 rounded-xl bg-white/10 flex items-center justify-center shrink-0">
                                        <i data-lucide="school" class="w-5 h-5 text-amber-300"></i>
                                    </div>
                                    <div>
                                        <p class="text-xs text-emerald-200">Institution</p>
                                        <p class="text-sm font-medium">Rajshahi Cantonment Public School & College</p>
                                    </div>
                                </div>

                                <div class="flex items-center gap-3.5">
                                    <div class="w-10 h-10 rounded-xl bg-white/10 flex items-center justify-center shrink-0">
                                        <i data-lucide="map-pin" class="w-5 h-5 text-amber-300"></i>
                                    </div>
                                    <div>
                                        <p class="text-xs text-emerald-200">Location</p>
                                        <p class="text-sm font-medium">Rajshahi, Bangladesh</p>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Right Interactive Message Form -->
                        <div class="lg:col-span-7 p-8 sm:p-10">
                            <form id="contact-form" class="space-y-5">
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                                    <div>
                                        <label for="sender-name" class="block text-xs font-semibold uppercase tracking-wider text-slate-600 dark:text-slate-400 mb-2">
                                            Your Name
                                        </label>
                                        <input type="text" id="sender-name" required placeholder="e.g., Tanvir Ahmed" class="w-full px-4 py-3 rounded-xl bg-slate-50 dark:bg-navy-900 border border-slate-200 dark:border-slate-700 text-slate-900 dark:text-white text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500 transition">
                                    </div>
                                    <div>
                                        <label for="sender-topic" class="block text-xs font-semibold uppercase tracking-wider text-slate-600 dark:text-slate-400 mb-2">
                                            Topic
                                        </label>
                                        <select id="sender-topic" class="w-full px-4 py-3 rounded-xl bg-slate-50 dark:bg-navy-900 border border-slate-200 dark:border-slate-700 text-slate-900 dark:text-white text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500 transition">
                                            <option value="General Greeting">General Greeting</option>
                                            <option value="Debating & Competitions">Debating & Competitions</option>
                                            <option value="BNCC / Red Crescent / BSCF">BNCC / Red Crescent / BSCF</option>
                                            <option value="Book Recommendation">Book Recommendation</option>
                                        </select>
                                    </div>
                                </div>

                                <div>
                                    <label for="sender-message" class="block text-xs font-semibold uppercase tracking-wider text-slate-600 dark:text-slate-400 mb-2">
                                        Message
                                    </label>
                                    <textarea id="sender-message" rows="4" required placeholder="Write your message for Md Harun or Roshid Hammad..." class="w-full px-4 py-3 rounded-xl bg-slate-50 dark:bg-navy-900 border border-slate-200 dark:border-slate-700 text-slate-900 dark:text-white text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500 transition resize-none"></textarea>
                                </div>

                                <div class="flex flex-col sm:flex-row items-center justify-between gap-4 pt-1">
                                    <button type="submit" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold text-sm shadow-md shadow-emerald-600/20 transition">
                                        <i data-lucide="send" class="w-4 h-4"></i>
                                        <span>Send Message</span>
                                    </button>

                                    <button type="button" id="copy-bio-btn" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 text-xs font-semibold transition">
                                        <i data-lucide="copy" class="w-4 h-4"></i>
                                        <span>Copy Profile Summary</span>
                                    </button>
                                </div>
                            </form>

                            <!-- Custom Toast / Feedback Box (No alert() used) -->
                            <div id="feedback-box" class="hidden mt-5 p-4 rounded-xl bg-emerald-500/10 border border-emerald-500/30 text-emerald-700 dark:text-emerald-300 text-sm flex items-center gap-3">
                                <i data-lucide="check-circle-2" class="w-5 h-5 shrink-0 text-emerald-500"></i>
                                <span id="feedback-text">Message sent!</span>
                            </div>
                        </div>

                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- FOOTER -->
    <footer class="border-t border-slate-200 dark:border-slate-800 py-8 bg-white dark:bg-navy-950">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left">
            <div>
                <p class="font-display font-bold text-slate-900 dark:text-white text-sm">
                    Md Harun or Roshid Hammad
                </p>
                <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">
                    Class 11, RCPSC &bull; BNCC Cadet &bull; Debater &bull; Red Crescent & BSCF YN Member
                </p>
            </div>
            <p class="text-xs text-slate-500 dark:text-slate-400">
                &copy; 2026 Md Harun or Roshid Hammad. All rights reserved.
            </p>
        </div>
    </footer>

    <!-- Interactive JavaScript -->
    <script>
        // Initialize Lucide Icons
        lucide.createIcons();

        // 1. Dark / Light Mode Toggle with System Preference Support
        const themeToggleBtn = document.getElementById('theme-toggle');
        const htmlElement = document.documentElement;

        // Check saved preference or system dark mode
        if (localStorage.getItem('theme') === 'dark' || (!('theme' in localStorage) && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
            htmlElement.classList.add('dark');
        } else {
            htmlElement.classList.remove('dark');
        }

        themeToggleBtn.addEventListener('click', () => {
            htmlElement.classList.toggle('dark');
            localStorage.setItem('theme', htmlElement.classList.contains('dark') ? 'dark' : 'light');
        });

        // 2. Responsive Mobile Menu Toggle
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        const menuIconOpen = document.getElementById('menu-icon-open');
        const menuIconClose = document.getElementById('menu-icon-close');
        const mobileLinks = document.querySelectorAll('.mobile-link');

        function toggleMobileMenu() {
            const isHidden = mobileMenu.classList.contains('hidden');
            mobileMenu.classList.toggle('hidden');
            menuIconOpen.classList.toggle('hidden', isHidden);
            menuIconClose.classList.toggle('hidden', !isHidden);
        }

        mobileMenuBtn.addEventListener('click', toggleMobileMenu);
        mobileLinks.forEach(link => {
            link.addEventListener('click', () => {
                if (!mobileMenu.classList.contains('hidden')) {
                    toggleMobileMenu();
                }
            });
        });

        // 3. Scroll Reveal Animation
        const revealElements = document.querySelectorAll('.reveal');
        const revealObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, { threshold: 0.12 });

        revealElements.forEach(el => revealObserver.observe(el));

        // 4. Interactive Contact Form & Clipboard Copy (Custom UI Feedback, No alert())
        const contactForm = document.getElementById('contact-form');
        const feedbackBox = document.getElementById('feedback-box');
        const feedbackText = document.getElementById('feedback-text');
        const copyBioBtn = document.getElementById('copy-bio-btn');

        function showFeedback(message) {
            feedbackText.textContent = message;
            feedbackBox.classList.remove('hidden');
            setTimeout(() => {
                feedbackBox.classList.add('hidden');
            }, 5000);
        }

        contactForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const name = document.getElementById('sender-name').value.trim();
            const topic = document.getElementById('sender-topic').value;
            showFeedback(`Thank you, ${name}! Your message regarding "${topic}" has been noted for Md Harun or Roshid Hammad.`);
            contactForm.reset();
        });

        copyBioBtn.addEventListener('click', () => {
            const summaryText = "Md Harun or Roshid Hammad | Class 11, Rajshahi Cantonment Public School & College (HSC '28) | SSC '26 GPA 5.00 | BNCC Cadet, Debater, Bangladesh Red Crescent Society Member & BSCF YN Member.";
            const tempInput = document.createElement('textarea');
            tempInput.value = summaryText;
            document.body.appendChild(tempInput);
            tempInput.select();
            try {
                document.execCommand('copy');
                showFeedback("Profile summary copied to clipboard!");
            } catch (err) {
                showFeedback("Could not copy automatically. Please select and copy manually.");
            }
            document.body.removeChild(tempInput);
        });
    </script>
</body>
</html>
