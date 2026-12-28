# Jose Manuel Camacho Olaya (`JosetoCa`)

Estudiante e investigador en **Física Computacional, Óptica y Fotónica, Aprendizaje Automático y Análisis de Datos Experimentales** en el Instituto de Física, **Universidad de Antioquia**.

Desarrollo código científico reproducible en **Python (CPU y GPU/CUDA)** enfocado en óptica de Fourier, criptografía óptica, simulaciones numéricas (FEM, PWE, Monte Carlo, mecánica estadística y cuántica), instrumentación experimental y modelado cuantitativo con Machine Learning.

- **Contacto:** `jose.camacho1@udea.edu.co`
- **GitHub:** [github.com/JosetoCa](https://github.com/JosetoCa)

---

## Proyectos destacados

| Repositorio | Descripción | Stack principal |
|---|---|---|
| [**fourier-optics-gpu**](https://github.com/JosetoCa/fourier-optics-gpu) | Librería instalable (`lab_gpu`) acelerada en GPU con kernels CUDA fusionados para FFT óptica, propagación de Fresnel (TF/IR) y utilidades JTC. | Python, CuPy, CUDA, `pyproject.toml`, `unittest` |
| [**phononic-crystals-2d**](https://github.com/JosetoCa/phononic-crystals-2d) | Simulación PWE (GPU) y FEM 2.5D paralelo (CPU) de atenuación acústica en cristales fonónicos 2D con defectos estructurales + manuscrito LaTeX. | Python, CuPy, Gmsh, Meshio, SciPy Sparse, LaTeX |
| [**jtc-optical-secret-sharing**](https://github.com/JosetoCa/jtc-optical-secret-sharing) | Esquemas umbral $(t, n)$ de compartición óptica de secretos en JTC (Lagrange en $\mathbb{R}/\mathbb{C}$, Gerchberg–Saxton y hologramas BAE para SLM). | Python, CuPy, `lab_gpu`, NumPy, `slmpy` |
| [**football-match-prediction-ml**](https://github.com/JosetoCa/football-match-prediction-ml) | Pipeline ETL y ML cuantitativo anti-*data leakage*: Elo dinámico, Regresión Bivariada de Poisson, Dixon–Coles, CatBoost, ensambles calibrados y backtesting Kelly/EV. | Python, Pandas, Scikit-learn, CatBoost, SciPy, SQLite |
| [**jtc-deep-learning-decryption**](https://github.com/JosetoCa/jtc-deep-learning-decryption) | Modelos de Deep Learning (ResNet, U-Net, atención y entrenamiento *on-the-fly*) para recuperación de imágenes encriptadas en JTC. | Python, TensorFlow/Keras, NumPy, SciPy |
| [**blender-jtc-optical-bench**](https://github.com/JosetoCa/blender-jtc-optical-bench) | Librería procedural `optical_bench` en Blender Cycles GPU para construir y renderizar bancos de óptica experimental en 3D con materiales PBR. | Python, Blender (`bpy`), Cycles GPU |

---

## Portafolio completo por área temática

### 1. Óptica Computacional, Fotónica y Visualización 3D
- [**fourier-optics-gpu**](https://github.com/JosetoCa/fourier-optics-gpu) — Paquete `lab_gpu` en GPU (CuPy + kernels CUDA) para óptica de Fourier, Fresnel y JTC.
- [**fourier-optics-cpu**](https://github.com/JosetoCa/fourier-optics-cpu) — Paquete `funciones` en CPU (derivado de [`elgaral/Propagadores`](https://github.com/elgaral/Propagadores) con autorización) para campos de entrada, propagación paraxial y `FieldPlotter`.
- [**fourier-optics-simulations**](https://github.com/JosetoCa/fourier-optics-simulations) — Simulaciones de difracción de Fresnel, sistemas 2f/4f, filtrado espacial y correlación JTC con speckle.
- [**diffraction-vortex-expansions**](https://github.com/JosetoCa/diffraction-vortex-expansions) — Expansiones de Fourier, hologramas de tenedor para vórtices ópticos (Heckenberg/Basistiy) y simulaciones Monte Carlo de difracción.
- [**blender-jtc-optical-bench**](https://github.com/JosetoCa/blender-jtc-optical-bench) — Librería `optical_bench` en Blender 3D para bancos ópticos experimentales.

### 2. Criptografía Óptica e Inteligencia Artificial Aplicada
- [**jtc-optical-secret-sharing**](https://github.com/JosetoCa/jtc-optical-secret-sharing) — Compartición óptica de secretos $(t, n)$ en GPU y pipeline experimental multiusuario para SLM.
- [**jtc-deep-learning-decryption**](https://github.com/JosetoCa/jtc-deep-learning-decryption) — Redes neuronales (ResNet, U-Net, atención) sobre encriptación óptica JTC en 6 regímenes progresivos.
- [**jtc-experimental-optics**](https://github.com/JosetoCa/jtc-experimental-optics) — Simulaciones 2f/4f/JTC/SLM, procesamiento experimental en GPU (`lab_gpu`) y red ResNet con *skip connections*.

### 3. Física Computacional (Acústica, Estadística y Cuántica)
- [**phononic-crystals-2d**](https://github.com/JosetoCa/phononic-crystals-2d) — Cristales fonónicos acústicos 2D con defectos: PWE (GPU), FEM 2.5D paralelo (CPU) y preimpresión LaTeX.
- [**statistical-physics-simulations**](https://github.com/JosetoCa/statistical-physics-simulations) — Discos rígidos 2D (MCMC y dinámica molecular por eventos) y condensación de Bose–Einstein 3D en $^{87}\mathrm{Rb}$ (caja cúbica vs. trampa armónica).
- [**quantum-heterostructures-1d**](https://github.com/JosetoCa/quantum-heterostructures-1d) — Heteroestructuras cuánticas 1D (pozo finito, pozo doble por matriz de transferencia, superredes y mapa de trazas fractal de Thue–Morse) + informe LaTeX.

### 4. Física Experimental, Polarimetría e Instrumentación
- [**speckle-analisis**](https://github.com/JosetoCa/speckle-analisis) — Caracterización estadística y espacial (contraste, $\chi^2$, autocorrelación, gamma) de patrones de speckle de difusores fabricados experimentalmente.
- [**Stokes-parameters**](https://github.com/JosetoCa/Stokes-parameters) — Polarimetría experimental y cálculo armónico de los parámetros de Stokes $(s_0, s_1, s_2, s_3)$ con sustracción de *dark frames*.
- [**experimental-spectroscopy-instrumentation**](https://github.com/JosetoCa/experimental-spectroscopy-instrumentation) — Análisis EDXRF (`.mca`), reflectancia/absorbancia + colorimetría CIE D65, graficador serial en tiempo real (`PyQt5`/`PyQtGraph`) e interfaz LabVIEW.
- [**experimental-physics-iv**](https://github.com/JosetoCa/experimental-physics-iv) — Análisis experimental de radiación de fondo (Poisson), constante de Planck, Franck–Hertz, dilatación térmica y caracterización UV-Vis/Tauc + DRX de $\mathrm{ZnO}$.

### 5. Ciencia de Datos y Machine Learning Cuantitativo
- [**football-match-prediction-ml**](https://github.com/JosetoCa/football-match-prediction-ml) — Ingeniería de datos ETL, sistema Elo anti-*leakage*, modelos de goles (Bivariate Poisson, Dixon–Coles), CatBoost, ensambles calibrados y backtesting financiero (EV / Kelly).

---

## Habilidades técnicas (respaldadas por los proyectos)

| Área | Herramientas y tecnologías |
|---|---|
| **Computación científica y GPU** | Python, NumPy, SciPy (sparse, optimize, signal, stats), CuPy, kernels CUDA (`ElementwiseKernel`), multiprocessing (`ProcessPoolExecutor`), Gmsh, Meshio |
| **Machine Learning y Ciencia de Datos** | TensorFlow / Keras, Scikit-learn, CatBoost, Pandas, PyArrow (Parquet), SQLite, RapidFuzz, modelado estadístico (Poisson bivariada, Dixon–Coles, Elo, Monte Carlo / MCMC) |
| **Óptica, Fotónica e Imágenes** | Óptica de Fourier, propagación de Fresnel (TF/IR), JTC, algoritmos iterativos (Gerchberg–Saxton), polarimetría de Stokes, análisis de speckle, Pillow, scikit-image, OpenCV |
| **Instrumentación, 3D y Documentación** | PyQt5, PyQtGraph, PySerial, LabVIEW, Blender Python (`bpy` / Cycles), Matplotlib, Jupyter, LaTeX / BibTeX |
| **Ingeniería de software** | Git, GitHub (submódulos, historial limpio), empaquetado Python (`pyproject.toml`, `setuptools`), pruebas unitarias (`unittest`/`pytest`), entornos virtuales |
