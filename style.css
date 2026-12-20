<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Singularidad Bóveda Nocturna: Edición L</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Fuentes: Syne, Instrument Sans y Space Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Instrument+Sans:wght@400;500;600;700&family=Space+Mono:wght@400;700&family=Syne:wght@600;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        display: ['Syne', 'sans-serif'],
                        sans: ['Instrument Sans', 'sans-serif'],
                        mono: ['Space Mono', 'monospace'],
                    },
                    colors: {
                        abyss: '#041219',
                        deepsea: '#08202c',
                        aurora: '#2dd4bf',
                        jade: '#14b8a6',
                        pearl: '#ecfeff',
                        goldleaf: '#fbbf24'
                    }
                }
            }
        }
    </script>

    <style>
        /* Estética de Bóveda Científica Submarina / Aurora en verde azulado oscuro, perla, jade y oro suave */
        body {
            background-color: #041219;
            color: #ecfeff;
            background-image:
                radial-gradient(circle at 20% 10%, rgba(45, 212, 191, 0.12), transparent 40%),
                radial-gradient(circle at 85% 80%, rgba(251, 191, 36, 0.08), transparent 45%);
        }

        .vault-card {
            background: rgba(8, 32, 44, 0.85);
            border: 1px solid rgba(45, 212, 191, 0.18);
            backdrop-filter: blur(10px);
        }

        /* Optimización para guardar / imprimir en .PDF */
        @media print {
            body {
                background: #ffffff !important;
                color: #0f172a !important;
            }
            .no-print {
                display: none !important;
            }
            .vault-card {
                background: #ffffff !important;
                border: 1px solid #cbd5e1 !important;
                color: #0f172a !important;
                break-inside: avoid;
            }
            .print-header-l {
                display: block !important;
            }
            h1, h2, h3, p, li, span {
                color: #0f172a !important;
            }
        }
    </style>
</head>
<body class="antialiased selection:bg-aurora selection:text-abyss">

    <!-- Notificación flotante (sin alert) -->
    <div id="toast-l" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 transition-all duration-300 opacity-0 translate-y-6 pointer-events-none no-print">
        <div class="bg-deepsea border border-aurora text-aurora px-5 py-3 rounded-full shadow-2xl flex items-center gap-2.5 text-sm font-mono">
            <i class="fa-solid fa-circle-check"></i>
            <span id="toast-l-msg">Listo</span>
        </div>
    </div>

    <!-- Barra Superior -->
    <header class="sticky top-0 z-40 bg-abyss/90 backdrop-blur-md border-b border-aurora/15 no-print">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <a href="#" class="flex items-center gap-3">
                <span class="w-9 h-9 rounded-full border border-aurora/50 bg-aurora/10 text-aurora flex items-center justify-center font-mono text-xs font-bold">
                    L12
                </span>
                <div class="leading-none">
                    <span class="font-display font-bold text-base sm:text-lg text-pearl tracking-tight block">AURORA<span class="text-aurora">.ASI</span></span>
                    <span class="font-mono text-[10px] text-aurora/70 uppercase tracking-widest">Edición L • Bóveda</span>
                </div>
            </a>

            <nav class="hidden md:flex items-center gap-6 text-xs font-mono uppercase tracking-wider text-pearl/70">
                <a href="#eje-l" class="hover:text-aurora transition">Concepto</a>
                <a href="#panel-l" class="hover:text-aurora transition">Escala</a>
                <a href="#musk-l" class="hover:text-aurora transition">Elon Musk</a>
                <a href="#guion-l" class="hover:text-aurora transition">Guion (2m)</a>
                <a href="#fuentes-l" class="hover:text-aurora transition">Fuentes</a>
            </nav>

            <button onclick="exportarPDF_L()" class="bg-aurora hover:bg-teal-300 text-abyss font-bold px-4 py-2 rounded-full text-xs sm:text-sm transition flex items-center gap-2 cursor-pointer">
                <i class="fa-solid fa-file-pdf"></i>
                <span>Guardar PDF</span>
            </button>
        </div>
    </header>

    <!-- Encabezado exclusivo para PDF -->
    <div class="hidden print-header-l max-w-4xl mx-auto pt-8 pb-4 border-b-2 border-slate-800 mb-6 px-4">
        <p class="font-mono text-xs uppercase text-slate-600">Dossier de Investigación • Edición L</p>
        <h1 class="font-display text-3xl font-bold mt-1">La Superinteligencia en la Era de la Singularidad</h1>
        <p class="text-sm text-slate-700 mt-1">Análisis sobre automejora autónoma de la IA, postura de Elon Musk y fuentes bibliográficas.</p>
    </div>

    <!-- Portada -->
    <section class="py-16 sm:py-24 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-4xl space-y-6">
            <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-goldleaf/10 border border-goldleaf/40 text-goldleaf font-mono text-xs uppercase tracking-wider">
                <i class="fa-solid fa-star text-[10px]"></i>
                <span>Investigación • Futuro Cercano</span>
            </span>

            <h1 class="font-display text-4xl sm:text-6xl font-extrabold text-pearl leading-[1.06] tracking-tight">
                La Superinteligencia en la Era de la <span class="text-aurora">Singularidad</span>
            </h1>

            <p class="text-base sm:text-xl text-pearl/80 leading-relaxed max-w-3xl">
                Imagina el instante exacto en que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y se vuelve tan avanzada que puede <strong>mejorarse a sí misma sin ayuda humana</strong>, creando una <strong>Superinteligencia</strong> millones de veces más lista que todas las mentes de la Tierra juntas.
            </p>

            <div class="flex flex-wrap gap-3 pt-2 no-print">
                <a href="#eje-l" class="px-6 py-3 rounded-full bg-aurora hover:bg-teal-300 text-abyss font-bold text-sm transition flex items-center gap-2">
                    <span>Explorar Investigación</span>
                    <i class="fa-solid fa-arrow-down text-xs"></i>
                </a>
                <a href="#guion-l" class="px-6 py-3 rounded-full vault-card hover:border-aurora text-pearl font-semibold text-sm transition flex items-center gap-2">
                    <i class="fa-solid fa-microphone-lines text-goldleaf"></i>
                    <span>Guion Avatar (≤ 2 min)</span>
                </a>
            </div>
        </div>
    </section>

    <!-- 01. Ejes de la Investigación -->
    <section id="eje-l" class="py-12 sm:py-16 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div class="vault-card rounded-3xl p-7 space-y-3">
                <span class="font-mono text-xs text-aurora font-bold">01 // PUNTO DE PARTIDA</span>
                <h2 class="font-display text-xl font-bold text-pearl">Fin de la herramienta fija</h2>
                <p class="text-sm text-pearl/75 leading-relaxed">
                    La IA deja de depender únicamente del código y las actualizaciones creadas por ingenieros humanos para volverse capaz de aprender y mejorar por sí misma.
                </p>
            </div>

            <div class="vault-card rounded-3xl p-7 space-y-3 border-goldleaf/30">
                <span class="font-mono text-xs text-goldleaf font-bold">02 // INFLEXIÓN</span>
                <h2 class="font-display text-xl font-bold text-pearl">Automejora autónoma</h2>
                <p class="text-sm text-pearl/75 leading-relaxed">
                    Cada vez que el sistema optimiza sus propios algoritmos sin ayuda humana, acelera aún más la llegada de la siguiente generación.
                </p>
            </div>

            <div class="vault-card rounded-3xl p-7 space-y-3">
                <span class="font-mono text-xs text-aurora font-bold">03 // RESULTADO</span>
                <h2 class="font-display text-xl font-bold text-pearl">Superinteligencia</h2>
                <p class="text-sm text-pearl/75 leading-relaxed">
                    Emerge una inteligencia millones de veces más lista que todas las mentes de la Tierra juntas, con impacto decisivo en la humanidad.
                </p>
            </div>
        </div>
    </section>

    <!-- 02. Panel Interactivo de Comparación -->
    <section id="panel-l" class="py-12 sm:py-16 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 no-print">
        <div class="vault-card rounded-3xl p-7 sm:p-10 space-y-6">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-b border-aurora/15 pb-4">
                <div>
                    <span class="font-mono text-xs text-aurora uppercase tracking-widest">02 // Vista Comparativa</span>
                    <h2 class="font-display text-2xl sm:text-3xl font-bold text-pearl mt-1">Evolución del control humano</h2>
                </div>
                <div class="flex gap-2">
                    <button onclick="cambiarFaseL(0)" id="fase-l-0" class="px-4 py-2 rounded-full text-xs font-bold bg-aurora text-abyss cursor-pointer transition">
                        Asistida
                    </button>
                    <button onclick="cambiarFaseL(1)" id="fase-l-1" class="px-4 py-2 rounded-full text-xs font-bold bg-abyss border border-aurora/30 text-pearl hover:border-aurora cursor-pointer transition">
                        Autónoma
                    </button>
                    <button onclick="cambiarFaseL(2)" id="fase-l-2" class="px-4 py-2 rounded-full text-xs font-bold bg-abyss border border-aurora/30 text-pearl hover:border-aurora cursor-pointer transition">
                        Superinteligente
                    </button>
                </div>
            </div>

            <div class="bg-abyss/70 border border-aurora/15 rounded-2xl p-6 space-y-2">
                <span id="fase-l-tag" class="font-mono text-xs text-goldleaf uppercase">NIVEL 01 • ASISTENCIA</span>
                <h3 id="fase-l-titulo" class="font-display text-2xl text-pearl">IA programada por personas</h3>
                <p id="fase-l-desc" class="text-sm sm:text-base text-pearl/80 leading-relaxed">
                    La IA ayuda a resolver problemas concretos, redactar y analizar datos, pero toda mejora estructural sigue en manos de equipos humanos.
                </p>
            </div>
        </div>
    </section>

    <!-- 03. Postura de Elon Musk -->
    <section id="musk-l" class="py-12 sm:py-16 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="vault-card rounded-3xl p-8 sm:p-12 border-l-4 border-l-goldleaf grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-8 space-y-4">
                <span class="font-mono text-xs text-goldleaf uppercase tracking-widest">03 // Perspectiva Actual</span>
                <h2 class="font-display text-3xl sm:text-4xl font-bold text-pearl">Elon Musk: “Este avance ha llegado”</h2>
                <p class="text-pearl/80 text-sm sm:text-base leading-relaxed">
                    Empresarios tecnológicos como <strong>Elon Musk</strong> señalan que la era de la Singularidad ya está en marcha. El aumento acelerado de la capacidad de cómputo y el avance de sistemas capaces de razonar y escribir código de forma autónoma respaldan la idea de que vivimos el inicio de un cambio histórico.
                </p>
            </div>
            <div class="lg:col-span-4 bg-abyss/80 border border-aurora/20 rounded-2xl p-6 font-mono text-xs space-y-3 text-pearl/85">
                <p><i class="fa-solid fa-check text-aurora mr-2"></i>Cómputo a gran escala</p>
                <p><i class="fa-solid fa-check text-aurora mr-2"></i>Autonomía creciente</p>
                <p><i class="fa-solid fa-shield-halved text-goldleaf mr-2"></i>Seguridad y ética urgentes</p>
            </div>
        </div>
    </section>

    <!-- 04. Guion para Avatar con Voz Clonada (Máx. 2 Minutos) -->
    <section id="guion-l" class="py-12 sm:py-16 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 no-print">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
            <div>
                <span class="font-mono text-xs text-aurora uppercase tracking-widest">04 // Video con Avatar</span>
                <h2 class="font-display text-2xl sm:text-3xl font-bold text-pearl mt-1">Guion para Voz Clonada (Máx. 2 Min)</h2>
                <p class="text-xs sm:text-sm text-pearl/70 mt-1">
                    Duración estimada: ~1 minuto 40 segundos. Ideal para acompañar con imágenes y videos de apoyo.
                </p>
            </div>
            <button onclick="copiarGuionL()" class="bg-goldleaf hover:bg-amber-300 text-abyss font-bold px-5 py-2.5 rounded-full text-xs sm:text-sm transition flex items-center gap-2 self-start sm:self-auto cursor-pointer">
                <i class="fa-regular fa-copy"></i>
                <span>Copiar Guion</span>
            </button>
        </div>

        <div id="texto-guion-l" class="vault-card rounded-3xl p-6 sm:p-8 space-y-4 text-sm sm:text-base text-pearl/85 leading-relaxed">
            <p><strong class="font-mono text-aurora">[0:00 - 0:25]</strong> Imagina el momento en el futuro cercano llamado la Singularidad: cuando la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y logra mejorarse a sí misma sin ayuda humana.</p>
            <p><strong class="font-mono text-aurora">[0:25 - 0:55]</strong> Con cada mejora automática, su capacidad se dispara. Así nace una Superinteligencia millones de veces más lista que todas las mentes de la Tierra juntas.</p>
            <p><strong class="font-mono text-aurora">[0:55 - 1:25]</strong> Según empresarios tecnológicos como Elon Musk, este avance ya ha llegado. Esto abre grandes oportunidades científicas, pero también nos exige garantizar que siempre beneficie a la humanidad.</p>
            <p><strong class="font-mono text-aurora">[1:25 - 1:40]</strong> Comprender la Singularidad hoy es esencial para prepararnos frente al futuro que ya comenzó.</p>
        </div>
    </section>

    <!-- 05. Fuentes de Información -->
    <section id="fuentes-l" class="py-12 sm:py-16 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 border-t border-aurora/15">
        <div class="mb-6">
            <span class="font-mono text-xs text-goldleaf uppercase tracking-widest">05 // Referencias</span>
            <h2 class="font-display text-2xl sm:text-3xl font-bold text-pearl mt-1">Fuentes de Información</h2>
            <p class="text-xs sm:text-sm text-pearl/70 mt-1">Incluidas automáticamente al exportar o guardar como .PDF.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-sm text-pearl/85">
            <div class="vault-card p-4 rounded-2xl">
                <strong>1.</strong> Bostrom, N. (2014). <em>Superintelligence: Paths, Dangers, Strategies</em>. Oxford University Press.
            </div>
            <div class="vault-card p-4 rounded-2xl">
                <strong>2.</strong> Vinge, V. (1993). <em>The Coming Technological Singularity</em>. NASA / Vision-21 Symposium.
            </div>
            <div class="vault-card p-4 rounded-2xl">
                <strong>3.</strong> Kurzweil, R. (2005 / 2024). <em>The Singularity Is Near</em> y <em>The Singularity Is Nearer</em>. Viking.
            </div>
            <div class="vault-card p-4 rounded-2xl">
                <strong>4.</strong> Good, I. J. (1965). <em>Speculations Concerning the First Ultraintelligent Machine</em>. Advances in Computers.
            </div>
            <div class="vault-card p-4 rounded-2xl md:col-span-2">
                <strong>5.</strong> Musk, E. y reportes recientes sobre cómputo, IA avanzada y transición hacia la Superinteligencia (2024–2026).
            </div>
        </div>
    </section>

    <footer class="py-8 text-center text-xs font-mono text-pearl/50 no-print">
        AURORA.ASI • La Superinteligencia en la Era de la Singularidad (Edición L)
    </footer>

    <script>
        function avisarL(msg) {
            const box = document.getElementById('toast-l');
            const txt = document.getElementById('toast-l-msg');
            txt.textContent = msg;
            box.classList.remove('opacity-0', 'translate-y-6');
            setTimeout(() => {
                box.classList.add('opacity-0', 'translate-y-6');
            }, 3000);
        }

        function exportarPDF_L() {
            avisarL('Preparando documento para guardar en .PDF...');
            setTimeout(() => {
                window.print();
            }, 350);
        }

        function copiarGuionL() {
            const texto = document.getElementById('texto-guion-l').innerText;
            const area = document.createElement('textarea');
            area.value = texto;
            area.style.position = 'fixed';
            area.style.opacity = '0';
            document.body.appendChild(area);
            area.select();
            try {
                document.execCommand('copy');
                avisarL('Guion copiado para tu avatar.');
            } catch (e) {
                avisarL('No se pudo copiar el guion.');
            }
            document.body.removeChild(area);
        }

        const fasesL = [
            {
                tag: "NIVEL 01 • ASISTENCIA",
                titulo: "IA programada por personas",
                desc: "La IA ayuda a resolver problemas concretos, redactar y analizar datos, pero toda mejora estructural sigue en manos de equipos humanos."
            },
            {
                tag: "NIVEL 02 • AUTOMEJORA",
                titulo: "Evolución sin ayuda humana",
                desc: "El sistema analiza su propio código, corrige sus fallos y diseña versiones superiores cada vez más rápido sin depender de programadores."
            },
            {
                tag: "NIVEL 03 • SUPERINTELIGENCIA",
                titulo: "Millones de veces la mente colectiva",
                desc: "Una mente artificial supera ampliamente toda la inteligencia combinada de la Tierra, abriendo una nueva era científica y social."
            }
        ];

        function cambiarFaseL(idx) {
            const f = fasesL[idx];
            document.getElementById('fase-l-tag').textContent = f.tag;
            document.getElementById('fase-l-titulo').textContent = f.titulo;
            document.getElementById('fase-l-desc').textContent = f.desc;

            for (let i = 0; i < 3; i++) {
                const btn = document.getElementById(`fase-l-${i}`);
                if (i === idx) {
                    btn.className = "px-4 py-2 rounded-full text-xs font-bold bg-aurora text-abyss cursor-pointer transition";
                } else {
                    btn.className = "px-4 py-2 rounded-full text-xs font-bold bg-abyss border border-aurora/30 text-pearl hover:border-aurora cursor-pointer transition";
                }
            }
        }
    </script>
</body>
</html>