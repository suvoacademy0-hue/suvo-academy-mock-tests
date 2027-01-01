<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>RRB Group-D Level-01 2026 - TCS iON CBT Mock Test</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Noto Sans Bengali -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Bengali:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'Noto Sans Bengali', 'sans-serif'],
            bn: ['Noto Sans Bengali', 'Inter', 'sans-serif'],
          },
          colors: {
            tcsBlue: '#1d4e89',
            tcsHeader: '#1e3a5f',
            tcsAccent: '#2563eb',
            tcsGreen: '#16a34a',
            tcsRed: '#dc2626',
            tcsPurple: '#7c3aed',
            tcsGrey: '#cbd5e1',
          },
        },
      },
    };
  </script>
  <style>
    /* Authentic TCS iON Palette Status Shapes */
    body {
      font-family: 'Inter', 'Noto Sans Bengali', sans-serif;
    }
    .font-bn {
      font-family: 'Noto Sans Bengali', 'Inter', sans-serif;
    }
    .tcs-badge {
      width: 36px;
      height: 32px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-weight: 600;
      font-size: 0.8rem;
      cursor: pointer;
      transition: transform 0.12s ease, box-shadow 0.12s ease;
      position: relative;
      user-select: none;
    }
    .tcs-badge:hover {
      transform: scale(1.06);
    }
    .tcs-badge.active-q {
      outline: 2px solid #0ea5e9;
      outline-offset: 2px;
    }
    /* Not Visited: Grey rounded box */
    .status-not-visited {
      background: #e2e8f0;
      color: #334155;
      border: 1px solid #cbd5e1;
      border-radius: 4px;
    }
    .dark .status-not-visited {
      background: #334155;
      color: #e2e8f0;
      border-color: #475569;
    }
    /* Not Answered: Red bottom-chamfered shape */
    .status-not-answered {
      background: linear-gradient(180deg, #ef4444 0%, #dc2626 100%);
      color: #ffffff;
      border-radius: 4px 4px 12px 12px;
    }
    /* Answered: Green top-chamfered shape */
    .status-answered {
      background: linear-gradient(180deg, #22c55e 0%, #16a34a 100%);
      color: #ffffff;
      border-radius: 12px 12px 4px 4px;
    }
    /* Marked for Review: Purple circle */
    .status-marked {
      background: linear-gradient(180deg, #8b5cf6 0%, #6d28d9 100%);
      color: #ffffff;
      border-radius: 9999px;
    }
    /* Answered & Marked for Review: Purple circle with green dot */
    .status-answered-marked {
      background: linear-gradient(180deg, #8b5cf6 0%, #6d28d9 100%);
      color: #ffffff;
      border-radius: 9999px;
    }
    .status-answered-marked::after {
      content: '';
      position: absolute;
      bottom: 1px;
      right: 1px;
      width: 10px;
      height: 10px;
      background-color: #22c55e;
      border: 2px solid #ffffff;
      border-radius: 9999px;
    }
    /* Custom thin scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: #94a3b8;
      border-radius: 999px;
    }
    .dark ::-webkit-scrollbar-thumb {
      background: #475569;
    }
  </style>
</head>
<body class="bg-slate-100 text-slate-900 dark:bg-slate-950 dark:text-slate-100 min-h-screen transition-colors duration-200">

  <!-- ==================== 1. SETUP / PRE-TEST DASHBOARD ==================== -->
  <div id="setup-screen" class="min-h-screen flex flex-col">
    <!-- Top Banner -->
    <header class="bg-[#1e3a5f] text-white shadow-md px-4 sm:px-6 py-3 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-lg bg-white/15 flex items-center justify-center font-extrabold text-lg tracking-tight">
          RRB
        </div>
        <div>
          <h1 class="text-base sm:text-lg font-bold leading-tight">RRB Group-D Level-01 2026 - CBT Mock Test</h1>
          <p class="text-xs text-blue-200">Authentic Railway TCS iON Interface • Biology Edition</p>
        </div>
      </div>
      <div class="flex items-center gap-2">
        <button id="setup-theme-btn" class="px-3 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-xs font-semibold flex items-center gap-1.5 transition" title="Toggle Dark/Light Mode">
          <span class="theme-icon">🌙</span> <span class="hidden sm:inline theme-label">Dark</span>
        </button>
      </div>
    </header>

    <!-- Main Setup Container -->
    <main class="flex-1 max-w-5xl w-full mx-auto px-4 py-6 sm:py-8">
      <div class="bg-white dark:bg-slate-900 rounded-2xl shadow-lg border border-slate-200 dark:border-slate-800 overflow-hidden">
        <!-- Card Header -->
        <div class="bg-slate-50 dark:bg-slate-800/70 border-b border-slate-200 dark:border-slate-700 px-5 sm:px-6 py-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <h2 class="text-lg font-bold text-slate-800 dark:text-white">Test Configuration Dashboard</h2>
            <p class="text-xs text-slate-500 dark:text-slate-400">Configure filters, language, timer, and mode before starting the CBT.</p>
          </div>
          <div class="flex items-center gap-2 flex-wrap">
            <span id="dataset-badge" class="px-2.5 py-1.5 rounded-lg bg-emerald-50 dark:bg-emerald-900/30 text-emerald-700 dark:text-emerald-300 border border-emerald-200 dark:border-emerald-800 text-xs font-semibold">
              Manual Question Bank: 10 Qs
            </span>
          </div>
        </div>

        <!-- Form Body -->
        <div class="p-5 sm:p-6 space-y-6">
          <!-- Mode Selection -->
          <div>
            <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2">1. Select Test Mode</label>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <button type="button" data-mode="exam" class="mode-card text-left p-4 rounded-xl border-2 border-blue-600 bg-blue-50/70 dark:bg-blue-950/40 transition">
                <div class="flex items-center justify-between mb-1">
                  <span class="font-bold text-sm text-blue-800 dark:text-blue-300">🎯 Exam Mode (Real CBT)</span>
                  <span class="w-4 h-4 rounded-full border-4 border-blue-600 bg-white"></span>
                </div>
                <p class="text-xs text-slate-600 dark:text-slate-400">Strict countdown timer, solutions hidden until submission, official negative marking (<strong>+1</strong> correct, <strong>-1/3</strong> wrong).</p>
              </button>
              <button type="button" data-mode="practice" class="mode-card text-left p-4 rounded-xl border-2 border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800/40 hover:border-slate-300 transition">
                <div class="flex items-center justify-between mb-1">
                  <span class="font-bold text-sm text-slate-800 dark:text-slate-200">📘 Practice Mode (Instant Learning)</span>
                  <span class="w-4 h-4 rounded-full border-2 border-slate-400"></span>
                </div>
                <p class="text-xs text-slate-600 dark:text-slate-400">Instant feedback on option select or "Check Answer", showing detailed analysis &amp; PYQ notes immediately. Count-up timer.</p>
              </button>
            </div>
          </div>

          <!-- Filters Grid -->
          <div>
            <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2">2. Filter Questions</label>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3">
              <div>
                <label class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">Subject</label>
                <select id="filter-subject" class="w-full rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm focus:ring-2 focus:ring-blue-500 outline-none"></select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">Chapter</label>
                <select id="filter-chapter" class="w-full rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm focus:ring-2 focus:ring-blue-500 outline-none"></select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">Shift-wise</label>
                <select id="filter-shift" class="w-full rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm focus:ring-2 focus:ring-blue-500 outline-none"></select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">Topic-wise</label>
                <select id="filter-topic" class="w-full rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm focus:ring-2 focus:ring-blue-500 outline-none"></select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">Difficulty Level</label>
                <select id="filter-level" class="w-full rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm focus:ring-2 focus:ring-blue-500 outline-none"></select>
              </div>
              <div class="flex flex-col justify-end">
                <div class="rounded-lg bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 px-3 py-2 flex items-center justify-between">
                  <span class="text-xs font-semibold text-slate-600 dark:text-slate-300">Matching Questions</span>
                  <span id="matching-count" class="text-base font-extrabold text-blue-700 dark:text-blue-400">0</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Language & Timer Row -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2">3. Language Settings</label>
              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">Question Language</label>
                  <select id="setup-q-lang" class="w-full rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm focus:ring-2 focus:ring-blue-500 outline-none">
                    <option value="bi">Bilingual (EN + বাংলা)</option>
                    <option value="en">English Only</option>
                    <option value="bn">Bengali Only (বাংলা)</option>
                  </select>
                </div>
                <div>
                  <label class="block text-xs font-semibold text-slate-600 dark:text-slate-300 mb-1">Solution Language</label>
                  <select id="setup-sol-lang" class="w-full rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm focus:ring-2 focus:ring-blue-500 outline-none">
                    <option value="bi">Bilingual (EN + বাংলা)</option>
                    <option value="en">English Only</option>
                    <option value="bn">Bengali Only (বাংলা)</option>
                  </select>
                </div>
              </div>
            </div>

            <div>
              <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2">4. Custom Timer (Minutes)</label>
              <div class="flex flex-wrap items-center gap-2">
                <button type="button" data-mins="10" class="timer-preset px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-300 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800">10m</button>
                <button type="button" data-mins="15" class="timer-preset px-3 py-1.5 rounded-lg text-xs font-semibold border border-blue-600 bg-blue-600 text-white">15m</button>
                <button type="button" data-mins="20" class="timer-preset px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-300 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800">20m</button>
                <button type="button" data-mins="30" class="timer-preset px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-300 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800">30m</button>
                <button type="button" data-mins="60" class="timer-preset px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-300 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800">60m</button>
                <input id="custom-timer-input" type="number" min="1" max="180" value="15" class="w-20 rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-2.5 py-1.5 text-sm font-semibold text-center focus:ring-2 focus:ring-blue-500 outline-none" />
              </div>
            </div>
          </div>

          <!-- Shuffle & Fullscreen Controls -->
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 pt-1">
            <label class="flex items-center justify-between p-3 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/50 cursor-pointer">
              <div>
                <div class="text-xs font-bold">Shuffle Questions</div>
                <div class="text-[11px] text-slate-500 dark:text-slate-400">Randomize question order</div>
              </div>
              <input id="toggle-shuffle-q" type="checkbox" class="w-4 h-4 accent-blue-600 rounded" />
            </label>
            <label class="flex items-center justify-between p-3 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/50 cursor-pointer">
              <div>
                <div class="text-xs font-bold">Shuffle Options</div>
                <div class="text-[11px] text-slate-500 dark:text-slate-400">Remaps answer index safely</div>
              </div>
              <input id="toggle-shuffle-opts" type="checkbox" class="w-4 h-4 accent-blue-600 rounded" />
            </label>
            <label class="flex items-center justify-between p-3 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800/50 cursor-pointer">
              <div>
                <div class="text-xs font-bold">Fullscreen Lock</div>
                <div class="text-[11px] text-slate-500 dark:text-slate-400">Anti-cheat tab warning</div>
              </div>
              <input id="toggle-fullscreen" type="checkbox" class="w-4 h-4 accent-blue-600 rounded" />
            </label>
          </div>
        </div>

        <!-- Start Footer -->
        <div class="bg-slate-50 dark:bg-slate-800/70 border-t border-slate-200 dark:border-slate-700 px-5 sm:px-6 py-4 flex flex-col sm:flex-row items-center justify-between gap-3">
          <div class="text-xs text-slate-500 dark:text-slate-400">
            Marking Scheme: <span class="font-semibold text-emerald-600 dark:text-emerald-400">+1</span> Correct &bull; <span class="font-semibold text-red-600 dark:text-red-400">-0.333</span> Wrong &bull; <span class="font-semibold">0</span> Unattempted
          </div>
          <button id="start-test-btn" class="w-full sm:w-auto px-8 py-3 rounded-xl bg-blue-600 hover:bg-blue-700 active:scale-[0.98] text-white font-bold text-sm shadow-md transition">
            Start Mock Test →
          </button>
        </div>
      </div>
    </main>
  </div>

  <!-- ==================== 2. EXAM / CBT INTERFACE ==================== -->
  <div id="exam-screen" class="hidden h-screen flex flex-col overflow-hidden">
    <!-- Classic TCS iON Top Header -->
    <header class="bg-[#1e3a5f] text-white px-3 sm:px-5 py-2 flex items-center justify-between shrink-0 shadow z-20">
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="w-8 h-8 rounded bg-white/15 flex items-center justify-center font-extrabold text-xs shrink-0">RRB</div>
        <div class="min-w-0">
          <h1 class="text-xs sm:text-sm font-bold truncate">RRB Group-D Level-01 2026 - CBT Mock Test</h1>
          <div class="flex items-center gap-2 text-[10px] sm:text-[11px] text-blue-200">
            <span id="exam-mode-pill" class="px-1.5 py-0.5 rounded bg-blue-500/40 font-semibold uppercase">Exam Mode</span>
            <span class="hidden sm:inline">Candidate: Railway Aspirant</span>
          </div>
        </div>
      </div>

      <div class="flex items-center gap-2 sm:gap-3 shrink-0">
        <!-- Live Question Language Selector -->
        <select id="live-q-lang" class="bg-white/10 hover:bg-white/20 text-white text-[11px] sm:text-xs font-semibold rounded px-2 py-1 border border-white/20 outline-none cursor-pointer">
          <option value="bi" class="text-slate-900">EN + বাংলা</option>
          <option value="en" class="text-slate-900">English</option>
          <option value="bn" class="text-slate-900">বাংলা</option>
        </select>

        <!-- Timer -->
        <div class="bg-slate-900/60 border border-white/15 px-2.5 py-1 rounded flex items-center gap-1.5">
          <span class="text-[10px] text-blue-200 hidden sm:inline" id="timer-label">Time Left:</span>
          <span id="global-timer" class="font-mono font-bold text-xs sm:text-sm text-amber-300">15:00</span>
        </div>

        <!-- Fullscreen Toggle -->
        <button id="exam-fullscreen-btn" class="p-1.5 rounded bg-white/10 hover:bg-white/20 text-xs transition" title="Toggle Fullscreen">
          ⛶
        </button>

        <!-- Dark/Light Toggle -->
        <button id="exam-theme-btn" class="p-1.5 rounded bg-white/10 hover:bg-white/20 text-xs transition" title="Toggle Dark/Light Mode">
          <span class="theme-icon">🌙</span>
        </button>

        <!-- Mobile Palette Toggle -->
        <button id="toggle-palette-btn" class="lg:hidden px-2 py-1 rounded bg-blue-500 hover:bg-blue-400 text-xs font-bold transition">
          ☰
        </button>
      </div>
    </header>

    <!-- Split-Pane Main Body -->
    <div class="flex-1 flex overflow-hidden relative">
      <!-- Left: Question Pane -->
      <section class="flex-1 flex flex-col min-w-0 bg-white dark:bg-slate-900 overflow-hidden">
        <!-- Question Sub-header (with Zoom In / Out / Reset controls) -->
        <div class="px-4 sm:px-6 py-2.5 border-b border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-800/50 flex flex-wrap items-center justify-between gap-2 shrink-0">
          <div class="flex items-center gap-2 sm:gap-3">
            <span class="text-sm sm:text-base font-bold text-slate-800 dark:text-white">Question No. <span id="q-number">1</span></span>
            <span id="q-chapter-tag" class="px-2 py-0.5 rounded-full text-[11px] font-semibold bg-blue-100 text-blue-800 dark:bg-blue-900/40 dark:text-blue-300">Cell</span>
          </div>

          <div class="flex items-center gap-2 sm:gap-3 text-xs flex-wrap">
            <!-- Zoom Controls -->
            <div class="inline-flex items-center rounded-lg border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-800 overflow-hidden shadow-sm" title="Zoom Question & Options Text">
              <button type="button" id="zoom-out-btn" class="px-2 py-1 hover:bg-slate-100 dark:hover:bg-slate-700 font-bold text-slate-700 dark:text-slate-200 transition" aria-label="Zoom Out">A-</button>
              <button type="button" id="zoom-reset-btn" class="px-2 py-1 border-x border-slate-300 dark:border-slate-600 hover:bg-slate-100 dark:hover:bg-slate-700 font-mono text-[11px] font-semibold text-blue-700 dark:text-blue-300 min-w-[44px] transition" title="Reset Zoom to 100%">100%</button>
              <button type="button" id="zoom-in-btn" class="px-2 py-1 hover:bg-slate-100 dark:hover:bg-slate-700 font-bold text-slate-700 dark:text-slate-200 transition" aria-label="Zoom In">A+</button>
            </div>

            <span class="text-slate-500 dark:text-slate-400 font-medium hidden sm:inline">
              Marks: <strong class="text-emerald-600 dark:text-emerald-400">+1</strong> / <strong class="text-red-600 dark:text-red-400">-0.33</strong>
            </span>
            <span class="px-2 py-0.5 rounded bg-slate-200/80 dark:bg-slate-700 font-mono font-semibold text-slate-700 dark:text-slate-200" title="Time spent on this question">
              Time: <span id="per-q-timer">00:00</span>
            </span>
          </div>
        </div>

        <!-- Question Content Scroll Area (scaled cleanly by zoom) -->
        <div class="flex-1 overflow-y-auto px-4 sm:px-6 py-5 space-y-5">
          <div id="q-zoom-container" class="space-y-5 transition-all duration-150 origin-top-left" style="font-size: 100%;">
            <!-- Question Stem -->
            <div id="q-stem" class="space-y-2.5 leading-relaxed font-medium text-slate-900 dark:text-slate-100" style="font-size: 1.08em;"></div>

            <!-- Options List -->
            <div id="q-options" class="space-y-3 pt-1"></div>

            <!-- Practice Mode Check Answer Button & Feedback -->
            <div id="practice-controls" class="hidden pt-2 space-y-3">
              <button id="check-answer-btn" type="button" class="px-4 py-2 rounded-lg bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold shadow transition">
                ✓ Check Answer
              </button>
              <div id="practice-feedback" class="hidden rounded-xl border p-4 space-y-3"></div>
            </div>
          </div>
        </div>

        <!-- Bottom Action Bar (Exact TCS iON Buttons) -->
        <footer class="border-t border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-800/80 px-3 sm:px-6 py-2.5 flex flex-wrap items-center justify-between gap-2 shrink-0">
          <div class="flex flex-wrap items-center gap-2">
            <button id="btn-mark-review" class="px-3 py-2 rounded bg-purple-600 hover:bg-purple-700 text-white text-xs font-semibold transition">
              Mark for Review &amp; Next
            </button>
            <button id="btn-clear" class="px-3 py-2 rounded border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-700 hover:bg-slate-100 dark:hover:bg-slate-600 text-xs font-semibold transition">
              Clear Response
            </button>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button id="btn-prev" class="px-3 py-2 rounded border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-700 hover:bg-slate-100 dark:hover:bg-slate-600 text-xs font-semibold transition">
              ← Previous
            </button>
            <button id="btn-save-next" class="px-4 py-2 rounded bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold transition shadow-sm">
              Save &amp; Next
            </button>
            <button id="btn-direct-next" class="hidden px-4 py-2 rounded bg-slate-700 hover:bg-slate-800 text-white text-xs font-semibold transition">
              Next →
            </button>
            <button id="btn-submit" class="px-4 py-2 rounded bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition shadow-sm">
              Submit Test
            </button>
          </div>
        </footer>
      </section>

      <!-- Right: Collapsible Question Palette Sidebar -->
      <aside id="palette-sidebar" class="w-72 sm:w-80 bg-slate-50 dark:bg-slate-900 border-l border-slate-200 dark:border-slate-800 flex flex-col shrink-0 transition-transform duration-200 absolute lg:static right-0 top-0 bottom-0 z-30 translate-x-full lg:translate-x-0 shadow-xl lg:shadow-none">
        <!-- Candidate Profile Strip -->
        <div class="p-3 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between bg-white dark:bg-slate-800/60">
          <div class="flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-full bg-blue-600 text-white flex items-center justify-center font-bold text-sm">RA</div>
            <div>
              <div class="text-xs font-bold">Railway Aspirant</div>
              <div class="text-[10px] text-slate-500 dark:text-slate-400">RRB Group-D • Biology</div>
            </div>
          </div>
          <button id="close-palette-btn" class="lg:hidden p-1 text-slate-500 hover:text-slate-800 dark:hover:text-white text-lg leading-none">&times;</button>
        </div>

        <!-- Legend Grid -->
        <div class="p-3 border-b border-slate-200 dark:border-slate-800 grid grid-cols-2 gap-2 text-[11px] bg-slate-50 dark:bg-slate-900">
          <div class="flex items-center gap-1.5">
            <span class="tcs-badge status-answered !w-6 !h-6 !text-[10px]" id="count-answered">0</span>
            <span>Answered</span>
          </div>
          <div class="flex items-center gap-1.5">
            <span class="tcs-badge status-not-answered !w-6 !h-6 !text-[10px]" id="count-not-answered">0</span>
            <span>Not Answered</span>
          </div>
          <div class="flex items-center gap-1.5">
            <span class="tcs-badge status-not-visited !w-6 !h-6 !text-[10px]" id="count-not-visited">0</span>
            <span>Not Visited</span>
          </div>
          <div class="flex items-center gap-1.5">
            <span class="tcs-badge status-marked !w-6 !h-6 !text-[10px]" id="count-marked">0</span>
            <span>Marked Review</span>
          </div>
          <div class="flex items-center gap-1.5 col-span-2">
            <span class="tcs-badge status-answered-marked !w-6 !h-6 !text-[10px]" id="count-answered-marked">0</span>
            <span>Answered &amp; Marked for Review</span>
          </div>
        </div>

        <!-- Section Header -->
        <div class="px-3 py-2 bg-[#1d4e89] text-white text-xs font-bold">
          Question Palette (Biology)
        </div>

        <!-- Question Grid -->
        <div id="palette-grid" class="flex-1 overflow-y-auto p-3 grid grid-cols-5 gap-2 content-start"></div>
      </aside>
    </div>
  </div>

  <!-- ==================== 3. ANALYSIS & SCORECARD SCREEN ==================== -->
  <div id="analysis-screen" class="hidden min-h-screen flex flex-col">
    <header class="bg-[#1e3a5f] text-white px-4 sm:px-6 py-3 flex items-center justify-between shadow sticky top-0 z-20">
      <div>
        <h1 class="text-base sm:text-lg font-bold">Performance Scorecard &amp; Detailed Analysis</h1>
        <p class="text-xs text-blue-200">RRB Group-D Level-01 2026 • Biology CBT</p>
      </div>
      <div class="flex items-center gap-2">
        <button id="analysis-theme-btn" class="px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-xs font-semibold">
          <span class="theme-icon">🌙</span>
        </button>
        <button id="reattempt-btn" class="px-3.5 py-1.5 rounded-lg bg-blue-500 hover:bg-blue-400 text-xs font-bold shadow">
          ↺ New Mock Test
        </button>
      </div>
    </header>

    <main class="flex-1 max-w-5xl w-full mx-auto px-4 py-6 space-y-6">
      <!-- KPI Cards -->
      <div class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-8 gap-3">
        <div class="bg-white dark:bg-slate-900 rounded-xl p-3.5 border border-slate-200 dark:border-slate-800 shadow-sm">
          <div class="text-[11px] font-semibold text-slate-500 dark:text-slate-400">Total Score</div>
          <div id="kpi-score" class="text-xl font-extrabold text-blue-700 dark:text-blue-400 mt-0.5">0.00</div>
        </div>
        <div class="bg-white dark:bg-slate-900 rounded-xl p-3.5 border border-slate-200 dark:border-slate-800 shadow-sm">
          <div class="text-[11px] font-semibold text-slate-500 dark:text-slate-400">Accuracy</div>
          <div id="kpi-accuracy" class="text-xl font-extrabold text-indigo-600 dark:text-indigo-400 mt-0.5">0%</div>
        </div>
        <div class="bg-white dark:bg-slate-900 rounded-xl p-3.5 border border-slate-200 dark:border-slate-800 shadow-sm">
          <div class="text-[11px] font-semibold text-slate-500 dark:text-slate-400">Attempted</div>
          <div id="kpi-attempted" class="text-xl font-extrabold text-slate-800 dark:text-white mt-0.5">0</div>
        </div>
        <div class="bg-white dark:bg-slate-900 rounded-xl p-3.5 border border-emerald-200 dark:border-emerald-900 shadow-sm">
          <div class="text-[11px] font-semibold text-emerald-600 dark:text-emerald-400">Correct</div>
          <div id="kpi-correct" class="text-xl font-extrabold text-emerald-600 dark:text-emerald-400 mt-0.5">0</div>
        </div>
        <div class="bg-white dark:bg-slate-900 rounded-xl p-3.5 border border-red-200 dark:border-red-900 shadow-sm">
          <div class="text-[11px] font-semibold text-red-600 dark:text-red-400">Wrong</div>
          <div id="kpi-wrong" class="text-xl font-extrabold text-red-600 dark:text-red-400 mt-0.5">0</div>
        </div>
        <div class="bg-white dark:bg-slate-900 rounded-xl p-3.5 border border-slate-200 dark:border-slate-800 shadow-sm">
          <div class="text-[11px] font-semibold text-slate-500 dark:text-slate-400">Unattempted</div>
          <div id="kpi-unattempted" class="text-xl font-extrabold text-slate-500 dark:text-slate-300 mt-0.5">0</div>
        </div>
        <div class="bg-white dark:bg-slate-900 rounded-xl p-3.5 border border-slate-200 dark:border-slate-800 shadow-sm">
          <div class="text-[11px] font-semibold text-slate-500 dark:text-slate-400">Total Time</div>
          <div id="kpi-time" class="text-xl font-extrabold text-amber-600 dark:text-amber-400 mt-0.5">0m 0s</div>
        </div>
        <div class="bg-white dark:bg-slate-900 rounded-xl p-3.5 border border-amber-200 dark:border-amber-900 shadow-sm">
          <div class="text-[11px] font-semibold text-amber-600 dark:text-amber-400">Avg Time / Q</div>
          <div id="kpi-avg-time" class="text-xl font-extrabold text-amber-600 dark:text-amber-400 mt-0.5">0s</div>
        </div>
      </div>

      <!-- Option-Change Tracking & Analysis Summary Strip -->
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <div class="bg-white dark:bg-slate-900 rounded-xl p-4 border border-sky-200 dark:border-sky-900 shadow-sm flex items-center justify-between">
          <div>
            <div class="text-xs font-semibold text-sky-700 dark:text-sky-300">Option Changed</div>
            <div class="text-[11px] text-slate-500 dark:text-slate-400">Questions where you switched option</div>
          </div>
          <div id="kpi-opt-changed" class="text-2xl font-extrabold text-sky-600 dark:text-sky-400">0</div>
        </div>
        <div class="bg-white dark:bg-slate-900 rounded-xl p-4 border border-emerald-200 dark:border-emerald-900 shadow-sm flex items-center justify-between">
          <div>
            <div class="text-xs font-semibold text-emerald-700 dark:text-emerald-300">Changed → Correct</div>
            <div class="text-[11px] text-slate-500 dark:text-slate-400">Option switch turned into +1</div>
          </div>
          <div id="kpi-opt-changed-correct" class="text-2xl font-extrabold text-emerald-600 dark:text-emerald-400">0</div>
        </div>
        <div class="bg-white dark:bg-slate-900 rounded-xl p-4 border border-red-200 dark:border-red-900 shadow-sm flex items-center justify-between">
          <div>
            <div class="text-xs font-semibold text-red-700 dark:text-red-300">Changed → Wrong</div>
            <div class="text-[11px] text-slate-500 dark:text-slate-400">Option switch caused wrong (-0.33)</div>
          </div>
          <div id="kpi-opt-changed-wrong" class="text-2xl font-extrabold text-red-600 dark:text-red-400">0</div>
        </div>
      </div>

      <!-- Visual Breakdown Bar -->
      <div class="bg-white dark:bg-slate-900 rounded-xl p-4 border border-slate-200 dark:border-slate-800 shadow-sm space-y-2.5">
        <div class="flex items-center justify-between text-xs font-semibold">
          <span>Result Breakdown</span>
          <span id="breakdown-summary" class="text-slate-500 dark:text-slate-400"></span>
        </div>
        <div class="w-full h-4 rounded-full overflow-hidden flex bg-slate-200 dark:bg-slate-800">
          <div id="bar-correct" class="bg-emerald-500 h-full transition-all duration-500" style="width: 0%"></div>
          <div id="bar-wrong" class="bg-red-500 h-full transition-all duration-500" style="width: 0%"></div>
          <div id="bar-unattempted" class="bg-slate-400 dark:bg-slate-600 h-full transition-all duration-500" style="width: 0%"></div>
        </div>
        <div class="flex flex-wrap gap-4 text-[11px] text-slate-600 dark:text-slate-400">
          <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span> Correct</span>
          <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-red-500"></span> Wrong</span>
          <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-slate-400"></span> Unattempted</span>
        </div>
      </div>

      <!-- Filter Tabs & Inline Solution Language Switcher -->
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div id="analysis-filters" class="flex flex-wrap gap-2">
          <button data-filter="all" class="analysis-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-blue-600 text-white">All</button>
          <button data-filter="correct" class="analysis-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700">Correct</button>
          <button data-filter="wrong" class="analysis-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700">Wrong</button>
          <button data-filter="unattempted" class="analysis-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700">Unattempted</button>
          <button data-filter="marked" class="analysis-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700">Marked Review</button>
          <button data-filter="changed" class="analysis-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700">Option Changed</button>
        </div>
        <div class="flex items-center gap-2 text-xs">
          <span class="font-semibold text-slate-500 dark:text-slate-400">Solution Lang:</span>
          <select id="analysis-sol-lang" class="rounded-lg border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-2.5 py-1.5 text-xs font-semibold outline-none">
            <option value="bi">Bilingual (EN + বাংলা)</option>
            <option value="en">English</option>
            <option value="bn">বাংলা</option>
          </select>
        </div>
      </div>

      <!-- Review Cards Container -->
      <div id="analysis-list" class="space-y-4 pb-8"></div>
    </main>
  </div>

  <!-- ==================== 4. MODALS (ANTI-CHEAT & SUBMIT CONFIRM) ==================== -->
  <!-- Fullscreen / Tab-switch Warning Modal -->
  <div id="anticheat-modal" class="hidden fixed inset-0 bg-slate-950/85 backdrop-blur-sm z-50 flex items-center justify-center p-4">
    <div class="bg-white dark:bg-slate-900 rounded-2xl max-w-md w-full p-6 shadow-2xl border-2 border-red-500 text-center space-y-4">
      <div class="w-14 h-14 mx-auto rounded-full bg-red-100 dark:bg-red-900/40 text-red-600 flex items-center justify-center text-3xl">⚠️</div>
      <h3 class="text-lg font-extrabold text-red-600">Exam Security Warning!</h3>
      <p class="text-sm text-slate-600 dark:text-slate-300">
        You exited Fullscreen Mode or switched tabs during an active Exam Mode session.
        Please return to Fullscreen to continue the test.
      </p>
      <div class="inline-block px-3 py-1 rounded-full bg-red-50 dark:bg-red-950 text-red-700 dark:text-red-300 text-xs font-bold">
        Violations Recorded: <span id="violation-count">1</span>
      </div>
      <button id="reenter-fullscreen-btn" class="w-full py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-sm shadow">
        Re-enter Fullscreen &amp; Resume
      </button>
    </div>
  </div>

  <!-- Custom Submit Confirmation Modal (No native confirm/alert!) -->
  <div id="submit-modal" class="hidden fixed inset-0 bg-slate-950/70 backdrop-blur-sm z-50 flex items-center justify-center p-4">
    <div class="bg-white dark:bg-slate-900 rounded-2xl max-w-md w-full p-6 shadow-2xl border border-slate-200 dark:border-slate-700 space-y-4">
      <h3 class="text-lg font-bold">Submit Mock Test?</h3>
      <p class="text-xs text-slate-500 dark:text-slate-400">Please review your attempt summary before final submission:</p>
      <div class="grid grid-cols-3 gap-2 text-center text-xs">
        <div class="p-2.5 rounded-lg bg-emerald-50 dark:bg-emerald-950/40 text-emerald-700 dark:text-emerald-300">
          <div class="text-lg font-extrabold" id="sub-answered">0</div>Answered
        </div>
        <div class="p-2.5 rounded-lg bg-red-50 dark:bg-red-950/40 text-red-700 dark:text-red-300">
          <div class="text-lg font-extrabold" id="sub-not-answered">0</div>Not Answered
        </div>
        <div class="p-2.5 rounded-lg bg-purple-50 dark:bg-purple-950/40 text-purple-700 dark:text-purple-300">
          <div class="text-lg font-extrabold" id="sub-marked">0</div>Marked
        </div>
      </div>
      <div class="flex gap-2 pt-2">
        <button id="cancel-submit-btn" class="flex-1 py-2.5 rounded-xl border border-slate-300 dark:border-slate-600 text-sm font-semibold hover:bg-slate-100 dark:hover:bg-slate-800">Cancel</button>
        <button id="confirm-submit-btn" class="flex-1 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold">Yes, Submit</button>
      </div>
    </div>
  </div>

  <!-- Toast Message Box -->
  <div id="toast" class="hidden fixed bottom-5 left-1/2 -translate-x-1/2 bg-slate-900 text-white text-xs font-semibold px-4 py-2.5 rounded-xl shadow-lg z-50"></div>

  <script>
    // ============================================================
    // MANUAL QUESTION ADD SECTION — ADD YOUR QUESTIONS HERE
    // ============================================================
    // Copy the template below and paste it inside the MANUAL_QUESTION_BANK array.
    // Remember to separate each question object with a comma (,) and set "ans" to
    // the 0-based correct option index: 0 = A, 1 = B, 2 = C, 3 = D.
    //
    // /*  SAMPLE TEMPLATE (Uncomment & edit to add a new question):
    // ,{
    //   id: 11,
    //   subject: "BIOLOGY",
    //   chapter: "Human Body",
    //   topic: "Digestive System",
    //   shift: "Shift 1",
    //   level: "Easy",
    //   q_en: "Write your English question here?",
    //   q_bn: "এখানে আপনার বাংলা প্রশ্ন লিখুন?",
    //   opts_en: ["Option A", "Option B", "Option C", "Option D"],
    //   opts_bn: ["অপশন A", "অপশন B", "অপশন C", "অপশন D"],
    //   ans: 0, // 0 = A, 1 = B, 2 = C, 3 = D
    //   analysis_en: "Detailed explanation in English.",
    //   analysis_bn: "বাংলায় বিস্তারিত ব্যাখ্যা।",
    //   pyq_en: "Optional PYQ note in English.",
    //   pyq_bn: "ঐচ্ছিক বাংলা PYQ নোট।"
    // }
    // */
    // ============================================================
    const MANUAL_QUESTION_BANK = [
      {
        id: 1,
        subject: "BIOLOGY",
        chapter: "Cell",
        topic: "Cell Organelles",
        shift: "Shift 1",
        level: "Easy",
        q_en: "Which cell organelle is known as the 'Powerhouse of the Cell' because it generates most of the cell's supply of ATP?",
        q_bn: "কোষের কোন অঙ্গাণুটি 'কোষের শক্তিঘর' (Powerhouse of the Cell) নামে পরিচিত কারণ এটি কোষের বেশিরভাগ ATP উৎপন্ন করে?",
        opts_en: ["Golgi apparatus", "Mitochondria", "Ribosome", "Lysosome"],
        opts_bn: ["গলগি বডি", "মাইটোকন্ড্রিয়া", "রাইবোজোম", "লাইসোজোম"],
        ans: 1,
        analysis_en: "Mitochondria are double-membrane-bound organelles responsible for cellular respiration and generating ATP (Adenosine Triphosphate), the energy currency of the cell.",
        analysis_bn: "মাইটোকন্ড্রিয়া হলো দ্বি-পর্দাবৃত কোষ অঙ্গাণু যা কোষীয় শ্বসন এবং কোষের শক্তির মুদ্রা ATP (অ্যাডিনোসিন ট্রাইফসফেট) উৎপাদনের জন্য দায়ী।",
        pyq_en: "High-Yield PYQ: Mitochondria contain their own circular DNA and 70S ribosomes (semi-autonomous organelle).",
        pyq_bn: "গুরুত্বপূর্ণ PYQ: মাইটোকন্ড্রিয়ার নিজস্ব বৃত্তাকার DNA এবং 70S রাইবোজোম থাকে (অর্ধ-স্বয়ংক্রিয় অঙ্গাণু)।"
      },
      {
        id: 2,
        subject: "BIOLOGY",
        chapter: "Cell",
        topic: "Cell Organelles",
        shift: "Shift 1",
        level: "Easy",
        q_en: "Which organelle is famously called the 'Suicidal Bag' of the cell?",
        q_bn: "কোষের কোন অঙ্গাণুটিকে 'আত্মঘাতী থলি' (Suicidal Bag) বলা হয়?",
        opts_en: ["Lysosome", "Vacuole", "Nucleus", "Endoplasmic Reticulum"],
        opts_bn: ["লাইসোজোম", "কোষগহ্বর", "নিউক্লিয়াস", "এন্ডোপ্লাজমিক রেটিকুলাম"],
        ans: 0,
        analysis_en: "Lysosomes contain powerful digestive (hydrolytic) enzymes. If the cell gets damaged, lysosomes may burst and digest their own cell.",
        analysis_bn: "লাইসোজোমে শক্তিশালী পরিপাককারী (হাইড্রোলাইটিক) উৎসেচক থাকে। কোষ ক্ষতিগ্রস্ত হলে লাইসোজোম ফেটে গিয়ে নিজের কোষকেই ধ্বংস করে দেয়।",
        pyq_en: "Discovered by Christian de Duve. Mostly found in animal cells.",
        pyq_bn: "ক্রিশ্চিয়ান ডি ডুভে এটি আবিষ্কার করেন। মূলত প্রাণী কোষে পাওয়া যায়।"
      },
      {
        id: 3,
        subject: "BIOLOGY",
        chapter: "Cell",
        topic: "Cell Division",
        shift: "Shift 2",
        level: "Moderate",
        q_en: "Which type of cell division results in four genetically distinct haploid daughter cells?",
        q_bn: "কোন ধরনের কোষ বিভাজনের ফলে চারটি জিনগতভাবে ভিন্ন হ্যাপ্লয়েড অপত্য কোষ তৈরি হয়?",
        opts_en: ["Mitosis", "Meiosis", "Amitosis", "Binary Fission"],
        opts_bn: ["মাইটোসিস", "মিয়োসিস", "অ্যামাইটোসিস", "দ্বি-বিভাজন"],
        ans: 1,
        analysis_en: "Meiosis is a reductional division occurring in germ cells to produce gametes (sperm/egg), reducing the chromosome number by half and producing 4 haploid cells.",
        analysis_bn: "মিয়োসিস হলো একটি হ্রাসমূলক বিভাজন যা জনন কোষে ঘটে গ্যামেট (শুক্রাণু/ডিম্বাণু) তৈরি করে এবং ক্রোমোজোম সংখ্যা অর্ধেক করে ৪টি হ্যাপ্লয়েড কোষ গঠন করে।",
        pyq_en: "Crossing over happens during Pachytene stage of Prophase-I in Meiosis.",
        pyq_bn: "মিয়োসিসের প্রোফেজ-I এর প্যাকাইটিন দশায় ক্রসিং ওভার ঘটে।"
      },
      {
        id: 4,
        subject: "BIOLOGY",
        chapter: "Cell",
        topic: "Cell Wall & Membrane",
        shift: "Shift 2",
        level: "Easy",
        q_en: "Plant cell walls are primarily composed of which complex carbohydrate?",
        q_bn: "উদ্ভিদ কোষপ্রাচীর প্রধানত কোন জটিল শর্করা দ্বারা গঠিত?",
        opts_en: ["Chitin", "Starch", "Cellulose", "Glycogen"],
        opts_bn: ["কাইটিন", "শ্বেতসার", "সেলুলোজ", "গ্লাইকোজেন"],
        ans: 2,
        analysis_en: "Cellulose provides structural strength and rigidity to plant cell walls. Fungi cell walls are made of Chitin.",
        analysis_bn: "সেলুলোজ উদ্ভিদ কোষপ্রাচীরকে দৃঢ়তা ও গঠনগত শক্তি প্রদান করে। ছত্রাকের কোষপ্রাচীর কাইটিন দিয়ে তৈরি।",
        pyq_en: "RRB Favorite: Bacteria cell wall = Peptidoglycan; Fungi = Chitin; Plants = Cellulose.",
        pyq_bn: "RRB-র প্রিয় প্রশ্ন: ব্যাকটেরিয়া কোষপ্রাচীর = পেপটাইডোগ্লাইক্যান; ছত্রাক = কাইটিন; উদ্ভিদ = সেলুলোজ।"
      },
      {
        id: 5,
        subject: "BIOLOGY",
        chapter: "Cell",
        topic: "Protein Synthesis",
        shift: "Shift 3",
        level: "Moderate",
        q_en: "Which cell organelle is directly responsible for protein synthesis and is also called the 'Protein Factory'?",
        q_bn: "কোন কোষ অঙ্গাণু সরাসরি প্রোটিন সংশ্লেষণের জন্য দায়ী এবং একে 'প্রোটিন ফ্যাক্টরি' বলা হয়?",
        opts_en: ["Ribosome", "Centrosome", "Peroxisome", "Plastid"],
        opts_bn: ["রাইবোজোম", "সেন্ট্রোজোম", "পারঅক্সিজোম", "প্লাস্টিড"],
        ans: 0,
        analysis_en: "Ribosomes are non-membrane-bound organelles found freely in the cytoplasm or attached to Rough Endoplasmic Reticulum (RER), synthesizing proteins from amino acids.",
        analysis_bn: "রাইবোজোম হলো পর্দাবিহীন অঙ্গাণু যা সাইটোপ্লাজমে মুক্তভাবে বা অমসৃণ এন্ডোপ্লাজমিক রেটিকুলামের (RER) সাথে যুক্ত থেকে অ্যামিনো অ্যাসিড থেকে প্রোটিন তৈরি করে।",
        pyq_en: "Prokaryotes have 70S ribosomes; Eukaryotes have 80S ribosomes.",
        pyq_bn: "প্রোক্যারিওটিক কোষে 70S এবং ইউক্যারিওটিক কোষে 80S রাইবোজোম থাকে।"
      },
      {
        id: 6,
        subject: "BIOLOGY",
        chapter: "Nutrition in Plants (incl. ecology or food chain)",
        topic: "Photosynthesis",
        shift: "Shift 1",
        level: "Easy",
        q_en: "Which metal ion is present at the center of the chlorophyll molecule?",
        q_bn: "ক্লোরোফিল অণুর কেন্দ্রে কোন ধাতব আয়নটি উপস্থিত থাকে?",
        opts_en: ["Iron (Fe)", "Magnesium (Mg)", "Calcium (Ca)", "Copper (Cu)"],
        opts_bn: ["লোহা (Fe)", "ম্যাগনেসিয়াম (Mg)", "ক্যালসিয়াম (Ca)", "তামা (Cu)"],
        ans: 1,
        analysis_en: "Magnesium (Mg²⁺) forms the central core of the chlorophyll ring structure, essential for trapping solar energy during photosynthesis.",
        analysis_bn: "ম্যাগনেসিয়াম (Mg²⁺) ক্লোরোফিলের কেন্দ্রীয় অংশ গঠন করে, যা সালোকসংশ্লেষণের সময় সৌরশক্তি শোষণের জন্য অপরিহার্য।",
        pyq_en: "Hemoglobin contains Iron (Fe), while Chlorophyll contains Magnesium (Mg).",
        pyq_bn: "হিমোগ্লোবিনে লোহা (Fe) এবং ক্লোরোফিলে ম্যাগনেসিয়াম (Mg) থাকে।"
      },
      {
        id: 7,
        subject: "BIOLOGY",
        chapter: "Nutrition in Plants (incl. ecology or food chain)",
        topic: "Food Chain & Ecology",
        shift: "Shift 2",
        level: "Moderate",
        q_en: "According to Lindeman's 10% Law of energy transfer, if producers have 10,000 J of energy, how much energy reaches the secondary consumers?",
        q_bn: "লিন্ডেম্যানের ১০% শক্তি স্থানান্তর সূত্র অনুযায়ী, উৎপাদকের কাছে ১০,০০০ জুল শক্তি থাকলে গৌণ খাদকদের (Secondary Consumers) কাছে কত শক্তি পৌঁছাবে?",
        opts_en: ["1,000 J", "100 J", "10 J", "1 J"],
        opts_bn: ["১,০০০ জুল", "১০০ জুল", "১০ জুল", "১ জুল"],
        ans: 1,
        analysis_en: "Producers (10,000 J) → Primary Consumers (10% = 1,000 J) → Secondary Consumers (10% = 100 J). Remaining 90% is lost as heat at each trophic level.",
        analysis_bn: "উৎপাদক (১০,০০০ জুল) → প্রাথমিক খাদক (১০% = ১,০০০ জুল) → গৌণ খাদক (১০% = ১০০ জুল)। প্রতিটি পুষ্টিস্তরে বাকি ৯০% শক্তি তাপ হিসেবে নষ্ট হয়।",
        pyq_en: "Energy flow in a food chain is always unidirectional.",
        pyq_bn: "খাদ্য শৃঙ্খলে শক্তির প্রবাহ সর্বদা একমুখী (Unidirectional) হয়।"
      },
      {
        id: 8,
        subject: "BIOLOGY",
        chapter: "Nutrition in Plants (incl. ecology or food chain)",
        topic: "Photosynthesis",
        shift: "Shift 1",
        level: "Easy",
        q_en: "Oxygen released during photosynthesis comes from which of the following?",
        q_bn: "সালোকসংশ্লেষণের সময় নির্গত অক্সিজেন নিচের কোনটি থেকে আসে?",
        opts_en: ["Carbon dioxide (CO₂)", "Water (H₂O)", "Glucose (C₆H₁₂O₆)", "Chlorophyll"],
        opts_bn: ["কার্বন ডাই অক্সাইড (CO₂)", "জল (H₂O)", "গ্লুকোজ (C₆H₁₂O₆)", "ক্লোরোফিল"],
        ans: 1,
        analysis_en: "During the light-dependent reaction (photolysis of water), H₂O splits to release Oxygen (O₂), electrons, and protons.",
        analysis_bn: "আলোক দশায় জলের আলোক-বিশ্লেষণ (ফোটোলাইসিস) ঘটার ফলে H₂O ভেঙে অক্সিজেন (O₂) নির্গত হয়।",
        pyq_en: "Light reaction occurs in Grana/Thylakoid; Dark reaction (Calvin cycle) occurs in Stroma.",
        pyq_bn: "আলোক দশা গ্রানা/থাইলাকয়েডে এবং অন্ধকার দশা স্ট্রোমাতে ঘটে।"
      },
      {
        id: 9,
        subject: "BIOLOGY",
        chapter: "Nutrition in Plants (incl. ecology or food chain)",
        topic: "Food Chain & Ecology",
        shift: "Shift 3",
        level: "Hard",
        q_en: "Which phenomenon describes the progressive accumulation of non-biodegradable toxins like DDT at higher trophic levels?",
        q_bn: "উচ্চতর পুষ্টিস্তরে DDT-এর মতো অজৈব-বিশ্লেষ্য বিষাক্ত পদার্থের ক্রমবর্ধমান সঞ্চয়কে কী বলা হয়?",
        opts_en: ["Eutrophication", "Biomagnification", "Bioremediation", "Succession"],
        opts_bn: ["ইউট্রোফিকেশন", "বায়োম্যাগনিফিকেশন (জৈব বিবর্ধন)", "বায়োরিমিডিয়েশন", "ইকোলজিক্যাল সাকসেশন"],
        ans: 1,
        analysis_en: "Biomagnification is the increase in concentration of persistent pollutants (like DDT, Mercury) as we move up the food chain.",
        analysis_bn: "খাদ্য শৃঙ্খলের উপরের স্তরে যাওয়ার সাথে সাথে DDT বা পারদের মতো স্থায়ী দূষকের ঘনত্ব বৃদ্ধি পাওয়াকে বায়োম্যাগনিফিকেশন বলে।",
        pyq_en: "Eutrophication is nutrient enrichment of water bodies causing algal blooms.",
        pyq_bn: "জলাশয়ে অতিরিক্ত পুষ্টি জমে শৈবালের বৃদ্ধি ঘটাকে ইউট্রোফিকেশন বলে।"
      },
      {
        id: 10,
        subject: "BIOLOGY",
        chapter: "Nutrition in Plants (incl. ecology or food chain)",
        topic: "Stomata & Transport",
        shift: "Shift 2",
        level: "Easy",
        q_en: "Which plant tissue is responsible for the translocation of prepared food (sucrose) from leaves to other parts?",
        q_bn: "পাতা থেকে উৎপন্ন খাদ্য (সুক্রোজ) উদ্ভিদের অন্যান্য অংশে পরিবহনের জন্য কোন কলা দায়ী?",
        opts_en: ["Xylem", "Phloem", "Parenchyma", "Sclerenchyma"],
        opts_bn: ["জাইলেম", "ফ্লোয়েম", "প্যারেনকাইমা", "স্ক্লেরেনকাইমা"],
        ans: 1,
        analysis_en: "Phloem conducts food bidirectionally using ATP, whereas Xylem transports water and minerals unidirectionally from roots.",
        analysis_bn: "ফ্লোয়েম ATP ব্যবহার করে উভমুখীভাবে খাদ্য পরিবহন করে, যেখানে জাইলেম মূল থেকে একমুখীভাবে জল ও খনিজ লবণ পরিবহন করে।",
        pyq_en: "Food is stored in plants in the form of Starch.",
        pyq_bn: "উদ্ভিদে খাদ্য শ্বেতসার (Starch) রূপে সঞ্চিত থাকে।"
      }
    ];
    // ============================================================
    // END OF MANUAL QUESTION ADD SECTION
    // ============================================================

    // ==================== GLOBAL STATE ====================
    let rawDataset = [...MANUAL_QUESTION_BANK];
    let questions = []; // Active session questions
    let currentIndex = 0;
    let mode = "exam"; // "exam" | "practice"
    let qLang = "bi";
    let solLang = "bi";
    let customMinutes = 15;
    let fullscreenLock = false;
    let violationCount = 0;
    let testSubmitted = false;

    // Zoom state (75% to 150% in 10% steps)
    let zoomLevel = 100;

    // Per-question state arrays
    let userAnswers = [];       // null or option index (0-3)
    let answerHistory = [];     // array of option indices selected over time (for option-change tracking)
    let visited = [];           // boolean
    let markedForReview = [];   // boolean
    let checkedInPractice = []; // boolean
    let timeSpent = [];         // seconds spent per question

    // Timers
    let globalTimerInterval = null;
    let remainingSeconds = 0;
    let elapsedTotalSeconds = 0;
    let perQTimerInterval = null;

    // Helper: show toast
    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.classList.remove("hidden");
      clearTimeout(t._timer);
      t._timer = setTimeout(() => t.classList.add("hidden"), 2500);
    }

    // Format seconds nicely
    function formatMMSS(sec) {
      const m = Math.floor(sec / 60).toString().padStart(2, "0");
      const s = (sec % 60).toString().padStart(2, "0");
      return `${m}:${s}`;
    }
    function formatHumanTime(sec) {
      if (sec < 60) return `${sec}s`;
      const m = Math.floor(sec / 60);
      const s = sec % 60;
      return `${m}m ${s}s`;
    }

    // ==================== ZOOM CONTROLS ====================
    function applyZoom() {
      const container = document.getElementById("q-zoom-container");
      const resetBtn = document.getElementById("zoom-reset-btn");
      if (container) container.style.fontSize = `${zoomLevel}%`;
      if (resetBtn) resetBtn.textContent = `${zoomLevel}%`;
    }
    document.getElementById("zoom-in-btn").addEventListener("click", () => {
      zoomLevel = Math.min(150, zoomLevel + 10);
      applyZoom();
    });
    document.getElementById("zoom-out-btn").addEventListener("click", () => {
      zoomLevel = Math.max(75, zoomLevel - 10);
      applyZoom();
    });
    document.getElementById("zoom-reset-btn").addEventListener("click", () => {
      zoomLevel = 100;
      applyZoom();
    });

    // ==================== THEME TOGGLE ====================
    function toggleTheme() {
      document.documentElement.classList.toggle("dark");
      const isDark = document.documentElement.classList.contains("dark");
      document.querySelectorAll(".theme-icon").forEach(el => (el.textContent = isDark ? "☀️" : "🌙"));
      document.querySelectorAll(".theme-label").forEach(el => (el.textContent = isDark ? "Light" : "Dark"));
    }
    ["setup-theme-btn", "exam-theme-btn", "analysis-theme-btn"].forEach(id => {
      document.getElementById(id).addEventListener("click", toggleTheme);
    });

    // ==================== SETUP FILTERS & CONTROLS ====================
    function uniqueVals(arr, key) {
      return [...new Set(arr.map(item => (item[key] || "").toString().trim()).filter(Boolean))];
    }

    function populateSelect(id, label, values) {
      const sel = document.getElementById(id);
      sel.innerHTML = `<option value="ALL">All ${label}</option>` +
        values.map(v => `<option value="${v}">${v}</option>`).join("");
    }

    function refreshFilters() {
      document.getElementById("dataset-badge").textContent = `Manual Question Bank: ${rawDataset.length} Qs`;
      populateSelect("filter-subject", "Subjects", uniqueVals(rawDataset, "subject"));
      populateSelect("filter-chapter", "Chapters", uniqueVals(rawDataset, "chapter"));
      populateSelect("filter-shift", "Shifts", uniqueVals(rawDataset, "shift"));
      populateSelect("filter-topic", "Topics", uniqueVals(rawDataset, "topic"));
      populateSelect("filter-level", "Levels", uniqueVals(rawDataset, "level"));
      updateMatchingCount();
    }

    function getFilteredQuestions() {
      const sub = document.getElementById("filter-subject").value;
      const chap = document.getElementById("filter-chapter").value;
      const shift = document.getElementById("filter-shift").value;
      const topic = document.getElementById("filter-topic").value;
      const level = document.getElementById("filter-level").value;
      return rawDataset.filter(q => {
        if (sub !== "ALL" && (q.subject || "") !== sub) return false;
        if (chap !== "ALL" && (q.chapter || "") !== chap) return false;
        if (shift !== "ALL" && (q.shift || "") !== shift) return false;
        if (topic !== "ALL" && (q.topic || "") !== topic) return false;
        if (level !== "ALL" && (q.level || "") !== level) return false;
        return true;
      });
    }

    function updateMatchingCount() {
      document.getElementById("matching-count").textContent = getFilteredQuestions().length;
    }

    ["filter-subject", "filter-chapter", "filter-shift", "filter-topic", "filter-level"].forEach(id => {
      document.getElementById(id).addEventListener("change", updateMatchingCount);
    });

    // Mode cards
    document.querySelectorAll(".mode-card").forEach(btn => {
      btn.addEventListener("click", () => {
        mode = btn.dataset.mode;
        document.querySelectorAll(".mode-card").forEach(c => {
          const active = c.dataset.mode === mode;
          c.classList.toggle("border-blue-600", active);
          c.classList.toggle("bg-blue-50/70", active);
          c.classList.toggle("dark:bg-blue-950/40", active);
          c.classList.toggle("border-slate-200", !active);
          c.classList.toggle("dark:border-slate-700", !active);
          const dot = c.querySelector("span.rounded-full");
          dot.className = active
            ? "w-4 h-4 rounded-full border-4 border-blue-600 bg-white"
            : "w-4 h-4 rounded-full border-2 border-slate-400";
        });
      });
    });

    // Timer presets
    document.querySelectorAll(".timer-preset").forEach(btn => {
      btn.addEventListener("click", () => {
        customMinutes = parseInt(btn.dataset.mins, 10);
        document.getElementById("custom-timer-input").value = customMinutes;
        document.querySelectorAll(".timer-preset").forEach(b => {
          const active = b === btn;
          b.className = active
            ? "timer-preset px-3 py-1.5 rounded-lg text-xs font-semibold border border-blue-600 bg-blue-600 text-white"
            : "timer-preset px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-300 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800";
        });
      });
    });
    document.getElementById("custom-timer-input").addEventListener("input", e => {
      customMinutes = Math.max(1, parseInt(e.target.value, 10) || 15);
    });

    // ==================== SHUFFLE HELPERS ====================
    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function cloneAndShuffleOptions(q) {
      const indices = [0, 1, 2, 3];
      const shuffled = shuffleArray(indices);
      const newAns = shuffled.indexOf(Number(q.ans));
      return {
        ...q,
        opts_en: shuffled.map(i => (q.opts_en && q.opts_en[i] !== undefined ? q.opts_en[i] : "")),
        opts_bn: shuffled.map(i => (q.opts_bn && q.opts_bn[i] !== undefined ? q.opts_bn[i] : "")),
        ans: newAns >= 0 ? newAns : Number(q.ans),
      };
    }

    // ==================== START TEST ====================
    document.getElementById("start-test-btn").addEventListener("click", () => {
      const filtered = getFilteredQuestions();
      if (filtered.length === 0) {
        showToast("No questions match the selected filters!");
        return;
      }

      const doShuffleQ = document.getElementById("toggle-shuffle-q").checked;
      const doShuffleOpts = document.getElementById("toggle-shuffle-opts").checked;
      fullscreenLock = document.getElementById("toggle-fullscreen").checked;
      qLang = document.getElementById("setup-q-lang").value;
      solLang = document.getElementById("setup-sol-lang").value;
      document.getElementById("live-q-lang").value = qLang;

      questions = filtered.map(q => ({ ...q }));
      if (doShuffleQ) questions = shuffleArray(questions);
      if (doShuffleOpts) questions = questions.map(cloneAndShuffleOptions);

      const n = questions.length;
      userAnswers = new Array(n).fill(null);
      answerHistory = Array.from({ length: n }, () => []);
      visited = new Array(n).fill(false);
      markedForReview = new Array(n).fill(false);
      checkedInPractice = new Array(n).fill(false);
      timeSpent = new Array(n).fill(0);
      currentIndex = 0;
      violationCount = 0;
      testSubmitted = false;
      elapsedTotalSeconds = 0;
      remainingSeconds = customMinutes * 60;
      zoomLevel = 100;
      applyZoom();

      // Mode UI adjustments
      document.getElementById("exam-mode-pill").textContent = mode === "exam" ? "Exam Mode" : "Practice Mode";
      document.getElementById("timer-label").textContent = mode === "exam" ? "Time Left:" : "Elapsed:";
      document.getElementById("practice-controls").classList.toggle("hidden", mode !== "practice");
      document.getElementById("btn-direct-next").classList.toggle("hidden", mode !== "practice");

      // Switch screens
      document.getElementById("setup-screen").classList.add("hidden");
      document.getElementById("analysis-screen").classList.add("hidden");
      document.getElementById("exam-screen").classList.remove("hidden");

      if (fullscreenLock) requestFS();

      startTimers();
      renderQuestion();
      renderPalette();
    });

    // ==================== FULLSCREEN & ANTI-CHEAT ====================
    function requestFS() {
      const el = document.documentElement;
      if (el.requestFullscreen) el.requestFullscreen().catch(() => {});
      else if (el.webkitRequestFullscreen) el.webkitRequestFullscreen();
    }
    function exitFS() {
      if (document.fullscreenElement && document.exitFullscreen) {
        document.exitFullscreen().catch(() => {});
      }
    }
    document.getElementById("exam-fullscreen-btn").addEventListener("click", () => {
      if (!document.fullscreenElement) requestFS();
      else exitFS();
    });
    document.getElementById("reenter-fullscreen-btn").addEventListener("click", () => {
      document.getElementById("anticheat-modal").classList.add("hidden");
      requestFS();
    });

    function triggerAntiCheat() {
      if (testSubmitted || mode !== "exam" || !fullscreenLock) return;
      if (document.getElementById("exam-screen").classList.contains("hidden")) return;
      violationCount++;
      document.getElementById("violation-count").textContent = violationCount;
      document.getElementById("anticheat-modal").classList.remove("hidden");
    }

    document.addEventListener("fullscreenchange", () => {
      if (!document.fullscreenElement) triggerAntiCheat();
    });
    document.addEventListener("visibilitychange", () => {
      if (document.hidden) triggerAntiCheat();
    });

    // ==================== TIMERS ====================
    function startTimers() {
      clearInterval(globalTimerInterval);
      clearInterval(perQTimerInterval);

      const timerEl = document.getElementById("global-timer");
      timerEl.textContent = mode === "exam" ? formatMMSS(remainingSeconds) : formatMMSS(0);

      globalTimerInterval = setInterval(() => {
        elapsedTotalSeconds++;
        if (mode === "exam") {
          remainingSeconds--;
          timerEl.textContent = formatMMSS(Math.max(0, remainingSeconds));
          if (remainingSeconds <= 0) {
            clearInterval(globalTimerInterval);
            submitTest();
          }
        } else {
          timerEl.textContent = formatMMSS(elapsedTotalSeconds);
        }
      }, 1000);

      perQTimerInterval = setInterval(() => {
        if (!testSubmitted) {
          timeSpent[currentIndex]++;
          document.getElementById("per-q-timer").textContent = formatMMSS(timeSpent[currentIndex]);
        }
      }, 1000);
    }

    // ==================== RENDER QUESTION & OPTIONS ====================
    function buildBilingualHTML(en, bn, lang, isBnBold = false) {
      if (lang === "en") return `<div>${en || bn || ""}</div>`;
      if (lang === "bn") return `<div class="font-bn">${bn || en || ""}</div>`;
      return `<div>${en || ""}</div>${bn ? `<div class="font-bn ${isBnBold ? 'font-semibold' : 'text-slate-600 dark:text-slate-300'} text-[0.95em]">${bn}</div>` : ""}`;
    }

    function renderQuestion() {
      const q = questions[currentIndex];
      visited[currentIndex] = true;

      document.getElementById("q-number").textContent = currentIndex + 1;
      document.getElementById("q-chapter-tag").textContent = q.chapter || q.subject || "Biology";
      document.getElementById("per-q-timer").textContent = formatMMSS(timeSpent[currentIndex]);

      // Stem
      document.getElementById("q-stem").innerHTML = buildBilingualHTML(q.q_en, q.q_bn, qLang);

      // Options
      const letters = ["A", "B", "C", "D"];
      const optsContainer = document.getElementById("q-options");
      optsContainer.innerHTML = "";
      const selected = userAnswers[currentIndex];
      const showFeedback = mode === "practice" && checkedInPractice[currentIndex];

      for (let i = 0; i < 4; i++) {
        const isSelected = selected === i;
        const isCorrect = Number(q.ans) === i;
        let classes = "border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800/50 hover:border-blue-400";
        if (showFeedback) {
          if (isCorrect) classes = "border-emerald-500 bg-emerald-50 dark:bg-emerald-950/40";
          else if (isSelected && !isCorrect) classes = "border-red-500 bg-red-50 dark:bg-red-950/40";
        } else if (isSelected) {
          classes = "border-blue-600 bg-blue-50/70 dark:bg-blue-950/40 ring-1 ring-blue-500";
        }

        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = `w-full text-left p-3.5 rounded-xl border-2 flex items-start gap-3 transition ${classes}`;
        btn.innerHTML = `
          <span class="w-6 h-6 mt-0.5 rounded-full border-2 flex items-center justify-center text-xs font-bold shrink-0 ${isSelected ? 'border-blue-600 bg-blue-600 text-white' : 'border-slate-400 text-slate-600 dark:text-slate-300'}">${letters[i]}</span>
          <div class="flex-1 leading-snug space-y-0.5" style="font-size: 0.96em;">
            ${buildBilingualHTML(q.opts_en?.[i], q.opts_bn?.[i], qLang)}
          </div>
        `;
        btn.addEventListener("click", () => {
          // Track option-change history (exclude duplicate clicks on the same option)
          const hist = answerHistory[currentIndex];
          if (hist.length === 0 || hist[hist.length - 1] !== i) {
            hist.push(i);
          }
          userAnswers[currentIndex] = i;
          if (mode === "practice") {
            checkedInPractice[currentIndex] = true;
          }
          renderQuestion();
          renderPalette();
        });
        optsContainer.appendChild(btn);
      }

      // Practice feedback
      const fb = document.getElementById("practice-feedback");
      if (mode === "practice" && checkedInPractice[currentIndex]) {
        const correct = selected === Number(q.ans);
        fb.classList.remove("hidden");
        fb.className = `rounded-xl border p-4 space-y-2.5 text-sm ${correct ? 'border-emerald-300 bg-emerald-50/70 dark:bg-emerald-950/30 dark:border-emerald-800' : 'border-red-300 bg-red-50/70 dark:bg-red-950/30 dark:border-red-800'}`;
        fb.innerHTML = `
          <div class="font-bold ${correct ? 'text-emerald-700 dark:text-emerald-300' : 'text-red-700 dark:text-red-300'}">
            ${correct ? '✓ Correct Answer!' : `✗ Incorrect! Correct Option: ${letters[q.ans]}`}
          </div>
          <div class="text-slate-700 dark:text-slate-200 space-y-1">
            ${buildBilingualHTML(q.analysis_en, q.analysis_bn, solLang)}
          </div>
          ${(q.pyq_en || q.pyq_bn) ? `<div class="p-2.5 rounded-lg bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800 text-xs text-amber-900 dark:text-amber-200">
            <strong>📌 PYQ Note:</strong> ${buildBilingualHTML(q.pyq_en, q.pyq_bn, solLang)}
          </div>` : ""}
        `;
      } else {
        fb.classList.add("hidden");
      }

      document.getElementById("btn-prev").disabled = currentIndex === 0;
      document.getElementById("btn-prev").classList.toggle("opacity-50", currentIndex === 0);
      renderPalette();
    }

    // ==================== PALETTE ====================
    function getStatusClass(i) {
      const ans = userAnswers[i] !== null;
      const mrk = markedForReview[i];
      if (!visited[i]) return "status-not-visited";
      if (ans && mrk) return "status-answered-marked";
      if (mrk) return "status-marked";
      if (ans) return "status-answered";
      return "status-not-answered";
    }

    function renderPalette() {
      const grid = document.getElementById("palette-grid");
      grid.innerHTML = "";
      let cAns = 0, cNotAns = 0, cNotVis = 0, cMrk = 0, cAnsMrk = 0;

      questions.forEach((_, i) => {
        const cls = getStatusClass(i);
        if (cls === "status-answered") cAns++;
        else if (cls === "status-not-answered") cNotAns++;
        else if (cls === "status-not-visited") cNotVis++;
        else if (cls === "status-marked") cMrk++;
        else if (cls === "status-answered-marked") cAnsMrk++;

        const b = document.createElement("button");
        b.type = "button";
        b.className = `tcs-badge ${cls} ${i === currentIndex ? "active-q" : ""}`;
        b.textContent = i + 1;
        b.addEventListener("click", () => {
          currentIndex = i;
          renderQuestion();
          document.getElementById("palette-sidebar").classList.add("translate-x-full");
        });
        grid.appendChild(b);
      });

      document.getElementById("count-answered").textContent = cAns;
      document.getElementById("count-not-answered").textContent = cNotAns;
      document.getElementById("count-not-visited").textContent = cNotVis;
      document.getElementById("count-marked").textContent = cMrk;
      document.getElementById("count-answered-marked").textContent = cAnsMrk;
    }

    // ==================== ACTION BAR BUTTONS ====================
    document.getElementById("live-q-lang").addEventListener("change", e => {
      qLang = e.target.value;
      renderQuestion();
    });

    document.getElementById("check-answer-btn").addEventListener("click", () => {
      checkedInPractice[currentIndex] = true;
      renderQuestion();
    });

    document.getElementById("btn-mark-review").addEventListener("click", () => {
      markedForReview[currentIndex] = true;
      if (currentIndex < questions.length - 1) currentIndex++;
      renderQuestion();
    });

    document.getElementById("btn-clear").addEventListener("click", () => {
      userAnswers[currentIndex] = null;
      markedForReview[currentIndex] = false;
      checkedInPractice[currentIndex] = false;
      renderQuestion();
    });

    document.getElementById("btn-prev").addEventListener("click", () => {
      if (currentIndex > 0) {
        currentIndex--;
        renderQuestion();
      }
    });

    function goNext() {
      if (currentIndex < questions.length - 1) {
        currentIndex++;
        renderQuestion();
      } else {
        showToast("You are on the last question.");
      }
    }
    document.getElementById("btn-save-next").addEventListener("click", goNext);
    document.getElementById("btn-direct-next").addEventListener("click", goNext);

    // Mobile Palette drawer
    document.getElementById("toggle-palette-btn").addEventListener("click", () => {
      document.getElementById("palette-sidebar").classList.remove("translate-x-full");
    });
    document.getElementById("close-palette-btn").addEventListener("click", () => {
      document.getElementById("palette-sidebar").classList.add("translate-x-full");
    });

    // Submit modal
    document.getElementById("btn-submit").addEventListener("click", () => {
      const ans = userAnswers.filter(x => x !== null).length;
      const mrk = markedForReview.filter(Boolean).length;
      document.getElementById("sub-answered").textContent = ans;
      document.getElementById("sub-not-answered").textContent = questions.length - ans;
      document.getElementById("sub-marked").textContent = mrk;
      document.getElementById("submit-modal").classList.remove("hidden");
    });
    document.getElementById("cancel-submit-btn").addEventListener("click", () => {
      document.getElementById("submit-modal").classList.add("hidden");
    });
    document.getElementById("confirm-submit-btn").addEventListener("click", () => {
      document.getElementById("submit-modal").classList.add("hidden");
      submitTest();
    });

    // ==================== SUBMIT & ANALYSIS ====================
    let activeAnalysisFilter = "all";

    function hasOptionChanged(i) {
      return answerHistory[i] && answerHistory[i].length > 1;
    }

    function submitTest() {
      testSubmitted = true;
      clearInterval(globalTimerInterval);
      clearInterval(perQTimerInterval);
      exitFS();

      let correct = 0, wrong = 0, unattempted = 0;
      let optChangedTotal = 0, optChangedCorrect = 0, optChangedWrong = 0;

      questions.forEach((q, i) => {
        const ua = userAnswers[i];
        const isCorrect = ua !== null && ua === Number(q.ans);
        const isWrong = ua !== null && !isCorrect;

        if (ua === null) unattempted++;
        else if (isCorrect) correct++;
        else wrong++;

        if (hasOptionChanged(i)) {
          optChangedTotal++;
          if (isCorrect) optChangedCorrect++;
          else if (isWrong) optChangedWrong++;
        }
      });

      const attempted = correct + wrong;
      const score = correct * 1 - wrong * (1 / 3);
      const accuracy = attempted > 0 ? Math.round((correct / attempted) * 100) : 0;
      const total = questions.length || 1;
      const avgTimeSec = Math.round(elapsedTotalSeconds / total);

      document.getElementById("kpi-score").textContent = score.toFixed(2);
      document.getElementById("kpi-accuracy").textContent = `${accuracy}%`;
      document.getElementById("kpi-attempted").textContent = `${attempted}/${questions.length}`;
      document.getElementById("kpi-correct").textContent = correct;
      document.getElementById("kpi-wrong").textContent = wrong;
      document.getElementById("kpi-unattempted").textContent = unattempted;
      document.getElementById("kpi-time").textContent = formatHumanTime(elapsedTotalSeconds);
      document.getElementById("kpi-avg-time").textContent = formatHumanTime(avgTimeSec);

      document.getElementById("kpi-opt-changed").textContent = optChangedTotal;
      document.getElementById("kpi-opt-changed-correct").textContent = optChangedCorrect;
      document.getElementById("kpi-opt-changed-wrong").textContent = optChangedWrong;

      document.getElementById("bar-correct").style.width = `${(correct / total) * 100}%`;
      document.getElementById("bar-wrong").style.width = `${(wrong / total) * 100}%`;
      document.getElementById("bar-unattempted").style.width = `${(unattempted / total) * 100}%`;
      document.getElementById("breakdown-summary").textContent = `${correct} Correct • ${wrong} Wrong • ${unattempted} Skipped`;

      document.getElementById("analysis-sol-lang").value = solLang;
      document.getElementById("exam-screen").classList.add("hidden");
      document.getElementById("analysis-screen").classList.remove("hidden");
      renderAnalysisList();
    }

    function renderAnalysisList() {
      const container = document.getElementById("analysis-list");
      const currentSolLang = document.getElementById("analysis-sol-lang").value;
      const letters = ["A", "B", "C", "D"];
      const avgTimeSec = Math.round(elapsedTotalSeconds / (questions.length || 1));
      container.innerHTML = "";

      questions.forEach((q, i) => {
        const ua = userAnswers[i];
        const isUnattempted = ua === null;
        const isCorrect = !isUnattempted && ua === Number(q.ans);
        const isWrong = !isUnattempted && !isCorrect;
        const isMarked = markedForReview[i];
        const changed = hasOptionChanged(i);

        if (activeAnalysisFilter === "correct" && !isCorrect) return;
        if (activeAnalysisFilter === "wrong" && !isWrong) return;
        if (activeAnalysisFilter === "unattempted" && !isUnattempted) return;
        if (activeAnalysisFilter === "marked" && !isMarked) return;
        if (activeAnalysisFilter === "changed" && !changed) return;

        const badge = isCorrect
          ? `<span class="px-2 py-0.5 rounded bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300 text-xs font-bold">✓ Correct (+1)</span>`
          : isWrong
          ? `<span class="px-2 py-0.5 rounded bg-red-100 text-red-700 dark:bg-red-900/40 dark:text-red-300 text-xs font-bold">✗ Wrong (-0.33)</span>`
          : `<span class="px-2 py-0.5 rounded bg-slate-200 text-slate-700 dark:bg-slate-700 dark:text-slate-200 text-xs font-bold">Skipped (0)</span>`;

        // Time pace tag
        const t = timeSpent[i];
        const paceTag = t === 0
          ? `<span class="text-slate-400">Not spent</span>`
          : t <= Math.max(15, avgTimeSec * 0.75)
          ? `<span class="text-emerald-600 dark:text-emerald-400 font-semibold">Fast</span>`
          : t <= Math.max(30, avgTimeSec * 1.25)
          ? `<span class="text-amber-600 dark:text-amber-400 font-semibold">Average</span>`
          : `<span class="text-red-600 dark:text-red-400 font-semibold">Slow</span>`;

        // Option-change note
        let changeBanner = "";
        if (changed) {
          const path = answerHistory[i].map(idx => `Option ${letters[idx]}`).join(" → ");
          const resultNote = isCorrect
            ? `<span class="font-bold text-emerald-700 dark:text-emerald-300">Result: Correct after change (+1 gained)</span>`
            : isWrong
            ? `<span class="font-bold text-red-700 dark:text-red-300">Result: Wrong after change (-0.33 lost)</span>`
            : `<span class="font-bold text-slate-600 dark:text-slate-300">Result: Cleared before submit (0)</span>`;
          changeBanner = `
            <div class="rounded-lg border px-3 py-2 text-xs flex flex-wrap items-center justify-between gap-2 ${
              isCorrect
                ? "bg-emerald-50 border-emerald-200 dark:bg-emerald-950/30 dark:border-emerald-800"
                : isWrong
                ? "bg-red-50 border-red-200 dark:bg-red-950/30 dark:border-red-800"
                : "bg-sky-50 border-sky-200 dark:bg-sky-950/30 dark:border-sky-800"
            }">
              <div class="flex items-center gap-1.5 flex-wrap">
                <span class="font-bold text-sky-700 dark:text-sky-300">⇄ Option Changed:</span>
                <span class="font-mono font-semibold text-slate-800 dark:text-slate-200">${path}</span>
              </div>
              <div>${resultNote}</div>
            </div>
          `;
        }

        const optsHTML = [0, 1, 2, 3].map(idx => {
          const correctOpt = idx === Number(q.ans);
          const userOpt = idx === ua;
          let cls = "border-slate-200 dark:border-slate-700";
          if (correctOpt) cls = "border-emerald-500 bg-emerald-50 dark:bg-emerald-950/40";
          else if (userOpt && !correctOpt) cls = "border-red-500 bg-red-50 dark:bg-red-950/40";
          return `
            <div class="p-2.5 rounded-lg border ${cls} text-xs sm:text-sm flex items-start gap-2">
              <span class="font-bold shrink-0">${letters[idx]}.</span>
              <div class="flex-1">${buildBilingualHTML(q.opts_en?.[idx], q.opts_bn?.[idx], qLang)}</div>
              ${correctOpt ? '<span class="text-emerald-600 font-bold text-xs shrink-0">Correct</span>' : ""}
              ${userOpt && !correctOpt ? '<span class="text-red-600 font-bold text-xs shrink-0">Your Ans</span>' : ""}
            </div>
          `;
        }).join("");

        const card = document.createElement("div");
        card.className = "bg-white dark:bg-slate-900 rounded-xl border border-slate-200 dark:border-slate-800 p-4 sm:p-5 shadow-sm space-y-3";
        card.innerHTML = `
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2 flex-wrap">
              <span class="text-sm font-extrabold">Q${i + 1}.</span>
              ${badge}
              ${isMarked ? '<span class="px-2 py-0.5 rounded bg-purple-100 text-purple-700 dark:bg-purple-900/40 dark:text-purple-300 text-xs font-bold">Marked</span>' : ""}
              ${changed ? '<span class="px-2 py-0.5 rounded bg-sky-100 text-sky-700 dark:bg-sky-900/40 dark:text-sky-300 text-xs font-bold">⇄ Option Changed</span>' : ""}
            </div>
            <span class="px-2.5 py-0.5 rounded-full bg-slate-100 dark:bg-slate-800 text-xs font-mono font-semibold text-slate-600 dark:text-slate-300 flex items-center gap-1.5">
              <span>⏱ ${formatHumanTime(t)}</span>
              <span class="text-[10px]">(${paceTag})</span>
            </span>
          </div>
          ${changeBanner}
          <div class="text-sm sm:text-base font-medium space-y-1">
            ${buildBilingualHTML(q.q_en, q.q_bn, qLang)}
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">${optsHTML}</div>
          <div class="rounded-lg bg-blue-50/70 dark:bg-blue-950/30 border border-blue-200 dark:border-blue-900 p-3 text-xs sm:text-sm space-y-1">
            <div class="font-bold text-blue-800 dark:text-blue-300">💡 Detailed Solution:</div>
            <div class="text-slate-700 dark:text-slate-200 space-y-1">${buildBilingualHTML(q.analysis_en, q.analysis_bn, currentSolLang)}</div>
          </div>
          ${(q.pyq_en || q.pyq_bn) ? `
          <div class="rounded-lg bg-amber-50 dark:bg-amber-950/30 border border-amber-200 dark:border-amber-800 p-3 text-xs text-amber-900 dark:text-amber-200 space-y-1">
            <div class="font-bold">📌 High-Yield PYQ Note:</div>
            <div>${buildBilingualHTML(q.pyq_en, q.pyq_bn, currentSolLang)}</div>
          </div>` : ""}
        `;
        container.appendChild(card);
      });

      if (!container.innerHTML) {
        container.innerHTML = `<div class="text-center py-10 text-sm text-slate-500">No questions in this filter category.</div>`;
      }
    }

    document.querySelectorAll(".analysis-tab").forEach(btn => {
      btn.addEventListener("click", () => {
        activeAnalysisFilter = btn.dataset.filter;
        document.querySelectorAll(".analysis-tab").forEach(b => {
          const active = b === btn;
          b.className = active
            ? "analysis-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-blue-600 text-white"
            : "analysis-tab px-3 py-1.5 rounded-lg text-xs font-bold bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700";
        });
        renderAnalysisList();
      });
    });

    document.getElementById("analysis-sol-lang").addEventListener("change", renderAnalysisList);

    document.getElementById("reattempt-btn").addEventListener("click", () => {
      document.getElementById("analysis-screen").classList.add("hidden");
      document.getElementById("setup-screen").classList.remove("hidden");
    });

    // Init
    refreshFilters();
  </script>
</body>
</html>
