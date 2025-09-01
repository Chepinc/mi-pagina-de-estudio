<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Explorador Interactivo de Derecho Agrario</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css" xintegrity="sha512-..." crossorigin="anonymous" referrerpolicy="no-referrer" />
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f9fc;
            color: #2c3e50;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 400px;
            }
        }
    </style>
</head>
<body class="antialiased">

    <header class="bg-white/80 backdrop-blur-md shadow-sm sticky top-0 z-50">
        <nav class="container mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <div class="flex items-center">
                    <span class="font-bold text-xl text-orange-600">Derecho Agrario</span>
                    <span class="ml-2 px-2 py-1 bg-orange-200 text-orange-800 text-xs font-bold uppercase rounded-full">By Eddy</span>
                </div>
                <div class="hidden md:block">
                    <div class="ml-10 flex items-baseline space-x-4">
                        <a href="#inicio" class="text-stone-600 hover:text-orange-600 px-3 py-2 rounded-md text-sm font-medium transition-colors">Inicio</a>
                        <a href="#fundamentos" class="text-stone-600 hover:text-orange-600 px-3 py-2 rounded-md text-sm font-medium transition-colors">Fundamentos</a>
                        <a href="#conceptos" class="text-stone-600 hover:text-orange-600 px-3 py-2 rounded-md text-sm font-medium transition-colors">Conceptos Jurídicos</a>
                        <a href="#evolucion" class="text-stone-600 hover:text-orange-600 px-3 py-2 rounded-md text-sm font-medium transition-colors">Evolución Histórica</a>
                        <a href="#teorias" class="text-stone-600 hover:text-orange-600 px-3 py-2 rounded-md text-sm font-medium transition-colors">Teorías y Doctrinas</a>
                        <a href="#relaciones" class="text-stone-600 hover:text-orange-600 px-3 py-2 rounded-md text-sm font-medium transition-colors">Relaciones y Fuentes</a>
                    </div>
                </div>
                <div class="-mr-2 flex md:hidden">
                    <button id="mobile-menu-button" type="button" class="bg-stone-200 inline-flex items-center justify-center p-2 rounded-md text-stone-600 hover:text-white hover:bg-orange-600 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-offset-stone-100 focus:ring-white" aria-controls="mobile-menu" aria-expanded="false">
                        <span class="sr-only">Abrir menú principal</span>
                        <svg class="block h-6 w-6" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
                        </svg>
                        <svg class="hidden h-6 w-6" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
                        </svg>
                    </button>
                </div>
            </div>
            <div class="md:hidden hidden" id="mobile-menu">
                <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
                    <a href="#inicio" class="text-stone-600 hover:bg-orange-600 hover:text-white block px-3 py-2 rounded-md text-base font-medium">Inicio</a>
                    <a href="#fundamentos" class="text-stone-600 hover:bg-orange-600 hover:text-white block px-3 py-2 rounded-md text-base font-medium">Fundamentos</a>
                    <a href="#conceptos" class="text-stone-600 hover:bg-orange-600 hover:text-white block px-3 py-2 rounded-md text-base font-medium">Conceptos Jurídicos</a>
                    <a href="#evolucion" class="text-stone-600 hover:bg-orange-600 hover:text-white block px-3 py-2 rounded-md text-base font-medium">Evolución Histórica</a>
                    <a href="#teorias" class="text-stone-600 hover:bg-orange-600 hover:text-white block px-3 py-2 rounded-md text-base font-medium">Teorías y Doctrinas</a>
                    <a href="#relaciones" class="text-stone-600 hover:bg-orange-600 hover:text-white block px-3 py-2 rounded-md text-base font-medium">Relaciones y Fuentes</a>
                </div>
            </div>
        </nav>
    </header>

    <main class="container mx-auto px-4 sm:px-6 lg:px-8 py-8">

        <section id="inicio" class="py-12 md:py-20 text-center">
            <h1 class="text-4xl md:text-5xl font-bold tracking-tight text-orange-600 mb-4">Explorador Interactivo de Derecho Agrario</h1>
            <div class="flex flex-col items-center justify-center space-y-4 mb-8">
                <a href="https://www.instagram.com/iameddy_v" target="_blank" class="flex items-center px-6 py-3 rounded-full text-white font-semibold text-lg transition-transform transform hover:scale-105" style="background: linear-gradient(45deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888);">
                    <i class="fab fa-instagram mr-2"></i> @iameddy_v
                </a>
                <p class="text-lg md:text-xl text-stone-600">
                    Bienvenido a este intento de página web, acá encontrarás material de estudio resumido para derecho agrario. <span>😊</span>
                </p>
            </div>
        </section>

        <section id="fundamentos" class="py-16 bg-white rounded-xl shadow-lg">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center">
                    <h2 class="text-3xl font-bold text-orange-600">Fundamentos y Conceptos Esenciales</h2>
                    <p class="mt-4 text-lg text-stone-600">
                        Aquí exploramos las definiciones y orígenes que forman la base del Derecho Agrario y Ambiental. Estos conceptos son cruciales para entender el propósito y el alcance de esta rama jurídica. 
                    </p>
                </div>
                <div class="mt-12 grid gap-8 md:grid-cols-2 lg:grid-cols-3">
                    <div class="p-6 bg-stone-100 rounded-lg border border-stone-200 hover:shadow-xl transition-shadow">
                        <h3 class="text-xl font-bold text-orange-800">Origen del Derecho Agrario</h3>
                        <p class="mt-2 text-stone-600">Sus raíces se encuentran en textos antiguos que buscaban regular la tenencia y el uso de la tierra, como el <span class="font-semibold">Código de Hammurabi</span> y la <span class="font-semibold">Ley de las XII Tablas</span>, demostrando su importancia histórica para la organización social.</p>
                    </div>
                    <div class="p-6 bg-stone-100 rounded-lg border border-stone-200 hover:shadow-xl transition-shadow">
                        <h3 class="text-xl font-bold text-orange-800">Definición de 'Agricultura'</h3>
                        <p class="mt-2 text-stone-600">Proveniente del latín, se refiere al arte, ciencia e industria de <span class="font-semibold">explotar plantas y animales</span> para el beneficio humano. Es el pilar de la actividad agraria. </p>
                    </div>
                    <div class="p-6 bg-stone-100 rounded-lg border border-stone-200 hover:shadow-xl transition-shadow">
                        <h3 class="text-xl font-bold text-orange-800">Alcance de 'Agrario'</h3>
                        <p class="mt-2 text-stone-600">Este término va más allá del cultivo. Abarca todo lo perteneciente al campo, incluyendo las <span class="font-semibold">relaciones sociales, económicas y productivas</span> que se desarrollan en el entorno rural.</p>
                    </div>
                    <div class="p-6 bg-stone-100 rounded-lg border border-stone-200 hover:shadow-xl transition-shadow">
                        <h3 class="text-xl font-bold text-orange-800">Aspiración del Derecho Agrario</h3>
                        <p class="mt-2 text-stone-600">Su meta principal es la justicia social y la paz en el campo, buscando que los conflictos se resuelvan a través de <span class="font-semibold">acuerdos que fomenten la buena relación</span> entre comunidades. </p>
                    </div>
                    <div class="p-6 bg-stone-100 rounded-lg border border-stone-200 hover:shadow-xl transition-shadow">
                        <h3 class="text-xl font-bold text-orange-800">Auge en América</h3>
                        <p class="mt-2 text-stone-600">Tuvo un gran desarrollo en las civilizaciones <span class="font-semibold">Maya, Azteca e Inca</span>, las cuales crearon complejos sistemas de distribución y tenencia de la tierra, fundamentales para sus imperios.</p>
                    </div>
                    <div class="p-6 bg-stone-100 rounded-lg border border-stone-200 hover:shadow-xl transition-shadow">
                        <h3 class="text-xl font-bold text-orange-800">Derecho Ambiental</h3>
                        <p class="mt-2 text-stone-600">Institución que regula la interacción humana con la naturaleza. Comprende sistemas <span class="font-semibold">atmosféricos, hídricos, bióticos</span> y recursos naturales y culturales.</p>
                    </div>
                </div>
            </div>
        </section>
        
        <section id="conceptos" class="py-16">
            <div class="text-center">
                <h2 class="text-3xl font-bold text-orange-600">Conceptos Jurídicos Clave</h2>
                <p class="mt-4 text-lg text-stone-600 max-w-3xl mx-auto">
                    Para entender cómo funciona el sistema legal, es vital diferenciar entre las normas que definen nuestros derechos y las que establecen cómo aplicarlos. A continuación, se detalla la distinción entre Derecho Sustantivo y Adjetivo. </p>
            </div>
            <div class="mt-12 grid grid-cols-1 md:grid-cols-2 gap-8 items-start">
                <div class="bg-white p-8 rounded-xl shadow-lg border-l-4 border-teal-500 hover:shadow-2xl transition-shadow">
                    <h3 class="text-2xl font-bold text-stone-800">Derecho Sustantivo</h3>
                    <p class="text-lg font-medium text-stone-500 mt-1">El "Qué" de la Ley</p>
                    <p class="mt-4 text-stone-600">Define los derechos y obligaciones de las personas. Son las normas que establecen el fondo de lo que es legal o ilegal, permitido o prohibido.</p>
                    <div class="mt-4 bg-teal-50 border border-teal-200 text-teal-800 p-4 rounded-lg">
                        <span class="font-bold">Ejemplo:</span> El Código Penal, que tipifica qué acciones son consideradas delitos.
                    </div>
                </div>
                 <div class="bg-white p-8 rounded-xl shadow-lg border-l-4 border-orange-500 hover:shadow-2xl transition-shadow">
                    <h3 class="text-2xl font-bold text-stone-800">Derecho Adjetivo</h3>
                     <p class="text-lg font-medium text-stone-500 mt-1">El "Cómo" de la Ley</p>
                    <p class="mt-4 text-stone-600">También llamado Derecho Procesal, establece los procedimientos y mecanismos para hacer valer los derechos sustantivos ante los tribunales.</p>
                    <div class="mt-4 bg-orange-50 border border-orange-200 text-orange-800 p-4 rounded-lg">
                        <span class="font-bold">Ejemplo:</span> El Código Procesal Penal, que dicta los pasos a seguir durante un juicio.
                    </div>
                </div>
            </div>
        </section>

        <section id="evolucion" class="py-16 bg-white rounded-xl shadow-lg">
            <div class="text-center">
                <h2 class="text-3xl font-bold text-orange-600">Evolución Histórica de la Producción Agraria</h2>
                <p class="mt-4 text-lg text-stone-600 max-w-3xl mx-auto">
                    La relación del ser humano con la tierra ha cambiado drásticamente a lo largo de la historia. Cada sistema de producción ha tenido características únicas que definieron la sociedad de su tiempo. Haz clic en cada etapa para ver sus rasgos distintivos. </p>
            </div>
            <div class="mt-12">
                <div class="flex flex-wrap justify-center gap-2 md:gap-4" id="timeline-controls">
                    <button data-period="primitivo" class="timeline-btn bg-orange-600 text-white px-4 py-2 rounded-full font-semibold transition-colors duration-300">Primitivo</button>
                    <button data-period="esclavista" class="timeline-btn bg-stone-200 text-stone-700 px-4 py-2 rounded-full font-semibold transition-colors duration-300">Esclavista</button>
                    <button data-period="feudal" class="timeline-btn bg-stone-200 text-stone-700 px-4 py-2 rounded-full font-semibold transition-colors duration-300">Feudal</button>
                    <button data-period="capitalista" class="timeline-btn bg-stone-200 text-stone-700 px-4 py-2 rounded-full font-semibold transition-colors duration-300">Capitalista</button>
                    <button data-period="socialista" class="timeline-btn bg-stone-200 text-stone-700 px-4 py-2 rounded-full font-semibold transition-colors duration-300">Socialista</button>
                </div>
                <div id="timeline-content" class="mt-8 p-8 bg-stone-100 rounded-lg border border-stone-200 min-h-[200px] transition-opacity duration-500">
                </div>
            </div>
        </section>

        <section id="teorias" class="py-16">
            <div class="text-center">
                <h2 class="text-3xl font-bold text-orange-600">Teorías y Doctrinas Políticas</h2>
                <p class="mt-4 text-lg text-stone-600 max-w-3xl mx-auto">
                    Diferentes ideologías han moldeado la forma en que se organiza la producción y la propiedad. El siguiente gráfico compara las características clave del Capitalismo, Socialismo y Comunismo.  Adicionalmente, se explora el concepto de plusvalía y el fascismo.
                </p>
            </div>
            <div class="mt-12 grid grid-cols-1 lg:grid-cols-2 gap-8 items-center">
                <div class="chart-container">
                    <canvas id="doctrinasChart"></canvas>
                </div>
                <div class="space-y-6">
                    <div class="bg-white p-6 rounded-lg shadow-md hover:shadow-xl transition-shadow">
                        <h3 class="font-bold text-xl text-stone-800">Teoría Marxista: Intereses Latifundistas</h3>
                        <p class="text-stone-600 mt-2">Dentro de la teoría marxista, se consideran un elemento negativo porque la concentración de tierra en pocas manos (latifundio) genera desigualdad y explotación del campesinado, perpetuando un sistema de clases.</p>
                    </div>
                     <div class="bg-white p-6 rounded-lg shadow-md hover:shadow-xl transition-shadow">
                        <h3 class="font-bold text-xl text-stone-800">Plusvalía</h3>
                        <p class="text-stone-600 mt-2">Es el valor que el trabajo del obrero asalariado crea por encima del valor de su propia fuerza de trabajo. Según Marx, este excedente es apropiado gratuitamente por el capitalista, siendo la base de la explotación en el sistema capitalista. </p>
                    </div>
                     <div class="bg-white p-6 rounded-lg shadow-md hover:shadow-xl transition-shadow">
                        <h3 class="font-bold text-xl text-stone-800">Fascismo</h3>
                        <p class="text-stone-600 mt-2">Movimiento político totalitario, antidemocrático y de extrema derecha que surgió en Italia con Mussolini. Se caracteriza por la supresión de la oposición y un fuerte control estatal sobre la sociedad y la economía.</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="relaciones" class="py-16 bg-white rounded-xl shadow-lg">
             <div class="text-center">
                <h2 class="text-3xl font-bold text-orange-600">Relaciones y Fuentes del Derecho</h2>
                <p class="mt-4 text-lg text-stone-600 max-w-3xl mx-auto">
                    El Derecho Agrario no es una isla; se interconecta con otras ramas del derecho y se nutre de diversas fuentes para su creación e interpretación. Esta sección explora esas conexiones y los fundamentos que le dan forma. </p>
            </div>
            <div class="mt-12 grid grid-cols-1 md:grid-cols-2 gap-12">
                <div>
                    <h3 class="text-2xl font-bold text-stone-800 mb-6 text-center">Relación con otras Ramas</h3>
                    <div class="space-y-4">
                        <div class="bg-stone-100 p-4 rounded-lg border border-stone-200 hover:scale-105 transition-transform">
                            <h4 class="font-bold text-teal-700">Derecho Constitucional</h4>
                            <p class="text-stone-600">Establece los principios fundamentales sobre la propiedad y la función social de la tierra.</p>
                        </div>
                        <div class="bg-stone-100 p-4 rounded-lg border border-stone-200 hover:scale-105 transition-transform">
                            <h4 class="font-bold text-teal-700">Derecho Administrativo</h4>
                            <p class="text-stone-600">Regula la actuación de las instituciones públicas encargadas de la política agraria.</p>
                        </div>
                        <div class="bg-stone-100 p-4 rounded-lg border border-stone-200 hover:scale-105 transition-transform">
                            <h4 class="font-bold text-teal-700">Derecho Civil</h4>
                            <p class="text-stone-600">Norma los contratos, sucesiones y otros actos jurídicos relacionados con la propiedad rural.</p>
                        </div>
                         <div class="bg-stone-100 p-4 rounded-lg border border-stone-200 hover:scale-105 transition-transform">
                            <h4 class="font-bold text-teal-700">Derecho Penal</h4>
                            <p class="text-stone-600">Sanciona los delitos que atentan contra la propiedad agraria o los recursos naturales.</p>
                        </div>
                    </div>
                </div>
                <div>
                    <h3 class="text-2xl font-bold text-stone-800 mb-6 text-center">Fuentes del Derecho Agrario</h3>
                     <div class="space-y-4">
                        <div class="bg-stone-100 p-4 rounded-lg border border-stone-200 hover:scale-105 transition-transform">
                            <h4 class="font-bold text-orange-700">Fuentes Formales</h4>
                            <p class="text-stone-600">Son los procesos de creación de las normas: la legislación, la costumbre y la jurisprudencia.</p>
                        </div>
                        <div class="bg-stone-100 p-4 rounded-lg border border-stone-200 hover:scale-105 transition-transform">
                            <h4 class="font-bold text-orange-700">Fuentes Reales</h4>
                            <p class="text-stone-600">Se refieren a los factores y elementos sociales, económicos y políticos que determinan el contenido de las normas.</p>
                        </div>
                        <div class="bg-stone-100 p-4 rounded-lg border border-stone-200 hover:scale-105 transition-transform">
                            <h4 class="font-bold text-orange-700">Fuentes Históricas</h4>
                            <p class="text-stone-600">Son los documentos, leyes e instituciones del pasado que sirven de base para el derecho actual.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <footer class="bg-stone-800 text-stone-300">
        <div class="container mx-auto py-4 px-5 text-center">
            <p>Herramienta de estudio interactiva. Contenido basado en el "Cuestionario Agrario 1.0".</p>
        </div>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            
            const mobileMenuButton = document.getElementById('mobile-menu-button');
            const mobileMenu = document.getElementById('mobile-menu');
            mobileMenuButton.addEventListener('click', () => {
                const isExpanded = mobileMenuButton.getAttribute('aria-expanded') === 'true';
                mobileMenuButton.setAttribute('aria-expanded', !isExpanded);
                mobileMenu.classList.toggle('hidden');
                mobileMenuButton.querySelectorAll('svg').forEach(svg => svg.classList.toggle('hidden'));
            });
            
            document.querySelectorAll('#mobile-menu a').forEach(link => {
                link.addEventListener('click', () => {
                     mobileMenuButton.setAttribute('aria-expanded', 'false');
                     mobileMenu.classList.add('hidden');
                     mobileMenuButton.querySelectorAll('svg').forEach(svg => svg.classList.toggle('hidden'));
                });
            });

            const timelineData = {
                primitivo: {
                    title: "Sociedad Primitiva",
                    points: [
                        "La propiedad sobre los medios de producción era común.",
                        "El trabajo y el consumo eran colectivos.",
                        "Se inventaron herramientas básicas como el arco, la flecha y el palo.",
                        "Nace la agricultura primitiva y la ganadería.",
                    ]
                },
                esclavista: {
                    title: "Régimen Esclavista",
                    points: [
                        "Nace la propiedad privada sobre los medios de producción y sobre las personas (esclavos).",
                        "División de la sociedad en clases: hombres libres y esclavos.",
                        "Surge la 'economía natural', donde la producción se consume en la misma hacienda.",
                        "Aparece la usura y el préstamo como forma de someter a los deudores a la esclavitud.",
                    ]
                },
                feudal: {
                    title: "Régimen Feudal",
                    points: [
                        "La base de la producción es la propiedad del señor feudal sobre la tierra.",
                        "Los siervos tienen una propiedad incompleta sobre sí mismos y trabajan la tierra a cambio de protección.",
                        "El tiempo de trabajo se divide en 'necesario' (para el sustento del siervo) y 'adicional' (para el señor feudal).",
                        "Existían rentas en trabajo, en especie y finalmente en dinero, marcando la transición al capitalismo.",
                    ]
                },
                capitalista: {
                    title: "Sistema Capitalista",
                    points: [
                        "Basado en la propiedad privada de los medios de producción y el capital como generador de riqueza.",
                        "Surge una clase desposeída (proletariado) que vende su fuerza de trabajo por un salario.",
                        "La ley económica fundamental es la plusvalía.",
                        "Los sujetos agrarios son el proletariado agrícola y los campesinos (pobres y medios).",
                    ]
                },
                socialista: {
                    title: "Sistema Socialista",
                    points: [
                        "Propugna la propiedad y administración de los medios de producción por parte de la clase trabajadora.",
                        "Busca la eliminación de las clases sociales y la distribución equitativa de la riqueza.",
                        "Puede ser estatal (nacionalización y planificación económica) o no estatal (propiedad comunitaria).",
                        "Cuba fue el primer país socialista en América Latina."
                    ]
                }
            };

            const timelineControls = document.getElementById('timeline-controls');
            const timelineContent = document.getElementById('timeline-content');
            const timelineButtons = document.querySelectorAll('.timeline-btn');

            function updateTimeline(period) {
                const data = timelineData[period];
                timelineContent.style.opacity = 0;

                setTimeout(() => {
                    let contentHTML = `<h3 class="text-2xl font-bold text-orange-700 mb-4">${data.title}</h3>`;
                    contentHTML += '<ul class="list-disc list-inside space-y-2 text-stone-600">';
                    data.points.forEach(point => {
                        contentHTML += `<li>${point}</li>`;
                    });
                    contentHTML += '</ul>';
                    timelineContent.innerHTML = contentHTML;
                    timelineContent.style.opacity = 1;
                }, 300);

                timelineButtons.forEach(btn => {
                    if (btn.dataset.period === period) {
                        btn.classList.remove('bg-stone-200', 'text-stone-700');
                        btn.classList.add('bg-orange-600', 'text-white');
                    } else {
                        btn.classList.remove('bg-orange-600', 'text-white');
                        btn.classList.add('bg-stone-200', 'text-stone-700');
                    }
                });
            }

            timelineControls.addEventListener('click', (e) => {
                if (e.target.classList.contains('timeline-btn')) {
                    const period = e.target.dataset.period;
                    updateTimeline(period);
                }
            });

            updateTimeline('primitivo');

            const ctx = document.getElementById('doctrinasChart').getContext('2d');
            const doctrinasChart = new Chart(ctx, {
                type: 'radar',
                data: {
                    labels: ['Propiedad Privada', 'Control Estatal', 'Igualdad Social', 'Libertad de Mercado'],
                    datasets: [{
                        label: 'Capitalismo',
                        data: [9, 2, 3, 9],
                        backgroundColor: 'rgba(255, 140, 0, 0.2)',
                        borderColor: 'rgba(255, 140, 0, 1)',
                        borderWidth: 2
                    }, {
                        label: 'Socialismo',
                        data: [3, 8, 8, 2],
                        backgroundColor: 'rgba(220, 20, 60, 0.2)',
                        borderColor: 'rgba(220, 20, 60, 1)',
                        borderWidth: 2
                    },{
                        label: 'Comunismo (Teórico)',
                        data: [0, 10, 10, 0],
                        backgroundColor: 'rgba(0, 128, 0, 0.2)',
                        borderColor: 'rgba(0, 128, 0, 1)',
                        borderWidth: 2
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        r: {
                            angleLines: {
                                color: 'rgba(0, 0, 0, 0.1)'
                            },
                            grid: {
                                color: 'rgba(0, 0, 0, 0.1)'
                            },
                            pointLabels: {
                                font: {
                                    size: 12,
                                    weight: 'bold'
                                },
                                color: '#44403c'
                            },
                            ticks: {
                                backdropColor: 'rgba(255, 255, 255, 0.75)',
                                color: '#57534e',
                                stepSize: 2
                            },
                            suggestedMin: 0,
                            suggestedMax: 10
                        }
                    },
                    plugins: {
                        legend: {
                            position: 'top',
                        },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    let label = context.dataset.label || '';
                                    if (label) {
                                        label += ': ';
                                    }
                                    if (context.parsed.r !== null) {
                                        label += context.parsed.r;
                                    }
                                    return label;
                                }
                            }
                        }
                    }
                }
            });
        });
    </script>
</body>
</html>
