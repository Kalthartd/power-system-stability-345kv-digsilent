# Análisis de Estabilidad y Capacidad de Transmisión en Enlace de 345 kV (DIgSILENT PowerFactory)

Estudio integral de estabilidad estática y dinámica en un sistema eléctrico de potencia enmallado de 10 generadores y 345 kV, desarrollado en **DIgSILENT PowerFactory**. El proyecto determina el límite operativo seguro de transferencia de potencia activa en el corredor de doble circuito **Bus 19 – Bus 16** bajo criterios de seguridad $N-1$ (normativa chilena NTSyCS / Coordinador Eléctrico Nacional) y estima el factor **BIAS ($\beta$)** para el Control Secundario de Frecuencia (AGC).

---

## Resumen Ejecutivo de Resultados

| Fenómeno / Parámetro Evaluado | Criterio Normativo / Metodología | Resultado Clave | Impacto Operativo |
| :--- | :--- | :--- | :--- |
| **Estabilidad de Tensión ($N-1$)** | Banda de alerta $0{,}93\text{ – }1{,}07\text{ pu}$ + margen operativo del $10\%$ | Límite teórico: $2083{,}7\text{ MW}$<br>**Límite seguro: $1874\text{ MW}$** | **Factor limitante** de la capacidad del enlace Bus 19 – Bus 16. |
| **Estabilidad Oscilatoria** | Análisis Modal ($\zeta_{\min} \ge 5\%$ en condición $N-1$) | $\zeta_{\text{base}} = 2{,}82\% \rightarrow \mathbf{5{,}08\%}$ tras ajuste en **G10** | Sin restricción de flujo en el enlace; requiere sintonía de control en G10. |
| **Estabilidad Angular Transitoria** | Simulaciones RMS ante fallas $N-1$ y $N-2$ ($\vert{}\Delta\delta\vert{} \le 120^\circ$) | Excursión máx. $N-2$: $-103{,}1^\circ$ (estable) | Sin restricción de transferencia para contingencias creíbles. |
| **Factor BIAS del Sistema ($\beta$)** | Desconexión de unidades G03, G05 y G07 sin AGC ($t = 200\text{ s}$) | **$\beta = 704{,}84\text{ MW/Hz}$** | Parámetro base para despacho óptimo de regulación secundaria (AGC). |

---

## Estructura del Repositorio

```text
power-system-stability-345kv-digsilent/
├── docs/
│   └── Estudio_Estabilidad_Enlace_345kV.pdf   # Informe técnico completo
├── images/
│   ├── curva_pv.png                           # Curva PV y límite de regulación en Bus 16
│   ├── analisis_modal_pss.png                 # Autovalores antes y después del ajuste en G10
│   └── respuesta_frecuencia_bias.png          # Respuesta primaria de frecuencia (G03, G05, G07)
├── simulation/                                # Base de datos PowerFactory (.pfd) y planillas de cálculo
└── README.md