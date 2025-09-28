<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Línea de Tiempo de la Psicología Social</title>
    <!-- Carga de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Configuración personalizada de Tailwind para un diseño moderno -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        'primary': '#059669', // Emerald 600
                        'secondary': '#1d4ed8', // Blue 700
                        'accent': '#f97316', // Orange 500
                    }
                }
            }
        }
    </script>
    <style>
        /* Estilos personalizados para la línea vertical de la cronología */
        .timeline {
            position: relative;
            padding: 20px 0;
            margin: 0 auto;
        }

        /* La línea vertical central (visible solo en móvil/pequeño) */
        .timeline::after {
            content: '';
            position: absolute;
            width: 4px;
            background-color: #d1d5db; /* Gray 300 */
            top: 0;
            bottom: 0;
            left: 50%;
            margin-left: -2px;
            z-index: 0;
        }

        /* Oculta la línea central en pantallas grandes para usar el layout alternado */
        @media (min-width: 768px) {
            .timeline::after {
                display: none;
            }
        }

        /* Estilo para cada contenedor de evento */
        .timeline-item {
            position: relative;
            z-index: 1;
        }

        /* Puntos de conexión en la línea de tiempo */
        .timeline-dot {
            position: absolute;
            top: 20px;
            height: 16px;
            width: 16px;
            border-radius: 50%;
            border: 4px solid white;
            z-index: 10;
            transition: all 0.3s ease;
        }

        /* Posicionamiento del punto en móvil: siempre a la izquierda del contenido */
        .timeline-item .timeline-dot {
            left: 50%;
            transform: translateX(-50%);
        }

        /* Posicionamiento del punto en desktop: alternando lados */
        @media (min-width: 768px) {
            .timeline-item:nth-child(odd) .timeline-dot {
                left: -8px; /* Punto a la izquierda */
                transform: translateX(0);
            }
            .timeline-item:nth-child(even) .timeline-dot {
                right: -8px; /* Punto a la derecha */
                left: auto;
                transform: translateX(0);
            }

            /* Flecha que apunta hacia el centro en desktop (solo items pares) */
            .timeline-item:nth-child(even) .timeline-content::before {
                content: "";
                position: absolute;
                top: 24px;
                left: -10px;
                border: medium solid transparent;
                border-width: 10px 10px 10px 0;
                border-right-color: #f3f4f6; /* Gray 100 */
            }

            /* Flecha que apunta hacia el centro en desktop (solo items impares) */
            .timeline-item:nth-child(odd) .timeline-content::before {
                content: "";
                position: absolute;
                top: 24px;
                right: -10px;
                border: medium solid transparent;
                border-width: 10px 0 10px 10px;
                border-left-color: #f3f4f6; /* Gray 100 */
            }
        }

        /* Efecto hover en los puntos */
        .timeline-dot:hover {
            transform: scale(1.2);
            box-shadow: 0 0 10px rgba(5, 150, 105, 0.7);
        }

        /* Estilo para el contenedor de contenido */
        .timeline-content {
            background-color: #f3f4f6; /* Gray 100 */
        }
    </style>
</head>
<body class="bg-gray-50 font-sans text-gray-800">

    <!-- Encabezado -->
    <header class="bg-primary text-white p-6 shadow-xl sticky top-0 z-50">
        <div class="max-w-7xl mx-auto">
            <h1 class="text-3xl font-extrabold tracking-tight">Evolución de la Psicología Social</h1>
            <p class="text-primary-100 mt-1 text-lg">Línea de Tiempo Ampliada: Conceptos, Crisis y Compromiso.</p>
        </div>
    </header>

    <!-- Contenedor Principal de la Línea de Tiempo -->
    <main class="max-w-7xl mx-auto p-4 md:p-8">
        <div id="timeline-container" class="timeline">
            <!-- El contenido de la línea de tiempo se generará aquí por JavaScript -->
        </div>
    </main>

    <!-- Script de JavaScript para la lógica de la Línea de Tiempo -->
    <script>
        // Datos extraídos del documento 'psicologia_social_timeline.md'
        const timelineData = [
            {
                era: "Siglos XVIII–XIX",
                title: "Antecedentes Filosóficos",
                color: "bg-secondary", // Azul
                events: [
                    "Ilustración europea: El ser humano como ente social, influenciado por la razón, la educación y la organización política.",
                    "Auguste Comte: Padre de la sociología, introduce el positivismo y el estudio científico de lo social.",
                    "Karl Marx: Análisis de las estructuras de poder, la desigualdad y el conflicto social como motores de cambio.",
                ]
            },
            {
                era: "Finales del S. XIX – Inicios del S. XX",
                title: "Primeros Estudios Colectivos",
                color: "bg-accent", // Naranja
                events: [
                    "Gustav Le Bon (1895): Teoría de la 'Psicología de las masas' (sugestión, contagio emocional).",
                    "Gabriel Tarde: Leyes de la imitación como base de la interacción social.",
                    "Wilhelm Wundt: Introduce la 'Psicología de los pueblos' (Völkerpsychologie).",
                    "William McDougall: Psicología social basada en la teoría de los instintos.",
                ]
            },
            {
                era: "Década de 1920–1930",
                title: "Nacimiento Experimental (Teoría de Campo)",
                color: "bg-primary", // Verde
                events: [
                    "Kurt Lewin: Creación de la 'Teoría del campo' y la 'Dinámica de grupos' (base de la investigación experimental).",
                    "Desarrollo de dos tradiciones: la europea (filosófica) y la norteamericana (experimental/conductista).",
                    "Estudios pioneros sobre liderazgo, cohesión grupal y cambio social.",
                ]
            },
            {
                era: "Década de 1940–1950",
                title: "Consolidación Post-Guerra",
                color: "bg-secondary",
                events: [
                    "La disciplina se consolida como autónoma en Estados Unidos.",
                    "Gordon Allport (1954): Publicación del 'Handbook of Social Psychology', sentando bases conceptuales.",
                    "Gran auge en estudios sobre actitudes, prejuicios y discriminación racial.",
                    "Experimentos: Solomon Asch (conformidad), Stanley Milgram (obediencia), Muzafer Sherif (conflictos intergrupales)."
                ]
            },
            {
                era: "Década de 1960 y 1970",
                title: "Crisis Paradigmática y Pluralismo",
                color: "bg-accent",
                events: [
                    "Crisis: Críticas al positivismo y al excesivo enfoque experimental (falta de relevancia social).",
                    "Giro hacia el pluralismo metodológico (métodos cualitativos e interdisciplinarios).",
                    "Auge de la Teoría de la disonancia cognitiva (Festinger) y la Interacción Simbólica (Mead, Blumer).",
                    "Perspectivas Histórico-dialécticas que enfatizan poder y desigualdad."
                ]
            },
            {
                era: "Década de 1980–1990",
                title: "Giro Crítico y Representaciones Sociales",
                color: "bg-primary",
                events: [
                    "Serge Moscovici: Desarrollo de la 'Teoría de las representaciones sociales' (el conocimiento compartido guía la conducta).",
                    "Auge del 'Construccionismo Social' (la realidad se construye a través del lenguaje y la interacción).",
                    "Estudios sobre violencia, exclusión social, estigmas y el papel de los medios de comunicación.",
                ]
            },
            {
                era: "Años 80 en Adelante (Latam)",
                title: "Psicología Social de la Liberación",
                color: "bg-red-600", // Rojo para destacar el enfoque crítico/político
                events: [
                    "Ignacio Martín-Baró: Impulsa la 'Psicología de la liberación' (justicia social, memoria histórica, emancipación).",
                    "Maritza Montero: Pionera de la 'Psicología Social Comunitaria' (participación y empoderamiento).",
                    "Vertientes propias ligadas a la desigualdad, pobreza y movimientos sociales en el continente.",
                ]
            },
            {
                era: "Siglo XXI",
                title: "Diversificación y Nuevos Retos Globales",
                color: "bg-secondary",
                events: [
                    "Diversificación en ramas: Psicología política, comunitaria, ambiental, de la salud y del consumo.",
                    "Nuevos objetos de estudio: Medios digitales, redes sociales, globalización, migraciones y cambio climático.",
                    "Búsqueda de equilibrio entre teoría y praxis social, con énfasis en la responsabilidad ética.",
                ]
            },
        ];

        document.addEventListener('DOMContentLoaded', () => {
            const container = document.getElementById('timeline-container');

            timelineData.forEach((item, index) => {
                // Crear el contenedor principal del ítem
                const itemDiv = document.createElement('div');
                itemDiv.className = 'timeline-item mb-12 flex relative justify-between items-center w-full';

                // Definir la alineación para el layout de escritorio (alternando izquierda/derecha)
                const isOdd = index % 2 !== 0;
                const alignmentClass = isOdd
                    ? 'md:flex-row-reverse md:pl-28' // Desktop: Content on the right
                    : 'md:pr-28';                   // Desktop: Content on the left

                // Aplicar estilos de alineación y padding, dividiendo las clases por espacio.
                itemDiv.classList.add(...alignmentClass.split(' ').filter(c => c));

                // Crear el punto (dot) en la línea
                const dot = document.createElement('div');
                dot.className = `timeline-dot ${item.color} shadow-lg`;
                
                // En móvil (lg:hidden), el dot siempre está en el centro.
                // En desktop (md:block), el dot se mueve.
                dot.style.transform = 'translateX(-50%)'; // Reset positioning for better control
                
                // Crear el contenedor del contenido
                const contentContainer = document.createElement('div');
                const borderAccent = item.color.replace('bg-', 'border-');
                
                // Clases de contenido con bordes dinámicos
                const contentClasses = isOdd
                    ? `timeline-content w-full md:w-1/2 p-6 rounded-xl shadow-lg border-b-4 border-l-4 ${borderAccent}`
                    : `timeline-content w-full md:w-1/2 p-6 rounded-xl shadow-lg border-b-4 border-r-4 ${borderAccent}`;
                
                contentContainer.className = contentClasses;


                // Crear el título y la era
                const title = document.createElement('h3');
                title.className = `text-xl font-bold mb-1 text-primary`;
                title.textContent = item.title;

                const era = document.createElement('p');
                era.className = `text-sm font-semibold mb-4 ${item.color.replace('bg-', 'text-')}`;
                era.textContent = item.era;

                // Crear la lista de eventos
                const ul = document.createElement('ul');
                ul.className = 'list-disc pl-5 space-y-2 text-gray-700 text-sm';

                item.events.forEach(eventText => {
                    const li = document.createElement('li');
                    li.innerHTML = eventText.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>'); // Opcional: si hay markdown bold en la fuente original
                    ul.appendChild(li);
                });

                // Ensamblar el contenido
                contentContainer.appendChild(title);
                contentContainer.appendChild(era);
                contentContainer.appendChild(ul);
                
                // En móvil, el dot y el content se alinean verticalmente en el centro
                itemDiv.appendChild(dot);
                itemDiv.appendChild(contentContainer);
                
                // En desktop, usamos un div invisible para crear el espacio alternado y centrar el dot
                if (window.innerWidth >= 768) {
                    const spacer = document.createElement('div');
                    spacer.className = 'hidden md:block w-1/2 relative';
                    spacer.appendChild(dot); // Colocar el dot dentro del spacer para centrarlo en la línea
                    
                    if (isOdd) {
                        itemDiv.prepend(contentContainer);
                        itemDiv.prepend(spacer);
                    } else {
                        itemDiv.appendChild(spacer);
                        itemDiv.appendChild(contentContainer);
                    }
                }
                
                container.appendChild(itemDiv);
            });

            // Añadir la línea central después de todos los elementos para que pase por detrás
            // Esto es solo para el layout de escritorio para conectar los puntos
            if (window.innerWidth >= 768) {
                const centerLine = document.createElement('div');
                centerLine.className = 'hidden md:block absolute top-0 bottom-0 left-1/2 w-1 bg-gray-300 transform -translate-x-1/2';
                centerLine.style.zIndex = '0';
                container.appendChild(centerLine);
                // Asegurar que el dot quede centrado en la línea para el layout de escritorio
                document.querySelectorAll('.timeline-item').forEach(item => {
                    const dot = item.querySelector('.timeline-dot');
                    if (dot) {
                        dot.style.left = '50%';
                        dot.style.transform = 'translate(-50%, 0)';
                    }
                });
            } else {
                 // Asegurar que la línea central móvil se muestre
                 container.classList.add('timeline');
            }
        });
    </script>
</body>
</html>
