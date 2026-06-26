<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Menú Escolar Semanal - Alimentación Saludable</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts (Inter) -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        @media print {
            body { background: white; color: black; }
            .no-print { display: none !important; }
            .print-full { width: 100% !important; max-width: 100% !important; box-shadow: none !important; margin: 0 !important; }
            .day-card { display: block !important; page-break-inside: avoid; margin-bottom: 2rem; border: 1px solid #e2e8f0; }
        }
    </style>
</head>
<body class="bg-emerald-50/50 text-slate-800 min-h-screen pb-12">

    <!-- Encabezado / Hero -->
    <header class="bg-gradient-to-r from-emerald-600 to-teal-700 text-white py-10 px-4 shadow-lg relative overflow-hidden">
        <!-- Decoración de fondo -->
        <div class="absolute inset-0 bg-[radial-gradient(circle_at_top_right,rgba(255,255,255,0.1),transparent_50%)]"></div>
        
        <div class="max-w-4xl mx-auto text-center relative z-10">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-emerald-500/30 text-emerald-100 mb-3 border border-emerald-400/20">
                <span class="w-2 h-2 rounded-full bg-emerald-300 animate-pulse"></span>
                Plan Nutricional 2026
            </span>
            <h1 class="text-3xl md:text-5xl font-extrabold tracking-tight mb-2">
                🍽️ Menú Escolar Semanal
            </h1>
            <p class="text-emerald-100 text-sm md:text-lg font-light max-w-xl mx-auto">
                Alimentación balanceada y saludable diseñada para el óptimo rendimiento de estudiantes de secundaria.
            </p>
        </div>
    </header>

    <main class="max-w-4xl mx-auto px-4 mt-8">
        
        <!-- Barra de acciones rápidas (No se imprime) -->
        <div class="no-print flex flex-col sm:flex-row justify-between items-stretch sm:items-center gap-4 mb-6">
            <div class="flex items-center gap-2">
                <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Ver modo:</span>
                <button id="btn-tabs-view" onclick="setViewMode('tabs')" class="px-3 py-1.5 rounded-lg text-xs font-medium bg-emerald-600 text-white shadow-sm transition">
                    Pestañas (Día a Día)
                </button>
                <button id="btn-grid-view" onclick="setViewMode('grid')" class="px-3 py-1.5 rounded-lg text-xs font-medium bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition">
                    Ver Semana Completa
                </button>
            </div>
            
            <button onclick="window.print()" class="flex items-center justify-center gap-2 px-4 py-2 bg-white hover:bg-slate-50 text-slate-700 text-sm font-semibold rounded-xl border border-slate-200 shadow-sm transition-all active:scale-95">
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-4 h-4 text-emerald-600">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6.72 13.89l-2.4 2.4a1.5 1.5 0 000 2.12l2.4 2.4M12 21v-3.75m.75-10.5h4.5M16.5 13.5v3.75m.75-10.5h3" />
                    <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 12h-15M19.5 5.25h-15A2.25 2.25 0 002.25 7.5v9a2.25 2.25 0 002.25 2.25h15a2.25 2.25 0 002.25-2.25v-9a2.25 2.25 0 00-2.25-2.25z" />
                </svg>
                Imprimir Menú
            </button>
        </div>

        <!-- Selector de Días (Navegación por pestañas, invisible al imprimir) -->
        <div id="tabs-navigation" class="no-print mb-6 overflow-x-auto">
            <div class="flex gap-2 min-w-max p-1 bg-slate-100 rounded-2xl border border-slate-200">
                <button onclick="selectDay(1)" id="tab-1" class="tab-btn px-5 py-3 rounded-xl text-sm font-semibold transition-all">
                    Lunes <span id="badge-lun" class="hidden text-[10px] ml-1 px-1.5 py-0.5 bg-emerald-500 text-white rounded-full">Hoy</span>
                </button>
                <button onclick="selectDay(2)" id="tab-2" class="tab-btn px-5 py-3 rounded-xl text-sm font-semibold transition-all">
                    Martes <span id="badge-mar" class="hidden text-[10px] ml-1 px-1.5 py-0.5 bg-emerald-500 text-white rounded-full">Hoy</span>
                </button>
                <button onclick="selectDay(3)" id="tab-3" class="tab-btn px-5 py-3 rounded-xl text-sm font-semibold transition-all">
                    Miércoles <span id="badge-mie" class="hidden text-[10px] ml-1 px-1.5 py-0.5 bg-emerald-500 text-white rounded-full">Hoy</span>
                </button>
                <button onclick="selectDay(4)" id="tab-4" class="tab-btn px-5 py-3 rounded-xl text-sm font-semibold transition-all">
                    Jueves <span id="badge-jue" class="hidden text-[10px] ml-1 px-1.5 py-0.5 bg-emerald-500 text-white rounded-full">Hoy</span>
                </button>
                <button onclick="selectDay(5)" id="tab-5" class="tab-btn px-5 py-3 rounded-xl text-sm font-semibold transition-all">
                    Viernes <span id="badge-vie" class="hidden text-[10px] ml-1 px-1.5 py-0.5 bg-emerald-500 text-white rounded-full">Hoy</span>
                </button>
            </div>
        </div>

        <!-- Contenedor Principal de las Tarjetas de Menú -->
        <div id="menu-container" class="grid gap-6">

            <!-- LUNES -->
            <div id="day-card-1" class="day-card bg-white rounded-3xl p-6 md:p-8 shadow-md border border-emerald-100 transition duration-300">
                <div class="flex flex-wrap justify-between items-center gap-2 mb-6 border-b border-slate-100 pb-4">
                    <div class="flex items-center gap-3">
                        <span class="w-10 h-10 rounded-2xl bg-emerald-100 text-emerald-700 flex items-center justify-center font-bold text-lg">LU</span>
                        <h2 class="text-2xl font-bold text-slate-800">Lunes</h2>
                    </div>
                    <!-- Información Nutricional rápida -->
                    <div class="flex gap-2 text-xs">
                        <span class="px-2.5 py-1 bg-amber-50 text-amber-800 border border-amber-200 rounded-full font-medium">~680 kcal</span>
                        <span class="px-2.5 py-1 bg-blue-50 text-blue-800 border border-blue-200 rounded-full font-medium">Bajo en grasas</span>
                    </div>
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                    <div class="space-y-4">
                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🥗</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Entrada</h3>
                                <p class="text-slate-800 font-medium text-base">Ensalada de verduras frescas</p>
                                <span class="inline-block mt-1 text-[10px] bg-emerald-50 text-emerald-700 font-semibold px-2 py-0.5 rounded-md">Vegano</span>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍗</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Plato Principal</h3>
                                <p class="text-slate-800 font-medium text-base">Pollo tierno a la plancha con arroz integral</p>
                                <span class="inline-block mt-1 text-[10px] bg-amber-50 text-amber-700 font-semibold px-2 py-0.5 rounded-md">Proteína magra</span>
                            </div>
                        </div>
                    </div>

                    <div class="space-y-4">
                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🥤</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Bebida</h3>
                                <p class="text-slate-800 font-medium text-base">Refresco natural de maracuyá</p>
                                <span class="inline-block mt-1 text-[10px] bg-slate-100 text-slate-600 font-semibold px-2 py-0.5 rounded-md">Bajo en azúcar</span>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍎</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Postre</h3>
                                <p class="text-slate-800 font-medium text-base">Manzana roja crujiente</p>
                                <span class="inline-block mt-1 text-[10px] bg-emerald-50 text-emerald-700 font-semibold px-2 py-0.5 rounded-md">Fibra natural</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- MARTES -->
            <div id="day-card-2" class="day-card bg-white rounded-3xl p-6 md:p-8 shadow-md border border-emerald-100 transition duration-300">
                <div class="flex flex-wrap justify-between items-center gap-2 mb-6 border-b border-slate-100 pb-4">
                    <div class="flex items-center gap-3">
                        <span class="w-10 h-10 rounded-2xl bg-emerald-100 text-emerald-700 flex items-center justify-center font-bold text-lg">MA</span>
                        <h2 class="text-2xl font-bold text-slate-800">Martes</h2>
                    </div>
                    <div class="flex gap-2 text-xs">
                        <span class="px-2.5 py-1 bg-amber-50 text-amber-800 border border-amber-200 rounded-full font-medium">~710 kcal</span>
                        <span class="px-2.5 py-1 bg-purple-50 text-purple-800 border border-purple-200 rounded-full font-medium">Rico en Omega-3</span>
                    </div>
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                    <div class="space-y-4">
                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍲</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Entrada</h3>
                                <p class="text-slate-800 font-medium text-base">Sopa de verduras casera</p>
                                <span class="inline-block mt-1 text-[10px] bg-slate-100 text-slate-600 font-semibold px-2 py-0.5 rounded-md">Cálido e hidratante</span>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🐟</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Plato Principal</h3>
                                <p class="text-slate-800 font-medium text-base">Pescado al horno acompañado de suave puré de papa</p>
                                <span class="inline-block mt-1 text-[10px] bg-blue-50 text-blue-700 font-semibold px-2 py-0.5 rounded-md">Fácil digestión</span>
                            </div>
                        </div>
                    </div>

                    <div class="space-y-4">
                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍋</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Bebida</h3>
                                <p class="text-slate-800 font-medium text-base">Limonada fresca recién exprimida</p>
                                <span class="inline-block mt-1 text-[10px] bg-yellow-50 text-yellow-700 font-semibold px-2 py-0.5 rounded-md">Vitamina C</span>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍌</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Postre</h3>
                                <p class="text-slate-800 font-medium text-base">Plátano de seda rico en potasio</p>
                                <span class="inline-block mt-1 text-[10px] bg-yellow-50 text-yellow-700 font-semibold px-2 py-0.5 rounded-md">Energético</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- MIÉRCOLES -->
            <div id="day-card-3" class="day-card bg-white rounded-3xl p-6 md:p-8 shadow-md border border-emerald-100 transition duration-300">
                <div class="flex flex-wrap justify-between items-center gap-2 mb-6 border-b border-slate-100 pb-4">
                    <div class="flex items-center gap-3">
                        <span class="w-10 h-10 rounded-2xl bg-emerald-100 text-emerald-700 flex items-center justify-center font-bold text-lg">MI</span>
                        <h2 class="text-2xl font-bold text-slate-800">Miércoles</h2>
                    </div>
                    <div class="flex gap-2 text-xs">
                        <span class="px-2.5 py-1 bg-amber-50 text-amber-800 border border-amber-200 rounded-full font-medium">~750 kcal</span>
                        <span class="px-2.5 py-1 bg-teal-50 text-teal-800 border border-teal-200 rounded-full font-medium">Alto en hierro</span>
                    </div>
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                    <div class="space-y-4">
                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍉</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Entrada</h3>
                                <p class="text-slate-800 font-medium text-base">Ensalada de frutas de la estación</p>
                                <span class="inline-block mt-1 text-[10px] bg-pink-50 text-pink-700 font-semibold px-2 py-0.5 rounded-md">Antioxidante</span>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍛</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Plato Principal</h3>
                                <p class="text-slate-800 font-medium text-base">Lentejas con arroz integral y huevo frito en agua</p>
                                <span class="inline-block mt-1 text-[10px] bg-emerald-50 text-emerald-700 font-semibold px-2 py-0.5 rounded-md">Vegetariano</span>
                            </div>
                        </div>
                    </div>

                    <div class="space-y-4">
                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🥤</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Bebida</h3>
                                <p class="text-slate-800 font-medium text-base">Chicha morada tradicional</p>
                                <span class="inline-block mt-1 text-[10px] bg-purple-50 text-purple-700 font-semibold px-2 py-0.5 rounded-md">Maíz morado natural</span>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🥛</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Postre</h3>
                                <p class="text-slate-800 font-medium text-base">Yogur natural descremado</p>
                                <span class="inline-block mt-1 text-[10px] bg-blue-50 text-blue-700 font-semibold px-2 py-0.5 rounded-md">Probióticos / Calcio</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- JUEVES -->
            <div id="day-card-4" class="day-card bg-white rounded-3xl p-6 md:p-8 shadow-md border border-emerald-100 transition duration-300">
                <div class="flex flex-wrap justify-between items-center gap-2 mb-6 border-b border-slate-100 pb-4">
                    <div class="flex items-center gap-3">
                        <span class="w-10 h-10 rounded-2xl bg-emerald-100 text-emerald-700 flex items-center justify-center font-bold text-lg">JU</span>
                        <h2 class="text-2xl font-bold text-slate-800">Jueves</h2>
                    </div>
                    <div class="flex gap-2 text-xs">
                        <span class="px-2.5 py-1 bg-amber-50 text-amber-800 border border-amber-200 rounded-full font-medium">~790 kcal</span>
                        <span class="px-2.5 py-1 bg-indigo-50 text-indigo-800 border border-indigo-200 rounded-full font-medium">Carbohidratos complejos</span>
                    </div>
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                    <div class="space-y-4">
                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍜</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Entrada</h3>
                                <p class="text-slate-800 font-medium text-base">Crema de zapallo sedosa</p>
                                <span class="inline-block mt-1 text-[10px] bg-orange-50 text-orange-700 font-semibold px-2 py-0.5 rounded-md">Rica en betacaroteno</span>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍝</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Plato Principal</h3>
                                <p class="text-slate-800 font-medium text-base">Tallarines con salsa boloñesa de carne y ensalada</p>
                                <span class="inline-block mt-1 text-[10px] bg-red-50 text-red-700 font-semibold px-2 py-0.5 rounded-md">Energético</span>
                            </div>
                        </div>
                    </div>

                    <div class="space-y-4">
                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍊</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Bebida</h3>
                                <p class="text-slate-800 font-medium text-base">Jugo de naranja natural</p>
                                <span class="inline-block mt-1 text-[10px] bg-orange-50 text-orange-700 font-semibold px-2 py-0.5 rounded-md">Vitamina C</span>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍊</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Postre</h3>
                                <p class="text-slate-800 font-medium text-base">Mandarina dulce fácil de pelar</p>
                                <span class="inline-block mt-1 text-[10px] bg-orange-50 text-orange-700 font-semibold px-2 py-0.5 rounded-md">Hidratante</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- VIERNES -->
            <div id="day-card-5" class="day-card bg-white rounded-3xl p-6 md:p-8 shadow-md border border-emerald-100 transition duration-300">
                <div class="flex flex-wrap justify-between items-center gap-2 mb-6 border-b border-slate-100 pb-4">
                    <div class="flex items-center gap-3">
                        <span class="w-10 h-10 rounded-2xl bg-emerald-100 text-emerald-700 flex items-center justify-center font-bold text-lg">VI</span>
                        <h2 class="text-2xl font-bold text-slate-800">Viernes</h2>
                    </div>
                    <div class="flex gap-2 text-xs">
                        <span class="px-2.5 py-1 bg-amber-50 text-amber-800 border border-amber-200 rounded-full font-medium">~730 kcal</span>
                        <span class="px-2.5 py-1 bg-emerald-50 text-emerald-800 border border-emerald-200 rounded-full font-medium">Favorito escolar</span>
                    </div>
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                    <div class="space-y-4">
                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🥒</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Entrada</h3>
                                <p class="text-slate-800 font-medium text-base">Ensalada fresca de pepino y tomate</p>
                                <span class="inline-block mt-1 text-[10px] bg-slate-100 text-slate-600 font-semibold px-2 py-0.5 rounded-md">Muy baja en calorías</span>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍛</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Plato Principal</h3>
                                <p class="text-slate-800 font-medium text-base">Arroz con pollo clásico y salsa criolla</p>
                                <span class="inline-block mt-1 text-[10px] bg-emerald-50 text-emerald-700 font-semibold px-2 py-0.5 rounded-md">Nutritivo</span>
                            </div>
                        </div>
                    </div>

                    <div class="space-y-4">
                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍍</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Bebida</h3>
                                <p class="text-slate-800 font-medium text-base">Agua de piña refrescante</p>
                                <span class="inline-block mt-1 text-[10px] bg-yellow-50 text-yellow-700 font-semibold px-2 py-0.5 rounded-md">Diurética natural</span>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 p-3 rounded-2xl hover:bg-slate-50 transition">
                            <div class="text-2xl mt-0.5">🍮</div>
                            <div>
                                <h3 class="font-bold text-slate-500 text-xs uppercase tracking-wider">Postre</h3>
                                <p class="text-slate-800 font-medium text-base">Gelatina con trozos de frutas</p>
                                <span class="inline-block mt-1 text-[10px] bg-red-50 text-red-700 font-semibold px-2 py-0.5 rounded-md">Postre ligero</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

        </div>

        <!-- Leyenda / Consejos Nutricionales (No se imprime) -->
        <div class="no-print mt-8 bg-emerald-900 text-emerald-100 rounded-3xl p-6 shadow-inner relative overflow-hidden">
            <div class="relative z-10 flex flex-col md:flex-row gap-4 items-center justify-between">
                <div class="space-y-1 text-center md:text-left">
                    <h3 class="font-bold text-white text-lg">💡 Compromiso con la salud</h3>
                    <p class="text-xs text-emerald-200 max-w-lg leading-relaxed">
                        Nuestros menús son elaborados bajo supervisión nutricional, garantizando el balance adecuado de carbohidratos, proteínas de alta calidad y grasas saludables para la jornada académica.
                    </p>
                </div>
                <div class="flex flex-wrap justify-center gap-2 text-xs">
                    <span class="px-2 py-1 bg-emerald-800/80 rounded-lg">✓ Bajo en sodio</span>
                    <span class="px-2 py-1 bg-emerald-800/80 rounded-lg">✓ Sin grasas trans</span>
                </div>
            </div>
        </div>

    </main>

    <!-- Footer -->
    <footer class="mt-16 border-t border-slate-200 pt-8 text-center text-slate-500 text-xs space-y-2">
        <p class="font-semibold text-slate-600">© 2026 - Menú Saludable para Estudiantes de Secundaria</p>
        <p>Los ingredientes del menú pueden variar ligeramente según disponibilidad estacional del mercado local.</p>
    </footer>

    <!-- Lógica de Control para Navegación y Detección de Día -->
    <script>
        let currentViewMode = 'tabs'; // 'tabs' o 'grid'
        let activeTab = 1; // Por defecto Lunes (1)

        // Inicializar al cargar el documento
        window.onload = function() {
            detectAndHighlightToday();
            updateUI();
        };

        // Detectar automáticamente el día actual de la semana (Lunes=1, Martes=2, etc.)
        function detectAndHighlightToday() {
            const today = new Date();
            let dayOfWeek = today.getDay(); // 0: Domingo, 1: Lunes... 6: Sábado

            // Mapear Domingo (0) o Sábado (6) al Lunes (1) por practicidad escolar
            if (dayOfWeek === 0 || dayOfWeek === 6) {
                dayOfWeek = 1;
            }

            activeTab = dayOfWeek;

            // Mostrar el pequeño indicador "Hoy" en la pestaña correspondiente
            const badges = {
                1: 'badge-lun',
                2: 'badge-mar',
                3: 'badge-mie',
                4: 'badge-jue',
                5: 'badge-vie'
            };

            if (badges[dayOfWeek]) {
                const targetBadge = document.getElementById(badges[dayOfWeek]);
                if (targetBadge) {
                    targetBadge.classList.remove('hidden');
                }
            }
        }

        // Cambiar entre ver por pestañas o ver toda la semana completa
        function setViewMode(mode) {
            currentViewMode = mode;
            updateUI();
        }

        // Cambiar la pestaña de día seleccionada
        function selectDay(dayNumber) {
            if (currentViewMode !== 'tabs') {
                currentViewMode = 'tabs';
            }
            activeTab = dayNumber;
            updateUI();
        }

        // Actualizar la interfaz física
        function updateUI() {
            const btnTabs = document.getElementById('btn-tabs-view');
            const btnGrid = document.getElementById('btn-grid-view');
            const tabsNav = document.getElementById('tabs-navigation');

            // 1. Manejo de botones de modo de vista
            if (currentViewMode === 'tabs') {
                btnTabs.className = "px-3 py-1.5 rounded-lg text-xs font-medium bg-emerald-600 text-white shadow-sm transition";
                btnGrid.className = "px-3 py-1.5 rounded-lg text-xs font-medium bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition";
                tabsNav.classList.remove('hidden');
            } else {
                btnGrid.className = "px-3 py-1.5 rounded-lg text-xs font-medium bg-emerald-600 text-white shadow-sm transition";
                btnTabs.className = "px-3 py-1.5 rounded-lg text-xs font-medium bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition";
                tabsNav.classList.add('hidden');
            }

            // 2. Controlar la visibilidad de las tarjetas de los días
            for (let i = 1; i <= 5; i++) {
                const card = document.getElementById(`day-card-${i}`);
                const tabButton = document.getElementById(`tab-${i}`);

                if (currentViewMode === 'tabs') {
                    // Mostrar solo el día activo
                    if (i === activeTab) {
                        card.classList.remove('hidden');
                        card.classList.add('block');
                        
                        // Resaltar pestaña activa
                        tabButton.className = "tab-btn px-5 py-3 rounded-xl text-sm font-semibold transition-all bg-emerald-600 text-white shadow-md shadow-emerald-600/10";
                    } else {
                        card.classList.add('hidden');
                        card.classList.remove('block');
                        
                        // Pestaña inactiva
                        tabButton.className = "tab-btn px-5 py-3 rounded-xl text-sm font-semibold transition-all bg-white hover:bg-slate-50 text-slate-600 border border-transparent";
                    }
                } else {
                    // Vista completa: Mostrar todas las tarjetas
                    card.classList.remove('hidden');
                    card.classList.add('block');
                }
            }
        }
    </script>
</body>
</html>
