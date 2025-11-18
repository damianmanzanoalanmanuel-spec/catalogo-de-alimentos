# catalogo-de-alimentos
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Catálogo de Alimentos y Especias</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Chosen Palette: Warm Neutrals with Emerald Accent (bg-stone-50, white, text-stone-800, emerald-600) -->
    <!-- Application Structure Plan: A master-detail (sidebar + content area) SPA. The sidebar lists all 15 items for easy navigation. Clicking an item updates the main content area to show its detailed information (text and a chart). This structure was chosen for its high usability, allowing users to quickly explore the catalog and compare items without endless scrolling, directly addressing the goal of easy exploration and synthesis. -->
    <!-- Visualization & Content Choices: Report Info: "Zonas Principales de Cultivo" (Top 5 list). Goal: Visualize the ranking of top producers for the selected item. Viz Method: Horizontal Bar Chart (Chart.js on Canvas). Interaction: The chart dynamically updates when a new item is selected from the sidebar. Justification: A bar chart is the clearest way to visualize ranked data (Top 5 producers), making it far more digestible than a text list. Placeholder quantitative data (100-30) is used to represent the ranking visually. Textual data (Origen, Usos, etc.) is presented in clear, themed sections. CONFIRMING NO SVG/Mermaid. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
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
                height: 350px;
            }
        }
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="bg-stone-50 text-stone-800">

    <div class="flex h-screen">
        <aside class="w-full md:w-72 bg-white border-r border-stone-200 h-screen overflow-y-auto flex-shrink-0">
            <div class="p-4 border-b border-stone-200">
                <h1 class="text-xl font-bold text-emerald-700">Catálogo Global</h1>
                <p class="text-sm text-stone-500 mb-2">Alimentos y Especias</p>
                <p class="text-sm font-semibold text-stone-700">Alan Manuel Damian Manzano</p>
                <p class="text-xs text-stone-600">Matrícula: 383684</p>
                <p class="text-xs text-stone-600">Grupo: 11</p>
            </div>
            <nav>
                <ul id="itemList">
                </ul>
            </nav>
        </aside>

        <main id="mainContent" class="flex-1 h-screen overflow-y-auto p-6 md:p-10">
            <div class="max-w-6xl mx-auto">
                <section id="welcomeMessage" class="text-center p-10 bg-white rounded-lg shadow-md">
                    <h2 class="text-3xl font-bold text-emerald-700 mb-4">Bienvenido al Explorador Interactivo</h2>
                    <p class="text-lg text-stone-600">Por favor, selecciona un alimento o especia de la lista a la izquierda para ver sus detalles, usos culinarios y principales zonas de producción.</p>
                </section>
                
                <section id="itemDetail" class="hidden">
                    <h2 id="item-title" class="text-4xl font-bold text-emerald-700 mb-6 border-b pb-4 border-emerald-200"></h2>
                    
                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                        <div class="space-y-6">
                            <div class="bg-white p-6 rounded-lg shadow-md">
                                <h3 class="text-2xl font-semibold text-stone-700 mb-3">🌍 Origen e Historia</h3>
                                <p id="item-origen" class="text-stone-600 leading-relaxed"></p>
                            </div>

                            <div class="bg-white p-6 rounded-lg shadow-md">
                                <h3 class="text-2xl font-semibold text-stone-700 mb-3">🍳 Usos Culinarios Clave</h3>
                                <ul id="item-usos" class="list-disc list-inside text-stone-600 space-y-2 leading-relaxed">
                                </ul>
                            </div>

                            <div class="bg-white p-6 rounded-lg shadow-md">
                                <h3 class="text-2xl font-semibold text-stone-700 mb-3">☀️ Requisitos y Climas</h3>
                                <p id="item-climas" class="text-stone-600 leading-relaxed"></p>
                            </div>
                        </div>

                        <div class="space-y-6">
                            <div class="bg-white p-6 rounded-lg shadow-md">
                                <h3 class="text-2xl font-semibold text-stone-700 mb-4 text-center">🏆 Zonas Principales de Cultivo</h3>
                                <p class="text-sm text-stone-500 text-center mb-4">Visualización del ranking de los 5 mayores productores. (Datos representativos)</p>
                                <div class="chart-container">
                                    <canvas id="producersChart"></canvas>
                                </div>
                            </div>
                            
                            <div class="bg-white p-6 rounded-lg shadow-md">
                                <h3 class="text-2xl font-semibold text-stone-700 mb-3">🍎 Datos Nutricionales Destacados</h3>
                                <p id="item-datos" class="text-stone-600 leading-relaxed font-medium"></p>
                            </div>

                            <div class="bg-white p-6 rounded-lg shadow-md">
                                <h3 class="text-2xl font-semibold text-stone-700 mb-3">📚 Fuentes de Referencia</h3>
                                <ul id="item-fuentes" class="list-disc list-inside text-stone-500 text-sm space-y-1">
                                </ul>
                            </div>
                        </div>
                    </div>
                </section>
            </div>
        </main>
    </div>

    <script>
        const catalogData = {
            tomate: {
                title: "Tomate (Solanum lycopersicum)",
                origen: "El tomate es originario de América, específicamente de la región andina (Perú, Bolivia, Chile, Ecuador) y México, donde fue domesticado. Fue introducido en Europa tras la colonización.",
                usos: [
                    "**Bases:** Base principal para una inmensa variedad de salsas (marinara, boloñesa), guisos y sopas (gazpacho).",
                    "**Fresco:** Esencial en ensaladas y como ingrediente principal en platos como el pico de gallo.",
                    "**Dieta Mediterránea:** Es un pilar de la cocina mediterránea."
                ],
                climas: "El tomate prospera en climas cálidos y templados. Requiere temperaturas consistentes y mucha luz solar.",
                zonas: ["China", "India", "Turquía", "Estados Unidos", "México"],
                fuentes: [
                    "Gobierno de México - Secretaría de Agricultura y Desarrollo Rural",
                    "UAAN (Universidad Autónoma Agraria Antonio Narro)"
                ],
                datos: "Rico en vitamina C, potasio y licopeno (un potente antioxidante)."
            },
            maiz: {
                title: "Maíz (Zea mays)",
                origen: "El maíz es originario de Mesoamérica (especialmente la región central de México), donde fue domesticado a partir del teosinte hace miles de años. Fue el alimento básico de civilizaciones prehispánicas como los Olmecas y los Mayas.",
                usos: [
                    "**Bases:** Ingrediente principal de la masa para tortillas, tamales, sopes, y otros antojitos mexicanos.",
                    "**Harinas y Sémolas:** Se procesa para obtener harina (polenta en Italia, arepas en Sudamérica) y aceite.",
                    "**Fresco:** Consumido como elote (maíz tierno) o en preparaciones como esquites."
                ],
                climas: "Requiere climas cálidos a templados y abundante agua. Es sensible a las heladas.",
                zonas: ["Estados Unidos", "China", "Brasil", "Argentina", "México"],
                fuentes: [
                    "Estudios genéticos y arqueológicos sobre la domesticación en el Valle de Tehuacán, Puebla.",
                    "FAO (Organización de las Naciones Unidas para la Alimentación y la Agricultura)."
                ],
                datos: "Fuente de carbohidratos, fibra y vitaminas del grupo B."
            },
            pimienta: {
                title: "Pimienta Negra (Piper nigrum)",
                origen: "La pimienta negra, conocida como la \"Reina de las Especias\", es nativa de la región de los Ghats Occidentales en la India y del sudeste asiático. Fue un bien tan valioso en la Edad Media que se usó como moneda.",
                usos: [
                    "**Sazonador Universal:** Se utiliza en grano o molida para condimentar carnes, pescados, caldos, salsas y vegetales.",
                    "**Potenciador de Sabor:** Combina bien con casi cualquier especia, siendo esencial en mezclas como el *Garam Masala* de la India.",
                    "**Conservación:** Históricamente se usó como agente conservador de alimentos."
                ],
                climas: "Requiere climas tropicales cálidos y húmedos. Es una planta trepadora perenne que necesita soportes y sombra parcial para prosperar.",
                zonas: ["Vietnam", "Brasil", "Indonesia", "India", "Sri Lanka"],
                fuentes: [
                    "Estudios botánicos del género *Piper* en el subcontinente indio.",
                    "UNCTAD (Conferencia de las Naciones Unidas sobre Comercio y Desarrollo)."
                ],
                datos: "Contiene piperina, que tiene propiedades antioxidantes y mejora la absorción de nutrientes (como la curcumina)."
            },
            patata: {
                title: "Patata (Solanum tuberosum)",
                origen: "La patata o papa fue cultivada por primera vez entre los años 8000 y 5000 a. C. en la región de la Cordillera Andina, en lo que hoy es el sur de Perú y el noroeste de Bolivia.",
                usos: [
                    "**Versatilidad:** Se consume cocida, frita, asada, en puré, y es el ingrediente principal de guarniciones, sopas y platos emblemáticos (tortilla española, papas bravas).",
                    "**Industria:** Es la materia prima para la producción de almidón y vodka."
                ],
                climas: "Es muy adaptable, pero prefiere climas templados y frescos, y suelos francos o ligeramente arcillosos con buen drenaje.",
                zonas: ["China", "India", "Rusia", "Ucrania", "Estados Unidos"],
                fuentes: [
                    "Centro Internacional de la Papa (CIP), Lima, Perú.",
                    "Estudios de la FAO sobre seguridad alimentaria global."
                ],
                datos: "Fuente de carbohidratos, potasio y vitamina C (especialmente si se consume con piel)."
            },
            cacao: {
                title: "Cacao (Theobroma cacao)",
                origen: "El cacao es nativo de la cuenca del Amazonas y fue domesticado en Mesoamérica (posiblemente por los olmecas y mayas) en lo que hoy es México y Centroamérica. Los aztecas lo usaban como bebida sagrada (*xocolatl*) y como moneda.",
                usos: [
                    "**Bebidas:** Se consume como bebida caliente (chocolate tradicional, atole) o fría.",
                    "**Confitería:** Base para tabletas, bombones y repostería.",
                    "**Salado:** En México, es un ingrediente esencial en salsas complejas como el **Mole Poblano**."
                ],
                climas: "Requiere climas tropicales húmedos, mucha sombra (es un cultivo de sotobosque) y temperaturas cálidas constantes.",
                zonas: ["Costa de Marfil", "Ghana", "Indonesia", "Ecuador", "Camerún"],
                fuentes: [
                    "Investigaciones del ICCO (Organización Internacional del Cacao).",
                    "Estudios etnobotánicos de Mesoamérica."
                ],
                datos: "Alto contenido de antioxidantes (flavanoles), hierro y magnesio."
            },
            vainilla: {
                title: "Vainilla (Vanilla planifolia)",
                origen: "La vainilla es el fruto de una orquídea trepadora originaria de la región de Papantla, Veracruz, México. Fueron los totonacas los primeros en cultivarla y procesarla.",
                usos: [
                    "**Aromatizante:** Esencial en la repostería, helados, chocolates y postres.",
                    "**Perfumería:** Ampliamente usada en la industria de la perfumería por su capacidad para realzar aromas dulces.",
                    "**Bebidas:** Utilizada para aromatizar café y licores."
                ],
                climas: "Requiere climas tropicales muy cálidos y húmedos y sombra. Su polinización es laboriosa, haciéndose mayoritariamente a mano, lo que eleva su costo.",
                zonas: ["Madagascar", "Indonesia", "China", "México", "Papúa Nueva Guinea"],
                fuentes: [
                    "III Congreso Internacional de Vainilla, Universidad Veracruzana.",
                    "Estudios sobre el proceso de \"beneficiado\" (curado) de la vaina."
                ],
                datos: "Aporta sabor con mínimas calorías; contiene vainillina, el compuesto principal de su aroma."
            },
            ajo: {
                title: "Ajo (Allium sativum)",
                origen: "El ajo es una planta perenne originaria de Asia Central y Occidental, probablemente en la región que incluye Irán e Irak. Su uso se remonta a más de 5,000 años y fue consumido por los constructores de las pirámides de Egipto.",
                usos: [
                    "**Base Aromática:** Es la base junto con la cebolla de sofritos y salsas en la cocina mediterránea, asiática y latinoamericana.",
                    "**Condimento:** Utilizado crudo (en aderezos) o cocido (en guisos y carnes).",
                    "**Medicinal:** Utilizado tradicionalmente en la medicina herbaria por sus propiedades."
                ],
                climas: "Es una planta rústica que prefiere climas templados, aunque tolera frío extremo. Requiere suelos francos o ligeros, ricos en materia orgánica y con excelente drenaje.",
                zonas: ["China", "India", "Corea del Sur", "Egipto", "España"],
                fuentes: [
                    "Ministerio de Agricultura, Pesca y Alimentación de España (MAPA).",
                    "Estudios moleculares sobre el origen de la especie *Allium longiscupis*."
                ],
                datos: "Rico en manganeso, vitamina B6 y alicina (compuesto de azufre responsable de su olor y beneficios para la salud)."
            },
            canela: {
                title: "Canela (Cinnamomum verum)",
                origen: "La canela, una de las especias más antiguas conocidas, es la corteza interna de un árbol perenne originario de Sri Lanka (antes Ceilán) y la costa de Malabar en la India.",
                usos: [
                    "**Repostería:** Fundamental en postres, pasteles, y bebidas calientes (café, chocolate).",
                    "**Platos Salados:** Ingrediente clave en guisos de carne, tajines del Norte de África y curry del subcontinente indio.",
                    "**Bebidas:** Usada para infusionar té y licores."
                ],
                climas: "Requiere un clima caliente y húmedo con lluvias bien distribuidas, en altitudes bajas. El suelo debe ser franco-arenoso y con buen drenaje.",
                zonas: ["Indonesia", "China", "Vietnam", "Sri Lanka", "Madagascar"],
                fuentes: [
                    "Instituto Nacional de Investigación Agropecuaria de la India.",
                    "Estudios taxonómicos de *Cinnamomum verum* y *Cinnamomum cassia*."
                ],
                datos: "Contiene cinamaldehído, asociado a propiedades antiinflamatorias y al control de la glucosa."
            },
            cafe: {
                title: "Café (Coffea arabica / C. canephora)",
                origen: "El cafeto, el árbol del café, es originario de las regiones montañosas de Etiopía (especialmente la provincia de Kaffa), en África Oriental. Fue en Yemen donde se tostó y molió por primera vez en el siglo XV.",
                usos: [
                    "**Bebida Estimulante:** Consumido principalmente como infusión por sus propiedades estimulantes (cafeína).",
                    "**Repostería:** Se utiliza para dar sabor a postres, cremas y helados.",
                    "**Salsas:** En algunas cocinas modernas se usa en adobos y salsas para carnes rojas."
                ],
                climas: "Requiere climas tropicales y subtropicales con temperaturas suaves y altitudes elevadas (para la variedad Arábica). Necesita sombra parcial y suelo rico y bien drenado.",
                zonas: ["Brasil", "Vietnam", "Colombia", "Indonesia", "Etiopía"],
                fuentes: [
                    "Organización Internacional del Café (OIC).",
                    "Textos históricos sobre su difusión desde Yemen y Meca."
                ],
                datos: "Fuente rica en antioxidantes. Su principal componente activo es la cafeína."
            },
            chile: {
                title: "Chile (Capsicum spp.)",
                origen: "El chile (ají o pimiento picante) es originario de América, domesticado en México hace más de 6,000 años y en el sur de Sudamérica. Es un cultivo central en la gastronomía americana.",
                usos: [
                    "**Picante:** Aporta el sabor picante esencial a la cocina mexicana, peruana, tailandesa e india.",
                    "**Salsas:** Base de innumerable cantidad de salsas y moles.",
                    "**Colorante:** Los chiles secos (como el pimentón o paprika) se usan para dar color y sabor ahumado."
                ],
                climas: "Requiere climas cálidos a muy cálidos y mucho sol. Es un cultivo anual que necesita un largo periodo de crecimiento libre de heladas.",
                zonas: ["China", "México", "Turquía", "Indonesia", "Perú"],
                fuentes: [
                    "Estudios arqueológicos sobre la domesticación en Mesoamérica y los Andes.",
                    "CONABIO (Comisión Nacional para el Conocimiento y Uso de la Biodiversidad) en México."
                ],
                datos: "Extremadamente rico en vitamina C y vitamina A. Contiene capsaicina, el compuesto que genera el picor."
            },
            arroz: {
                title: "Arroz (Oryza sativa)",
                origen: "El arroz domesticado (*Oryza sativa*) tiene su centro de origen en Asia, específicamente en el valle del río Yangtze en China y el norte de la India. Es el alimento básico para más de la mitad de la población mundial.",
                usos: [
                    "**Acompañamiento:** Se consume cocido como acompañamiento de guisos, carnes y vegetales.",
                    "**Platos Únicos:** Ingrediente principal de paella, risotto, sushi y biryani.",
                    "**Derivados:** Utilizado para hacer harina, fideos, sake (licor japonés) y vinagre."
                ],
                climas: "Requiere climas tropicales y subtropicales, mucha luz solar y grandes cantidades de agua (cultivo en inundación o secano).",
                zonas: ["China", "India", "Indonesia", "Bangladés", "Vietnam"],
                fuentes: [
                    "Instituto Internacional de Investigación del Arroz (IRRI).",
                    "Registros de la antigüedad sobre los sistemas de cultivo en China."
                ],
                datos: "Fuente primaria de carbohidratos complejos; las variedades integrales son ricas en fibra y vitaminas."
            },
            olivo: {
                title: "Olivo (Olea europaea)",
                origen: "El olivo es originario de la región de Asia Menor y se extendió por todo el Mediterráneo. Su cultivo se remonta a más de 6,000 años, siendo fundamental para las civilizaciones griega y romana.",
                usos: [
                    "**Aceite:** El aceite de oliva virgen extra es la grasa fundamental de la Dieta Mediterránea, utilizado crudo y para cocinar.",
                    "**Aceituna:** Consumida encurtida, en ensaladas, pizzas y como aperitivo.",
                    "**Aromatizante:** Las hojas y el aceite son usados para aromatizar panes y platos."
                ],
                climas: "Requiere climas mediterráneos, caracterizados por veranos secos y calurosos, e inviernos suaves. Tolera bien la sequía.",
                zonas: ["España", "Italia", "Grecia", "Turquía", "Marruecos"],
                fuentes: [
                    "Consejo Oleícola Internacional (COI).",
                    "Mitología griega y registros históricos del comercio fenicio."
                ],
                datos: "El aceite de oliva es rico en grasas monoinsaturadas (ácido oleico) y vitamina E."
            },
            jengibre: {
                title: "Jengibre (Zingiber officinale)",
                origen: "El jengibre es una raíz con rizoma originaria del Sudeste Asiático, probablemente de la India o China, donde se cultivó por primera vez hace más de 3,000 años.",
                usos: [
                    "**Aromatizante:** Sabor picante, cítrico y dulce, esencial en la cocina asiática (curries, salteados, sopas).",
                    "**Bebidas:** Base de infusiones, tés y cervezas de jengibre.",
                    "**Repostería:** Usado en galletas, panes y dulces, especialmente en la tradición occidental."
                ],
                climas: "Requiere climas cálidos y húmedos con mucha precipitación y sombra parcial. Necesita un suelo rico y bien drenado.",
                zonas: ["India", "China", "Nigeria", "Nepal", "Indonesia"],
                fuentes: [
                    "Textos medicinales ayurvédicos y chinos antiguos.",
                    "Estudios sobre las propiedades del gingerol y shogaol."
                ],
                datos: "Contiene gingerol, conocido por sus propiedades digestivas y antiinflamatorias."
            },
            trigo: {
                title: "Trigo (Triticum spp.)",
                origen: "El trigo es originario del Creciente Fértil en Oriente Medio (lo que hoy incluye partes de Turquía, Siria, Irak). Fue uno de los primeros cereales en ser domesticado, dando inicio a la agricultura hace unos 10,000 años.",
                usos: [
                    "**Panadería:** Base para panes, galletas, pasteles y bollería.",
                    "**Pastas:** Ingrediente esencial para pastas como espaguetis y fideos.",
                    "**Otros:** Se usa para cuscús, bulgur, sémolas y para elaborar cerveza."
                ],
                climas: "Es muy adaptable, cultivándose tanto en climas templados (invierno) como climas fríos (primavera). Prefiere suelos fértiles y profundos.",
                zonas: ["China", "India", "Rusia", "Estados Unidos", "Francia"],
                fuentes: [
                    "Estudios de paleobotánica y arqueología del Creciente Fértil.",
                    "CIMMYT (Centro Internacional de Mejoramiento de Maíz y Trigo)."
                ],
                datos: "Fuente de carbohidratos, fibra (integral) y gluten (proteína)."
            },
            aguacate: {
                title: "Aguacate (Persea americana)",
                origen: "El aguacate (palta) es un fruto originario de la región de Mesoamérica (zonas altas de México y Guatemala). Ha sido cultivado desde hace miles de años.",
                usos: [
                    "**Guarniciones:** Base del **guacamole** y acompañamiento de tacos y tostadas.",
                    "**Fresco:** Se consume en ensaladas, sándwiches o simplemente con sal y limón.",
                    "**Aceite:** Se extrae aceite de aguacate, usado en cocina y cosmética."
                ],
                climas: "Requiere climas tropicales y subtropicales con temperaturas suaves. Es sensible a las heladas y necesita suelos bien drenados.",
                zonas: ["México", "República Dominicana", "Perú", "Colombia", "Indonesia"],
                fuentes: [
                    "Estudios botánicos de la variedad Hass.",
                    "Secretaría de Agricultura y Desarrollo Rural de México."
                ],
                datos: "Extremadamente rico en grasas monoinsaturadas (saludables), potasio y vitaminas K, C y E."
            }
        };

        let producersChart;
        let activeItem = null;

        function formatListItem(text) {
            return text.replace(/\*\*(.*?)\*\*/g, '<strong class="font-semibold text-stone-700">$1</strong>');
        }

        function updateContent(itemKey) {
            const item = catalogData[itemKey];
            if (!item) return;

            document.getElementById('welcomeMessage').classList.add('hidden');
            document.getElementById('itemDetail').classList.remove('hidden');

            document.getElementById('item-title').textContent = item.title;
            document.getElementById('item-origen').textContent = item.origen;
            document.getElementById('item-climas').textContent = item.climas;
            document.getElementById('item-datos').textContent = item.datos;

            const usosList = document.getElementById('item-usos');
            usosList.innerHTML = '';
            item.usos.forEach(uso => {
                const li = document.createElement('li');
                li.innerHTML = formatListItem(uso);
                usosList.appendChild(li);
            });

            const fuentesList = document.getElementById('item-fuentes');
            fuentesList.innerHTML = '';
            item.fuentes.forEach(fuente => {
                const li = document.createElement('li');
                li.textContent = fuente;
                fuentesList.appendChild(li);
            });

            updateChart(item.zonas);
        }

        function updateChart(zonas) {
            const representativeData = [100, 80, 65, 50, 35];
            
            if (producersChart) {
                producersChart.data.labels = zonas;
                producersChart.data.datasets[0].data = representativeData;
                producersChart.update();
            } else {
                const ctx = document.getElementById('producersChart').getContext('2d');
                producersChart = new Chart(ctx, {
                    type: 'bar',
                    data: {
                        labels: zonas,
                        datasets: [{
                            label: 'Producción Relativa',
                            data: representativeData,
                            backgroundColor: [
                                'rgba(16, 185, 129, 0.6)',
                                'rgba(16, 185, 129, 0.5)',
                                'rgba(16, 185, 129, 0.4)',
                                'rgba(16, 185, 129, 0.3)',
                                'rgba(16, 185, 129, 0.2)'
                            ],
                            borderColor: [
                                'rgba(16, 185, 129, 1)',
                                'rgba(16, 185, 129, 1)',
                                'rgba(16, 185, 129, 1)',
                                'rgba(16, 185, 129, 1)',
                                'rgba(16, 185, 129, 1)'
                            ],
                            borderWidth: 1
                        }]
                    },
                    options: {
                        indexAxis: 'y',
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: {
                                display: false
                            },
                            tooltip: {
                                callbacks: {
                                    label: function(context) {
                                        let label = context.dataset.label || '';
                                        if (label) {
                                            label += ': ';
                                        }
                                        label += context.raw;
                                        return label;
                                    }
                                }
                            }
                        },
                        scales: {
                            x: {
                                beginAtZero: true,
                                grid: {
                                    color: '#e7e5e4'
                                },
                                ticks: {
                                    color: '#57534e'
                                }
                            },
                            y: {
                                grid: {
                                    display: false
                                },
                                ticks: {
                                    color: '#57534e',
                                    font: {
                                        weight: '600'
                                    }
                                }
                            }
                        }
                    }
                });
            }
        }

        function selectItem(itemKey, clickedElement) {
            if (activeItem) {
                activeItem.classList.remove('bg-emerald-100', 'text-emerald-700', 'font-semibold');
                activeItem.classList.add('hover:bg-emerald-50');
            }
            
            clickedElement.classList.add('bg-emerald-100', 'text-emerald-700', 'font-semibold');
            clickedElement.classList.remove('hover:bg-emerald-50');
            
            activeItem = clickedElement;
            
            updateContent(itemKey);
        }

        function initApp() {
            const itemList = document.getElementById('itemList');
            const itemKeys = Object.keys(catalogData);
            
            itemKeys.forEach((key, index) => {
                const item = catalogData[key];
                const li = document.createElement('li');
                li.className = 'p-4 border-b border-stone-100 cursor-pointer hover:bg-emerald-50 transition-colors duration-150';
                li.textContent = `${index + 1}. ${item.title.split('(')[0].trim()}`;
                li.setAttribute('data-item', key);
                li.onclick = () => selectItem(key, li);
                itemList.appendChild(li);
            });

            if (window.innerWidth >= 768) {
                selectItem(itemKeys[0], itemList.children[0]);
            }
        }

        window.onload = initApp;
    </script>
</body>
</html>
