<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Penny's Super Saver Club! 🐷💰</title>
    <!-- Load Tailwind CSS for responsive layout and utility classes -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load playful Google Fonts: Fredoka for headings & Nunito for crisp readability -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Nunito:wght@600;700;800&display=swap" rel="stylesheet">
    <!-- Load Canvas Confetti for fun celebration effects -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        display: ['Fredoka', 'sans-serif'],
                        body: ['Nunito', 'sans-serif'],
                    },
                    colors: {
                        mint: {
                            50: '#F0FDF9',
                            100: '#CCFBEF',
                            400: '#34D399',
                            500: '#10B981',
                            600: '#059669',
                        },
                        sunny: {
                            100: '#FEF9C3',
                            300: '#FDE047',
                            400: '#FACC15',
                            500: '#EAB308',
                        },
                        sky: {
                            100: '#E0F2FE',
                            400: '#38BDF8',
                            500: '#0EA5E9',
                            600: '#0284C7',
                        },
                        coral: {
                            100: '#FFE4E6',
                            400: '#FB7185',
                            500: '#F43F5E',
                            600: '#E11D48',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom playful animations and tactile 3D button styles */
        body {
            font-family: 'Nunito', sans-serif;
            background-color: #F0F9FF;
            background-image: radial-gradient(#BAE6FD 2px, transparent 2px);
            background-size: 32px 32px;
        }

        h1, h2, h3, .font-display {
            font-family: 'Fredoka', sans-serif;
        }

        /* Bouncy 3D tactile buttons */
        .btn-3d {
            transition: all 0.12s cubic-bezier(0.34, 1.56, 0.64, 1);
            box-shadow: 0 5px 0 rgba(0, 0, 0, 0.18);
        }
        .btn-3d:hover {
            transform: translateY(-2px);
            box-shadow: 0 7px 0 rgba(0, 0, 0, 0.18);
        }
        .btn-3d:active {
            transform: translateY(4px);
            box-shadow: 0 1px 0 rgba(0, 0, 0, 0.18);
        }

        /* Piggy wiggle animation */
        @keyframes wiggle {
            0%, 100% { transform: rotate(-3deg); }
            50% { transform: rotate(4deg); }
        }
        .piggy-wiggle:hover {
            animation: wiggle 0.5s ease-in-out infinite;
        }

        /* Liquid jar fill animation */
        .jar-fill {
            transition: height 0.8s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        /* Custom scrollbar for transaction list */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #F1F5F9;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb {
            background: #CBD5E1;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94A3B8;
        }
    </style>
</head>
<body class="text-slate-800 min-h-screen pb-16">

    <!-- Top Header Banner -->
    <header class="bg-gradient-to-r from-sky-500 via-mint-500 to-sky-500 text-white shadow-lg border-b-4 border-sky-600 sticky top-0 z-30">
        <div class="max-w-6xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3">
                <div class="bg-white text-3xl sm:text-4xl p-2 rounded-2xl shadow-md piggy-wiggle cursor-pointer select-none" onclick="playCoinSound(); showToast('Oink oink! Keep saving like a superstar! 🌟', 'success')">
                    🐷
                </div>
                <div>
                    <h1 class="text-xl sm:text-3xl font-bold tracking-wide drop-shadow-sm">Penny's Super Saver Club!</h1>
                    <p class="text-xs sm:text-sm font-bold text-sky-100">Save smart, dream big, and watch your coins grow!</p>
                </div>
            </div>

            <!-- Sound Toggle & Reset Button -->
            <div class="flex items-center gap-2">
                <button id="soundToggleBtn" onclick="toggleSound()" class="bg-white/20 hover:bg-white/30 text-white font-bold px-3 py-2 rounded-xl text-sm flex items-center gap-1 transition">
                    <span id="soundIcon">🔊</span>
                    <span class="hidden sm:inline" id="soundText">Sound On</span>
                </button>
                <button onclick="openResetModal()" class="bg-coral-500 hover:bg-coral-600 text-white font-bold px-3 py-2 rounded-xl text-sm shadow transition flex items-center gap-1">
                    <span>🔄</span>
                    <span>Reset</span>
                </button>
            </div>
        </div>
    </header>

    <!-- Custom Notification Toast / Message Banner (No alert() used!) -->
    <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

    <!-- Main Content Grid -->
    <main class="max-w-6xl mx-auto px-4 pt-6 space-y-6">

        <!-- SECTION 1: PENNY THE PIGGY MASCOT & SMART MONEY TIPS -->
        <section class="bg-sunny-100 border-4 border-sunny-400 rounded-3xl p-4 sm:p-5 shadow-md flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-4">
                <div class="text-5xl sm:text-6xl bg-white p-3 rounded-3xl border-2 border-sunny-300 shadow-sm shrink-0 piggy-wiggle">
                    🐷💡
                </div>
                <div>
                    <div class="inline-block bg-sunny-400 text-slate-900 font-display font-bold text-xs uppercase tracking-wider px-3 py-0.5 rounded-full mb-1">
                        Penny's Smart Money Tip
                    </div>
                    <p id="tipText" class="text-base sm:text-lg font-extrabold text-slate-800 leading-snug">
                        "Before buying candy or small toys, wait 24 hours! If you still want it tomorrow, decide if it's worth delaying your big goal!"
                    </p>
                </div>
            </div>
            <button onclick="nextTip()" class="btn-3d bg-sunny-400 hover:bg-sunny-300 text-slate-900 font-display font-bold px-5 py-3 rounded-2xl text-sm sm:text-base shrink-0 w-full sm:w-auto">
                Next Tip! ✨
            </button>
        </section>

        <!-- SECTION 2: PIGGY BANK DASHBOARD & ADD MONEY -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

            <!-- Left Column: Visual Piggy Bank Jar & Stats (7 cols on large screens) -->
            <section class="lg:col-span-7 bg-white border-4 border-mint-400 rounded-3xl p-5 sm:p-6 shadow-md flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between mb-4">
                        <h2 class="text-2xl sm:text-3xl font-bold text-mint-600 flex items-center gap-2">
                            <span>🏦</span> My Super Savings Bank
                        </h2>
                        <span id="saverBadge" class="bg-mint-100 text-mint-600 font-extrabold text-xs sm:text-sm px-3 py-1 rounded-full border-2 border-mint-400">
                            🌱 Rookie Saver
                        </span>
                    </div>

                    <!-- Visual Jar + Balance Display -->
                    <div class="grid grid-cols-1 sm:grid-cols-12 gap-5 items-center bg-mint-50 rounded-3xl p-4 border-2 border-mint-200">
                        <!-- Visual Coin Jar -->
                        <div class="sm:col-span-5 flex flex-col items-center justify-center">
                            <div class="w-28 h-36 sm:w-32 sm:h-40 border-4 border-slate-700 rounded-b-3xl rounded-t-xl bg-white relative overflow-hidden shadow-inner flex items-end">
                                <!-- Jar Lid -->
                                <div class="absolute top-0 left-0 right-0 h-3 bg-coral-400 border-b-2 border-slate-700 z-20"></div>
                                <!-- Filling Coins/Liquid -->
                                <div id="jarFillBar" class="jar-fill w-full bg-gradient-to-t from-sunny-400 via-sunny-300 to-mint-400 relative flex items-center justify-center" style="height: 25%;">
                                    <span class="text-2xl animate-bounce">🪙</span>
                                </div>
                                <!-- Jar Percentage Label -->
                                <div class="absolute inset-0 flex items-center justify-center pointer-events-none z-10">
                                    <span id="jarPercentLabel" class="bg-white/90 px-2 py-0.5 rounded-lg text-xs font-extrabold text-slate-800 shadow">
                                        25% to Top Goal
                                    </span>
                                </div>
                            </div>
                            <p class="text-xs font-bold text-slate-500 mt-2 text-center">Filling up for your #1 Goal!</p>
                        </div>

                        <!-- Numbers & Stats -->
                        <div class="sm:col-span-7 space-y-3 text-center sm:text-left">
                            <div>
                                <p class="text-sm font-bold text-slate-500 uppercase tracking-wide">Total Saved Right Now</p>
                                <div id="currentBalanceDisplay" class="text-4xl sm:text-5xl font-display font-bold text-mint-600 tracking-tight">
                                    $0.00
                                </div>
                            </div>

                            <!-- Saved vs Spent Comparison Pill Cards -->
                            <div class="grid grid-cols-2 gap-3 pt-1">
                                <div class="bg-white p-3 rounded-2xl border-2 border-sky-200 shadow-sm">
                                    <p class="text-xs font-bold text-sky-600">💰 All-Time Saved</p>
                                    <p id="totalEarnedDisplay" class="text-lg sm:text-xl font-display font-bold text-slate-800">$0.00</p>
                                </div>
                                <div class="bg-white p-3 rounded-2xl border-2 border-coral-200 shadow-sm">
                                    <p class="text-xs font-bold text-coral-500">🛍️ All-Time Spent</p>
                                    <p id="totalSpentDisplay" class="text-lg sm:text-xl font-display font-bold text-slate-800">$0.00</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Savings vs Spending Balance Bar -->
                <div class="mt-5">
                    <div class="flex justify-between text-xs font-extrabold mb-1">
                        <span class="text-mint-600">🐷 Money Kept (<span id="keptRatioText">100%</span>)</span>
                        <span class="text-coral-500">💸 Money Spent (<span id="spentRatioText">0%</span>)</span>
                    </div>
                    <div class="w-full h-4 bg-coral-200 rounded-full overflow-hidden flex border-2 border-slate-200">
                        <div id="keptRatioBar" class="bg-mint-500 h-full transition-all duration-500" style="width: 100%;"></div>
                    </div>
                    <p id="habitMessage" class="text-xs font-bold text-slate-600 mt-1.5 text-center">
                        Awesome job! Keeping your money helps you reach big dreams faster! 🚀
                    </p>
                </div>
            </section>

            <!-- Right Column: Add Money / Allowance Station (5 cols on large screens) -->
            <section class="lg:col-span-5 bg-white border-4 border-sky-400 rounded-3xl p-5 sm:p-6 shadow-md flex flex-col justify-between">
                <div>
                    <h2 class="text-2xl sm:text-3xl font-bold text-sky-600 flex items-center gap-2 mb-1">
                        <span>💵</span> Add Money to Jar!
                    </h2>
                    <p class="text-sm font-bold text-slate-500 mb-4">Got allowance, chore money, or a gift? Drop it in!</p>

                    <!-- Quick Add Buttons -->
                    <p class="text-xs font-extrabold text-slate-500 uppercase tracking-wider mb-2">Quick Coin Drop:</p>
                    <div class="grid grid-cols-3 gap-3 mb-5">
                        <button onclick="quickAddMoney(1, 'Quick Coin Drop 🪙')" class="btn-3d bg-sunny-300 hover:bg-sunny-400 text-slate-900 font-display font-bold py-3 rounded-2xl text-lg sm:text-xl border-2 border-sunny-500">
                            +$1
                        </button>
                        <button onclick="quickAddMoney(5, 'Allowance / Chores 🧹')" class="btn-3d bg-mint-400 hover:bg-mint-500 text-white font-display font-bold py-3 rounded-2xl text-lg sm:text-xl border-2 border-mint-600">
                            +$5
                        </button>
                        <button onclick="quickAddMoney(10, 'Big Saver Bonus 🌟')" class="btn-3d bg-sky-400 hover:bg-sky-500 text-white font-display font-bold py-3 rounded-2xl text-lg sm:text-xl border-2 border-sky-600">
                            +$10
                        </button>
                    </div>

                    <!-- Custom Amount Form -->
                    <form id="addMoneyForm" onsubmit="handleCustomAdd(event)" class="space-y-3 bg-sky-50 p-4 rounded-2xl border-2 border-sky-200">
                        <p class="text-xs font-extrabold text-sky-700 uppercase tracking-wider">Or Enter Custom Amount:</p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label for="customAmount" class="block text-xs font-bold text-slate-600 mb-1">Amount ($)</label>
                                <input type="number" id="customAmount" step="0.01" min="0.01" max="10000" placeholder="e.g. 3.50" required
                                    class="w-full px-3 py-2.5 rounded-xl border-2 border-sky-300 focus:border-sky-500 focus:outline-none font-bold text-slate-800 bg-white">
                            </div>
                            <div>
                                <label for="customReason" class="block text-xs font-bold text-slate-600 mb-1">Where from?</label>
                                <input type="text" id="customReason" maxlength="30" placeholder="e.g. Lemonade Stand"
                                    class="w-full px-3 py-2.5 rounded-xl border-2 border-sky-300 focus:border-sky-500 focus:outline-none font-bold text-slate-800 bg-white">
                            </div>
                        </div>
                        <button type="submit" class="btn-3d w-full bg-sky-500 hover:bg-sky-600 text-white font-display font-bold py-3 rounded-2xl text-base sm:text-lg mt-2">
                            Save This Money! 🐷✨
                        </button>
                    </form>
                </div>
            </section>
        </div>

        <!-- SECTION 3: WISH LIST / SAVINGS GOALS ("THINGS I WANNA BUY") -->
        <section class="bg-white border-4 border-sunny-400 rounded-3xl p-5 sm:p-6 shadow-md">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
                <div>
                    <h2 class="text-2xl sm:text-3xl font-bold text-slate-800 flex items-center gap-2">
                        <span>🎯</span> Things I Wanna Buy (Wish List)
                    </h2>
                    <p class="text-sm font-bold text-slate-500">Save up for awesome things instead of wasting money on tiny stuff!</p>
                </div>
                <button onclick="toggleGoalForm()" class="btn-3d bg-mint-500 hover:bg-mint-600 text-white font-display font-bold px-5 py-3 rounded-2xl text-sm sm:text-base flex items-center justify-center gap-2">
                    <span>➕</span> Add New Wish Item
                </button>
            </div>

            <!-- Add New Wish Goal Collapsible Form -->
            <div id="newGoalFormContainer" class="hidden mb-6 bg-sunny-50 border-2 border-sunny-300 rounded-3xl p-4 sm:p-5">
                <h3 class="font-display font-bold text-lg text-slate-800 mb-3">✨ Add Something Cool to Save For:</h3>
                <form onsubmit="handleAddGoal(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-4 items-end">
                    <!-- Emoji Picker -->
                    <div class="sm:col-span-3">
                        <label class="block text-xs font-bold text-slate-600 mb-1">Pick an Icon</label>
                        <select id="goalEmoji" class="w-full px-3 py-2.5 rounded-xl border-2 border-sunny-400 bg-white font-bold text-lg focus:outline-none">
                            <option value="🎮">🎮 Video Game</option>
                            <option value="🚲">🚲 Cool Bike</option>
                            <option value="🧸">🧸 Plushie / Toy</option>
                            <option value="🧱">🧱 Building Blocks</option>
                            <option value="📚">📚 Book Set</option>
                            <option value="🛹">🛹 Skateboard</option>
                            <option value="🎨">🎨 Art Kit</option>
                            <option value="⚽">⚽ Sports Gear</option>
                            <option value="🎧">🎧 Headphones</option>
                            <option value="🍦">🍦 Special Treat</option>
                        </select>
                    </div>
                    <!-- Item Name -->
                    <div class="sm:col-span-5">
                        <label for="goalName" class="block text-xs font-bold text-slate-600 mb-1">What do you want to buy?</label>
                        <input type="text" id="goalName" required maxlength="32" placeholder="e.g. Super Space Lego Set"
                            class="w-full px-3 py-2.5 rounded-xl border-2 border-sunny-400 bg-white font-bold text-slate-800 focus:outline-none">
                    </div>
                    <!-- Price -->
                    <div class="sm:col-span-2">
                        <label for="goalPrice" class="block text-xs font-bold text-slate-600 mb-1">Price ($)</label>
                        <input type="number" id="goalPrice" required step="0.01" min="1" max="5000" placeholder="25.00"
                            class="w-full px-3 py-2.5 rounded-xl border-2 border-sunny-400 bg-white font-bold text-slate-800 focus:outline-none">
                    </div>
                    <!-- Submit Button -->
                    <div class="sm:col-span-2">
                        <button type="submit" class="btn-3d w-full bg-sunny-400 hover:bg-sunny-300 text-slate-900 font-display font-bold py-2.5 rounded-xl text-base">
                            Add Goal!
                        </button>
                    </div>
                </form>
            </div>

            <!-- Goals Cards Grid -->
            <div id="goalsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
                <!-- Populated dynamically by JavaScript -->
            </div>
        </section>

        <!-- SECTION 4: "SHOULD I BUY IT?" IMPULSE SPENDING CHECKER + TRANSACTION LOG -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

            <!-- Impulse Spending Helper (7 cols) -->
            <section class="lg:col-span-7 bg-white border-4 border-coral-400 rounded-3xl p-5 sm:p-6 shadow-md">
                <div class="flex items-center gap-3 mb-2">
                    <span class="text-3xl sm:text-4xl">🛑</span>
                    <div>
                        <h2 class="text-2xl sm:text-3xl font-bold text-coral-500">Should I Buy It? Checker!</h2>
                        <p class="text-sm font-bold text-slate-500">Tempted to spend money right now? Let's check what happens first!</p>
                    </div>
                </div>

                <div class="bg-coral-50 border-2 border-coral-200 rounded-2xl p-4 mt-4 space-y-4">
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label for="impulseItemName" class="block text-xs font-extrabold text-slate-700 mb-1">What are you tempted to buy?</label>
                            <input type="text" id="impulseItemName" placeholder="e.g. Candy bar or Slime"
                                class="w-full px-3 py-2.5 rounded-xl border-2 border-coral-300 bg-white font-bold text-slate-800 focus:outline-none">
                        </div>
                        <div>
                            <label for="impulseItemCost" class="block text-xs font-extrabold text-slate-700 mb-1">How much does it cost? ($)</label>
                            <input type="number" id="impulseItemCost" step="0.01" min="0.10" placeholder="e.g. 4.00"
                                class="w-full px-3 py-2.5 rounded-xl border-2 border-coral-300 bg-white font-bold text-slate-800 focus:outline-none">
                        </div>
                    </div>

                    <div class="flex flex-wrap gap-3">
                        <button onclick="checkImpulseBuy()" class="btn-3d flex-1 bg-coral-500 hover:bg-coral-600 text-white font-display font-bold py-3 px-4 rounded-2xl text-base">
                            🤔 Check Before I Spend!
                        </button>
                    </div>

                    <!-- Result Box -->
                    <div id="impulseResultBox" class="hidden bg-white border-2 border-coral-300 rounded-2xl p-4 space-y-3">
                        <p id="impulseAdviceText" class="text-sm sm:text-base font-extrabold text-slate-800 leading-relaxed"></p>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <button onclick="resistTemptation()" class="btn-3d bg-mint-500 hover:bg-mint-600 text-white font-display font-bold px-4 py-2 rounded-xl text-sm">
                                💪 I Will Save My Money! (+1 Star)
                            </button>
                            <button id="confirmImpulseSpendBtn" onclick="spendOnImpulse()" class="bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold px-4 py-2 rounded-xl text-xs sm:text-sm transition">
                                Buy it anyway 💸
                            </button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Transaction History Log (5 cols) -->
            <section class="lg:col-span-5 bg-white border-4 border-sky-400 rounded-3xl p-5 sm:p-6 shadow-md flex flex-col">
                <div class="flex items-center justify-between mb-3">
                    <h2 class="text-2xl font-bold text-sky-600 flex items-center gap-2">
                        <span>📜</span> Money History
                    </h2>
                    <span id="starsCountBadge" class="bg-sunny-200 text-slate-800 font-extrabold text-xs px-3 py-1 rounded-full border border-sunny-400">
                        ⭐ 0 Smart Choices
                    </span>
                </div>
                <p class="text-xs font-bold text-slate-500 mb-3">Every coin saved and spent is recorded here!</p>

                <div id="transactionList" class="space-y-2.5 max-h-72 overflow-y-auto pr-1 flex-1">
                    <!-- Populated dynamically by JavaScript -->
                </div>
            </section>

        </div>
    </main>

    <!-- Custom Reset Confirmation Modal (No browser confirm() used!) -->
    <div id="resetModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white border-4 border-coral-400 rounded-3xl max-w-md w-full p-6 text-center shadow-2xl">
            <div class="text-5xl mb-3">🐷❓</div>
            <h3 class="text-2xl font-display font-bold text-slate-800 mb-2">Start Fresh?</h3>
            <p class="text-sm font-bold text-slate-600 mb-6">
                This will empty your piggy bank back to $0.00 and reset your wish list to starter goals. Are you sure?
            </p>
            <div class="flex gap-3 justify-center">
                <button onclick="closeResetModal()" class="btn-3d bg-slate-200 hover:bg-slate-300 text-slate-800 font-display font-bold px-6 py-3 rounded-2xl">
                    Keep My Savings!
                </button>
                <button onclick="confirmResetApp()" class="btn-3d bg-coral-500 hover:bg-coral-600 text-white font-display font-bold px-6 py-3 rounded-2xl">
                    Yes, Reset
                </button>
            </div>
        </div>
    </div>

    <!-- Embedded Application Logic -->
    <script>
        // ==========================================
        // 1. STATE MANAGEMENT & LOCAL STORAGE
        // ==========================================
        const STORAGE_KEY = 'pennys_super_saver_club_v1';

        const defaultState = {
            balance: 12.00,
            totalEarned: 12.00,
            totalSpent: 0.00,
            smartChoices: 1,
            soundEnabled: true,
            goals: [
                { id: 1, name: 'Super Space Lego Set', emoji: '🧱', price: 25.00 },
                { id: 2, name: 'Awesome Adventure Book', emoji: '📚', price: 10.00 },
                { id: 3, name: 'Shiny New Skateboard', emoji: '🛹', price: 45.00 }
            ],
            transactions: [
                { id: 101, type: 'save', amount: 12.00, desc: 'Starter Piggy Bank Gift 🎁', date: 'Today' }
            ]
        };

        let appState = loadState();

        function loadState() {
            try {
                const saved = localStorage.getItem(STORAGE_KEY);
                if (saved) {
                    return JSON.parse(saved);
                }
            } catch (e) {
                console.error('Could not load saved data:', e);
            }
            return JSON.parse(JSON.stringify(defaultState));
        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
            } catch (e) {
                console.error('Could not save data:', e);
            }
        }

        // ==========================================
        // 2. WEB AUDIO API FUN SOUND EFFECTS (No external MP3s!)
        // ==========================================
        let audioCtx = null;

        function initAudio() {
            if (!audioCtx) {
                const AudioContext = window.AudioContext || window.webkitAudioContext;
                if (AudioContext) {
                    audioCtx = new AudioContext();
                }
            }
        }

        function playCoinSound() {
            if (!appState.soundEnabled) return;
            try {
                initAudio();
                if (!audioCtx) return;
                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(987.77, now); // B5
                osc.frequency.setValueAtTime(1318.51, now + 0.08); // E6
                gain.gain.setValueAtTime(0.18, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.35);
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(now);
                osc.stop(now + 0.35);
            } catch (e) {}
        }

        function playWinSound() {
            if (!appState.soundEnabled) return;
            try {
                initAudio();
                if (!audioCtx) return;
                const notes = [523.25, 659.25, 783.99, 1046.50]; // C5, E5, G5, C6
                notes.forEach((freq, idx) => {
                    const now = audioCtx.currentTime + idx * 0.09;
                    const osc = audioCtx.createOscillator();
                    const gain = audioCtx.createGain();
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(freq, now);
                    gain.gain.setValueAtTime(0.2, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
                    osc.connect(gain);
                    gain.connect(audioCtx.destination);
                    osc.start(now);
                    osc.stop(now + 0.3);
                });
            } catch (e) {}
        }

        function playOopsSound() {
            if (!appState.soundEnabled) return;
            try {
                initAudio();
                if (!audioCtx) return;
                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(220, now);
                osc.frequency.linearRampToValueAtTime(160, now + 0.25);
                gain.gain.setValueAtTime(0.12, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.25);
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(now);
                osc.stop(now + 0.25);
            } catch (e) {}
        }

        function toggleSound() {
            appState.soundEnabled = !appState.soundEnabled;
            saveState();
            updateSoundUI();
            if (appState.soundEnabled) playCoinSound();
        }

        function updateSoundUI() {
            const icon = document.getElementById('soundIcon');
            const text = document.getElementById('soundText');
            if (appState.soundEnabled) {
                icon.textContent = '🔊';
                text.textContent = 'Sound On';
            } else {
                icon.textContent = '🔇';
                text.textContent = 'Muted';
            }
        }

        // ==========================================
        // 3. SMART MONEY TIPS CAROUSEL
        // ==========================================
        const moneyTips = [
            "Before buying candy or small toys, wait 24 hours! If you still want it tomorrow, decide if it's worth delaying your big goal!",
            "Needs vs. Wants: Water and healthy food are NEEDS. Shiny stickers and extra video games are WANTS—save up for your favorite wants!",
            "Every $1 you don't spend on tiny impulse stuff brings you $1 closer to something you'll love for years!",
            "Try the Half-and-Half Rule: Whenever you get birthday money, put at least HALF straight into your piggy bank!",
            "Small coins add up super fast! Saving just $2 a week turns into over $100 in one year!"
        ];
        let currentTipIdx = 0;

        function nextTip() {
            currentTipIdx = (currentTipIdx + 1) % moneyTips.length;
            const tipEl = document.getElementById('tipText');
            tipEl.textContent = `"${moneyTips[currentTipIdx]}"`;
            playCoinSound();
        }

        // ==========================================
        // 4. CORE ACTIONS: ADDING MONEY & GOALS
        // ==========================================
        function formatMoney(num) {
            return '$' + Number(num).toFixed(2);
        }

        function getTodayLabel() {
            const now = new Date();
            return now.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });
        }

        function quickAddMoney(amount, reason) {
            addMoney(amount, reason);
        }

        function handleCustomAdd(event) {
            event.preventDefault();
            const amountInput = document.getElementById('customAmount');
            const reasonInput = document.getElementById('customReason');

            const amount = parseFloat(amountInput.value);
            if (isNaN(amount) || amount <= 0) {
                showToast('Please enter a valid amount greater than $0!', 'warning');
                return;
            }

            const reason = reasonInput.value.trim() || 'Super Savings Deposit 💰';
            addMoney(amount, reason);

            amountInput.value = '';
            reasonInput.value = '';
        }

        function addMoney(amount, description) {
            appState.balance = Math.round((appState.balance + amount) * 100) / 100;
            appState.totalEarned = Math.round((appState.totalEarned + amount) * 100) / 100;

            appState.transactions.unshift({
                id: Date.now(),
                type: 'save',
                amount: amount,
                desc: description,
                date: getTodayLabel()
            });

            saveState();
            playCoinSound();
            renderAll();
            showToast(`Woohoo! Added ${formatMoney(amount)} to your Piggy Bank! 🐷✨`, 'success');
        }

        // Wish List / Goals Functions
        function toggleGoalForm() {
            const formContainer = document.getElementById('newGoalFormContainer');
            formContainer.classList.toggle('hidden');
        }

        function handleAddGoal(event) {
            event.preventDefault();
            const emoji = document.getElementById('goalEmoji').value;
            const name = document.getElementById('goalName').value.trim();
            const price = parseFloat(document.getElementById('goalPrice').value);

            if (!name || isNaN(price) || price <= 0) {
                showToast('Please enter a valid item name and price!', 'warning');
                return;
            }

            appState.goals.push({
                id: Date.now(),
                name: name,
                emoji: emoji,
                price: Math.round(price * 100) / 100
            });

            document.getElementById('goalName').value = '';
            document.getElementById('goalPrice').value = '';
            document.getElementById('newGoalFormContainer').classList.add('hidden');

            saveState();
            playCoinSound();
            renderAll();
            showToast(`Added "${name}" to your Wish List! Keep saving! 🎯`, 'success');
        }

        function deleteGoal(goalId) {
            appState.goals = appState.goals.filter(g => g.id !== goalId);
            saveState();
            renderAll();
            showToast('Removed item from your Wish List.', 'info');
        }

        function buyGoal(goalId) {
            const goal = appState.goals.find(g => g.id === goalId);
            if (!goal) return;

            if (appState.balance < goal.price) {
                const needed = goal.price - appState.balance;
                playOopsSound();
                showToast(`Hold on! You still need ${formatMoney(needed)} more to buy ${goal.name}. Keep saving! 💪`, 'warning');
                return;
            }

            // Deduct price and celebrate!
            appState.balance = Math.round((appState.balance - goal.price) * 100) / 100;
            appState.totalSpent = Math.round((appState.totalSpent + goal.price) * 100) / 100;

            appState.transactions.unshift({
                id: Date.now(),
                type: 'spend',
                amount: goal.price,
                desc: `Bought Goal: ${goal.emoji} ${goal.name}`,
                date: getTodayLabel()
            });

            // Remove achieved goal from active wish list
            appState.goals = appState.goals.filter(g => g.id !== goalId);

            saveState();
            playWinSound();
            launchConfetti();
            renderAll();
            showToast(`🎉 AMAZING! You saved up and bought ${goal.emoji} ${goal.name}!`, 'success');
        }

        // ==========================================
        // 5. IMPULSE SPENDING CHECKER ("SHOULD I BUY IT?")
        // ==========================================
        let pendingImpulseItem = null;

        function checkImpulseBuy() {
            const nameInput = document.getElementById('impulseItemName');
            const costInput = document.getElementById('impulseItemCost');
            const resultBox = document.getElementById('impulseResultBox');
            const adviceText = document.getElementById('impulseAdviceText');
            const spendBtn = document.getElementById('confirmImpulseSpendBtn');

            const itemName = nameInput.value.trim() || 'this impulse item';
            const cost = parseFloat(costInput.value);

            if (isNaN(cost) || cost <= 0) {
                showToast('Enter how much the item costs so Penny can check it!', 'warning');
                return;
            }

            pendingImpulseItem = { name: itemName, cost: Math.round(cost * 100) / 100 };
            resultBox.classList.remove('hidden');

            // Find top goal to compare impact
            const topGoal = appState.goals.length > 0 ? appState.goals[0] : null;
            let message = '';

            if (cost > appState.balance) {
                message = `🚫 Whoa! "${itemName}" costs ${formatMoney(cost)}, which is MORE than the ${formatMoney(appState.balance)} in your piggy bank! You can't afford it right now—and saving that money is way smarter!`;
                spendBtn.classList.add('hidden');
            } else {
                spendBtn.classList.remove('hidden');
                const percentOfSavings = appState.balance > 0 ? Math.round((cost / appState.balance) * 100) : 100;
                message = `🤔 Buying "${itemName}" (${formatMoney(cost)}) will use up ${percentOfSavings}% of your current piggy bank! `;

                if (topGoal) {
                    const goalPct = Math.round((cost / topGoal.price) * 100);
                    message += `That's ${goalPct}% of the cost of your "${topGoal.emoji} ${topGoal.name}" goal! Will you still care about "${itemName}" next week?`;
                } else {
                    message += `Ask yourself: Do I really need this, or would I rather keep my money growing?`;
                }
            }

            adviceText.textContent = message;
            playCoinSound();
        }

        function resistTemptation() {
            appState.smartChoices += 1;
            document.getElementById('impulseResultBox').classList.add('hidden');
            document.getElementById('impulseItemName').value = '';
            document.getElementById('impulseItemCost').value = '';
            pendingImpulseItem = null;

            saveState();
            playWinSound();
            renderAll();
            showToast('🌟 SUPERSTAR CHOICE! You resisted impulse spending and kept your money safe!', 'success');
        }

        function spendOnImpulse() {
            if (!pendingImpulseItem) return;
            if (pendingImpulseItem.cost > appState.balance) {
                showToast('Not enough money in your piggy bank!', 'warning');
                return;
            }

            appState.balance = Math.round((appState.balance - pendingImpulseItem.cost) * 100) / 100;
            appState.totalSpent = Math.round((appState.totalSpent + pendingImpulseItem.cost) * 100) / 100;

            appState.transactions.unshift({
                id: Date.now(),
                type: 'spend',
                amount: pendingImpulseItem.cost,
                desc: `Impulse Buy: ${pendingImpulseItem.name} 💸`,
                date: getTodayLabel()
            });

            document.getElementById('impulseResultBox').classList.add('hidden');
            document.getElementById('impulseItemName').value = '';
            document.getElementById('impulseItemCost').value = '';
            pendingImpulseItem = null;

            saveState();
            playOopsSound();
            renderAll();
            showToast('Money spent! Remember to save up again for your big Wish List goals! 🐷', 'info');
        }

        // ==========================================
        // 6. UI RENDERING & VISUAL UPDATES
        // ==========================================
        function renderAll() {
            updateSoundUI();

            // 1. Update Balance & Totals
            document.getElementById('currentBalanceDisplay').textContent = formatMoney(appState.balance);
            document.getElementById('totalEarnedDisplay').textContent = formatMoney(appState.totalEarned);
            document.getElementById('totalSpentDisplay').textContent = formatMoney(appState.totalSpent);
            document.getElementById('starsCountBadge').textContent = `⭐ ${appState.smartChoices} Smart Choice${appState.smartChoices === 1 ? '' : 's'}`;

            // 2. Update Saver Badge Rank
            const badge = document.getElementById('saverBadge');
            if (appState.balance >= 100) {
                badge.textContent = '👑 Mega Money Master';
            } else if (appState.balance >= 50) {
                badge.textContent = '🚀 Super Star Saver';
            } else if (appState.balance >= 20) {
                badge.textContent = '🌟 Smart Coin Collector';
            } else {
                badge.textContent = '🌱 Rookie Saver';
            }

            // 3. Update Visual Piggy Jar Fill based on first goal (or $50 default target)
            const targetGoal = appState.goals.length > 0 ? appState.goals[0] : { price: 50, name: 'Super Goal' };
            const jarPercent = Math.min(100, Math.max(8, Math.round((appState.balance / targetGoal.price) * 100)));
            const realPercent = Math.min(100, Math.round((appState.balance / targetGoal.price) * 100));

            document.getElementById('jarFillBar').style.height = `${jarPercent}%`;
            document.getElementById('jarPercentLabel').textContent = `${realPercent}% to #1 Goal`;

            // 4. Update Kept vs Spent Ratio Bar
            const totalFlow = appState.balance + appState.totalSpent;
            let keptPct = 100;
            let spentPct = 0;
            if (totalFlow > 0) {
                keptPct = Math.round((appState.balance / totalFlow) * 100);
                spentPct = 100 - keptPct;
            }
            document.getElementById('keptRatioText').textContent = `${keptPct}%`;
            document.getElementById('spentRatioText').textContent = `${spentPct}%`;
            document.getElementById('keptRatioBar').style.width = `${keptPct}%`;

            const habitMsg = document.getElementById('habitMessage');
            if (keptPct >= 75) {
                habitMsg.textContent = 'Awesome job! You are keeping most of your money for big dreams! 🚀';
            } else if (keptPct >= 40) {
                habitMsg.textContent = 'Good balance! Try saving a little more before spending on small things! 💡';
            } else {
                habitMsg.textContent = 'Heads up! You are spending fast—let’s refill your piggy bank! 🐷';
            }

            // 5. Render Wish List Goals
            renderGoals();

            // 6. Render Transaction Log
            renderTransactions();
        }

        function renderGoals() {
            const grid = document.getElementById('goalsGrid');
            grid.innerHTML = '';

            if (appState.goals.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full bg-sunny-50 border-2 border-dashed border-sunny-400 rounded-3xl p-8 text-center">
                        <div class="text-4xl mb-2">🌈</div>
                        <p class="font-display font-bold text-lg text-slate-700">Your Wish List is empty!</p>
                        <p class="text-sm font-bold text-slate-500">Click "Add New Wish Item" above to pick something awesome to save up for!</p>
                    </div>
                `;
                return;
            }

            appState.goals.forEach((goal, index) => {
                const progress = Math.min(100, Math.round((appState.balance / goal.price) * 100));
                const canAfford = appState.balance >= goal.price;
                const amountLeft = Math.max(0, goal.price - appState.balance);

                const card = document.createElement('div');
                card.className = `rounded-3xl p-5 border-4 transition-all flex flex-col justify-between ${
                    canAfford
                        ? 'bg-mint-50 border-mint-400 shadow-lg'
                        : 'bg-slate-50 border-slate-200'
                }`;

                card.innerHTML = `
                    <div>
                        <div class="flex items-start justify-between gap-2 mb-3">
                            <div class="flex items-center gap-3">
                                <span class="text-4xl bg-white p-2.5 rounded-2xl shadow-sm border border-slate-200">${goal.emoji}</span>
                                <div>
                                    ${index === 0 ? '<span class="text-[10px] font-extrabold uppercase tracking-wider bg-sunny-300 text-slate-900 px-2 py-0.5 rounded-full">#1 Top Goal</span>' : ''}
                                    <h3 class="font-display font-bold text-lg text-slate-800 leading-tight">${escapeHtml(goal.name)}</h3>
                                    <p class="font-extrabold text-sky-600 text-base">Goal: ${formatMoney(goal.price)}</p>
                                </div>
                            </div>
                            <button onclick="deleteGoal(${goal.id})" title="Remove goal" class="text-slate-400 hover:text-coral-500 font-bold text-sm p-1">
                                ✖
                            </button>
                        </div>

                        <!-- Progress Bar -->
                        <div class="mb-3">
                            <div class="flex justify-between text-xs font-extrabold mb-1">
                                <span class="${canAfford ? 'text-mint-600' : 'text-slate-600'}">${progress}% Saved</span>
                                <span class="text-slate-500">${canAfford ? 'Ready to buy! 🎉' : `${formatMoney(amountLeft)} more needed`}</span>
                            </div>
                            <div class="w-full h-4 bg-white rounded-full overflow-hidden border-2 border-slate-200">
                                <div class="h-full transition-all duration-500 ${canAfford ? 'bg-mint-500' : 'bg-sky-400'}" style="width: ${progress}%"></div>
                            </div>
                        </div>
                    </div>

                    <button onclick="buyGoal(${goal.id})"
                        class="btn-3d w-full py-3 rounded-2xl font-display font-bold text-base mt-2 ${
                            canAfford
                                ? 'bg-mint-500 hover:bg-mint-600 text-white'
                                : 'bg-slate-200 hover:bg-slate-300 text-slate-600'
                        }">
                        ${canAfford ? '🎉 Buy It Now!' : `🔒 Keep Saving (${formatMoney(amountLeft)} left)`}
                    </button>
                `;
                grid.appendChild(card);
            });
        }

        function renderTransactions() {
            const list = document.getElementById('transactionList');
            list.innerHTML = '';

            if (appState.transactions.length === 0) {
                list.innerHTML = `<p class="text-sm font-bold text-slate-400 text-center py-6">No money moves yet! Add some coins to start!</p>`;
                return;
            }

            appState.transactions.forEach(tx => {
                const isSave = tx.type === 'save';
                const row = document.createElement('div');
                row.className = `flex items-center justify-between p-3 rounded-2xl border-2 ${
                    isSave ? 'bg-mint-50 border-mint-200' : 'bg-coral-50 border-coral-200'
                }`;

                row.innerHTML = `
                    <div class="flex items-center gap-2.5 min-w-0">
                        <span class="text-xl shrink-0">${isSave ? '🐷' : '🛍️'}</span>
                        <div class="truncate">
                            <p class="text-sm font-extrabold text-slate-800 truncate">${escapeHtml(tx.desc)}</p>
                            <p class="text-[11px] font-bold text-slate-400">${tx.date}</p>
                        </div>
                    </div>
                    <span class="font-display font-bold text-base shrink-0 ml-2 ${
                        isSave ? 'text-mint-600' : 'text-coral-500'
                    }">
                        ${isSave ? '+' : '-'}${formatMoney(tx.amount)}
                    </span>
                `;
                list.appendChild(row);
            });
        }

        // ==========================================
        // 7. HELPERS: TOASTS, CONFETTI, MODAL & XSS SAFETY
        // ==========================================
        function showToast(message, type = 'info') {
            const container = document.getElementById('toastContainer');
            const toast = document.createElement('div');

            const styles = {
                success: 'bg-mint-500 border-mint-600 text-white',
                warning: 'bg-sunny-400 border-sunny-500 text-slate-900',
                info: 'bg-sky-500 border-sky-600 text-white'
            };

            toast.className = `${styles[type] || styles.info} border-4 px-4 py-3 rounded-2xl shadow-xl font-extrabold text-sm pointer-events-auto transform transition-all duration-300 translate-y-2 opacity-0`;
            toast.textContent = message;

            container.appendChild(toast);
            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            });

            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 3800);
        }

        function launchConfetti() {
            if (typeof confetti === 'function') {
                confetti({
                    particleCount: 90,
                    spread: 70,
                    origin: { y: 0.6 }
                });
            }
        }

        function openResetModal() {
            document.getElementById('resetModal').classList.remove('hidden');
        }

        function closeResetModal() {
            document.getElementById('resetModal').classList.add('hidden');
        }

        function confirmResetApp() {
            appState = JSON.parse(JSON.stringify(defaultState));
            saveState();
            closeResetModal();
            renderAll();
            showToast('Piggy bank reset! Ready for a brand new savings adventure! 🐷', 'info');
        }

        function escapeHtml(str) {
            const div = document.createElement('div');
            div.textContent = str;
            return div.innerHTML;
        }

        // Initialize App on Load
        window.addEventListener('DOMContentLoaded', () => {
            renderAll();
        });
    </script>
</body>
</html>
