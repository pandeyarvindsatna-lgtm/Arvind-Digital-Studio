# Arvind-Digital-Studio
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Arvind Digital Imaging - Premium Photography Studio</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        serif: ['"Playfair Display"', 'serif'],
                    },
                    colors: {
                        studio: {
                            50: '#fafafa',
                            100: '#f5f5f5',
                            200: '#e5e5e5',
                            300: '#d4d4d4',
                            400: '#a3a3a3',
                            500: '#737373',
                            600: '#525252',
                            700: '#404040',
                            800: '#262626',
                            900: '#171717',
                            950: '#0a0a0a',
                            gold: '#D4AF37',
                            goldDark: '#AA7C11'
                        }
                    }
                }
            }
        }
    </script>
    <style>
        .gold-gradient-text {
            background: linear-gradient(135deg, #f3e7c9 0%, #d4af37 50%, #aa7c11 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .gold-border-glow:focus {
            border-color: #d4af37;
            box-shadow: 0 0 10px rgba(212, 175, 55, 0.2);
        }
    </style>
</head>
<body class="bg-studio-950 text-studio-100 font-sans antialiased overflow-x-hidden">

    <!-- Toast Notification system (custom instead of alert) -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Navigation Header -->
    <header class="fixed top-0 left-0 w-full z-40 bg-studio-950/90 backdrop-blur-md border-b border-studio-900 transition-all duration-300" id="main-header">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
            <!-- Logo -->
            <a href="#hero" class="flex items-center space-x-3 group">
                <div class="w-10 h-10 rounded-lg border-2 border-studio-gold flex items-center justify-center bg-studio-900 group-hover:scale-105 transition-transform duration-300">
                    <i class="fa-solid fa-camera-retro text-studio-gold text-lg"></i>
                </div>
                <div>
                    <span class="block text-lg font-bold tracking-wider uppercase text-white group-hover:text-studio-gold transition-colors duration-300">Arvind</span>
                    <span class="block text-xs uppercase tracking-[0.25em] text-studio-400 font-semibold">Digital Imaging</span>
                </div>
            </a>

            <!-- Desktop Nav -->
            <nav class="hidden md:flex items-center space-x-8">
                <a href="#about" class="text-studio-300 hover:text-studio-gold font-medium transition-colors duration-300 text-sm tracking-wide">About Studio</a>
                <a href="#portfolio" class="text-studio-300 hover:text-studio-gold font-medium transition-colors duration-300 text-sm tracking-wide">Our Portfolio</a>
                <a href="#portal" class="text-studio-300 hover:text-studio-gold font-medium transition-colors duration-300 text-sm tracking-wide">Client Portal</a>
                <a href="#reviews" class="text-studio-300 hover:text-studio-gold font-medium transition-colors duration-300 text-sm tracking-wide">Testimonials</a>
                <a href="#booking" class="bg-gradient-to-r from-studio-gold to-studio-goldDark text-studio-950 font-bold px-5 py-2.5 rounded-full hover:shadow-lg hover:shadow-studio-gold/20 hover:scale-105 active:scale-95 transition-all duration-300 text-sm tracking-wide">
                    <i class="fa-regular fa-calendar-check mr-2"></i>Book Session
                </a>
            </nav>

            <!-- Mobile Nav Toggle -->
            <button id="mobile-menu-btn" class="md:hidden text-studio-300 hover:text-white focus:outline-none p-2">
                <i class="fa-solid fa-bars text-2xl"></i>
            </button>
        </div>

        <!-- Mobile Menu Container -->
        <div id="mobile-menu" class="hidden md:hidden bg-studio-950 border-b border-studio-900 px-6 py-6 transition-all duration-300">
            <div class="flex flex-col space-y-4">
                <a href="#about" class="text-studio-300 hover:text-studio-gold text-base font-medium py-1">About Studio</a>
                <a href="#portfolio" class="text-studio-300 hover:text-studio-gold text-base font-medium py-1">Our Portfolio</a>
                <a href="#portal" class="text-studio-300 hover:text-studio-gold text-base font-medium py-1">Client Portal</a>
                <a href="#reviews" class="text-studio-300 hover:text-studio-gold text-base font-medium py-1">Testimonials</a>
                <a href="#booking" class="bg-studio-gold text-studio-950 font-bold px-5 py-3 rounded-xl hover:bg-white transition-all text-center">
                    <i class="fa-regular fa-calendar-check mr-2"></i>Book Session
                </a>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="hero" class="relative min-h-screen pt-20 flex items-center justify-center bg-[radial-gradient(ellipse_at_top,_var(--tw-gradient-stops))] from-studio-900 via-studio-950 to-studio-950 overflow-hidden">
        <div class="absolute inset-0 opacity-10 pointer-events-none bg-cover bg-center" style="background-image: url('https://images.unsplash.com/photo-1452780212940-6f5c0d14d848?auto=format&fit=crop&q=80&w=1920');"></div>
        <div class="absolute inset-0 bg-gradient-to-b from-transparent via-studio-950/80 to-studio-950"></div>
        
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 text-center z-10">
            <span class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-studio-900 border border-studio-800 text-xs font-semibold text-studio-gold uppercase tracking-[0.2em] mb-6">
                <span class="w-1.5 h-1.5 rounded-full bg-studio-gold animate-ping"></span> Celebrating 15 Years of Crafting Memories
            </span>
            <h1 class="font-serif text-4xl sm:text-6xl lg:text-7xl font-bold tracking-tight text-white mb-6 leading-tight">
                Capturing Your Moments <br>
                <span class="gold-gradient-text">Into Lifelong Art</span>
            </h1>
            <p class="max-w-2xl mx-auto text-base sm:text-lg text-studio-300 mb-10 font-light leading-relaxed">
                Welcome to <strong class="text-white font-medium">Arvind Digital Imaging</strong>. We blend cinematic composition with advanced high-definition imaging to deliver stunning visuals for weddings, events, corporate portraits, and creative editorials.
            </p>
            <div class="flex flex-col sm:flex-row justify-center gap-4">
                <a href="#booking" class="bg-gradient-to-r from-studio-gold to-studio-goldDark text-studio-950 font-extrabold px-8 py-4 rounded-full text-base tracking-wide hover:shadow-xl hover:shadow-studio-gold/20 hover:scale-[1.03] transition-all duration-300">
                    <i class="fa-solid fa-calendar-days mr-2"></i>Book Your Shoot
                </a>
                <a href="#portfolio" class="bg-studio-900/60 text-white border border-studio-800 hover:border-studio-gold font-semibold px-8 py-4 rounded-full text-base tracking-wide transition-all duration-300">
                    View Portfolio
                </a>
            </div>
            
            <!-- Quick Feature highlights -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-6 mt-20 pt-10 border-t border-studio-900/80">
                <div>
                    <span class="block text-3xl font-bold text-white font-serif">15+</span>
                    <span class="text-xs tracking-wider text-studio-400 uppercase">Years Experience</span>
                </div>
                <div>
                    <span class="block text-3xl font-bold text-white font-serif">2,500+</span>
                    <span class="text-xs tracking-wider text-studio-400 uppercase">Sessions Delivered</span>
                </div>
                <div>
                    <span class="block text-3xl font-bold text-white font-serif">100%</span>
                    <span class="text-xs tracking-wider text-studio-400 uppercase">Happy Clients</span>
                </div>
                <div>
                    <span class="block text-3xl font-bold text-white font-serif">24 HR</span>
                    <span class="text-xs tracking-wider text-studio-400 uppercase">Urgent Delivery Available</span>
                </div>
            </div>
        </div>
    </section>

    <!-- About Us Page / Experience Timeline Section -->
    <section id="about" class="py-24 border-t border-studio-900 relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                <!-- Text Area -->
                <div class="lg:col-span-7">
                    <span class="text-xs tracking-[0.3em] font-semibold text-studio-gold uppercase block mb-3">Our Work History & Experience</span>
                    <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white mb-6">
                        Meet Arvind Kumar & Team
                    </h2>
                    <p class="text-studio-300 font-light mb-6 leading-relaxed">
                        Arvind Digital Imaging was born in 2011 from a deep passion for storytelling through lighting and lenses. Founder Arvind Kumar, dynamic visualist and master of light, envisioned a studio that doesn't just record images, but encapsulates the raw human emotions of a split second.
                    </p>
                    <p class="text-studio-300 font-light mb-8 leading-relaxed">
                        Today, we boast a premium crew of directors, modern candid photographers, skilled editors, and cinematographers equipped with state-of-the-art cinematic cameras and professional studio lighting setups. From destination weddings across India to corporate cover portraits, we provide unmatched clarity and elegance.
                    </p>
                    
                    <!-- Journey Timeline -->
                    <div class="space-y-6 relative before:absolute before:left-3.5 before:top-2 before:bottom-2 before:w-[2px] before:bg-studio-900">
                        <div class="flex gap-4 relative group">
                            <div class="w-7 h-7 rounded-full bg-studio-gold text-studio-950 flex items-center justify-center text-xs font-bold z-10 group-hover:scale-110 transition-transform">
                                1
                            </div>
                            <div>
                                <h4 class="text-white font-bold text-sm tracking-wide">2011 - Studio Inception</h4>
                                <p class="text-xs text-studio-400 mt-1">Began as a small portrait lounge focusing on high-detail analog-to-digital restorations and family portraits.</p>
                            </div>
                        </div>
                        <div class="flex gap-4 relative group">
                            <div class="w-7 h-7 rounded-full bg-studio-gold text-studio-950 flex items-center justify-center text-xs font-bold z-10 group-hover:scale-110 transition-transform">
                                2
                            </div>
                            <div>
                                <h4 class="text-white font-bold text-sm tracking-wide">2016 - Cinematic Expansion</h4>
                                <p class="text-xs text-studio-400 mt-1">Upgraded into ultra-high-definition videography, candid wedding coverage, and specialized aerial drone operations.</p>
                            </div>
                        </div>
                        <div class="flex gap-4 relative group">
                            <div class="w-7 h-7 rounded-full bg-studio-gold text-studio-950 flex items-center justify-center text-xs font-bold z-10 group-hover:scale-110 transition-transform">
                                3
                            </div>
                            <div>
                                <h4 class="text-white font-bold text-sm tracking-wide">Present - digital-First Experience</h4>
                                <p class="text-xs text-studio-400 mt-1">Pioneered private cloud delivery for high-speed download access, integrated interactive bookings, and automated post-production lines.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Graphic/Experience Cards Side -->
                <div class="lg:col-span-5 space-y-6">
                    <div class="bg-studio-900 border border-studio-800 rounded-3xl p-8 relative overflow-hidden group hover:border-studio-gold/40 transition-colors duration-300">
                        <div class="absolute -right-10 -bottom-10 opacity-5 group-hover:opacity-10 transition-opacity">
                            <i class="fa-solid fa-camera text-[150px] text-white"></i>
                        </div>
                        <h3 class="text-xl font-serif font-bold text-white mb-2">Our Quality Standard</h3>
                        <div class="flex gap-1.5 text-studio-gold mb-4 text-xs">
                            <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
                        </div>
                        <p class="text-sm text-studio-300 font-light leading-relaxed mb-4">
                            "Every picture tells a story, and Arvind Digital Imaging turned our wedding day into a fairytale cinematic story. Highly recommend!"
                        </p>
                        <span class="block text-xs font-semibold text-studio-400">— Priyesh & Sneha (Wedding Clients)</span>
                    </div>

                    <!-- Award Highlight Cards -->
                    <div class="grid grid-cols-2 gap-4">
                        <div class="bg-studio-900/50 border border-studio-800/80 rounded-2xl p-6 text-center hover:border-studio-gold/20 transition-all">
                            <i class="fa-solid fa-award text-studio-gold text-3xl mb-3"></i>
                            <h5 class="text-white text-xs font-bold uppercase tracking-wider">Top Studio</h5>
                            <p class="text-[11px] text-studio-400 mt-1">Premium Imaging Guild</p>
                        </div>
                        <div class="bg-studio-900/50 border border-studio-800/80 rounded-2xl p-6 text-center hover:border-studio-gold/20 transition-all">
                            <i class="fa-solid fa-signature text-studio-gold text-3xl mb-3"></i>
                            <h5 class="text-white text-xs font-bold uppercase tracking-wider">100% Certified</h5>
                            <p class="text-[11px] text-studio-400 mt-1">Fine Art Print Standard</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Interactive Portfolio Section -->
    <section id="portfolio" class="py-24 bg-studio-900/30 border-t border-studio-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-16">
                <span class="text-xs tracking-[0.3em] font-semibold text-studio-gold uppercase block mb-3">Curated Visual Masterpieces</span>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white mb-4">Explore Our Work</h2>
                <p class="text-studio-400 font-light text-sm">Filter our signature projects across weddings, portraits, product sessions, and candid fashion work.</p>
                
                <!-- Portfolio Filter Controls -->
                <div class="flex flex-wrap justify-center gap-2 mt-8">
                    <button onclick="filterPortfolio('all')" class="portfolio-filter-btn px-5 py-2 text-xs font-semibold tracking-wider uppercase rounded-full bg-studio-gold text-studio-950 transition-all duration-300" data-filter="all">
                        All Works
                    </button>
                    <button onclick="filterPortfolio('wedding')" class="portfolio-filter-btn px-5 py-2 text-xs font-semibold tracking-wider uppercase rounded-full bg-studio-900 text-studio-300 hover:text-white hover:bg-studio-800 transition-all duration-300" data-filter="wedding">
                        Weddings & Events
                    </button>
                    <button onclick="filterPortfolio('portrait')" class="portfolio-filter-btn px-5 py-2 text-xs font-semibold tracking-wider uppercase rounded-full bg-studio-900 text-studio-300 hover:text-white hover:bg-studio-800 transition-all duration-300" data-filter="portrait">
                        Portraits
                    </button>
                    <button onclick="filterPortfolio('commercial')" class="portfolio-filter-btn px-5 py-2 text-xs font-semibold tracking-wider uppercase rounded-full bg-studio-900 text-studio-300 hover:text-white hover:bg-studio-800 transition-all duration-300" data-filter="commercial">
                        Commercial
                    </button>
                </div>
            </div>

            <!-- Portfolio Grid -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6" id="portfolio-grid">
                <!-- Portfolio Item 1 -->
                <div class="portfolio-item group relative overflow-hidden rounded-2xl bg-studio-950 border border-studio-800 aspect-square" data-category="wedding">
                    <img src="https://images.unsplash.com/photo-1511285560929-80b456fea0bc?auto=format&fit=crop&q=80&w=800" alt="Wedding Bliss" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-gradient-to-t from-studio-950 via-studio-950/40 to-transparent opacity-90 transition-opacity duration-300 flex flex-col justify-end p-6">
                        <span class="text-[10px] uppercase tracking-widest text-studio-gold font-semibold mb-1">Wedding & Event</span>
                        <h4 class="text-lg font-serif font-semibold text-white">Anand & Kavya's Royal Nuptials</h4>
                        <p class="text-xs text-studio-400 mt-1 opacity-0 group-hover:opacity-100 transition-opacity duration-300">Traditional wedding celebration captured in ultra-high resolution candid frames.</p>
                    </div>
                </div>

                <!-- Portfolio Item 2 -->
                <div class="portfolio-item group relative overflow-hidden rounded-2xl bg-studio-950 border border-studio-800 aspect-square" data-category="portrait">
                    <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&q=80&w=800" alt="Fashion Portrait" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-gradient-to-t from-studio-950 via-studio-950/40 to-transparent opacity-90 transition-opacity duration-300 flex flex-col justify-end p-6">
                        <span class="text-[10px] uppercase tracking-widest text-studio-gold font-semibold mb-1">Creative Portrait</span>
                        <h4 class="text-lg font-serif font-semibold text-white">Editorial Studio Shoot</h4>
                        <p class="text-xs text-studio-400 mt-1 opacity-0 group-hover:opacity-100 transition-opacity duration-300">Moody editorial setup focused on sharp contrast and authentic beauty aesthetics.</p>
                    </div>
                </div>

                <!-- Portfolio Item 3 -->
                <div class="portfolio-item group relative overflow-hidden rounded-2xl bg-studio-950 border border-studio-800 aspect-square" data-category="commercial">
                    <img src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&q=80&w=800" alt="Commercial" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-gradient-to-t from-studio-950 via-studio-950/40 to-transparent opacity-90 transition-opacity duration-300 flex flex-col justify-end p-6">
                        <span class="text-[10px] uppercase tracking-widest text-studio-gold font-semibold mb-1">Commercial Production</span>
                        <h4 class="text-lg font-serif font-semibold text-white">High-Fidelity Audio Campaign</h4>
                        <p class="text-xs text-studio-400 mt-1 opacity-0 group-hover:opacity-100 transition-opacity duration-300">E-commerce-focused studio listing with hyper-realistic texture detail.</p>
                    </div>
                </div>

                <!-- Portfolio Item 4 -->
                <div class="portfolio-item group relative overflow-hidden rounded-2xl bg-studio-950 border border-studio-800 aspect-square" data-category="wedding">
                    <img src="https://images.unsplash.com/photo-1606800052052-a08af7148866?auto=format&fit=crop&q=80&w=800" alt="Event" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-gradient-to-t from-studio-950 via-studio-950/40 to-transparent opacity-90 transition-opacity duration-300 flex flex-col justify-end p-6">
                        <span class="text-[10px] uppercase tracking-widest text-studio-gold font-semibold mb-1">Wedding Celebration</span>
                        <h4 class="text-lg font-serif font-semibold text-white">The Haldi Ceremony Magic</h4>
                        <p class="text-xs text-studio-400 mt-1 opacity-0 group-hover:opacity-100 transition-opacity duration-300">Vibrant marigold bursts captured with continuous high-speed burst rates.</p>
                    </div>
                </div>

                <!-- Portfolio Item 5 -->
                <div class="portfolio-item group relative overflow-hidden rounded-2xl bg-studio-950 border border-studio-800 aspect-square" data-category="portrait">
                    <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&q=80&w=800" alt="Headshot" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-gradient-to-t from-studio-950 via-studio-950/40 to-transparent opacity-90 transition-opacity duration-300 flex flex-col justify-end p-6">
                        <span class="text-[10px] uppercase tracking-widest text-studio-gold font-semibold mb-1">Corporate Portrait</span>
                        <h4 class="text-lg font-serif font-semibold text-white">Corporate Executive Branding</h4>
                        <p class="text-xs text-studio-400 mt-1 opacity-0 group-hover:opacity-100 transition-opacity duration-300">Symmetrical, crisp studio lights conveying modern authority and elegance.</p>
                    </div>
                </div>

                <!-- Portfolio Item 6 -->
                <div class="portfolio-item group relative overflow-hidden rounded-2xl bg-studio-950 border border-studio-800 aspect-square" data-category="commercial">
                    <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&q=80&w=800" alt="Product" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
                    <div class="absolute inset-0 bg-gradient-to-t from-studio-950 via-studio-950/40 to-transparent opacity-90 transition-opacity duration-300 flex flex-col justify-end p-6">
                        <span class="text-[10px] uppercase tracking-widest text-studio-gold font-semibold mb-1">Commercial Production</span>
                        <h4 class="text-lg font-serif font-semibold text-white">Athletics Dynamic Launch</h4>
                        <p class="text-xs text-studio-400 mt-1 opacity-0 group-hover:opacity-100 transition-opacity duration-300">Action-freeze studio shot showcasing design flow and athletic build.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Client Online Delivery Portal & Live Upload/Download Interface -->
    <section id="portal" class="py-24 border-t border-studio-900 relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-16">
                <span class="text-xs tracking-[0.3em] font-semibold text-studio-gold uppercase block mb-3">Instant Client Assets Portal</span>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white mb-4">Upload, View & Download Photos</h2>
                <p class="text-studio-400 font-light text-sm">Need your session photos quickly? Easily mock-upload new session samples, or search with your booking details to preview and directly download ready-to-print high-definition copies.</p>
            </div>

            <!-- Double Column layout: Upload on Left, Download/Gallery on Right -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
                
                <!-- Section 1: Upload Studio Shoots -->
                <div class="lg:col-span-5 bg-studio-900 border border-studio-800 rounded-2xl p-6 sm:p-8 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center space-x-3 mb-6">
                            <span class="w-8 h-8 rounded-full bg-studio-gold/10 text-studio-gold flex items-center justify-center">
                                <i class="fa-solid fa-cloud-arrow-up"></i>
                            </span>
                            <h3 class="text-xl font-bold text-white">Client Upload Station</h3>
                        </div>
                        <p class="text-xs text-studio-400 mb-6 leading-relaxed">
                            Need our post-production experts to review or edit snapshots? Upload your reference images or raw session materials directly below.
                        </p>

                        <!-- Upload Dropzone Form -->
                        <div class="border-2 border-dashed border-studio-800 hover:border-studio-gold/40 rounded-xl p-8 text-center cursor-pointer transition-colors duration-300 relative group" id="drop-zone">
                            <input type="file" id="file-input" class="hidden" accept="image/*" multiple>
                            <div class="space-y-3 pointer-events-none">
                                <i class="fa-solid fa-images text-studio-500 text-4xl group-hover:text-studio-gold transition-colors duration-300"></i>
                                <div class="text-sm font-medium text-studio-200">
                                    Click or Drag & Drop Photos
                                </div>
                                <p class="text-xs text-studio-500">Supports JPG, PNG, WEBP (Max 50MB total)</p>
                            </div>
                        </div>

                        <!-- Progress Bar / Upload state (hidden initially) -->
                        <div id="upload-status-box" class="hidden mt-6 bg-studio-950 border border-studio-800 rounded-xl p-4">
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-xs font-semibold text-studio-300" id="upload-filename">Processing images...</span>
                                <span class="text-xs font-bold text-studio-gold" id="upload-percent">0%</span>
                            </div>
                            <div class="w-full bg-studio-900 rounded-full h-1.5 overflow-hidden">
                                <div class="bg-gradient-to-r from-studio-gold to-white h-full w-0 transition-all duration-300" id="upload-progress-bar"></div>
                            </div>
                        </div>
                    </div>

                    <!-- Guidelines -->
                    <div class="mt-8 pt-6 border-t border-studio-800 text-xs text-studio-400 space-y-2">
                        <div class="flex gap-2">
                            <i class="fa-solid fa-circle-check text-studio-gold mt-0.5"></i>
                            <span>Uploaded files undergo automated virus scrubbing & cloud compression checks.</span>
                        </div>
                        <div class="flex gap-2">
                            <i class="fa-solid fa-circle-check text-studio-gold mt-0.5"></i>
                            <span>Secure, randomized public download keys are automatically generated.</span>
                        </div>
                    </div>
                </div>

                <!-- Section 2: Online Galleries & Downloads -->
                <div class="lg:col-span-7 bg-studio-900 border border-studio-800 rounded-2xl p-6 sm:p-8">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
                        <div class="flex items-center space-x-3">
                            <span class="w-8 h-8 rounded-full bg-studio-gold/10 text-studio-gold flex items-center justify-center">
                                <i class="fa-solid fa-folder-open"></i>
                            </span>
                            <div>
                                <h3 class="text-xl font-bold text-white">Session Download Vault</h3>
                                <p class="text-xs text-studio-400">Search & download your session files</p>
                            </div>
                        </div>

                        <!-- Search input box -->
                        <div class="relative max-w-xs w-full">
                            <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-studio-500 text-xs"></i>
                            <input type="text" id="vault-search" placeholder="Enter Mobile or ID..." class="w-full bg-studio-950 text-white rounded-lg pl-9 pr-4 py-2 text-xs border border-studio-800 focus:ring-1 focus:ring-studio-gold focus:border-studio-gold outline-none">
                        </div>
                    </div>

                    <!-- Mock Client Downloads Table/Grid -->
                    <div class="space-y-4 max-h-[420px] overflow-y-auto pr-2" id="delivery-vault-container">
                        <!-- Vault Items are dynamically generated/updated by upload action & search -->
                    </div>
                    
                    <div class="mt-6 p-4 rounded-xl bg-studio-950/60 border border-studio-800/80 flex items-start gap-3">
                        <i class="fa-solid fa-circle-info text-studio-gold mt-0.5 text-sm"></i>
                        <p class="text-[11px] leading-relaxed text-studio-400">
                            <strong>Note:</strong> Galleries are locked using your registered phone number. For custom privacy parameters or password vaults, please contact Arvind Studio support. Files remain accessible for 90 days after shoot completion.
                        </p>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- Multi-Step Online Booking System Section -->
    <section id="booking" class="py-24 bg-studio-900/10 border-t border-studio-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                
                <!-- Left Details Info Column -->
                <div class="lg:col-span-5 space-y-8">
                    <div>
                        <span class="text-xs tracking-[0.3em] font-semibold text-studio-gold uppercase block mb-3">Flexible Booking Engine</span>
                        <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white mb-4">Book Your Session Instantly</h2>
                        <p class="text-studio-400 font-light text-sm leading-relaxed">
                            No complex contracts. Register your session dates with just a phone number, select your preferred photography niche, pick a slot, and secure your session booking.
                        </p>
                    </div>

                    <div class="space-y-4">
                        <div class="flex items-start gap-4">
                            <div class="w-10 h-10 rounded-xl bg-studio-900 border border-studio-800 flex items-center justify-center text-studio-gold flex-shrink-0">
                                <i class="fa-solid fa-mobile-screen-button"></i>
                            </div>
                            <div>
                                <h4 class="text-white font-bold text-sm">OTP-Free Fast Mobile Sign Up</h4>
                                <p class="text-xs text-studio-400 mt-1">Book your slots safely. Only phone confirmation and a validation step needed to verify bookings.</p>
                            </div>
                        </div>

                        <div class="flex items-start gap-4">
                            <div class="w-10 h-10 rounded-xl bg-studio-900 border border-studio-800 flex items-center justify-center text-studio-gold flex-shrink-0">
                                <i class="fa-solid fa-indian-rupee-sign"></i>
                            </div>
                            <div>
                                <h4 class="text-white font-bold text-sm">Pay After Selection</h4>
                                <p class="text-xs text-studio-400 mt-1">Pay booking advances seamlessly only after you sit down and curate the photo plan with Arvind.</p>
                            </div>
                        </div>

                        <div class="flex items-start gap-4">
                            <div class="w-10 h-10 rounded-xl bg-studio-900 border border-studio-800 flex items-center justify-center text-studio-gold flex-shrink-0">
                                <i class="fa-solid fa-arrows-rotate"></i>
                            </div>
                            <div>
                                <h4 class="text-white font-bold text-sm">Flexible Rescheduling</h4>
                                <p class="text-xs text-studio-400 mt-1">Weather issues or timeline delays? Re-schedule any session date with zero cancellation penalties up to 48 hours prior.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Right Live Multi-Step Form Block -->
                <div class="lg:col-span-7">
                    <div class="bg-studio-900 border border-studio-800 rounded-3xl p-6 sm:p-10 relative overflow-hidden shadow-2xl">
                        <!-- Visual background flare -->
                        <div class="absolute -top-16 -right-16 w-32 h-32 bg-studio-gold/10 rounded-full blur-3xl"></div>
                        
                        <!-- Booking Progress steps header -->
                        <div class="flex items-center justify-between pb-8 mb-8 border-b border-studio-800 text-xs">
                            <div class="flex items-center space-x-2" id="step-indicator-1">
                                <span class="step-num w-6 h-6 rounded-full bg-studio-gold text-studio-950 flex items-center justify-center font-bold">1</span>
                                <span class="font-semibold text-white">Contact Info</span>
                            </div>
                            <div class="h-[2px] flex-1 bg-studio-800 mx-3" id="step-line-1"></div>
                            <div class="flex items-center space-x-2 text-studio-500" id="step-indicator-2">
                                <span class="step-num w-6 h-6 rounded-full bg-studio-800 text-studio-400 flex items-center justify-center font-bold">2</span>
                                <span class="font-semibold">Niche & Slots</span>
                            </div>
                            <div class="h-[2px] flex-1 bg-studio-800 mx-3" id="step-line-2"></div>
                            <div class="flex items-center space-x-2 text-studio-500" id="step-indicator-3">
                                <span class="step-num w-6 h-6 rounded-full bg-studio-800 text-studio-400 flex items-center justify-center font-bold">3</span>
                                <span class="font-semibold">Confirmation</span>
                            </div>
                        </div>

                        <!-- BOOKING FORM STATE SWITCHER -->
                        <form id="booking-wizard-form" class="space-y-6">
                            
                            <!-- STEP 1: MOBILE & NAME REGISTRATION -->
                            <div id="booking-step-1" class="space-y-5">
                                <h3 class="text-lg font-serif font-semibold text-white mb-4">Let's verify your identity</h3>
                                <div>
                                    <label class="block text-xs font-semibold uppercase tracking-wider text-studio-400 mb-2">Your Full Name</label>
                                    <input type="text" id="book-name" required placeholder="John Doe" class="w-full bg-studio-950 border border-studio-800 hover:border-studio-700 focus:border-studio-gold text-white rounded-xl px-4 py-3 text-sm outline-none transition-all gold-border-glow">
                                </div>
                                <div>
                                    <label class="block text-xs font-semibold uppercase tracking-wider text-studio-400 mb-2">Mobile Number (For Verification)</label>
                                    <div class="relative">
                                        <span class="absolute left-4 top-1/2 -translate-y-1/2 text-sm text-studio-400 font-bold">+91</span>
                                        <input type="tel" id="book-phone" required pattern="[0-9]{10}" placeholder="9876543210" class="w-full bg-studio-950 border border-studio-800 hover:border-studio-700 focus:border-studio-gold text-white rounded-xl pl-14 pr-4 py-3 text-sm tracking-widest outline-none transition-all gold-border-glow">
                                    </div>
                                    <p class="text-[10px] text-studio-500 mt-2">A 10-digit mobile number is required to save and search your digital photography assets later.</p>
                                </div>
                                
                                <div class="pt-4">
                                    <button type="button" onclick="validateStep1()" class="w-full bg-gradient-to-r from-studio-gold to-studio-goldDark text-studio-950 font-bold py-3.5 rounded-xl hover:shadow-lg transition-all flex items-center justify-center gap-2">
                                        Proceed to Schedule <i class="fa-solid fa-arrow-right"></i>
                                    </button>
                                </div>
                            </div>

                            <!-- STEP 2: Niche, Date, & Time Slot selection -->
                            <div id="booking-step-2" class="hidden space-y-5">
                                <h3 class="text-lg font-serif font-semibold text-white mb-4">Choose Your Shoot Specifics</h3>
                                
                                <div class="grid grid-cols-2 gap-3">
                                    <div class="col-span-2 sm:col-span-1">
                                        <label class="block text-xs font-semibold uppercase tracking-wider text-studio-400 mb-2">Niche Selection</label>
                                        <select id="book-category" class="w-full bg-studio-950 border border-studio-800 hover:border-studio-700 focus:border-studio-gold text-white rounded-xl px-3 py-3 text-sm outline-none transition-all">
                                            <option value="Wedding & Candid">Wedding & Candid Event</option>
                                            <option value="Studio Portraiture">Studio Portraiture</option>
                                            <option value="Corporate Professional">Corporate Branding</option>
                                            <option value="Commercial E-Commerce">Commercial Product</option>
                                            <option value="Outdoor Cinematic Shoot">Outdoor Scenic Editorial</option>
                                        </select>
                                    </div>

                                    <div class="col-span-2 sm:col-span-1">
                                        <label class="block text-xs font-semibold uppercase tracking-wider text-studio-400 mb-2">Preferred Date</label>
                                        <input type="date" id="book-date" required class="w-full bg-studio-950 border border-studio-800 hover:border-studio-700 focus:border-studio-gold text-white rounded-xl px-3 py-3 text-sm outline-none transition-all">
                                    </div>
                                </div>

                                <div>
                                    <label class="block text-xs font-semibold uppercase tracking-wider text-studio-400 mb-2">Available Time Slot</label>
                                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-2" id="time-slots-container">
                                        <button type="button" class="slot-btn py-2.5 rounded-lg border border-studio-800 bg-studio-950 text-xs font-semibold hover:border-studio-gold transition-colors text-white" onclick="selectSlot(this, '09:00 AM - 12:00 PM')">09:00 AM</button>
                                        <button type="button" class="slot-btn py-2.5 rounded-lg border border-studio-800 bg-studio-950 text-xs font-semibold hover:border-studio-gold transition-colors text-white" onclick="selectSlot(this, '12:00 PM - 03:00 PM')">12:00 PM</button>
                                        <button type="button" class="slot-btn py-2.5 rounded-lg border border-studio-800 bg-studio-950 text-xs font-semibold hover:border-studio-gold transition-colors text-white" onclick="selectSlot(this, '03:00 PM - 06:00 PM')">03:00 PM</button>
                                        <button type="button" class="slot-btn py-2.5 rounded-lg border border-studio-800 bg-studio-950 text-xs font-semibold hover:border-studio-gold transition-colors text-white" onclick="selectSlot(this, '06:00 PM - 09:00 PM')">06:00 PM</button>
                                    </div>
                                    <input type="hidden" id="selected-slot" required value="">
                                </div>

                                <div class="flex gap-3 pt-4">
                                    <button type="button" onclick="goToStep(1)" class="flex-1 bg-studio-950 border border-studio-800 text-studio-300 font-bold py-3.5 rounded-xl hover:text-white transition-all">
                                        Back
                                    </button>
                                    <button type="button" onclick="validateStep2()" class="flex-1 bg-gradient-to-r from-studio-gold to-studio-goldDark text-studio-950 font-bold py-3.5 rounded-xl hover:shadow-lg transition-all flex items-center justify-center gap-2">
                                        Review Details <i class="fa-solid fa-arrow-right"></i>
                                    </button>
                                </div>
                            </div>

                            <!-- STEP 3: SUMMARY & FINAL SUBMIT -->
                            <div id="booking-step-3" class="hidden space-y-5">
                                <h3 class="text-lg font-serif font-semibold text-white mb-4">Verify Booking Summary</h3>
                                
                                <div class="bg-studio-950 border border-studio-800 rounded-2xl p-5 space-y-4">
                                    <div class="flex justify-between items-center text-xs">
                                        <span class="text-studio-500 uppercase tracking-wider font-semibold">Client Name</span>
                                        <span class="text-white font-bold" id="summary-name"></span>
                                    </div>
                                    <div class="flex justify-between items-center text-xs">
                                        <span class="text-studio-500 uppercase tracking-wider font-semibold">Verified Phone</span>
                                        <span class="text-white font-bold" id="summary-phone"></span>
                                    </div>
                                    <div class="flex justify-between items-center text-xs">
                                        <span class="text-studio-500 uppercase tracking-wider font-semibold">Service Shoot</span>
                                        <span class="text-studio-gold font-bold" id="summary-category"></span>
                                    </div>
                                    <div class="flex justify-between items-center text-xs">
                                        <span class="text-studio-500 uppercase tracking-wider font-semibold">Scheduled Date</span>
                                        <span class="text-white font-bold" id="summary-date"></span>
                                    </div>
                                    <div class="flex justify-between items-center text-xs">
                                        <span class="text-studio-500 uppercase tracking-wider font-semibold">Time Window</span>
                                        <span class="text-white font-bold" id="summary-slot"></span>
                                    </div>
                                </div>

                                <div class="flex gap-3 pt-4">
                                    <button type="button" onclick="goToStep(2)" class="flex-1 bg-studio-950 border border-studio-800 text-studio-300 font-bold py-3.5 rounded-xl hover:text-white transition-all">
                                        Back
                                    </button>
                                    <button type="button" onclick="submitBooking()" class="flex-1 bg-gradient-to-r from-studio-gold to-studio-goldDark text-studio-950 font-extrabold py-3.5 rounded-xl hover:shadow-lg hover:scale-[1.02] transition-all flex items-center justify-center gap-2">
                                        Confirm Booking <i class="fa-solid fa-check-double"></i>
                                    </button>
                                </div>
                            </div>

                        </form>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- Experience & Live Rating System Section -->
    <section id="reviews" class="py-24 border-t border-studio-900 relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                
                <!-- Rating System Form (Left Column) -->
                <div class="lg:col-span-5 bg-studio-900 border border-studio-800 rounded-3xl p-6 sm:p-10">
                    <span class="text-xs tracking-[0.3em] font-semibold text-studio-gold uppercase block mb-3">Live Feedback Terminal</span>
                    <h3 class="text-2xl font-serif font-bold text-white mb-2">Leave Your Studio Rating</h3>
                    <p class="text-xs text-studio-400 mb-6 leading-relaxed">
                        Have you recently worked with Arvind Kumar or our photography crew? Leave your honest experience score and dynamic reviews here.
                    </p>

                    <!-- Interactive Star Selection Grid -->
                    <div class="mb-6">
                        <label class="block text-xs font-semibold uppercase tracking-wider text-studio-400 mb-2">Select Star Score</label>
                        <div class="flex items-center gap-2" id="rating-stars-picker">
                            <button type="button" onclick="pickStarRating(1)" class="star-picker-btn text-2xl text-studio-800 hover:scale-110 transition-transform"><i class="fa-solid fa-star"></i></button>
                            <button type="button" onclick="pickStarRating(2)" class="star-picker-btn text-2xl text-studio-800 hover:scale-110 transition-transform"><i class="fa-solid fa-star"></i></button>
                            <button type="button" onclick="pickStarRating(3)" class="star-picker-btn text-2xl text-studio-800 hover:scale-110 transition-transform"><i class="fa-solid fa-star"></i></button>
                            <button type="button" onclick="pickStarRating(4)" class="star-picker-btn text-2xl text-studio-800 hover:scale-110 transition-transform"><i class="fa-solid fa-star"></i></button>
                            <button type="button" onclick="pickStarRating(5)" class="star-picker-btn text-2xl text-studio-800 hover:scale-110 transition-transform"><i class="fa-solid fa-star"></i></button>
                        </div>
                        <input type="hidden" id="selected-review-rating" value="0">
                    </div>

                    <!-- Client Inputs -->
                    <div class="space-y-4 mb-6">
                        <div>
                            <input type="text" id="review-author" placeholder="Your Name" class="w-full bg-studio-950 border border-studio-800 hover:border-studio-700 text-white rounded-xl px-4 py-3 text-xs outline-none focus:ring-1 focus:ring-studio-gold">
                        </div>
                        <div>
                            <textarea id="review-text" rows="3" placeholder="Describe your photoshoot experience..." class="w-full bg-studio-950 border border-studio-800 hover:border-studio-700 text-white rounded-xl px-4 py-3 text-xs outline-none focus:ring-1 focus:ring-studio-gold resize-none"></textarea>
                        </div>
                    </div>

                    <button type="button" onclick="submitReview()" class="w-full bg-studio-gold hover:bg-white text-studio-950 font-bold py-3 rounded-xl transition-all text-xs tracking-wider uppercase">
                        Post Live Experience Review
                    </button>
                </div>

                <!-- Live Feedbacks Feed (Right Column) -->
                <div class="lg:col-span-7">
                    <div class="flex items-center justify-between mb-8">
                        <div>
                            <h3 class="text-xl font-serif font-bold text-white">Client Testimonial Feed</h3>
                            <p class="text-xs text-studio-400 mt-1">Real reviews from our community members</p>
                        </div>
                        
                        <!-- Studio overall summary score -->
                        <div class="bg-studio-900 border border-studio-800 rounded-xl px-4 py-2.5 text-right flex items-center gap-3">
                            <div>
                                <span class="block text-sm font-bold text-white">4.9 / 5.0</span>
                                <span class="block text-[10px] text-studio-400">Studio Score</span>
                            </div>
                            <span class="w-8 h-8 rounded-full bg-studio-gold/10 text-studio-gold flex items-center justify-center">
                                <i class="fa-solid fa-star text-xs"></i>
                            </span>
                        </div>
                    </div>

                    <!-- Live reviews stream -->
                    <div class="space-y-4 max-h-[460px] overflow-y-auto pr-2" id="reviews-feed-container">
                        <!-- Dynamic Reviews go here -->
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-studio-950 border-t border-studio-900 py-16 text-studio-400 text-xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
                <!-- Brand Info -->
                <div class="space-y-4">
                    <a href="#hero" class="flex items-center space-x-3 group">
                        <div class="w-8 h-8 rounded-lg border border-studio-gold flex items-center justify-center bg-studio-900">
                            <i class="fa-solid fa-camera text-studio-gold text-sm"></i>
                        </div>
                        <span class="text-sm font-bold text-white tracking-widest uppercase">Arvind Digital</span>
                    </a>
                    <p class="text-studio-400 leading-relaxed font-light">
                        Premium destination photography, portraits and ultra high-definition videography solutions for your unforgettable journeys.
                    </p>
                </div>

                <!-- Quick Navigation links -->
                <div>
                    <h5 class="text-white font-semibold uppercase tracking-wider mb-4">Navigation</h5>
                    <ul class="space-y-2.5">
                        <li><a href="#about" class="hover:text-studio-gold transition-colors">Our Experience</a></li>
                        <li><a href="#portfolio" class="hover:text-studio-gold transition-colors">Curated Portfolio</a></li>
                        <li><a href="#portal" class="hover:text-studio-gold transition-colors">Client Photo Download</a></li>
                        <li><a href="#booking" class="hover:text-studio-gold transition-colors">Instant Appointment Booking</a></li>
                    </ul>
                </div>

                <!-- Support & Timings -->
                <div>
                    <h5 class="text-white font-semibold uppercase tracking-wider mb-4">Studio Timings</h5>
                    <ul class="space-y-2.5 font-light">
                        <li>Monday - Saturday: <span class="text-white font-medium">9:00 AM - 9:00 PM</span></li>
                        <li>Sunday Slots: <span class="text-white font-medium">By Booking Only</span></li>
                        <li>Primary Location: <span class="text-white font-medium">Connaught Place, New Delhi, India</span></li>
                    </ul>
                </div>

                <!-- Direct Contacts -->
                <div>
                    <h5 class="text-white font-semibold uppercase tracking-wider mb-4">Quick Contacts</h5>
                    <ul class="space-y-3">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-phone text-studio-gold mt-1"></i>
                            <div>
                                <span class="block text-white font-semibold">+91 93294 99934</span>
                                <span class="block text-white font-semibold">+91 93990 42647</span>
                            </div>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-envelope text-studio-gold"></i>
                            <span class="text-studio-300 break-all">kuldeep.bussiness05@gmail.com</span>
                        </li>
                        <li class="flex gap-2.5 pt-2">
                            <a href="#" class="w-8 h-8 rounded-full bg-studio-900 hover:bg-studio-gold hover:text-studio-950 flex items-center justify-center text-white transition-all"><i class="fa-brands fa-instagram"></i></a>
                            <a href="#" class="w-8 h-8 rounded-full bg-studio-900 hover:bg-studio-gold hover:text-studio-950 flex items-center justify-center text-white transition-all"><i class="fa-brands fa-facebook-f"></i></a>
                            <a href="#" class="w-8 h-8 rounded-full bg-studio-900 hover:bg-studio-gold hover:text-studio-950 flex items-center justify-center text-white transition-all"><i class="fa-brands fa-youtube"></i></a>
                        </li>
                    </ul>
                </div>
            </div>

            <!-- Legals -->
            <div class="pt-8 border-t border-studio-900 flex flex-col sm:flex-row items-center justify-between gap-4 text-studio-500">
                <p>&copy; 2026 Arvind Digital Imaging. All rights reserved.</p>
                <div class="flex gap-4">
                    <a href="#" class="hover:text-studio-400">Privacy Policy</a>
                    <span>&bull;</span>
                    <a href="#" class="hover:text-studio-400">Terms of Service</a>
                </div>
            </div>
        </div>
    </footer>

    <!-- Native JavaScript for Interactive Workflows -->
    <script>
        // In-memory Database / Session State Store
        const state = {
            bookings: [
                {
                    id: "BK-4912",
                    name: "Rahul Verma",
                    phone: "9876543210",
                    category: "Wedding & Candid",
                    date: "2026-10-14",
                    slot: "12:00 PM - 03:00 PM",
                    status: "Confirmed"
                },
                {
                    id: "BK-3029",
                    name: "Shreya Gupta",
                    phone: "9988776655",
                    category: "Studio Portraiture",
                    date: "2026-08-20",
                    slot: "03:00 PM - 06:00 PM",
                    status: "Confirmed"
                }
            ],
            reviews: [
                {
                    id: 1,
                    author: "Arjun Mehta",
                    stars: 5,
                    text: "Absolutely stunning wedding cinematic coverage. Arvind and his team made us feel incredibly comfortable during the candid shoots. Truly professional and premium delivery!",
                    date: "2 days ago"
                },
                {
                    id: 2,
                    author: "Meenakshi Rao",
                    stars: 5,
                    text: "Our studio headshots turned out brilliantly. The attention to light shaping and corporate color grading is top class. Very simple client download portal too!",
                    date: "1 week ago"
                },
                {
                    id: 3,
                    author: "Varun Malhotra",
                    stars: 4,
                    text: "Extremely creative vision. The high-speed action shots of our products came out highly realistic. The download links worked perfectly with mobile confirmation.",
                    date: "3 weeks ago"
                }
            ],
            // Preloaded downloadable customer galleries linked to mock mobile registrations
            vaultPhotos: [
                {
                    id: "IMG_9312_RAW",
                    title: "Royal Engagement Ceremonial - Selection High-Res",
                    phone: "9876543210",
                    resolution: "45.2 Megapixel (8256 x 5504)",
                    size: "24.5 MB",
                    imageUrl: "https://images.unsplash.com/photo-1511285560929-80b456fea0bc?auto=format&fit=crop&q=80&w=600"
                },
                {
                    id: "IMG_1204_PORTRAIT",
                    title: "Corporate Headshot Portfolio - Retouched Premium",
                    phone: "9988776655",
                    resolution: "30.1 Megapixel (6000 x 4000)",
                    size: "12.8 MB",
                    imageUrl: "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&q=80&w=600"
                },
                {
                    id: "IMG_4410_PRODUCT",
                    title: "E-Commerce Footwear Commercial Campaign",
                    phone: "9123456789",
                    resolution: "50.4 Megapixel (8688 x 5792)",
                    size: "38.2 MB",
                    imageUrl: "https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&q=80&w=600"
                }
            ],
            activeBookingStep: 1,
            selectedRating: 0
        };

        // Initialize Webpage logic on DOM load
        window.addEventListener('DOMContentLoaded', () => {
            renderReviews();
            renderVault();
            setupDropzone();
            setupHeaderScroll();
            setupMobileMenu();
        });

        // Toast alerts simulation
        function showToast(message, type = "success") {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            toast.className = `flex items-center gap-3 px-5 py-4 rounded-xl border text-xs font-semibold shadow-2xl transition-all duration-300 translate-y-2 opacity-0 pointer-events-auto max-w-sm ${
                type === 'success' 
                    ? 'bg-studio-900 border-studio-gold text-white' 
                    : 'bg-red-950 border-red-800 text-red-200'
            }`;
            
            const icon = type === 'success' 
                ? '<i class="fa-solid fa-circle-check text-studio-gold text-base"></i>' 
                : '<i class="fa-solid fa-circle-exclamation text-red-400 text-base"></i>';
                
            toast.innerHTML = `${icon} <span>${message}</span>`;
            container.appendChild(toast);

            // Trigger animation in
            setTimeout(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            }, 50);

            // Trigger animation out
            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-[-10px]');
                setTimeout(() => {
                    toast.remove();
                }, 300);
            }, 4500);
        }

        // Header Style Shift on scroll
        function setupHeaderScroll() {
            const header = document.getElementById('main-header');
            window.addEventListener('scroll', () => {
                if (window.scrollY > 50) {
                    header.classList.add('bg-studio-950/98', 'border-studio-900', 'shadow-xl');
                    header.classList.remove('bg-studio-950/90');
                } else {
                    header.classList.add('bg-studio-950/90');
                    header.classList.remove('bg-studio-950/98', 'border-studio-900', 'shadow-xl');
                }
            });
        }

        // Mobile Menu toggle mechanics
        function setupMobileMenu() {
            const btn = document.getElementById('mobile-menu-btn');
            const menu = document.getElementById('mobile-menu');
            btn.addEventListener('click', () => {
                menu.classList.toggle('hidden');
            });
            // Close mobile menu on click links
            const links = menu.querySelectorAll('a');
            links.forEach(l => {
                l.addEventListener('click', () => {
                    menu.classList.add('hidden');
                });
            });
        }

        // Portfolio Category Filter Engine
        function filterPortfolio(category) {
            // Update filter button styling
            const buttons = document.querySelectorAll('.portfolio-filter-btn');
            buttons.forEach(btn => {
                const filterAttr = btn.getAttribute('data-filter');
                if (filterAttr === category) {
                    btn.className = "portfolio-filter-btn px-5 py-2 text-xs font-semibold tracking-wider uppercase rounded-full bg-studio-gold text-studio-950 transition-all duration-300";
                } else {
                    btn.className = "portfolio-filter-btn px-5 py-2 text-xs font-semibold tracking-wider uppercase rounded-full bg-studio-900 text-studio-300 hover:text-white hover:bg-studio-800 transition-all duration-300";
                }
            });

            // Toggle items
            const items = document.querySelectorAll('.portfolio-item');
            items.forEach(item => {
                const itemCategory = item.getAttribute('data-category');
                if (category === 'all' || itemCategory === category) {
                    item.classList.remove('hidden');
                    // Add subtle scaling fade in animation
                    item.style.opacity = 0;
                    setTimeout(() => {
                        item.style.transition = 'opacity 0.4s ease';
                        item.style.opacity = 1;
                    }, 50);
                } else {
                    item.classList.add('hidden');
                }
            });
        }

        // --- MULTI-STEP APPOINTMENT BOOKING PROCESSOR ---
        function goToStep(step) {
            state.activeBookingStep = step;
            
            // Hide all step views
            document.getElementById('booking-step-1').classList.add('hidden');
            document.getElementById('booking-step-2').classList.add('hidden');
            document.getElementById('booking-step-3').classList.add('hidden');
            
            // Show target step view
            document.getElementById(`booking-step-${step}`).classList.remove('hidden');

            // Update header steps visual configuration
            updateStepHeaderIndicators(step);
        }

        function updateStepHeaderIndicators(activeStep) {
            for (let i = 1; i <= 3; i++) {
                const indicator = document.getElementById(`step-indicator-${i}`);
                const numBox = indicator.querySelector('.step-num');
                const label = indicator.querySelector('span:not(.step-num)');
                const line = document.getElementById(`step-line-${i}`);

                if (i < activeStep) {
                    // Completed Steps
                    numBox.className = "step-num w-6 h-6 rounded-full bg-studio-gold text-studio-950 flex items-center justify-center font-bold";
                    numBox.innerHTML = '<i class="fa-solid fa-check text-xs"></i>';
                    label.className = "font-semibold text-studio-gold";
                    if (line) line.className = "h-[2px] flex-1 bg-studio-gold mx-3";
                } else if (i === activeStep) {
                    // Current Step
                    numBox.className = "step-num w-6 h-6 rounded-full bg-studio-gold text-studio-950 flex items-center justify-center font-bold";
                    numBox.innerText = i;
                    label.className = "font-semibold text-white";
                    if (line) line.className = "h-[2px] flex-1 bg-studio-800 mx-3";
                } else {
                    // Incomplete Steps
                    numBox.className = "step-num w-6 h-6 rounded-full bg-studio-800 text-studio-400 flex items-center justify-center font-bold";
                    numBox.innerText = i;
                    label.className = "font-semibold text-studio-500";
                    if (line) line.className = "h-[2px] flex-1 bg-studio-800 mx-3";
                }
            }
        }

        function validateStep1() {
            const nameInput = document.getElementById('book-name');
            const phoneInput = document.getElementById('book-phone');

            if (!nameInput.value.trim()) {
                showToast("Please enter your name.", "error");
                nameInput.focus();
                return;
            }

            const cleanPhone = phoneInput.value.replace(/\D/g, "");
            if (cleanPhone.length !== 10) {
                showToast("Please provide a valid 10-digit mobile number.", "error");
                phoneInput.focus();
                return;
            }

            // Move to Step 2
            goToStep(2);
        }

        function selectSlot(buttonElement, timeText) {
            // Unselect previous
            const allBtns = document.querySelectorAll('.slot-btn');
            allBtns.forEach(btn => {
                btn.className = "slot-btn py-2.5 rounded-lg border border-studio-800 bg-studio-950 text-xs font-semibold hover:border-studio-gold transition-colors text-white";
            });

            // Highlight selected button
            buttonElement.className = "slot-btn py-2.5 rounded-lg border-2 border-studio-gold bg-studio-gold text-studio-950 text-xs font-bold transition-all transform scale-[1.03]";
            
            // Set dynamic value
            document.getElementById('selected-slot').value = timeText;
        }

        function validateStep2() {
            const categorySelect = document.getElementById('book-category');
            const dateInput = document.getElementById('book-date');
            const slotInput = document.getElementById('selected-slot');

            if (!dateInput.value) {
                showToast("Please select a session date.", "error");
                dateInput.focus();
                return;
            }

            // Date validation to prevent retro bookings
            const selectedDate = new Date(dateInput.value);
            const today = new Date();
            today.setHours(0,0,0,0);
            if (selectedDate < today) {
                showToast("Booking date must be in the future.", "error");
                return;
            }

            if (!slotInput.value) {
                showToast("Please select a preferred time slot.", "error");
                return;
            }

            // Populate summary card fields in Step 3
            document.getElementById('summary-name').innerText = document.getElementById('book-name').value;
            document.getElementById('summary-phone').innerText = "+91 " + document.getElementById('book-phone').value;
            document.getElementById('summary-category').innerText = categorySelect.value;
            document.getElementById('summary-date').innerText = dateInput.value;
            document.getElementById('summary-slot').innerText = slotInput.value;

            // Go to step 3 review stage
            goToStep(3);
        }

        function submitBooking() {
            const newBooking = {
                id: "BK-" + Math.floor(1000 + Math.random() * 9000),
                name: document.getElementById('book-name').value,
                phone: document.getElementById('book-phone').value,
                category: document.getElementById('book-category').value,
                date: document.getElementById('book-date').value,
                slot: document.getElementById('selected-slot').value,
                status: "Confirmed"
            };

            // Add mock entry to local state database
            state.bookings.unshift(newBooking);

            // Inform Client with professional visual feedback
            showToast(`Shoot session scheduled! ${newBooking.id} is confirmed.`, 'success');

            // Insert placeholder deliverables for the user's booking so they can see search results
            const placeholderShootFile = {
                id: "IMG_" + Math.floor(1000 + Math.random() * 9000) + "_SESSION",
                title: `${newBooking.category} Shoot Booking (${newBooking.id}) Preview Folder`,
                phone: newBooking.phone,
                resolution: "Dynamic Studio Format",
                size: "Pending Selection",
                imageUrl: "https://images.unsplash.com/photo-1452780212940-6f5c0d14d848?auto=format&fit=crop&q=80&w=600"
            };
            state.vaultPhotos.unshift(placeholderShootFile);

            // Re-render Client Vault component so the new file shows up instantly
            renderVault();

            // Clear wizard state and return back to beginning
            document.getElementById('booking-wizard-form').reset();
            const slotBtns = document.querySelectorAll('.slot-btn');
            slotBtns.forEach(btn => {
                btn.className = "slot-btn py-2.5 rounded-lg border border-studio-800 bg-studio-950 text-xs font-semibold hover:border-studio-gold transition-colors text-white";
            });
            document.getElementById('selected-slot').value = "";
            goToStep(1);

            // Smooth scroll client down to the asset portal so they inspect the auto-linked folder
            setTimeout(() => {
                document.getElementById('portal').scrollIntoView({ behavior: "smooth" });
                // Preset the mobile filter value so the newly created items show immediately
                document.getElementById('vault-search').value = newBooking.phone;
                renderVault(newBooking.phone);
            }, 1000);
        }


        // --- DYNAMIC PHOTO UPLOAD & DOWNLOAD SYSTEM ---
        function setupDropzone() {
            const dropZone = document.getElementById('drop-zone');
            const fileInput = document.getElementById('file-input');

            dropZone.addEventListener('click', () => fileInput.click());

            dropZone.addEventListener('dragover', (e) => {
                e.preventDefault();
                dropZone.className = "border-2 border-dashed border-studio-gold bg-studio-gold/5 rounded-xl p-8 text-center cursor-pointer transition-colors duration-300 relative group";
            });

            dropZone.addEventListener('dragleave', () => {
                dropZone.className = "border-2 border-dashed border-studio-800 hover:border-studio-gold/40 rounded-xl p-8 text-center cursor-pointer transition-colors duration-300 relative group";
            });

            dropZone.addEventListener('drop', (e) => {
                e.preventDefault();
                dropZone.className = "border-2 border-dashed border-studio-800 hover:border-studio-gold/40 rounded-xl p-8 text-center cursor-pointer transition-colors duration-300 relative group";
                
                const files = e.dataTransfer.files;
                if (files.length > 0) {
                    processMockUpload(files[0]);
                }
            });

            fileInput.addEventListener('change', (e) => {
                if (e.target.files.length > 0) {
                    processMockUpload(e.target.files[0]);
                }
            });
        }

        // Simulate secure, visually satisfying photo uploading steps
        function processMockUpload(file) {
            const statusBox = document.getElementById('upload-status-box');
            const filenameEl = document.getElementById('upload-filename');
            const progressPercent = document.getElementById('upload-percent');
            const progressBar = document.getElementById('upload-progress-bar');

            statusBox.classList.remove('hidden');
            filenameEl.innerText = file.name;
            
            let progress = 0;
            const interval = setInterval(() => {
                progress += 10;
                progressPercent.innerText = `${progress}%`;
                progressBar.style.width = `${progress}%`;

                if (progress >= 100) {
                    clearInterval(interval);
                    
                    // Add mock upload file metadata to the vault database in-memory
                    const uniqueId = "IMG_" + Math.floor(1000 + Math.random() * 9000) + "_CLIENT";
                    const newAsset = {
                        id: uniqueId,
                        title: `Uploaded: ${file.name}`,
                        phone: "9876543210", // Default to mock verified owner
                        resolution: "35.2 Megapixel (Custom Upload)",
                        size: (file.size / (1024 * 1024)).toFixed(1) + " MB",
                        imageUrl: URL.createObjectURL(file) // Load local object URL so they actually see their dynamic image!
                    };

                    state.vaultPhotos.unshift(newAsset);
                    showToast("Photo processed and encrypted successfully!", "success");
                    
                    // Reset upload progress UI
                    setTimeout(() => {
                        statusBox.classList.add('hidden');
                        progressBar.style.width = '0%';
                        progressPercent.innerText = '0%';
                    }, 1500);

                    // Re-render download list
                    renderVault();
                }
            }, 180);
        }

        // Search engine listener
        document.getElementById('vault-search').addEventListener('input', (e) => {
            renderVault(e.target.value.trim());
        });

        // Render download list based on search parameters
        function renderVault(searchKeyword = "") {
            const container = document.getElementById('delivery-vault-container');
            container.innerHTML = "";

            let listToDisplay = state.vaultPhotos;

            // Apply filter logic if query exists
            if (searchKeyword) {
                listToDisplay = state.vaultPhotos.filter(item => 
                    item.phone.includes(searchKeyword) || 
                    item.title.toLowerCase().includes(searchKeyword.toLowerCase()) ||
                    item.id.toLowerCase().includes(searchKeyword.toLowerCase())
                );
            }

            if (listToDisplay.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-12 border border-dashed border-studio-800 rounded-xl">
                        <i class="fa-regular fa-folder-open text-studio-600 text-3xl mb-3"></i>
                        <p class="text-xs text-studio-400 font-semibold">No assets found</p>
                        <p class="text-[10px] text-studio-500 mt-1">Try entering '+91 9876543210' or search 'IMG'</p>
                    </div>
                `;
                return;
            }

            listToDisplay.forEach(item => {
                const itemCard = document.createElement('div');
                itemCard.className = "bg-studio-950 border border-studio-800/80 hover:border-studio-gold/20 rounded-xl p-4 flex gap-4 items-center justify-between transition-colors";
                
                itemCard.innerHTML = `
                    <div class="flex items-center gap-3 overflow-hidden">
                        <div class="w-14 h-14 rounded-lg overflow-hidden bg-studio-900 border border-studio-800 flex-shrink-0 relative group">
                            <img src="${item.imageUrl}" alt="preview" class="w-full h-full object-cover">
                            <div class="absolute inset-0 bg-black/60 opacity-0 group-hover:opacity-100 flex items-center justify-center transition-opacity">
                                <i class="fa-solid fa-expand text-[10px] text-white"></i>
                            </div>
                        </div>
                        <div class="overflow-hidden">
                            <h5 class="text-xs font-bold text-white truncate max-w-[210px] sm:max-w-xs" title="${item.title}">${item.title}</h5>
                            <span class="block text-[10px] text-studio-400 mt-1">Owner Mobile: +91 ${item.phone}</span>
                            <span class="inline-flex gap-2 text-[9px] text-studio-500 mt-0.5 uppercase tracking-wider">
                                <span>${item.resolution}</span>
                                <span>&bull;</span>
                                <span class="font-bold text-studio-gold">${item.size}</span>
                            </span>
                        </div>
                    </div>

                    <button onclick="triggerFileDownload('${item.title}', '${item.imageUrl}')" class="px-4 py-2.5 rounded-lg bg-studio-900 hover:bg-studio-gold hover:text-studio-950 text-studio-300 font-bold text-xs flex items-center justify-center gap-1.5 transition-all flex-shrink-0">
                        <i class="fa-solid fa-arrow-down-to-bracket"></i> <span class="hidden sm:inline">Download</span>
                    </button>
                `;
                container.appendChild(itemCard);
            });
        }

        // Simulates actual file downloading safely
        function triggerFileDownload(fileName, imageUrl) {
            showToast(`Generating high-definition link...`, 'success');
            
            setTimeout(() => {
                const a = document.createElement('a');
                a.href = imageUrl;
                a.download = fileName.replace(/\s+/g, '_') + "_HD.jpg";
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                showToast(`Downloaded successfully!`, 'success');
            }, 800);
        }


        // --- LIVE EXPERIENCES & RATING FORM ---
        function pickStarRating(rating) {
            state.selectedRating = rating;
            document.getElementById('selected-review-rating').value = rating;

            const stars = document.querySelectorAll('.star-picker-btn');
            stars.forEach((star, index) => {
                if (index < rating) {
                    star.className = "star-picker-btn text-2xl text-studio-gold hover:scale-110 transition-transform";
                } else {
                    star.className = "star-picker-btn text-2xl text-studio-800 hover:scale-110 transition-transform";
                }
            });
        }

        function renderReviews() {
            const container = document.getElementById('reviews-feed-container');
            container.innerHTML = "";

            state.reviews.forEach(review => {
                let starsMarkup = "";
                for (let i = 1; i <= 5; i++) {
                    if (i <= review.stars) {
                        starsMarkup += '<i class="fa-solid fa-star text-studio-gold"></i>';
                    } else {
                        starsMarkup += '<i class="fa-solid fa-star text-studio-800"></i>';
                    }
                }

                const card = document.createElement('div');
                card.className = "bg-studio-900/40 border border-studio-800/80 rounded-2xl p-5 space-y-3 hover:border-studio-gold/10 transition-colors";
                card.innerHTML = `
                    <div class="flex items-center justify-between">
                        <div>
                            <h5 class="text-xs font-bold text-white tracking-wide">${review.author}</h5>
                            <span class="text-[9px] text-studio-500 block mt-0.5">Verified Client &bull; ${review.date}</span>
                        </div>
                        <div class="flex items-center gap-1.5 text-xs">
                            ${starsMarkup}
                        </div>
                    </div>
                    <p class="text-xs text-studio-300 leading-relaxed font-light">
                        "${review.text}"
                    </p>
                `;
                container.appendChild(card);
            });
        }

        function submitReview() {
            const authorInput = document.getElementById('review-author');
            const textInput = document.getElementById('review-text');
            const starsRating = state.selectedRating;

            if (!authorInput.value.trim()) {
                showToast("Please enter your name.", "error");
                authorInput.focus();
                return;
            }

            if (starsRating === 0) {
                showToast("Please select a star rating.", "error");
                return;
            }

            if (!textInput.value.trim()) {
                showToast("Please detail your review experience.", "error");
                textInput.focus();
                return;
            }

            const newReview = {
                id: state.reviews.length + 1,
                author: authorInput.value,
                stars: starsRating,
                text: textInput.value,
                date: "Just now"
            };

            // Post to list
            state.reviews.unshift(newReview);
            showToast("Testimonial posted live to studio feed!", "success");

            // Reset Form Fields
            authorInput.value = "";
            textInput.value = "";
            pickStarRating(0);

            // Re-render Testimonial section
            renderReviews();
        }
    </script>
</body>
</html>
