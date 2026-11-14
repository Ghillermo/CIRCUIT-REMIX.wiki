[English version](Samples) · [Manual ilustrado](https://ghillermo.github.io/CIRCUIT-REMIX/) · Alpha 0.15

# 4. Samples

> ⚠️ **Alpha 0.15 es experimental:** el secuenciador de efectos y el looper (Alpha 0.13) se han probado en el aparato; casi todo lo demás desde Alpha 0.04, sobre todo en emulación. **Haz una copia de tu tarjeta SD.**

- [4.1 Sample mode](#samplemode)
- [4.2 Sample Rec](#samplerec)
- [4.3 Patches del pack y starters](#patches)

<a id="samplemode"></a>

## 4.1 Sample mode

*Cómo se llega:* botón Samples dos veces

![Sample mode con el selector abierto (una pista con el VA).](img/samplemode-1-es.svg)

*Sample mode con el selector abierto (una pista con el VA).*

| Gesto | Qué hace |
|---|---|
| **Pads 1 / 2** (del original) | ajustan el sample al patrón cambiando el tono; desde Alpha 0.04 apagan antes el stretch |
| **Pads 9 / 10** | ★ lo mismo con el **stretch** (K7 de Stock+), sin cambiar el tono: la longitud siguiente / la anterior *(desde Alpha 0.04)* |
| **Pad 19** | ★ de-clicker del loop de la pista elegida (crossfade de 256 muestras) **y de sus redisparos** en cualquier modo, también en reverse *(Alpha 0.12)*, encendido / apagado (azul brillante / tenue); encendido por defecto, se guarda con el proyecto *(desde Alpha 0.04)* |
| **Pad 14** | ★ [enlace estéreo](Track-views-ES#entrada) con la pista siguiente (azul acero) |
| **Pad 8** | ★ **el selector de motores** *(Alpha 0.12)*: abre y cierra la fila de motores (en el color del motor de la pista: abierto brillante, cerrado tenue) |

**Con el selector abierto** (otro toque al pad 8, o salir de Sample mode, lo cierra; elegir un motor lo deja abierto). Las filas 1-3 son del selector; las opciones solo de sample (1 / 2, 9 / 10, 19, los slices 22-24 y 31 / 32) se ocultan; 25-30, como siempre:

| Pad | Qué hace |
|---|---|
| **17** | **sample** (cian) |
| **18** | **solo entrada** (blanco): la [entrada de línea](Track-views-ES#entrada) directa a la mezcla, sin filtro ni VCA; su fuente en el pad **2** |
| **19** | **entrada → VCA / VCF / FX** (ámbar): con el filtro y la envolvente de la pista; su fuente en el pad **3** |
| **20** | **VA** (menta): [OSC 1 / OSC 2](Track-views-ES#sinte) |
| **21 / 22** | VA-drum y wavetable: oscuros, aún no existen en el Rhythm |
| **23** | **granular** (lila): [Granular](Track-views-ES#granular) |
| **24** | **FM** (lavanda): [FM de 8 operadores](Track-views-ES#fm); con el FM ya puesto, un toque = la página FM, mantenido = los 24 instrumentos en las filas 1, 2 y 4 |
| **16** | la [voz](Track-views-ES#voces) (VA y FM): toque = polifonía, mantenido = los modos de voz en 17-24 |
| **14** | el enlace estéreo |
| **8** | cierra |

El del motor de la pista, brillante; los demás, tenues. La fuente de la entrada: las entradas (ámbar tenue), el retorno de reverb (crema), el de delay (melocotón).

Shift + estos pads, como el original. Los loops muy cortos suenan a su longitud (en el original se repetían cada ~128 muestras). Hasta Alpha 0.11 el sonido estaba en los pads 5-8, la entrada en 15 / 16 y el VA / FM / poly en 11-13.

<a id="samplerec"></a>

## 4.2 Sample Rec

*Cómo se llega:* botón Sample Rec

| Gesto | Qué hace |
|---|---|
| **Pad 23** | ★ de-clicker de los loops de todas las pistas, encendido / apagado (encendido al arrancar) *(desde Alpha 0.04)* |
| **Pad 24** | ★ **grabación estéreo**: L en el hueco elegido, R en el siguiente (que debe estar vacío; si no, solo el primero, en mono); apagada al arrancar *(desde Alpha 0.04)* |
| **Duplicate + hueco A, Duplicate + hueco B** | ★ copia el sample A en B, también desde otro pack (no en las versiones S) *(desde Alpha 0.01)* |
| **Fixed Recording** (pads 17-21, del original) | con reloj MIDI externo, usa el tempo del reloj que llega *(desde Alpha 0.02)* |

**Copiar un sample** (transporte parado): Duplicate + hueco con sample (parpadea en amarillo); Duplicate + hueco B (de este pack o, tras cargar otro, de ese): verde ~1,5 s y B suena al momento. Si B tiene sample, parpadea en blanco y Duplicate + B otra vez antes de ~5 s lo sobrescribe. Rojo = no se ha podido (memoria llena, aparato ocupado o pack interno).

<a id="patches"></a>

## 4.3 Patches del pack y starters

*Cómo se llega:* Sample mode: mantener un pad de motor, o el pad 8

Cada pack tiene **64 patches** de sinte y granular en su banco de patches de la tarjeta *(Alpha 0.13)*.

| Gesto | Qué hace |
|---|---|
| **Pad 8 mantenido** (con el selector abierto o cerrado) | los 64 patches del pack en las filas 1, 2 y 4; **▲ / ▼** = la página |
| En la lista: **toque** | carga el patch en la pista (pone su motor) |
| **Clear + patch, dos veces** | guarda el sonido de la pista en ese hueco |
| **Duplicate + A, luego B** | intercambia A y B; **Duplicate + A, otro pack, Duplicate + B** = copia A en B |
| **Pad de motor mantenido** (20 VA, 23 granular, 24 FM) | sus **starters**: 8 VA, 8 granulares o los 24 instrumentos FM; un toque carga |
| **Clear + botón de pista** (vistas de pista) | la pista vuelve al último patch o starter que cargó |
| **Clear + knob** (OSC 1 / OSC 2, Granular, FM) | ese knob vuelve al valor del patch cargado |

Un hueco vacío del pack enseña primero un patch de ejemplo hasta que guardas encima. **No están en Alpha 0.13S, 0.14S ni 0.15S** (escriben en la tarjeta).
