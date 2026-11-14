[English version](Steps-and-pattern) · [Manual ilustrado](https://ghillermo.github.io/CIRCUIT-REMIX/) · Alpha 0.15

# 3. Pasos y patrón

> ⚠️ **Alpha 0.15 es experimental:** el secuenciador de efectos y el looper (Alpha 0.13) se han probado en el aparato; casi todo lo demás desde Alpha 0.04, sobre todo en emulación. **Haz una copia de tu tarjeta SD.**

- [3.1 Velocity y Micro Step](#velocity)
- [3.2 Pattern Settings y probabilidad](#patternsettings)
- [3.3 Patterns: cadenas](#patterns)
- [3.4 Pattern Mutate](#mutate)

<a id="velocity"></a>

## 3.1 Velocity y Micro Step

*Cómo se llega:* botón Velocity; Micro Step = Shift + Gate

![Micro Step: pad 31 longitud fija, pad 32 gate por pulsación (apagados: tenues).](img/velocity-1-es.svg)

*Micro Step: pad 31 longitud fija, pad 32 gate por pulsación (apagados: tenues).*

| Vista | Gesto | Qué hace |
|---|---|---|
| Velocity | **Shift mantenido** | ★ la **vista de automatización** *(Alpha 0.09)*: los pasos con automatización de knobs en **amarillo**, los marcados en **rojo**, los demás como los dibuja la vista |
| Velocity | **Shift + paso amarillo** | ★ **escucharlo** *(Alpha 0.09)*: sus valores van a los knobs y al sonido, esos knobs en amarillo (brillo = el valor); otro paso amarillo pone los suyos; al soltar Shift, todo vuelve como estaba |
| Velocity | **Shift + otro paso** | marca el paso *(desde Alpha 0.04)*: al sonar, la automatización no suena ahí y los parámetros automatizados vuelven a **Project init** *(Alpha 0.09)* (hasta Alpha 0.08, a la posición de su knob); un knob girado a mano se queda donde lo dejaste. Otra vez = desmarcar |
| Velocity | **Velocity otra vez** | ★ la vista de automatización **fija**, sin mantener Shift *(Alpha 0.09)*: un toque en un paso amarillo lo escucha, en otro lo marca. Velocity otra vez, u otra vista, la quita (lo que escuchabas vuelve). Shift + Velocity sigue siendo la velocity fija del original |
| Velocity | **Clear + paso** (con o sin Shift; Clear primero) | ★ borra la automatización de knobs de ese paso; sus notas, su marca y los carriles del Mixer se quedan *(Alpha 0.09)* |
| Velocity | **Paso amarillo mantenido + otro paso** (vista de automatización) | ★ **rampa** *(Alpha 0.10)*: cada carril de knob con valor en alguno de los dos extremos recibe la línea recta entre ellos, micropaso a micropaso; un extremo sin valor usa el valor actual |
| Vista de pista (Samples) | **Record mantenido + paso** | ★ **snapshot** *(Alpha 0.09)*: cada knob que no está en Project init queda en ese paso (sus 6 micropasos); el pad del paso en amarillo mientras lo mantienes; al soltar Record, la grabación como estaba |
| Micro Step | **pad 31** | longitud fija: apagada → el selector en los pads 17-32 (1-16 pasos; elegir una la enciende); encendida → apagada (naranja brillante / tenue) *(desde Alpha 0.04)* |
| Micro Step | **pad 32** | gate por pulsación: el golpe dura lo que mantienes el pad del paso; mantener un paso vacío 300 ms o más también lo crea (verde brillante / tenue) *(desde Alpha 0.04)* |

Encender uno de los dos de Micro Step apaga el otro. Con cualquiera, un golpe introducido a mano en los pasos toma esa longitud.

**Project init** de una pista *(Alpha 0.09)*: sus parámetros como se cargó o se guardó el proyecto por última vez (se vuelve a tomar en cada guardado). El pad 8 del [menú de pista](Track-views-ES#menu) (rojo) devuelve ahí su voz.

<a id="patternsettings"></a>

## 3.2 Pattern Settings y probabilidad

*Cómo se llega:* botón Pattern Settings (dos veces: la vista de probabilidad, modo 1)

![Pattern Settings con Shift: el arpegiador.](img/patternsettings-1-es.svg)

*Pattern Settings con Shift: el arpegiador.*

| Gesto | Qué hace |
|---|---|
| **Pad 26** (azul) | Nudge: mueve el tramo elegido un paso atrás; con Shift, adelante. Pasos, carriles y valores por paso van con él *(Alpha 0.10)* |
| **Pad 27 / 28** | órdenes **fractal** (1 · 1 2 · 1 2 3 …) y **deconstruido** (1 6 11 16 · 2 7 12 13 …); un pad de dirección vuelve al original *(desde Alpha 0.0)* |
| **Pad 25** (gris) | vista de probabilidad, modo 2: elige un paso; **fila 3 = dinámicas** (velocity y retraso dentro del paso; con Record, cada paso con dinámicas queda escrito como sonó), **fila 4 (25-28) = mutación del sample** (a veces suena el vecino) *(desde Alpha 0.0)* |
| **Pattern Settings dos veces** | vista de probabilidad, modo 1: **fila 4 = frecuencia** del paso: suena en la última de cada n pasadas *(Alpha 0.10)*; cada patrón de una cadena lleva su cuenta, y cuando no suena, la nota anterior sigue entera *(desde Alpha 0.0)* |
| **Clear + pad 25** | borra las dinámicas y la mutación del patrón (la frecuencia se queda) *(desde Alpha 0.04)* |
| **Shift + pad 25** | ★ arpegiador de la pista encendido / apagado (verde brillante / tenue) *(desde Alpha 0.0)* |
| **Shift + pads 1-4** (arpegiador encendido) | ★ apertura de octavas: nada, +1, +1 / −1, +2 / −1 *(Alpha 0.10)* |
| **Shift + pads 5-8** (arpegiador encendido) | ★ cuándo cambia la octava: tras una vuelta, en cada nota, cada 3, cada 4 *(Alpha 0.10)* |
| **Shift + pads 9-12** (arpegiador encendido) | ★ groove: nada, nota / nota con puntillo, swing, cada nota dos veces *(Alpha 0.10)* |
| **Shift + pads 13-16** (arpegiador encendido) | ★ reinicio: nada, tras 1 / 3 / 5 notas de la segunda vuelta *(Alpha 0.10)* |
| **Shift + pads 27-32** | orden del arpegio: fractal, deconstruido, arriba, abajo, ping-pong, aleatorio |
| **Shift + pads 17-24** | resolución del arpegio (1/4 … 1/32T); otra vez la misma = el sync rate de la pista |

Las filas del arpegiador con Shift: la opción elegida verde brillante, las demás verde tenue (desde Alpha 0.05). Los modificadores del arpegio vienen de CIRCUIT-HACKS y se guardan por patrón; con el arpegiador apagado, esos pads hacen lo del original. Los valores por paso viajan con el golpe al cuantizar, al hacer Nudge, al copiar un paso y con el Mutate del original.

<a id="patterns"></a>

## 3.3 Patterns: cadenas

*Cómo se llega:* botón Patterns

| Gesto | Qué hace |
|---|---|
| **Shift + botón de página de arriba** | modo cadena (verde) *(desde Alpha 0.0)* |
| En el modo: **un patrón** (A), **otra vez** (n + 1 pasadas), **otro** (B), **otro más** (C) | regla «n veces A, luego B; la vez siguiente, C» (AAB AAC …) |
| **Clear + patrón** | sin regla |
| **Shift + botón de página de abajo** | fuera del modo: la cadena del original |

Cada escena recuerda el modo con que se guardó. Las reglas se guardan con el proyecto.

<a id="mutate"></a>

## 3.4 Pattern Mutate

*Cómo se llega:* Patterns o Mixer: Shift + Duplicate

Diseño de **[mefisme](https://github.com/mefisme)** (Rhythm Plus, MIT), con código propio *(Alpha 0.13)*. Cada pista elegida toca una lista de patrones al azar, hecha de su cadena, en lugar de la cadena.

| Gesto | Qué hace |
|---|---|
| **Shift + Duplicate** (toque, Patterns o Mixer) | semilla nueva: las pistas elegidas tocan su lista desde su siguiente fin de patrón |
| **Shift + Duplicate mantenido** (Patterns) | la página de ajustes (naranja rojizo; elegido = fuerte) |
| En la página: **columna 1 / 2** | longitud de la lista 1-4 / 5-8 |
| **columna 3** | tipo de longitud: como la cadena / exacta / al azar hasta la longitud |
| **columnas 4-5** | cuánto cambia: todo, 7, 6, 5 / 4, 3, 2, 1 huecos |
| **columna 6** | repeticiones sí / no; **columna 7**: conservar el primer hueco |
| **Botones de pista** | las pistas que muta |
| **Clear + Duplicate** (cualquier vista) | fin de todas las listas; **un pad de patrón** termina la de su pista |

Una pista que muta acaba su cadena en el último hueco de su lista (para que la escena siguiente entre a tiempo).
