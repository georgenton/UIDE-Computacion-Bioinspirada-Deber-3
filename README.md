# 📊 Tarea Semana 3 — Optimización Multiobjetivo con NSGA-II

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pymoo](https://img.shields.io/badge/pymoo-0.6+-FF6B35?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Maestría en Inteligencia Artificial Aplicada (MIA-B)**  
Universidad Internacional del Ecuador — UIDE  
Materia: Computación Bioinspirada · Docente: Marcelo Guato Burgos, PhD

</div>

---

## 👥 Equipo — Grupo 3

| Estudiante | GitHub |
|---|---|
| César Nelson Abarca Araujo | — |
| Jorge Armando Quizamanchuro Fuel | [@georgenton](https://github.com/georgenton) |
| Robinson Damián Chiluisa Gallardo | — |

---

## 🎯 Descripción del Reto

Este trabajo modifica un modelo financiero de optimización multiobjetivo para incorporar **dos nuevas restricciones de negocio** que lo hacen más realista:

| Modificación | Descripción | Impacto |
|---|---|---|
| **Restricción presupuestaria** | `x1 + 0.8·x2 ≤ 12` — presupuesto máximo en unidades monetarias | Elimina soluciones de alta inversión sin límite |
| **RF con rendimientos decrecientes** | `RF = 10·√(x1+1) + 0.5·x2 − 0.1·x2²` | Modela la realidad económica: cada unidad adicional de NIT aporta menos |

El algoritmo **NSGA-II** (Non-dominated Sorting Genetic Algorithm II) encuentra el **Frente de Pareto** resultante: el conjunto de estrategias de inversión donde ya no se puede mejorar el rendimiento financiero sin aumentar los gastos administrativos, y viceversa.

---

## 🧠 Conceptos Clave

### Optimización Multiobjetivo

El problema tiene **dos objetivos en conflicto**:

```
Maximizar  RF(x1, x2) = 10·√(x1+1) + 0.5·x2 − 0.1·x2²   [Rendimiento Financiero]
Minimizar  GA(x1, x2) = 50/(x2+1) + 0.2·(x1−5)² + 5       [Gastos Administrativos]

Sujeto a:  x1 + 0.8·x2 ≤ 12   [Restricción presupuestaria]
           x1, x2 ∈ [0, 10]    [Dominio de decisión]
```

Donde:
- **x1 = NIT** — Nivel de Inversión en Nuevas Tecnologías
- **x2 = GES** — Grado de Externalización de Servicios

### Frente de Pareto

Una solución A **domina** a B cuando:
- A es ≥ B en **todos** los objetivos, **y**
- A es > B en **al menos uno**

El Frente de Pareto agrupa todas las soluciones que ninguna otra domina. Cada punto del frente representa un equilibrio óptimo diferente entre RF y GA.

### Restricciones en pymoo

pymoo espera restricciones de desigualdad en la forma `g(x) ≤ 0`:

```python
# La restricción x1 + 0.8·x2 ≤ 12 se transforma en:
g1 = x1 + 0.8*x2 - 12   # ≤ 0 cuando es factible
out["G"] = np.array([g1])
```

---

## 📁 Estructura del Repositorio

```
UIDE-Computacion-Bioinspirada-Deber-3/
│
├── Deber_semana3-G3-Optimizacion_Multiobjetivo_NSGA2.ipynb   # Notebook principal
│
└── README.md                                                   # Este archivo
```

---

## 📓 Estructura del Notebook

El notebook está organizado en **13 secciones** con 24 celdas:

| Sección | Contenido |
|---|---|
| 1. Marco Teórico | NSGA-II, Frente de Pareto, restricciones en pymoo, analogías |
| 2. Instalación e Imports | pymoo, numpy, matplotlib, configuración de estilo |
| 3. Parámetros Globales | `POP_SIZE=150`, `N_GEN=300`, `SEED=42`, dominio y presupuesto |
| 4. Funciones Objetivo | Implementación y gráfica comparativa RF original vs RF decreciente |
| 5. Problema Original | Código base del enunciado sin modificaciones (referencia) |
| 6. Problema Modificado | **`n_constr=1`**, **`out["G"]`**, RF con `10·√(x1+1)` |
| 7. Comparación de Frentes | Superposición original vs reto con colorbar de costo presupuestario |
| 8. Espacio de Decisión | Dos gráficas: coloreadas por RF y por GA, con región infactible |
| 9. Recomendación Automática | Mínima distancia al punto ideal normalizado |
| 10. Análisis (preguntas a–e) | Respuestas detalladas con números reales y analogías |
| 11. Ejemplos Individuales | Un caso por integrante (fibra óptica, SaaS, aerodinámica) |
| 12. Tabla Top-15 | Soluciones del frente ordenadas por RF con categorías |
| 13. Conclusiones | 5 hallazgos principales con tabla de analogías |

---

## 🚀 Instalación y Ejecución

### Requisitos

```bash
Python >= 3.10
```

### Instalación de dependencias

```bash
pip install -U pymoo numpy matplotlib
```

O dentro del notebook (primera celda):

```python
import sys
!{sys.executable} -m pip install -U pymoo
```

### Ejecución

```bash
# Clonar el repositorio
git clone https://github.com/georgenton/UIDE-Computacion-Bioinspirada-Deber-3.git
cd UIDE-Computacion-Bioinspirada-Deber-3

# Abrir el notebook
jupyter notebook Deber_semana3-G3-Optimizacion_Multiobjetivo_NSGA2.ipynb
```

---

## 📊 Resultados Principales

### Comparación de frentes

| Métrica | Frente Original | Frente del Reto |
|---|---|---|
| RF máximo | ≈ 121.6 | ≈ 33.8 |
| GA mínimo | ≈ 9.6 | ≈ 9.8 |
| Restricción activa | Ninguna | `x1 + 0.8·x2 ≤ 12` |
| Función RF | `(x1+1)²` | `10·√(x1+1)` |

### Solución recomendada

La solución de compromiso óptimo (mínima distancia al punto ideal normalizado):

```
NIT (x1) ≈ 7.56   →  inversión tecnológica en zona de máximo aprovechamiento del sqrt
GES (x2) ≈ 5.54   →  externalización moderada-alta para reducir GA
RF       ≈ 28.96
GA       ≈ 13.96
Costo    ≈ 11.99  ≤ 12 ✓
```

### Gráficas generadas

| Figura | Descripción |
|---|---|
| `fig_funciones_objetivo.png` | Comparativa RF original vs decreciente + mapa región factible |
| `fig_comparacion_frentes.png` | Superposición frente original y frente del reto |
| `fig_espacio_decision.png` | Espacio NIT×GES coloreado por RF y GA |
| `fig_recomendacion.png` | Frente del reto con la solución recomendada marcada |

---

## 💡 Ejemplos de Aplicación del Frente de Pareto

Cada integrante propone un caso real de su ámbito laboral:

| Integrante | Dominio | Variables | Objetivos |
|---|---|---|---|
| **César Abarca** | Redes de fibra óptica (Telconet) | Frecuencia de inspección · Presupuesto de materiales | Maximizar disponibilidad · Minimizar costo operativo |
| **Jorge Quizamanchuro** | Plataforma SaaS multi-tenant (NestJS + K8s) | Réplicas del servicio · Pool de conexiones Prisma | Minimizar latencia p95 · Minimizar costo mensual por tenant |
| **Robinson Chiluisa** | Diseño aerodinámico de superficies | Camber del perfil · Ángulo de ataque | Maximizar CL · Minimizar CD |

---

## 🔢 Fórmulas de Referencia

```
# Funciones objetivo
RF_orig(x1,x2)  = (x1+1)²  + 0.5·x2 - 0.1·x2²
RF_nuevo(x1,x2) = 10·√(x1+1) + 0.5·x2 - 0.1·x2²
GA(x1,x2)       = 50/(x2+1) + 0.2·(x1-5)² + 5

# Restricción (forma pymoo: g(x) ≤ 0)
g1(x)           = x1 + 0.8·x2 - 12

# Dominancia de Pareto
A domina B  ⟺  A ≥ B en todos los obj. ∧ A > B en al menos uno

# Recomendación (mínima distancia al ideal)
dist(i) = √((1 - RF_norm_i)² + GA_norm_i²)
```

---

## 🔗 Repositorios del Grupo 3

| Tarea | Repositorio | Contenido |
|---|---|---|
| **Semana 1** | [UIDE-Computacion-Bioinspirada-Deber-1](https://github.com/georgenton/UIDE-Computacion-Bioinspirada-Deber-1) | Lógica difusa (derrape, riesgo crediticio) + PSO formación de drones |
| **Semana 2** | [UIDE-Computacion-Bioinspirada-Deber-2](https://github.com/georgenton/UIDE-Computacion-Bioinspirada-Deber-2) | Algoritmos Genéticos con Fitness Sharing — función multimodal 4 picos |
| **Semana 3** | Este repositorio | Optimización multiobjetivo NSGA-II con restricción presupuestaria |

---

## 📚 Referencias

- Deb, K., Pratap, A., Agarwal, S., & Meyarivan, T. (2002). *A fast and elitist multiobjective genetic algorithm: NSGA-II*. IEEE Transactions on Evolutionary Computation, 6(2), 182–197.
- Blank, J., & Deb, K. (2020). *pymoo: Multi-Objective Optimization in Python*. IEEE Access, 8, 89497–89509.
- Guato Burgos, M. (2026). *Programación evolutiva y problemas multiobjetivo* [Material de clase]. UIDE — MIA-B.
- Documentación oficial pymoo: [https://pymoo.org](https://pymoo.org)

---

<div align="center">

*Computación Bioinspirada — MIA-B · UIDE · 2026*

</div>
