# Análisis de Estabilidad y Capacidad de Transmisión en Enlace de 345 kV (DIgSILENT PowerFactory)

Estudio integral de estabilidad estática y dinámica en un sistema eléctrico de potencia enmallado de 10 generadores y 345 kV, desarrollado en **DIgSILENT PowerFactory**. El proyecto determina el límite operativo seguro de transferencia de potencia activa en el corredor de doble circuito **Bus 19 – Bus 16** bajo criterios de seguridad $N-1$ (normativa chilena NTSyCS / Coordinador Eléctrico Nacional) y estima el factor **BIAS ($\beta$)** para el Control Secundario de Frecuencia (AGC).

---

## Resumen Ejecutivo de Resultados

| Fenómeno / Parámetro Evaluado | Criterio Normativo / Metodología | Resultado Clave | Impacto Operativo |
| :--- | :--- | :--- | :--- |
| **Estabilidad de Tensión ($N-1$)** | Banda de alerta $0{,}93\text{ – }1{,}07\text{ pu}$ + margen operativo del 10% | Límite teórico: $2083{,}7\text{ MW}$<br>**Límite seguro: $1874\text{ MW}$** | **Factor limitante** de la capacidad del enlace Bus 19 – Bus 16. |
| **Estabilidad Oscilatoria** | Análisis Modal ($\zeta_{\min} \ge 5$% en condición $N-1$) | $\zeta_{\text{base}} = 2{,}82$% $\rightarrow$ **5,08%** tras ajuste en **G10** | Sin restricción de flujo en el enlace; requiere sintonía de control en G10. |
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
├── simulation/                                # Planillas de cálculo y procesamiento de datos
└── README.md
```

*(Nota: El archivo binario `.pfd` con la red base se omite por corresponder a material académico del curso).*

---

## Metodología y Análisis Técnico

### 1. Capacidad de Transmisión del Corredor Bus 19 – Bus 16 (345 kV)

#### a) Estabilidad de Tensión y Sensibilidades ($dV/dP$, $dV/dQ$)
* **Escenario:** Pérdida de uno de los circuitos paralelos (`Line 16-19 A`), incrementando gradualmente la inyección de potencia activa desde el Bus 19 hacia el Bus 16.
* **Hallazgos:** El perfil de tensión en el **Bus 16** alcanza el umbral mínimo admisible para estado de alerta $N-1$ ($0{,}93\text{ pu}$) a una transferencia de **$2083{,}72\text{ MW}$**, punto donde las derivadas parciales $dV/dP$ y $dV/dQ$ calculadas mediante el Jacobiano de PowerFactory evidencian una degradación pronunciada de la rigidez de tensión.
* **Límite Operativo:** Aplicando un margen de seguridad del **10%** conforme a los criterios operativos del Coordinador Eléctrico Nacional (CEN) y el Art. 4.1.3 de la NTSyCS para preservar reservas de control reactivo, se fija la capacidad máxima de transmisión en **$1874\text{ MW}$**.

![Curva PV en Bus 16](images/curva_pv.png)

#### b) Estabilidad Oscilatoria y Sintonización del Generador 10
* **Diagnóstico Modal:** En condición base y tras la desconexión del circuito `16-19 A`, el sistema exhibe modos electromecánicos subamortiguados ($\zeta = 3{,}78$% pre-contingencia y $\zeta = 2{,}82$% en $N-1$ a $\sim 1{,}11\text{ Hz}$), incumpliendo el mínimo exigido del 5%.
* **Participación y Controlabilidad:** El análisis de vectores propios identificó al **Generador 10 (G10)** —ubicado eléctricamente a $\sim 160\text{ km}$ del corredor bajo estudio— como el principal responsable de la oscilación.
* **Mitigación:** Tras ajustar los tiempos de respuesta del gobernador hidráulico ($\zeta = 4{,}5$%), se redujeron las ganancias del regulador automático de tensión (**AVR `avr_IEEET1`**, $K_a$) y del estabilizador de potencia (**PSS `pss_CONV`**, $K_{pss}$) desde $5\text{ pu}$ a **$2\text{ pu}$**. Esto eliminó la interacción adversa entre lazos de control y elevó el amortiguamiento modal a **5,08%** (validado mediante decremento logarítmico en simulación temporal con $\zeta \approx 6{,}17$%).

![Análisis Modal antes y después del ajuste en G10](images/analisis_modal_pss.png)

#### c) Estabilidad Angular Transitoria
* Se evaluaron múltiples contingencias severas en el dominio del tiempo (RMS) con despacho máximo en el área:
  * **Contingencias $N-1$:** Cortocircuito trifásico en `Line 16-19 A` con despeje en $20\text{ ms}$, falla en `Line 16-19 B` con despeje retardado de $100\text{ ms}$ en operación de circuito simple, y rechazo de carga de $628\text{ MW}$ (`Load 20`). Todos los rotores mantuvieron sincronismo y amortiguamiento estable.
  * **Contingencias $N-2$:** Apertura simultánea de `Line 23-24` y `Line 21-22`, y cortocircuito en la línea crítica `21-22` (cargada al 98%) con despeje en $60\text{ ms}$ más salida de `16-19 A`. La excursión angular máxima alcanzó **$-103{,}1^\circ$** respecto a la máquina de referencia (`G02`), dentro del límite normativo de $\pm 120^\circ$.
  * **Límite de Colapso ($N-3$):** La pérdida de sincronismo solo se desencadena al superponer una tercera contingencia simultánea (desconexión adicional de `Load 16`), escenario de probabilidad despreciable que no justifica restringir la operación normal del enlace.

---

### 2. Estimación del Factor BIAS del Sistema ($\beta$)

Para caracterizar la respuesta primaria de frecuencia del sistema sin distorsión del Control Automático de Generación (AGC), se ejecutaron simulaciones dinámicas de **$200\text{ s}$** desconectando individualmente tres unidades sincrónicas en $t = 2\text{ s}$ y midiendo la frecuencia de estado estacionario en el **Bus 3** a los $t = 180\text{ s}$ ($f_0 = 60\text{ Hz}$):

$$\beta = \frac{\Delta P}{\Delta f} \quad \left[\frac{\text{MW}}{\text{Hz}}\right]$$

| Unidad Desconectada | Potencia Pre-Falla ($\Delta P$) | Frecuencia Final ($f_{\text{est}}$) | Desviación ($\Delta f$) | BIAS Individual ($\beta_i$) |
| :--- | :---: | :---: | :---: | :---: |
| **G03** | $650\text{ MW}$ | $59{,}04\text{ Hz}$ | $0{,}96\text{ Hz}$ | $677{,}08\text{ MW/Hz}$ |
| **G05** | $508\text{ MW}$ | $59{,}36\text{ Hz}$ | $0{,}64\text{ Hz}$ | $793{,}75\text{ MW/Hz}$ |
| **G07** | $560\text{ MW}$ | $59{,}13\text{ Hz}$ | $0{,}87\text{ Hz}$ | $643{,}68\text{ MW/Hz}$ |
| **Promedio del Sistema** | — | — | — | **$704{,}84\text{ MW/Hz}$** |

![Respuesta de Frecuencia y Cálculo de BIAS](images/respuesta_frecuencia_bias.png)

Una estimación precisa de $\beta$ evita tanto la **sub-compensación** (error estacionario de frecuencia permanente por aporte insuficiente de reserva secundaria) como la **sobre-compensación** (sobreimpulsos de frecuencia y desgaste innecesario de turbinas) durante la operación del AGC.

---

## Herramientas Utilizadas
* **DIgSILENT PowerFactory:** Flujos de potencia, análisis de sensibilidad $dV/dP$ y $dV/dQ$, Análisis Modal (autovalores, factores de participación y controlabilidad) y simulaciones RMS en el dominio del tiempo.
* **Microsoft Excel:** Procesamiento de curvas PV, cálculo de decremento logarítmico y determinación estadística del factor BIAS.
