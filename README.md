<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>loltimur24 | Free AI Video Generator</title>
    
    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;700&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Puter.js -->
    <script src="https://js.puter.com/v2/"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Outfit', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            500: '#0ea5e9',
                            600: '#0284c7',
                            900: '#0c4a6e',
                        },
                        accent: {
                            purple: '#8b5cf6',
                            pink: '#ec4899'
                        }
                    },
                    animation: {
                        'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                        'spin-slow': 'spin 3s linear infinite',
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom Utilities */
        .glass-panel {
            background: rgba(255, 255, 255, 0.7);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.3);
        }
        
        .gradient-text {
            background: linear-gradient(to right, #4f46e5, #9333ea, #db2777);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .loader {
            border: 4px solid #f3f3f3;
            border-top: 4px solid #8b5cf6;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        /* Range Slider Styling */
        input[type=range] {
            -webkit-appearance: none; 
            background: transparent; 
        }
        
        input[type=range]::-webkit-slider-thumb {
            -webkit-appearance: none;
            height: 20px;
            width: 20px;
            border-radius: 50%;
            background: #8b5cf6;
            cursor: pointer;
            margin-top: -8px; 
            box-shadow: 0 0 10px rgba(139, 92, 246, 0.5);
        }

        input[type=range]::-webkit-slider-runnable-track {
            width: 100%;
            height: 4px;
            cursor: pointer;
            background: #e5e7eb;
            border-radius: 2px;
        }
    </style>
</head>
<body class="font-sans text-slate-800 bg-slate-50 antialiased selection:bg-purple-200 selection:text-purple-900">

    <!-- Navigation -->
    <nav class="fixed w-full z-50 glass-panel shadow-sm transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex-shrink-0 flex items-center gap-2 cursor-pointer" onclick="window.scrollTo(0,0)">
                    <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-indigo-500 to-pink-500 flex items-center justify-center text-white font-bold">L</div>
                    <span class="font-bold text-xl tracking-tight text-slate-900">loltimur24</span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#features" class="text-slate-600 hover:text-indigo-600 font-medium transition">Features</a>
                    <a href="#how-it-works" class="text-slate-600 hover:text-indigo-600 font-medium transition">How It Works</a>
                    <a href="#about" class="text-slate-600 hover:text-indigo-600 font-medium transition">About</a>
                    <a href="#contact" class="text-slate-600 hover:text-indigo-600 font-medium transition">Contact</a>
                </div>
                <div class="md:hidden">
                    <button id="mobile-menu-btn" class="text-slate-600 hover:text-slate-900 focus:outline-none">
                        <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>
                </div>
            </div>
        </div>
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-slate-100">
            <a href="#features" class="block py-3 px-4 text-slate-600 hover:bg-slate-50">Features</a>
            <a href="#how-it-works" class="block py-3 px-4 text-slate-600 hover:bg-slate-50">How It Works</a>
            <a href="#about" class="block py-3 px-4 text-slate-600 hover:bg-slate-50">About</a>
            <a href="#contact" class="block py-3 px-4 text-slate-600 hover:bg-slate-50">Contact</a>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="relative pt-32 pb-20 lg:pt-40 lg:pb-28 overflow-hidden">
        <div class="absolute inset-0 -z-10">
            <div class="absolute top-0 left-1/2 -translate-x-1/2 w-[1000px] h-[500px] bg-purple-200 rounded-full blur-3xl opacity-30 mix-blend-multiply animate-pulse-slow"></div>
            <div class="absolute bottom-0 right-0 w-[800px] h-[600px] bg-pink-200 rounded-full blur-3xl opacity-30 mix-blend-multiply"></div>
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <h1 class="text-5xl md:text-7xl font-bold tracking-tight mb-6">
                Create AI Videos <br>
                <span class="gradient-text">Instantly – Free & Easy.</span>
            </h1>
            <p class="mt-4 text-xl text-slate-600 max-w-2xl mx-auto mb-10">
                Turn text or images into stunning videos using AI — no signup, no payment. Powered by next-gen models like Sora-2.
            </p>
            <div class="flex justify-center gap-4">
                <a href="#generator" class="px-8 py-4 rounded-full bg-gradient-to-r from-indigo-600 to-purple-600 text-white font-semibold text-lg shadow-lg hover:shadow-xl hover:scale-105 transition transform duration-200">
                    Generate Your Video Now
                </a>
            </div>
        </div>
    </section>

    <!-- Generator Section -->
    <section id="generator" class="py-16 bg-white relative">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="bg-slate-50 rounded-3xl shadow-2xl overflow-hidden border border-slate-200">
                <div class="grid grid-cols-1 lg:grid-cols-2">
                    
                    <!-- Controls -->
                    <div class="p-8 lg:p-10 space-y-6">
                        <h2 class="text-2xl font-bold text-slate-900">Create New Video</h2>
                        
                        <!-- Prompt Input -->
                        <div>
                            <label class="block text-sm font-medium text-slate-700 mb-2">Video Prompt</label>
                            <textarea id="promptInput" rows="4" class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-purple-500 focus:border-transparent transition resize-none bg-white" placeholder="Describe your video... e.g., A cyberpunk city in rain, neon lights, cinematic 4k"></textarea>
                        </div>

                        <!-- Image Upload -->
                        <div>
                            <label class="block text-sm font-medium text-slate-700 mb-2">Optional Image Reference</label>
                            <div class="relative border-2 border-dashed border-slate-300 rounded-xl p-6 hover:bg-slate-100 transition cursor-pointer text-center" id="dropZone">
                                <input type="file" id="imageInput" accept="image/*" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer">
                                <div id="uploadPlaceholder">
                                    <svg class="mx-auto h-10 w-10 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                                    <p class="mt-1 text-sm text-slate-500">Click to upload or drag image here</p>
                                </div>
                                <img id="imagePreview" class="hidden max-h-32 mx-auto rounded-lg shadow-sm object-contain" />
                            </div>
                        </div>

                        <!-- Settings Grid -->
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            <!-- Style Select -->
                            <div>
                                <label class="block text-sm font-medium text-slate-700 mb-2">Style</label>
                                <div class="relative">
                                    <select id="styleSelect" class="w-full pl-4 pr-10 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-purple-500 bg-white appearance-none cursor-pointer">
                                        <option value="cinematic">Cinematic (Sora-2)</option>
                                        <option value="animation">3D Animation</option>
                                        <option value="cartoon">Cartoon / Anime</option>
                                        <option value="realistic">Photorealistic</option>
                                    </select>
                                    <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center px-4 text-slate-500">
                                        <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                                    </div>
                                </div>
                            </div>

                            <!-- Duration Slider -->
                            <div>
                                <label class="block text-sm font-medium text-slate-700 mb-2">Duration: <span id="durationValue" class="text-purple-600 font-bold">10s</span></label>
                                <input type="range" id="durationSlider" min="5" max="60" value="10" step="5" class="w-full h-2 bg-slate-200 rounded-lg appearance-none cursor-pointer">
                                <div class="flex justify-between text-xs text-slate-400 mt-1">
                                    <span>5s</span>
                                    <span>60s</span>
                                </div>
                            </div>
                        </div>

                        <!-- Generate Button -->
                        <button id="generateBtn" class="w-full py-4 rounded-xl bg-gradient-to-r from-indigo-600 to-purple-600 text-white font-bold text-lg shadow-lg hover:shadow-indigo-500/30 transition transform active:scale-95 flex justify-center items-center gap-2">
                            <span>✨ Generate Video</span>
                        </button>
                        <p class="text-xs text-center text-slate-400 mt-2">Powered by Puter.js & Advanced AI Models</p>
                    </div>

                    <!-- Preview Area -->
                    <div class="bg-slate-900 p-8 lg:p-10 flex flex-col items-center justify-center min-h-[400px] relative">
                        
                        <!-- Initial State -->
                        <div id="previewPlaceholder" class="text-center">
                            <div class="w-20 h-20 bg-slate-800 rounded-full flex items-center justify-center mx-auto mb-4">
                                <svg class="w-10 h-10 text-slate-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                            </div>
                            <p class="text-slate-400 font-medium">Your video preview will appear here</p>
                        </div>

                        <!-- Loading State -->
                        <div id="loadingState" class="hidden text-center">
                            <div class="loader mx-auto mb-4"></div>
                            <p class="text-white font-medium animate-pulse">AI is dreaming up your video...</p>
                            <p class="text-slate-500 text-sm mt-2">This may take a few seconds</p>
                        </div>

                        <!-- Video Result -->
                        <div id="videoResult" class="hidden w-full h-full flex flex-col items-center">
                            <div class="relative w-full aspect-video bg-black rounded-lg overflow-hidden shadow-2xl ring-1 ring-white/10">
                                <video id="generatedVideo" controls class="w-full h-full object-cover">
                                    <source src="" type="video/mp4">
                                    Your browser does not support the video tag.
                                </video>
                            </div>
                            <div class="mt-6 flex gap-4 w-full">
                                <button id="downloadBtn" class="flex-1 py-3 bg-white text-slate-900 font-bold rounded-lg hover:bg-slate-100 transition flex justify-center items-center gap-2">
                                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path></svg>
                                    Download Video
                                </button>
                                <button onclick="document.getElementById('generator').scrollIntoView()" class="px-6 py-3 bg-slate-800 text-white font-medium rounded-lg hover:bg-slate-700 transition">
                                    New
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-slate-900">Why Choose loltimur24?</h2>
                <p class="mt-4 text-slate-600">Professional grade AI video generation accessible to everyone.</p>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <!-- Feature 1 -->
                <div class="bg-white p-6 rounded-2xl shadow-sm hover:shadow-md transition">
                    <div class="w-12 h-12 bg-indigo-100 rounded-lg flex items-center justify-center mb-4 text-indigo-600">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 mb-2">AI-Powered</h3>
                    <p class="text-slate-600">Utilizing advanced deep learning models to interpret your text prompts accurately.</p>
                </div>
                <!-- Feature 2 -->
                <div class="bg-white p-6 rounded-2xl shadow-sm hover:shadow-md transition">
                    <div class="w-12 h-12 bg-pink-100 rounded-lg flex items-center justify-center mb-4 text-pink-600">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 mb-2">Free to Use</h3>
                    <p class="text-slate-600">No credit cards, no subscriptions. Generate as many videos as you need for free.</p>
                </div>
                <!-- Feature 3 -->
                <div class="bg-white p-6 rounded-2xl shadow-sm hover:shadow-md transition">
                    <div class="w-12 h-12 bg-purple-100 rounded-lg flex items-center justify-center mb-4 text-purple-600">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 mb-2">Fast & Easy</h3>
                    <p class="text-slate-600">From prompt to playback in seconds. An intuitive interface designed for speed.</p>
                </div>
                <!-- Feature 4 -->
                <div class="bg-white p-6 rounded-2xl shadow-sm hover:shadow-md transition">
                    <div class="w-12 h-12 bg-blue-100 rounded-lg flex items-center justify-center mb-4 text-blue-600">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 mb-2">Multiple Styles</h3>
                    <p class="text-slate-600">Switch between Cinematic, Anime, 3D, and Realistic styles with a single click.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- How It Works -->
    <section id="how-it-works" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-slate-900">How It Works</h2>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 relative">
                <!-- Connecting Line (Desktop) -->
                <div class="hidden md:block absolute top-12 left-0 w-full h-0.5 bg-slate-100 -z-10"></div>
                
                <!-- Step 1 -->
                <div class="text-center bg-white p-4">
                    <div class="w-24 h-24 mx-auto bg-white border-4 border-indigo-100 rounded-full flex items-center justify-center text-3xl font-bold text-indigo-600 shadow-sm mb-6">1</div>
                    <h3 class="text-xl font-bold mb-2">Enter Prompt</h3>
                    <p class="text-slate-600">Type your idea or upload an image to g
