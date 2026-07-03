# IsoLATER — Bitácora de Desarrollo y Estudio

> Audio source separation: aislar voces e instrumentos de canciones.
> Objetivo: aprender los conceptos mientras construimos algo real.

---

## Estado del proyecto

| Etapa | Estado |
|-------|--------|
| 1. CLI mínima (Demucs) | ⬜ Pendiente |
| 2. Pipeline propio | ⬜ Pendiente |
| 3. Interfaz (web o desktop) | ⬜ Pendiente |

---

## Decisiones de arquitectura

| Decisión | Elegido | Por qué |
|----------|---------|---------|
| Motor de separación | Demucs (Meta) | Estado del arte, open source, Python |
| Entrenar modelo propio | ❌ No | Requiere GPU potente, semanas, deep learning avanzado |
| Lenguaje | Python 3.10+ | Ecosistema ML, soporte nativo de Demucs |
| GPU | Opcional | CPU funciona, tarda más por canción |

---

## Mapa de conceptos

### 1. Audio digital (base)

**Qué es la señal de audio**
Una onda de presión capturada como serie de números en el tiempo. Cada número es una "muestra" (sample).

**Conceptos clave:**
- **Sample rate**: cuántas muestras por segundo. CD = 44.100 Hz. Cuanto mayor, más fiel al original.
- **Bit depth**: cuántos bits por muestra. 16-bit (CD), 24-bit (studio). Define el rango dinámico.
- **PCM** (Pulse Code Modulation): el formato raw. Un WAV es básicamente headers + PCM.
- **Canales**: mono (1) o stereo (2). Un archivo stereo tiene dos señales paralelas (L y R).

**Por qué importa para este proyecto:**
Demucs trabaja internamente con audio de 44.1kHz stereo. Si tu canción tiene otro sample rate, hay que resamplearla. Entender esto te evita bugs silenciosos donde el audio sale distorsionado.

---

### 2. Dominio de frecuencia (el concepto central)

**El problema:**
En el tiempo, voz y guitarra están mezcladas en la misma onda. No podés separar "lo de acá" de "lo de allá" mirando solo la amplitud en el tiempo.

**La solución: la Transformada de Fourier**
Convierte la señal del dominio del tiempo al dominio de la frecuencia: en vez de "qué tan fuerte suena en el momento X", te dice "qué frecuencias están presentes y con qué intensidad".

**STFT** (Short-Time Fourier Transform):
La versión práctica. Divide la señal en ventanas cortas de tiempo y aplica Fourier a cada una. El resultado es un **espectrograma**: una "foto" 2D del audio donde:
- Eje X = tiempo
- Eje Y = frecuencia
- Color/intensidad = amplitud

```
Frecuencia
    |  [grave]      [agudo]
8kHz|  ░░░░░████░░░░░░░░
4kHz|  ░████████░░████░░
2kHz|  ████████████████░
 0Hz|__________________
        0s   1s   2s   3s
```

**Por qué los modelos usan espectrogramas:**
Una imagen 2D puede procesarse con redes convolucionales (las mismas que reconocen fotos). El modelo aprende "esta textura en el espectrograma = voz".

---

### 3. Cómo funciona la separación de fuentes

**Dos enfoques principales:**

**a) Máscara en espectrograma** (enfoque clásico con redes):
1. Calcular el espectrograma de la mezcla
2. La red predice una máscara (valores entre 0 y 1) por stem
3. Máscara × espectrograma = espectrograma del stem
4. Reconstruir audio con ISTFT (inversa)

**b) Waveform-to-waveform** (enfoque de Demucs):
La red trabaja directamente en la forma de onda de audio (en el tiempo), sin calcular espectrograma explícitamente. Más moderno, mejores resultados.

**Los stems que produce Demucs:**
- `vocals` — voces
- `drums` — batería
- `bass` — bajo
- `other` — todo lo demás (guitarra, teclados, etc.)

**Truco para karaoke:**
`instrumental = drums + bass + other` (sumar las 3 señales de audio)

---

### 4. Ecosistema Python para audio

| Librería | Para qué |
|----------|---------|
| `demucs` | Separación de fuentes (el motor principal) |
| `librosa` | Análisis de audio: cargar, visualizar, calcular espectrogramas, features |
| `soundfile` / `scipy.io.wavfile` | Leer y escribir WAV |
| `ffmpeg` (CLI) | Conversión de formatos (MP3 → WAV, etc.) |
| `torch` (PyTorch) | Backend de Demucs, corre el modelo |
| `numpy` | Operaciones sobre arrays de audio |

---

## Recursos de estudio

### Audio y señales
- **[3Blue1Brown — But what is a Fourier transform?](https://www.youtube.com/watch?v=spUNpyF58BY)** — La mejor visualización de la transformada de Fourier. Empezá acá.
- **[The Scientist and Engineer's Guide to Digital Signal Processing](http://www.dspguide.com/)** — Libro gratuito, capítulos 1-8 para lo que necesitamos.
- **librosa docs — Tutorial "Working with audio data"** — Muy claro, con ejemplos reales.

### Separación de fuentes
- **[Demucs — Paper original (Meta AI)](https://arxiv.org/abs/1911.13254)** — Entender qué hace el modelo que usamos.
- **[MUSDB18 dataset](https://sigsep.github.io/datasets/musdb.html)** — El dataset de referencia con el que se entrena/evalúa.
- **[Open-Unmix](https://github.com/sigsep/open-unmix-pytorch)** — Alternativa a Demucs, más educativa para entender el enfoque de máscaras.

### Práctica
- **[Demucs GitHub](https://github.com/facebookresearch/demucs)** — Documentación, modelos disponibles, uso por CLI y API Python.

---

## Decisiones de diseño pendientes

- [ ] ¿Interfaz web (FastAPI + React/plain JS) o desktop (Tauri, Electron, tkinter)?
- [ ] ¿Exportar solo WAV o también MP3/FLAC?
- [ ] ¿Soporte batch (varias canciones a la vez)?
- [ ] ¿Visualización de waveform en tiempo real?

---

## Log de sesiones

### 2026-07-03
- Definición del proyecto y objetivos
- Decisión: usar Demucs como motor (no entrenar modelo propio)
- Mapeados los 4 conceptos fundamentales a dominar en orden
- Definidas las 3 etapas de desarrollo
- Creada esta bitácora
- **Próximo paso**: instalar dependencias y construir la CLI mínima (Etapa 1)
