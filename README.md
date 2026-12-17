# Mis juegos 🎈🦖

Colección de juegos educativos para niños de 3 a 5 años, en español, con voz y sin necesidad de saber leer. Tiene un enfoque Montessori y de Disciplina Positiva: sin puntos ni premios, sin sonidos de error y sin prisa. Funcionan en el navegador de cualquier tablet, celular o computadora, sin instalar nada.

## Explorar con calma

| Juego | Qué aprende |
|---|---|
| **Mi huerto** | Ciclo de las plantas y la milpa: pala, semilla, agua y sol; cosechar y contar. |
| **Separa las semillas** | Clasificar: arrastrar frijol, maíz y pepitas (y habas con 4+ años) a su jícara, contando cuántas van. |
| **Respira conmigo** | Nombrar emociones y calmarse respirando con un globo. |
| **Muévete como…** | Movimiento libre imitando animales, y estatuas cuando para la música. |

## Jugar

| Juego | Qué aprende |
|---|---|
| **Globos** | Colores. Revienta globos y la voz dice el color. |
| **Dinos** | Causa y efecto, y conteo (4+). Toca huevos hasta que nace un dinosaurio. |
| **Números y letras** | Contar del 1 al 10 y reconocer las vocales. |
| **Camino del dino** | Programación: secuencias de flechas para llevar al dino a la manzana. |
| **Robot bailarín** | Programación: secuencias y memoria, copiando el baile del robot. |
| **Mi castillo** | Construcción y creatividad: escoger un castillo (clásico, hielo, mar, nubes, dulces o flores), armar a su propia princesa y arrastrar torres, muros, techos y banderas a su lugar. Cada mundo tiene su sorpresa al terminar. |
| **Animalitos** | Animales de la granja y sus sonidos. |

El botón **Para la casa** sugiere una actividad sin pantalla para cada juego.

Arriba del menú hay un selector **3 años / 4+ años** que hace todos los juegos más retadores.

## Cómo jugar

Abre `index.html` en el navegador, o publícalo con GitHub Pages (ver abajo).

## Publicar con GitHub Pages

1. En el repositorio, ve a **Settings → Pages**.
2. En **Source** elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
3. Guarda. En uno o dos minutos el sitio queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Archivos

- `index.html`: menú principal
- `huerto.html`, `semillas.html`, `respira.html`, `muevete.html`: explorar con calma
- `globos.html`, `animales.html`, `dinos.html`, `numeros.html`, `programa.html`, `robot.html`, `castillo.html`: los juegos

Cada juego es un solo archivo HTML, sin dependencias ni compilación. La voz usa la síntesis de voz del navegador (`speechSynthesis`) y los sonidos se generan con Web Audio.
