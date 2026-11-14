[English version](Introduction) · [Manual ilustrado](https://ghillermo.github.io/CIRCUIT-REMIX/) · Alpha 0.15

# 0. Introducción

> ⚠️ **Alpha 0.15 es experimental:** el secuenciador de efectos y el looper (Alpha 0.13) se han probado en el aparato; casi todo lo demás desde Alpha 0.04, sobre todo en emulación. **Haz una copia de tu tarjeta SD.**

- [0.1 Cómo leer este manual](#leer)
- [0.2 El código de colores](#colores)
- [0.3 Instalar y volver al original](#instalar)

<a id="leer"></a>

## 0.1 Cómo leer este manual

Cada capítulo es una vista del aparato: cómo se llega, qué hacen sus pads, knobs y botones con Circuit Remix. Todo lo demás funciona como en el firmware original de Novation (consulta su manual); los gestos nuevos son combinaciones que en el original no hacían nada o repetían el gesto sin modificador.

- **Pads 1-32** de izquierda a derecha y de arriba abajo: fila 1 = 1-8, fila 2 = 9-16, fila 3 = 17-24, fila 4 = 25-32.
- **K1-K8** = los 8 knobs. **▲ / ▼** = los botones de flecha.
- **Mantener** un botón = pulsarlo y no soltarlo; **A + B** = B con A mantenido.
- **★** = exclusiva de Circuit Remix (no está en CIRCUIT-HACKS).
- **(desde Alpha 0.0x)** = la versión que trajo la función. Lo marcado *(Alpha 0.15)*, *(Alpha 0.14)* o *(Alpha 0.13)* es nuevo o cambia en estas versiones; *(Alpha 0.11)* = 0.10 + los módulos de Arrhythmia (solo en 0.11).
- Al final, el **[glosario](Glossary-ES)**: una entrada por función, con su vista y su gesto.

<a id="colores"></a>

## 0.2 El código de colores

![Las páginas de knobs en el menú de pista: brillante = la que se ve.](img/colores-1-es.svg)

*Las páginas de knobs en el menú de pista: brillante = la que se ve.*

Desde Alpha 0.05 todo lo nuevo sigue unas reglas fijas *(desde Alpha 0.05)*:

| Regla | Qué ves |
|---|---|
| El brillo es el valor | en una página de knobs, todos los knobs del mismo color; cuanto más brillo, más valor |
| Knobs con centro | el centro (el cero) oscuro; más brillo hacia los dos extremos |
| Frecuencias (LFO, scan) | centro = parado; a la derecha libre, más rápido hacia el extremo; a la izquierda a tempo, divisiones más rápidas hacia el extremo |
| Adelante / atrás (scan del granular) | centro = parado; a la derecha hacia delante, a la izquierda hacia atrás, más rápido hacia los extremos |
| Encendido / apagado | el mismo color, brillante / tenue |
| Modos | un color por modo (las formas de onda del sinte, el tipo de filtro y el de waveshaper de Stock+, el metrónomo) |
| Opciones que se eligen entre sí | en la misma fila; la elegida brillante, las demás tenues |
| Abrir un menú o una página | un toque lo deja abierto; mantenerlo lo muestra hasta soltar |

Cada página de knobs de una pista tiene su color, el mismo en sus knobs y en su pad del menú (el botón de la pista ya no parpadea *(Alpha 0.09)*):

| Página | Color |
|---|---|
| stock (la del firmware original) | blanco en el menú; los knobs, los del original |
| Stock+ | azul cielo |
| Granular | lila |
| Sinte | menta |
| Envolvente | rosa |

<a id="instalar"></a>

## 0.3 Instalar y volver al original

1. Descarga la app Hacks + Remix ([`hr_app.zip`](https://ghillermo.github.io/CIRCUIT-HACKS-RC/hr_app.zip)), descomprímela, abre `hr_app.html` en Chrome o Edge y ve a la vista **Firmware** → **Circuit Rhythm · Remix** (la vista **Remix** de la misma app ordena la tarjeta y sube los módulos).
2. Aporta el firmware oficial 2.0.1 (build 5706) del Circuit Rhythm: el instalador comprueba su SHA-256 y lo parchea en tu ordenador.
3. Elige la versión y envíala al aparato por USB.

**Versiones S** (A0.11S, A0.10S): sin las funciones que crean, cambian o borran ficheros de la tarjeta por su cuenta (copiar proyectos, borrar packs, copiar samples). La más segura para tu SD.

**Alpha 0.10 / 0.10S** = Alpha 0.11 / 0.11S sin los [módulos de Arrhythmia](Appendix-ES#modulos).

**Volver al firmware oficial:** mantén **Sample Rec + Samples + Note** al encender (modo bootloader de Novation) y envía el oficial con la vista Firmware de la app («Oficial») o con Novation Components. Haz siempre una copia de tu tarjeta SD.
