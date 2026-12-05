# Tri-Service-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tri-Service Prep — BMA, BAFA, BNA & ISSB Portal</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Bengali:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Inter', 'Noto Sans Bengali', sans-serif;
      background-color: #0b1117;
      color: #e6edf3;
    }
    .bangla { font-family: 'Noto Sans Bengali', 'Inter', sans-serif; }
    .glass {
      background: rgba(22, 27, 34, 0.85);
      border: 1px solid rgba(48, 54, 61, 0.8);
      backdrop-filter: blur(10px);
    }
    .pulse-red { animation: pulseRed 1s infinite; }
    @keyframes pulseRed {
      0%, 100% { color: #f87171; }
      50% { color: #ef4444; transform: scale(1.04); }
    }
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #0d1117; }
    ::-webkit-scrollbar-thumb { background: #30363d; border-radius: 4px; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- TOP NAVBAR -->
  <header class="sticky top-0 z-40 glass border-b border-slate-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
      <div class="flex items-center gap-3 cursor-pointer" onclick="switchTab('dashboard')">
        <div class="w-10 h-10 rounded-lg bg-gradient-to-br from-emerald-600 via-sky-600 to-amber-500 flex items-center justify-center font-extrabold text-white shadow-lg">
          TS
        </div>
        <div>
          <h1 class="text-lg font-extrabold tracking-tight text-white leading-none">Tri-Service Prep</h1>
          <p class="text-[11px] text-slate-400 tracking-wide uppercase">BMA • BAFA • BNA • ISSB</p>
        </div>
      </div>

      <nav class="flex items-center gap-1 sm:gap-2">
        <button id="nav-dashboard" onclick="switchTab('dashboard')" class="nav-btn px-3 py-2 rounded-lg text-sm font-semibold bg-emerald-600/20 text-emerald-400 border border-emerald-500/30">Dashboard</button>
        <button id="nav-mcq" onclick="switchTab('mcq')" class="nav-btn px-3 py-2 rounded-lg text-sm font-semibold text-slate-300 hover:bg-slate-800">Preli MCQ</button>
        <button id="nav-written" onclick="switchTab('written')" class="nav-btn px-3 py-2 rounded-lg text-sm font-semibold text-slate-300 hover:bg-slate-800">BMA Written & AI</button>
        <button onclick="openSettingsModal()" title="AI Engine & API Key Settings" class="ml-1 p-2 rounded-lg text-slate-300 hover:bg-slate-800 border border-slate-700">
          ⚙️
        </button>
      </nav>
    </div>
  </header>

  <!-- MAIN CONTENT -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6">

    <!-- ==================== TAB 1: DASHBOARD ==================== -->
    <section id="tab-dashboard" class="space-y-6">
      <div class="rounded-2xl p-6 sm:p-8 bg-gradient-to-r from-emerald-950/90 via-slate-900 to-sky-950/90 border border-slate-800 shadow-xl">
        <span class="inline-block px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider bg-emerald-500/15 text-emerald-400 border border-emerald-500/30 mb-3">
          Bangladesh Armed Forces Officer Cadet Portal
        </span>
        <h2 class="text-2xl sm:text-4xl font-extrabold text-white mb-2">Prepare for Commission. Conquer the Preli.</h2>
        <p class="text-slate-300 max-w-2xl text-sm sm:text-base">
          Full-length timed preliminary mock exams for <strong>BMA Officer Cadet</strong>, <strong>BAFA Officer Cadet</strong>, <strong>BNA Officer Cadet</strong>, and <strong>ISSB Day-1 IQ Screening</strong> — plus a BMA Written Bank with strict AI Bangla Banan & Grammar checking.
        </p>
        <div class="mt-5 flex flex-wrap gap-3">
          <button onclick="switchTab('mcq')" class="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm shadow-lg transition">
            Start Preli Mock Exam →
          </button>
          <button onclick="switchTab('written')" class="px-5 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-semibold text-sm border border-slate-700 transition">
            BMA Written & AI Checker
          </button>
        </div>
      </div>

      <!-- ANALYTICS CARDS -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="glass rounded-xl p-4">
          <p class="text-xs text-slate-400 uppercase font-semibold">Total Exams Taken</p>
          <p id="stat-exams" class="text-3xl font-extrabold text-white mt-1">0</p>
        </div>
        <div class="glass rounded-xl p-4">
          <p class="text-xs text-slate-400 uppercase font-semibold">Average Accuracy</p>
          <p id="stat-avg" class="text-3xl font-extrabold text-emerald-400 mt-1">0%</p>
        </div>
        <div class="glass rounded-xl p-4">
          <p class="text-xs text-slate-400 uppercase font-semibold">Best Score</p>
          <p id="stat-best" class="text-3xl font-extrabold text-amber-400 mt-1">0%</p>
        </div>
        <div class="glass rounded-xl p-4">
          <p class="text-xs text-slate-400 uppercase font-semibold">AI Written Checks</p>
          <p id="stat-written" class="text-3xl font-extrabold text-sky-400 mt-1">0</p>
        </div>
      </div>

      <!-- RECENT HISTORY -->
      <div class="glass rounded-2xl p-5">
        <div class="flex items-center justify-between mb-4">
          <h3 class="text-lg font-bold text-white">Recent Exam Attempts</h3>
          <button onclick="clearHistory()" class="text-xs px-3 py-1.5 rounded-lg bg-red-500/10 text-red-400 hover:bg-red-500/20 border border-red-500/20">
            Clear History
          </button>
        </div>
        <div id="history-list" class="space-y-2 text-sm text-slate-400">
          No exams taken yet. Start a preliminary mock test to track your progress!
        </div>
      </div>
    </section>

    <!-- ==================== TAB 2: PRELI MCQ ==================== -->
    <section id="tab-mcq" class="hidden space-y-6">
      <!-- TRACK SELECTION VIEW -->
      <div id="mcq-setup" class="space-y-6">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <h2 class="text-2xl font-extrabold text-white">Select Preliminary Exam Track</h2>
            <p class="text-sm text-slate-400">Choose your force, mode, and question count to begin.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <select id="mcq-subject-filter" class="bg-slate-900 border border-slate-700 text-sm rounded-lg px-3 py-2 text-white">
              <option value="ALL">Full Mock (All Subjects)</option>
              <option value="IQ">IQ (Verbal & Non-Verbal)</option>
              <option value="GK">Bangladesh & Defence GK</option>
              <option value="English">English</option>
              <option value="MathPhysics">Math & Physics</option>
              <option value="Bangla">Bangla (বাংলা)</option>
            </select>
            <select id="mcq-count" class="bg-slate-900 border border-slate-700 text-sm rounded-lg px-3 py-2 text-white">
              <option value="5">5 Questions (Quick)</option>
              <option value="10" selected>10 Questions (Standard)</option>
              <option value="15">15 Questions (Full Drill)</option>
            </select>
          </div>
        </div>

        <div class="grid md:grid-cols-2 gap-4">
          <!-- BMA -->
          <div class="glass rounded-2xl p-5 border-l-4 border-l-emerald-500 flex flex-col justify-between">
            <div>
              <span class="text-xs font-bold uppercase text-emerald-400">Bangladesh Army</span>
              <h3 class="text-xl font-extrabold text-white mt-1">BMA Officer Cadet</h3>
              <p class="text-sm text-slate-400 mt-1">Covers Bangla, English, General Math, Bangladesh & Defence GK, and IQ.</p>
            </div>
            <button onclick="startExam('BMA Officer Cadet')" class="mt-4 w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm">
              Start BMA Officer Cadet Exam
            </button>
          </div>

          <!-- BAFA -->
          <div class="glass rounded-2xl p-5 border-l-4 border-l-sky-500 flex flex-col justify-between">
            <div>
              <span class="text-xs font-bold uppercase text-sky-400">Bangladesh Air Force</span>
              <h3 class="text-xl font-extrabold text-white mt-1">BAFA Officer Cadet</h3>
              <p class="text-sm text-slate-400 mt-1">Focuses on IQ (Verbal/Non-Verbal), English, Physics, Mathematics, and Air Force GK.</p>
            </div>
            <button onclick="startExam('BAFA Officer Cadet')" class="mt-4 w-full py-2.5 rounded-xl bg-sky-600 hover:bg-sky-500 text-white font-bold text-sm">
              Start BAFA Officer Cadet Exam
            </button>
          </div>

          <!-- BNA -->
          <div class="glass rounded-2xl p-5 border-l-4 border-l-indigo-500 flex flex-col justify-between">
            <div>
              <span class="text-xs font-bold uppercase text-indigo-400">Bangladesh Navy</span>
              <h3 class="text-xl font-extrabold text-white mt-1">BNA Officer Cadet</h3>
              <p class="text-sm text-slate-400 mt-1">Tests IQ, English, General Science/Math, and Maritime & Bangladesh GK.</p>
            </div>
            <button onclick="startExam('BNA Officer Cadet')" class="mt-4 w-full py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-sm">
              Start BNA Officer Cadet Exam
            </button>
          </div>

          <!-- ISSB IQ -->
          <div class="glass rounded-2xl p-5 border-l-4 border-l-amber-500 flex flex-col justify-between">
            <div>
              <span class="text-xs font-bold uppercase text-amber-400">ISSB Dhaka Cantonment</span>
              <h3 class="text-xl font-extrabold text-white mt-1">ISSB Day-1 IQ Screening Drill</h3>
              <p class="text-sm text-slate-400 mt-1">High-speed Verbal & Non-Verbal visual pattern IQ questions for Day-1 screening.</p>
            </div>
            <button onclick="startExam('ISSB Day-1 IQ Screening Drill', 'IQ')" class="mt-4 w-full py-2.5 rounded-xl bg-amber-600 hover:bg-amber-500 text-white font-bold text-sm">
              Start ISSB IQ Drill
            </button>
          </div>
        </div>
      </div>

      <!-- ACTIVE EXAM VIEW -->
      <div id="mcq-active" class="hidden space-y-5">
        <div class="glass rounded-xl p-4 flex flex-wrap items-center justify-between gap-3">
          <div>
            <h3 id="exam-title" class="text-lg font-extrabold text-white">Exam</h3>
            <p id="exam-progress-text" class="text-xs text-slate-400">Question 1 of 10</p>
          </div>
          <div class="flex items-center gap-3">
            <div id="exam-timer" class="px-4 py-1.5 rounded-lg bg-slate-900 border border-slate-700 font-mono text-lg font-bold text-emerald-400">
              10:00
            </div>
            <button onclick="submitExam()" class="px-4 py-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm">
              Submit Exam
            </button>
          </div>
        </div>

        <div class="grid lg:grid-cols-3 gap-5">
          <!-- Question Box -->
          <div class="lg:col-span-2 glass rounded-2xl p-6 space-y-5">
            <div class="flex items-center justify-between">
              <span id="q-subject-badge" class="px-2.5 py-1 rounded-md text-xs font-bold bg-sky-500/15 text-sky-400 border border-sky-500/30">Subject</span>
              <button id="btn-mark-review" onclick="toggleReview()" class="text-xs px-3 py-1 rounded-lg bg-amber-500/10 text-amber-400 border border-amber-500/30 hover:bg-amber-500/20">
                ★ Mark for Review
              </button>
            </div>

            <div id="q-text" class="text-lg font-semibold text-white bangla leading-relaxed"></div>
            <div id="q-svg" class="hidden flex justify-center p-3 bg-slate-900/80 rounded-xl border border-slate-800"></div>

            <div id="q-options" class="space-y-2.5"></div>

            <div class="flex items-center justify-between pt-4 border-t border-slate-800">
              <button onclick="prevQuestion()" class="px-4 py-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-sm font-semibold">← Previous</button>
              <button onclick="nextQuestion()" class="px-4 py-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-sm font-semibold">Next →</button>
            </div>
          </div>

          <!-- Question Palette -->
          <div class="glass rounded-2xl p-5">
            <h4 class="text-sm font-bold text-slate-300 uppercase mb-3">Question Palette</h4>
            <div id="q-palette" class="grid grid-cols-5 gap-2"></div>
            <div class="mt-4 pt-4 border-t border-slate-800 text-xs text-slate-400 space-y-1.5">
              <div class="flex items-center gap-2"><span class="w-3 h-3 rounded bg-emerald-600 inline-block"></span> Answered</div>
              <div class="flex items-center gap-2"><span class="w-3 h-3 rounded bg-amber-500 inline-block"></span> Marked for Review</div>
              <div class="flex items-center gap-2"><span class="w-3 h-3 rounded bg-slate-800 border border-slate-600 inline-block"></span> Unanswered</div>
            </div>
          </div>
        </div>
      </div>

      <!-- EXAM RESULTS VIEW -->
      <div id="mcq-results" class="hidden space-y-6">
        <div class="glass rounded-2xl p-6 text-center space-y-2">
          <span class="text-xs uppercase font-bold text-emerald-400 tracking-wider">Exam Completed</span>
          <h2 id="res-title" class="text-2xl font-extrabold text-white">Result Summary</h2>
          <div class="flex justify-center gap-6 py-4">
            <div>
              <p class="text-xs text-slate-400">Score</p>
              <p id="res-score" class="text-3xl font-extrabold text-emerald-400">0/0</p>
            </div>
            <div>
              <p class="text-xs text-slate-400">Accuracy</p>
              <p id="res-percent" class="text-3xl font-extrabold text-sky-400">0%</p>
            </div>
          </div>
          <button onclick="resetMcqView()" class="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm">
            Back to Exam Tracks
          </button>
        </div>

        <div id="res-review-list" class="space-y-3"></div>
      </div>
    </section>

    <!-- ==================== TAB 3: BMA WRITTEN & AI CHECKER ==================== -->
    <section id="tab-written" class="hidden space-y-6">
      <div class="grid lg:grid-cols-2 gap-6">
        <!-- LEFT: WRITTEN QUESTION & MODEL ANSWER BANK -->
        <div class="glass rounded-2xl p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h2 class="text-xl font-extrabold text-white">BMA Written Question Bank</h2>
            <select id="written-filter" onchange="renderWrittenBank()" class="bg-slate-900 border border-slate-700 text-xs rounded-lg px-3 py-1.5 text-white">
              <option value="ALL">All Subjects</option>
              <option value="Bangla">Bangla (বাংলা)</option>
              <option value="English">English</option>
              <option value="Math">Mathematics</option>
              <option value="GK">General Knowledge</option>
            </select>
          </div>
          <div id="written-bank-list" class="space-y-3 max-h-[650px] overflow-y-auto pr-1"></div>
        </div>

        <!-- RIGHT: STRICT AI ANSWER SHEET CHECKER -->
        <div class="glass rounded-2xl p-5 space-y-4">
          <div class="flex items-center justify-between">
            <div>
              <h2 class="text-xl font-extrabold text-white">Strict AI Answer Sheet Checker</h2>
              <p class="text-xs text-slate-400">Checks Bangla Banan (বানান), Grammar, Structure & Accuracy</p>
            </div>
            <button onclick="openSettingsModal()" class="text-xs px-3 py-1.5 rounded-lg bg-sky-500/15 text-sky-400 border border-sky-500/30 hover:bg-sky-500/25">
              AI Engine: <span id="active-provider-label">Gemini</span>
            </button>
          </div>

          <div class="space-y-3">
            <div>
              <label class="text-xs font-semibold text-slate-300">Question / Topic</label>
              <input id="ai-question-input" type="text" placeholder="e.g., অনুচ্ছেদ লিখুন: মুক্তিযুদ্ধে বাংলাদেশ সেনাবাহিনীর ভূমিকা" class="mt-1 w-full bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 text-sm text-white bangla" />
            </div>

            <div>
              <label class="text-xs font-semibold text-slate-300">Upload Handwritten Answer Sheet (JPG/PNG/WEBP)</label>
              <input id="ai-image-input" type="file" accept="image/*" onchange="previewSheet(event)" class="mt-1 w-full text-xs text-slate-300 file:mr-3 file:py-2 file:px-3 file:rounded-lg file:border-0 file:bg-emerald-600 file:text-white file:font-semibold hover:file:bg-emerald-500" />
              <img id="ai-image-preview" class="hidden mt-2 max-h-48 rounded-lg border border-slate-700 object-contain" />
            </div>

            <div>
              <label class="text-xs font-semibold text-slate-300">Or Type / Paste Student Answer</label>
              <textarea id="ai-text-input" rows="5" placeholder="Write or paste your Bangla/English answer here..." class="mt-1 w-full bg-slate-900 border border-slate-700 rounded-xl p-3 text-sm text-white bangla"></textarea>
            </div>

            <label class="flex items-center gap-2 text-xs text-amber-300 cursor-pointer">
              <input id="ai-strict-bangla" type="checkbox" checked class="rounded accent-amber-500" />
              Ultra-Strict Bangla Banan (বাংলা একাডেমি প্রমিত বানান) & Grammar Deduction Mode
            </label>

            <button id="btn-run-ai" onclick="evaluateAnswerSheet()" class="w-full py-3 rounded-xl bg-gradient-to-r from-emerald-600 to-sky-600 hover:from-emerald-500 hover:to-sky-500 text-white font-extrabold text-sm shadow-lg transition">
              Evaluate Answer Sheet Now
            </button>
          </div>

          <!-- AI REPORT OUTPUT -->
          <div id="ai-report-box" class="hidden rounded-xl bg-slate-900/90 border border-slate-700 p-4 space-y-3 text-sm bangla"></div>
        </div>
      </div>
    </section>
  </main>

  <!-- FOOTER -->
  <footer class="border-t border-slate-800 py-5 text-center text-xs text-slate-500">
    Tri-Service Prep — Bangladesh Armed Forces Preliminary & BMA Written Portal (BMA • BAFA • BNA • ISSB)
  </footer>

  <!-- AI SETTINGS MODAL -->
  <div id="settings-modal" class="hidden fixed inset-0 z-50 bg-black/70 flex items-center justify-center p-4">
    <div class="glass rounded-2xl max-w-md w-full p-6 space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-extrabold text-white">AI Checker Engine & API Key</h3>
        <button onclick="closeSettingsModal()" class="text-slate-400 hover:text-white">✕</button>
      </div>
      <p class="text-xs text-slate-400">
        Your API key is saved only in your browser's <code>localStorage</code>. For handwritten photo checking, use <strong>Gemini</strong> (free tier available at Google AI Studio) or <strong>OpenAI GPT</strong>.
      </p>
      <div class="space-y-3">
        <div>
          <label class="text-xs font-semibold text-slate-300">AI Provider</label>
          <select id="set-provider" class="mt-1 w-full bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white">
            <option value="gemini">Google Gemini (gemini-3.5-flash-lite — Vision + Text)</option>
            <option value="openai">OpenAI GPT (gpt-4o-mini — Vision + Text)</option>
            <option value="deepseek">DeepSeek (deepseek-chat — Text)</option>
            <option value="claude">Anthropic Claude (claude-3-5-sonnet — Text)</option>
          </select>
        </div>
        <div>
          <label class="text-xs font-semibold text-slate-300">API Key</label>
          <input id="set-apikey" type="password" placeholder="Paste your API key here..." class="mt-1 w-full bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white" />
        </div>
      </div>
      <div class="flex justify-end gap-2 pt-2">
        <button onclick="closeSettingsModal()" class="px-4 py-2 rounded-lg bg-slate-800 text-sm text-slate-300">Cancel</button>
        <button onclick="saveSettings()" class="px-4 py-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-sm font-bold text-white">Save Settings</button>
      </div>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT ==================== -->
  <script>
    // 1. AUTHENTIC BANGLADESH ARMED FORCES MCQ BANK (Editable)
    const QUESTION_BANK = [
      // IQ (Verbal & Non-Verbal SVG)
      {
        subject: "IQ",
        q: "Find the next number in the series: 3, 7, 15, 31, 63, ?",
        options: ["125", "127", "128", "126"],
        answer: 1,
        explanation: "Each term is (previous × 2) + 1. So (63 × 2) + 1 = 127."
      },
      {
        subject: "IQ",
        q: "If ARMY is coded as BSNZ, how is NAVY coded?",
        options: ["OBWZ", "MBWX", "OBXZ", "PCWZ"],
        answer: 0,
        explanation: "Each letter shifts forward by +1: N→O, A→B, V→W, Y→Z."
      },
      {
        subject: "IQ",
        q: "Non-Verbal IQ: The arrow rotates 90° clockwise in each step. Which direction will it point in Step 4?",
        svg: `<svg width="260" height="70" viewBox="0 0 260 70"><rect x="5" y="10" width="50" height="50" rx="6" fill="#1e293b" stroke="#475569"/><path d="M30 48 V22 M30 22 L22 30 M30 22 L38 30" stroke="#34d399" stroke-width="3" fill="none"/><rect x="70" y="10" width="50" height="50" rx="6" fill="#1e293b" stroke="#475569"/><path d="M82 35 H108 M108 35 L100 27 M108 35 L100 43" stroke="#34d399" stroke-width="3" fill="none"/><rect x="135" y="10" width="50" height="50" rx="6" fill="#1e293b" stroke="#475569"/><path d="M160 22 V48 M160 48 L152 40 M160 48 L168 40" stroke="#34d399" stroke-width="3" fill="none"/><rect x="200" y="10" width="50" height="50" rx="6" fill="#0f172a" stroke="#f59e0b" stroke-dasharray="4"/><text x="225" y="42" fill="#f59e0b" font-size="22" font-weight="bold" text-anchor="middle">?</text></svg>`,
        options: ["Up (North)", "Right (East)", "Down (South)", "Left (West)"],
        answer: 3,
        explanation: "Step 1: Up → Step 2: Right → Step 3: Down → Step 4: Left (West)."
      },
      {
        subject: "IQ",
        q: "A cadet walks 4 km North, then turns Right and walks 3 km. How far is he from his starting point?",
        options: ["7 km", "5 km", "6 km", "4.5 km"],
        answer: 1,
        explanation: "By Pythagoras theorem: √(4² + 3²) = √(16 + 9) = √25 = 5 km."
      },
      {
        subject: "IQ",
        q: "Odd one out: Captain, Major, Commander, Colonel",
        options: ["Captain", "Major", "Commander", "Colonel"],
        answer: 2,
        explanation: "Commander is a Bangladesh Navy rank, while the others are Bangladesh Army ranks."
      },
      // GK (Bangladesh & Defence)
      {
        subject: "GK",
        q: "Where is the Bangladesh Military Academy (BMA) located?",
        options: ["Mirpur, Dhaka", "Bhatiary, Chattogram", "Savar, Dhaka", "Jashore"],
        answer: 1,
        explanation: "Bangladesh Military Academy (BMA) is located at Bhatiary, Chattogram."
      },
      {
        subject: "GK",
        q: "Where is the Bangladesh Air Force Academy (BAFA) located?",
        options: ["Kurmitola, Dhaka", "Jashore", "Patenga, Chattogram", "Sylhet"],
        answer: 1,
        explanation: "BAFA is located at BAF Base Matiur Rahman in Jashore."
      },
      {
        subject: "GK",
        q: "Where is the Bangladesh Naval Academy (BNA) situated?",
        options: ["Mongla, Bagerhat", "Patenga, Chattogram", "Cox's Bazar", "Khulna"],
        answer: 1,
        explanation: "Bangladesh Naval Academy (BNA) is located at Patenga, Chattogram."
      },
      {
        subject: "GK",
        q: "How many Bir Sreshtho awards were conferred in the 1971 Liberation War of Bangladesh?",
        options: ["5", "7", "9", "11"],
        answer: 1,
        explanation: "Seven freedom fighters were awarded the highest gallantry award, Bir Sreshtho."
      },
      {
        subject: "GK",
        q: "Which date is observed as Armed Forces Day in Bangladesh?",
        options: ["26 March", "21 November", "16 December", "14 December"],
        answer: 1,
        explanation: "21 November marks the joint counter-offensive of the Army, Navy, and Air Force in 1971."
      },
      // English
      {
        subject: "English",
        q: "Choose the correct synonym of 'AUDACIOUS':",
        options: ["Timid", "Bold", "Careful", "Silent"],
        answer: 1,
        explanation: "Audacious means willing to take bold risks."
      },
      {
        subject: "English",
        q: "Neither the officer nor the cadets ___ present at the parade.",
        options: ["was", "were", "is", "has been"],
        answer: 1,
        explanation: "With 'neither...nor', the verb agrees with the closer subject ('cadets' → plural 'were')."
      },
      {
        subject: "English",
        q: "Select the correctly spelled word:",
        options: ["Leutenant", "Lieutenant", "Liutenant", "Lietenant"],
        answer: 1,
        explanation: "The correct military rank spelling is 'Lieutenant'."
      },
      // Math & Physics
      {
        subject: "MathPhysics",
        q: "What is the SI unit of Force?",
        options: ["Joule", "Watt", "Newton", "Pascal"],
        answer: 2,
        explanation: "Force = mass × acceleration, measured in Newtons (N)."
      },
      {
        subject: "MathPhysics",
        q: "If 2x + 5 = 17, what is the value of 3x - 2?",
        options: ["14", "16", "18", "20"],
        answer: 1,
        explanation: "2x = 12 ⇒ x = 6. Therefore 3(6) - 2 = 16."
      },
      {
        subject: "MathPhysics",
        q: "Escape velocity from the Earth's surface is approximately:",
        options: ["9.8 km/s", "11.2 km/s", "7.9 km/s", "15.0 km/s"],
        answer: 1,
        explanation: "Earth's escape velocity is approximately 11.2 km/s."
      },
      // Bangla
      {
        subject: "Bangla",
        q: "নিচের কোন বানানটি শুদ্ধ?",
        options: ["সমীচিন", "সমীচীন", "সমিচীন", "সমিচিন"],
        answer: 1,
        explanation: "বাংলা একাডেমির প্রমিত বানান অনুযায়ী শুদ্ধ রূপ 'সমীচীন'।"
      },
      {
        subject: "Bangla",
        q: "'অগ্নিবীণা' কাব্যগ্রন্থটির রচয়িতা কে?",
        options: ["রবীন্দ্রনাথ ঠাকুর", "কাজী নজরুল ইসলাম", "জসীমউদ্‌দীন", "জীবনানন্দ দাশ"],
        answer: 1,
        explanation: "বিদ্রোহী কবি কাজী নজরুল ইসলাম ১৯২২ সালে 'অগ্নিবীণা' রচনা করেন।"
      },
      {
        subject: "Bangla",
        q: "'সন্ধি' ব্যাকরণের কোন অংশে আলোচিত হয়?",
        options: ["ধ্বনিতত্ত্ব", "রূপতত্ত্ব", "বাক্যতত্ত্ব", "অর্থতত্ত্ব"],
        answer: 0,
        explanation: "সন্ধি বাংলা ব্যাকরণের ধ্বনিতত্ত্ব অংশে আলোচিত হয়।"
      }
    ];

    // 2. BMA WRITTEN QUESTION & MODEL ANSWER BANK
    const WRITTEN_BANK = [
      {
        subject: "Bangla",
        marks: 10,
        question: "অনুচ্ছেদ লিখুন: মুক্তিযুদ্ধে বাংলাদেশ সেনাবাহিনীর ভূমিকা",
        modelAnswer: "১৯৭১ সালের মহান মুক্তিযুদ্ধে বাংলাদেশ সেনাবাহিনীর ভূমিকা ছিল অবিস্মরণীয়। ২৫শে মার্চের কালরাত্রির পর বাঙালি সেনা কর্মকর্তাগণ পাকিস্তানি হানাদার বাহিনীর বিরুদ্ধে সশস্ত্র বিদ্রোহ ঘোষণা করেন। ১১টি সেক্টরে বিভক্ত হয়ে নিয়মিত বাহিনী ও মুক্তিবাহিনী কাঁধে কাঁধ মিলিয়ে যুদ্ধ করে। ২১শে নভেম্বর সেনা, নৌ ও বিমান বাহিনীর সম্মিলিত আক্রমণের মাধ্যমে বিজয়ের পথ সুগম হয়। তাঁদের আত্মত্যাগের বিনিময়ে আমরা পেয়েছি স্বাধীন সার্বভৌম বাংলাদেশ।",
        markingScheme: "শুদ্ধ বানান (৩ নম্বর), তথ্যনির্ভরতা (৪ নম্বর), ভাষাশৈলী ও গঠন (৩ নম্বর)।"
      },
      {
        subject: "Bangla",
        marks: 5,
        question: "বানান শুদ্ধ করে লিখুন: পিপিলিকা, গিতাঞ্জলী, স্বরসতী, মুর্হুমুর্হু, দূর্নিতি",
        modelAnswer: "পিপীলিকা, গীতাঞ্জলি, সরস্বতী, মুহুর্মুহু, দুর্নীতি।",
        markingScheme: "প্রতিটি শুদ্ধ বানানের জন্য ১ নম্বর করে মোট ৫ নম্বর।"
      },
      {
        subject: "English",
        marks: 10,
        question: "Write a short paragraph (80-100 words) on: 'Qualities of a Good Military Officer'.",
        modelAnswer: "A good military officer embodies discipline, integrity, and selfless leadership. In high-pressure situations, an officer must remain calm, make decisive judgments, and prioritize the mission and the welfare of their troops above personal comfort. Physical fitness, mental resilience, and effective communication are equally vital. Above all, true leadership in the armed forces is built on leading by example—inspiring loyalty and courage through unwavering patriotism and moral strength.",
        markingScheme: "Grammar & Vocabulary (4), Coherence & Structure (3), Officer-Like Qualities relevance (3)."
      },
      {
        subject: "Math",
        marks: 10,
        question: "A train 150 meters long passes a pole in 15 seconds. Find its speed in km/h.",
        modelAnswer: "Speed = Distance / Time = 150 m / 15 s = 10 m/s.\nTo convert m/s to km/h, multiply by 18/5:\nSpeed = 10 × (18/5) = 36 km/h.",
        markingScheme: "Formula (2), m/s calculation (4), km/h conversion (4)."
      },
      {
        subject: "GK",
        marks: 10,
        question: "Write 5 key contributions of Bangladesh Armed Forces in UN Peacekeeping Missions.",
        modelAnswer: "1. Bangladesh is consistently among the top troop-contributing countries to UN Peacekeeping.\n2. Maintained peace in conflict zones like Sierra Leone, DR Congo, Mali, and South Sudan.\n3. Built critical infrastructure (roads, bridges) and provided free medical care to locals.\n4. Earned global praise for discipline, professionalism, and neutrality (Bengali was even made an honorary language in Sierra Leone).\n5. Deployed female peacekeepers and formed police units, promoting gender-inclusive peacekeeping.",
        markingScheme: "2 marks per accurate, well-structured point."
      }
    ];

    // STATE
    let currentQuestions = [];
    let currentIdx = 0;
    let userAnswers = [];
    let markedReview = new Set();
    let timerInterval = null;
    let timeLeft = 0;
    let activeTrackName = "";
    let uploadedImageBase64 = null;
    let uploadedImageMime = null;

    // INIT
    document.addEventListener("DOMContentLoaded", () => {
      updateDashboard();
      renderWrittenBank();
      loadSettingsUI();
    });

    // NAVIGATION
    function switchTab(tab) {
      ["dashboard", "mcq", "written"].forEach(t => {
        document.getElementById(`tab-${t}`).classList.toggle("hidden", t !== tab);
        const btn = document.getElementById(`nav-${t}`);
        if (t === tab) {
          btn.className = "nav-btn px-3 py-2 rounded-lg text-sm font-semibold bg-emerald-600/20 text-emerald-400 border border-emerald-500/30";
        } else {
          btn.className = "nav-btn px-3 py-2 rounded-lg text-sm font-semibold text-slate-300 hover:bg-slate-800";
        }
      });
      if (tab === "dashboard") updateDashboard();
    }

    // DASHBOARD & LOCALSTORAGE
    function updateDashboard() {
      const history = JSON.parse(localStorage.getItem("tsp_history") || "[]");
      const writtenCount = parseInt(localStorage.getItem("tsp_written_count") || "0", 10);
      document.getElementById("stat-exams").textContent = history.length;
      document.getElementById("stat-written").textContent = writtenCount;

      if (history.length > 0) {
        const avg = Math.round(history.reduce((a, b) => a + b.percent, 0) / history.length);
        const best = Math.max(...history.map(h => h.percent));
        document.getElementById("stat-avg").textContent = avg + "%";
        document.getElementById("stat-best").textContent = best + "%";
        document.getElementById("history-list").innerHTML = history.slice(0, 8).map(h => `
          <div class="flex items-center justify-between p-3 rounded-xl bg-slate-900/70 border border-slate-800">
            <div>
              <p class="font-bold text-white">${h.track}</p>
              <p class="text-xs text-slate-400">${h.date}</p>
            </div>
            <div class="text-right">
              <span class="px-2.5 py-1 rounded-lg text-xs font-bold ${h.percent >= 60 ? 'bg-emerald-500/15 text-emerald-400' : 'bg-red-500/15 text-red-400'}">
                ${h.score}/${h.total} (${h.percent}%)
              </span>
            </div>
          </div>
        `).join("");
      } else {
        document.getElementById("stat-avg").textContent = "0%";
        document.getElementById("stat-best").textContent = "0%";
        document.getElementById("history-list").innerHTML = "No exams taken yet. Start a preliminary mock test to track your progress!";
      }
    }

    function clearHistory() {
      if (confirm("Clear all saved exam history and stats?")) {
        localStorage.removeItem("tsp_history");
        localStorage.removeItem("tsp_written_count");
        updateDashboard();
      }
    }

    // MCQ ENGINE
    function startExam(trackName, forceSubject = null) {
      activeTrackName = trackName;
      const subjectFilter = forceSubject || document.getElementById("mcq-subject-filter").value;
      const count = parseInt(document.getElementById("mcq-count").value, 10);

      let pool = subjectFilter === "ALL"
        ? [...QUESTION_BANK]
        : QUESTION_BANK.filter(q => q.subject === subjectFilter);

      if (pool.length === 0) pool = [...QUESTION_BANK];
      pool.sort(() => Math.random() - 0.5);
      currentQuestions = pool.slice(0, Math.min(count, pool.length));
      userAnswers = new Array(currentQuestions.length).fill(null);
      markedReview = new Set();
      currentIdx = 0;

      document.getElementById("exam-title").textContent = trackName;
      document.getElementById("mcq-setup").classList.add("hidden");
      document.getElementById("mcq-results").classList.add("hidden");
      document.getElementById("mcq-active").classList.remove("hidden");

      timeLeft = currentQuestions.length * 60; // 1 minute per question
      startTimer();
      renderQuestion();
    }

    function startTimer() {
      clearInterval(timerInterval);
      const timerEl = document.getElementById("exam-timer");
      timerInterval = setInterval(() => {
        timeLeft--;
        const m = String(Math.floor(timeLeft / 60)).padStart(2, "0");
        const s = String(timeLeft % 60).padStart(2, "0");
        timerEl.textContent = `${m}:${s}`;
        if (timeLeft <= 60) timerEl.classList.add("pulse-red");
        else timerEl.classList.remove("pulse-red");
        if (timeLeft <= 0) {
          clearInterval(timerInterval);
          submitExam();
        }
      }, 1000);
    }

    function renderQuestion() {
      const q = currentQuestions[currentIdx];
      document.getElementById("exam-progress-text").textContent = `Question ${currentIdx + 1} of ${currentQuestions.length}`;
      document.getElementById("q-subject-badge").textContent = q.subject;
      document.getElementById("q-text").textContent = `${currentIdx + 1}. ${q.q}`;

      const svgBox = document.getElementById("q-svg");
      if (q.svg) {
        svgBox.innerHTML = q.svg;
        svgBox.classList.remove("hidden");
      } else {
        svgBox.classList.add("hidden");
      }

      const optContainer = document.getElementById("q-options");
      optContainer.innerHTML = q.options.map((opt, i) => {
        const selected = userAnswers[currentIdx] === i;
        return `
          <button onclick="selectOption(${i})" class="w-full text-left p-3.5 rounded-xl border transition bangla text-sm font-medium ${
            selected
              ? "bg-emerald-600/20 border-emerald-500 text-white"
              : "bg-slate-900/70 border-slate-800 text-slate-300 hover:border-slate-600"
          }">
            <span class="inline-block w-6 font-bold text-emerald-400">${String.fromCharCode(65 + i)}.</span> ${opt}
          </button>
        `;
      }).join("");

      renderPalette();
    }

    function selectOption(i) {
      userAnswers[currentIdx] = i;
      renderQuestion();
    }

    function toggleReview() {
      if (markedReview.has(currentIdx)) markedReview.delete(currentIdx);
      else markedReview.add(currentIdx);
      renderPalette();
    }

    function renderPalette() {
      const pal = document.getElementById("q-palette");
      pal.innerHTML = currentQuestions.map((_, i) => {
        let cls = "bg-slate-800 border-slate-700 text-slate-300";
        if (markedReview.has(i)) cls = "bg-amber-500 border-amber-400 text-slate-950 font-bold";
        else if (userAnswers[i] !== null) cls = "bg-emerald-600 border-emerald-500 text-white font-bold";
        if (i === currentIdx) cls += " ring-2 ring-white";
        return `<button onclick="jumpTo(${i})" class="h-9 rounded-lg border text-xs ${cls}">${i + 1}</button>`;
      }).join("");
    }

    function jumpTo(i) { currentIdx = i; renderQuestion(); }
    function prevQuestion() { if (currentIdx > 0) { currentIdx--; renderQuestion(); } }
    function nextQuestion() { if (currentIdx < currentQuestions.length - 1) { currentIdx++; renderQuestion(); } }

    function submitExam() {
      clearInterval(timerInterval);
      let score = 0;
      currentQuestions.forEach((q, i) => { if (userAnswers[i] === q.answer) score++; });
      const percent = Math.round((score / currentQuestions.length) * 100);

      // Save to localStorage
      const history = JSON.parse(localStorage.getItem("tsp_history") || "[]");
      history.unshift({
        track: activeTrackName,
        score,
        total: currentQuestions.length,
        percent,
        date: new Date().toLocaleString()
      });
      localStorage.setItem("tsp_history", JSON.stringify(history));

      document.getElementById("mcq-active").classList.add("hidden");
      document.getElementById("mcq-results").classList.remove("hidden");
      document.getElementById("res-title").textContent = activeTrackName;
      document.getElementById("res-score").textContent = `${score}/${currentQuestions.length}`;
      document.getElementById("res-percent").textContent = `${percent}%`;

      document.getElementById("res-review-list").innerHTML = currentQuestions.map((q, i) => {
        const isCorrect = userAnswers[i] === q.answer;
        const yourAns = userAnswers[i] !== null ? q.options[userAnswers[i]] : "Unanswered";
        return `
          <div class="glass rounded-xl p-4 border-l-4 ${isCorrect ? 'border-l-emerald-500' : 'border-l-red-500'} bangla">
            <p class="font-bold text-white text-sm">${i + 1}. ${q.q}</p>
            <p class="text-xs mt-1.5 ${isCorrect ? 'text-emerald-400' : 'text-red-400'}">Your Answer: ${yourAns}</p>
            <p class="text-xs text-emerald-300">Correct Answer: ${q.options[q.answer]}</p>
            <p class="text-xs text-slate-400 mt-1">Explanation: ${q.explanation}</p>
          </div>
        `;
      }).join("");
    }

    function resetMcqView() {
      document.getElementById("mcq-results").classList.add("hidden");
      document.getElementById("mcq-active").classList.add("hidden");
      document.getElementById("mcq-setup").classList.remove("hidden");
    }

    // BMA WRITTEN BANK
    function renderWrittenBank() {
      const filter = document.getElementById("written-filter").value;
      const items = filter === "ALL" ? WRITTEN_BANK : WRITTEN_BANK.filter(w => w.subject === filter);
      document.getElementById("written-bank-list").innerHTML = items.map((w, idx) => `
        <div class="rounded-xl bg-slate-900/80 border border-slate-800 p-4 space-y-2 bangla">
          <div class="flex items-center justify-between">
            <span class="text-[11px] font-bold uppercase px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-400">${w.subject} • ${w.marks} Marks</span>
            <button onclick="loadIntoChecker('${w.question.replace(/'/g, "\\'")}')" class="text-xs text-sky-400 hover:underline font-semibold">
              Load into AI Checker →
            </button>
          </div>
          <p class="text-sm font-bold text-white">${w.question}</p>
          <details class="text-xs text-slate-300 pt-1">
            <summary class="cursor-pointer text-amber-400 font-semibold">View Model Answer & Marking Scheme</summary>
            <div class="mt-2 p-3 rounded-lg bg-slate-950 border border-slate-800 whitespace-pre-line leading-relaxed">
              <strong class="text-emerald-400">Model Answer:</strong>\n${w.modelAnswer}\n\n<strong class="text-sky-400">Marking Scheme:</strong> ${w.markingScheme}
            </div>
          </details>
        </div>
      `).join("");
    }

    function loadIntoChecker(qText) {
      document.getElementById("ai-question-input").value = qText;
      document.getElementById("ai-text-input").focus();
    }

    // IMAGE PREVIEW FOR AI CHECKER
    function previewSheet(event) {
      const file = event.target.files[0];
      if (!file) return;
      uploadedImageMime = file.type;
      const reader = new FileReader();
      reader.onload = e => {
        const img = document.getElementById("ai-image-preview");
        img.src = e.target.result;
        img.classList.remove("hidden");
        uploadedImageBase64 = e.target.result.split(",")[1];
      };
      reader.readAsDataURL(file);
    }

    // SETTINGS MODAL
    function openSettingsModal() { document.getElementById("settings-modal").classList.remove("hidden"); }
    function closeSettingsModal() { document.getElementById("settings-modal").classList.add("hidden"); }
    function loadSettingsUI() {
      const provider = localStorage.getItem("tsp_ai_provider") || "gemini";
      const key = localStorage.getItem("tsp_ai_key") || "";
      document.getElementById("set-provider").value = provider;
      document.getElementById("set-apikey").value = key;
      document.getElementById("active-provider-label").textContent = provider.toUpperCase();
    }
    function saveSettings() {
      const provider = document.getElementById("set-provider").value;
      const key = document.getElementById("set-apikey").value.trim();
      localStorage.setItem("tsp_ai_provider", provider);
      localStorage.setItem("tsp_ai_key", key);
      loadSettingsUI();
      closeSettingsModal();
    }

    // STRICT AI ANSWER SHEET EVALUATOR
    async function evaluateAnswerSheet() {
      const question = document.getElementById("ai-question-input").value.trim() || "General BMA Written Answer";
      const textAns = document.getElementById("ai-text-input").value.trim();
      const strictBangla = document.getElementById("ai-strict-bangla").checked;
      const provider = localStorage.getItem("tsp_ai_provider") || "gemini";
      const apiKey = localStorage.getItem("tsp_ai_key") || "";
      const reportBox = document.getElementById("ai-report-box");
      const btn = document.getElementById("btn-run-ai");

      if (!textAns && !uploadedImageBase64) {
        alert("Please upload a handwritten answer sheet image OR type your answer first.");
        return;
      }

      if (!apiKey) {
        openSettingsModal();
        alert("Please enter your free Gemini (or OpenAI/Claude/DeepSeek) API key in Settings to run live AI checking.");
        return;
      }

      btn.disabled = true;
      btn.textContent = "Analyzing Sheet Strictly...";
      reportBox.classList.remove("hidden");
      reportBox.innerHTML = `<p class="text-sky-400 animate-pulse">Examiner AI (${provider.toUpperCase()}) is inspecting Bangla Banan, grammar, and factual accuracy...</p>`;

      const systemPrompt = `You are a strict Bangladesh Military Academy (BMA) Written Exam Examiner.
Evaluate the student's answer for the question: "${question}".
${strictBangla ? "ULTRA-STRICT MODE: Scrutinize every single Bangla spelling (বাংলা একাডেমি প্রমিত বানান), ণ-ত্ব/ষ-ত্ব বিধান, হ্রস্ব-ই/দীর্ঘ-ঈ, punctuation, and English/Bangla grammar. Deduct marks for every spelling error." : ""}
Provide a clear, structured report with:
1. Overall Marks (out of 10)
2. Bangla Banan & Spelling Errors (List: Wrong -> Correct)
3. Grammar & Factual Mistakes
4. Strengths & Areas for Improvement
5. Model Corrected Rewrite`;

      try {
        let outputText = "";

        if (provider === "gemini") {
          const parts = [{ text: systemPrompt + "\n\nStudent Answer Text:\n" + (textAns || "[See attached handwritten image]") }];
          if (uploadedImageBase64) {
            parts.push({ inline_data: { mime_type: uploadedImageMime, data: uploadedImageBase64 } });
          }
          const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent?key=${apiKey}`, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ contents: [{ parts }] })
          });
          const data = await res.json();
          if (data.error) throw new Error(data.error.message);
          outputText = data.candidates?.[0]?.content?.parts?.[0]?.text || "No response returned.";
        } else if (provider === "openai" || provider === "deepseek") {
          const url = provider === "openai"
            ? "https://api.openai.com/v1/chat/completions"
            : "https://api.deepseek.com/v1/chat/completions";
          const model = provider === "openai" ? "gpt-4o-mini" : "deepseek-chat";
          const userContent = (provider === "openai" && uploadedImageBase64)
            ? [
                { type: "text", text: textAns || "Evaluate this handwritten answer sheet." },
                { type: "image_url", image_url: { url: `data:${uploadedImageMime};base64,${uploadedImageBase64}` } }
              ]
            : (textAns || "No text provided.");
          const res = await fetch(url, {
            method: "POST",
            headers: { "Content-Type": "application/json", "Authorization": `Bearer ${apiKey}` },
            body: JSON.stringify({
              model,
              messages: [
                { role: "system", content: systemPrompt },
                { role: "user", content: userContent }
              ]
            })
          });
          const data = await res.json();
          if (data.error) throw new Error(data.error.message);
          outputText = data.choices?.[0]?.message?.content || "No response returned.";
        } else if (provider === "claude") {
          const res = await fetch("https://api.anthropic.com/v1/messages", {
            method: "POST",
            headers: {
              "Content-Type": "application/json",
              "x-api-key": apiKey,
              "anthropic-version": "2023-06-01",
              "anthropic-dangerous-direct-browser-access": "true"
            },
            body: JSON.stringify({
              model: "claude-3-5-sonnet-latest",
              max_tokens: 1024,
              system: systemPrompt,
              messages: [{ role: "user", content: textAns || "Evaluate this answer." }]
            })
          });
          const data = await res.json();
          if (data.error) throw new Error(data.error.message);
          outputText = data.content?.[0]?.text || "No response returned.";
        }

        // Increment written check counter
        const count = parseInt(localStorage.getItem("tsp_written_count") || "0", 10) + 1;
        localStorage.setItem("tsp_written_count", String(count));

        reportBox.innerHTML = `
          <div class="flex items-center justify-between border-b border-slate-700 pb-2">
            <span class="font-bold text-emerald-400">Examiner Report (${provider.toUpperCase()})</span>
            <span class="text-xs text-slate-400">${new Date().toLocaleTimeString()}</span>
          </div>
          <div class="whitespace-pre-wrap text-slate-200 leading-relaxed">${outputText.replace(/</g, "&lt;")}</div>
        `;
      } catch (err) {
        reportBox.innerHTML = `<p class="text-red-400 font-semibold">Error: ${err.message}</p><p class="text-xs text-slate-400 mt-1">Check your API key or switch provider in ⚙️ Settings.</p>`;
      } finally {
        btn.disabled = false;
        btn.textContent = "Evaluate Answer Sheet Now";
      }
    }
  </script>
</body>
</html>
