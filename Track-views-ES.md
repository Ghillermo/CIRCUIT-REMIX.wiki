[English version](Track-views) · [Manual ilustrado](https://ghillermo.github.io/CIRCUIT-REMIX/) · Alpha 0.15

# 2. Vistas de pista

> ⚠️ **Alpha 0.15 es experimental:** el secuenciador de efectos y el looper (Alpha 0.13) se han probado en el aparato; casi todo lo demás desde Alpha 0.04, sobre todo en emulación. **Haz una copia de tu tarjeta SD.**

- [2.1 El botón de pista](#pista)
- [2.2 El menú de pista](#menu)
- [2.3 Página Stock+](#stockplus)
- [2.4 Página Granular](#granular)
- [2.5 Páginas OSC 1 / OSC 2 (el VA)](#sinte)
- [2.6 Páginas Filtro / VCA y Envolvente + LFO](#filtro)
- [2.7 FM de 8 operadores](#fm)
- [2.8 Voz: modos, polifonía y unísono](#voces)
- [2.9 Página Envolvente](#envolvente)
- [2.10 Matriz, Secuenciables y No secuenciables](#matriz)
- [2.11 Entrada de línea y enlace estéreo](#entrada)
- [2.12 Vista Note](#note)

<a id="pista"></a>

## 2.1 El botón de pista

*Cómo se llega:* las vistas de pista (Samples, Note, Velocity, Gate, Pattern Settings…)

| Gesto | Qué hace |
|---|---|
| **Clear + botón de la pista** | ★ sus knobs por defecto y su automatización borrada; el resto (nivel, panorama, envíos, sidechain, sample) como al cargar el proyecto *(desde Alpha 0.0)* |
| **Duplicate + pista A, luego pista B** | ★ B recibe los parámetros y el sample de A; con Duplicate mantenido, más pistas *(desde Alpha 0.0)* |
| **Mantener el botón de la pista** (¼ s) | abre el [menú de pista](#menu) en los pads *(desde Alpha 0.04)* |
| **Shift mantenido** (en cualquier vista) | ★ el botón de cada pista se enciende en blanco 100 ms cada vez que suena *(Alpha 0.10)* |
| **Pads de sample mantenidos** (arpegiador encendido) | ★ arpegio de los samples mantenidos (también uno solo): cada golpe cambia el sample, con la velocity de su pad; con Record y Play se graba *(desde Alpha 0.0)* |

Pulsar el botón sin mantenerlo elige la pista, como en el original. Desde el Mixer, Clear + pista hace lo del original. El arpegiador se enciende en [Pattern Settings](Steps-and-pattern-ES#patternsettings) (Shift + pad 25).

<a id="menu"></a>

## 2.2 El menú de pista

*Cómo se llega:* toca el botón de la pista elegida (el menú se queda abierto hasta que eliges algo o lo vuelves a tocar), o mantén el botón de cualquier pista (el menú solo mientras lo mantienes)

![El menú de una pista con el VA, en OSC 1.](img/menu-1-es.svg)

*El menú de una pista con el VA, en OSC 1.*

Los pads se convierten en el menú de esa pista. Desde *(Alpha 0.12)* es **la fila 1 de CIRCUIT-HACKS**, solo vistas: el motor y la voz de la pista se eligen en [Sample mode](Samples-ES#samplemode).

| Pad | Qué abre |
|---|---|
| **1** | ★ **[Secuenciables](#matriz)**; **Shift + 1**: ★ **[No secuenciables](#matriz)** |
| **2** | la página **del sonido**: sample o entrada → la stock; granular → **[Granular](#granular)**; VA → **[OSC 1](#sinte)**; FM → sus **[operadores](#fm)** |
| **3** | VA → **[OSC 2](#sinte)**; FM → su **[envolvente de pitch](#fm)**; oscuro con los demás sonidos |
| **4** | ★ **[Filtro / VCA](#filtro)** (lima) |
| **5** | ★ **[Envolvente + LFO](#filtro)** (rosa) |
| **6** | ★ **[Matriz](#matriz)** |
| **9** | la página **stock** (la del original) |
| **10** | **[Stock+](#stockplus)** |
| **16** | ★ **Project init** (rojo): la voz de la pista vuelve a como se cargó o guardó el proyecto (K1-K8 y el resto de la voz; nivel, panorama, envíos y sidechain no se tocan); Stock+, Granular, Sinte y Envolvente, a sus valores de fábrica |

Los demás pads, oscuros. Brillante = la página que se ve.

- **Abrirlo:** un toque en el botón de la pista que ya está elegida lo deja abierto; se cierra al soltar un pad del menú, al tocar otra vez el botón o al pulsar cualquier otro botón. Mantener el botón de una pista (¼ s) lo abre solo mientras lo mantienes, como los botones de vista del original.
- **Mantener** un pad de página (½ s o más) la muestra solo hasta que lo sueltas.
- Hasta Alpha 0.11 el menú era: 1 stock, 2 Stock+, 3 Granular, 4 Sinte, 5 Envolvente, 6 Matriz, 7 Secuenciables, 8 Project init, 16 No secuenciables.

*(Alpha 0.13)*: con el FM, la **fila 3** del menú = los operadores 1-8. El menú fijo ya no se cierra al elegir una página ni con Shift, Clear o Duplicate.

<a id="stockplus"></a>

## 2.3 Página Stock+

*Cómo se llega:* menú de pista, pad 10 (hasta 0.11, pad 2), en una pista con un sample, el granular o el sinte

![Página Stock+: knobs en azul cielo; K6 en el color de su tipo de filtro.](img/stockplus-1-es.svg)

*Página Stock+: knobs en azul cielo; K6 en el color de su tipo de filtro.*

![Página Stock+ de una pista con el sinte: K7, el waveshaper en el color de su tipo (suave, dorado); K8, el LFO de la FM.](img/stockplus-2-es.svg)

*Página Stock+ de una pista con el sinte: K7, el waveshaper en el color de su tipo (suave, dorado); K8, el LFO de la FM.*

La página Stock+ es por pista y se queda hasta apagar *(desde Alpha 0.01; K5-K8 desde Alpha 0.02)*. Actúa sobre el sample de la pista; con el granular o el sinte, sobre ellos *(Alpha 0.07)*.

| Knob | Solo | Con Shift |
|---|---|---|
| K1 | ★ envolvente de tono: centro = nada; derecha = cada golpe empieza más agudo, izquierda más grave (hasta ±24 semitonos) | ajuste fino |
| K2 | ★ lo que tarda en volver a la nota (5 ms - 4 s) | ajuste fino |
| K3 | ★ velocidad del LFO de tono: centro = apagado; derecha = libre (0,05-30 Hz); izquierda = a tempo, de 8 compases junto al centro a 1/16T en el extremo *(desde Alpha 0.05)* | ajuste fino |
| K4 | ★ profundidad del LFO de tono (0-24 semitonos) | ajuste fino |
| K5 | ★ cantidad del ring mod | ★ su frecuencia (20 Hz-5 kHz) |
| K6 | ★ pitch follow: el corte del paso bajo sigue a la nota | ★ tipo de filtro sobre los knobs de filtro del original: **stock** (blanco), **24 dB** (naranja), **comb** (lavanda) |
| K7 | ★ **stretch**: más lento (izquierda, hasta 0,25×) o más rápido (derecha, hasta 4×) sin cambiar el tono; centro = el original | ★ bitcrush |
| K8 | ★ velocidad del scan (mueve el inicio de cada nota; en un loop, el inicio del loop en cada vuelta): centro = quieto; derecha = libre (0,05-20 Hz); izquierda = a tempo, más rápido hacia el extremo *(desde Alpha 0.05)* | ★ su profundidad |

- **LEDs:** azul cielo con el brillo según el valor (K1, K3, K7 y K8: la distancia al centro); K6 en el color de su tipo de filtro. Con Shift, K5-K8 enseñan su segunda capa.
- **Clear + knob:** su valor por defecto (en K5-K8, las dos capas).
- **Se guarda con el proyecto.** En proyectos de Alpha 0.04, la mitad a tempo de K3 y K8 va ahora al revés.
- **El stretch** reparte el sample en granos de unos 43 ms que se mantienen en fase (WSOLA): a 0,5× suena muy bien; a 0,25× la batería puede sonar con clics.

**Con el granular o el sinte** *(Alpha 0.07)*: los mismos valores de la pista, sobre su sonido.

| Knob | Granular | Sinte |
|---|---|---|
| K1-K4 | la envolvente y el LFO de tono, en el tono de cada grano nuevo | la envolvente y el LFO de tono, en los dos osciladores |
| K5, K6 | ring, pitch follow y el tipo de filtro, sobre su filtro | lo mismo |
| K7 | ★ **waveshaper**: cantidad (0 = apagado; la ganancia de ×1 a ×16; en bitcrush, los bits). Shift: su **tipo**, **suave** (dorado), **duro** (rojo anaranjado), **plegado** (turquesa), **bitcrush** (lima) | lo mismo |
| K8 | ★ LFO de la **posición** de los granos (Shift: su profundidad) | ★ LFO de la **cantidad de FM** (Shift: su profundidad) |

- **Tipo de filtro** (Shift + K6): con **24 dB** su filtro pasa dos veces; con **comb**, sus filtros se abren y suena un comb afinado por el knob de paso bajo de la pista (más el follow; en el sinte, más la envolvente → filtro), con la resonancia como realimentación.
- El LED de K7 va en el color del tipo y brilla según la cantidad; con Shift, a tope. Clear + K7: apagado y suave.
- El waveshaper se guarda con el proyecto y lo llevan Clear + el botón de la pista y Duplicate.

<a id="granular"></a>

## 2.4 Página Granular

*Cómo se llega:* Sample mode, selector (pad 8), pad 23 (pone el granular y su página), o menú de pista, pad 2 (su página)

![Página Granular: knobs en lila.](img/granular-1-es.svg)

*Página Granular: knobs en lila.*

El motor granular de CIRCUIT-HACKS sobre el sample de la pista, en el DSP del master *(desde Alpha 0.04)*. Sigue la nota (vista Note, teclado y MIDI). Los knobs de filtro (paso alto, paso bajo, resonancia) y la envolvente de la pista actúan sobre él; también la distorsión *(Alpha 0.07)*. **Hasta 4 pistas granulares**, cada una con sus ajustes; los 16 granos se reparten (16 con una pista, 7 por pista con dos, 4 con tres, 2 con cuatro).

| Knob | Solo | Con Shift |
|---|---|---|
| K1 | tamaño del grano (5-500 ms) | fino |
| K2 | densidad (1-16 granos) | ★ apertura estéreo (0 = mono) |
| K3 | posición en el sample | fina |
| K4 | scan: centro = quieto; derecha hacia delante, izquierda hacia atrás | fino |
| K5 | altura (centro = la nota; ±24 semitonos) | altura fina |
| K6 | dispersión de la posición | zona (qué parte del sample) |
| K7 | dispersión de la altura | probabilidad de reverso |
| K8 | ventana (rectángulo → triángulo → percusiva) | gate, encendido / apagado: tenue = siempre suena (drone), brillante = lo abren las notas *(desde Alpha 0.05)* |

Lila con el brillo según el valor (K4, K5 y Shift + K5: la distancia al centro). Clear + knob = por defecto. Se guarda con el proyecto.

**Inicio y longitud del original** *(Alpha 0.09)* (página stock, K2 / K3): el inicio se suma a la posición (K3 de esta página), hasta el final del sample; la longitud estrecha la zona (a tope, su valor por defecto, no cambia nada).

<a id="sinte"></a>

## 2.5 Páginas OSC 1 / OSC 2 (el VA)

*Cómo se llega:* Sample mode, selector (pad 8), pad 20 (pone el VA); menú de pista, pads 2 / 3

![OSC 1 del VA.](img/sinte-1-es.svg)

*OSC 1 del VA.*

★ Los osciladores VA de CIRCUIT-HACKS como sonido de cualquier pista *(Alpha 0.12)*: dos osciladores con morph seno → triángulo → sierra → cuadrada, una forma por onda (pliegue, curva, supersaw de 5 sierras o ancho del pulso), FM a los dos lados, ring, sync y modos bit a bit. Hasta 4 huecos de sinte (VA o [FM](#fm)) entre todas las pistas, compartidos con la [polifonía](#voces). Las notas le llegan como a un sample (pads, vista Note, secuencia, MIDI).

**OSC 1** (menú, pad 2; la página Sinte de un VA):

| Knob | Solo | Con Shift |
|---|---|---|
| K1 | afinación (±24 semitonos) | envolvente → tono |
| K2 | fino | glide |
| K3 | onda (morph; su LED en el color de la onda más cercana: seno blanco, triángulo verde, sierra roja, cuadrada amarilla) | octava |
| K4 | forma | envolvente → forma |
| K5 | envolvente → FM (desde el centro) | — |
| K6 | envolvente → ring (desde el centro) | — |
| K7 | envolvente → morph (desde el centro) | — |
| K8 | envolvente → mezcla (desde el centro) | — |

**OSC 2** (menú, pad 3):

| Knob | Qué hace |
|---|---|
| K1 | afinación de OSC 2 (±24 semitonos) |
| K2 | fino de OSC 2 |
| K3 | onda de OSC 2 |
| K4 | forma de OSC 2 |
| K5 | FM: en el centro nada; a la derecha OSC 2 → OSC 1, a la izquierda OSC 1 → OSC 2 |
| K6 | ring |
| K7 | sync y modos bit a bit, por zonas: nada, sync, xor, or, nor, and, nand (cada zona en su color) |
| K8 | mezcla OSC 1 ↔ OSC 2 |

- **La envolvente** es la de la página [Envolvente](#envolvente) (su K2 = el release). Glide y octava también en el [desplegable de voz](#voces).
- **Los knobs del original** de la pista siguen actuando: filtro, envolvente, tono, distorsión, nivel… (página stock o [Filtro / VCA](#filtro)).
- **LEDs:** menta, brillo = el valor; los bipolares, oscuros en el centro y más claros a la izquierda *(Alpha 0.12)*.
- Clear + knob = por defecto. **Se guarda con el proyecto**; la afinación y el fino de OSC 1 y las tres profundidades de envolvente, en la tarjeta con el [sonido del proyecto](Appendix-ES#guardado).
- Hasta Alpha 0.11 el sinte era otro (dos osciladores clásicos con SUB y ruido, una sola página).

*(Alpha 0.13)*: **OSC 2 sigue a OSC 1** como relación armónica (K5 de OSC 2: 0,25 … 31; su fino ±50 cents), como en CIRCUIT-HACKS. Arreglado: K6 (FM) no hacía nada y RING ponía también el FM. **Sobremuestreo 2×** (Sample mode, selector, pad 4 en una pista VA): menos aliasing en agudos con FM y sync, si el DSP tiene sitio. Choke (pad 29) en un sinte cambia de lado el modo de voz; reverse invierte la Envolvente.

<a id="filtro"></a>

## 2.6 Páginas Filtro / VCA y Envolvente + LFO

*Cómo se llega:* menú de pista, pads 4 y 5 (cualquier pista)

![Filtro / VCA.](img/filtro-1-es.svg)

*Filtro / VCA.*

★ Dos páginas que reúnen knobs de otras *(Alpha 0.12)*. Cada knob mueve el valor de siempre (el del original, la Envolvente o Stock+), con sus pasos y su Clear, y los carriles de la matriz lo graban igual.

**Filtro / VCA** (pad 4, lima):

| Knob | Qué hace |
|---|---|
| K1 | el **nivel** de la pista (el del Mixer) |
| K4 | la envolvente del original |
| K5 | envolvente → paso bajo (granular y sinte; desde el centro) |
| K6 / K7 / K8 | paso alto, paso bajo y resonancia del original |
| K2 / K3 | nada (oscuros) |

**Envolvente + LFO** (pad 5):

| Knob | Qué hace |
|---|---|
| K1-K4 | los de la página [Envolvente](#envolvente): inicio, longitud, pendiente, → filtro (granular y sinte; rosa) |
| K5 | velocidad del LFO de [Stock+](#stockplus) (desde el centro: derecha libre, izquierda a tempo; azul cielo) |
| K6 | profundidad del LFO de Stock+ (azul cielo) |
| K7 / K8 | nada |

Las dos se quedan hasta elegir otra página o cambiar el motor de la pista.

<a id="fm"></a>

## 2.7 FM de 8 operadores

*Cómo se llega:* Sample mode, selector (pad 8), pad 24 (pone el FM; un toque más: la página FM)

★ El FM de 8 operadores de CIRCUIT-HACKS, con las envolventes del DX7 y 56 algoritmos, como sonido de cualquier pista *(Alpha 0.12)*. Comparte los 4 huecos de sinte con el [VA](#sinte).

**La página FM** (Sample mode, un toque al pad 24 de una pista con el FM; los 32 pads son suyos):

| Pad | Qué hace |
|---|---|
| **9-16** | el operador 1-8 a editar (portadores verde, moduladores azul, el elegido brillante; los que el algoritmo no usa, apagados) |
| **3** | la envolvente de pitch (lavanda) |
| **7 mantenido** | los 56 algoritmos en los pads 9-32, en tres páginas con ▼ / ▲ (los de 4 operadores verdes, los de 8 ámbar, los del DX7 blancos); uno pulsado = ese algoritmo |
| **Clear + 7** | una voz tocable del algoritmo (todos los ratios a 1) |
| **8 mantenido** | los 24 instrumentos de partida (en el color de su familia); uno pulsado = cargado |
| **7 (toque)** | cierra la página |

**Los knobs** (en la página FM y en la página Sinte de una pista con FM: menú, pad 2 = el operador, pad 3 = la envolvente de pitch):

| Knob | Operador | Con Shift |
|---|---|---|
| K1 | ratio | algoritmo |
| K2 | fino | feedback |
| K3 | nivel de salida | rate scaling |
| K4 | sensibilidad a la velocity | level scaling |
| K5-K8 | R1-R4 de su envolvente | L1-L4 |

Con la envolvente de pitch: K1 transposición, K3 ruido, K4 su operador, K5-K8 R1-R4 (Shift: L1-L4). Lavanda, brillo = el valor. Clear + knob = el valor inicial.

- **Sample mode, pad 24 mantenido:** los 24 instrumentos en las filas 1, 2 y 4, sin abrir la página.
- **Polifonía y modos de voz:** [Voz](#voces).
- **Se guarda con el proyecto en la tarjeta** (el banco de patches del pack) *(Alpha 0.12)*; no en el pack interno ni en las versiones S.

<a id="voces"></a>

## 2.8 Voz: modos, polifonía y unísono

*Cómo se llega:* Sample mode, selector (pad 8), pad 16 (VA y FM)

★ Los modos de voz de CIRCUIT-HACKS para el VA y el FM *(Alpha 0.12)*. Hay **4 huecos de sinte** entre todas las pistas; la polifonía y el unísono toman los libres.

- **Un toque al pad 16:** polifonía sí / no (vuelve al último modo mono). Con poco DSP libre, una nota nueva toma la voz más antigua.
- **Pad 16 mantenido:** los modos en los pads 17-24 (el actual brillante; el pad 16 se ve en el color del modo), y los knobs:

| Pad | Modo |
|---|---|
| 17 (verde) | **retrigger**: cada nota vuelve a disparar la envolvente |
| 18 (amarillo) | **legato**: una nota que pisa a la anterior solo cambia la altura (no vuelve a disparar la envolvente ni los operadores FM) |
| 19 (verde azulado) | **glide**: como legato, y la altura se desliza; una nota suelta empieza en su altura |
| 20 (verde) | **uni retrig**: todas las voces de la pista en la misma nota, desafinadas con K2 |
| 21 (amarillo) | **uni legato** |
| 22 (verde azulado) | **uni glide** |
| 23 (violeta) | **uni always-glide**: se desliza siempre, también tras soltar |
| 24 (magenta) | **poly**: hasta 4 notas a la vez |

| Knob (pad 16 mantenido) | Qué hace |
|---|---|
| K1 (verde azulado) | glide |
| K2 (azul) | desafinación del unísono (hasta ±50 cents en las voces de los extremos) |

- Con 3 o 4 voces en unísono el nivel baja (0,82 / 0,71) para no saturar.
- Una pista que nunca eligió modo suena como hasta Alpha 0.11.
- **Se guarda con el proyecto en la tarjeta** *(Alpha 0.12)* (no en las versiones S).

<a id="envolvente"></a>

## 2.9 Página Envolvente

*Cómo se llega:* menú de pista, pad 5 (desde 0.12, [Envolvente + LFO](#filtro): sus K1-K4), en una pista con el sinte o el granular

![Página Envolvente: K1-K4 en rosa, K5-K8 apagados.](img/envolvente-1-es.svg)

*Página Envolvente: K1-K4 en rosa, K5-K8 apagados.*

★ La envolvente del sinte y del granular, según el **modo de reproducción** de la pista (Sample mode, pads 25 / 26 / 27) *(Alpha 0.06)*:

| Knob | Qué hace |
|---|---|
| K1 | **inicio**: el ataque, de instantáneo a 2 s |
| K2 | **longitud**: en **one-shot**, la caída (percusiva; soltar la nota no cuenta); en **gated**, el release al soltar (arriba mientras dura la nota); en **loop**, cuánto se mantiene (lo que dure más, la nota o este tiempo; luego un release corto). De 5 ms a 8 s |
| K3 | **pendiente**, desde el centro: centro = lineal; derecha = exponencial (cae antes); izquierda = más redonda (aguanta) |
| K4 | **envolvente → paso bajo**, desde el centro |
| K5-K8 | nada (oscuros) |

- **El sinte:** K1, K2 y K4 son sus valores de siempre (K2 = el release de Shift + K6, K4 = Shift + K7 de su página).
- **El granular:** con su gate encendido (Shift + K8), las notas abren y cierran la envolvente, que es su VCA; los granos corren siempre. Con el gate apagado, suena siempre, como antes.
- Rosa con el brillo según el valor (K3 / K4: la distancia al centro). Clear + knob = por defecto. **Se guarda con el proyecto.**

<a id="matriz"></a>

## 2.10 Matriz, Secuenciables y No secuenciables

*Cómo se llega:* menú de pista, pad 6, pad 1 y Shift + pad 1 (hasta 0.11: 6, 7 y 16; cualquier pista)

★ Tres páginas para modular y automatizar *(Alpha 0.10)*. Un toque fija la página, mantener dura hasta soltar y otra vez la quita.

**Destinos (32 por pista):** fila 1 = K1-K8 del original; fila 2 = K1-K8 de Stock+ (K7: stretch en un sample, el waveshaper en el granular y el sinte); filas 3-4 = la página del sonido (sinte 16 valores, granular 13, sample Shift + K5-K8 de Stock+). Una pista de entrada solo tiene los del original. Al elegir uno, los pads enseñan dónde está durante 1,5 s, con el color de su página.

**Matriz (pad 6):** K1-K8 son las fuentes.

| Knob | Fuente | Con Shift |
|---|---|---|
| K1 | velocity | |
| K2 | nota | |
| K3 | aleatorio por nota | |
| K4 | LFO 2 | 4 zonas (triángulo, sierra, cuadrada, sample & hold), cada una con 32 velocidades: primera mitad a tempo, segunda libre, oscuro en el centro |
| K5 | envolvente 2 | ataque (4, un color cada uno) y caída (32) |
| K6 | golpe de una pista | la pista y la caída |
| K7 | posición en el patrón | |
| K8 | aleatorio por pasos | pasos por valor: 1, 2, 4, 8 |

La posición del knob es destino + cantidad: al principio apagado, luego 16 clics por destino. Su LED lleva el color de la página del destino, con el brillo = la cantidad. Clear + knob lo apaga; Clear + Shift + knob devuelve el parámetro de la fuente.

**Secuenciables (pad 7):** K1-K8 son los 8 carriles de automatización. El knob mueve el destino de su carril y graba en él. Shift + knob elige el destino (4 clics cada uno). Clear + knob borra el carril en los 8 patrones y lo devuelve a su K del original.

**No secuenciables (pad 16):** K1-K8 mueven su destino (de fábrica, Stock+ K1-K8) y nunca se graban, ni con Record. Shift + knob elige el destino; Clear + knob, el de fábrica.

**Carriles automáticos:** con Record, un knob de Stock+, Granular o Sinte también se graba: en el carril de ese destino o, si no tiene, en el carril libre más alto, que lo adopta. Así la página Secuenciables se rellena sola.

**Carril extra:** una novena automatización por pista, con un valor por paso. La toma el primer destino que no encuentra carril; sin más carriles, los demás destinos no se graban. Clear + Shift + cualquier knob de Secuenciables lo borra en los 8 patrones.

El pad 8 del menú devuelve también la matriz y los No secuenciables a sus valores de fábrica; los carriles conservan su destino y sus datos.

*(Alpha 0.13)*: **todos los parámetros** (salvo los operadores del FM) son destinos, en el orden de las vistas de la pista y solo los que tiene su motor: los extras de OSC 1, la Envolvente, el tipo de waveshaper, la capa Shift de Stock+, nivel, panorama y envíos.

<a id="entrada"></a>

## 2.11 Entrada de línea y enlace estéreo

*Cómo se llega:* Sample mode, selector (pad 8): pads 18 / 19 y 2 / 3; enlace: pad 14 (hasta 0.11: pads 8 / 15 / 16 y 14)

Desde Alpha 0.12 son los del selector de motores de [Sample mode](Samples-ES#samplemode) (pad 8); en Alpha 0.09-0.11, los pads 8 (entrada), 15 (fuente) y 16 (gate) de Sample mode; hasta Alpha 0.08, el menú de pista (entrada 13, gate 14, fuente 15, enlace 9).

**Entrada de línea** (selector, pads 18 / 19; desde Alpha 0.04): la entrada de audio suena como el sonido de la pista, con su nivel, panorama, envíos, filtro y envolvente.
- Una pista de entrada: L + R. Dos: la de número menor es L, la mayor R. En una tercera, sale la primera puesta.
- **El gate: pad 18 = sin gate** (siempre suena, directo a la mezcla); **pad 19 = con gate**: solo mientras suenan sus notas, por el VCA y el filtro de la pista (paso bajo, paso alto, resonancia; el filtro desde Alpha 0.06).
- **La fuente** (Alpha 0.06; pad 2 con el 18, pad 3 con el 19): las entradas (ámbar tenue, sin FX; hasta Alpha 0.07, ámbar) → el **retorno de reverb** (crema) → el **de delay** (melocotón), por turnos; cada pista de entrada la suya. El retorno llega un bloque tarde (0,67 ms).
- **El FX hacia una entrada** *(Alpha 0.09)*: el retorno que toma una pista de entrada ya no va al master; suena solo a través de la pista. El envío de esa pista a su propio efecto llega a tres cuartos *(Alpha 0.10)* (el knob entero = tres cuartos de envío; en Alpha 0.09, la mitad), así la realimentación se queda contenida; el envío al otro efecto va entero. Hasta Alpha 0.08, el retorno sonaba también por el master y el envío a su propio efecto realimentaba.

**Enlace estéreo** (pad 14; desde Alpha 0.04): la pista (izquierda) y la siguiente (derecha) suenan juntas con las notas de la primera. Pad 14 en cualquiera de las dos = deshacer. En la pista 8 sola, oscuro. Sin enlazar quedan el LFO y el scan libres de Stock+ y el WSOLA del stretch.
- **La segunda pista, en desviaciones** *(Alpha 0.09)*: sus K1-K8 (página stock) son desviaciones de los de la primera: centro = igual, a la derecha suma, a la izquierda resta. Sus LEDs en azul acero, oscuros en el centro. Clear + knob = el centro.
- **Su sample** = el de la primera + la distancia entre sus pads: por defecto, el siguiente; elegir otro pad en la segunda cambia la distancia, y mover el de la primera mueve los dos *(Alpha 0.09)*.
- **Sus propios pasos también suenan** *(Alpha 0.09)*: la segunda toca las notas de la primera y además las suyas.
- Enlazar pone los knobs de la segunda en el centro (suena igual); deshacer el enlace los deja donde sonaban. Un proyecto de Alpha 0.04-0.08 con un enlace carga como sonaba.

Las dos se guardan con el proyecto.

<a id="note"></a>

## 2.12 Vista Note

*Cómo se llega:* botón Note

| Gesto | Qué hace |
|---|---|
| **Teclas mantenidas** (arpegiador encendido) | ★ arpegio de las notas mantenidas sobre el sample de la pista; con Record y Play se graba *(desde Alpha 0.0)* |
| **Shift + tecla** | ★ **latch** *(Alpha 0.12)*: la nota entra o sale del acorde de la pista (hasta 6; azul hielo). Luego cada nota que toques o secuencies hace sonar el acorde trasladado a ella (la raíz = la nota más grave): un acorde que se mueve. Con el arpegio, el arpegio toca el acorde. En una pista mono suena la raíz; los acordes, con la [polifonía](#voces) |
| **Clear + Note** | ★ vacía el acorde del latch *(Alpha 0.12)* |
| **Shift + Note** en la vista Note ampliada (Note dos veces) | ★ editor de la **escala propia de la pista** (hasta 0.11: Shift mantenido en la vista Note) *(desde Alpha 0.0)* |

**El editor:** los 32 pads son dos octavas de piano desde la tónica (fila 4 = las blancas de la octava de abajo, el pad 25 = la tónica; fila 3 = sus negras; filas 2 / 1 = la octava de arriba). Cada tecla enciende o apaga su grado (7 como máximo); la más alta es el **periodo**: la tónica de la siguiente iteración (la octava u otra, hasta 24 semitonos). Tónica blanca, grados verdes, periodo azul.

Al cerrar el editor, el teclado toca la escala: una iteración por fila (dos si tiene 4 notas o menos); ▲ / ▼ mueven una fila. Sin teclas, vuelve el piano del original. Se guarda con el proyecto.
