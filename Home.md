```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Филиппова Алла Ивановна | Сольфеджио</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/fontsource@latest/fonts.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Lato:wght@300;400;700&display=swap');

        body {
            font-family: 'Lato', sans-serif;
            scroll-behavior: smooth;
        }

        h1, h2, h3, h4 {
            font-family: 'Playfair Display', serif;
        }

        .music-note {
            position: absolute;
            opacity: 0.1;
            z-index: -1;
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {
            0% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(10deg); }
            100% { transform: translateY(0px) rotate(0deg); }
        }

        .fade-in {
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 0.6s ease-out, transform 0.6s ease-out;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f1f1;
        }
        ::-webkit-scrollbar-thumb {
            background: #d97706; 
            border-radius: 4px;
        }
    </style>
</head>
<body class="bg-stone-50 text-slate-800 antialiased overflow-x-hidden">

    <!-- Navigation -->
    <nav class="fixed w-full bg-white/90 backdrop-blur-md shadow-sm z-50 transition-all duration-300" id="navbar">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <div class="flex-shrink-0 flex items-center gap-2">
                    <span class="text-amber-600 text-3xl">𝄞</span>
                    <span class="font-bold text-xl tracking-wide text-slate-900">Алла Филиппова</span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#home" class="text-slate-600 hover:text-amber-600 transition-colors font-medium">Главная</a>
                    <a href="#schedule" class="text-slate-600 hover:text-amber-600 transition-colors font-medium">Расписание</a>
                    <a href="#news" class="text-slate-600 hover:text-amber-600 transition-colors font-medium">Новости</a>
                    <a href="#gallery" class="text-slate-600 hover:text-amber-600 transition-colors font-medium">Галерея</a>
                    <a href="#reviews" class="text-slate-600 hover:text-amber-600 transition-colors font-medium">Отзывы</a>
                </div>
                <!-- Mobile menu button placeholder -->
                <div class="md:hidden flex items-center">
                    <button class="text-slate-600 hover:text-slate-900 focus:outline-none">
                        <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="relative pt-32 pb-20 lg:pt-48 lg:pb-32 overflow-hidden">
        <div class="absolute top-0 left-0 w-full h-full bg-gradient-to-br from-stone-100 to-amber-50 -z-20"></div>
        
        <!-- Decorative Notes -->
        <div class="music-note text-9xl top-20 left-10 text-amber-200">♪</div>
        <div class="music-note text-8xl bottom-20 right-10 text-amber-200" style="animation-delay: 2s;"></div>
        <div class="music-note text-7xl top-1/2 right-1/4 text-amber-200" style="animation-delay: 4s;">♩</div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                <div class="fade-in">
                    <h2 class="text-amber-600 font-semibold tracking-wider uppercase mb-2">Преподаватель Сольфеджио</h2>
                    <h1 class="text-5xl lg:text-7xl font-bold text-slate-900 mb-6 leading-tight">
                        Мир музыки <br>начинается здесь
                    </h1>
                    <p class="text-xl text-slate-600 mb-8 leading-relaxed">
                        Добро пожаловать на страницу преподавателя Советской детской школы искусств. 
                        Откройте для себя гармонию, ритм и красоту музыкальной грамоты вместе с Аллой Ивановной.
                    </p>
                    <div class="flex flex-wrap gap-4">
                        <a href="#schedule" class="px-8 py-4 bg-amber-600 text-white rounded-full font-semibold shadow-lg hover:bg-amber-700 transition-transform hover:-translate-y-1">
                            Смотреть расписание
                        </a>
                        <a href="#contact" class="px-8 py-4 bg-white text-amber-600 border border-amber-200 rounded-full font-semibold shadow-sm hover:bg-amber-50 transition-colors">
                            Связаться
                        </a>
                    </div>
                </div>
                <div class="relative fade-in delay-200">
                    <div class="aspect-[4/5] rounded-2xl overflow-hidden shadow-2xl relative group">
                        <img src="https://image.qwenlm.ai/public_source/4f9e0284-1207-49cf-8d4f-38a9ef526c7b/17f0a2d90-638c-45a2-8996-63b93437251c.png" alt="Клавиши фортепиано" class="object-cover w-full h-full transition-transform duration-700 group-hover:scale-105">
                        <div class="absolute inset-0 bg-gradient-to-t from-black/40 to-transparent"></div>
                        <div class="absolute bottom-6 left-6 text-white">
                            <p class="font-playfair text-2xl italic">Советская ДШИ</p>
                            <p class="text-sm opacity-90">Класс сольфеджио</p>
                        </div>
                    </div>
                    <!-- Floating Card -->
                    <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xl shadow-xl max-w-xs hidden md:block animate-bounce" style="animation-duration: 3s;">
                        <div class="flex items-center gap-3 mb-2">
                            <div class="w-3 h-3 bg-green-500 rounded-full"></div>
                            <span class="text-sm font-bold text-slate-500">Сейчас идет набор</span>
                        </div>
                        <p class="text-slate-800 font-medium">В подготовительные классы 2026/2027</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Schedule Section -->
    <section id="schedule" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16 fade-in">
                <h2 class="text-4xl font-bold text-slate-900 mb-4">Расписание занятий</h2>
                <div class="w-24 h-1 bg-amber-500 mx-auto rounded-full"></div>
                <p class="mt-4 text-slate-600">Актуальное расписание на II полугодие 2026 года</p>
            </div>

            <div class="overflow-x-auto shadow-xl rounded-2xl fade-in">
                <table class="w-full text-left border-collapse">
                    <thead>
                        <tr class="bg-slate-900 text-white">
                            <th class="p-6 font-semibold text-lg">День недели</th>
                            <th class="p-6 font-semibold text-lg">Время</th>
                            <th class="p-6 font-semibold text-lg">Длительность</th>
                            <th class="p-6 font-semibold text-lg">Занятие</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-slate-100">
                        <!-- Понедельник -->
                        <tr class="hover:bg-amber-50 transition-colors">
                            <td class="p-6 font-bold text-slate-800 border-r border-slate-100 align-top" rowspan="1">Понедельник</td>
                            <td class="p-6 text-slate-600">14:00–15:00</td>
                            <td class="p-6 text-slate-600">60 мин</td>
                            <td class="p-6 text-slate-600">Сольфеджио 1 кл. ФГТ</td>
                        </tr>
                        
                        <!-- Вторник -->
                        <tr class="hover:bg-amber-50 transition-colors">
                            <td class="p-6 font-bold text-slate-800 border-r border-slate-100 align-top" rowspan="4">Вторник</td>
                            <td class="p-6 text-slate-600">14:00–15:00</td>
                            <td class="p-6 text-slate-600">60 мин</td>
                            <td class="p-6 text-slate-600">Сольфеджио 2 кл. ФГТ</td>
                        </tr>
                        <tr class="hover:bg-amber-50 transition-colors">
                            <td class="p-6 text-slate-600">15:05–16:05</td>
                            <td class="p-6 text-slate-600">60 мин</td>
                            <td class="p-6 text-slate-600">Сольфеджио 4 кл. ФГТ</td>
                        </tr>
                        <tr class="hover:bg-amber-50 transition-colors">
                            <td class="p-6 text-slate-600">16:10–17:10</td>
                            <td class="p-6 text-slate-600">60 мин</td>
                            <td class="p-6 text-slate-600">Сольфеджио 5 кл. ФГТ</td>
                        </tr>
                        <tr class="hover:bg-amber-50 transition-colors">
                            <td class="p-6 text-slate-600">17:15–18:15</td>
                            <td class="p-6 text-slate-600">60 мин</td>
                            <td class="p-6 text-slate-600">Сольфеджио 7 кл. ФГТ</td>
                        </tr>

                        <!-- Среда -->
                        <tr class="hover:bg-amber-50 transition-colors">
                            <td class="p-6 font-bold text-slate-800 border-r border-slate-100 align-top" rowspan="1">Среда</td>
                            <td class="p-6 text-slate-600">17:45–18:25</td>
                            <td class="p-6 text-slate-600">40 мин</td>
                            <td class="p-6 text-slate-600">Муз.грамота (подг.кл.)</td>
                        </tr>

                        <!-- Четверг -->
                        <tr class="hover:bg-amber-50 transition-colors">
                            <td class="p-6 font-bold text-slate-800 border-r border-slate-100 align-top" rowspan="4">Четверг</td>
                            <td class="p-6 text-slate-600">14:00–15:00</td>
                            <td class="p-6 text-slate-600">60 мин</td>
                            <td class="p-6 text-slate-600">Сольфеджио 3 кл. ФГТ</td>
                        </tr>
                        <tr class="hover:bg-amber-50 transition-colors">
                            <td class="p-6 text-slate-600">15:05–16:05</td>
                            <td class="p-6 text-slate-600">60 мин</td>
                            <td class="p-6 text-slate-600">Сольфеджио 4 кл. (общ.)</td>
                        </tr>
                        <tr class="hover:bg-amber-50 transition-colors">
                            <td class="p-6 text-slate-600">16:10–17:10</td>
                            <td class="p-6 text-slate-600">60 мин</td>
                            <td class="p-6 text-slate-600">Сольфеджио 6 кл. ФГТ</td>
                        </tr>
                        <tr class="hover:bg-amber-50 transition-colors">
                            <td class="p-6 text-slate-600">17:15–18:15</td>
                            <td class="p-6 text-slate-600">60 мин</td>
                            <td class="p-6 text-slate-600">Сольфеджио 8 кл. ФГТ</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </section>

    <!-- News Section -->
    <section id="news" class="py-20 bg-stone-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-end mb-12 fade-in">
                <div>
                    <h2 class="text-4xl font-bold text-slate-900 mb-2">Новости и События</h2>
                    <p class="text-slate-600">Жизнь нашей школы и достижения учеников</p>
                </div>
                <a href="#" class="hidden md:inline-block text-amber-600 font-semibold hover:text-amber-700">Все новости →</a>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <!-- News Item 1 -->
                <article class="bg-white rounded-2xl overflow-hidden shadow-lg hover:shadow-xl transition-shadow fade-in group">
                    <div class="h-48 overflow-hidden relative">
                        <img src="https://images.unsplash.com/photo-1507838153414-b4b713384ebd?q=80&w=800&auto=format&fit=crop" alt="Music Theory" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110">
                        <div class="absolute top-4 left-4 bg-slate-800 text-white text-xs font-bold px-3 py-1 rounded-full">5 Апреля 2026</div>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-slate-900 mb-3 group-hover:text-amber-600 transition-colors">Победа в олимпиаде по теории музыки</h3>
                        <p class="text-slate-600 text-sm mb-4 line-clamp-3">
                            Поздравляем дипломантов и участников Республиканской Олимпиады по музыкально-теоретическим дисциплинам для учащихся ДШИ: ВОЛКОВА АННА — Диплом Дипломанта; Бастракова Анастасия — Благодарность за участие. Желаем дальнейших творческих успехов!
                        </p>
                        <a href="#" class="text-amber-600 font-semibold text-sm hover:underline">Читать далее</a>
                    </div>
                </article>

                <!-- News Item 2 -->
                <article class="bg-white rounded-2xl overflow-hidden shadow-lg hover:shadow-xl transition-shadow fade-in group delay-100">
                    <div class="h-48 overflow-hidden relative">
                        <img src="https://images.unsplash.com/photo-1460039230329-eb070fc6c77c?q=80&w=800&auto=format&fit=crop" alt="Enrollment" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110">
                        <div class="absolute top-4 left-4 bg-slate-800 text-white text-xs font-bold px-3 py-1 rounded-full">17 Августа 2026</div>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-slate-900 mb-3 group-hover:text-amber-600 transition-colors">Начало приема документов</h3>
                        <p class="text-slate-600 text-sm mb-4 line-clamp-3">
                            Советская детская школа искусств объявляет о начале приема заявлений на новый учебный год. Список необходимых документов.
                        </p>
                        <a href="#" class="text-amber-600 font-semibold text-sm hover:underline">Читать далее</a>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section id="gallery" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16 fade-in">
                <h2 class="text-4xl font-bold text-slate-900 mb-4">Фотогалерея</h2>
                <div class="w-24 h-1 bg-amber-500 mx-auto rounded-full"></div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="relative group overflow-hidden rounded-xl fade-in cursor-pointer aspect-[4/3]">
                    <img src="https://images.unsplash.com/photo-1511379938547-c1f69419868d?q=80&w=800&auto=format&fit=crop" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" alt="Classroom">
                    <div class="absolute inset-0 bg-black/20 group-hover:bg-black/40 transition-colors flex items-center justify-center">
                        <span class="text-white opacity-0 group-hover:opacity-100 font-bold text-lg transform translate-y-4 group-hover:translate-y-0 transition-all">Урок в классе</span>
                    </div>
                </div>
                <div class="relative group overflow-hidden rounded-xl fade-in cursor-pointer aspect-[4/3]">
                    <img src="https://images.unsplash.com/photo-1520523839897-bd0b52f945a0?q=80&w=800&auto=format&fit=crop" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" alt="Piano">
                     <div class="absolute inset-0 bg-black/20 group-hover:bg-black/40 transition-colors"></div>
                </div>
                <div class="relative group overflow-hidden rounded-xl fade-in cursor-pointer aspect-[4/3]">
                    <img src="https://images.unsplash.com/photo-1514320291840-2e0a9bf2a9ae?q=80&w=800&auto=format&fit=crop" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" alt="Notes">
                     <div class="absolute inset-0 bg-black/20 group-hover:bg-black/40 transition-colors"></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Reviews Section -->
    <section id="reviews" class="py-20 bg-amber-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16 fade-in">
                <h2 class="text-4xl font-bold text-slate-900 mb-4">Отзывы</h2>
                <p class="text-slate-600">Что говорят родители и ученики</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Review 1 -->
                <div class="bg-white p-8 rounded-2xl shadow-sm border border-amber-100 fade-in relative">
                    <div class="text-amber-400 text-4xl absolute top-4 right-6 opacity-30">"</div>
                    <div class="flex items-center gap-4 mb-6">
                        <div class="w-12 h-12 bg-slate-200 rounded-full overflow-hidden flex items-center justify-center">
                             <svg class="w-6 h-6 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/></svg>
                        </div>
                        <div>
                            <h4 class="font-bold text-slate-900">Елена</h4>
                            <span class="text-xs text-slate-500">Мама ученика 2 класса</span>
                        </div>
                    </div>
                    <p class="text-slate-600 italic">
                        "Алла Ивановна — замечательный педагог! Мой сын раньше боялся сольфеджио, а теперь бежит на уроки с удовольствием. Очень доступная подача материала."
                    </p>
                    <div class="mt-4 flex text-amber-500">★★★★★</div>
                </div>

                <!-- Review 2 -->
                <div class="bg-white p-8 rounded-2xl shadow-sm border border-amber-100 fade-in delay-100 relative">
                    <div class="text-amber-400 text-4xl absolute top-4 right-6 opacity-30">"</div>
                    <div class="flex items-center gap-4 mb-6">
                        <div class="w-12 h-12 bg-slate-200 rounded-full overflow-hidden flex items-center justify-center">
                             <svg class="w-6 h-6 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/></svg>
                        </div>
                        <div>
                            <h4 class="font-bold text-slate-900">Сергей</h4>
                            <span class="text-xs text-slate-500">Выпускник 2025 года</span>
                        </div>
                    </div>
                    <p class="text-slate-600 italic">
                        "Благодаря Алле Ивановне я поступил в музыкальное училище. Она научила меня не просто писать диктанты, а слышать музыку и понимать её структуру."
                    </p>
                    <div class="mt-4 flex text-amber-500">★★★★★</div>
                </div>

                <!-- Review 3 -->
                <div class="bg-white p-8 rounded-2xl shadow-sm border border-amber-100 fade-in delay-200 relative">
                    <div class="text-amber-400 text-4xl absolute top-4 right-6 opacity-30">"</div>
                    <div class="flex items-center gap-4 mb-6">
                        <div class="w-12 h-12 bg-slate-200 rounded-full overflow-hidden flex items-center justify-center">
                             <svg class="w-6 h-6 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/></svg>
                        </div>
                        <div>
                            <h4 class="font-bold text-slate-900">Мария</h4>
                            <span class="text-xs text-slate-500">Родитель</span>
                        </div>
                    </div>
                    <p class="text-slate-600 italic">
                        "Очень требовательный, но справедливый учитель. Видно, что человек любит свое дело. Результаты видны уже через полгода занятий."
                    </p>
                    <div class="mt-4 flex text-amber-500">★★★★☆</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-12" id="contact">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-12">
                <div>
                    <div class="flex items-center gap-2 mb-6">
                        <span class="text-amber-500 text-3xl">𝄞</span>
                        <span class="font-bold text-xl tracking-wide">Алла Филиппова</span>
                    </div>
                    <p class="text-slate-400 text-sm leading-relaxed">
                        Преподаватель теоретических дисциплин.<br>
                        Советская детская школа искусств.<br>
                        Воспитываем музыкальную культуру с детства.
                    </p>
                </div>
                <div>
                    <h3 class="text-lg font-bold mb-6 text-amber-500">Контакты</h3>
                    <ul class="space-y-4 text-slate-300">
                        <li class="flex items-center gap-3">
                            <svg class="w-5 h-5 text-amber-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                            <span>+7 (XXX) XXX-XX-XX</span>
                        </li>
                        <li class="flex items-center gap-3">
                            <svg class="w-5 h-5 text-amber-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
                            <span>filippova.music@mail.ru</span>
                        </li>
                        <li class="flex items-center gap-3">
                            <svg class="w-5 h-5 text-amber-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                            <span>п. Советский, ул. Свободы, д. 15"а"</span>
                        </li>
                    </ul>
                </div>
                <div>
                    <h3 class="text-lg font-bold mb-6 text-amber-500">Быстрые ссылки</h3>
                    <ul class="space-y-2 text-slate-300">
                        <li><a href="#schedule" class="hover:text-white transition-colors">Расписание</a></li>
                        <li><a href="#news" class="hover:text-white transition-colors">Новости школы</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">Методические материалы</a></li>
                    </ul>
                </div>
            </div>
            <div class="border-t border-slate-800 mt-12 pt-8 text-center text-slate-500 text-sm">
                &copy; 2026 Филиппова А.И. Все права защищены. Сайт создан для учебных целей.
            </div>
        </div>
    </footer>

    <script>
        // Simple Intersection Observer for Fade-in animations
        document.addEventListener('DOMContentLoaded', () => {
            const observerOptions = {
                root: null,
                rootMargin: '0px',
                threshold: 0.1
            };

            const observer = new IntersectionObserver((entries, observer) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('visible');
                        observer.unobserve(entry.target);
                    }
                });
            }, observerOptions);

            const fadeElements = document.querySelectorAll('.fade-in');
            fadeElements.forEach(el => observer.observe(el));

            // Navbar scroll effect
            const navbar = document.getElementById('navbar');
            window.addEventListener('scroll', () => {
                if (window.scrollY > 50) {
                    navbar.classList.add('shadow-md');
                    navbar.classList.replace('bg-white/90', 'bg-white/95');
                } else {
                    navbar.classList.remove('shadow-md');
                    navbar.classList.replace('bg-white/95', 'bg-white/90');
                }
            });
        });
    </script>
</body>
</html>
```