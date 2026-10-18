Welcome to the Carls-net wiki!
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Carls Net - Short Video App</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <!-- Inter Font -->
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap">
  
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              cyan: '#00f2fe',
              pink: '#ff0050',
              dark: '#121212',
              card: '#1e1e1e',
            }
          },
          keyframes: {
            discSpin: {
              '0%': { transform: 'rotate(0deg)' },
              '100%': { transform: 'rotate(360deg)' }
            },
            heartPop: {
              '0%': { transform: 'scale(0) rotate(-15deg)', opacity: '0' },
              '50%': { transform: 'scale(1.3) rotate(0deg)', opacity: '0.9' },
              '100%': { transform: 'scale(1) rotate(12deg)', opacity: '0' }
            },
            slideUp: {
              '0%': { transform: 'translateY(100%)' },
              '100%': { transform: 'translateY(0)' }
            }
          },
          animation: {
            'disc-spin': 'discSpin 3s linear infinite',
            'heart-pop': 'heartPop 0.8s ease-out forwards',
            'slide-up': 'slideUp 0.3s ease-out forwards'
          }
        }
      }
    }
  </script>

  <style>
    /* Custom Scrollbar and Snap Styles */
    body {
      background-color: #000;
      color: #fff;
      font-family: 'Inter', sans-serif;
      overflow: hidden;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    .video-feed {
      scroll-snap-type: y mandatory;
      overflow-y: scroll;
      height: 100vh;
      scrollbar-width: none; /* Firefox */
      -ms-overflow-style: none;  /* IE and Edge */
    }

    .video-feed::-webkit-scrollbar {
      display: none; /* Chrome, Safari, Opera */
    }

    .video-card {
      scroll-snap-align: start;
      scroll-snap-stop: always;
      height: 100vh;
      position: relative;
    }

    /* Custom Gradient Overlays */
    .gradient-overlay-bottom {
      background: linear-gradient(to top, rgba(0,0,0,0.85) 0%, rgba(0,0,0,0.4) 40%, rgba(0,0,0,0) 100%);
    }

    .gradient-overlay-top {
      background: linear-gradient(to bottom, rgba(0,0,0,0.6) 0%, rgba(0,0,0,0) 100%);
    }

    /* Pulse effect on interactive icons */
    .icon-btn:active {
      transform: scale(0.85);
      transition: transform 0.1s ease;
    }

    /* Glassmorphism effects */
    .glass-panel {
      background: rgba(22, 22, 22, 0.85);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-top: 1px solid rgba(255, 255, 255, 0.1);
    }

    /* Floating Heart Effect Canvas Overlay */
    .heart-effect {
      position: absolute;
      pointer-events: none;
      z-index: 40;
    }
  </style>
</head>
<body class="bg-black text-white antialiased flex justify-center">

  <!-- Main Container (Mobile Frame on Desktop) -->
  <div class="relative w-full max-w-md h-screen bg-brand-dark flex flex-col overflow-hidden shadow-2xl border-x border-gray-800">

    <!-- Toast Notification -->
    <div id="toast" class="fixed top-16 left-1/2 transform -translate-x-1/2 bg-gray-900 border border-brand-cyan/40 text-white text-xs px-4 py-2.5 rounded-full shadow-lg z-50 transition-all duration-300 opacity-0 pointer-events-none flex items-center gap-2">
      <i class="fa-solid fa-circle-check text-brand-cyan"></i>
      <span id="toast-message">Notification message</span>
    </div>

    <!-- Top Navigation Header -->
    <header class="absolute top-0 left-0 right-0 z-30 flex justify-between items-center px-4 py-3 gradient-overlay-top pointer-events-auto">
      <div class="text-xl font-extrabold tracking-wider text-transparent bg-clip-text bg-gradient-to-r from-brand-cyan to-brand-pink flex items-center gap-1.5">
        <i class="fa-solid fa-play text-xs text-brand-pink"></i> CARLS<span class="text-white font-normal text-sm">NET</span>
      </div>

      <div class="flex items-center gap-4 text-sm font-semibold">
        <button id="tab-following" onclick="switchFeedTab('following')" class="text-gray-400 transition-colors duration-200">Following</button>
        <span class="text-gray-600 text-xs">|</span>
        <button id="tab-foryou" onclick="switchFeedTab('foryou')" class="text-white border-b-2 border-brand-pink pb-0.5 transition-colors duration-200">For You</button>
      </div>

      <button onclick="toggleMuteGlobal()" class="text-lg text-white/80 hover:text-white w-8 h-8 flex items-center justify-center rounded-full bg-black/20 backdrop-blur-sm">
        <i id="global-mute-icon" class="fa-solid fa-volume-high"></i>
      </button>
    </header>

    <!-- Main Dynamic View Container -->
    <main class="flex-1 relative h-full w-full">
      
      <!-- VIEW 1: HOME FEED -->
      <section id="view-home" class="w-full h-full relative">
        <div id="video-feed-container" class="video-feed w-full h-full">
          <!-- Video Cards standard Template appended dynamically JS -->
        </div>
      </section>

      <!-- VIEW 2: DISCOVER / SEARCH -->
      <section id="view-discover" class="hidden w-full h-full bg-brand-dark pt-14 pb-20 px-4 overflow-y-auto">
        <div class="sticky top-0 bg-brand-dark/95 backdrop-blur-md pt-2 pb-4 z-20">
          <div class="relative">
            <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-3 text-gray-400 text-sm"></i>
            <input type="text" id="discover-search-input" placeholder="Search creators, videos, tags..." 
                   class="w-full bg-gray-800/80 text-sm text-white pl-10 pr-4 py-2.5 rounded-full border border-gray-700/50 focus:outline-none focus:border-brand-cyan transition">
          </div>
        </div>

        <!-- Trending Banner -->
        <div class="relative w-full h-36 rounded-2xl overflow-hidden mb-6 bg-gradient-to-r from-purple-900 to-indigo-900 flex items-center px-6">
          <div class="space-y-1">
            <span class="bg-brand-pink/80 text-white text-[10px] font-bold px-2 py-0.5 rounded-full uppercase tracking-wider">Trending Challenge</span>
            <h3 class="text-xl font-bold text-white">#CarlsNetTech2026</h3>
            <p class="text-xs text-gray-300">Show off your best future code & setup!</p>
          </div>
        </div>

        <!-- Categories / Grid Feed -->
        <div class="space-y-4">
          <div class="flex justify-between items-center">
            <h4 class="font-bold text-sm text-gray-200">Popular Videos</h4>
            <span class="text-xs text-brand-cyan">See All</span>
          </div>

          <div id="discover-grid" class="grid grid-cols-2 gap-2">
            <!-- Discover Grid Items dynamically loaded -->
          </div>
        </div>
      </section>

      <!-- VIEW 3: INBOX / NOTIFICATIONS -->
      <section id="view-inbox" class="hidden w-full h-full bg-brand-dark pt-16 pb-20 px-4 overflow-y-auto">
        <h2 class="text-lg font-bold mb-4 border-b border-gray-800 pb-3 text-center">Notifications</h2>
        <div class="space-y-3">
          <div class="flex items-center gap-3 p-3 bg-gray-900/60 rounded-xl hover:bg-gray-800/60 transition cursor-pointer">
            <div class="w-10 h-10 rounded-full bg-gradient-to-tr from-brand-cyan to-blue-600 flex items-center justify-center text-white">
              <i class="fa-solid fa-heart"></i>
            </div>
            <div class="flex-1 text-xs">
              <p><span class="font-bold text-white">alex_dev</span> liked your uploaded video.</p>
              <span class="text-gray-500 text-[10px]">2m ago</span>
            </div>
          </div>
          <div class="flex items-center gap-3 p-3 bg-gray-900/60 rounded-xl hover:bg-gray-800/60 transition cursor-pointer">
            <div class="w-10 h-10 rounded-full bg-gradient-to-tr from-brand-pink to-purple-600 flex items-center justify-center text-white">
              <i class="fa-solid fa-user-plus"></i>
            </div>
            <div class="flex-1 text-xs">
              <p><span class="font-bold text-white">cyber_runner</span> started following you.</p>
              <span class="text-gray-500 text-[10px]">1h ago</span>
            </div>
          </div>
          <div class="flex items-center gap-3 p-3 bg-gray-900/60 rounded-xl hover:bg-gray-800/60 transition cursor-pointer">
            <div class="w-10 h-10 rounded-full bg-gradient-to-tr from-emerald-400 to-teal-600 flex items-center justify-center text-white">
              <i class="fa-solid fa-comment"></i>
            </div>
            <div class="flex-1 text-xs">
              <p><span class="font-bold text-white">tech_guru</span> commented: "This is super smooth! 🔥"</p>
              <span class="text-gray-500 text-[10px]">3h ago</span>
            </div>
          </div>
        </div>
      </section>

      <!-- VIEW 4: USER PROFILE -->
      <section id="view-profile" class="hidden w-full h-full bg-brand-dark pt-12 pb-20 overflow-y-auto">
        <div class="flex flex-col items-center text-center px-4 pt-4">
          <div class="relative">
            <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?w=150&auto=format&fit=crop&q=80" 
                 class="w-24 h-24 rounded-full border-2 border-brand-cyan object-cover shadow-lg">
            <span class="absolute bottom-0 right-0 bg-brand-pink text-white w-6 h-6 rounded-full flex items-center justify-center text-xs">
              <i class="fa-solid fa-check"></i>
            </span>
          </div>

          <h3 class="text-lg font-bold mt-3">@carl_creator</h3>
          <p class="text-xs text-gray-400 mt-0.5">Content Creator & Tech Innovator</p>

          <!-- Stats -->
          <div class="flex justify-around w-full max-w-xs my-5 py-3 bg-gray-900/50 rounded-2xl border border-gray-800/50 text-center">
            <div>
              <div class="font-bold text-sm text-white">128</div>
              <div class="text-[11px] text-gray-400">Following</div>
            </div>
            <div class="border-x border-gray-800 px-6">
              <div class="font-bold text-sm text-white">45.2K</div>
              <div class="text-[11px] text-gray-400">Followers</div>
            </div>
            <div>
              <div class="font-bold text-sm text-white" id="profile-total-likes">289.4K</div>
              <div class="text-[11px] text-gray-400">Likes</div>
            </div>
          </div>

          <!-- Actions -->
          <div class="flex gap-2 w-full max-w-xs mb-6">
            <button class="flex-1 bg-brand-pink hover:bg-pink-600 text-white py-2 rounded-xl text-xs font-semibold shadow-md transition">Edit Profile</button>
            <button onclick="showToast('Profile link copied!')" class="bg-gray-800 hover:bg-gray-700 text-white px-4 py-2 rounded-xl text-xs font-semibold transition">
              <i class="fa-solid fa-share"></i>
            </button>
          </div>

          <!-- Video Tabs -->
          <div class="w-full border-b border-gray-800 flex justify-around text-sm font-semibold mb-3">
            <button class="pb-2 text-white border-b-2 border-brand-cyan flex items-center gap-1.5"><i class="fa-solid fa-border-all text-xs"></i> Videos</button>
            <button class="pb-2 text-gray-500 flex items-center gap-1.5"><i class="fa-solid fa-heart text-xs"></i> Liked</button>
          </div>

          <!-- User Grid Videos -->
          <div id="profile-video-grid" class="grid grid-cols-3 gap-1 w-full">
            <!-- Dynamic profile items -->
          </div>
        </div>
      </section>

    </main>

    <!-- Interactive Comment Drawer (Slide-Up) -->
    <div id="comment-drawer" class="fixed inset-x-0 bottom-0 max-w-md mx-auto z-50 hidden flex-col h-[65vh] glass-panel rounded-t-3xl transition-all duration-300 transform translate-y-full">
      <div class="p-3 border-b border-gray-800/60 flex justify-between items-center">
        <span class="text-xs font-bold text-gray-300"><span id="comment-count-header">0</span> Comments</span>
        <button onclick="closeComments()" class="w-7 h-7 flex items-center justify-center rounded-full bg-gray-800/60 text-gray-400 hover:text-white">
          <i class="fa-solid fa-xmark text-sm"></i>
        </button>
      </div>

      <!-- Comments List -->
      <div id="comments-list" class="flex-1 overflow-y-auto p-4 space-y-4">
        <!-- Dynamic comment items -->
      </div>

      <!-- Add Comment Input Box -->
      <div class="p-3 border-t border-gray-800/60 flex items-center gap-2 bg-black/40">
        <input type="text" id="comment-input" placeholder="Add comment..." 
               class="flex-1 bg-gray-900 border border-gray-700/80 rounded-full px-4 py-2 text-xs text-white focus:outline-none focus:border-brand-cyan">
        <button onclick="postComment()" class="w-9 h-9 rounded-full bg-brand-cyan text-black font-bold flex items-center justify-center text-xs hover:opacity-90 active:scale-95 transition">
          <i class="fa-solid fa-paper-plane"></i>
        </button>
      </div>
    </div>

    <!-- Share Modal Overlay -->
    <div id="share-modal" class="fixed inset-0 bg-black/70 backdrop-blur-sm z-50 hidden flex items-end justify-center">
      <div class="w-full max-w-md bg-gray-900 border-t border-gray-800 rounded-t-3xl p-5 space-y-4 animate-slide-up">
        <div class="flex justify-between items-center">
          <h3 class="text-sm font-bold text-gray-200">Share to</h3>
          <button onclick="closeShareModal()" class="text-gray-400 hover:text-white text-lg"><i class="fa-solid fa-xmark"></i></button>
        </div>

        <div class="grid grid-cols-4 gap-4 py-2 text-center text-xs">
          <button onclick="triggerShareAction('WhatsApp')" class="flex flex-col items-center gap-2 text-gray-300">
            <div class="w-12 h-12 rounded-full bg-emerald-600/20 text-emerald-400 flex items-center justify-center text-xl border border-emerald-500/30">
              <i class="fa-brands fa-whatsapp"></i>
            </div>
            WhatsApp
          </button>
          <button onclick="triggerShareAction('Twitter')" class="flex flex-col items-center gap-2 text-gray-300">
            <div class="w-12 h-12 rounded-full bg-blue-600/20 text-blue-400 flex items-center justify-center text-xl border border-blue-500/30">
              <i class="fa-brands fa-twitter"></i>
            </div>
            Twitter
          </button>
          <button onclick="triggerShareAction('Instagram')" class="flex flex-col items-center gap-2 text-gray-300">
            <div class="w-12 h-12 rounded-full bg-pink-600/20 text-pink-400 flex items-center justify-center text-xl border border-pink-500/30">
              <i class="fa-brands fa-instagram"></i>
            </div>
            Instagram
          </button>
          <button onclick="copyVideoLink()" class="flex flex-col items-center gap-2 text-gray-300">
            <div class="w-12 h-12 rounded-full bg-brand-cyan/20 text-brand-cyan flex items-center justify-center text-xl border border-brand-cyan/30">
              <i class="fa-solid fa-link"></i>
            </div>
            Copy Link
          </button>
        </div>
      </div>
    </div>

    <!-- Upload Video Modal -->
    <div id="upload-modal" class="fixed inset-0 bg-black/85 backdrop-blur-md z-50 hidden flex flex-col justify-center px-6">
      <div class="bg-gray-900 border border-gray-800 rounded-2xl p-5 space-y-4 relative shadow-2xl">
        <button onclick="closeUploadModal()" class="absolute top-4 right-4 text-gray-400 hover:text-white text-lg"><i class="fa-solid fa-xmark"></i></button>
        
        <h3 class="text-base font-bold text-center text-white">Upload Video to <span class="text-brand-pink">Carls Net</span></h3>

        <div class="space-y-3 text-xs">
          <div>
            <label class="block text-gray-400 mb-1">Direct Video MP4 URL or File</label>
            <input type="text" id="upload-url-input" placeholder="https://example.com/video.mp4" 
                   class="w-full bg-gray-800 border border-gray-700 rounded-xl px-3 py-2.5 text-white focus:outline-none focus:border-brand-cyan">
          </div>

          <div>
            <label class="block text-gray-400 mb-1">Caption & Hashtags</label>
            <textarea id="upload-caption-input" rows="2" placeholder="Write a catchy caption #carlsnet #viral" 
                      class="w-full bg-gray-800 border border-gray-700 rounded-xl px-3 py-2.5 text-white focus:outline-none focus:border-brand-cyan resize-none"></textarea>
          </div>

          <div>
            <label class="block text-gray-400 mb-1">Sound / Track Name</label>
            <input type="text" id="upload-music-input" placeholder="Original Sound - Creator Name" 
                   class="w-full bg-gray-800 border border-gray-700 rounded-xl px-3 py-2.5 text-white focus:outline-none focus:border-brand-cyan">
          </div>
        </div>

        <div class="pt-2">
          <button onclick="processUpload()" class="w-full bg-gradient-to-r from-brand-cyan to-blue-600 text-black font-bold py-2.5 rounded-xl text-xs hover:opacity-90 active:scale-98 transition shadow-lg">
            Post Video Now
          </button>
        </div>
      </div>
    </div>

    <!-- Bottom Navigation Bar -->
    <nav class="absolute bottom-0 left-0 right-0 z-30 glass-panel h-16 flex justify-around items-center px-2">
      <button onclick="switchMainTab('home')" id="nav-home" class="flex flex-col items-center gap-0.5 text-white">
        <i class="fa-solid fa-house text-lg"></i>
        <span class="text-[10px] font-medium">Home</span>
      </button>

      <button onclick="switchMainTab('discover')" id="nav-discover" class="flex flex-col items-center gap-0.5 text-gray-400 hover:text-white transition">
        <i class="fa-solid fa-compass text-lg"></i>
        <span class="text-[10px] font-medium">Discover</span>
      </button>

      <!-- Center Upload (+) Action Button -->
      <button onclick="openUploadModal()" class="relative flex items-center justify-center group my-0.5">
        <div class="w-11 h-7 bg-gradient-to-r from-brand-cyan via-purple-500 to-brand-pink rounded-xl flex items-center justify-center p-0.5 shadow-md group-active:scale-90 transition transform">
          <div class="w-full h-full bg-black rounded-[10px] flex items-center justify-center">
            <i class="fa-solid fa-plus text-xs text-white"></i>
          </div>
        </div>
      </button>

      <button onclick="switchMainTab('inbox')" id="nav-inbox" class="flex flex-col items-center gap-0.5 text-gray-400 hover:text-white transition">
        <div class="relative">
          <i class="fa-solid fa-message text-lg"></i>
          <span class="absolute -top-1 -right-1.5 bg-brand-pink text-white text-[9px] w-3.5 h-3.5 rounded-full flex items-center justify-center font-bold">3</span>
        </div>
        <span class="text-[10px] font-medium">Inbox</span>
      </button>

      <button onclick="switchMainTab('profile')" id="nav-profile" class="flex flex-col items-center gap-0.5 text-gray-400 hover:text-white transition">
        <i class="fa-solid fa-user text-lg"></i>
        <span class="text-[10px] font-medium">Profile</span>
      </button>
    </nav>

  </div>

  <script>
    /* ==========================================================================
       CARLS NET - APPLICATION STATE & DATA
       ========================================================================== */

    let isGlobalMuted = true;
    let activeVideoIndex = 0;
    let activeCommentVideoId = null;

    // Sample High Quality Video Stream Data
    const initialVideos = [
      {
        id: 'vid-1',
        username: '@tech_explorer',
        avatar: 'https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?w=100&auto=format&fit=crop&q=80',
        caption: 'Exploring futuristic UI/UX animations for web apps! 🔥 What do you think? #carlsnet #tech #webdev',
        music: 'Original Sound - Tech Explorer Beat',
        videoUrl: 'https://assets.mixkit.co/videos/preview/mixkit-vertical-shot-of-a-neon-sign-at-night-41544-large.mp4',
        likes: 12400,
        comments: [
          { user: '@alex_dev', text: 'This looks super smooth and futuristic!' },
          { user: '@ui_designer', text: 'Love the cyan accents on dark mode 👌' }
        ],
        bookmarks: 840,
        shares: 320,
        isLiked: false,
        isBookmarked: false,
        isFollowing: false
      },
      {
        id: 'vid-2',
        username: '@urban_vibes',
        avatar: 'https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=100&auto=format&fit=crop&q=80',
        caption: 'Night walk in the neon city streets 🌃 ✨ #tokyo #citylights #vibe #carlsnet',
        music: 'Lofi Chill Synthwave - Urban Beats',
        videoUrl: 'https://assets.mixkit.co/videos/preview/mixkit-woman-walking-through-a-city-at-night-42880-large.mp4',
        likes: 45200,
        comments: [
          { user: '@night_owl', text: 'Incredible atmosphere!' },
          { user: '@sam_k', text: 'Where was this recorded?' }
        ],
        bookmarks: 2300,
        shares: 1120,
        isLiked: false,
        isBookmarked: false,
        isFollowing: true
      },
      {
        id: 'vid-3',
        username: '@code_craft',
        avatar: 'https://images.unsplash.com/photo-1570295999919-56ceb5ecca61?w=100&auto=format&fit=crop&q=80',
        caption: 'Debugging at 2 AM be like... 😂💻 #programming #humor #developer #carlsnet',
        music: 'Code Beats Vol. 4 - Dev Radio',
        videoUrl: 'https://assets.mixkit.co/videos/preview/mixkit-hands-of-a-man-typing-on-a-computer-keyboard-41551-large.mp4',
        likes: 98100,
        comments: [
          { user: '@bug_hunter', text: 'Relatable level 1000 haha' },
          { user: '@coder_girl', text: 'One missing semicolon ruins everything 😭' }
        ],
        bookmarks: 5400,
        shares: 3400,
        isLiked: false,
        isBookmarked: false,
        isFollowing: false
      }
    ];

    let feedVideos = [...initialVideos];

    /* ==========================================================================
       FEED & VIDEO CARD RENDER LOGIC
       ========================================================================== */

    function createVideoCardHTML(video, index) {
      return `
        <div class="video-card w-full h-full bg-black relative flex items-center justify-center" id="card-${index}" data-index="${index}">
          <!-- Video Element -->
          <video id="video-el-${index}" 
                 src="${video.videoUrl}" 
                 class="w-full h-full object-cover cursor-pointer" 
                 loop 
                 playsinline 
                 muted 
                 onclick="handleVideoTap(${index})"></video>

          <!-- Play/Pause Indicator Heart / Center Pulse overlay -->
          <div id="play-indicator-${index}" class="absolute inset-0 flex items-center justify-center pointer-events-none opacity-0 transition-opacity duration-200">
            <i class="fa-solid fa-play text-white/70 text-5xl bg-black/40 p-5 rounded-full backdrop-blur-xs"></i>
          </div>

          <!-- Bottom Gradient & Details Overlay -->
          <div class="absolute bottom-16 left-0 right-16 p-4 gradient-overlay-bottom space-y-2 pointer-events-none z-10">
            <!-- Creator Info -->
            <div class="flex items-center gap-2 pointer-events-auto">
              <span class="font-bold text-sm text-white hover:underline cursor-pointer">${video.username}</span>
              <button onclick="toggleFollow(${index})" id="follow-btn-${index}" 
                      class="text-[11px] font-bold px-3 py-1 rounded-full transition-all ${
                        video.isFollowing 
                          ? 'bg-gray-800 text-gray-300 border border-gray-700' 
                          : 'bg-brand-pink text-white hover:bg-pink-600'
                      }">
                ${video.isFollowing ? '<i class="fa-solid fa-check mr-1"></i> Following' : '+ Follow'}
              </button>
            </div>

            <!-- Video Caption -->
            <p class="text-xs text-gray-200 line-clamp-2 leading-relaxed pointer-events-auto">${formatHashtags(video.caption)}</p>

            <!-- Music Bar -->
            <div class="flex items-center gap-2 text-xs text-gray-300 pt-1 pointer-events-auto">
              <i class="fa-solid fa-music text-[10px] text-brand-cyan animate-pulse"></i>
              <div class="overflow-hidden w-44">
                <p class="whitespace-nowrap text-[11px] text-gray-300">${video.music}</p>
              </div>
            </div>
          </div>

          <!-- Right Sidebar Actions Floating Overlay -->
          <div class="absolute right-3 bottom-20 flex flex-col items-center gap-5 z-20">
            <!-- Creator Profile Picture -->
            <div class="relative mb-2">
              <img src="${video.avatar}" class="w-11 h-11 rounded-full border-2 border-brand-cyan object-cover shadow-lg">
              <button onclick="toggleFollow(${index})" class="absolute -bottom-1.5 left-1/2 transform -translate-x-1/2 bg-brand-pink text-white text-[10px] w-4 h-4 rounded-full flex items-center justify-center shadow">
                <i class="fa-solid ${video.isFollowing ? 'fa-check' : 'fa-plus'}"></i>
              </button>
            </div>

            <!-- Like Button -->
            <button onclick="toggleLike(${index})" class="icon-btn flex flex-col items-center gap-1 group">
              <div class="w-10 h-10 rounded-full bg-black/30 backdrop-blur-md flex items-center justify-center text-xl transition ${video.isLiked ? 'text-brand-pink' : 'text-white'}">
                <i id="like-icon-${index}" class="fa-solid fa-heart"></i>
              </div>
              <span id="like-count-${index}" class="text-[11px] font-medium text-gray-200">${formatNumber(video.likes)}</span>
            </button>

            <!-- Comment Button -->
            <button onclick="openComments(${index})" class="icon-btn flex flex-col items-center gap-1">
              <div class="w-10 h-10 rounded-full bg-black/30 backdrop-blur-md flex items-center justify-center text-xl text-white">
                <i class="fa-solid fa-comment-dots"></i>
              </div>
              <span id="comment-count-${index}" class="text-[11px] font-medium text-gray-200">${formatNumber(video.comments.length)}</span>
            </button>

            <!-- Bookmark Button -->
            <button onclick="toggleBookmark(${index})" class="icon-btn flex flex-col items-center gap-1">
              <div class="w-10 h-10 rounded-full bg-black/30 backdrop-blur-md flex items-center justify-center text-xl transition ${video.isBookmarked ? 'text-yellow-400' : 'text-white'}">
                <i id="bookmark-icon-${index}" class="fa-solid fa-bookmark"></i>
              </div>
              <span class="text-[11px] font-medium text-gray-200">${formatNumber(video.bookmarks)}</span>
            </button>

            <!-- Share Button -->
            <button onclick="openShareModal(${index})" class="icon-btn flex flex-col items-center gap-1">
              <div class="w-10 h-10 rounded-full bg-black/30 backdrop-blur-md flex items-center justify-center text-xl text-white">
                <i class="fa-solid fa-share"></i>
              </div>
              <span class="text-[11px] font-medium text-gray-200">${formatNumber(video.shares)}</span>
            </button>

            <!-- Rotating Music Disc -->
            <div class="w-10 h-10 rounded-full bg-gray-900 border-2 border-gray-700/80 p-1 flex items-center justify-center animate-disc-spin shadow-lg mt-1">
              <img src="${video.avatar}" class="w-full h-full rounded-full object-cover">
            </div>
          </div>
        </div>
      `;
    }

    function renderFeed() {
      const container = document.getElementById('video-feed-container');
      container.innerHTML = feedVideos.map((vid, idx) => createVideoCardHTML(vid, idx)).join('');
      setupIntersectionObserver();
    }

    function formatHashtags(text) {
      return text.replace(/#(\w+)/g, '<span class="text-brand-cyan font-semibold">#$1</span>');
    }

    function formatNumber(num) {
      if (num >= 1000000) return (num / 1000000).toFixed(1) + 'M';
      if (num >= 1000) return (num / 1000).toFixed(1) + 'K';
      return num.toString();
    }

    /* ==========================================================================
       INTERSECTION OBSERVER - AUTOPLAY & SNAP CONTROL
       ========================================================================== */

    let observer;
    function setupIntersectionObserver() {
      if (observer) observer.disconnect();

      const options = {
        root: document.getElementById('video-feed-container'),
        threshold: 0.6
      };

      observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
          const index = parseInt(entry.target.getAttribute('data-index'));
          const videoEl = document.getElementById(`video-el-${index}`);

          if (entry.isIntersecting) {
            activeVideoIndex = index;
            videoEl.muted = isGlobalMuted;
            const playPromise = videoEl.play();
            if (playPromise !== undefined) {
              playPromise.catch(() => {
                // Auto-play was prevented; default to muted
                videoEl.muted = true;
                videoEl.play();
              });
            }
          } else {
            videoEl.pause();
            videoEl.currentTime = 0;
          }
        });
      }, options);

      document.querySelectorAll('.video-card').forEach(card => observer.observe(card));
    }

    /* ==========================================================================
       INTERACTIVE VIDEO ACTIONS
       ========================================================================== */

    let lastTapTime = 0;
    function handleVideoTap(index) {
      const currentTime = new Date().getTime();
      const tapLength = currentTime - lastTapTime;

      if (tapLength < 300 && tapLength > 0) {
        // Double Tap Detected -> Trigger Heart Animation & Like
        triggerHeartPopAnimation(index);
        if (!feedVideos[index].isLiked) {
          toggleLike(index);
        }
      } else {
        // Single Tap -> Play / Pause Toggle
        togglePlayPause(index);
      }
      lastTapTime = currentTime;
    }

    function togglePlayPause(index) {
      const videoEl = document.getElementById(`video-el-${index}`);
      const indicator = document.getElementById(`play-indicator-${index}`);

      if (videoEl.paused) {
        videoEl.play();
        indicator.classList.add('opacity-0');
      } else {
        videoEl.pause();
        indicator.classList.remove('opacity-0');
      }
    }

    function triggerHeartPopAnimation(index) {
      const card = document.getElementById(`card-${index}`);
      const heart = document.createElement('div');
      heart.className = 'heart-effect text-brand-pink text-7xl animate-heart-pop';
      heart.style.left = 'calc(50% - 2.25rem)';
      heart.style.top = 'calc(50% - 2.25rem)';
      heart.innerHTML = '<i class="fa-solid fa-heart"></i>';

      card.appendChild(heart);
      setTimeout(() => heart.remove(), 800);
    }

    function toggleLike(index) {
      const video = feedVideos[index];
      video.isLiked = !video.isLiked;
      video.likes += video.isLiked ? 1 : -1;

      const icon = document.getElementById(`like-icon-${index}`);
      const count = document.getElementById(`like-count-${index}`);

      icon.parentElement.className = `w-10 h-10 rounded-full bg-black/30 backdrop-blur-md flex items-center justify-center text-xl transition ${
        video.isLiked ? 'text-brand-pink scale-110' : 'text-white'
      }`;
      count.textContent = formatNumber(video.likes);
    }

    function toggleBookmark(index) {
      const video = feedVideos[index];
      video.isBookmarked = !video.isBookmarked;
      video.bookmarks += video.isBookmarked ? 1 : -1;

      const icon = document.getElementById(`bookmark-icon-${index}`);
      icon.parentElement.className = `w-10 h-10 rounded-full bg-black/30 backdrop-blur-md flex items-center justify-center text-xl transition ${
        video.isBookmarked ? 'text-yellow-400' : 'text-white'
      }`;

      showToast(video.isBookmarked ? 'Saved to Favorites!' : 'Removed from Favorites');
    }

    function toggleFollow(index) {
      const video = feedVideos[index];
      video.isFollowing = !video.isFollowing;

      const btn = document.getElementById(`follow-btn-${index}`);
      if (btn) {
        btn.className = `text-[11px] font-bold px-3 py-1 rounded-full transition-all ${
          video.isFollowing 
            ? 'bg-gray-800 text-gray-300 border border-gray-700' 
            : 'bg-brand-pink text-white hover:bg-pink-600'
        }`;
        btn.innerHTML = video.isFollowing ? '<i class="fa-solid fa-check mr-1"></i> Following' : '+ Follow';
      }

      showToast(video.isFollowing ? `Following ${video.username}` : `Unfollowed ${video.username}`);
    }

    function toggleMuteGlobal() {
      isGlobalMuted = !isGlobalMuted;
      const icon = document.getElementById('global-mute-icon');
      icon.className = isGlobalMuted ? 'fa-solid fa-volume-xmark text-brand-pink' : 'fa-solid fa-volume-high';

      const currentVideo = document.getElementById(`video-el-${activeVideoIndex}`);
      if (currentVideo) {
        currentVideo.muted = isGlobalMuted;
      }
      showToast(isGlobalMuted ? 'Sound Off' : 'Sound On');
    }

    /* ==========================================================================
       COMMENTS SYSTEM LOGIC
       ========================================================================== */

    function openComments(index) {
      activeCommentVideoId = index;
      const video = feedVideos[index];
      const drawer = document.getElementById('comment-drawer');
      
      document.getElementById('comment-count-header').textContent = video.comments.length;
      renderCommentsList(video.comments);

      drawer.classList.remove('hidden');
      setTimeout(() => {
        drawer.classList.remove('translate-y-full');
      }, 10);
    }

    function closeComments() {
      const drawer = document.getElementById('comment-drawer');
      drawer.classList.add('translate-y-full');
      setTimeout(() => {
        drawer.classList.add('hidden');
      }, 300);
    }

    function renderCommentsList(comments) {
      const list = document.getElementById('comments-list');
      if (comments.length === 0) {
        list.innerHTML = `<p class="text-center text-xs text-gray-500 py-8">No comments yet. Be the first!</p>`;
        return;
      }

      list.innerHTML = comments.map(c => `
        <div class="flex items-start gap-3 text-xs">
          <div class="w-8 h-8 rounded-full bg-gradient-to-tr from-brand-cyan to-brand-pink flex items-center justify-center font-bold text-white text-[10px]">
            ${c.user.substring(1, 3).toUpperCase()}
          </div>
          <div class="flex-1">
            <span class="font-bold text-gray-300 mr-2">${c.user}</span>
            <p class="text-gray-200 mt-0.5 leading-normal">${c.text}</p>
          </div>
        </div>
      `).join('');
    }

    function postComment() {
      const input = document.getElementById('comment-input');
      const text = input.value.trim();

      if (!text || activeCommentVideoId === null) return;

      const video = feedVideos[activeCommentVideoId];
      video.comments.push({
        user: '@you',
        text: text
      });

      input.value = '';
      document.getElementById('comment-count-header').textContent = video.comments.length;
      document.getElementById(`comment-count-${activeCommentVideoId}`).textContent = formatNumber(video.comments.length);
      
      renderCommentsList(video.comments);
      showToast('Comment posted!');
    }

    /* ==========================================================================
       SHARE & UPLOAD MODAL LOGIC
       ========================================================================== */

    function openShareModal(index) {
      document.getElementById('share-modal').classList.remove('hidden');
    }

    function closeShareModal() {
      document.getElementById('share-modal').classList.add('hidden');
    }

    function triggerShareAction(platform) {
      closeShareModal();
      showToast(`Shared to ${platform}!`);
    }

    function copyVideoLink() {
      closeShareModal();
      showToast('Link copied to clipboard!');
    }

    function openUploadModal() {
      document.getElementById('upload-modal').classList.remove('hidden');
    }

    function closeUploadModal() {
      document.getElementById('upload-modal').classList.add('hidden');
    }

    function processUpload() {
      const url = document.getElementById('upload-url-input').value.trim();
      const caption = document.getElementById('upload-caption-input').value.trim();
      const music = document.getElementById('upload-music-input').value.trim();

      if (!caption) {
        showToast('Please add a caption!');
        return;
      }

      // Default fallback demo MP4 video if empty
      const videoSrc = url || 'https://assets.mixkit.co/videos/preview/mixkit-vertical-shot-of-a-neon-sign-at-night-41544-large.mp4';

      const newVideo = {
        id: `vid-${Date.now()}`,
        username: '@carl_creator',
        avatar: 'https://images.unsplash.com/photo-1534528741775-53994a69daeb?w=150&auto=format&fit=crop&q=80',
        caption: caption,
        music: music || 'Original Sound - carl_creator',
        videoUrl: videoSrc,
        likes: 1,
        comments: [],
        bookmarks: 0,
        shares: 0,
        isLiked: true,
        isBookmarked: false,
        isFollowing: false
      };

      // Add to feed start and re-render
      feedVideos.unshift(newVideo);
      renderFeed();
      renderProfileGrid();

      // Clear input fields
      document.getElementById('upload-url-input').value = '';
      document.getElementById('upload-caption-input').value = '';
      document.getElementById('upload-music-input').value = '';

      closeUploadModal();
      switchMainTab('home');
      showToast('Video uploaded to Carls Net!');
    }

    /* ==========================================================================
       NAVIGATION & TAB SWITCHING
       ========================================================================== */

    function switchMainTab(tabName) {
      const views = ['home', 'discover', 'inbox', 'profile'];
      views.forEach(v => {
        document.getElementById(`view-${v}`).classList.add('hidden');
        document.getElementById(`nav-${v}`).className = 'flex flex-col items-center gap-0.5 text-gray-400 hover:text-white transition';
      });

      document.getElementById(`view-${tabName}`).classList.remove('hidden');
      document.getElementById(`nav-${tabName}`).className = 'flex flex-col items-center gap-0.5 text-white';

      // Pause active video when moving away from Home
      if (tabName !== 'home') {
        const activeVideo = document.getElementById(`video-el-${activeVideoIndex}`);
        if (activeVideo) activeVideo.pause();
      } else {
        const activeVideo = document.getElementById(`video-el-${activeVideoIndex}`);
        if (activeVideo) activeVideo.play();
      }
    }

    function switchFeedTab(tab) {
      const followingBtn = document.getElementById('tab-following');
      const foryouBtn = document.getElementById('tab-foryou');

      if (tab === 'following') {
        followingBtn.className = 'text-white border-b-2 border-brand-pink pb-0.5 transition-colors duration-200';
        foryouBtn.className = 'text-gray-400 transition-colors duration-200';
        showToast('Switched to Following Feed');
      } else {
        foryouBtn.className = 'text-white border-b-2 border-brand-pink pb-0.5 transition-colors duration-200';
        followingBtn.className = 'text-gray-400 transition-colors duration-200';
        showToast('Switched to For You Feed');
      }
    }

    /* ==========================================================================
       DISCOVER & PROFILE RENDER HELPERS
       ========================================================================== */

    function renderDiscoverGrid() {
      const grid = document.getElementById('discover-grid');
      grid.innerHTML = feedVideos.map((v, i) => `
        <div onclick="playVideoFromGrid(${i})" class="relative aspect-[3/4] bg-gray-800 rounded-xl overflow-hidden cursor-pointer group">
          <video src="${v.videoUrl}" class="w-full h-full object-cover group-hover:scale-105 transition duration-300"></video>
          <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-transparent to-transparent flex flex-col justify-end p-2.5">
            <span class="text-xs font-semibold text-white line-clamp-1">${v.caption}</span>
            <span class="text-[10px] text-gray-300"><i class="fa-solid fa-heart text-brand-pink mr-1"></i>${formatNumber(v.likes)}</span>
          </div>
        </div>
      `).join('');
    }

    function renderProfileGrid() {
      const grid = document.getElementById('profile-video-grid');
      grid.innerHTML = feedVideos.map((v, i) => `
        <div onclick="playVideoFromGrid(${i})" class="relative aspect-[3/4] bg-gray-900 overflow-hidden cursor-pointer group">
          <video src="${v.videoUrl}" class="w-full h-full object-cover"></video>
          <div class="absolute bottom-1 left-1.5 flex items-center gap-1 text-[10px] text-white font-semibold drop-shadow">
            <i class="fa-solid fa-play text-[8px]"></i>
            <span>${formatNumber(v.likes)}</span>
          </div>
        </div>
      `).join('');
    }

    function playVideoFromGrid(index) {
      switchMainTab('home');
      const container = document.getElementById('video-feed-container');
      const card = document.getElementById(`card-${index}`);
      if (card) {
        card.scrollIntoView({ behavior: 'smooth' });
      }
    }

    /* Helper Toast Notification */
    function showToast(message) {
      const toast = document.getElementById('toast');
      const toastMsg = document.getElementById('toast-message');

      toastMsg.textContent = message;
      toast.classList.remove('opacity-0', 'pointer-events-none');
      toast.classList.add('opacity-100');

      setTimeout(() => {
        toast.classList.remove('opacity-100');
        toast.classList.add('opacity-0', 'pointer-events-none');
      }, 2000);
    }

    /* ==========================================================================
       INITIALIZATION
       ========================================================================== */

    window.onload = function() {
      renderFeed();
      renderDiscoverGrid();
      renderProfileGrid();
    };
  </script>
</body>
</html>
```