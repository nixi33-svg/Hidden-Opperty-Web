```html
<!DOCTYPE html>
<html lang="en" class="dark scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hidden Opperty — Off-Market Talent Matching</title>

  <!-- Google Fonts: Plus Jakarta Sans & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Tailwind Configuration for Fonts, Colors & Micro-Animations -->
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            obsidian: '#09090b',
            charcoal: '#111116',
            lavender: '#c084fc',
            violetGlow: '#8b5cf6',
            skyAccent: '#38bdf8',
          },
          keyframes: {
            fadeUp: {
              '0%': { opacity: '0', transform: 'translateY(10px)' },
              '100%': { opacity: '1', transform: 'translateY(0)' },
            },
            pulseSoft: {
              '0%, 100%': { opacity: '0.55' },
              '50%': { opacity: '0.95' },
            },
            shimmer: {
              '0%': { transform: 'translateX(-100%)' },
              '100%': { transform: 'translateX(100%)' },
            },
          },
          animation: {
            'fade-up': 'fadeUp 0.35s ease-out forwards',
            'pulse-soft': 'pulseSoft 3s ease-in-out infinite',
            'shimmer': 'shimmer 1.8s infinite',
          },
        },
      },
    };
  </script>
</head>

<body class="bg-obsidian text-zinc-100 font-sans antialiased selection:bg-purple-500/30 selection:text-purple-200 min-h-screen overflow-x-hidden relative">

  <!-- Ambient Background Glow Orbs -->
  <div class="fixed inset-0 pointer-events-none overflow-hidden -z-10" aria-hidden="true">
    <div class="absolute -top-32 -left-24 w-96 h-96 rounded-full bg-purple-600/15 blur-3xl animate-pulse-soft"></div>
    <div class="absolute top-1/3 -right-24 w-96 h-96 rounded-full bg-sky-500/10 blur-3xl animate-pulse-soft"></div>
    <div class="absolute bottom-0 left-1/3 w-80 h-80 rounded-full bg-fuchsia-500/10 blur-3xl"></div>
  </div>

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-[calc(100%-2.5rem)] sm:w-auto pointer-events-none"></div>

  <!-- Sticky Glassmorphic Navigation Bar -->
  <header class="sticky top-0 z-40 bg-obsidian/75 backdrop-blur-xl border-b border-white/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between py-3.5 gap-3">
        <!-- Brand Logo & Title -->
        <button id="brand-home-btn" type="button" class="flex items-center gap-3 text-left group focus:outline-none">
          <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-purple-500 via-fuchsia-500 to-sky-400 p-[1px] shadow-lg shadow-purple-500/20 group-hover:scale-105 transition-transform">
            <div class="w-full h-full rounded-2xl bg-charcoal flex items-center justify-center">
              <!-- Custom Inline SVG Brand Mark -->
              <svg class="w-5 h-5 text-lavender" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M12 2L2 7l10 5 10-5-10-5z"></path>
                <path d="M2 17l10 5 10-5"></path>
                <path d="M2 12l10 5 10-5"></path>
              </svg>
            </div>
          </div>
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <span class="font-display font-bold text-lg tracking-tight text-white">Hidden Opperty</span>
              <span class="text-[11px] font-medium px-2.5 py-0.5 rounded-full bg-purple-500/15 text-purple-200 border border-purple-400/25">
                Off-Market Talent Matching
              </span>
            </div>
          </div>
        </button>

        <!-- Primary Navigation Tabs -->
        <nav class="flex items-center gap-1.5 p-1 rounded-2xl bg-white/[0.04] border border-white/10 overflow-x-auto" aria-label="Primary Navigation">
          <button type="button" data-tab="profile" class="nav-tab flex items-center gap-2 px-3.5 py-2 rounded-xl text-sm font-medium transition-all whitespace-nowrap">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />
            </svg>
            <span>Upload &amp; Match</span>
          </button>

          <button type="button" data-tab="matches" class="nav-tab flex items-center gap-2 px-3.5 py-2 rounded-xl text-sm font-medium transition-all whitespace-nowrap">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
            </svg>
            <span>Matched Jobs</span>
            <span id="nav-match-count" class="px-2 py-0.5 text-xs font-semibold rounded-full bg-purple-500/25 text-purple-200 border border-purple-400/30">14</span>
          </button>

          <button type="button" data-tab="applications" class="nav-tab flex items-center gap-2 px-3.5 py-2 rounded-xl text-sm font-medium transition-all whitespace-nowrap">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M5 5a2 2 0 012-2h10a2 2 0 012 2v16l-7-3.5L5 21V5z" />
            </svg>
            <span>My Applications</span>
            <span id="nav-app-count" class="px-2 py-0.5 text-xs font-semibold rounded-full bg-sky-500/20 text-sky-200 border border-sky-400/30">0</span>
          </button>
        </nav>
      </div>
    </div>
  </header>

  <!-- Main Content Container -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-10">

    <!-- ===================================================================== -->
    <!-- TAB 1: UPLOAD & MATCH (PROFILE BUILDER)                               -->
    <!-- ===================================================================== -->
    <section id="tab-profile" class="space-y-8 animate-fade-up">
      <!-- Hero Intro Header -->
      <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6">
        <div class="max-w-2xl space-y-3">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-500/10 border border-sky-400/20 text-sky-300 text-xs font-medium">
            <span class="w-2 h-2 rounded-full bg-sky-400 animate-pulse"></span>
            Private Stealth &amp; Unlisted Role Network
          </div>
          <h1 class="font-display text-3xl sm:text-4xl lg:text-5xl font-bold tracking-tight text-white leading-tight">
            Unlock <span class="text-transparent bg-clip-text bg-gradient-to-r from-lavender via-purple-400 to-sky-400">hidden opportunities</span> built for your exact craft.
          </h1>
          <p class="text-zinc-400 text-sm sm:text-base leading-relaxed">
            Upload your CV, connect your portfolio links, and tag your core skills. Our matching engine scores you against 14 vetted, off-market roles at stealth startups and global teams.
          </p>
        </div>

        <!-- Quick Testing Utility Buttons -->
        <div class="flex flex-wrap items-center gap-3">
          <button id="fill-sample-btn" type="button" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white/[0.06] hover:bg-white/[0.12] border border-white/15 text-sm font-medium text-white transition-all active:scale-[0.98]">
            <svg class="w-4 h-4 text-lavender" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z" />
            </svg>
            Fill Sample Profile
          </button>
          <button id="reset-profile-btn" type="button" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-transparent hover:bg-white/[0.05] border border-white/10 text-sm font-medium text-zinc-400 hover:text-zinc-200 transition-all">
            Reset
          </button>
        </div>
      </div>

      <!-- Profile Builder Grid -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

        <!-- Left Column: CV Upload + Skills -->
        <div class="lg:col-span-7 space-y-6">

          <!-- 1. CV / Resume Upload Card -->
          <div class="rounded-3xl bg-white/[0.03] backdrop-blur-xl border border-white/10 p-6 sm:p-7 space-y-5 shadow-2xl shadow-black/40">
            <div class="flex items-center justify-between gap-4">
              <div>
                <h2 class="font-display text-lg font-semibold text-white flex items-center gap-2">
                  <span class="w-7 h-7 rounded-xl bg-purple-500/20 text-lavender flex items-center justify-center text-xs font-bold border border-purple-400/25">1</span>
                  CV / Resume Upload
                </h2>
                <p class="text-xs sm:text-sm text-zinc-400 mt-1">Supports PDF, DOC, DOCX, and TXT files. We parse skills &amp; signals locally in your browser.</p>
              </div>
              <span id="cv-status-pill" class="hidden sm:inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-medium bg-zinc-800/80 text-zinc-400 border border-white/10">
                No file yet
              </span>
            </div>

            <!-- Drag & Drop Zone -->
            <div id="dropzone" class="relative group rounded-2xl border-2 border-dashed border-white/15 hover:border-purple-400/60 bg-charcoal/70 hover:bg-purple-500/[0.04] transition-all p-6 sm:p-8 text-center cursor-pointer">
              <input id="cv-file-input" type="file" accept=".pdf,.doc,.docx,.txt" class="hidden" />
              <div class="flex flex-col items-center gap-3">
                <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-purple-500/20 to-sky-500/20 border border-white/10 flex items-center justify-center group-hover:scale-105 transition-transform">
                  <svg class="w-6 h-6 text-lavender" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12" />
                  </svg>
                </div>
                <div>
                  <p class="text-sm sm:text-base font-medium text-white">
                    Drop your CV here, or <span class="text-lavender underline decoration-purple-400/40 underline-offset-4">browse files</span>
                  </p>
                  <p class="text-xs text-zinc-400 mt-1">PDF, DOC, DOCX, TXT &bull; Max 10MB</p>
                </div>
              </div>
            </div>

            <!-- Uploaded File Preview Card -->
            <div id="uploaded-file-card" class="hidden rounded-2xl bg-purple-500/10 border border-purple-400/30 p-4 flex items-center justify-between gap-3">
              <div class="flex items-center gap-3 min-w-0">
                <div class="w-10 h-10 rounded-xl bg-purple-500/20 text-purple-200 flex items-center justify-center shrink-0">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
                  </svg>
                </div>
                <div class="min-w-0">
                  <p id="uploaded-file-name" class="text-sm font-semibold text-white truncate">resume.pdf</p>
                  <p id="uploaded-file-meta" class="text-xs text-purple-200/80">142 KB &bull; Ready for matching</p>
                </div>
              </div>
              <button id="remove-file-btn" type="button" class="p-2 rounded-xl text-zinc-400 hover:text-white hover:bg-white/10 transition-colors" title="Remove file">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                </svg>
              </button>
            </div>

            <!-- Auto-Suggested Skills from Uploaded CV -->
            <div id="suggested-skills-box" class="hidden rounded-2xl bg-sky-500/[0.07] border border-sky-400/25 p-4 space-y-2.5">
              <div class="flex items-center justify-between gap-2">
                <p class="text-xs font-medium text-sky-300 flex items-center gap-1.5">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
                  </svg>
                  Detected &amp; suggested skills from your CV:
                </p>
                <button id="add-all-suggested-btn" type="button" class="text-xs font-semibold text-sky-300 hover:text-white transition-colors">
                  + Add All
                </button>
              </div>
              <div id="suggested-skills-list" class="flex flex-wrap gap-2"></div>
            </div>

            <!-- Expandable Paste Resume Text -->
            <div class="border-t border-white/10 pt-4">
              <button id="toggle-paste-btn" type="button" class="flex items-center justify-between w-full text-left text-sm font-medium text-zinc-300 hover:text-white transition-colors py-1">
                <span class="flex items-center gap-2">
                  <svg class="w-4 h-4 text-sky-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" />
                  </svg>
                  Or paste resume text / bio directly
                </span>
                <svg id="paste-chevron" class="w-4 h-4 text-zinc-400 transition-transform duration-200" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
                </svg>
              </button>
              <div id="paste-resume-wrapper" class="hidden mt-3 space-y-2">
                <textarea id="cv-text-input" rows="5" placeholder="Paste your resume summary, experience highlights, tools, or achievements here... Our engine automatically extracts keywords to boost your match accuracy." class="w-full rounded-2xl bg-charcoal border border-white/10 focus:border-purple-400/60 focus:ring-2 focus:ring-purple-500/20 px-4 py-3 text-sm text-zinc-100 placeholder-zinc-500 outline-none transition-all resize-y"></textarea>
                <div class="flex items-center justify-between text-xs text-zinc-500">
                  <span id="cv-word-count">0 words scanned</span>
                  <button id="scan-text-skills-btn" type="button" class="text-lavender hover:text-purple-200 font-medium transition-colors">
                    Extract skills from text &rarr;
                  </button>
                </div>
              </div>
            </div>
          </div>

          <!-- 2. Interactive Skills Tag Selector -->
          <div class="rounded-3xl bg-white/[0.03] backdrop-blur-xl border border-white/10 p-6 sm:p-7 space-y-5 shadow-2xl shadow-black/40">
            <div class="flex items-center justify-between gap-2">
              <div>
                <h2 class="font-display text-lg font-semibold text-white flex items-center gap-2">
                  <span class="w-7 h-7 rounded-xl bg-purple-500/20 text-lavender flex items-center justify-center text-xs font-bold border border-purple-400/25">2</span>
                  Core Skills &amp; Superpowers
                </h2>
                <p class="text-xs sm:text-sm text-zinc-400 mt-1">Select quick-add chips or type custom skills to fine-tune your matches.</p>
              </div>
              <span id="selected-skill-count" class="text-xs font-semibold px-2.5 py-1 rounded-full bg-purple-500/15 text-purple-200 border border-purple-400/25">0 selected</span>
            </div>

            <!-- Custom Skill Input -->
            <div class="flex gap-2">
              <input id="custom-skill-input" type="text" placeholder="Type a skill (e.g., SQL, Figma, Growth Strategy) and press Enter..." class="flex-1 rounded-xl bg-charcoal border border-white/10 focus:border-purple-400/60 focus:ring-2 focus:ring-purple-500/20 px-4 py-2.5 text-sm text-white placeholder-zinc-500 outline-none transition-all" />
              <button id="add-custom-skill-btn" type="button" class="px-4 py-2.5 rounded-xl bg-purple-500/20 hover:bg-purple-500/30 text-purple-200 border border-purple-400/30 text-sm font-semibold transition-all active:scale-95">
                Add
              </button>
            </div>

            <!-- Selected Skills Container -->
            <div id="selected-skills-container" class="flex flex-wrap gap-2 min-h-[40px] p-3 rounded-2xl bg-charcoal/60 border border-white/5">
              <span class="text-xs text-zinc-500 self-center">No skills selected yet. Click chips below or type above.</span>
            </div>

            <!-- Quick-Add Skill Chips -->
            <div class="space-y-2.5">
              <p class="text-xs font-medium uppercase tracking-wider text-zinc-500">Quick-Add Skills</p>
              <div id="quick-skills-container" class="flex flex-wrap gap-2"></div>
            </div>
          </div>
        </div>

        <!-- Right Column: Candidate Info + Portfolio Links -->
        <div class="lg:col-span-5 space-y-6">

          <!-- 3. Candidate Information Card -->
          <div class="rounded-3xl bg-white/[0.03] backdrop-blur-xl border border-white/10 p-6 sm:p-7 space-y-5 shadow-2xl shadow-black/40">
            <h2 class="font-display text-lg font-semibold text-white flex items-center gap-2">
              <span class="w-7 h-7 rounded-xl bg-sky-500/20 text-sky-300 flex items-center justify-center text-xs font-bold border border-sky-400/25">3</span>
              Candidate Profile
            </h2>

            <div class="space-y-4">
              <div>
                <label for="candidate-name" class="block text-xs font-medium text-zinc-400 mb-1.5">Full Name</label>
                <input id="candidate-name" type="text" placeholder="e.g., Aarav Sharma" class="w-full rounded-xl bg-charcoal border border-white/10 focus:border-sky-400/60 focus:ring-2 focus:ring-sky-500/20 px-4 py-2.5 text-sm text-white placeholder-zinc-500 outline-none transition-all" />
              </div>

              <div>
                <label for="candidate-title" class="block text-xs font-medium text-zinc-400 mb-1.5">Current / Target Role Title</label>
                <input id="candidate-title" type="text" placeholder="e.g., Product Strategist & AI Analyst" class="w-full rounded-xl bg-charcoal border border-white/10 focus:border-sky-400/60 focus:ring-2 focus:ring-sky-500/20 px-4 py-2.5 text-sm text-white placeholder-zinc-500 outline-none transition-all" />
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="candidate-exp" class="block text-xs font-medium text-zinc-400 mb-1.5">Experience Level</label>
                  <select id="candidate-exp" class="w-full rounded-xl bg-charcoal border border-white/10 focus:border-sky-400/60 focus:ring-2 focus:ring-sky-500/20 px-3.5 py-2.5 text-sm text-white outline-none transition-all">
                    <option value="Student/Intern">Student / Intern</option>
                    <option value="Junior (0-2 yrs)">Junior (0–2 yrs)</option>
                    <option value="Mid-Level (2-5 yrs)" selected>Mid-Level (2–5 yrs)</option>
                    <option value="Senior (5+ yrs)">Senior (5+ yrs)</option>
                  </select>
                </div>

                <div>
                  <label for="candidate-work-mode" class="block text-xs font-medium text-zinc-400 mb-1.5">Preferred Work Mode</label>
                  <select id="candidate-work-mode" class="w-full rounded-xl bg-charcoal border border-white/10 focus:border-sky-400/60 focus:ring-2 focus:ring-sky-500/20 px-3.5 py-2.5 text-sm text-white outline-none transition-all">
                    <option value="Any">Any Work Mode</option>
                    <option value="Remote" selected>Remote</option>
                    <option value="Hybrid">Hybrid</option>
                    <option value="On-site">On-site</option>
                  </select>
                </div>
              </div>

              <div>
                <label for="candidate-location" class="block text-xs font-medium text-zinc-400 mb-1.5">Location</label>
                <input id="candidate-location" type="text" placeholder="e.g., Bengaluru / Remote Global" class="w-full rounded-xl bg-charcoal border border-white/10 focus:border-sky-400/60 focus:ring-2 focus:ring-sky-500/20 px-4 py-2.5 text-sm text-white placeholder-zinc-500 outline-none transition-all" />
              </div>
            </div>
          </div>

          <!-- 4. Portfolio & Verified Links Card -->
          <div class="rounded-3xl bg-white/[0.03] backdrop-blur-xl border border-white/10 p-6 sm:p-7 space-y-5 shadow-2xl shadow-black/40">
            <div class="flex items-center justify-between gap-2">
              <div>
                <h2 class="font-display text-lg font-semibold text-white flex items-center gap-2">
                  <span class="w-7 h-7 rounded-xl bg-sky-500/20 text-sky-300 flex items-center justify-center text-xs font-bold border border-sky-400/25">4</span>
                  Portfolio &amp; Proof of Work
                </h2>
                <p class="text-xs text-zinc-400 mt-1">Adding verified links unlocks up to +15% match boost.</p>
              </div>
              <span id="verified-links-count" class="text-xs font-semibold px-2.5 py-1 rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-400/25">0 verified</span>
            </div>

            <div class="space-y-3.5">
              <!-- Personal Portfolio -->
              <div class="space-y-1">
                <div class="flex items-center justify-between">
                  <label for="link-portfolio" class="text-xs font-medium text-zinc-400">Personal Portfolio Website</label>
                  <span id="badge-portfolio" class="hidden items-center gap-1 text-[11px] font-medium text-emerald-300 bg-emerald-500/15 px-2 py-0.5 rounded-full border border-emerald-400/25">
                    ✓ Verified Link
                  </span>
                </div>
                <input id="link-portfolio" type="url" placeholder="https://yourportfolio.com" class="portfolio-link-input w-full rounded-xl bg-charcoal border border-white/10 focus:border-purple-400/60 px-3.5 py-2.5 text-sm text-white placeholder-zinc-500 outline-none transition-all" data-badge="badge-portfolio" />
              </div>

              <!-- LinkedIn -->
              <div class="space-y-1">
                <div class="flex items-center justify-between">
                  <label for="link-linkedin" class="text-xs font-medium text-zinc-400">LinkedIn Profile</label>
                  <span id="badge-linkedin" class="hidden items-center gap-1 text-[11px] font-medium text-sky-300 bg-sky-500/15 px-2 py-0.5 rounded-full border border-sky-400/25">
                    ✓ Verified Link
                  </span>
                </div>
                <input id="link-linkedin" type="url" placeholder="https://linkedin.com/in/username" class="portfolio-link-input w-full rounded-xl bg-charcoal border border-white/10 focus:border-purple-400/60 px-3.5 py-2.5 text-sm text-white placeholder-zinc-500 outline-none transition-all" data-badge="badge-linkedin" />
              </div>

              <!-- GitHub -->
              <div class="space-y-1">
                <div class="flex items-center justify-between">
                  <label for="link-github" class="text-xs font-medium text-zinc-400">GitHub Profile</label>
                  <span id="badge-github" class="hidden items-center gap-1 text-[11px] font-medium text-purple-200 bg-purple-500/15 px-2 py-0.5 rounded-full border border-purple-400/25">
                    ✓ Verified Link
                  </span>
                </div>
                <input id="link-github" type="url" placeholder="https://github.com/username" class="portfolio-link-input w-full rounded-xl bg-charcoal border border-white/10 focus:border-purple-400/60 px-3.5 py-2.5 text-sm text-white placeholder-zinc-500 outline-none transition-all" data-badge="badge-github" />
              </div>

              <!-- Behance / Dribbble -->
              <div class="space-y-1">
                <div class="flex items-center justify-between">
                  <label for="link-design" class="text-xs font-medium text-zinc-400">Behance / Dribbble</label>
                  <span id="badge-design" class="hidden items-center gap-1 text-[11px] font-medium text-fuchsia-300 bg-fuchsia-500/15 px-2 py-0.5 rounded-full border border-fuchsia-400/25">
                    ✓ Verified Link
                  </span>
                </div>
                <input id="link-design" type="url" placeholder="https://behance.net/username" class="portfolio-link-input w-full rounded-xl bg-charcoal border border-white/10 focus:border-purple-400/60 px-3.5 py-2.5 text-sm text-white placeholder-zinc-500 outline-none transition-all" data-badge="badge-design" />
              </div>

              <!-- Other Project Link -->
              <div class="space-y-1">
                <div class="flex items-center justify-between">
                  <label for="link-other" class="text-xs font-medium text-zinc-400">Featured Project / Notion / Case Study</label>
                  <span id="badge-other" class="hidden items-center gap-1 text-[11px] font-medium text-emerald-300 bg-emerald-500/15 px-2 py-0.5 rounded-full border border-emerald-400/25">
                    ✓ Verified Link
                  </span>
                </div>
                <input id="link-other" type="url" placeholder="https://notion.so/my-case-study" class="portfolio-link-input w-full rounded-xl bg-charcoal border border-white/10 focus:border-purple-400/60 px-3.5 py-2.5 text-sm text-white placeholder-zinc-500 outline-none transition-all" data-badge="badge-other" />
              </div>
            </div>
          </div>

          <!-- Primary CTA Card -->
          <div class="rounded-3xl bg-gradient-to-br from-purple-600/20 via-charcoal to-sky-500/15 border border-purple-400/30 p-6 space-y-4">
            <div class="flex items-center justify-between text-xs text-zinc-300">
              <span>Profile Readiness</span>
              <span id="readiness-label" class="font-semibold text-lavender">20% Ready</span>
            </div>
            <div class="w-full h-2 rounded-full bg-white/10 overflow-hidden">
              <div id="readiness-bar" class="h-full rounded-full bg-gradient-to-r from-purple-500 via-lavender to-sky-400 transition-all duration-500" style="width: 20%;"></div>
            </div>
            <button id="analyze-match-btn" type="button" class="relative overflow-hidden w-full py-3.5 px-6 rounded-2xl bg-gradient-to-r from-purple-600 via-violet-500 to-sky-500 hover:from-purple-500 hover:to-sky-400 text-white font-display font-semibold text-base shadow-xl shadow-purple-600/25 transition-all active:scale-[0.99] flex items-center justify-center gap-2.5">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
              </svg>
              <span>Analyze &amp; Find Hidden Matches</span>
            </button>
          </div>

        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- TAB 2: MATCHED JOBS DASHBOARD                                         -->
    <!-- ===================================================================== -->
    <section id="tab-matches" class="hidden space-y-6 animate-fade-up">

      <!-- Match Summary Banner -->
      <div class="rounded-3xl bg-gradient-to-r from-purple-600/15 via-white/[0.03] to-sky-500/15 backdrop-blur-xl border border-white/10 p-6 flex flex-col md:flex-row md:items-center justify-between gap-4">
        <div class="space-y-1.5">
          <div class="flex items-center gap-2 flex-wrap">
            <span class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-500/15 text-emerald-300 border border-emerald-400/25">
              Live AI-Style Scoring
            </span>
            <span id="match-profile-summary" class="text-xs text-zinc-400">Showing all 14 off-market opportunities</span>
          </div>
          <h2 class="font-display text-2xl sm:text-3xl font-bold text-white">Your Hidden Job Matches</h2>
          <p id="match-top-insight" class="text-sm text-zinc-400">Upload your CV or add skills to unlock personalized match breakdowns.</p>
        </div>
        <button id="edit-profile-shortcut" type="button" class="self-start md:self-center inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white/[0.07] hover:bg-white/[0.12] border border-white/15 text-sm font-medium text-white transition-all shrink-0">
          <svg class="w-4 h-4 text-lavender" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
          </svg>
          Refine Profile
        </button>
      </div>

      <!-- Filter & Sort Bar -->
      <div class="rounded-2xl bg-white/[0.03] backdrop-blur-xl border border-white/10 p-4 flex flex-col lg:flex-row items-stretch lg:items-center justify-between gap-3">
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 flex-1">
          <!-- Work Mode Filter -->
          <select id="filter-work-mode" class="rounded-xl bg-charcoal border border-white/10 focus:border-purple-400/60 px-3.5 py-2.5 text-sm text-zinc-200 outline-none">
            <option value="All">Work Mode: All</option>
            <option value="Remote">Remote Only</option>
            <option value="Hybrid">Hybrid</option>
            <option value="On-site">On-site</option>
          </select>

          <!-- Category Filter -->
          <select id="filter-category" class="rounded-xl bg-charcoal border border-white/10 focus:border-purple-400/60 px-3.5 py-2.5 text-sm text-zinc-200 outline-none">
            <option value="All">Category: All Roles</option>
            <option value="AI & Data">AI &amp; Data</option>
            <option value="Strategy">Strategy &amp; Finance</option>
            <option value="Engineering">Engineering</option>
            <option value="Design">UI/UX &amp; Design</option>
            <option value="Product">Product Management</option>
            <option value="Marketing">Marketing &amp; Growth</option>
            <option value="Content">Content &amp; Media</option>
          </select>

          <!-- Minimum Match % Filter -->
          <select id="filter-min-match" class="rounded-xl bg-charcoal border border-white/10 focus:border-purple-400/60 px-3.5 py-2.5 text-sm text-zinc-200 outline-none">
            <option value="0">Min Match: Any %</option>
            <option value="50">50%+ Match</option>
            <option value="70">70%+ Strong Match</option>
            <option value="85">85%+ Top Tier</option>
          </select>
        </div>

        <!-- Sort Dropdown -->
        <div class="flex items-center gap-2 lg:pl-3 lg:border-l lg:border-white/10">
          <label for="sort-jobs" class="text-xs text-zinc-400 whitespace-nowrap">Sort by:</label>
          <select id="sort-jobs" class="flex-1 lg:flex-none rounded-xl bg-charcoal border border-white/10 focus:border-sky-400/60 px-3.5 py-2.5 text-sm text-white outline-none">
            <option value="best">Best Match</option>
            <option value="pay">Highest Pay</option>
            <option value="newest">Newest</option>
          </select>
        </div>
      </div>

      <!-- Matched Jobs Grid -->
      <div id="jobs-grid" class="grid grid-cols-1 md:grid-cols-2 gap-5"></div>

      <!-- Empty Filter State -->
      <div id="jobs-empty-state" class="hidden rounded-3xl bg-white/[0.02] border border-white/10 p-12 text-center space-y-3">
        <div class="w-12 h-12 rounded-2xl bg-white/5 mx-auto flex items-center justify-center text-zinc-400">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
          </svg>
        </div>
        <h3 class="font-display text-lg font-semibold text-white">No hidden roles match these filters</h3>
        <p class="text-sm text-zinc-400 max-w-md mx-auto">Try lowering the minimum match threshold or resetting your category/work mode filters.</p>
        <button id="clear-filters-btn" type="button" class="mt-2 px-4 py-2 rounded-xl bg-purple-500/20 hover:bg-purple-500/30 text-purple-200 border border-purple-400/30 text-sm font-medium transition-all">
          Reset Filters
        </button>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- TAB 3: MY APPLICATIONS (SAVED & APPLIED TRACKER)                      -->
    <!-- ===================================================================== -->
    <section id="tab-applications" class="hidden space-y-6 animate-fade-up">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h2 class="font-display text-2xl sm:text-3xl font-bold text-white">My Applications &amp; Saved Roles</h2>
          <p class="text-sm text-zinc-400 mt-1">Track your 1-click off-market submissions and bookmarked stealth opportunities.</p>
        </div>

        <!-- Application Sub-Filter Pills -->
        <div class="inline-flex items-center gap-1 p-1 rounded-2xl bg-white/[0.04] border border-white/10 self-start">
          <button type="button" data-app-filter="all" class="app-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-semibold transition-all">All</button>
          <button type="button" data-app-filter="applied" class="app-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-semibold transition-all">Applied</button>
          <button type="button" data-app-filter="saved" class="app-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-semibold transition-all">Saved</button>
        </div>
      </div>

      <!-- Applications List -->
      <div id="applications-list" class="grid grid-cols-1 md:grid-cols-2 gap-5"></div>

      <!-- Empty Applications State -->
      <div id="applications-empty" class="hidden rounded-3xl bg-white/[0.02] border border-white/10 p-12 text-center space-y-3">
        <div class="w-12 h-12 rounded-2xl bg-purple-500/15 mx-auto flex items-center justify-center text-lavender">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M5 5a2 2 0 012-2h10a2 2 0 012 2v16l-7-3.5L5 21V5z" />
          </svg>
        </div>
        <h3 class="font-display text-lg font-semibold text-white">No saved or applied roles yet</h3>
        <p class="text-sm text-zinc-400 max-w-md mx-auto">Explore your matched hidden jobs, save interesting stealth roles, or apply in 1 click with your CV &amp; portfolio.</p>
        <button id="go-to-matches-btn" type="button" class="mt-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-purple-600 to-sky-500 text-white text-sm font-semibold shadow-lg shadow-purple-500/20 hover:opacity-95 transition-all">
          Browse Matched Jobs
        </button>
      </div>
    </section>

  </main>

  <!-- ===================================================================== -->
  <!-- MATCHING PROGRESS ANIMATION OVERLAY                                   -->
  <!-- ===================================================================== -->
  <div id="matching-overlay" class="hidden fixed inset-0 z-50 bg-obsidian/85 backdrop-blur-xl flex items-center justify-center p-4">
    <div class="w-full max-w-md rounded-3xl bg-charcoal border border-purple-400/30 p-7 sm:p-8 text-center space-y-6 shadow-2xl shadow-purple-900/40">
      <div class="relative w-16 h-16 mx-auto">
        <div class="absolute inset-0 rounded-full border-2 border-purple-500/20"></div>
        <div class="absolute inset-0 rounded-full border-2 border-t-lavender border-r-sky-400 border-b-transparent border-l-transparent animate-spin"></div>
        <div class="absolute inset-2 rounded-full bg-purple-500/15 flex items-center justify-center">
          <svg class="w-6 h-6 text-lavender" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
          </svg>
        </div>
      </div>

      <div class="space-y-2">
        <h3 class="font-display text-xl font-bold text-white">Matching Your Profile...</h3>
        <p id="matching-step-text" class="text-sm text-sky-300 font-medium">Parsing CV &amp; skill signals...</p>
      </div>

      <div class="w-full h-2 rounded-full bg-white/10 overflow-hidden">
        <div id="matching-progress-bar" class="h-full rounded-full bg-gradient-to-r from-purple-500 via-lavender to-sky-400 transition-all duration-300" style="width: 15%;"></div>
      </div>

      <div class="flex justify-center gap-4 text-xs text-zinc-400">
        <span>14 Off-Market Roles</span>
        <span>&bull;</span>
        <span>Portfolio Signal Boost</span>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- JOB DETAIL & 1-CLICK APPLY MODAL                                      -->
  <!-- ===================================================================== -->
  <div id="job-modal" class="hidden fixed inset-0 z-50 bg-black/75 backdrop-blur-md flex items-center justify-center p-3 sm:p-6 overflow-y-auto" role="dialog" aria-modal="true" aria-labelledby="modal-job-title">
    <div id="job-modal-panel" class="relative w-full max-w-2xl rounded-3xl bg-charcoal border border-white/15 shadow-2xl shadow-black/70 overflow-hidden my-auto max-h-[90vh] flex flex-col">

      <!-- Modal Header -->
      <div class="p-6 sm:p-7 border-b border-white/10 bg-gradient-to-r from-purple-600/10 via-transparent to-sky-500/10 flex items-start justify-between gap-4">
        <div class="space-y-2">
          <div class="flex items-center gap-2 flex-wrap">
            <span id="modal-stealth-tag" class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-purple-500/20 text-purple-200 border border-purple-400/30">Stealth Startup</span>
            <span id="modal-match-badge" class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-emerald-500/20 text-emerald-300 border border-emerald-400/30">92% Match</span>
            <span id="modal-posted-tag" class="text-xs text-zinc-400">2 days ago</span>
          </div>
          <h3 id="modal-job-title" class="font-display text-xl sm:text-2xl font-bold text-white leading-snug">Role Title</h3>
          <p id="modal-company-meta" class="text-sm text-zinc-300">Stealth Company &bull; Remote &bull; $110k – $150k</p>
        </div>

        <button id="close-modal-btn" type="button" class="p-2 rounded-xl bg-white/5 hover:bg-white/10 text-zinc-400 hover:text-white transition-colors shrink-0" aria-label="Close modal">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Modal Scrollable Body -->
      <div class="p-6 sm:p-7 overflow-y-auto space-y-6 flex-1">
        <!-- Overview -->
        <div class="space-y-2">
          <h4 class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Role Overview</h4>
          <p id="modal-job-desc" class="text-sm text-zinc-300 leading-relaxed"></p>
        </div>

        <!-- Highlights -->
        <div class="space-y-2">
          <h4 class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Why It's Off-Market</h4>
          <ul id="modal-job-highlights" class="space-y-1.5 text-sm text-zinc-300"></ul>
        </div>

        <!-- Skill Gap Analysis -->
        <div class="rounded-2xl bg-white/[0.03] border border-white/10 p-4 sm:p-5 space-y-3">
          <div class="flex items-center justify-between gap-2 flex-wrap">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white">Skill Gap Analysis</h4>
            <span class="text-[11px] text-zinc-400">Green = Matched &bull; Muted = Highlight in pitch</span>
          </div>
          <div id="modal-skill-analysis" class="flex flex-wrap gap-2"></div>
        </div>

        <!-- Attached Application Packet Preview -->
        <div class="rounded-2xl bg-purple-500/[0.07] border border-purple-400/25 p-4 sm:p-5 space-y-3">
          <h4 class="text-xs font-semibold uppercase tracking-wider text-purple-200">Your 1-Click Application Packet</h4>
          <div id="modal-packet-preview" class="space-y-2 text-xs text-zinc-300"></div>
          <div class="pt-1">
            <label for="modal-cover-note" class="block text-xs text-zinc-400 mb-1.5">Optional 1-line note to the hiring founder</label>
            <input id="modal-cover-note" type="text" placeholder="e.g., Excited about your stealth AI launch — check out my portfolio case study!" class="w-full rounded-xl bg-charcoal border border-white/10 focus:border-purple-400/60 px-3.5 py-2 text-sm text-white placeholder-zinc-500 outline-none" />
          </div>
        </div>
      </div>

      <!-- Modal Footer Actions -->
      <div class="p-5 sm:p-6 border-t border-white/10 bg-obsidian/60 flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-3">
        <button id="modal-save-btn" type="button" class="inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-white/[0.06] hover:bg-white/[0.12] border border-white/15 text-sm font-medium text-white transition-all">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M5 5a2 2 0 012-2h10a2 2 0 012 2v16l-7-3.5L5 21V5z" />
          </svg>
          <span>Save Role</span>
        </button>

        <button id="modal-apply-btn" type="button" class="flex-1 sm:flex-none inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-gradient-to-r from-purple-600 via-violet-500 to-sky-500 hover:from-purple-500 hover:to-sky-400 text-white font-display font-semibold text-sm shadow-lg shadow-purple-600/25 transition-all active:scale-[0.98]">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8" />
          </svg>
          <span>Apply with Uploaded CV &amp; Portfolio</span>
        </button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- APPLICATION LOGIC & SMART MATCHING ENGINE                             -->
  <!-- ===================================================================== -->
  <script>
    (function () {
      'use strict';

      // ===================================================================
      // 1. CONSTANTS & REALISTIC 14 OFF-MARKET JOBS DATASET
      // ===================================================================
      const STORAGE_KEYS = {
        PROFILE: 'hidden_opperty_profile_v1',
        SAVED: 'hidden_opperty_saved_v1',
        APPLIED: 'hidden_opperty_applied_v1',
      };

      const QUICK_SKILLS = [
        'Business Strategy',
        'Data Analysis',
        'AI & Prompt Evaluation',
        'Marketing',
        'Python',
        'React / Web Dev',
        'UI/UX Design',
        'Product Management',
        'Research',
        'Content Creation',
        'Excel / Financial Modeling',
        'Video Editing',
        'SQL',
        'Figma',
        'Growth Hacking',
        'Copywriting',
      ];

      const EXP_LEVELS = [
        'Student/Intern',
        'Junior (0-2 yrs)',
        'Mid-Level (2-5 yrs)',
        'Senior (5+ yrs)',
      ];

      /**
       * 14 realistic hidden / off-market job opportunities spanning
       * stealth startups, global remote teams, AI, strategy, product, design & engineering.
       */
      const HIDDEN_JOBS = [
        {
          id: 'ho-101',
          title: 'AI Evaluation & Reasoning Specialist',
          company: 'Stealth Frontier AI Lab',
          badge: 'Stealth AI',
          category: 'AI & Data',
          workMode: 'Remote',
          location: 'Remote (Global)',
          expLevel: 'Junior (0-2 yrs)',
          payMin: 75000,
          payMax: 115000,
          payDisplay: '$75k – $115k / yr',
          daysAgo: 1,
          requiredSkills: ['AI & Prompt Evaluation', 'Research', 'Data Analysis', 'Python', 'Copywriting'],
          preferredLinks: ['github', 'linkedin', 'portfolio'],
          description: 'Work directly with founding researchers at an unannounced foundation-model lab to design reasoning rubrics, red-team complex prompts, and evaluate frontier LLM outputs across logic and coding tasks.',
          highlights: [
            'Unlisted role sourced exclusively through Hidden Opperty talent partners.',
            'Direct mentorship from ex-DeepMind and ex-Anthropic research leads.',
            'Flexible async schedule with quarterly hardware & learning stipends.'
          ]
        },
        {
          id: 'ho-102',
          title: 'Founding Product Strategist (0→1)',
          company: 'Unannounced Series B Fintech',
          badge: 'Hidden Role',
          category: 'Strategy',
          workMode: 'Hybrid',
          location: 'London / Remote EU & India',
          expLevel: 'Mid-Level (2-5 yrs)',
          payMin: 110000,
          payMax: 148000,
          payDisplay: '$110k – $148k + Equity',
          daysAgo: 2,
          requiredSkills: ['Business Strategy', 'Product Management', 'Excel / Financial Modeling', 'Data Analysis', 'Research'],
          preferredLinks: ['linkedin', 'portfolio', 'other'],
          description: 'Partner with the CEO to shape go-to-market strategy, pricing architecture, and new product verticals before the company exits stealth in Q2.',
          highlights: [
            'Backed by Tier-1 global VCs with $42M in unannounced Series B funding.',
            'Zero public job postings — hiring strictly via curated portfolio review.',
            'Fast-track path to Head of Strategy within 18 months.'
          ]
        },
        {
          id: 'ho-103',
          title: 'Lead Product Designer (Consumer AI)',
          company: 'Stealth Consumer Social Co.',
          badge: 'Stealth',
          category: 'Design',
          workMode: 'Remote',
          location: 'Remote (Worldwide)',
          expLevel: 'Mid-Level (2-5 yrs)',
          payMin: 120000,
          payMax: 162000,
          payDisplay: '$120k – $162k + 0.5% Equity',
          daysAgo: 1,
          requiredSkills: ['UI/UX Design', 'Figma', 'Product Management', 'Research', 'React / Web Dev'],
          preferredLinks: ['design', 'portfolio', 'other'],
          description: 'Craft tactile, high-craft mobile and web interfaces for a next-generation AI social canvas. You will own the entire design language from micro-interactions to prototypes.',
          highlights: [
            'Small 7-person team with >250k waitlist users in private beta.',
            'Portfolio & craft matter more than formal credentials.',
            'Generous wellness budget and annual offsites in Lisbon & Tokyo.'
          ]
        },
        {
          id: 'ho-104',
          title: 'Management & Strategy Fellowship',
          company: 'Global Venture Studio (Invite-Only)',
          badge: 'Off-Market Fellowship',
          category: 'Strategy',
          workMode: 'Remote',
          location: 'Remote / Bengaluru / Singapore',
          expLevel: 'Student/Intern',
          payMin: 48000,
          payMax: 68000,
          payDisplay: '$48k – $68k (Pro-rated)',
          daysAgo: 3,
          requiredSkills: ['Business Strategy', 'Research', 'Excel / Financial Modeling', 'Data Analysis', 'Marketing'],
          preferredLinks: ['linkedin', 'other', 'portfolio'],
          description: 'A 6-month rotational fellowship working alongside venture studio founders on market sizing, competitive teardown decks, and launch playbooks for 3 stealth startups.',
          highlights: [
            'Designed for ambitious students, recent grads, and early-career generalists.',
            '85% conversion rate into full-time Chief of Staff or PM roles.',
            'Direct exposure to angel investors and founding teams.'
          ]
        },
        {
          id: 'ho-105',
          title: 'Frontend Systems Engineer (React)',
          company: 'Stealth Developer Tools Startup',
          badge: 'Stealth',
          category: 'Engineering',
          workMode: 'Remote',
          location: 'Remote (US / EU / APAC)',
          expLevel: 'Mid-Level (2-5 yrs)',
          payMin: 125000,
          payMax: 160000,
          payDisplay: '$125k – $160k + Equity',
          daysAgo: 2,
          requiredSkills: ['React / Web Dev', 'UI/UX Design', 'Python', 'SQL', 'Product Management'],
          preferredLinks: ['github', 'portfolio', 'linkedin'],
          description: 'Build ultra-fast browser-based developer workflows, real-time collaborative canvases, and keyboard-first UIs for an upcoming cloud IDE platform.',
          highlights: [
            'No whiteboard LeetCode — evaluation is based on your GitHub & shipped apps.',
            'Async-first engineering culture with minimal meetings.',
            'Top-of-market equity package with 10-year exercise window.'
          ]
        },
        {
          id: 'ho-106',
          title: 'Junior Quantitative Data Analyst',
          company: 'Quiet Market Intelligence Collective',
          badge: 'Hidden Role',
          category: 'AI & Data',
          workMode: 'Hybrid',
          location: 'Mumbai / Hybrid',
          expLevel: 'Junior (0-2 yrs)',
          payMin: 82000,
          payMax: 110000,
          payDisplay: '$82k – $110k / yr',
          daysAgo: 4,
          requiredSkills: ['Data Analysis', 'Python', 'SQL', 'Excel / Financial Modeling', 'Research'],
          preferredLinks: ['github', 'linkedin', 'other'],
          description: 'Transform alternative datasets, web telemetry, and financial filings into high-conviction insights for institutional partners and private equity funds.',
          highlights: [
            'Boutique 15-person analytics desk with zero public recruiting.',
            'Performance-linked annual bonus up to 25%.',
            'Hands-on exposure to modern Python & LLM data pipelines.'
          ]
        },
        {
          id: 'ho-107',
          title: 'Growth & Content Marketing Lead',
          company: 'Stealth Creator-Economy Platform',
          badge: 'Stealth',
          category: 'Marketing',
          workMode: 'Remote',
          location: 'Remote (Global)',
          expLevel: 'Mid-Level (2-5 yrs)',
          payMin: 95000,
          payMax: 132000,
          payDisplay: '$95k – $132k + Equity',
          daysAgo: 1,
          requiredSkills: ['Marketing', 'Growth Hacking', 'Content Creation', 'Copywriting', 'Data Analysis'],
          preferredLinks: ['portfolio', 'linkedin', 'other'],
          description: 'Architect viral launch campaigns, creator partnerships, and organic growth loops to scale a private monetization suite from 10k to 250k creators.',
          highlights: [
            'Full creative autonomy and direct budget ownership from Day 1.',
            'Collaborate with top YouTube, Substack, and X creators.',
            'Unlisted role shared privately with curated talent networks.'
          ]
        },
        {
          id: 'ho-108',
          title: 'Research & Financial Modeling Associate',
          company: 'Invite-Only Climate Tech Fund',
          badge: 'Off-Market',
          category: 'Strategy',
          workMode: 'Hybrid',
          location: 'Singapore / Hybrid',
          expLevel: 'Junior (0-2 yrs)',
          payMin: 90000,
          payMax: 122000,
          payDisplay: '$90k – $122k / yr',
          daysAgo: 5,
          requiredSkills: ['Excel / Financial Modeling', 'Research', 'Business Strategy', 'Data Analysis'],
          preferredLinks: ['linkedin', 'other'],
          description: 'Build bottom-up unit economics models, conduct technical diligence on energy-storage startups, and author quarterly memos for fund LPs.',
          highlights: [
            'Work directly with two General Partners deploying a $180M fund.',
            'Opportunity to earn carry after year one.',
            'Strong focus on independent thinking and writing clarity.'
          ]
        },
        {
          id: 'ho-109',
          title: 'Senior Applied ML & Python Engineer',
          company: 'Stealth Multimodal AI Startup',
          badge: 'Stealth AI',
          category: 'Engineering',
          workMode: 'Remote',
          location: 'Remote (Global)',
          expLevel: 'Senior (5+ yrs)',
          payMin: 165000,
          payMax: 215000,
          payDisplay: '$165k – $215k + Equity',
          daysAgo: 2,
          requiredSkills: ['Python', 'AI & Prompt Evaluation', 'Data Analysis', 'Research', 'SQL'],
          preferredLinks: ['github', 'portfolio', 'linkedin'],
          description: 'Design low-latency inference pipelines, multimodal retrieval systems, and evaluation harnesses for a voice-and-vision AI assistant entering private enterprise pilots.',
          highlights: [
            'Dedicated H100 compute cluster and lean research-to-prod cycle.',
            'Hiring confidentially ahead of Seed+ announcement.',
            '4-day deep work culture with optional Friday lab experiments.'
          ]
        },
        {
          id: 'ho-110',
          title: 'Short-Form Video & Brand Storyteller',
          company: 'Boutique AI Media Collective',
          badge: 'Hidden Role',
          category: 'Content',
          workMode: 'Remote',
          location: 'Remote (Anywhere)',
          expLevel: 'Student/Intern',
          payMin: 52000,
          payMax: 78000,
          payDisplay: '$52k – $78k / yr',
          daysAgo: 3,
          requiredSkills: ['Video Editing', 'Content Creation', 'Copywriting', 'Marketing', 'UI/UX Design'],
          preferredLinks: ['portfolio', 'design', 'other'],
          description: 'Produce sharp product launch trailers, founder documentaries, and high-retention short-form visual essays for stealth tech brands.',
          highlights: [
            'Reel & visual taste outweigh years of corporate experience.',
            'Work with 6+ breakout AI startups before they go viral.',
            'Latest Mac Studio / editing suite provided on onboarding.'
          ]
        },
        {
          id: 'ho-111',
          title: 'Associate Product Manager (Unadvertised)',
          company: 'Unlisted B2B SaaS Scaleup',
          badge: 'Hidden Role',
          category: 'Product',
          workMode: 'Remote',
          location: 'Remote (EMEA / APAC)',
          expLevel: 'Junior (0-2 yrs)',
          payMin: 92000,
          payMax: 124000,
          payDisplay: '$92k – $124k / yr',
          daysAgo: 2,
          requiredSkills: ['Product Management', 'Data Analysis', 'UI/UX Design', 'Business Strategy', 'SQL'],
          preferredLinks: ['portfolio', 'linkedin', 'other'],
          description: 'Own the onboarding and self-serve activation roadmap for a profitable $35M ARR workflow platform expanding into AI copilots.',
          highlights: [
            'Bootstrapped & profitable — zero layoff risk, high autonomy.',
            'Direct weekly product reviews with the CPO.',
            'Clear 12-month progression to Senior PM.'
          ]
        },
        {
          id: 'ho-112',
          title: 'UX Researcher & Prototype Designer',
          company: 'Stealth HealthTech Lab',
          badge: 'Stealth',
          category: 'Design',
          workMode: 'Hybrid',
          location: 'Bengaluru / Hybrid',
          expLevel: 'Mid-Level (2-5 yrs)',
          payMin: 102000,
          payMax: 136000,
          payDisplay: '$102k – $136k + Equity',
          daysAgo: 6,
          requiredSkills: ['UI/UX Design', 'Research', 'Figma', 'Product Management', 'Content Creation'],
          preferredLinks: ['design', 'portfolio', 'linkedin'],
          description: 'Lead qualitative user discovery with clinicians and patients, translating complex diagnostic workflows into calm, intuitive consumer health tools.',
          highlights: [
            'Mission-driven stealth lab founded by Stanford & IIT alumni.',
            'High-impact role shaping a category-defining product.',
            'Comprehensive health & family wellness coverage.'
          ]
        },
        {
          id: 'ho-113',
          title: 'Technical Content & AI DevRel Strategist',
          company: 'Global API Infrastructure Protocol',
          badge: 'Off-Market',
          category: 'Content',
          workMode: 'Remote',
          location: 'Remote (Global)',
          expLevel: 'Mid-Level (2-5 yrs)',
          payMin: 100000,
          payMax: 140000,
          payDisplay: '$100k – $140k / yr',
          daysAgo: 4,
          requiredSkills: ['Content Creation', 'Copywriting', 'AI & Prompt Evaluation', 'React / Web Dev', 'Marketing'],
          preferredLinks: ['github', 'portfolio', 'other'],
          description: 'Write interactive technical guides, build showcase demos, and host builder workshops for a stealth API layer powering autonomous agents.',
          highlights: [
            'Ideal hybrid role for builders who love writing and teaching.',
            'Travel stipend for global developer conferences.',
            'Sourced exclusively from portfolio & GitHub signals.'
          ]
        },
        {
          id: 'ho-114',
          title: 'Founding Full-Stack Engineer',
          company: 'Stealth Enterprise Automation Co.',
          badge: 'Stealth Founding',
          category: 'Engineering',
          workMode: 'On-site',
          location: 'San Francisco / Bengaluru Hub',
          expLevel: 'Senior (5+ yrs)',
          payMin: 155000,
          payMax: 205000,
          payDisplay: '$155k – $205k + 1.2% Equity',
          daysAgo: 1,
          requiredSkills: ['React / Web Dev', 'Python', 'SQL', 'Product Management', 'AI & Prompt Evaluation'],
          preferredLinks: ['github', 'linkedin', 'portfolio'],
          description: 'Join as Engineer #3 to architect multi-agent enterprise automations, customer dashboards, and resilient backend APIs alongside repeat founders.',
          highlights: [
            'Significant founding-engineer equity & technical leadership track.',
            'In-person studio energy with catered meals and zero bureaucracy.',
            'Direct customer co-creation with Fortune 500 design partners.'
          ]
        }
      ];

      // ===================================================================
      // 2. APPLICATION STATE
      // ===================================================================
      let state = {
        activeTab: 'profile',
        appSubFilter: 'all',
        activeModalJobId: null,
        profile: {
          name: '',
          title: '',
          expLevel: 'Mid-Level (2-5 yrs)',
          workMode: 'Remote',
          location: '',
          skills: [],
          cvFileName: '',
          cvFileSize: '',
          cvText: '',
          links: {
            portfolio: '',
            linkedin: '',
            github: '',
            design: '',
            other: '',
          },
        },
        savedIds: [],
        appliedMap: {}, // { [jobId]: { appliedAt, cvUsed, linksCount, note } }
      };

      // ===================================================================
      // 3. DOM ELEMENT REFERENCES
      // ===================================================================
      const dom = {
        navTabs: document.querySelectorAll('.nav-tab'),
        brandHomeBtn: document.getElementById('brand-home-btn'),
        navMatchCount: document.getElementById('nav-match-count'),
        navAppCount: document.getElementById('nav-app-count'),
        sections: {
          profile: document.getElementById('tab-profile'),
          matches: document.getElementById('tab-matches'),
          applications: document.getElementById('tab-applications'),
        },
        // Profile inputs
        fillSampleBtn: document.getElementById('fill-sample-btn'),
        resetProfileBtn: document.getElementById('reset-profile-btn'),
        dropzone: document.getElementById('dropzone'),
        cvFileInput: document.getElementById('cv-file-input'),
        cvStatusPill: document.getElementById('cv-status-pill'),
        uploadedFileCard: document.getElementById('uploaded-file-card'),
        uploadedFileName: document.getElementById('uploaded-file-name'),
        uploadedFileMeta: document.getElementById('uploaded-file-meta'),
        removeFileBtn: document.getElementById('remove-file-btn'),
        suggestedSkillsBox: document.getElementById('suggested-skills-box'),
        suggestedSkillsList: document.getElementById('suggested-skills-list'),
        addAllSuggestedBtn: document.getElementById('add-all-suggested-btn'),
        togglePasteBtn: document.getElementById('toggle-paste-btn'),
        pasteChevron: document.getElementById('paste-chevron'),
        pasteResumeWrapper: document.getElementById('paste-resume-wrapper'),
        cvTextInput: document.getElementById('cv-text-input'),
        cvWordCount: document.getElementById('cv-word-count'),
        scanTextSkillsBtn: document.getElementById('scan-text-skills-btn'),
        customSkillInput: document.getElementById('custom-skill-input'),
        addCustomSkillBtn: document.getElementById('add-custom-skill-btn'),
        selectedSkillsContainer: document.getElementById('selected-skills-container'),
        selectedSkillCount: document.getElementById('selected-skill-count'),
        quickSkillsContainer: document.getElementById('quick-skills-container'),
        candidateName: document.getElementById('candidate-name'),
        candidateTitle: document.getElementById('candidate-title'),
        candidateExp: document.getElementById('candidate-exp'),
        candidateWorkMode: document.getElementById('candidate-work-mode'),
        candidateLocation: document.getElementById('candidate-location'),
        linkInputs: {
          portfolio: document.getElementById('link-portfolio'),
          linkedin: document.getElementById('link-linkedin'),
          github: document.getElementById('link-github'),
          design: document.getElementById('link-design'),
          other: document.getElementById('link-other'),
        },
        verifiedLinksCount: document.getElementById('verified-links-count'),
        readinessLabel: document.getElementById('readiness-label'),
        readinessBar: document.getElementById('readiness-bar'),
        analyzeMatchBtn: document.getElementById('analyze-match-btn'),
        // Matches dashboard
        matchProfileSummary: document.getElementById('match-profile-summary'),
        matchTopInsight: document.getElementById('match-top-insight'),
        editProfileShortcut: document.getElementById('edit-profile-shortcut'),
        filterWorkMode: document.getElementById('filter-work-mode'),
        filterCategory: document.getElementById('filter-category'),
        filterMinMatch: document.getElementById('filter-min-match'),
        sortJobs: document.getElementById('sort-jobs'),
        jobsGrid: document.getElementById('jobs-grid'),
        jobsEmptyState: document.getElementById('jobs-empty-state'),
        clearFiltersBtn: document.getElementById('clear-filters-btn'),
        // Applications tab
        appFilterBtns: document.querySelectorAll('.app-filter-btn'),
        applicationsList: document.getElementById('applications-list'),
        applicationsEmpty: document.getElementById('applications-empty'),
        goToMatchesBtn: document.getElementById('go-to-matches-btn'),
        // Matching Overlay
        matchingOverlay: document.getElementById('matching-overlay'),
        matchingStepText: document.getElementById('matching-step-text'),
        matchingProgressBar: document.getElementById('matching-progress-bar'),
        // Modal
        jobModal: document.getElementById('job-modal'),
        closeModalBtn: document.getElementById('close-modal-btn'),
        modalStealthTag: document.getElementById('modal-stealth-tag'),
        modalMatchBadge: document.getElementById('modal-match-badge'),
        modalPostedTag: document.getElementById('modal-posted-tag'),
        modalJobTitle: document.getElementById('modal-job-title'),
        modalCompanyMeta: document.getElementById('modal-company-meta'),
        modalJobDesc: document.getElementById('modal-job-desc'),
        modalJobHighlights: document.getElementById('modal-job-highlights'),
        modalSkillAnalysis: document.getElementById('modal-skill-analysis'),
        modalPacketPreview: document.getElementById('modal-packet-preview'),
        modalCoverNote: document.getElementById('modal-cover-note'),
        modalSaveBtn: document.getElementById('modal-save-btn'),
        modalApplyBtn: document.getElementById('modal-apply-btn'),
        toastContainer: document.getElementById('toast-container'),
      };

      // ===================================================================
      // 4. UTILITIES: TOASTS, STORAGE, VALIDATION & TEXT PARSING
      // ===================================================================

      /**
       * Show a sleek non-blocking toast notification (replaces alert()).
       */
      function showToast(message, type = 'info') {
        const colors = {
          success: 'border-emerald-400/40 bg-emerald-950/90 text-emerald-100',
          info: 'border-purple-400/40 bg-charcoal/95 text-zinc-100',
          warning: 'border-amber-400/40 bg-amber-950/90 text-amber-100',
        };
        const icon =
          type === 'success'
            ? '<span class="text-emerald-400 font-bold">✓</span>'
            : type === 'warning'
            ? '<span class="text-amber-400 font-bold">!</span>'
            : '<span class="text-lavender font-bold">✦</span>';

        const toast = document.createElement('div');
        toast.className = `pointer-events-auto flex items-center gap-2.5 px-4 py-3 rounded-2xl border backdrop-blur-xl shadow-xl text-sm font-medium animate-fade-up ${colors[type] || colors.info}`;
        toast.innerHTML = `${icon}<span>${escapeHtml(message)}</span>`;
        dom.toastContainer.appendChild(toast);

        setTimeout(() => {
          toast.classList.add('opacity-0', 'translate-y-2', 'transition-all', 'duration-300');
          setTimeout(() => toast.remove(), 300);
        }, 3200);
      }

      /**
       * Basic HTML escaping for user-provided strings.
       */
      function escapeHtml(str) {
        return String(str || '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#039;');
      }

      /**
       * Check if a portfolio/social link looks valid.
       */
      function isValidLink(val) {
        const trimmed = (val || '').trim();
        if (!trimmed) return false;
        return /^(https?:\/\/)?([\w-]+\.)+[\w-]{2,}(\/.*)?$/i.test(trimmed);
      }

      /**
       * Format byte sizes cleanly.
       */
      function formatBytes(bytes) {
        if (!bytes || bytes === 0) return '0 KB';
        const kb = bytes / 1024;
        if (kb < 1024) return `${Math.max(1, Math.round(kb))} KB`;
        return `${(kb / 1024).toFixed(1)} MB`;
      }

      /**
       * Persist state safely to localStorage.
       */
      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEYS.PROFILE, JSON.stringify(state.profile));
          localStorage.setItem(STORAGE_KEYS.SAVED, JSON.stringify(state.savedIds));
          localStorage.setItem(STORAGE_KEYS.APPLIED, JSON.stringify(state.appliedMap));
        } catch (err) {
          console.warn('Could not persist to localStorage:', err);
        }
      }

      /**
       * Load state safely from localStorage.
       */
      function loadState() {
        try {
          const savedProfile = localStorage.getItem(STORAGE_KEYS.PROFILE);
          const savedIds = localStorage.getItem(STORAGE_KEYS.SAVED);
          const appliedMap = localStorage.getItem(STORAGE_KEYS.APPLIED);

          if (savedProfile) {
            const parsed = JSON.parse(savedProfile);
            state.profile = {
              ...state.profile,
              ...parsed,
              links: { ...state.profile.links, ...(parsed.links || {}) },
              skills: Array.isArray(parsed.skills) ? parsed.skills : [],
            };
          }
          if (savedIds) {
            const parsedIds = JSON.parse(savedIds);
            if (Array.isArray(parsedIds)) state.savedIds = parsedIds;
          }
          if (appliedMap) {
            const parsedApplied = JSON.parse(appliedMap);
            if (parsedApplied && typeof parsedApplied === 'object') state.appliedMap = parsedApplied;
          }
        } catch (err) {
          console.warn('Could not load saved state:', err);
        }
      }

      /**
       * Detect relevant skills from arbitrary text (CV text or filename).
       */
      function extractSkillsFromText(rawText) {
        const lower = (rawText || '').toLowerCase();
        const keywordMap = {
          'Business Strategy': ['strategy', 'strategic', 'gtm', 'go-to-market', 'consulting', 'roadmap', 'venture'],
          'Data Analysis': ['data analysis', 'analytics', 'tableau', 'power bi', 'pandas', 'metrics', 'kpi', 'dashboard'],
          'AI & Prompt Evaluation': ['ai', 'llm', 'prompt', 'gpt', 'claude', 'machine learning', 'ml', 'nlp', 'evaluation'],
          'Marketing': ['marketing', 'brand', 'campaign', 'seo', 'social media', 'acquisition'],
          'Python': ['python', 'django', 'fastapi', 'numpy', 'scikit', 'jupyter'],
          'React / Web Dev': ['react', 'javascript', 'typescript', 'next.js', 'tailwind', 'frontend', 'full-stack', 'html', 'css', 'web dev'],
          'UI/UX Design': ['ui/ux', 'ux', 'ui design', 'wireframe', 'prototype', 'design system', 'interaction'],
          'Product Management': ['product management', 'product manager', 'prd', 'agile', 'scrum', 'user stories', 'backlog'],
          'Research': ['research', 'user research', 'market research', 'qualitative', 'quantitative', 'diligence'],
          'Content Creation': ['content', 'storytelling', 'newsletter', 'creator', 'youtube', 'blog'],
          'Excel / Financial Modeling': ['excel', 'financial model', 'valuation', 'dcf', 'finance', 'forecasting'],
          'Video Editing': ['video', 'premiere', 'after effects', 'davinci', 'capcut', 'motion'],
          'SQL': ['sql', 'postgres', 'bigquery', 'snowflake', 'database'],
          'Figma': ['figma', 'framer', 'sketch'],
          'Growth Hacking': ['growth', 'funnel', 'a/b test', 'conversion', 'retention', 'viral'],
          'Copywriting': ['copywriting', 'copy', 'editorial', 'writing', 'messaging'],
        };

        const detected = [];
        Object.entries(keywordMap).forEach(([skill, keywords]) => {
          if (keywords.some((kw) => lower.includes(kw))) {
            detected.push(skill);
          }
        });
        return detected;
      }

      // ===================================================================
      // 5. SMART MATCHING ENGINE (0–99%)
      // ===================================================================

      /**
       * Compute a detailed match breakdown for a given job against current profile.
       */
      function computeJobMatch(job) {
        const profile = state.profile;
        const selectedLower = profile.skills.map((s) => s.toLowerCase());
        const combinedText = `${profile.cvText} ${profile.title} ${profile.cvFileName}`.toLowerCase();
        const detectedFromCv = extractSkillsFromText(combinedText).map((s) => s.toLowerCase());

        // 1. Skill Overlap (up to 56 pts)
        const matchedSkills = [];
        const missingSkills = [];

        job.requiredSkills.forEach((reqSkill) => {
          const reqLower = reqSkill.toLowerCase();
          const reqTokens = reqLower.split(/[\s/&]+/).filter((t) => t.length > 2);

          const directMatch =
            selectedLower.some((s) => s === reqLower || s.includes(reqLower) || reqLower.includes(s)) ||
            detectedFromCv.includes(reqLower) ||
            reqTokens.some((tok) => combinedText.includes(tok));

          if (directMatch) {
            matchedSkills.push(reqSkill);
          } else {
            missingSkills.push(reqSkill);
          }
        });

        const skillRatio = job.requiredSkills.length > 0 ? matchedSkills.length / job.requiredSkills.length : 0;
        const skillPoints = Math.round(skillRatio * 56);

        // 2. Experience Level Compatibility (up to 18 pts)
        const userExpIdx = EXP_LEVELS.indexOf(profile.expLevel);
        const jobExpIdx = EXP_LEVELS.indexOf(job.expLevel);
        const expDiff = Math.abs(userExpIdx - jobExpIdx);
        let expPoints = 6;
        let expMatchLabel = '';
        if (expDiff === 0) {
          expPoints = 18;
          expMatchLabel = 'Exact experience match';
        } else if (expDiff === 1) {
          expPoints = 13;
          expMatchLabel = 'Strong level fit';
        } else {
          expPoints = 6;
        }

        // 3. Work Mode Preference (up to 11 pts)
        let workModePoints = 5;
        let workModeMatched = false;
        if (profile.workMode === 'Any' || profile.workMode === job.workMode) {
          workModePoints = 11;
          workModeMatched = true;
        } else if (job.workMode === 'Remote' && profile.workMode === 'Hybrid') {
          workModePoints = 8;
        }

        // 4. Portfolio Completeness Bonus (up to 14 pts)
        const verifiedKeys = Object.entries(profile.links)
          .filter(([, url]) => isValidLink(url))
          .map(([key]) => key);

        const relevantLinksMatched = job.preferredLinks.filter((k) => verifiedKeys.includes(k));
        let portfolioPoints = 0;
        if (relevantLinksMatched.length > 0) {
          portfolioPoints = Math.min(14, relevantLinksMatched.length * 6 + (verifiedKeys.length >= 3 ? 2 : 0));
        } else if (verifiedKeys.length > 0) {
          portfolioPoints = Math.min(8, verifiedKeys.length * 3);
        }

        // Bonus for having an uploaded CV or rich resume text
        const cvBonus = profile.cvFileName || (profile.cvText && profile.cvText.trim().length > 40) ? 4 : 0;

        // Combine & clamp between 22 and 99
        let rawScore = skillPoints + expPoints + workModePoints + portfolioPoints + cvBonus;
        // If user hasn't entered any skills or CV yet, keep baseline realistic
        if (profile.skills.length === 0 && !profile.cvFileName && !profile.cvText.trim()) {
          rawScore = Math.min(58, Math.max(32, expPoints + workModePoints + 24));
        }

        const score = Math.max(22, Math.min(99, rawScore));

        // Build "Why You Matched" pills
        const reasons = [];
        if (matchedSkills.length > 0) {
          reasons.push(`${matchedSkills.length}/${job.requiredSkills.length} key skills`);
        }
        if (portfolioPoints >= 6) {
          reasons.push('Portfolio boost');
        }
        if (expMatchLabel) {
          reasons.push(expMatchLabel);
        }
        if (workModeMatched) {
          reasons.push(`${job.workMode} fit`);
        }

        return {
          ...job,
          score,
          matchedSkills,
          missingSkills,
          reasons,
          portfolioPoints,
          verifiedLinksCount: verifiedKeys.length,
        };
      }

      // ===================================================================
      // 6. UI RENDERING FUNCTIONS
      // ===================================================================

      /**
       * Switch active navigation tab and update visual styles.
       */
      function switchTab(tabName) {
        state.activeTab = tabName;

        Object.entries(dom.sections).forEach(([key, el]) => {
          if (key === tabName) {
            el.classList.remove('hidden');
          } else {
            el.classList.add('hidden');
          }
        });

        dom.navTabs.forEach((btn) => {
          const isActive = btn.dataset.tab === tabName;
          if (isActive) {
            btn.className =
              'nav-tab flex items-center gap-2 px-3.5 py-2 rounded-xl text-sm font-semibold transition-all whitespace-nowrap bg-gradient-to-r from-purple-500/25 to-sky-500/20 text-white border border-purple-400/35 shadow-sm';
          } else {
            btn.className =
              'nav-tab flex items-center gap-2 px-3.5 py-2 rounded-xl text-sm font-medium transition-all whitespace-nowrap text-zinc-400 hover:text-white hover:bg-white/[0.05] border border-transparent';
          }
        });

        if (tabName === 'matches') renderMatchedJobs();
        if (tabName === 'applications') renderApplications();

        window.scrollTo({ top: 0, behavior: 'smooth' });
      }

      /**
       * Sync form inputs from state.profile.
       */
      function hydrateProfileUI() {
        const p = state.profile;
        dom.candidateName.value = p.name || '';
        dom.candidateTitle.value = p.title || '';
        dom.candidateExp.value = p.expLevel || 'Mid-Level (2-5 yrs)';
        dom.candidateWorkMode.value = p.workMode || 'Remote';
        dom.candidateLocation.value = p.location || '';
        dom.cvTextInput.value = p.cvText || '';

        Object.entries(dom.linkInputs).forEach(([key, input]) => {
          input.value = p.links[key] || '';
        });

        if (p.cvFileName) {
          dom.uploadedFileCard.classList.remove('hidden');
          dom.uploadedFileName.textContent = p.cvFileName;
          dom.uploadedFileMeta.textContent = `${p.cvFileSize || 'Uploaded'} • Ready for matching`;
          dom.cvStatusPill.textContent = '✓ CV Attached';
          dom.cvStatusPill.className =
            'hidden sm:inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-emerald-500/15 text-emerald-300 border border-emerald-400/30';
        } else {
          dom.uploadedFileCard.classList.add('hidden');
          dom.cvStatusPill.textContent = 'No file yet';
          dom.cvStatusPill.className =
            'hidden sm:inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-medium bg-zinc-800/80 text-zinc-400 border border-white/10';
        }

        updateWordCount();
        updateLinkBadges();
        renderSkillChips();
        updateReadinessAndBadges();
      }

      /**
       * Render selected skills and quick-add skill chips.
       */
      function renderSkillChips() {
        const selected = state.profile.skills;
        dom.selectedSkillCount.textContent = `${selected.length} selected`;

        if (selected.length === 0) {
          dom.selectedSkillsContainer.innerHTML =
            '<span class="text-xs text-zinc-500 self-center">No skills selected yet. Click chips below or type above.</span>';
        } else {
          dom.selectedSkillsContainer.innerHTML = selected
            .map(
              (skill) => `
              <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-purple-500/20 text-purple-100 border border-purple-400/35 text-xs font-medium">
                <span>${escapeHtml(skill)}</span>
                <button type="button" data-remove-skill="${escapeHtml(skill)}" class="hover:text-white text-purple-300 transition-colors focus:outline-none" aria-label="Remove ${escapeHtml(skill)}">&times;</button>
              </span>
            `
            )
            .join('');
        }

        dom.quickSkillsContainer.innerHTML = QUICK_SKILLS.map((skill) => {
          const isSelected = selected.some((s) => s.toLowerCase() === skill.toLowerCase());
          return `
            <button type="button" data-quick-skill="${escapeHtml(skill)}" class="px-3 py-1.5 rounded-xl text-xs font-medium transition-all border ${
              isSelected
                ? 'bg-purple-500/25 text-purple-100 border-purple-400/45 shadow-sm shadow-purple-500/10'
                : 'bg-white/[0.04] hover:bg-white/[0.09] text-zinc-300 border-white/10'
            }">
              ${isSelected ? '✓ ' : '+ '}${escapeHtml(skill)}
            </button>
          `;
        }).join('');
      }

      /**
       * Update verified link badges & verified count.
       */
      function updateLinkBadges() {
        let verifiedCount = 0;
        Object.entries(dom.linkInputs).forEach(([key, input]) => {
          const badgeEl = document.getElementById(input.dataset.badge);
          const valid = isValidLink(input.value);
          if (valid) {
            verifiedCount++;
            badgeEl.classList.remove('hidden');
            badgeEl.classList.add('inline-flex');
          } else {
            badgeEl.classList.add('hidden');
            badgeEl.classList.remove('inline-flex');
          }
        });
        dom.verifiedLinksCount.textContent = `${verifiedCount} verified`;
      }

      /**
       * Update word count for pasted CV text.
       */
      function updateWordCount() {
        const text = (state.profile.cvText || '').trim();
        const words = text ? text.split(/\s+/).length : 0;
        dom.cvWordCount.textContent = `${words} word${words === 1 ? '' : 's'} scanned`;
      }

      /**
       * Update profile readiness bar and navbar badges.
       */
      function updateReadinessAndBadges() {
        const p = state.profile;
        let readiness = 10;
        if (p.name.trim()) readiness += 10;
        if (p.title.trim()) readiness += 10;
        if (p.cvFileName || p.cvText.trim().length > 25) readiness += 25;
        if (p.skills.length >= 1) readiness += Math.min(25, p.skills.length * 6);
        const linkCount = Object.values(p.links).filter((v) => isValidLink(v)).length;
        readiness += Math.min(20, linkCount * 7);
        readiness = Math.min(100, readiness);

        dom.readinessLabel.textContent = `${readiness}% Ready`;
        dom.readinessBar.style.width = `${readiness}%`;

        // Update nav badges
        const scored = HIDDEN_JOBS.map(computeJobMatch);
        const strongMatches = scored.filter((j) => j.score >= 60).length;
        dom.navMatchCount.textContent = strongMatches > 0 ? strongMatches : HIDDEN_JOBS.length;

        const uniqueTracked = new Set([...state.savedIds, ...Object.keys(state.appliedMap)]);
        dom.navAppCount.textContent = uniqueTracked.size;
      }

      /**
       * Render circular SVG match ring based on score.
       */
      function getMatchRingSvg(score) {
        const radius = 22;
        const circumference = 2 * Math.PI * radius;
        const offset = circumference - (score / 100) * circumference;

        let strokeClass = 'stroke-zinc-400';
        let textClass = 'text-zinc-200';
        if (score >= 80) {
          strokeClass = 'stroke-emerald-400';
          textClass = 'text-emerald-300';
        } else if (score >= 65) {
          strokeClass = 'stroke-lavender';
          textClass = 'text-purple-200';
        } else if (score >= 50) {
          strokeClass = 'stroke-sky-400';
          textClass = 'text-sky-300';
        }

        return `
          <div class="relative w-14 h-14 shrink-0 flex items-center justify-center">
            <svg class="w-14 h-14 -rotate-90" viewBox="0 0 52 52">
              <circle cx="26" cy="26" r="${radius}" fill="none" stroke="currentColor" stroke-width="4" class="text-white/10" />
              <circle cx="26" cy="26" r="${radius}" fill="none" stroke-width="4" stroke-linecap="round"
                stroke-dasharray="${circumference.toFixed(1)}"
                stroke-dashoffset="${offset.toFixed(1)}"
                class="${strokeClass} transition-all duration-700" />
            </svg>
            <span class="absolute text-xs font-bold ${textClass}">${score}%</span>
          </div>
        `;
      }

      /**
       * Render the Matched Jobs dashboard with active filters & sorting.
       */
      function renderMatchedJobs() {
        const workModeFilter = dom.filterWorkMode.value;
        const categoryFilter = dom.filterCategory.value;
        const minMatch = parseInt(dom.filterMinMatch.value, 10) || 0;
        const sortBy = dom.sortJobs.value;

        let scoredJobs = HIDDEN_JOBS.map(computeJobMatch);

        // Update summary banner
        const topJob = [...scoredJobs].sort((a, b) => b.score - a.score)[0];
        const strongCount = scoredJobs.filter((j) => j.score >= 70).length;
        const p = state.profile;

        dom.matchProfileSummary.textContent = p.name
          ? `Personalized for ${p.name} • ${p.skills.length} skills • ${Object.values(p.links).filter(isValidLink).length} verified links`
          : `Showing ${HIDDEN_JOBS.length} off-market opportunities • Add your CV & skills for deeper accuracy`;

        dom.matchTopInsight.textContent =
          strongCount > 0
            ? `You have ${strongCount} strong hidden match${strongCount === 1 ? '' : 'es'} (70%+). Top match: ${topJob.title} at ${topJob.score}%.`
            : `Top current match: ${topJob.title} (${topJob.score}%). Add more skills or portfolio links to unlock 85%+ matches.`;

        // Filter
        let filtered = scoredJobs.filter((job) => {
          if (workModeFilter !== 'All' && job.workMode !== workModeFilter) return false;
          if (categoryFilter !== 'All' && job.category !== categoryFilter) return false;
          if (job.score < minMatch) return false;
          return true;
        });

        // Sort
        if (sortBy === 'best') {
          filtered.sort((a, b) => b.score - a.score || b.payMax - a.payMax);
        } else if (sortBy === 'pay') {
          filtered.sort((a, b) => b.payMax - a.payMax || b.score - a.score);
        } else if (sortBy === 'newest') {
          filtered.sort((a, b) => a.daysAgo - b.daysAgo || b.score - a.score);
        }

        if (filtered.length === 0) {
          dom.jobsGrid.innerHTML = '';
          dom.jobsEmptyState.classList.remove('hidden');
          return;
        }

        dom.jobsEmptyState.classList.add('hidden');
        dom.jobsGrid.innerHTML = filtered
          .map((job) => {
            const isSaved = state.savedIds.includes(job.id);
            const isApplied = Boolean(state.appliedMap[job.id]);

            return `
              <article class="group rounded-3xl bg-white/[0.03] hover:bg-white/[0.05] backdrop-blur-xl border border-white/10 hover:border-purple-400/35 p-5 sm:p-6 flex flex-col justify-between gap-5 transition-all duration-200 shadow-lg shadow-black/30">
                <div class="space-y-4">
                  <!-- Top Row: Tags & Match Ring -->
                  <div class="flex items-start justify-between gap-3">
                    <div class="space-y-2 min-w-0">
                      <div class="flex items-center gap-2 flex-wrap">
                        <span class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-purple-500/20 text-purple-200 border border-purple-400/30">
                          ✦ ${escapeHtml(job.badge)}
                        </span>
                        <span class="px-2.5 py-0.5 rounded-full text-[11px] font-medium bg-white/[0.06] text-zinc-300 border border-white/10">
                          ${escapeHtml(job.category)}
                        </span>
                        ${
                          isApplied
                            ? '<span class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-emerald-500/20 text-emerald-300 border border-emerald-400/30">Applied ✓</span>'
                            : ''
                        }
                      </div>
                      <h3 class="font-display text-lg sm:text-xl font-bold text-white group-hover:text-lavender transition-colors leading-snug">
                        ${escapeHtml(job.title)}
                      </h3>
                      <p class="text-sm text-zinc-400">${escapeHtml(job.company)}</p>
                    </div>
                    ${getMatchRingSvg(job.score)}
                  </div>

                  <!-- Compensation & Meta Pills -->
                  <div class="flex flex-wrap items-center gap-2 text-xs text-zinc-300">
                    <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-xl bg-charcoal border border-white/10 font-medium text-sky-300">
                      ${escapeHtml(job.payDisplay)}
                    </span>
                    <span class="inline-flex items-center gap-1 px-3 py-1 rounded-xl bg-charcoal border border-white/10">
                      ${escapeHtml(job.workMode)} &bull; ${escapeHtml(job.location)}
                    </span>
                    <span class="inline-flex items-center gap-1 px-3 py-1 rounded-xl bg-charcoal border border-white/10 text-zinc-400">
                      ${escapeHtml(job.expLevel)}
                    </span>
                  </div>

                  <!-- Why You Matched Breakdown -->
                  <div class="space-y-1.5 pt-1">
                    <p class="text-[11px] font-semibold uppercase tracking-wider text-zinc-500">Why You Matched</p>
                    <div class="flex flex-wrap gap-1.5">
                      ${job.matchedSkills
                        .slice(0, 3)
                        .map(
                          (s) =>
                            `<span class="px-2.5 py-1 rounded-lg text-[11px] font-medium bg-emerald-500/15 text-emerald-300 border border-emerald-400/25">✓ ${escapeHtml(
                              s
                            )}</span>`
                        )
                        .join('')}
                      ${job.reasons
                        .filter((r) => !r.includes('key skills'))
                        .slice(0, 2)
                        .map(
                          (r) =>
                            `<span class="px-2.5 py-1 rounded-lg text-[11px] font-medium bg-sky-500/10 text-sky-300 border border-sky-400/20">${escapeHtml(
                              r
                            )}</span>`
                        )
                        .join('')}
                      ${
                        job.matchedSkills.length === 0
                          ? `<span class="px-2.5 py-1 rounded-lg text-[11px] text-zinc-400 bg-white/5 border border-white/10">Add ${escapeHtml(
                              job.requiredSkills[0]
                            )} to boost score</span>`
                          : ''
                      }
                    </div>
                  </div>
                </div>

                <!-- Card Footer Actions -->
                <div class="pt-4 border-t border-white/10 flex items-center justify-between gap-3">
                  <button type="button" data-save-job="${job.id}" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-semibold transition-all border ${
                    isSaved
                      ? 'bg-purple-500/20 text-purple-200 border-purple-400/35'
                      : 'bg-white/[0.04] hover:bg-white/[0.09] text-zinc-300 border-white/10'
                  }">
                    <svg class="w-4 h-4 ${isSaved ? 'fill-purple-300 text-purple-300' : ''}" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M5 5a2 2 0 012-2h10a2 2 0 012 2v16l-7-3.5L5 21V5z" />
                    </svg>
                    <span>${isSaved ? 'Saved' : 'Save'}</span>
                  </button>

                  <button type="button" data-open-job="${job.id}" class="flex-1 sm:flex-none inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-purple-600/90 to-sky-500/90 hover:from-purple-500 hover:to-sky-400 text-white text-xs sm:text-sm font-semibold shadow-md shadow-purple-600/15 transition-all active:scale-[0.98]">
                    <span>${isApplied ? 'View Application' : 'View & Apply'}</span>
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3" />
                    </svg>
                  </button>
                </div>
              </article>
            `;
          })
          .join('');
      }

      /**
       * Render My Applications tab (Saved & Applied roles).
       */
      function renderApplications() {
        // Update sub-filter button styling
        dom.appFilterBtns.forEach((btn) => {
          const active = btn.dataset.appFilter === state.appSubFilter;
          btn.className = active
            ? 'app-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-semibold transition-all bg-purple-500/25 text-white border border-purple-400/35'
            : 'app-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-medium transition-all text-zinc-400 hover:text-white border border-transparent';
        });

        const trackedIds = Array.from(new Set([...Object.keys(state.appliedMap), ...state.savedIds]));

        const items = trackedIds
          .map((id) => {
            const job = HIDDEN_JOBS.find((j) => j.id === id);
            if (!job) return null;
            const scored = computeJobMatch(job);
            const appInfo = state.appliedMap[id] || null;
            const isSaved = state.savedIds.includes(id);
            return { ...scored, appInfo, isSaved };
          })
          .filter(Boolean)
          .filter((item) => {
            if (state.appSubFilter === 'applied') return Boolean(item.appInfo);
            if (state.appSubFilter === 'saved') return item.isSaved && !item.appInfo;
            return true;
          });

        if (items.length === 0) {
          dom.applicationsList.innerHTML = '';
          dom.applicationsEmpty.classList.remove('hidden');
          return;
        }

        dom.applicationsEmpty.classList.add('hidden');
        dom.applicationsList.innerHTML = items
          .map((item) => {
            const isApplied = Boolean(item.appInfo);
            return `
              <article class="rounded-3xl bg-white/[0.03] backdrop-blur-xl border border-white/10 p-5 sm:p-6 flex flex-col justify-between gap-4">
                <div class="space-y-3">
                  <div class="flex items-start justify-between gap-3">
                    <div class="space-y-1.5">
                      <div class="flex items-center gap-2 flex-wrap">
                        ${
                          isApplied
                            ? '<span class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-sky-500/20 text-sky-300 border border-sky-400/30">● Under Review</span>'
                            : '<span class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-purple-500/20 text-purple-200 border border-purple-400/30">★ Saved</span>'
                        }
                        <span class="text-xs font-semibold text-emerald-300">${item.score}% Match</span>
                      </div>
                      <h3 class="font-display text-lg font-bold text-white">${escapeHtml(item.title)}</h3>
                      <p class="text-xs sm:text-sm text-zinc-400">${escapeHtml(item.company)} &bull; ${escapeHtml(item.payDisplay)}</p>
                    </div>
                  </div>

                  ${
                    isApplied
                      ? `
                        <div class="rounded-2xl bg-charcoal/80 border border-white/10 p-3.5 text-xs text-zinc-300 space-y-1">
                          <p><span class="text-zinc-500">Submitted:</span> ${escapeHtml(item.appInfo.appliedAt)}</p>
                          <p><span class="text-zinc-500">Packet:</span> ${escapeHtml(item.appInfo.cvUsed)} &bull; ${item.appInfo.linksCount} verified link${item.appInfo.linksCount === 1 ? '' : 's'}</p>
                          ${
                            item.appInfo.note
                              ? `<p class="text-zinc-400 italic">"${escapeHtml(item.appInfo.note)}"</p>`
                              : ''
                          }
                        </div>
                      `
                      : `
                        <p class="text-xs text-zinc-400 leading-relaxed line-clamp-2">${escapeHtml(item.description)}</p>
                      `
                  }
                </div>

                <div class="pt-3 border-t border-white/10 flex items-center justify-between gap-3">
                  <button type="button" data-remove-tracked="${item.id}" class="text-xs font-medium text-zinc-400 hover:text-rose-300 transition-colors">
                    ${isApplied ? 'Withdraw' : 'Remove Saved'}
                  </button>
                  <button type="button" data-open-job="${item.id}" class="px-4 py-2 rounded-xl bg-white/[0.08] hover:bg-white/[0.14] text-white text-xs font-semibold border border-white/10 transition-all">
                    ${isApplied ? 'View Details' : '1-Click Apply →'}
                  </button>
                </div>
              </article>
            `;
          })
          .join('');
      }

      // ===================================================================
      // 7. JOB DETAIL MODAL & 1-CLICK APPLY
      // ===================================================================

      function openJobModal(jobId) {
        const rawJob = HIDDEN_JOBS.find((j) => j.id === jobId);
        if (!rawJob) return;

        const job = computeJobMatch(rawJob);
        state.activeModalJobId = jobId;

        dom.modalStealthTag.textContent = `✦ ${job.badge}`;
        dom.modalMatchBadge.textContent = `${job.score}% Match`;
        dom.modalPostedTag.textContent = job.daysAgo === 1 ? 'Added 1 day ago' : `Added ${job.daysAgo} days ago`;
        dom.modalJobTitle.textContent = job.title;
        dom.modalCompanyMeta.textContent = `${job.company} • ${job.workMode} (${job.location}) • ${job.payDisplay}`;
        dom.modalJobDesc.textContent = job.description;

        dom.modalJobHighlights.innerHTML = job.highlights
          .map(
            (h) => `
            <li class="flex items-start gap-2">
              <span class="text-lavender mt-0.5">✦</span>
              <span>${escapeHtml(h)}</span>
            </li>
          `
          )
          .join('');

        // Skill Gap Analysis
        dom.modalSkillAnalysis.innerHTML = [
          ...job.matchedSkills.map(
            (s) =>
              `<span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-xl text-xs font-semibold bg-emerald-500/20 text-emerald-300 border border-emerald-400/35">✓ ${escapeHtml(
                s
              )}</span>`
          ),
          ...job.missingSkills.map(
            (s) =>
              `<span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-xl text-xs font-medium bg-white/[0.04] text-zinc-400 border border-white/10">○ ${escapeHtml(
                s
              )}</span>`
          ),
        ].join('');

        // Application Packet Preview
        const p = state.profile;
        const verifiedLinks = Object.entries(p.links).filter(([, url]) => isValidLink(url));
        const cvLabel = p.cvFileName
          ? `📄 ${p.cvFileName}`
          : p.cvText.trim()
          ? '📝 Pasted Resume Text'
          : '⚠️ No CV attached yet (profile info will be sent)';

        dom.modalPacketPreview.innerHTML = `
          <div class="flex flex-wrap items-center gap-2">
            <span class="px-2.5 py-1 rounded-lg bg-charcoal border border-white/10 text-zinc-200 font-medium">${escapeHtml(
              p.name || 'Candidate Profile'
            )}</span>
            <span class="px-2.5 py-1 rounded-lg bg-charcoal border border-white/10 text-purple-200">${escapeHtml(cvLabel)}</span>
          </div>
          <div class="flex flex-wrap gap-1.5 pt-1">
            ${
              verifiedLinks.length > 0
                ? verifiedLinks
                    .map(
                      ([k]) =>
                        `<span class="px-2 py-0.5 rounded-md bg-emerald-500/15 text-emerald-300 border border-emerald-400/25 capitalize">✓ ${escapeHtml(
                          k
                        )}</span>`
                    )
                    .join('')
                : '<span class="text-zinc-500">No portfolio links attached yet.</span>'
            }
          </div>
        `;

        const existingApp = state.appliedMap[jobId];
        dom.modalCoverNote.value = existingApp ? existingApp.note || '' : '';

        updateModalButtons(jobId);

        dom.jobModal.classList.remove('hidden');
        document.body.classList.add('overflow-hidden');
      }

      function updateModalButtons(jobId) {
        const isSaved = state.savedIds.includes(jobId);
        const isApplied = Boolean(state.appliedMap[jobId]);

        dom.modalSaveBtn.innerHTML = `
          <svg class="w-4 h-4 ${isSaved ? 'fill-purple-300 text-purple-300' : ''}" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M5 5a2 2 0 012-2h10a2 2 0 012 2v16l-7-3.5L5 21V5z" />
          </svg>
          <span>${isSaved ? 'Saved' : 'Save Role'}</span>
        `;

        if (isApplied) {
          dom.modalApplyBtn.disabled = true;
          dom.modalApplyBtn.className =
            'flex-1 sm:flex-none inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-emerald-500/20 text-emerald-300 border border-emerald-400/35 font-display font-semibold text-sm cursor-default';
          dom.modalApplyBtn.innerHTML = '<span>✓ Applied — Under Review</span>';
        } else {
          dom.modalApplyBtn.disabled = false;
          dom.modalApplyBtn.className =
            'flex-1 sm:flex-none inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-gradient-to-r from-purple-600 via-violet-500 to-sky-500 hover:from-purple-500 hover:to-sky-400 text-white font-display font-semibold text-sm shadow-lg shadow-purple-600/25 transition-all active:scale-[0.98]';
          dom.modalApplyBtn.innerHTML = `
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8" />
            </svg>
            <span>Apply with Uploaded CV &amp; Portfolio</span>
          `;
        }
      }

      function closeJobModal() {
        dom.jobModal.classList.add('hidden');
        document.body.classList.remove('overflow-hidden');
        state.activeModalJobId = null;
      }

      function toggleSaveJob(jobId) {
        const idx = state.savedIds.indexOf(jobId);
        if (idx === -1) {
          state.savedIds.push(jobId);
          showToast('Role saved to My Applications', 'info');
        } else {
          state.savedIds.splice(idx, 1);
          showToast('Removed from saved roles', 'info');
        }
        saveState();
        updateReadinessAndBadges();
        if (state.activeTab === 'matches') renderMatchedJobs();
        if (state.activeTab === 'applications') renderApplications();
        if (state.activeModalJobId === jobId) updateModalButtons(jobId);
      }

      function applyToJob(jobId) {
        if (state.appliedMap[jobId]) return;
        const p = state.profile;
        const verifiedCount = Object.values(p.links).filter(isValidLink).length;
        const cvUsed = p.cvFileName || (p.cvText.trim() ? 'Pasted Resume' : 'Profile Summary');
        const note = dom.modalCoverNote.value.trim();

        const now = new Date();
        const formattedDate = now.toLocaleDateString(undefined, {
          month: 'short',
          day: 'numeric',
          year: 'numeric',
        });

        state.appliedMap[jobId] = {
          appliedAt: formattedDate,
          cvUsed,
          linksCount: verifiedCount,
          note,
        };

        saveState();
        updateReadinessAndBadges();
        updateModalButtons(jobId);
        if (state.activeTab === 'matches') renderMatchedJobs();
        if (state.activeTab === 'applications') renderApplications();

        showToast('Application sent directly to the hiring partner!', 'success');
      }

      // ===================================================================
      // 8. CV FILE UPLOAD & SKILL SUGGESTION HANDLER
      // ===================================================================
      let currentSuggestedSkills = [];

      function showSuggestedSkills(skills) {
        const filtered = skills.filter(
          (s) => !state.profile.skills.some((existing) => existing.toLowerCase() === s.toLowerCase())
        );
        currentSuggestedSkills = filtered;

        if (filtered.length === 0) {
          dom.suggestedSkillsBox.classList.add('hidden');
          return;
        }

        dom.suggestedSkillsBox.classList.remove('hidden');
        dom.suggestedSkillsList.innerHTML = filtered
          .map(
            (s) => `
            <button type="button" data-add-suggested="${escapeHtml(s)}" class="px-2.5 py-1 rounded-lg text-xs font-medium bg-sky-500/15 hover:bg-sky-500/25 text-sky-200 border border-sky-400/30 transition-all">
              + ${escapeHtml(s)}
            </button>
          `
          )
          .join('');
      }

      function handleFileUpload(file) {
        if (!file) return;
        const validExt = /\.(pdf|doc|docx|txt)$/i;
        if (!validExt.test(file.name)) {
          showToast('Please upload a .pdf, .doc, .docx, or .txt file.', 'warning');
          return;
        }

        state.profile.cvFileName = file.name;
        state.profile.cvFileSize = formatBytes(file.size);

        if (/\.txt$/i.test(file.name)) {
          try {
            const reader = new FileReader();
            reader.onload = (e) => {
              const content = String(e.target.result || '');
              state.profile.cvText = content;
              dom.cvTextInput.value = content;
              dom.pasteResumeWrapper.classList.remove('hidden');
              dom.pasteChevron.classList.add('rotate-180');
              updateWordCount();

              const detected = extractSkillsFromText(content);
              showSuggestedSkills(detected);
              saveState();
              hydrateProfileUI();
              showToast(`Parsed "${file.name}" and scanned ${detected.length} skill signals!`, 'success');
            };
            reader.onerror = () => {
              showToast('Could not read the text file. You can paste your CV text below.', 'warning');
            };
            reader.readAsText(file);
          } catch (err) {
            showToast('File read error. Please try pasting your resume text.', 'warning');
          }
        } else {
          // For PDF / DOC / DOCX: extract metadata & intelligently suggest skills from filename + common high-signal roles
          const fromName = extractSkillsFromText(file.name);
          const fallbackSuggestions =
            fromName.length >= 2
              ? fromName
              : Array.from(new Set([...fromName, 'Business Strategy', 'Data Analysis', 'AI & Prompt Evaluation', 'Product Management']));

          showSuggestedSkills(fallbackSuggestions);
          saveState();
          hydrateProfileUI();
          showToast(`Uploaded "${file.name}"! Review auto-suggested skills below.`, 'success');
        }
      }

      // ===================================================================
      // 9. MATCHING ANIMATION WORKFLOW
      // ===================================================================
      function runMatchingAnimation() {
        const steps = [
          { pct: 24, text: 'Extracting CV & keyword signals...' },
          { pct: 55, text: 'Verifying portfolio & proof-of-work links...' },
          { pct: 84, text: 'Scoring 14 off-market & stealth roles...' },
          { pct: 100, text: 'Personalizing your Hidden Opperty feed!' },
        ];

        dom.matchingOverlay.classList.remove('hidden');
        dom.matchingProgressBar.style.width = '10%';
        dom.matchingStepText.textContent = steps[0].text;

        steps.forEach((step, idx) => {
          setTimeout(() => {
            dom.matchingProgressBar.style.width = `${step.pct}%`;
            dom.matchingStepText.textContent = step.text;
          }, (idx + 1) * 320);
        });

        setTimeout(() => {
          dom.matchingOverlay.classList.add('hidden');
          switchTab('matches');
          showToast('Matching complete! Showing your top hidden opportunities.', 'success');
        }, 1550);
      }

      // ===================================================================
      // 10. EVENT LISTENERS
      // ===================================================================
      function bindEvents() {
        // Navigation tabs
        dom.navTabs.forEach((btn) => {
          btn.addEventListener('click', () => switchTab(btn.dataset.tab));
        });
        dom.brandHomeBtn.addEventListener('click', () => switchTab('profile'));
        dom.editProfileShortcut.addEventListener('click', () => switchTab('profile'));
        dom.goToMatchesBtn.addEventListener('click', () => switchTab('matches'));

        // Fill Sample Profile button
        dom.fillSampleBtn.addEventListener('click', () => {
          state.profile = {
            name: 'Ananya Verma',
            title: 'AI Product Strategist & Data Analyst',
            expLevel: 'Mid-Level (2-5 yrs)',
            workMode: 'Remote',
            location: 'Bengaluru, India / Remote Global',
            skills: [
              'Business Strategy',
              'Data Analysis',
              'AI & Prompt Evaluation',
              'Product Management',
              'Python',
              'Research',
              'UI/UX Design',
            ],
            cvFileName: 'Ananya_Verma_Product_AI_CV_2026.pdf',
            cvFileSize: '184 KB',
            cvText:
              'Product strategist and data analyst with 3+ years building AI-powered SaaS tools, running prompt evaluation benchmarks, SQL dashboards, user research, and go-to-market strategy for high-growth startups.',
            links: {
              portfolio: 'https://ananyaverma.design',
              linkedin: 'https://linkedin.com/in/ananyaverma-ai',
              github: 'https://github.com/ananyaverma',
              design: '',
              other: 'https://notion.so/ananya-ai-case-studies',
            },
          };
          dom.suggestedSkillsBox.classList.add('hidden');
          saveState();
          hydrateProfileUI();
          showToast('Sample profile loaded! Click "Analyze & Find Hidden Matches".', 'success');
        });

        // Reset Profile button
        dom.resetProfileBtn.addEventListener('click', () => {
          state.profile = {
            name: '',
            title: '',
            expLevel: 'Mid-Level (2-5 yrs)',
            workMode: 'Remote',
            location: '',
            skills: [],
            cvFileName: '',
            cvFileSize: '',
            cvText: '',
            links: { portfolio: '', linkedin: '', github: '', design: '', other: '' },
          };
          dom.cvFileInput.value = '';
          dom.suggestedSkillsBox.classList.add('hidden');
          saveState();
          hydrateProfileUI();
          showToast('Profile cleared.', 'info');
        });

        // Drag-and-Drop & File Browse
        dom.dropzone.addEventListener('click', () => dom.cvFileInput.click());
        dom.cvFileInput.addEventListener('change', (e) => {
          if (e.target.files && e.target.files[0]) {
            handleFileUpload(e.target.files[0]);
          }
        });

        ['dragenter', 'dragover'].forEach((evt) => {
          dom.dropzone.addEventListener(evt, (e) => {
            e.preventDefault();
            e.stopPropagation();
            dom.dropzone.classList.add('border-purple-400', 'bg-purple-500/10');
          });
        });

        ['dragleave', 'drop'].forEach((evt) => {
          dom.dropzone.addEventListener(evt, (e) => {
            e.preventDefault();
            e.stopPropagation();
            dom.dropzone.classList.remove('border-purple-400', 'bg-purple-500/10');
          });
        });

        dom.dropzone.addEventListener('drop', (e) => {
          const files = e.dataTransfer && e.dataTransfer.files;
          if (files && files[0]) handleFileUpload(files[0]);
        });

        dom.removeFileBtn.addEventListener('click', () => {
          state.profile.cvFileName = '';
          state.profile.cvFileSize = '';
          dom.cvFileInput.value = '';
          dom.suggestedSkillsBox.classList.add('hidden');
          saveState();
          hydrateProfileUI();
        });

        // Suggested skills click delegation
        dom.suggestedSkillsList.addEventListener('click', (e) => {
          const btn = e.target.closest('[data-add-suggested]');
          if (!btn) return;
          addSkill(btn.dataset.addSuggested);
          showSuggestedSkills(currentSuggestedSkills);
        });

        dom.addAllSuggestedBtn.addEventListener('click', () => {
          currentSuggestedSkills.forEach((s) => addSkill(s, true));
          dom.suggestedSkillsBox.classList.add('hidden');
          saveState();
          renderSkillChips();
          updateReadinessAndBadges();
          showToast('Added all suggested skills!', 'success');
        });

        // Expandable Paste Resume Text
        dom.togglePasteBtn.addEventListener('click', () => {
          dom.pasteResumeWrapper.classList.toggle('hidden');
          dom.pasteChevron.classList.toggle('rotate-180');
        });

        dom.cvTextInput.addEventListener('input', (e) => {
          state.profile.cvText = e.target.value;
          updateWordCount();
          saveState();
          updateReadinessAndBadges();
        });

        dom.scanTextSkillsBtn.addEventListener('click', () => {
          const detected = extractSkillsFromText(state.profile.cvText);
          if (detected.length === 0) {
            showToast('No known skill keywords found yet. Try adding more detail!', 'info');
            return;
          }
          showSuggestedSkills(detected);
          showToast(`Detected ${detected.length} skill signal${detected.length === 1 ? '' : 's'} from your text!`, 'success');
        });

        // Skills selector
        function addSkill(skillName, silent = false) {
          const clean = (skillName || '').trim();
          if (!clean) return;
          const exists = state.profile.skills.some((s) => s.toLowerCase() === clean.toLowerCase());
          if (!exists) {
            state.profile.skills.push(clean);
            if (!silent) {
              saveState();
              renderSkillChips();
              updateReadinessAndBadges();
            }
          }
        }

        function removeSkill(skillName) {
          state.profile.skills = state.profile.skills.filter(
            (s) => s.toLowerCase() !== skillName.toLowerCase()
          );
          saveState();
          renderSkillChips();
          updateReadinessAndBadges();
        }

        dom.addCustomSkillBtn.addEventListener('click', () => {
          addSkill(dom.customSkillInput.value);
          dom.customSkillInput.value = '';
          dom.customSkillInput.focus();
        });

        dom.customSkillInput.addEventListener('keydown', (e) => {
          if (e.key === 'Enter') {
            e.preventDefault();
            addSkill(dom.customSkillInput.value);
            dom.customSkillInput.value = '';
          }
        });

        dom.selectedSkillsContainer.addEventListener('click', (e) => {
          const btn = e.target.closest('[data-remove-skill]');
          if (btn) removeSkill(btn.dataset.removeSkill);
        });

        dom.quickSkillsContainer.addEventListener('click', (e) => {
          const btn = e.target.closest('[data-quick-skill]');
          if (!btn) return;
          const skill = btn.dataset.quickSkill;
          const exists = state.profile.skills.some((s) => s.toLowerCase() === skill.toLowerCase());
          if (exists) removeSkill(skill);
          else addSkill(skill);
        });

        // Candidate info fields
        dom.candidateName.addEventListener('input', (e) => {
          state.profile.name = e.target.value;
          saveState();
          updateReadinessAndBadges();
        });
        dom.candidateTitle.addEventListener('input', (e) => {
          state.profile.title = e.target.value;
          saveState();
          updateReadinessAndBadges();
        });
        dom.candidateExp.addEventListener('change', (e) => {
          state.profile.expLevel = e.target.value;
          saveState();
          updateReadinessAndBadges();
        });
        dom.candidateWorkMode.addEventListener('change', (e) => {
          state.profile.workMode = e.target.value;
          saveState();
          updateReadinessAndBadges();
        });
        dom.candidateLocation.addEventListener('input', (e) => {
          state.profile.location = e.target.value;
          saveState();
        });

        // Portfolio links
        Object.entries(dom.linkInputs).forEach(([key, input]) => {
          input.addEventListener('input', (e) => {
            state.profile.links[key] = e.target.value;
            updateLinkBadges();
            saveState();
            updateReadinessAndBadges();
          });
        });

        // Analyze & Find Hidden Matches CTA
        dom.analyzeMatchBtn.addEventListener('click', runMatchingAnimation);

        // Matched jobs filters & sort
        [dom.filterWorkMode, dom.filterCategory, dom.filterMinMatch, dom.sortJobs].forEach((el) => {
          el.addEventListener('change', renderMatchedJobs);
        });

        dom.clearFiltersBtn.addEventListener('click', () => {
          dom.filterWorkMode.value = 'All';
          dom.filterCategory.value = 'All';
          dom.filterMinMatch.value = '0';
          dom.sortJobs.value = 'best';
          renderMatchedJobs();
        });

        // Job grid click delegation (Save / Open Modal)
        dom.jobsGrid.addEventListener('click', (e) => {
          const saveBtn = e.target.closest('[data-save-job]');
          if (saveBtn) {
            toggleSaveJob(saveBtn.dataset.saveJob);
            return;
          }
          const openBtn = e.target.closest('[data-open-job]');
          if (openBtn) {
            openJobModal(openBtn.dataset.openJob);
          }
        });

        // Applications tab sub-filters & actions
        dom.appFilterBtns.forEach((btn) => {
          btn.addEventListener('click', () => {
            state.appSubFilter = btn.dataset.appFilter;
            renderApplications();
          });
        });

        dom.applicationsList.addEventListener('click', (e) => {
          const openBtn = e.target.closest('[data-open-job]');
          if (openBtn) {
            openJobModal(openBtn.dataset.openJob);
            return;
          }
          const removeBtn = e.target.closest('[data-remove-tracked]');
          if (removeBtn) {
            const id = removeBtn.dataset.removeTracked;
            if (state.appliedMap[id]) {
              delete state.appliedMap[id];
              showToast('Application withdrawn.', 'info');
            } else {
              state.savedIds = state.savedIds.filter((x) => x !== id);
              showToast('Removed from saved roles.', 'info');
            }
            saveState();
            updateReadinessAndBadges();
            renderApplications();
          }
        });

        // Modal controls
        dom.closeModalBtn.addEventListener('click', closeJobModal);
        dom.jobModal.addEventListener('click', (e) => {
          if (e.target === dom.jobModal) closeJobModal();
        });
        document.addEventListener('keydown', (e) => {
          if (e.key === 'Escape' && !dom.jobModal.classList.contains('hidden')) {
            closeJobModal();
          }
        });

        dom.modalSaveBtn.addEventListener('click', () => {
          if (state.activeModalJobId) toggleSaveJob(state.activeModalJobId);
        });

        dom.modalApplyBtn.addEventListener('click', () => {
          if (state.activeModalJobId) applyToJob(state.activeModalJobId);
        });
      }

      // ===================================================================
      // 11. INITIALIZATION
      // ===================================================================
      function init() {
        loadState();
        bindEvents();
        hydrateProfileUI();
        switchTab('profile');
      }

      init();
    })();
  </script>
</body>
</html>
```