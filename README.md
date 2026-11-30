# Emergence-Automata-Lab

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live%20Demo-00f3ff?style=for-the-badge&logo=github)](https://amurlaniakea.github.io/Emergence-Automata-Lab/)
[![License: AGPL-3.0-or-later](https://img.shields.io/badge/License-AGPL--3.0--or--later-ff007f?style=for-the-badge)](LICENSE)

Laboratorio interactivo de **morfogénesis y sistemas fuera del equilibrio** basado en un solucionador numérico por diferencias finitas en 2D del modelo de reacción-difusión de **Gray-Scott**, construido con **0 dependencias externas** (HTML5, CSS3 nativo y JavaScript plano).

## Arquitectura y modelo matemático

El sistema evoluciona dos concentraciones adimensionales $U(x,y,t)$ y $V(x,y,t)$ sobre un espacio bidimensional cerrado con topología de **toroide** (condiciones de contorno periódicas en ambos ejes):

$$\frac{\partial u}{\partial t} = D_u \nabla^2 u - u v^2 + F(1 - u)$$

$$\frac{\partial v}{\partial t} = D_v \nabla^2 v + u v^2 - (F + k) v$$

- **Operador Laplaciano ($\nabla^2$):** Convolución discreta con un **kernel de 9 puntos** (pesos: centro $-1.0$, vecinos ortogonales $+0.2$, vecinos diagonales $+0.05$) e integración explícita de Euler ($\Delta t = 1.0$) con $D_u = 0.2097$ y $D_v = 0.1050$.
- **Rendimiento en CPU sin dependencias:** Rejilla interna de **200 × 200** celdas en `Float32Array` (intercambio de buffers sin reasignaciones), reescalada visualmente a **450 × 450** píxeles mediante CSS con `image-rendering: pixelated`, ejecutando **10 subpasos físicos** por ciclo de `requestAnimationFrame` antes de volcar el resultado a `ImageData`.

## Interfaz y controles

- **Controles de precisión (4 decimales):**
  - **Tasa de alimentación ($F$):** de `0.0100` a `0.0900`.
  - **Tasa de eliminación ($k$):** de `0.0450` a `0.0700`.
- **Preajustes morfológicos de Turing:**
  - **Bacterias/Mitosis:** `F = 0.0545`, `k = 0.0620`
  - **Corales/Laberinto:** `F = 0.0367`, `k = 0.0649`
  - **Ondas Caóticas:** `F = 0.0260`, `k = 0.0530`
  - **Solitones/Puntos:** `F = 0.0290`, `k = 0.0570`
- **Perturbar / Resetear:** Restablece el campo a $U = 1.0, V = 0.0$ e inyecta una semilla central aleatoria de $V$ para iniciar la morfogénesis.
- **Siembra interactiva en vivo:** Haz clic y arrastra el cursor sobre el lienzo para inyectar concentraciones locales de compuesto $V$ y perturbar la dinámica en tiempo real.

## Honestidad epistemológica y límites de hardware

Dentro de la propia aplicación (en el bloque desplegable `<details>` inferior) se documentan tres puntos clave:
1. **Ecuaciones discretas:** Esquema explícito de diferencias finitas sobre la rejilla toroidal de 200 × 200.
2. **Idealización determinista:** No incorpora ruido estocástico macroscópico (fuera de la siembra inicial o la intervención del usuario), ni bioquímica celular real, advección o termodinámica microscópica completa.
3. **Límites de ejecución síncrona en JS plano:** Todo el cálculo se ejecuta de forma síncrona en el hilo principal de la CPU; cargas elevadas o limitaciones térmicas/energéticas del equipo pueden afectar la tasa de fotogramas.

---

## 📧 Contacto

- **Autor**: Pedro Sordo Martínez
- **e-mail**: amurlaniakea@gmail.com
- **Hugging Face**: [MagoPredator](https://huggingface.co/MagoPredator)

---

## Licencia

Este proyecto se distribuye bajo la **GNU Affero General Public License v3.0 or later** (`AGPL-3.0-or-later`). Consulta el archivo [LICENSE](LICENSE) para el texto completo.