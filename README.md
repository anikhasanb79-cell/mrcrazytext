#<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mr Crazy Text | Official Website</title>
    <!-- Tailwind CSS CDN for fast loading and modern styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Space Grotesk for a modern, tech/creative vibe -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Space Grotesk', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            neon: '#00ffcc',
                            purple: '#8b5cf6',
                            dark: '#0f172a',
                            card: '#1e293b'
                        }
                    }
                }
            }
        }
    </script>
    <style>
        .neon-glow:hover {
            box-shadow: 0 0 15px rgba(0, 255, 204, 0.6);
        }
    </style>
</head>
<body class="bg-brand-dark text-slate-100 font-sans antialiased">

    <!-- Header / Navigation -->
    <header class="fixed top-0 left-0 w-full z-50 bg-brand-dark/80 backdrop-blur-md border-b border-slate-800">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <a href="#" class="font-display font-bold text-xl tracking-wider text-transparent bg-clip-text bg-gradient-to-r from-brand-neon to-brand-purple">
                MR CRAZY TEXT
            </a>
            <nav class="hidden md:flex space-x-8 text-sm font-medium text-slate-400">
                <a href="#about" class="hover:text-brand-neon transition">About</a>
                <a href="#videos" class="hover:text-brand-neon transition">Videos</a>
                <a href="#community" class="hover:text-brand-neon transition">Community</a>
                <a href="#contact" class="hover:text-brand-neon transition">Contact</a>
            </nav>
            <div>
                <a href="https://youtube.com" target="_blank" class="bg-red-600 hover:bg-red-700 text-white font-medium text-sm px-4 py-2 rounded-full transition shadow-lg flex items-center gap-2">
                    <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>
                    Subscribe
                </a>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="pt-32 pb-20 md:pt-40 md:pb-32 max-w-5xl mx-auto px-4 text-center relative overflow-hidden">
        <div class="absolute inset-0 bg-gradient-to-tr from-brand-purple/10 to-brand-neon/10 blur-3xl -z-10 rounded-full w-96 h-96 mx-auto my-auto"></div>
        
        <span class="inline-block px-3 py-1 rounded-full bg-slate-800 text-brand-neon text-xs font-semibold tracking-wider uppercase mb-4 border border-slate-700">
            Welcome to the Crazy Side of Text
        </span>
        <h1 class="font-display font-bold text-4xl sm:text-6xl lg:text-7xl tracking-tight mb-6">
            Where Stories & <br class="hidden sm:inline">
            <span class="text-transparent bg-clip-text bg-gradient-to-r from-brand-neon via-sky-400 to-brand-purple">MR CRAZY TEXT</span>
        </h1>
        <p class="text-slate-400 text-lg sm:text-xl max-w-2xl mx-auto mb-10 font-light leading-relaxed">
            Mr crazy text. Join the community and never look at text the same way again.
        </p>
        <div class="flex flex-col sm:flex-row justify-center items-center gap-4">
            <a href="#videos" class="w-full sm:w-auto bg-gradient-to-r from-brand-neon to-sky-400 text-brand-dark font-semibold px-8 py-3 rounded-xl transition transform hover:-translate-y-0.5 neon-glow text-center">
                Watch Latest Videos
            </a>
            <a href="#community" class="w-full sm:w-auto bg-slate-800 hover:bg-slate-700 text-white font-medium px-8 py-3 rounded-xl transition border border-slate-700 text-center">
                Join the Discord
            </a>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 bg-slate-900/50 border-y border-slate-800/60">
        <div class="max-w-4xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
            <div>
                <h2 class="font-display font-bold text-3xl mb-4 text-white">About Mr Crazy Text</h2>
                <div class="w-12 h-1 bg-brand-neon mb-6 rounded-full"></div>
                <p class="text-slate-400 mb-4 leading-relaxed">
                    Hey! I'm the creator behind <strong>Mr Crazy Text</strong>. This channel is dedicated to crafting highly engaging, character-driven text stories, emotional dialogues, and entertaining script concepts that keep you hooked from the very first message.
                </p>
                <p class="text-slate-400 leading-relaxed">
                   
                </p>
            </div>
            <div class="bg-gradient-to-br from-brand-card to-slate-800 p-8 rounded-2xl border border-slate-700/50 shadow-xl text-center">
                <div class="w-20 h-20 bg-brand-neon/10 text-brand-neon rounded-full flex items-center justify-center mx-auto mb-4 text-3xl font-display font-bold">
                    MCT
                </div>
                <h3 class="text-xl font-bold mb-1">Mr Crazy Text</h3>
                <p class="text-xs text-brand-neon tracking-widest uppercase mb-6">Content Creator</p>
                <div class="grid grid-cols-2 gap-4 border-t border-slate-700/60 pt-6">
                    <div>
                        <div class="text-2xl font-bold text-white">37K+</div>
                        <div class="text-xs text-slate-500 uppercase tracking-wider">Subscribers</div>
                    </div>
                    <div>
                        <div class="text-2xl font-bold text-white">13M+</div>
                        <div class="text-xs text-slate-500 uppercase tracking-wider">Total Views</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Videos Section -->
    <section id="videos" class="py-20 max-w-6xl mx-auto px-4">
        <div class="text-center mb-12">
            <h2 class="font-display font-bold text-3xl mb-2">Featured Content</h2>
            <p class="text-slate-400">Check out some of the crowd favorites on the channel</p>
        </div>
        
        <!-- Video Grid Placeholder (https://youtu.be/b5W13wXhtZM?si=3nuUIgwe4NRKooiC) -->
        <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <!-- Video Card 1 -->
            <div class="bg-brand-card rounded-xl overflow-hidden border border-slate-800 group hover:border-slate-700 transition">
                <div class="aspect-video bg-slate-800 relative flex items-center justify-center group-hover:opacity-90 transition">
                    <span class="text-slate-500 text-sm">[ Video Thumbnail 1 ]</span>
                    <div class="absolute inset-0 bg-brand-dark/40 opacity-0 group-hover:opacity-100 transition flex items-center justify-center">
                        <div class="w-12 h-12 bg-brand-neon text-brand-dark rounded-full flex items-center justify-center font-bold pl-1">▶</div>
                    </div>
                </div>
                <div class="p-5">
                    <h3 class="font-semibold text-white group-hover:text-brand-neon transition mb-2">When an Unexpected Text Changes Everything...</h3>
                    <p class="text-slate-400 text-sm line-clamp-2"> QNA MR CRAZY TEXT.</p>
                </div>
            </div>

            <!-- Video Card 2 -->
            <div class="bg-brand-card rounded-xl overflow-hidden border border-slate-800 group hover:border-slate-700 transition">
                <div class="aspect-video bg-slate-800 relative flex items-center justify-center group-hover:opacity-90 transition">
                    <span class="text-slate-500 text-sm">[ Video Thumbnail 2 ]</span>
                    <div class="absolute inset-0 bg-brand-dark/40 opacity-0 group-hover:opacity-100 transition flex items-center justify-center">
                        <div class="w-12 h-12 bg-brand-neon text-brand-dark rounded-full flex items-center justify-center font-bold pl-1">▶</div>
                    </div>
                </div>
                <div class="p-5">
                    <h3 class="font-semibold text-white group-hover:text-brand-neon transition mb-2">The Ultimate Midnight Conversation</h3>
                    <p class="text-slate-400 text-sm line-clamp-2">.</p>
                </div>
            </div>

            <!-- Video Card 3 -->
            <div class="bg-brand-card rounded-xl overflow-hidden border border-slate-800 group hover:border-slate-700 transition">
                <div class="aspect-video bg-slate-800 relative flex items-center justify-center group-hover:opacity-90 transition">
                    <span class="text-slate-500 text-sm">[ Video Thumbnail 3 ]</span>
                    <div class="absolute inset-0 bg-brand-dark/40 opacity-0 group-hover:opacity-100 transition flex items-center justify-center">
                        <div class="w-12 h-12 bg-brand-neon text-brand-dark rounded-full flex items-center justify-center font-bold pl-1">▶</div>
                    </div>
                </div>
                <div class="p-5">
                    <h3 class="font-semibold text-white group-hover:text-brand-neon transition mb-2">Top 5 Insane Chat Stories You Need To See</h3>
                    <p class="text-slate-400 text-sm line-clamp-2">.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Community Banner -->
    <section id="community" class="py-16 bg-gradient-to-r from-purple-900/40 to-slate-900 border-t border-slate-800">
        <div class="max-w-4xl mx-auto px-4 text-center">
            <h2 class="font-display font-bold text-3xl mb-4">Join the Inner Circle</h2>
            <p class="text-slate-300 max-w-xl mx-auto mb-6">Get early access to video scripts, vote on upcoming story themes, and interact directly with me and fellow fans!</p>
            <div class="flex justify-center gap-4">
                <a href="#" class="bg-indigo-600 hover:bg-indigo-700 text-white font-medium px-6 py-2.5 rounded-lg transition">Discord</a>
                <a href="#" class="bg-gradient-to-r from-pink-500 to-purple-600 hover:opacity-90 text-white font-medium px-6 py-2.5 rounded-lg transition">Instagram</a>
            </div>
        </div>
    </section>

    <!-- Contact Form Section -->
    <section id="contact" class="py-20 max-w-xl mx-auto px-4">
        <div class="text-center mb-10">
            <h2 class="font-display font-bold text-3xl mb-2">Get In Touch</h2>
            <p class="text-slate-400 text-sm">For business inquiries, sponsorships, or script collaborations.</p>
        </div>
        <form action="#" method="POST" class="space-y-4">
            <div>
                <label class="block text-xs uppercase tracking-wider text-slate-400 font-semibold mb-2">Name</label>
                <input type="text" required class="w-full bg-brand-card border border-slate-700 rounded-lg px-4 py-3 text-white focus:outline-none focus:border-brand-neon transition">
            </div>
            <div>
                <label class="block text-xs uppercase tracking-wider text-slate-400 font-semibold mb-2">Email</label>
                <input type="email" required class="w-full bg-brand-card border border-slate-700 rounded-lg px-4 py-3 text-white focus:outline-none focus:border-brand-neon transition">
            </div>
            <div>
                <label class="block text-xs uppercase tracking-wider text-slate-400 font-semibold mb-2">Message</label>
                <textarea rows="4" required class="w-full bg-brand-card border border-slate-700 rounded-lg px-4 py-3 text-white focus:outline-none focus:border-brand-neon transition"></textarea>
            </div>
            <button type="submit" class="w-full bg-slate-100 hover:bg-white text-brand-dark font-semibold py-3 rounded-lg transition">
                Send Message
            </button>
        </form>
    </section>

    <!-- Footer -->
    <footer class="border-t border-slate-800 bg-slate-950 py-8 text-center text-xs text-slate-500">
        <p>&copy; 2026 Mr Crazy Text. All rights reserved.</p>
    </footer>

</body>
</html>
