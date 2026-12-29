<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Тайный Санта — Новогодняя жеребьёвка</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Playfair Display -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;1,600&display=swap" rel="stylesheet">
    <!-- Canvas Confetti -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['"Playfair Display"', 'serif'],
                    },
                    colors: {
                        pine: {
                            950: '#041c17',
                            900: '#072a22',
                            800: '#0c3d32',
                            700: '#135244',
                        },
                        gold: {
                            300: '#f5dc99',
                            400: '#e8c264',
                            500: '#d4a33d',
                            600: '#b38224',
                        },
                        berry: {
                            600: '#9e1c2b',
                            700: '#7f1421',
                            800: '#630e19',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Плавные переходы и кастомные анимации */
        body {
            background: radial-gradient(circle at 50% 0%, #0f4c3e 0%, #072a22 50%, #041c17 100%);
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Стеклянные карточки */
        .glass-card {
            background: rgba(255, 255, 255, 0.06);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(232, 194, 100, 0.22);
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.35);
        }

        /* Золотой градиент для текста */
        .text-gold-gradient {
            background: linear-gradient(135deg, #f5dc99 0%, #d4a33d 50%, #f5dc99 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        /* Анимация появления карточки результата */
        @keyframes giftReveal {
            0% {
                opacity: 0;
                transform: scale(0.85) translateY(20px);
            }
            60% {
                transform: scale(1.03) translateY(-4px);
            }
            100% {
                opacity: 1;
                transform: scale(1) translateY(0);
            }
        }

        .animate-reveal {
            animation: giftReveal 0.65s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
        }

        /* Анимация покачивания подарка */
        @keyframes wiggle {
            0%, 100% { transform: rotate(-3deg); }
            50% { transform: rotate(3deg); }
        }

        .animate-wiggle {
            animation: wiggle 2.5s ease-in-out infinite;
        }

        /* Кастомный скроллбар */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(255, 255, 255, 0.05);
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(232, 194, 100, 0.4);
            border-radius: 9999px;
        }
    </style>
</head>
<body class="text-slate-100 antialiased relative selection:bg-gold-500 selection:text-pine-950">

    <!-- Фоновый холст со снегом -->
    <canvas id="snow-canvas" class="fixed inset-0 pointer-events-none z-0"></canvas>

    <!-- Контейнер уведомлений (вместо alert) -->
    <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

    <!-- Основной контент -->
    <div class="relative z-10 max-w-3xl mx-auto px-4 py-8 sm:py-12">
        
        <!-- Шапка -->
        <header class="text-center mb-8 sm:mb-10">
            <div class="inline-flex items-center justify-center w-16 h-16 rounded-2xl bg-gradient-to-br from-berry-600 to-berry-800 border border-gold-400/40 shadow-lg shadow-berry-800/40 mb-4 animate-wiggle">
                <svg class="w-9 h-9 text-gold-300" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 11.25v8.25a1.5 1.5 0 01-1.5 1.5H5.25a1.5 1.5 0 01-1.5-1.5v-8.25M12 4.875A2.625 2.625 0 109.375 7.5H12m0-2.625V7.5m0-2.625A2.625 2.625 0 1114.625 7.5H12m0 0V21m-8.625-9.75h18c.621 0 1.125-.504 1.125-1.125v-1.5c0-.621-.504-1.125-1.125-1.125h-18c-.621 0-1.125.504-1.125 1.125v1.5c0 .621.504 1.125 1.125 1.125z" />
                </svg>
            </div>
            <h1 class="font-serif text-4xl sm:text-5xl font-bold tracking-tight text-gold-gradient mb-2">
                Тайный Санта
            </h1>
            <p id="game-subtitle" class="text-emerald-100/80 text-sm sm:text-base max-w-md mx-auto">
                Узнайте, кому вы подарите праздничное чудо в этом году!
            </p>
            <div id="sync-badge" class="mt-3 inline-flex items-center gap-2 px-3 py-1 rounded-full bg-pine-800/80 border border-emerald-500/30 text-xs text-emerald-200/90">
                <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                <span id="sync-status-text">Готово к игре</span>
            </div>
        </header>

        <!-- Переключатель вкладок -->
        <nav class="glass-card rounded-2xl p-1.5 mb-8 flex gap-1.5 max-w-md mx-auto">
            <button id="tab-participant" onclick="switchTab('participant')" class="flex-1 py-2.5 px-3 rounded-xl text-sm font-semibold transition-all duration-200 flex items-center justify-center gap-2 bg-gradient-to-r from-gold-500 to-gold-400 text-pine-950 shadow-md">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 11.25v8.25a1.5 1.5 0 01-1.5 1.5H5.25a1.5 1.5 0 01-1.5-1.5v-8.25M12 4.875A2.625 2.625 0 109.375 7.5H12m0-2.625V7.5m0-2.625A2.625 2.625 0 1114.625 7.5H12" />
                </svg>
                <span>Узнать получателя</span>
            </button>
            <button id="tab-organizer" onclick="switchTab('organizer')" class="flex-1 py-2.5 px-3 rounded-xl text-sm font-semibold transition-all duration-200 flex items-center justify-center gap-2 text-emerald-100/80 hover:text-white hover:bg-white/5">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M10.343 3.94c.09-.542.56-.94 1.11-.94h1.093c.55 0 1.02.398 1.11.94l.149.894c.07.424.384.764.78.93.398.164.855.142 1.205-.108l.737-.527a1.125 1.125 0 011.45.12l.773.774c.39.389.44 1.002.12 1.45l-.527.737c-.25.35-.272.806-.107 1.204.165.397.505.71.93.78l.893.15c.543.09.94.56.94 1.109v1.094c0 .55-.397 1.02-.94 1.11l-.893.149c-.425.07-.765.383-.93.78-.165.398-.143.854.107 1.204l.527.738c.32.447.269 1.06-.12 1.45l-.774.773a1.125 1.125 0 01-1.449.12l-.738-.527c-.35-.25-.806-.272-1.203-.107-.397.165-.71.505-.781.929l-.149.894c-.09.542-.56.94-1.11.94h-1.094c-.55 0-1.019-.398-1.11-.94l-.148-.894c-.071-.424-.384-.764-.781-.93-.398-.164-.854-.142-1.204.108l-.738.527c-.447.32-1.06.269-1.45-.12l-.773-.774a1.125 1.125 0 01-.12-1.45l.527-.737c.25-.35.273-.806.108-1.204-.165-.397-.505-.71-.93-.78l-.894-.15c-.542-.09-.94-.56-.94-1.109v-1.094c0-.55.398-1.02.94-1.11l.894-.149c.424-.07.765-.383.93-.78.165-.398.143-.854-.107-1.204l-.527-.738a1.125 1.125 0 01.12-1.45l.773-.773a1.125 1.125 0 011.45-.12l.737.527c.35.25.807.272 1.204.107.397-.165.71-.505.78-.929l.15-.894z" />
                    <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                </svg>
                <span>Организатору</span>
            </button>
        </nav>

        <!-- ==================== ВКЛАДКА 1: УЧАСТНИК ==================== -->
        <main id="view-participant" class="space-y-6">
            
            <!-- Карточка ввода имени -->
            <section id="lookup-card" class="glass-card rounded-3xl p-6 sm:p-8">
                <div class="text-center mb-6">
                    <h2 class="font-serif text-2xl sm:text-3xl font-semibold text-white mb-2">Кто вы?</h2>
                    <p class="text-emerald-100/75 text-sm">
                        Введите своё имя или выберите из списка ниже. Чужие результаты остаются в тайне!
                    </p>
                </div>

                <!-- Если игра ещё не проведена -->
                <div id="no-game-warning" class="hidden text-center py-6">
                    <div class="w-16 h-16 mx-auto mb-4 rounded-full bg-white/10 flex items-center justify-center text-3xl">🎄</div>
                    <h3 class="text-lg font-semibold text-white mb-2">Жеребьёвка ещё не запущена</h3>
                    <p class="text-sm text-emerald-100/70 mb-6">Попросите организатора добавить участников и сгенерировать пары.</p>
                    <button onclick="switchTab('organizer')" class="px-6 py-3 rounded-xl bg-gradient-to-r from-gold-500 to-gold-400 text-pine-950 font-semibold hover:brightness-110 transition">
                        Перейти к настройке игры
                    </button>
                </div>

                <!-- Форма поиска -->
                <form id="lookup-form" onsubmit="handleLookup(event)" class="max-w-md mx-auto space-y-4">
                    <div class="relative">
                        <label for="participant-name-input" class="block text-xs font-medium text-gold-300 uppercase tracking-wider mb-1.5 ml-1">
                            Ваше имя
                        </label>
                        <input 
                            type="text" 
                            id="participant-name-input" 
                            list="participants-datalist"
                            autocomplete="off"
                            placeholder="Например: Анна"
                            class="w-full px-4 py-3.5 rounded-xl bg-pine-950/70 border border-gold-400/30 text-white placeholder-emerald-200/40 focus:outline-none focus:ring-2 focus:ring-gold-400 focus:border-transparent text-base transition"
                        >
                        <datalist id="participants-datalist"></datalist>
                    </div>

                    <div id="lookup-error" class="hidden px-4 py-3 rounded-xl bg-berry-800/70 border border-berry-600/60 text-red-100 text-sm flex items-start gap-2.5">
                        <svg class="w-5 h-5 shrink-0 text-red-300 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m9-.75a9 9 0 11-18 0 9 9 0 0118 0zm-9 3.75h.008v.008H12v-.008z" />
                        </svg>
                        <span id="lookup-error-text"></span>
                    </div>

                    <button 
                        type="submit" 
                        class="w-full py-4 px-6 rounded-xl bg-gradient-to-r from-berry-600 to-berry-700 hover:from-berry-500 hover:to-berry-600 border border-gold-400/40 text-white font-semibold text-base shadow-lg shadow-berry-900/50 transition-all duration-200 active:scale-[0.98] flex items-center justify-center gap-2"
                    >
                        <span>🎁</span>
                        <span>Узнать, кому я дарю!</span>
                    </button>
                </form>

                <!-- Подсказка с демо-именами -->
                <div id="demo-hint" class="hidden mt-6 pt-5 border-t border-white/10 text-center">
                    <p class="text-xs text-emerald-200/60 mb-2">
                        Сейчас загружена демонстрационная игра. Попробуйте ввести:
                    </p>
                    <div id="demo-chips" class="flex flex-wrap justify-center gap-1.5"></div>
                </div>
            </section>

            <!-- Карточка с результатом (скрыта по умолчанию) -->
            <section id="result-card" class="hidden glass-card rounded-3xl p-6 sm:p-8 text-center relative overflow-hidden">
                <!-- Декоративное сияние -->
                <div class="absolute -top-20 -right-20 w-48 h-48 bg-gold-400/15 rounded-full blur-3xl pointer-events-none"></div>
                <div class="absolute -bottom-20 -left-20 w-48 h-48 bg-berry-600/20 rounded-full blur-3xl pointer-events-none"></div>

                <div class="relative z-10 animate-reveal">
                    <p class="text-xs uppercase tracking-[0.2em] text-gold-300 font-semibold mb-2">
                        С наступающим Новым годом!
                    </p>
                    <p class="text-emerald-100/85 text-sm sm:text-base mb-5">
                        <span id="result-giver-name" class="font-semibold text-white"></span>, в этом году вы становитесь Тайным Сантой для:
                    </p>

                    <!-- Конверт / имя получателя -->
                    <div class="my-6 py-8 px-6 rounded-2xl bg-gradient-to-br from-pine-900/90 to-pine-950/90 border-2 border-gold-400/50 shadow-inner">
                        <div class="text-4xl mb-2">🎅✨</div>
                        <div id="result-receiver-name" class="font-serif text-3xl sm:text-4xl font-bold text-gold-gradient break-words">
                            —
                        </div>
                    </div>

                    <!-- Пожелания / вишлист получателя -->
                    <div id="result-wishlist-box" class="hidden max-w-md mx-auto mb-6 p-4 rounded-xl bg-white/5 border border-emerald-400/20 text-left">
                        <div class="flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-gold-300 mb-1.5">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 8.25c0-2.485-2.099-4.5-4.688-4.5-1.935 0-3.597 1.126-4.312 2.733-.715-1.607-2.377-2.733-4.313-2.733C5.1 3.75 3 5.765 3 8.25c0 7.22 9 12 9 12s9-4.78 9-12z" />
                            </svg>
                            Пожелания к подарку
                        </div>
                        <p id="result-wishlist-text" class="text-sm text-emerald-50/90 leading-relaxed whitespace-pre-line"></p>
                    </div>

                    <p class="text-xs text-emerald-200/60 mb-6">
                        🤫 Не забудьте сохранить имя в тайне и нажать кнопку ниже, если передаёте устройство другому.
                    </p>

                    <button 
                        onclick="hideResult()" 
                        class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-white/10 hover:bg-white/20 border border-white/20 text-white font-semibold text-sm transition active:scale-95"
                    >
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M3.98 8.223A10.477 10.477 0 001.934 12C3.226 16.338 7.244 19.5 12 19.5c.993 0 1.953-.138 2.863-.395M6.228 6.228A10.45 10.45 0 0112 4.5c4.756 0 8.773 3.162 10.065 7.498a10.523 10.523 0 01-4.293 5.774M6.228 6.228L3 3m3.228 3.228l3.65 3.65m7.894 7.894L21 21m-3.228-3.228l-3.65-3.65m0 0a3 3 0 10-4.243-4.243m4.242 4.242L9.88 9.88" />
                        </svg>
                        <span>Скрыть результат</span>
                    </button>
                </div>
            </section>
        </main>

        <!-- ==================== ВКЛАДКА 2: ОРГАНИЗАТОРУ ==================== -->
        <main id="view-organizer" class="hidden space-y-6">

            <!-- Настройки игры -->
            <section class="glass-card rounded-3xl p-6 sm:p-8 space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 border-b border-white/10 pb-4">
                    <div>
                        <h2 class="font-serif text-2xl font-semibold text-white">Настройка игры</h2>
                        <p class="text-xs sm:text-sm text-emerald-100/70">Добавьте участников и запустите честную жеребьёвку</p>
                    </div>
                    <span id="participant-count-badge" class="self-start sm:self-auto px-3 py-1 rounded-full bg-gold-500/20 border border-gold-400/30 text-gold-300 text-xs font-semibold">
                        Участников: 0
                    </span>
                </div>

                <!-- Название события -->
                <div>
                    <label for="event-title-input" class="block text-xs font-medium text-gold-300 uppercase tracking-wider mb-1.5">
                        Название праздника / группы (необязательно)
                    </label>
                    <input 
                        type="text" 
                        id="event-title-input" 
                        placeholder="Например: Новый год в офисе или Семья Ивановых"
                        class="w-full px-4 py-2.5 rounded-xl bg-pine-950/60 border border-white/15 text-white placeholder-emerald-200/40 focus:outline-none focus:ring-2 focus:ring-gold-400 text-sm"
                    >
                </div>

                <!-- Форма добавления участника -->
                <form onsubmit="addParticipant(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-3 p-4 rounded-2xl bg-pine-950/40 border border-white/10">
                    <div class="sm:col-span-5">
                        <input 
                            type="text" 
                            id="new-name-input" 
                            placeholder="Имя участника *" 
                            required
                            class="w-full px-3.5 py-2.5 rounded-xl bg-pine-950/80 border border-white/15 text-white placeholder-emerald-200/40 focus:outline-none focus:ring-2 focus:ring-gold-400 text-sm"
                        >
                    </div>
                    <div class="sm:col-span-5">
                        <input 
                            type="text" 
                            id="new-wishlist-input" 
                            placeholder="Пожелания / вишлист (необязательно)" 
                            class="w-full px-3.5 py-2.5 rounded-xl bg-pine-950/80 border border-white/15 text-white placeholder-emerald-200/40 focus:outline-none focus:ring-2 focus:ring-gold-400 text-sm"
                        >
                    </div>
                    <div class="sm:col-span-2">
                        <button type="submit" class="w-full h-full py-2.5 px-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-sm transition flex items-center justify-center gap-1">
                            <span>+ Добавить</span>
                        </button>
                    </div>
                </form>

                <!-- Список участников -->
                <div id="participants-list" class="space-y-2 max-h-80 overflow-y-auto pr-1"></div>

                <!-- Кнопки генерации -->
                <div class="pt-4 border-t border-white/10 flex flex-col sm:flex-row gap-3">
                    <button 
                        onclick="generatePairs()" 
                        class="flex-1 py-3.5 px-5 rounded-xl bg-gradient-to-r from-gold-500 to-gold-400 hover:brightness-110 text-pine-950 font-bold text-sm sm:text-base shadow-lg shadow-gold-500/20 transition active:scale-[0.98] flex items-center justify-center gap-2"
                    >
                        <span>✨</span>
                        <span>Сгенерировать пары</span>
                    </button>
                    <button 
                        onclick="openConfirmReset()" 
                        class="py-3.5 px-5 rounded-xl bg-white/5 hover:bg-berry-800/60 border border-white/15 hover:border-berry-600/60 text-emerald-100 hover:text-white font-medium text-sm transition"
                    >
                        Очистить всё
                    </button>
                </div>
            </section>

            <!-- Поделиться ссылкой и облако -->
            <section id="share-section" class="hidden glass-card rounded-3xl p-6 sm:p-8 space-y-4">
                <h3 class="font-serif text-xl font-semibold text-white flex items-center gap-2">
                    <span>🔗</span>
                    <span>Поделиться игрой с участниками</span>
                </h3>
                <p class="text-xs sm:text-sm text-emerald-100/75">
                    Отправьте эту ссылку в общий чат — каждый участник откроет её на своём телефоне, введёт своё имя и узнает, кому дарить подарок.
                </p>

                <div class="flex flex-col sm:flex-row gap-2">
                    <input 
                        type="text" 
                        id="share-link-input" 
                        readonly 
                        class="flex-1 px-3.5 py-2.5 rounded-xl bg-pine-950/70 border border-gold-400/30 text-emerald-100 text-xs font-mono focus:outline-none"
                    >
                    <button 
                        onclick="copyShareLink()" 
                        class="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-sm transition shrink-0 flex items-center justify-center gap-2"
                    >
                        <span>Копировать ссылку</span>
                    </button>
                </div>
            </section>

            <!-- Защищённый просмотр всех пар (для организатора) -->
            <section id="spoiler-section" class="hidden glass-card rounded-3xl p-6 sm:p-8 space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
                    <div>
                        <h3 class="font-serif text-xl font-semibold text-white">Список всех пар</h3>
                        <p class="text-xs text-emerald-100/65">Скрыто, чтобы вы случайно не заспойлерили свой результат</p>
                    </div>
                    <button 
                        id="toggle-pairs-btn" 
                        onclick="toggleAllPairs()" 
                        class="px-4 py-2 rounded-xl bg-white/10 hover:bg-white/20 border border-white/20 text-white text-xs sm:text-sm font-semibold transition"
                    >
                        Показать все пары
                    </button>
                </div>

                <div id="all-pairs-container" class="hidden grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-2"></div>
            </section>
        </main>

        <!-- Подвал -->
        <footer class="mt-10 text-center text-xs text-emerald-200/40">
            Сделано с новогодним настроением ❄️
        </footer>
    </div>

    <!-- Модальное окно подтверждения сброса (вместо confirm) -->
    <div id="confirm-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-black/70 backdrop-blur-sm px-4">
        <div class="glass-card rounded-2xl p-6 max-w-sm w-full text-center space-y-4 bg-pine-900">
            <h3 class="font-serif text-xl font-semibold text-white">Сбросить игру?</h3>
            <p class="text-sm text-emerald-100/80">
                Список участников и текущая жеребьёвка будут очищены.
            </p>
            <div class="flex gap-3 pt-2">
                <button onclick="closeConfirmReset()" class="flex-1 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-white text-sm font-semibold transition">
                    Отмена
                </button>
                <button onclick="confirmReset()" class="flex-1 py-2.5 rounded-xl bg-berry-600 hover:bg-berry-500 text-white text-sm font-semibold transition">
                    Сбросить
                </button>
            </div>
        </div>
    </div>

    <!-- Основная логика приложения (с поддержкой Firebase Firestore + URL hash) -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, getDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // ==========================================
        // СОСТОЯНИЕ ПРИЛОЖЕНИЯ
        // ==========================================
        const state = {
            title: 'Новогодний Тайный Санта',
            participants: [], // [{ id, name, wishlist }]
            pairs: {},        // { giverId: receiverId }
            isDemo: false,
            gameId: 'default-game',
            showAllPairs: false,
            db: null,
            user: null,
            appId: typeof __app_id !== 'undefined' ? __app_id : 'secret-santa-app'
        };

        // Демонстрационная игра при первом открытии
        const DEMO_PARTICIPANTS = [
            { id: 'd1', name: 'Анна', wishlist: 'Ароматическая свеча с запахом хвои, травяной чай или красивая кружка' },
            { id: 'd2', name: 'Дмитрий', wishlist: 'Хороший молотый кофе, тёплые шерстяные носки' },
            { id: 'd3', name: 'Елена', wishlist: 'Книга по саморазвитию или набор уходовой косметики' },
            { id: 'd4', name: 'Максим', wishlist: 'Настольная игра, термос или вкусный горький шоколад' },
            { id: 'd5', name: 'Ольга', wishlist: 'Стильный ежедневник на новый год и гелевые ручки' }
        ];

        // ==========================================
        // ИНИЦИАЛИЗАЦИЯ FIREBASE
        // ==========================================
        async function initFirebase() {
            try {
                if (typeof __firebase_config === 'undefined') {
                    updateSyncBadge('Локальный режим (ссылка)', 'emerald');
                    return;
                }
                const firebaseConfig = JSON.parse(__firebase_config);
                const app = initializeApp(firebaseConfig);
                const auth = getAuth(app);
                state.db = getFirestore(app);

                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    const cred = await signInWithCustomToken(auth, __initial_auth_token);
                    state.user = cred.user;
                } else {
                    const cred = await signInAnonymously(auth);
                    state.user = cred.user;
                }
                updateSyncBadge('Облако подключено', 'emerald');
            } catch (err) {
                console.error('Ошибка Firebase:', err);
                updateSyncBadge('Режим обмена ссылкой', 'gold');
            }
        }

        function updateSyncBadge(text, color = 'emerald') {
            const label = document.getElementById('sync-status-text');
            if (label) label.textContent = text;
        }

        // Сохранение игры в Firestore
        async function saveToFirestore() {
            if (!state.db || !state.user) return false;
            try {
                const gameRef = doc(state.db, 'artifacts', state.appId, 'public', 'data', 'santa_games', state.gameId);
                await setDoc(gameRef, {
                    title: state.title,
                    participants: state.participants,
                    pairs: state.pairs,
                    updatedAt: Date.now()
                });
                updateSyncBadge('Сохранено в облако', 'emerald');
                return true;
            } catch (err) {
                console.error('Ошибка сохранения в Firestore:', err);
                return false;
            }
        }

        // Загрузка игры из Firestore по ID
        async function loadFromFirestore(gameId) {
            if (!state.db || !state.user) return false;
            try {
                const gameRef = doc(state.db, 'artifacts', state.appId, 'public', 'data', 'santa_games', gameId);
                const snap = await getDoc(gameRef);
                if (snap.exists()) {
                    const data = snap.data();
                    state.title = data.title || 'Тайный Санта';
                    state.participants = data.participants || [];
                    state.pairs = data.pairs || {};
                    state.isDemo = false;
                    state.gameId = gameId;
                    return true;
                }
            } catch (err) {
                console.error('Ошибка загрузки из Firestore:', err);
            }
            return false;
        }

        // ==========================================
        // КОДИРОВАНИЕ / ДЕКОДИРОВАНИЕ В URL HASH
        // ==========================================
        function encodeStateToHash() {
            try {
                const payload = JSON.stringify({
                    t: state.title,
                    p: state.participants,
                    m: state.pairs,
                    g: state.gameId
                });
                // Безопасное Base64 для кириллицы (UTF-8)
                const base64 = btoa(unescape(encodeURIComponent(payload)));
                return `${window.location.origin}${window.location.pathname}#data=${base64}`;
            } catch (err) {
                return window.location.href;
            }
        }

        function loadFromHash() {
            const hash = window.location.hash;
            if (!hash || !hash.includes('#data=')) return false;
            try {
                const base64 = hash.split('#data=')[1];
                const json = decodeURIComponent(escape(atob(base64)));
                const data = JSON.parse(json);
                if (data && Array.isArray(data.p) && data.m) {
                    state.title = data.t || 'Тайный Санта';
                    state.participants = data.p;
                    state.pairs = data.m;
                    state.gameId = data.g || 'shared-game';
                    state.isDemo = false;
                    return true;
                }
            } catch (err) {
                console.error('Не удалось прочитать ссылку игры:', err);
            }
            return false;
        }

        // ==========================================
        // АЛГОРИТМ ЖЕРЕБЬЁВКИ (DERANGEMENT)
        // ==========================================
        // Гарантирует, что никто не выпадет сам себе
        function generateDerangement(items) {
            const ids = items.map(i => i.id);
            const n = ids.length;
            if (n < 2) return {};

            let shuffled = [...ids];
            let valid = false;
            let attempts = 0;

            while (!valid && attempts < 200) {
                attempts++;
                // Тасование Фишера — Йетса
                for (let i = n - 1; i > 0; i--) {
                    const j = Math.floor(Math.random() * (i + 1));
                    [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
                }
                valid = shuffled.every((id, idx) => id !== ids[idx]);
            }

            // Гарантированный фолбэк со сдвигом (если вдруг не сошлось)
            if (!valid) {
                shuffled = [...ids.slice(1), ids[0]];
            }

            const result = {};
            for (let i = 0; i < n; i++) {
                result[ids[i]] = shuffled[i];
            }
            return result;
        }

        // ==========================================
        // UI ФУНКЦИИ И ОБРАБОТЧИКИ
        // ==========================================
        function normalizeName(str) {
            return (str || '').trim().toLowerCase().replace(/\s+/g, ' ');
        }

        function showToast(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const colors = type === 'error'
                ? 'bg-berry-800/95 border-berry-500/60 text-red-100'
                : 'bg-pine-800/95 border-gold-400/50 text-gold-100';

            toast.className = `pointer-events-auto px-4 py-3 rounded-xl border shadow-xl text-sm font-medium backdrop-blur-md transition-all duration-300 translate-x-4 opacity-0 ${colors}`;
            toast.textContent = message;
            container.appendChild(toast);

            requestAnimationFrame(() => {
                toast.classList.remove('translate-x-4', 'opacity-0');
            });

            setTimeout(() => {
                toast.classList.add('translate-x-4', 'opacity-0');
                setTimeout(() => toast.remove(), 300);
            }, 3200);
        }

        window.switchTab = function(tab) {
            const viewP = document.getElementById('view-participant');
            const viewO = document.getElementById('view-organizer');
            const btnP = document.getElementById('tab-participant');
            const btnO = document.getElementById('tab-organizer');

            const activeClasses = 'flex-1 py-2.5 px-3 rounded-xl text-sm font-semibold transition-all duration-200 flex items-center justify-center gap-2 bg-gradient-to-r from-gold-500 to-gold-400 text-pine-950 shadow-md';
            const inactiveClasses = 'flex-1 py-2.5 px-3 rounded-xl text-sm font-semibold transition-all duration-200 flex items-center justify-center gap-2 text-emerald-100/80 hover:text-white hover:bg-white/5';

            if (tab === 'participant') {
                viewP.classList.remove('hidden');
                viewO.classList.add('hidden');
                btnP.className = activeClasses;
                btnO.className = inactiveClasses;
            } else {
                viewP.classList.add('hidden');
                viewO.classList.remove('hidden');
                btnO.className = activeClasses;
                btnP.className = inactiveClasses;
                renderOrganizerUI();
            }
        };

        window.handleLookup = function(e) {
            e.preventDefault();
            const input = document.getElementById('participant-name-input');
            const errorBox = document.getElementById('lookup-error');
            const errorText = document.getElementById('lookup-error-text');
            const query = normalizeName(input.value);

            errorBox.classList.add('hidden');

            if (!query) {
                errorText.textContent = 'Пожалуйста, введите ваше имя.';
                errorBox.classList.remove('hidden');
                return;
            }

            const giver = state.participants.find(p => normalizeName(p.name) === query);
            if (!giver) {
                errorText.textContent = `Участник «${input.value.trim()}» не найден в списке. Проверьте написание или обратитесь к организатору.`;
                errorBox.classList.remove('hidden');
                return;
            }

            const receiverId = state.pairs[giver.id];
            const receiver = state.participants.find(p => p.id === receiverId);

            if (!receiver) {
                errorText.textContent = 'Для вас ещё не назначен получатель. Попросите организатора перезапустить жеребьёвку.';
                errorBox.classList.remove('hidden');
                return;
            }

            // Показываем результат
            document.getElementById('result-giver-name').textContent = giver.name;
            document.getElementById('result-receiver-name').textContent = receiver.name;

            const wishBox = document.getElementById('result-wishlist-box');
            const wishText = document.getElementById('result-wishlist-text');
            if (receiver.wishlist && receiver.wishlist.trim()) {
                wishText.textContent = receiver.wishlist.trim();
                wishBox.classList.remove('hidden');
            } else {
                wishBox.classList.add('hidden');
            }

            document.getElementById('lookup-card').classList.add('hidden');
            document.getElementById('result-card').classList.remove('hidden');

            // Праздничное конфетти
            if (typeof confetti === 'function') {
                confetti({
                    particleCount: 90,
                    spread: 75,
                    origin: { y: 0.6 },
                    colors: ['#e8c264', '#f5dc99', '#9e1c2b', '#10b981', '#ffffff']
                });
            }
        };

        window.hideResult = function() {
            document.getElementById('result-card').classList.add('hidden');
            document.getElementById('lookup-card').classList.remove('hidden');
            document.getElementById('participant-name-input').value = '';
        };

        window.addParticipant = function(e) {
            e.preventDefault();
            const nameInput = document.getElementById('new-name-input');
            const wishInput = document.getElementById('new-wishlist-input');
            const name = nameInput.value.trim();
            const wishlist = wishInput.value.trim();

            if (!name) return;

            // Проверка на дубликат имени
            const exists = state.participants.some(p => normalizeName(p.name) === normalizeName(name));
            if (exists) {
                showToast(`Участник «${name}» уже есть в списке`, 'error');
                return;
            }

            state.participants.push({
                id: 'p_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
                name,
                wishlist
            });

            state.isDemo = false;
            nameInput.value = '';
            wishInput.value = '';
            nameInput.focus();

            renderOrganizerUI();
            renderParticipantUI();
            showToast(`Добавлен участник: ${name}`);
        };

        window.removeParticipant = function(id) {
            state.participants = state.participants.filter(p => p.id !== id);
            if (state.pairs[id]) {
                state.pairs = {};
            }
            renderOrganizerUI();
            renderParticipantUI();
        };

        window.generatePairs = async function() {
            if (state.participants.length < 2) {
                showToast('Добавьте хотя бы 2 участников для жеребьёвки!', 'error');
                return;
            }

            const titleInput = document.getElementById('event-title-input');
            state.title = titleInput.value.trim() || 'Новогодний Тайный Санта';
            state.pairs = generateDerangement(state.participants);
            state.isDemo = false;
            state.showAllPairs = false;
            state.gameId = 'santa_' + Date.now().toString(36);

            // Обновляем ссылку и пытаемся сохранить в Firebase
            const shareUrl = encodeStateToHash();
            document.getElementById('share-link-input').value = shareUrl;
            window.history.replaceState(null, '', shareUrl);

            await saveToFirestore();

            renderOrganizerUI();
            renderParticipantUI();
            showToast('Пары успешно сгенерированы! Поделитесь ссылкой с участниками.');
        };

        window.copyShareLink = function() {
            const input = document.getElementById('share-link-input');
            input.select();
            input.setSelectionRange(0, 99999);
            try {
                document.execCommand('copy');
                showToast('Ссылка скопирована! Отправьте её в общий чат.');
            } catch (err) {
                showToast('Выделите и скопируйте ссылку вручную', 'error');
            }
        };

        window.toggleAllPairs = function() {
            state.showAllPairs = !state.showAllPairs;
            const container = document.getElementById('all-pairs-container');
            const btn = document.getElementById('toggle-pairs-btn');

            if (state.showAllPairs) {
                container.classList.remove('hidden');
                btn.textContent = 'Скрыть пары';
                renderAllPairs();
            } else {
                container.classList.add('hidden');
                btn.textContent = 'Показать все пары';
            }
        };

        window.openConfirmReset = function() {
            document.getElementById('confirm-modal').classList.remove('hidden');
        };

        window.closeConfirmReset = function() {
            document.getElementById('confirm-modal').classList.add('hidden');
        };

        window.confirmReset = function() {
            state.participants = [];
            state.pairs = {};
            state.isDemo = false;
            state.showAllPairs = false;
            window.history.replaceState(null, '', window.location.pathname);
            closeConfirmReset();
            renderOrganizerUI();
            renderParticipantUI();
            showToast('Игра сброшена. Можете добавить новых участников.');
        };

        window.fillDemoName = function(name) {
            document.getElementById('participant-name-input').value = name;
            document.getElementById('lookup-error').classList.add('hidden');
        };

        // ==========================================
        // РЕНДЕРИНГ ИНТЕРФЕЙСА
        // ==========================================
        function renderParticipantUI() {
            const hasGame = state.participants.length >= 2 && Object.keys(state.pairs).length >= 2;
            const warning = document.getElementById('no-game-warning');
            const form = document.getElementById('lookup-form');
            const datalist = document.getElementById('participants-datalist');
            const subtitle = document.getElementById('game-subtitle');
            const demoHint = document.getElementById('demo-hint');
            const demoChips = document.getElementById('demo-chips');

            subtitle.textContent = state.title
                ? `${state.title} — узнайте, кому вы подарите праздничное чудо!`
                : 'Узнайте, кому вы подарите праздничное чудо в этом году!';

            if (!hasGame) {
                warning.classList.remove('hidden');
                form.classList.add('hidden');
                demoHint.classList.add('hidden');
                return;
            }

            warning.classList.add('hidden');
            form.classList.remove('hidden');

            // Подсказки для автодополнения
            datalist.innerHTML = '';
            state.participants.forEach(p => {
                const opt = document.createElement('option');
                opt.value = p.name;
                datalist.appendChild(opt);
            });

            if (state.isDemo) {
                demoHint.classList.remove('hidden');
                demoChips.innerHTML = '';
                state.participants.forEach(p => {
                    const chip = document.createElement('button');
                    chip.type = 'button';
                    chip.className = 'px-2.5 py-1 rounded-lg bg-white/10 hover:bg-gold-500/30 border border-white/15 text-xs text-emerald-100 transition';
                    chip.textContent = p.name;
                    chip.onclick = () => window.fillDemoName(p.name);
                    demoChips.appendChild(chip);
                });
            } else {
                demoHint.classList.add('hidden');
            }
        }

        function renderOrganizerUI() {
            document.getElementById('event-title-input').value = state.title || '';
            document.getElementById('participant-count-badge').textContent = `Участников: ${state.participants.length}`;

            const listEl = document.getElementById('participants-list');
            listEl.innerHTML = '';

            if (state.participants.length === 0) {
                listEl.innerHTML = `<div class="text-center py-6 text-sm text-emerald-200/50">Список пуст. Добавьте первого участника выше 👆</div>`;
            } else {
                state.participants.forEach((p, index) => {
                    const row = document.createElement('div');
                    row.className = 'flex items-start sm:items-center justify-between gap-3 p-3 rounded-xl bg-white/5 border border-white/10';
                    row.innerHTML = `
                        <div class="min-w-0 flex-1">
                            <div class="flex items-center gap-2">
                                <span class="w-6 h-6 rounded-full bg-gold-500/20 text-gold-300 text-xs font-bold flex items-center justify-center shrink-0">${index + 1}</span>
                                <span class="font-semibold text-white text-sm truncate">${escapeHtml(p.name)}</span>
                            </div>
                            ${p.wishlist ? `<p class="text-xs text-emerald-100/70 mt-1 ml-8 break-words">🎁 ${escapeHtml(p.wishlist)}</p>` : ''}
                        </div>
                        <button onclick="removeParticipant('${p.id}')" title="Удалить" class="p-1.5 rounded-lg text-emerald-200/50 hover:text-red-300 hover:bg-white/10 transition shrink-0">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                            </svg>
                        </button>
                    `;
                    listEl.appendChild(row);
                });
            }

            const hasPairs = Object.keys(state.pairs).length >= 2 && state.participants.length >= 2;
            const shareSec = document.getElementById('share-section');
            const spoilerSec = document.getElementById('spoiler-section');

            if (hasPairs) {
                shareSec.classList.remove('hidden');
                spoilerSec.classList.remove('hidden');
                document.getElementById('share-link-input').value = encodeStateToHash();
            } else {
                shareSec.classList.add('hidden');
                spoilerSec.classList.add('hidden');
            }
        }

        function renderAllPairs() {
            const container = document.getElementById('all-pairs-container');
            container.innerHTML = '';
            state.participants.forEach(giver => {
                const receiver = state.participants.find(p => p.id === state.pairs[giver.id]);
                if (!receiver) return;
                const card = document.createElement('div');
                card.className = 'flex items-center justify-between gap-2 px-4 py-2.5 rounded-xl bg-pine-950/70 border border-gold-400/20 text-sm';
                card.innerHTML = `
                    <span class="font-medium text-white truncate">${escapeHtml(giver.name)}</span>
                    <span class="text-gold-400 shrink-0">→</span>
                    <span class="font-semibold text-gold-300 truncate">${escapeHtml(receiver.name)}</span>
                `;
                container.appendChild(card);
            });
        }

        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }

        // ==========================================
        // АНИМАЦИЯ ПАДАЮЩЕГО СНЕГА (CANVAS)
        // ==========================================
        function startSnowAnimation() {
            const canvas = document.getElementById('snow-canvas');
            const ctx = canvas.getContext('2d');
            let width = window.innerWidth;
            let height = window.innerHeight;
            canvas.width = width;
            canvas.height = height;

            const flakesCount = Math.min(80, Math.floor(width / 16));
            const flakes = Array.from({ length: flakesCount }, () => ({
                x: Math.random() * width,
                y: Math.random() * height,
                r: Math.random() * 2.5 + 1,
                speedY: Math.random() * 0.8 + 0.35,
                speedX: Math.random() * 0.4 - 0.2,
                opacity: Math.random() * 0.55 + 0.2
            }));

            window.addEventListener('resize', () => {
                width = window.innerWidth;
                height = window.innerHeight;
                canvas.width = width;
                canvas.height = height;
            });

            function draw() {
                ctx.clearRect(0, 0, width, height);
                flakes.forEach(f => {
                    ctx.beginPath();
                    ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
                    ctx.fillStyle = `rgba(255, 250, 235, ${f.opacity})`;
                    ctx.fill();

                    f.y += f.speedY;
                    f.x += f.speedX;

                    if (f.y > height) {
                        f.y = -5;
                        f.x = Math.random() * width;
                    }
                    if (f.x > width) f.x = 0;
                    if (f.x < 0) f.x = width;
                });
                requestAnimationFrame(draw);
            }
            draw();
        }

        // ==========================================
        // СТАРТ ПРИЛОЖЕНИЯ
        // ==========================================
        async function bootstrap() {
            startSnowAnimation();
            await initFirebase();

            // 1. Сначала пробуем загрузить из URL hash
            const loadedFromHash = loadFromHash();

            // 2. Если в ссылке нет данных — пробуем загрузить демо-игру
            if (!loadedFromHash) {
                state.participants = [...DEMO_PARTICIPANTS];
                state.pairs = generateDerangement(state.participants);
                state.isDemo = true;
            }

            renderParticipantUI();
            renderOrganizerUI();
        }

        window.addEventListener('DOMContentLoaded', bootstrap);
    </script>
</body>
</html>
