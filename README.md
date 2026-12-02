```html
<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quiz Competition Preparation Portal - Swami Vivekananda ITI, Chakulia</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Noto Sans Devanagari & Inter for crisp Hindi & English rendering -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=Noto+Sans+Devanagari:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Noto Sans Devanagari"', 'Inter', 'sans-serif'],
                    },
                    colors: {
                        navy: {
                            850: '#102242',
                            900: '#0A162D',
                            950: '#060E1F',
                        },
                        gold: {
                            400: '#FACC15',
                            500: '#EAB308',
                            600: '#CA8A04',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom Scrollbar for smooth mobile & desktop experience */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
        /* Hide scrollbar on horizontal topic filter pills */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-slate-100 text-slate-800 antialiased selection:bg-amber-200 selection:text-navy-900 min-h-screen flex flex-col">

    <!-- ==================== HEADER & BRANDING SECTION ==================== -->
    <header class="bg-gradient-to-br from-navy-950 via-navy-900 to-navy-850 text-white shadow-xl border-b-4 border-amber-400">
        <div class="max-w-5xl mx-auto px-4 py-6 sm:py-8">
            <!-- Top Brand Badges Row -->
            <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
                <span class="inline-flex items-center gap-2 bg-amber-400/15 border border-amber-400/40 text-amber-300 text-xs sm:text-sm font-bold px-3.5 py-1.5 rounded-full tracking-wide">
                    <svg class="w-4 h-4 text-amber-400" fill="currentColor" viewBox="0 0 20 20">
                        <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/>
                    </svg>
                    Prepared by: Sumit Hembram (JAC Expert)
                </span>
                <span class="inline-flex items-center gap-1.5 bg-blue-500/20 border border-blue-400/30 text-blue-200 text-xs font-semibold px-3 py-1 rounded-full">
                    📚 40 महत्वपूर्ण प्रश्न (8 विषय)
                </span>
            </div>

            <!-- College Name & Portal Title -->
            <div class="text-center sm:text-left">
                <div class="inline-block bg-white/10 backdrop-blur-sm px-3 py-1 rounded-lg text-amber-300 font-bold text-sm sm:text-base mb-2 border border-white/10">
                    🏛️ Swami Vivekananda ITI (PPP Mode), Chakulia
                </div>
                <h1 class="text-2xl sm:text-4xl font-extrabold tracking-tight text-white leading-tight">
                    Quiz Competition Preparation Portal
                </h1>
                <p class="text-slate-300 text-sm sm:text-base mt-1.5 max-w-2xl">
                    कॉलेज क्विज़ प्रतियोगिता की संपूर्ण तैयारी — झारखंड, भारत, संविधान, ITI तकनीकी ज्ञान, कंप्यूटर एवं 2026 करंट अफेयर्स।
                </p>
            </div>

            <!-- Mode Switcher & Live Score Dashboard -->
            <div class="mt-6 pt-5 border-t border-white/15 flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-4">
                <!-- Mode Toggle Buttons -->
                <div class="grid grid-cols-2 bg-navy-950/80 p-1.5 rounded-2xl border border-white/15 shadow-inner">
                    <button id="btnStudyMode" onclick="setMode('study')" class="flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl text-sm sm:text-base font-bold transition-all duration-200 bg-amber-400 text-navy-950 shadow-md">
                        <span>📖</span> पढ़ाई मोड (Study)
                    </button>
                    <button id="btnQuizMode" onclick="setMode('quiz')" class="flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl text-sm sm:text-base font-bold transition-all duration-200 text-slate-300 hover:text-white">
                        <span>🎯</span> टेस्ट मोड (Live Quiz)
                    </button>
                </div>

                <!-- Live Quiz Score Pill (Visible in Quiz Mode) -->
                <div id="liveScorePanel" class="hidden flex items-center justify-between sm:justify-end gap-3 bg-white/10 border border-white/15 px-4 py-2 rounded-2xl">
                    <div class="text-left sm:text-right">
                        <div class="text-[11px] uppercase tracking-wider text-amber-300 font-bold">आपका लाइव स्कोर</div>
                        <div class="text-lg sm:text-xl font-extrabold text-white">
                            <span id="scoreCount" class="text-emerald-400">0</span> / <span id="totalAttemptedCount">0</span>
                            <span class="text-xs font-normal text-slate-300">(कुल 40)</span>
                        </div>
                    </div>
                    <button onclick="resetQuiz()" class="bg-rose-500 hover:bg-rose-600 active:scale-95 text-white text-xs sm:text-sm font-bold px-3.5 py-2 rounded-xl shadow transition">
                        🔄 रीसेट करें
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- ==================== FILTER & SEARCH STICKY BAR ==================== -->
    <div class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm">
        <div class="max-w-5xl mx-auto px-4 py-3 space-y-3">
            <!-- Search Bar & Quick Info -->
            <div class="flex flex-col sm:flex-row gap-2.5 items-stretch sm:items-center justify-between">
                <div class="relative flex-1">
                    <span class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none text-slate-400">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
                        </svg>
                    </span>
                    <input type="text" id="searchInput" oninput="handleSearch()" placeholder="कोई भी प्रश्न या शब्द खोजें (जैसे: झारखंड, अनुच्छेद, ट्रांसफार्मर, CPU, 2026)..." 
                        class="w-full pl-10 pr-10 py-2.5 bg-slate-100 border border-slate-200 rounded-xl text-sm text-slate-800 placeholder-slate-400 focus:outline-none focus:ring-2 focus:ring-navy-900 focus:bg-white transition">
                    <button id="clearSearchBtn" onclick="clearSearch()" class="hidden absolute inset-y-0 right-0 pr-3 flex items-center text-slate-400 hover:text-slate-600">
                        ✕
                    </button>
                </div>
                <div class="flex items-center justify-between sm:justify-end gap-2 text-xs font-semibold text-slate-600 bg-slate-100 px-3 py-2 rounded-xl border border-slate-200">
                    <span>दिखाए जा रहे प्रश्न:</span>
                    <span id="visibleCountBadge" class="bg-navy-900 text-amber-300 px-2.5 py-0.5 rounded-full font-bold">40</span>
                </div>
            </div>

            <!-- Horizontal Scrollable Topic Filter Pills -->
            <div id="topicFilterContainer" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1">
                <!-- Topic buttons injected dynamically by JavaScript -->
            </div>
        </div>
    </div>

    <!-- ==================== MAIN CONTENT AREA ==================== -->
    <main class="flex-1 max-w-5xl w-full mx-auto px-4 py-6">
        
        <!-- Quiz Mode Banner Notice -->
        <div id="quizInstructionBanner" class="hidden mb-6 bg-gradient-to-r from-amber-50 to-orange-50 border border-amber-300 rounded-2xl p-4 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3 shadow-sm">
            <div class="flex items-start gap-3">
                <span class="text-2xl">🎯</span>
                <div>
                    <h2 class="font-bold text-navy-900 text-sm sm:text-base">लाइव प्रैक्टिस टेस्ट मोड चालू है!</h2>
                    <p class="text-xs sm:text-sm text-slate-600">सही विकल्प पर क्लिक करें। हर उत्तर के बाद तुरंत सही/गलत परिणाम और व्याख्या दिखाई देगी।</p>
                </div>
            </div>
            <button onclick="showFinalScoreModal()" class="w-full sm:w-auto bg-navy-900 hover:bg-navy-850 text-amber-300 font-bold text-xs sm:text-sm px-4 py-2.5 rounded-xl shadow transition">
                📊 फाइनल रिजल्ट देखें
            </button>
        </div>

        <!-- Questions Container -->
        <div id="questionsContainer" class="space-y-5">
            <!-- Question cards rendered here via JS -->
        </div>

        <!-- Empty State when Search has no matches -->
        <div id="emptyState" class="hidden text-center py-16 bg-white rounded-3xl border border-slate-200 shadow-sm">
            <div class="text-5xl mb-3">🔍</div>
            <h3 class="text-lg font-bold text-navy-900">कोई प्रश्न नहीं मिला</h3>
            <p class="text-sm text-slate-500 mt-1">कृपया दूसरा शब्द खोजें या "सभी (40)" विषय चुनें।</p>
            <button onclick="resetFilters()" class="mt-4 bg-navy-900 text-white text-sm font-bold px-5 py-2.5 rounded-xl hover:bg-navy-850 transition">
                सभी 40 प्रश्न दिखाएं
            </button>
        </div>
    </main>

    <!-- ==================== FINAL SCORECARD MODAL (CUSTOM MESSAGE BOX) ==================== -->
    <div id="scoreModal" class="hidden fixed inset-0 z-50 bg-navy-950/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full overflow-hidden shadow-2xl border border-slate-200 transform transition-all">
            <div class="bg-gradient-to-r from-navy-950 to-navy-850 p-6 text-center text-white border-b-4 border-amber-400">
                <div class="w-16 h-16 bg-amber-400/20 border-2 border-amber-400 rounded-full flex items-center justify-center mx-auto mb-3 text-3xl">
                    🏆
                </div>
                <h3 class="text-xl font-extrabold">क्विज़ प्रैक्टिस स्कोरकार्ड</h3>
                <p class="text-xs text-amber-300 font-semibold mt-1">Swami Vivekananda ITI (PPP Mode), Chakulia</p>
            </div>
            <div class="p-6 text-center space-y-4">
                <div class="grid grid-cols-3 gap-2 bg-slate-50 p-3.5 rounded-2xl border border-slate-200">
                    <div>
                        <div class="text-xs text-slate-500 font-semibold">हल किए गए</div>
                        <div id="modalAttempted" class="text-xl font-extrabold text-navy-900">0</div>
                    </div>
                    <div class="border-x border-slate-200">
                        <div class="text-xs text-emerald-600 font-semibold">सही उत्तर</div>
                        <div id="modalCorrect" class="text-xl font-extrabold text-emerald-600">0</div>
                    </div>
                    <div>
                        <div class="text-xs text-rose-600 font-semibold">गलत उत्तर</div>
                        <div id="modalWrong" class="text-xl font-extrabold text-rose-600">0</div>
                    </div>
                </div>

                <div>
                    <div class="text-sm text-slate-600">कुल स्कोर (40 में से)</div>
                    <div id="modalTotalScore" class="text-4xl font-black text-navy-900 mt-1">0 / 40</div>
                    <p id="modalFeedbackMsg" class="text-sm font-semibold text-amber-700 bg-amber-50 border border-amber-200 rounded-xl py-2 px-3 mt-3">
                        तैयारी जारी रखें!
                    </p>
                </div>

                <div class="flex gap-3 pt-2">
                    <button onclick="closeScoreModal()" class="flex-1 bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold py-3 rounded-xl text-sm transition">
                        बंद करें
                    </button>
                    <button onclick="resetQuiz(); closeScoreModal();" class="flex-1 bg-navy-900 hover:bg-navy-850 text-amber-300 font-bold py-3 rounded-xl text-sm shadow transition">
                        🔄 फिर से टेस्ट दें
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== FOOTER SECTION ==================== -->
    <footer class="bg-navy-950 text-slate-300 border-t-4 border-amber-400 mt-12">
        <div class="max-w-5xl mx-auto px-4 py-6 text-center space-y-2">
            <p class="text-sm sm:text-base font-bold text-white">
                Swami Vivekananda ITI (PPP Mode), Chakulia | Developed by <span class="text-amber-400">Sumit Hembram</span>
            </p>
            <p class="text-xs text-slate-400">
                JAC Expert • Quiz Competition Preparation & Self-Assessment Portal • सभी छात्रों को प्रतियोगिता के लिए हार्दिक शुभकामनाएँ!
            </p>
        </div>
    </footer>

    <!-- ==================== JAVASCRIPT LOGIC & 40 QUESTIONS DATASET ==================== -->
    <script>
        /**
         * Complete 40-Question Dataset organized across 8 Topics (5 Questions each)
         * Language: Hindi (Devanagari)
         */
        const quizData = [
            // ================= 1. झारखण्ड का भूगोल (Jharkhand Geography: Q1 - Q5) =================
            {
                id: 1,
                topic: "झारखंड का भूगोल",
                topicKey: "jh_geo",
                question: "झारखंड की सबसे ऊँची पर्वत चोटी कौन-सी है, जिसे 'सम्मेद शिखर' के नाम से भी जाना जाता है?",
                options: ["नेतरहाट", "पारसनाथ पहाड़ी", "त्रिकुट पर्वत", "टैगोर हिल"],
                answerIndex: 1,
                explanation: "पारसनाथ पहाड़ी (गिरिडीह जिला) झारखंड की सबसे ऊँची चोटी है, जिसकी ऊँचाई लगभग 1,365 मीटर (4,478 फीट) है।"
            },
            {
                id: 2,
                topic: "झारखंड का भूगोल",
                topicKey: "jh_geo",
                question: "झारखंड का सबसे ऊँचा जलप्रपात (Waterfall) कौन-सा है?",
                options: ["हुंडरू जलप्रपात", "दशम जलप्रपात", "बूढ़ा घाघ (लोध) जलप्रपात", "जोन्हा जलप्रपात"],
                answerIndex: 2,
                explanation: "लातेहार जिले में स्थित बूढ़ा घाघ (लोध जलप्रपात) झारखंड का सबसे ऊँचा जलप्रपात है, जिसकी ऊँचाई लगभग 143 मीटर (469 फीट) है।"
            },
            {
                id: 3,
                topic: "झारखंड का भूगोल",
                topicKey: "jh_geo",
                question: "किस नदी को 'झारखंड का शोक' (Sorrow of Jharkhand) के नाम से जाना जाता है?",
                options: ["सोन नदी", "दामोदर नदी", "स्वर्णरेखा नदी", "कोयल नदी"],
                answerIndex: 1,
                explanation: "दामोदर नदी (जो छोटानागपुर पठार के टोरी क्षेत्र से निकलती है) में पहले भयंकर बाढ़ आने के कारण इसे 'झारखंड/बंगाल का शोक' कहा जाता था।"
            },
            {
                id: 4,
                topic: "झारखंड का भूगोल",
                topicKey: "jh_geo",
                question: "झारखंड का एकमात्र राष्ट्रीय उद्यान (National Park) 'बेतला राष्ट्रीय उद्यान' किस जिले में स्थित है?",
                options: ["पलामू", "लातेहार", "हजारीबाग", "पूर्वी सिंहभूम"],
                answerIndex: 1,
                explanation: "बेतला राष्ट्रीय उद्यान झारखंड के लातेहार जिले में स्थित है और यह भारत के शुरुआती बाघ अभयारण्यों (Project Tiger) में से एक है।"
            },
            {
                id: 5,
                topic: "झारखंड का भूगोल",
                topicKey: "jh_geo",
                question: "चाकुलिया और घाटशिला अनुमंडल झारखंड के किस जिले के अंतर्गत आते हैं?",
                options: ["पश्चिमी सिंहभूम", "सरायकेला-खरसावां", "पूर्वी सिंहभूम", "बोकारो"],
                answerIndex: 2,
                explanation: "चाकुलिया और घाटशिला झारखंड के पूर्वी सिंहभूम (जमशेदपुर) जिले में स्थित हैं, जो अपने वन क्षेत्र और औद्योगिक महत्व के लिए प्रसिद्ध हैं।"
            },

            // ================= 2. झारखण्ड की राजनीति (Jharkhand Politics: Q6 - Q10) =================
            {
                id: 6,
                topic: "झारखंड की राजनीति",
                topicKey: "jh_pol",
                question: "झारखंड राज्य का गठन बिहार से अलग होकर किस तिथि को हुआ था?",
                options: ["1 नवंबर 2000", "9 नवंबर 2000", "15 नवंबर 2000", "2 अक्टूबर 2000"],
                answerIndex: 2,
                explanation: "भगवान बिरसा मुंडा की जयंती के अवसर पर 15 नवंबर 2000 को झारखंड भारत का 28वाँ राज्य बना।"
            },
            {
                id: 7,
                topic: "झारखंड की राजनीति",
                topicKey: "jh_pol",
                question: "झारखंड विधानसभा में कुल निर्वाचित सदस्यों की संख्या कितनी है?",
                options: ["80", "81", "82", "90"],
                answerIndex: 1,
                explanation: "झारखंड विधानसभा एकसदनीय है जिसमें कुल 81 निर्वाचित विधानसभा सीटें हैं (जिनमें 28 सीटें अनुसूचित जनजाति - ST के लिए आरक्षित हैं)।"
            },
            {
                id: 8,
                topic: "झारखंड की राजनीति",
                topicKey: "jh_pol",
                question: "झारखंड राज्य से लोकसभा और राज्यसभा के लिए क्रमशः कितनी सीटें निर्धारित हैं?",
                options: ["14 लोकसभा और 6 राज्यसभा", "12 लोकसभा और 8 राज्यसभा", "16 लोकसभा और 6 राज्यसभा", "14 लोकसभा और 8 राज्यसभा"],
                answerIndex: 0,
                explanation: "झारखंड से संसद के निचले सदन (लोकसभा) में 14 सांसद तथा ऊपरी सदन (राज्यसभा) में 6 सांसद चुने जाते हैं।"
            },
            {
                id: 9,
                topic: "झारखंड की राजनीति",
                topicKey: "jh_pol",
                question: "झारखंड के प्रथम मुख्यमंत्री कौन थे?",
                options: ["शिबू सोरेन", "अर्जुन मुंडा", "बाबूलाल मरांडी", "रघुवर दास"],
                answerIndex: 2,
                explanation: "बाबूलाल मरांडी 15 नवंबर 2000 को झारखंड राज्य के प्रथम मुख्यमंत्री बने थे।"
            },
            {
                id: 10,
                topic: "झारखंड की राजनीति",
                topicKey: "jh_pol",
                question: "झारखंड के प्रथम राज्यपाल (Governor) कौन थे?",
                options: ["सैयद सिब्ते रज़ी", "प्रभात कुमार", "द्रौपदी मुर्मू", "रमेश बैस"],
                answerIndex: 1,
                explanation: "प्रभात कुमार झारखंड राज्य के गठन के समय प्रथम राज्यपाल नियुक्त किए गए थे।"
            },

            // ================= 3. भारत का भूगोल (India Geography: Q11 - Q15) =================
            {
                id: 11,
                topic: "भारत का भूगोल",
                topicKey: "in_geo",
                question: "भारत की मुख्य भूमि का सबसे दक्षिणी बिंदु कौन-सा है?",
                options: ["इंदिरा पॉइंट", "कन्याकुमारी (केप कोमोरिन)", "रामेश्वरम", "कवरत्ती"],
                answerIndex: 1,
                explanation: "मुख्य भूमि का सबसे दक्षिणी छोर कन्याकुमारी (तमिलनाडु) है, जबकि संपूर्ण भारत का दक्षिणतम बिंदु अंडमान-निकोबार में 'इंदिरा पॉइंट' है।"
            },
            {
                id: 12,
                topic: "भारत का भूगोल",
                topicKey: "in_geo",
                question: "कर्क रेखा (Tropic of Cancer) भारत के कितने राज्यों से होकर गुजरती है?",
                options: ["6 राज्यों से", "7 राज्यों से", "8 राज्यों से", "9 राज्यों से"],
                answerIndex: 2,
                explanation: "कर्क रेखा भारत के 8 राज्यों (गुजरात, राजस्थान, मध्य प्रदेश, छत्तीसगढ़, झारखंड, पश्चिम बंगाल, त्रिपुरा और मिजोरम) से होकर गुजरती है।"
            },
            {
                id: 13,
                topic: "भारत का भूगोल",
                topicKey: "in_geo",
                question: "भारत की सबसे लंबी प्रायद्वीपीय (दक्षिण भारत की) नदी कौन-सी है?",
                options: ["कृष्णा नदी", "कावेरी नदी", "गोदावरी नदी", "महानदी"],
                answerIndex: 2,
                explanation: "गोदावरी नदी (लंबाई लगभग 1,465 किमी) प्रायद्वीपीय भारत की सबसे लंबी नदी है, जिसे 'दक्षिण गंगा' भी कहा जाता है।"
            },
            {
                id: 14,
                topic: "भारत का भूगोल",
                topicKey: "in_geo",
                question: "क्षेत्रफल की दृष्टि से भारत का सबसे बड़ा राज्य कौन-सा है?",
                options: ["मध्य प्रदेश", "उत्तर प्रदेश", "राजस्थान", "महाराष्ट्र"],
                answerIndex: 2,
                explanation: "क्षेत्रफल के अनुसार राजस्थान (3,42,239 वर्ग किमी) भारत का सबसे बड़ा राज्य है, जबकि जनसंख्या के अनुसार उत्तर प्रदेश सबसे बड़ा है।"
            },
            {
                id: 15,
                topic: "भारत का भूगोल",
                topicKey: "in_geo",
                question: "भारत का सबसे ऊँचा बाँध (Highest Dam) 'टिहरी बाँध' किस नदी पर निर्मित है?",
                options: ["सतलुज नदी", "भागीरथी नदी", "महानदी", "नर्मदा नदी"],
                answerIndex: 1,
                explanation: "उत्तराखंड में भागीरथी नदी पर बना टिहरी बाँध (ऊँचाई लगभग 260.5 मीटर) भारत का सबसे ऊँचा बाँध है।"
            },

            // ================= 4. भारत की राजनीति (India Politics: Q16 - Q20) =================
            {
                id: 16,
                topic: "भारत की राजनीति",
                topicKey: "in_pol",
                question: "भारत के राष्ट्रपति का निर्वाचन किस पद्धति द्वारा किया जाता है?",
                options: ["प्रत्यक्ष मतदान द्वारा", "एकल संक्रमणीय मत द्वारा आनुपातिक प्रतिनिधित्व प्रणाली", "लोकसभा अध्यक्ष द्वारा", "सर्वोच्च न्यायालय द्वारा"],
                answerIndex: 1,
                explanation: "राष्ट्रपति का चुनाव संसद के दोनों सदनों और राज्यों की विधानसभाओं के निर्वाचित सदस्यों के निर्वाचक मंडल द्वारा अप्रत्यक्ष रूप से होता है।"
            },
            {
                id: 17,
                topic: "भारत की राजनीति",
                topicKey: "in_pol",
                question: "भारतीय संसद के किस सदन को 'स्थायी सदन' (Permanent House) कहा जाता है क्योंकि इसे भंग नहीं किया जा सकता?",
                options: ["लोकसभा", "राज्यसभा", "विधानसभा", "ग्राम सभा"],
                answerIndex: 1,
                explanation: "राज्यसभा एक स्थायी सदन है; इसके एक-तिहाई सदस्य प्रत्येक दो वर्ष में सेवानिवृत्त होते हैं।"
            },
            {
                id: 18,
                topic: "भारत की राजनीति",
                topicKey: "in_pol",
                question: "भारत में लोकसभा सदस्य (सांसद) बनने के लिए न्यूनतम आयु सीमा कितनी निर्धारित है?",
                options: ["18 वर्ष", "21 वर्ष", "25 वर्ष", "30 वर्ष"],
                answerIndex: 2,
                explanation: "लोकसभा और विधानसभा चुनाव लड़ने के लिए न्यूनतम आयु 25 वर्ष, राज्यसभा के लिए 30 वर्ष और राष्ट्रपति/राज्यपाल के लिए 35 वर्ष है।"
            },
            {
                id: 19,
                topic: "भारत की राजनीति",
                topicKey: "in_pol",
                question: "भारत में राष्ट्रीय मतदाता दिवस (National Voters' Day) प्रतिवर्ष कब मनाया जाता है?",
                options: ["15 जनवरी", "25 जनवरी", "26 जनवरी", "15 अगस्त"],
                answerIndex: 1,
                explanation: "25 जनवरी 1950 को भारत निर्वाचन आयोग की स्थापना हुई थी, इसलिए हर साल 25 जनवरी को राष्ट्रीय मतदाता दिवस मनाया जाता है।"
            },
            {
                id: 20,
                topic: "भारत की राजनीति",
                topicKey: "in_pol",
                question: "नीति आयोग (NITI Aayog) का पदेन अध्यक्ष (Ex-officio Chairperson) कौन होता है?",
                options: ["भारत के राष्ट्रपति", "भारत के प्रधानमंत्री", "वित्त मंत्री", "RBI गवर्नर"],
                answerIndex: 1,
                explanation: "1 जनवरी 2015 को योजना आयोग के स्थान पर गठित नीति आयोग के पदेन अध्यक्ष भारत के प्रधानमंत्री होते हैं।"
            },

            // ================= 5. भारतीय संविधान (Indian Constitution: Q21 - Q25) =================
            {
                id: 21,
                topic: "भारतीय संविधान",
                topicKey: "const",
                question: "भारतीय संविधान की प्रारूप समिति (Drafting Committee) के अध्यक्ष कौन थे?",
                options: ["डॉ. राजेंद्र प्रसाद", "डॉ. बी. आर. अंबेडकर", "पंडित जवाहरलाल नेहरू", "सरदार वल्लभभाई पटेल"],
                answerIndex: 1,
                explanation: "डॉ. भीमराव अंबेडकर संविधान की प्रारूप समिति के अध्यक्ष थे, इसलिए उन्हें 'भारतीय संविधान का जनक' कहा जाता है।"
            },
            {
                id: 22,
                topic: "भारतीय संविधान",
                topicKey: "const",
                question: "भारतीय संविधान को संविधान सभा द्वारा कब अंगीकृत (स्वीकार) किया गया था?",
                options: ["15 अगस्त 1947", "26 नवंबर 1949", "26 जनवरी 1950", "2 अक्टूबर 1950"],
                answerIndex: 1,
                explanation: "संविधान 26 नवंबर 1949 को बनकर तैयार हुआ और स्वीकार किया गया (संविधान दिवस), जबकि इसे 26 जनवरी 1950 को पूर्ण रूप से लागू किया गया।"
            },
            {
                id: 23,
                topic: "भारतीय संविधान",
                topicKey: "const",
                question: "भारतीय संविधान के किस भाग को 'संविधान का मैग्ना कार्टा' (मौलिक अधिकार) कहा जाता है?",
                options: ["भाग-II", "भाग-III", "भाग-IV", "भाग-V"],
                answerIndex: 1,
                explanation: "संविधान के भाग-III (अनुच्छेद 12 से 35) में नागरिकों के मौलिक अधिकारों का वर्णन है, जिसे भारत का मैग्ना कार्टा कहा जाता है।"
            },
            {
                id: 24,
                topic: "भारतीय संविधान",
                topicKey: "const",
                question: "डॉ. बी. आर. अंबेडकर ने किस अनुच्छेद को 'भारतीय संविधान का हृदय और आत्मा' कहा था?",
                options: ["अनुच्छेद 14", "अनुच्छेद 19", "अनुच्छेद 21", "अनुच्छेद 32"],
                answerIndex: 3,
                explanation: "अनुच्छेद 32 (संवैधानिक उपचारों का अधिकार) के तहत नागरिक मौलिक अधिकारों के उल्लंघन पर सीधे सुप्रीम कोर्ट जा सकते हैं।"
            },
            {
                id: 25,
                topic: "भारतीय संविधान",
                topicKey: "const",
                question: "भारतीय संविधान में 'मौलिक कर्तव्यों' (Fundamental Duties) को किस संशोधन द्वारा जोड़ा गया?",
                options: ["42वाँ संशोधन (1976)", "44वाँ संशोधन (1978)", "73वाँ संशोधन (1992)", "86वाँ संशोधन (2002)"],
                answerIndex: 0,
                explanation: "सरदार स्वर्ण सिंह समिति की सिफारिश पर 42वें संविधान संशोधन (1976) द्वारा भाग-4A (अनुच्छेद 51A) में मौलिक कर्तव्य जोड़े गए।"
            },

            // ================= 6. ITI से जुड़ी जानकारी (About ITI & Technical Basics: Q26 - Q30) =================
            {
                id: 26,
                topic: "ITI से जुड़ी जानकारी",
                topicKey: "iti",
                question: "ITI का पूर्ण रूप (Full Form) क्या है?",
                options: ["Indian Technical Institute", "Industrial Training Institute", "International Trade Institute", "Industrial Technology India"],
                answerIndex: 1,
                explanation: "ITI का पूरा नाम 'Industrial Training Institute' (औद्योगिक प्रशिक्षण संस्थान) है, जो कौशल विकास एवं उद्यमिता मंत्रालय (MSDE) के अधीन कार्य करता है।"
            },
            {
                id: 27,
                topic: "ITI से जुड़ी जानकारी",
                topicKey: "iti",
                question: "ITI परीक्षाओं और प्रमाणपत्रों का संचालन करने वाली राष्ट्रीय संस्था 'NCVT' का पूरा नाम क्या है?",
                options: ["National Council for Vocational Training", "National Centre for Visual Technology", "New Council of Village Training", "National Committee for Vocational Trade"],
                answerIndex: 0,
                explanation: "NCVT का पूरा नाम National Council for Vocational Training (राष्ट्रीय व्यावसायिक प्रशिक्षण परिषद) है।"
            },
            {
                id: 28,
                topic: "ITI से जुड़ी जानकारी",
                topicKey: "iti",
                question: "विद्युत धारा (Electric Current) का SI मात्रक क्या होता है?",
                options: ["वोल्ट (Volt)", "ओम (Ohm)", "एम्पियर (Ampere)", "वाट (Watt)"],
                answerIndex: 2,
                explanation: "विद्युत धारा का SI मात्रक एम्पियर (A) है, वोल्टेज का वोल्ट (V), प्रतिरोध का ओम (Ω) और शक्ति का मात्रक वाट (W) होता है।"
            },
            {
                id: 29,
                topic: "ITI से जुड़ी जानकारी",
                topicKey: "iti",
                question: "ओम के नियम (Ohm's Law) के अनुसार वोल्टेज (V), धारा (I) और प्रतिरोध (R) के बीच सही संबंध क्या है?",
                options: ["V = I / R", "V = I × R", "I = V × R", "R = V × I"],
                answerIndex: 1,
                explanation: "ओम के नियम के अनुसार, स्थिर तापमान पर किसी चालक के सिरों पर विभवांतर (V) उसमें प्रवाहित धारा (I) के समानुपाती होता है, अर्थात V = I × R."
            },
            {
                id: 30,
                topic: "ITI से जुड़ी जानकारी",
                topicKey: "iti",
                question: "कार्यशाला (Workshop) में किसी जॉब या तार का बाहरी और आंतरिक व्यास सटीकता से मापने के लिए किस उपकरण का उपयोग होता है?",
                options: ["हैकसॉ (Hacksaw)", "वर्नियर कैलिपर (Vernier Caliper)", "सेंटर पंच", "बॉल पीन हैमर"],
                answerIndex: 1,
                explanation: "वर्नियर कैलिपर एक सूक्ष्ममापी यंत्र है जिससे बाहरी व्यास, आंतरिक व्यास और गहराई को 0.02 मिमी की शुद्धता तक मापा जा सकता है।"
            },

            // ================= 7. कंप्यूटर की मूल बातें (Basics of Computer: Q31 - Q35) =================
            {
                id: 31,
                topic: "कंप्यूटर की मूल बातें",
                topicKey: "comp",
                question: "कंप्यूटर का मस्तिष्क (Brain of Computer) किसे कहा जाता है?",
                options: ["RAM", "Hard Disk", "CPU", "Monitor"],
                answerIndex: 2,
                explanation: "CPU (Central Processing Unit) कंप्यूटर का मस्तिष्क कहलाता है क्योंकि यह सभी गणनाओं और निर्देशों को प्रोसेस करता है।"
            },
            {
                id: 32,
                topic: "कंप्यूटर की मूल बातें",
                topicKey: "comp",
                question: "निम्नलिखित में से कौन-सी एक अस्थायी (Volatile) मेमोरी है, जिसका डेटा बिजली बंद होने पर मिट जाता है?",
                options: ["ROM", "Hard Disk", "RAM", "Pen Drive"],
                answerIndex: 2,
                explanation: "RAM (Random Access Memory) एक वोलाटाइल (अस्थायी) मेमोरी है; कंप्यूटर बंद होने पर इसमें मौजूद डेटा समाप्त हो जाता है।"
            },
            {
                id: 33,
                topic: "कंप्यूटर की मूल बातें",
                topicKey: "comp",
                question: "1 किलोबाइट (1 KB) में कितने बाइट्स (Bytes) होते हैं?",
                options: ["1000 बाइट्स", "1024 बाइट्स", "512 बाइट्स", "2048 बाइट्स"],
                answerIndex: 1,
                explanation: "बाइनरी प्रणाली के अनुसार 1 किलोबाइट (KB) = 1024 बाइट्स और 1 बाइट = 8 बिट्स होते हैं।"
            },
            {
                id: 34,
                topic: "कंप्यूटर की मूल बातें",
                topicKey: "comp",
                question: "किसी दस्तावेज़ या टेक्स्ट को कॉपी (Copy) और पेस्ट (Paste) करने की शॉर्टकट कुंजी क्रमशः क्या है?",
                options: ["Ctrl + X और Ctrl + V", "Ctrl + C और Ctrl + V", "Ctrl + Z और Ctrl + Y", "Ctrl + P और Ctrl + S"],
                answerIndex: 1,
                explanation: "Ctrl + C से चयनित सामग्री कॉपी होती है और Ctrl + V से पेस्ट होती है (जबकि Ctrl + X कट करने के लिए होता है)।"
            },
            {
                id: 35,
                topic: "कंप्यूटर की मूल बातें",
                topicKey: "comp",
                question: "इंटरनेट वेबसाइटों के पते में प्रयुक्त 'HTTP' का पूर्ण रूप क्या है?",
                options: ["Hyper Text Transfer Protocol", "High Tech Transfer Process", "Hyperlink Text Transmission Program", "Home Tool Transfer Protocol"],
                answerIndex: 0,
                explanation: "HTTP का पूरा नाम Hyper Text Transfer Protocol है, जो वेब ब्राउज़र और सर्वर के बीच डेटा के आदान-प्रदान का नियम तय करता है।"
            },

            // ================= 8. समसामयिक घटनाएं 2026 (Current Affairs 2026: Q36 - Q40) =================
            {
                id: 36,
                topic: "करंट अफेयर्स 2026",
                topicKey: "ca",
                question: "भारत के किस मानवयुक्त अंतरिक्ष मिशन (Gaganyaan) के तहत भारतीय अंतरिक्ष यात्रियों को पृथ्वी की निचली कक्षा में भेजने की तैयारी चल रही है?",
                options: ["आदित्य-L1", "गगनयान मिशन", "चंद्रयान-4", "शुक्रयान-1"],
                answerIndex: 1,
                explanation: "ISRO का 'गगनयान' भारत का पहला मानवयुक्त अंतरिक्ष उड़ान मिशन है, जिसके लिए मानवरहित परीक्षण उड़ानें और क्रू मॉड्यूल परीक्षण 2025-26 में प्रमुख हैं।"
            },
            {
                id: 37,
                topic: "करंट अफेयर्स 2026",
                topicKey: "ca",
                question: "भारत सरकार द्वारा देश भर में AI (आर्टिफिशियल इंटेलिजेंस) अनुसंधान और स्टार्टअप्स को बढ़ावा देने के लिए शुरू किए गए प्रमुख मिशन का नाम क्या है?",
                options: ["डिजिटल भारत 1.0", "इंडियाAI मिशन (IndiaAI Mission)", "रोबोट इंडिया योजना", "कंप्यूटर साक्षरता मिशन"],
                answerIndex: 1,
                explanation: "केंद्रीय मंत्रिमंडल द्वारा स्वीकृत 'IndiaAI Mission' के तहत भारत में कंप्यूटिंग अवसंरचना, स्वदेशी AI मॉडल और कौशल विकास का विस्तार किया जा रहा है।"
            },
            {
                id: 38,
                topic: "करंट अफेयर्स 2026",
                topicKey: "ca",
                question: "हरित ऊर्जा (Green Energy) के क्षेत्र में भारत ने वर्ष 2030 तक कितनी गैर-जीवाश्म ईंधन (नवीकरणीय ऊर्जा) क्षमता हासिल करने का लक्ष्य रखा है?",
                options: ["250 गीगावाट", "350 गीगावाट", "500 गीगावाट", "750 गीगावाट"],
                answerIndex: 2,
                explanation: "भारत ने COP जलवायु प्रतिबद्धताओं के तहत 2030 तक 500 गीगावाट (GW) गैर-जीवाश्म ईंधन आधारित ऊर्जा क्षमता प्राप्त करने का महत्वाकांक्षी लक्ष्य रखा है।"
            },
            {
                id: 39,
                topic: "करंट अफेयर्स 2026",
                topicKey: "ca",
                question: "विश्व स्तर पर वर्ष 2026 के शीतकालीन ओलंपिक खेलों (Winter Olympics 2026) की मेजबानी किस देश को सौंपी गई है?",
                options: ["फ्रांस", "जापान", "इटली (मिलान-कोर्टिना)", "कनाडा"],
                answerIndex: 2,
                explanation: "2026 शीतकालीन ओलंपिक खेलों का आयोजन इटली के मिलान और कोर्टिना डी'एम्पेज़ो शहरों में निर्धारित किया गया है।"
            },
            {
                id: 40,
                topic: "करंट अफेयर्स 2026",
                topicKey: "ca",
                question: "भारत के किस डिजिटल भुगतान प्रणाली (UPI) को 2025-26 में फ्रांस, यूएई, सिंगापुर, श्रीलंका और मॉरीशस सहित कई देशों में अंतरराष्ट्रीय स्तर पर विस्तारित किया गया है?",
                options: ["NEFT", "UPI (Unified Payments Interface)", "RTGS", "IMPS"],
                answerIndex: 1,
                explanation: "NPCI द्वारा विकसित भारत का UPI (Unified Payments Interface) अब विश्व के सबसे बड़े रियल-टाइम डिजिटल पेमेंट सिस्टम के रूप में कई देशों में स्वीकार्य है।"
            }
        ];

        // Topic definitions for filter pills
        const topics = [
            { key: "all", label: "सभी प्रश्न (40)", icon: "📚" },
            { key: "jh_geo", label: "झारखंड भूगोल (5)", icon: "🏔️" },
            { key: "jh_pol", label: "झारखंड राजनीति (5)", icon: "🏛️" },
            { key: "in_geo", label: "भारत भूगोल (5)", icon: "🗺️" },
            { key: "in_pol", label: "भारत राजनीति (5)", icon: "🇮🇳" },
            { key: "const", label: "संविधान (5)", icon: "⚖️" },
            { key: "iti", label: "ITI ज्ञान (5)", icon: "⚙️" },
            { key: "comp", label: "कंप्यूटर (5)", icon: "💻" },
            { key: "ca", label: "करंट अफेयर्स 2026 (5)", icon: "🌐" }
        ];

        // Application State
        let currentMode = "study"; // 'study' | 'quiz'
        let selectedTopic = "all";
        let searchQuery = "";
        let userAnswers = {}; // Stores { questionId: selectedOptionIndex }

        /**
         * Initialize the application on DOM Load
         */
        document.addEventListener("DOMContentLoaded", () => {
            renderTopicPills();
            renderQuestions();
        });

        /**
         * Switch between Study Mode and Live Quiz Practice Mode
         */
        function setMode(mode) {
            currentMode = mode;
            const btnStudy = document.getElementById("btnStudyMode");
            const btnQuiz = document.getElementById("btnQuizMode");
            const scorePanel = document.getElementById("liveScorePanel");
            const quizBanner = document.getElementById("quizInstructionBanner");

            if (mode === "study") {
                btnStudy.className = "flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl text-sm sm:text-base font-bold transition-all duration-200 bg-amber-400 text-navy-950 shadow-md";
                btnQuiz.className = "flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl text-sm sm:text-base font-bold transition-all duration-200 text-slate-300 hover:text-white";
                scorePanel.classList.add("hidden");
                quizBanner.classList.add("hidden");
            } else {
                btnQuiz.className = "flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl text-sm sm:text-base font-bold transition-all duration-200 bg-amber-400 text-navy-950 shadow-md";
                btnStudy.className = "flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl text-sm sm:text-base font-bold transition-all duration-200 text-slate-300 hover:text-white";
                scorePanel.classList.remove("hidden");
                quizBanner.classList.remove("hidden");
                updateScoreDisplay();
            }

            renderQuestions();
        }

        /**
         * Render horizontal scrollable topic filter buttons
         */
        function renderTopicPills() {
            const container = document.getElementById("topicFilterContainer");
            container.innerHTML = topics.map(topic => {
                const isActive = selectedTopic === topic.key;
                const activeClasses = isActive
                    ? "bg-navy-900 text-amber-300 border-navy-900 shadow-sm"
                    : "bg-slate-100 text-slate-700 border-slate-200 hover:bg-slate-200";
                
                return `
                    <button onclick="selectTopic('${topic.key}')" 
                        class="whitespace-nowrap inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold border transition-all duration-150 ${activeClasses}">
                        <span>${topic.icon}</span>
                        <span>${topic.label}</span>
                    </button>
                `;
            }).join("");
        }

        /**
         * Filter by selected topic
         */
        function selectTopic(topicKey) {
            selectedTopic = topicKey;
            renderTopicPills();
            renderQuestions();
        }

        /**
         * Handle real-time search input
         */
        function handleSearch() {
            const input = document.getElementById("searchInput");
            const clearBtn = document.getElementById("clearSearchBtn");
            searchQuery = input.value.trim().toLowerCase();

            if (searchQuery.length > 0) {
                clearBtn.classList.remove("hidden");
            } else {
                clearBtn.classList.add("hidden");
            }

            renderQuestions();
        }

        /**
         * Clear search box
         */
        function clearSearch() {
            document.getElementById("searchInput").value = "";
            searchQuery = "";
            document.getElementById("clearSearchBtn").classList.add("hidden");
            renderQuestions();
        }

        /**
         * Reset all filters to default
         */
        function resetFilters() {
            selectedTopic = "all";
            clearSearch();
            renderTopicPills();
            renderQuestions();
        }

        /**
         * Handle Option Click in Live Quiz Mode
         */
        function selectOption(questionId, optionIndex) {
            if (currentMode !== "quiz") return;
            // Prevent changing answer once submitted for that question
            if (userAnswers.hasOwnProperty(questionId)) return;

            userAnswers[questionId] = optionIndex;
            updateScoreDisplay();
            renderQuestions();
        }

        /**
         * Calculate and update live score counters
         */
        function updateScoreDisplay() {
            let correctCount = 0;
            const attemptedIds = Object.keys(userAnswers);

            attemptedIds.forEach(idStr => {
                const qId = parseInt(idStr, 10);
                const questionObj = quizData.find(q => q.id === qId);
                if (questionObj && userAnswers[qId] === questionObj.answerIndex) {
                    correctCount++;
                }
            });

            document.getElementById("scoreCount").textContent = correctCount;
            document.getElementById("totalAttemptedCount").textContent = attemptedIds.length;
        }

        /**
         * Reset Quiz progress
         */
        function resetQuiz() {
            userAnswers = {};
            updateScoreDisplay();
            renderQuestions();
        }

        /**
         * Show custom Scorecard Modal
         */
        function showFinalScoreModal() {
            let correctCount = 0;
            const attemptedIds = Object.keys(userAnswers);

            attemptedIds.forEach(idStr => {
                const qId = parseInt(idStr, 10);
                const questionObj = quizData.find(q => q.id === qId);
                if (questionObj && userAnswers[qId] === questionObj.answerIndex) {
                    correctCount++;
                }
            });

            const wrongCount = attemptedIds.length - correctCount;
            document.getElementById("modalAttempted").textContent = attemptedIds.length;
            document.getElementById("modalCorrect").textContent = correctCount;
            document.getElementById("modalWrong").textContent = wrongCount;
            document.getElementById("modalTotalScore").textContent = `${correctCount} / 40`;

            const feedbackEl = document.getElementById("modalFeedbackMsg");
            if (attemptedIds.length === 0) {
                feedbackEl.textContent = "आपने अभी तक कोई प्रश्न हल नहीं किया है। किसी भी विकल्प पर क्लिक करके टेस्ट शुरू करें!";
            } else if (correctCount >= 32) {
                feedbackEl.textContent = "🌟 शानदार प्रदर्शन! आप क्विज़ प्रतियोगिता जीतने के लिए पूरी तरह तैयार हैं।";
            } else if (correctCount >= 20) {
                feedbackEl.textContent = "👍 बहुत बढ़िया प्रयास! थोड़ा और रिवीजन करें और पूरे 40 अंक हासिल करें।";
            } else {
                feedbackEl.textContent = "📖 'पढ़ाई मोड' में जाकर सभी प्रश्नों की व्याख्या ध्यान से पढ़ें और फिर से प्रयास करें।";
            }

            document.getElementById("scoreModal").classList.remove("hidden");
        }

        function closeScoreModal() {
            document.getElementById("scoreModal").classList.add("hidden");
        }

        /**
         * Main Question Cards Renderer
         */
        function renderQuestions() {
            const container = document.getElementById("questionsContainer");
            const emptyState = document.getElementById("emptyState");
            const visibleCountBadge = document.getElementById("visibleCountBadge");

            // Filter dataset by topic and search keyword
            const filtered = quizData.filter(q => {
                const matchesTopic = selectedTopic === "all" || q.topicKey === selectedTopic;
                const matchesSearch = !searchQuery || 
                    q.question.toLowerCase().includes(searchQuery) ||
                    q.topic.toLowerCase().includes(searchQuery) ||
                    q.explanation.toLowerCase().includes(searchQuery) ||
                    q.options.some(opt => opt.toLowerCase().includes(searchQuery));
                return matchesTopic && matchesSearch;
            });

            visibleCountBadge.textContent = filtered.length;

            if (filtered.length === 0) {
                container.innerHTML = "";
                emptyState.classList.remove("hidden");
                return;
            } else {
                emptyState.classList.add("hidden");
            }

            const optionLetters = ["A", "B", "C", "D"];

            container.innerHTML = filtered.map(q => {
                const hasAnswered = userAnswers.hasOwnProperty(q.id);
                const userSelectedIdx = userAnswers[q.id];
                const isStudy = currentMode === "study";
                const showAnswerDetails = isStudy || hasAnswered;

                // Build 4 option buttons
                const optionsHtml = q.options.map((optText, idx) => {
                    const isCorrectOption = idx === q.answerIndex;
                    const isUserChoice = idx === userSelectedIdx;

                    let cardStyle = "bg-slate-50 border-slate-200 text-slate-800 hover:bg-slate-100";
                    let badgeStyle = "bg-white border-slate-300 text-slate-700";
                    let statusIcon = "";

                    if (isStudy) {
                        if (isCorrectOption) {
                            cardStyle = "bg-emerald-50 border-emerald-500 text-emerald-950 font-semibold ring-1 ring-emerald-500";
                            badgeStyle = "bg-emerald-600 border-emerald-600 text-white";
                            statusIcon = `<span class="text-xs font-bold text-emerald-700 bg-emerald-100 px-2.5 py-0.5 rounded-full">✓ सही उत्तर</span>`;
                        } else {
                            cardStyle = "bg-slate-50/70 border-slate-200 text-slate-600";
                        }
                    } else {
                        // Quiz Mode styling
                        if (!hasAnswered) {
                            cardStyle = "bg-white border-slate-200 text-slate-800 hover:border-navy-900 hover:bg-amber-50/50 cursor-pointer active:scale-[0.99]";
                        } else {
                            if (isCorrectOption) {
                                cardStyle = "bg-emerald-50 border-emerald-500 text-emerald-950 font-semibold ring-1 ring-emerald-500";
                                badgeStyle = "bg-emerald-600 border-emerald-600 text-white";
                                statusIcon = `<span class="text-xs font-bold text-emerald-700 bg-emerald-100 px-2.5 py-0.5 rounded-full">✓ सही</span>`;
                            } else if (isUserChoice && !isCorrectOption) {
                                cardStyle = "bg-rose-50 border-rose-500 text-rose-950 font-semibold ring-1 ring-rose-500";
                                badgeStyle = "bg-rose-600 border-rose-600 text-white";
                                statusIcon = `<span class="text-xs font-bold text-rose-700 bg-rose-100 px-2.5 py-0.5 rounded-full">✕ गलत</span>`;
                            } else {
                                cardStyle = "bg-slate-50 border-slate-200 text-slate-400 opacity-75";
                            }
                        }
                    }

                    const clickAttr = (!isStudy && !hasAnswered) ? `onclick="selectOption(${q.id}, ${idx})"` : "";

                    return `
                        <div ${clickAttr} class="flex items-center justify-between gap-3 p-3.5 rounded-2xl border transition-all duration-150 ${cardStyle}">
                            <div class="flex items-center gap-3">
                                <span class="w-7 h-7 shrink-0 rounded-lg border flex items-center justify-center text-xs font-extrabold ${badgeStyle}">
                                    ${optionLetters[idx]}
                                </span>
                                <span class="text-sm sm:text-base leading-snug">${optText}</span>
                            </div>
                            ${statusIcon}
                        </div>
                    `;
                }).join("");

                // Explanation box (Always visible in Study Mode, visible after answering in Quiz Mode)
                const explanationHtml = showAnswerDetails ? `
                    <div class="mt-4 bg-navy-900/5 border-l-4 border-navy-900 rounded-r-xl p-3.5 text-xs sm:text-sm text-slate-700 leading-relaxed">
                        <span class="font-extrabold text-navy-900">💡 व्याख्या (Explanation):</span> ${q.explanation}
                    </div>
                ` : `
                    <div class="mt-3 text-xs text-slate-400 italic flex items-center gap-1.5">
                        <span>👆</span> सही उत्तर जानने के लिए ऊपर दिए गए विकल्पों में से एक चुनें।
                    </div>
                `;

                return `
                    <article class="bg-white rounded-3xl p-5 sm:p-6 shadow-sm border border-slate-200 hover:shadow-md transition-shadow">
                        <!-- Top Meta Header: Question Number & Topic Tag -->
                        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                            <span class="inline-flex items-center gap-1.5 bg-navy-900 text-amber-300 text-xs font-extrabold px-3 py-1 rounded-full">
                                प्रश्न #${q.id}
                            </span>
                            <span class="inline-flex items-center bg-slate-100 text-slate-700 border border-slate-200 text-xs font-bold px-3 py-1 rounded-full">
                                📌 ${q.topic}
                            </span>
                        </div>

                        <!-- Question Text -->
                        <h3 class="text-base sm:text-lg font-bold text-slate-900 leading-snug mb-4">
                            ${q.question}
                        </h3>

                        <!-- 4 Options Grid -->
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-2.5">
                            ${optionsHtml}
                        </div>

                        <!-- Explanation Box -->
                        ${explanationHtml}
                    </article>
                `;
            }).join("");
        }
    </script>
</body>
</html>
```
