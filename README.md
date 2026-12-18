# Biomecánica Computacional — UdeA 2025-2 / Computational Biomechanics

**ES** · Dos proyectos de prótesis de miembro inferior, Universidad de Antioquia (Bioingeniería).
**EN** · Two lower-limb prosthesis projects, Universidad de Antioquia (Bioengineering).

Autores / Authors: Alejandro Loturco Acevedo · Ruben Dario Caro

## 1. Rodilla policéntrica transfemoral / Polycentric transfemoral knee
Mecanismo de 4 barras (Grashof válido: 20,22 ≤ 22,75), análisis del CIR en GeoGebra, modelo en Fusion, sujeto de referencia de 57 kg.
Four-bar mechanism (valid Grashof), ICR path analysis in GeoGebra, Fusion model, 57 kg reference subject.

- `informe_E3.pdf`, `presentacion_E4.pdf`
- `geogebra/` síntesis y trayectoria del CIR · `cad/` modelo `.step` · `matlab/` ángulos articulares (Grood & Suntay)

## 2. Pie ESAR — DOE y ANOVA / ESAR foot — DOE and ANOVA
Diseño factorial 2×2 (huecos 9/15 mm × plano/curvo), simulación estática en Fusion para *push-off* y *loading response*, ANOVA de dos factores con dos mallas como réplicas.
2×2 factorial (hole size × curvature), static FE in Fusion, two-way ANOVA with two mesh sizes as replicates.

**Hallazgos / Findings:** los huecos dominan la respuesta (9→15 mm: ≈+21 % desplazamiento y ≈−17 % rigidez en *loading response*); la curvatura solo es significativa en esa fase; la interacción es débil.
Hole size dominates; curvature matters only in loading response; interaction is weak.

**Limitaciones / Limitations:** resultados deterministas (el error mide sensibilidad a la malla); la tensión de von Mises no convergió; la energía almacenada ½Fδ es una cota superior; el retorno de energía requiere datos de histéresis.

- `informe_ANOVA.pdf`, `Anova_E7_final.xlsx`, `datos/GRF.xlsx`

## Créditos y licencias / Credits
Ver `LICENSE`. Scripts de MATLAB: M. Rabuffetti; I. Carpinella (2019). El dataset de marcha (`Subject28.mat`) no se incluye; descárguelo de su fuente original.
