[English version](Mix-and-effects) · [Manual ilustrado](https://ghillermo.github.io/CIRCUIT-REMIX/) · Alpha 0.15

# 5. Mezcla y efectos

> ⚠️ **Alpha 0.15 es experimental:** el secuenciador de efectos y el looper (Alpha 0.13) se han probado en el aparato; casi todo lo demás desde Alpha 0.04, sobre todo en emulación. **Haz una copia de tu tarjeta SD.**

- [5.1 Mixer](#mixer)
- [5.2 FX y Sidechain](#fx)
- [5.3 Grid FX: secuenciador de efectos y looper](#gridfx)

<a id="mixer"></a>

## 5.1 Mixer

*Cómo se llega:* botón Mixer

| Gesto | Qué hace |
|---|---|
| **Shift + pad de pista** (fila 1) | mute de esa pista en el compás siguiente (el pad parpadea; otra vez = cancelar; parado, al momento) *(desde Alpha 0.0)* |
| **Shift + knob** (página de niveles) | derecha = nivel 100; izquierda = 0 (grabando, queda como automatización) *(desde Alpha 0.0)* |
| **Shift + pads 9-16** | la escena actual se repite 1-8 veces; sonando, con Shift, la vuelta que suena en blanco *(desde Alpha 0.0)* |
| **Página de panoramas, Shift + knob** a la derecha / izquierda | ★ **modo cue** sí / no (botón 19 en rosa): la mezcla por la salida izquierda, el cue por la derecha *(desde Alpha 0.04)* |
| **Modo cue, knob** | el envío al cue de su pista (knobs en rosa, brillo = envío); una pista silenciada con envío suena solo en el cue; Clear + knob = 0 |

El pad 9 sin Shift sigue siendo el Mute Recall del original. El modo cue no se guarda.

La vista Grid FX (Shift + Mixer): ver [Grid FX](#gridfx) *(Alpha 0.13)*. Los huecos fijados con el pad 16 se ven en fuerte, como en el original.

<a id="fx"></a>

## 5.2 FX y Sidechain

*Cómo se llega:* botón FX; Sidechain = Shift + FX

| Vista | Gesto | Qué hace |
|---|---|---|
| FX | **▼ / ▲** | los knobs pasan a los envíos de **reverb** (▼, crema) / **delay** (▲, melocotón) de las 8 pistas *(desde Alpha 0.0)* |
| FX | **Shift + knob** | delay: K1 time, K2 sync, K3 feedback, K4 width, K5 ratio, K6 slew; reverb: K1 tipo, K2 decay, K3 damping |
| FX | **Shift + ▲ / ▼** | resonancia del filtro master ±16 (global, del aparato) |
| FX | **Duplicate** | reset: envíos a 0, filtro master al centro |
| FX | **Clear + knob** | el envío de esa pista a 0 |
| Sidechain | **K1-K4** | ataque, hold, decay y profundidad del sidechain de la pista elegida *(desde Alpha 0.0)* |
| Sidechain | **K5** | umbral del compresor master (a tope = el del original) *(desde Alpha 0.01)* |
| Sidechain | **K6 / K7 / K8** | soft clip / ataque / release del compresor master |
| Sidechain | **Clear + knob** | K1-K4: el valor de su preset; K6-K8: el de fábrica; K5: el umbral del original |

Con Shift, el brillo de cada knob muestra su valor. Reverb, delay y sidechain se guardan con el proyecto; la resonancia y el compresor son del aparato. El compresor solo se oye si está encendido (Advanced Setup).

<a id="gridfx"></a>

## 5.3 Grid FX: secuenciador de efectos y looper

*Cómo se llega:* Shift + Mixer (la vista Grid FX); Sample mode, selector, pad 21

**Secuenciador de efectos** *(Alpha 0.13)*: una pista hace sonar los Grid FX en lugar de samples.

| Gesto | Qué hace |
|---|---|
| **Sample mode, selector (pad 8), pad 21** | la pista elegida es una **pista de efectos** (azul; otra vez = no) |
| En su vista: **pads 17-32** | los 16 huecos del Grid FX, cada uno tenue en el color de su efecto; en fuerte el que suena |
| **Un paso** | enciende el hueco de su sample (flip) mientras dura su nota |
| **Mantener un paso** (filas 1-2) | enciende su efecto hasta soltarlo |
| **Octave ▼ + paso / Octave ▲ + paso** | ese paso: un efecto al azar / repetir el último |
| **K1-K8** de la pista de efectos | cuánto de cada pista pasa por el Grid FX (todo al empezar); se automatizan |
| **Vista Grid FX: hueco mantenido + K2** *(Alpha 0.14)* | el tipo mientras se mantiene, como en el original: Beat Repeat, Reverser, Gater, **Auto-Filter**, Phaser, Vinyl, **Digitiser** *(Alpha 0.15)* y los nuevos **delay throw** (melocotón: el delay de todas las pistas) y **reverb throw** (crema); al soltar, el hueco vuelve a su tipo guardado. Ya no hay Shift + K1 |
| **Hueco de lanzamiento mantenido: K1 / K3** *(Alpha 0.15)* | K1 = el nivel de los envíos (100 al elegirlo), K3 = la realimentación del delay / el decay de la reverb; encendidos en su color, el brillo = el valor |
| **Pad 15 (modo de asignar del original) + hueco mantenido + K2 / K1 / K3** *(Alpha 0.15)* | lo guarda en el hueco: un lanzamiento guardado lanza con su nivel cada vez que se pulsa |

**Looper / sampler en vivo** *(Alpha 0.13)*, en la vista Grid FX (Shift + Mixer):

| Pad | Toque | Mantener | Shift + pad |
|---|---|---|---|
| **9** (graba la entrada de línea) | N compases | mientras se mantiene | armado: empieza en el compás siguiente; parado, al arrancar |
| **10** (remuestrea la mezcla tras el Grid FX, sin los loops) | N compases | mientras se mantiene | igual |
| **11-14** (los 4 loops) | una vez desde el principio | en bucle hasta soltar | bucle a tempo sí / no |

- Graba en el loop del último pad 11-14 tocado: **overdub** si ese pad está mantenido o su loop suena en bucle; si no, sustituye.
- **Shift + K8** = N: ½, 1, 2 o 4 compases (un cuarto de vuelta por paso; K8 en amarillo, naranja, rojo anaranjado o salmón). **Clear + pad 11-14** = vaciar.
- LEDs: 9 / 10 rojo tenue, rojo fuerte grabando, ámbar armado; 11-14 oscuro vacío, ámbar tenue con audio, medio el elegido, fuerte sonando.
- Hasta ≈ 6,7 s por loop, estéreo. Los loops no se guardan.
