---
title: "WP2 — Duración física, sintética y descalces bancarios"
subtitle: "Mandato autónomo para el agente investigador | GIV Conductual Chile"
lang: es
geometry: margin=2.2cm
fontsize: 11pt
---

## 1. Pregunta y alcance
Contrastar si la duración física constituye la exposición primaria y si los swaps actúan como cobertura, sustitución o transferencia indirecta de duración. Aprender cómo los agentes reaccionan a descalces observados, no cómo deberían reaccionar. Explorar descalces físicos bancarios como instrumentos de demanda sintética y su transmisión hacia curvas físicas. No imponer equilibrio, hedge óptimo ni signo de respuesta. Leer README_WP0.md; coordinar liquidez con WP1 y curvas con WP3.

## 2. Insumos y auditoría
Stocks DCV por sector; posiciones NR por beneficiario/custodio; posiciones AFP, bancos y FFMM por agente con rezagos; transacciones RFL/IIF, swaps CLP/UF, seguros inflación, CCS, FX/NDF si disponibles; tablas de desarrollo, precios, curvas, features bonos, balances y pasivos bancarios, repricing, colateral/márgenes, flujos/patrimonio, emisiones y licitaciones. Solicitar identificación de mesa y datos de contraparte si existen. Registrar fechas de negociación, liquidación, posición y disponibilidad; no atribuir operaciones de custodio a beneficiarios sin evidencia. No inventar cashflows ni columnas. Mantener datos en entorno autorizado.

## 3. Marco cuantitativo y convenciones
Valorar por patas con curvas de descuento y proyección contractualmente pertinentes. KRD firmado en CLP por pb:

$$KRD_k(V)=\frac{V(y-\delta e_k)-V(y+\delta e_k)}{2\delta_{pb}}$$

$\delta$ en unidades de tasa, $\delta_{pb}=10000\delta$. KRD positivo pierde valor al subir la tasa. Para activos y pasivos expresados como valores positivos:

$$\begin{aligned}M^{fis}_{itk}&=KRD(A_{it})_k-KRD(L_{it})_k\\ M^{net}_{itk}&=M^{fis}_{itk}+KRD(\text{derivados}_{it})_k\end{aligned}$$

Derivados valorados con signo contractual (recibe fijo típicamente duración positiva en IRS vanilla). Distinguir bonos soberanos, corporativos, préstamos, depósitos y otros pasivos; separar riesgo de descuento, proyección, spread, inflación y FX. No confundir nominal con DV01 ni duración Macaulay con KRD. Para pasivos sin vencimiento modelar escenarios de repricing y persistencia; no presentar duración conductual imputada como dato observado. Comparar KRD por nodo con DV01 paralelo bajo bumps consistentes; documentar interpolación y convenciones.

## 4. Reconstrucción de posiciones y flujos de riesgo
Descomponer cambios de KRD en operaciones, cashflows/vencimientos, roll-down, mercado, FX/UF y residuo. Usar contrafactual de curvas congeladas para separar cambios de cantidades de revaloración; declarar orden de descomposición y sensibilidad a interacciones. Reconstruir swaps por patas, novaciones, unwind y vencimientos; no inferir unwind solo por desaparición sin verificar cobertura y rezagos. Conciliar stocks y transacciones en nominal y riesgo, con residuos por instrumento/agente. Conservar bruto, neto y distribución de descalces; no sumar monedas sin conversión. No duplicar exposición de custodio y beneficiario ni de libros bancarios.

## 5. Limpieza
Raw inmutable, clean y flags. Detectar outliers por instrumento, nodo, sector, régimen y tamaño; revisar errores de unidad, signo, vencimiento, precios stale y duplicados. Conservar shocks reales y transacciones grandes. No winsorizar por defecto. Tolerancias flexibles por fuente y perímetro; reportar residuo absoluto/relativo, cobertura, incertidumbre y casos no reconciliados. No transformar residuo contable en flujo inesperado. Usar únicamente estados disponibles al momento de la decisión para predicción/identificación.

## 6. Hipótesis y funciones conductuales
H1: el descalce físico predice demanda swap posterior, condicional a exposición sintética previa. H2: la respuesta varía con liquidez, colateral, tamaño y régimen. H3: bonos y swaps son sustitutos parciales, no necesariamente simétricos. H4: descalces generan presión sobre nodos propios y cruzados. H5: una parte del flujo swap corresponde a intermediación o posicionamiento, no cobertura. Todas contrastables, ninguna impuesta.

Baseline panel por banco y nodo:

$$\begin{aligned}\Delta D^{swap}_{itk}={}&\alpha_{ik}+B_k M^{fis}_{i,t-1}+C_k D^{swap}_{i,t-1}\\ &+G_k L_{i,t-1}+H_k(M^{fis}\times L)_{i,t-1}\\ &+\text{controles}+\varepsilon_{itk}\end{aligned}$$

Incluir descalces cruzados, vencimientos, pendiente/basis, volatilidad, calendario, flujos y efectos comunes según pregunta. Estimar simultáneamente decisiones físicas y sintéticas; separar probabilidad de operar, dirección y monto (hurdle). Comparar modelos lineales, splines/umbrales y regímenes solo si mejoran validación temporal. No interpretar coeficientes predictivos como causales. Medir cobertura efectiva mediante cambio de riesgo residual y ratios solo con denominador material; reportar sobrecobertura y heterogeneidad, no truncar ratios a [0,1].

## 7. Banca y arquetipos
Sistémicos/no sistémicos × balance/inversiones como cuatro unidades funcionales, con balance consolidado compartido. Si no hay mesa observada, inferir mezcla latente usando persistencia, contraparte, plazo, inventario y descalces, validar con etiquetas disponibles; no etiquetar automáticamente como ALM toda operación que reduzca riesgo. Mantener NR arbitrador/pasivo, AFP líder/seguidor, FFMM MM/duración/balanceado, CSV y corredoras para análisis de contrapartidas; BCCh y residual contable. Estimar a nivel micro antes de comprimir. Preservar cuantiles, dispersión, concentración y descalces de ambos signos.

## 8. Instrumentación GIV y transporte (coordinar WP3/WP6)
Construir descalce proyectado desde cartera heredada, cashflows y repricing predeterminados con curvas congeladas. Separar componente esperado de innovación idiosincrática; no llamar exógeno a todo vencimiento ni a todo residual. Candidatos: shocks contractuales no anticipados o exposición diferencial a shocks plausiblemente exógenos, documentando origen. Residualizar factores comunes con información pertinente y preservar pesos rezagados. GIV candidato $Z_{tk}=\sum_i(s_{i,t-1,k}-1/N)u_{itk}$. Pesos normalizados por escala de exposición o participación, sensibilidad a alternativas y bancos dominantes.

Primera etapa conjunta: $[\text{flujo físico},\text{flujo swap}]=\Pi Z+\text{controles}+\nu$. Segunda etapa: $$\Delta y_{tk}=K_B\widehat Q_t^B+K_S\widehat Q_t^S+\text{controles}+\epsilon_{tk}$$ donde $\widehat Q_t^B$ y $\widehat Q_t^S$ son los flujos físico y swap instrumentados, respectivamente. Para dinámica usar LP-IV por horizonte; para reducir dimensión, bases de factores o kernels regularizados, sin imponer simetría ni decaimiento. Un solo instrumento no identifica dos flujos endógenos sin restricciones adicionales. Descalces pueden afectar precios vía fondeo, bonos o crédito directamente; documentar DAG, exclusión y estimando. Si no hay rango/exclusión defendibles, reportar forma reducida o asociaciones, no efecto causal swap→bono. Diagnosticar fuerza, rango, inferencia robusta a IV débiles, pretrends, placebos, leave-one-out, dependencia temporal y sensibilidad a factores comunes. No usar flujo neto agregado de universo cerrado como presión de demanda: definir flujo firmado por sector/iniciador cuando observable, evitando doble conteo.

## 9. Resultados obligatorios
En notebooks/02_duration_hedging.ipynb: auditoría y cobertura; validación de valoración; heatmaps KRD físico/sintético/neto por banco, moneda y nodo; puente de variaciones de riesgo; distribución de descalces y cobertura; relación descalce–operación swap con incertidumbre; heterogeneidad por liquidez y arquetipo; sustitución física/sintética; episodios históricos; primeras etapas y diagnóstico IV cuando proceda; comparación predictiva fuera de muestra; limitaciones. Mostrar resultados descriptivos aun si la identificación causal falla. No Excel ni reportes intermedios.

## 10. Código y contratos
Consumir positions, trades, cashflows, curves, balance, states de WP0 y liquidity_state de WP1. Entregar exposure_panel (date, available_at, agent_id, book, currency, curve_id, node, KRD físico activo/pasivo, sintético, neto, unidad, flags), risk_flow_bridge, hedge_actions, duration_innovations y parámetros con incertidumbre. Funciones en src/exposures.py, src/hedging.py, src/duration_shocks.py; interfaces compute_krd, decompose_risk_change, estimate_hedging, predict_actions(state, history, rng), candidate_shocks. Config centralizada; reutilizar WP0, no duplicar motores. Preservar granularidad para GIV; simulación usa arquetipos y momentos internos.

## 11. Subagentes, pruebas y handoff
A: valoración y sensibilidades; B: reconstrucción stock-flujo y descalces; C: comportamiento y heterogeneidad; D: instrumentos y transmisión con WP6; E: validación independiente. Coordinador consolida notebook ejecutable. Pruebas sintéticas: bono fijo/amortizable, swap par, patas opuestas, signo y escalamiento, KRD vs DV01, cobertura exacta sintética, cambio de tasa sin trade, vencimiento, FX/UF, ausencia de look-ahead y agregación sin duplicados. Validar temporalmente con ventanas expansivas y benchmarks de persistencia/lineal; reportar error y calibración. Entregar a WP3/4/5/6/7 exposiciones, funciones conductuales, candidatos IV y límites de identificación. No fabricar resultados ni bloquear módulos independientes por falta de una fuente.

## 12. Lecturas de partida
Gabaix y Koijen, Granular Instrumental Variables; Koijen y Yogo, A Demand System Approach to Asset Pricing; Greenwood y Vayanos, Bond Supply and Excess Bond Returns; Vayanos y Vila, A Preferred-Habitat Model of the Term Structure of Interest Rates; Jordà (2005), Local Projections. Verificar referencias, resumir supuestos y distinguir qué se reutiliza (identificación, segmentación, impacto) de lo que se rechaza (equilibrio impuesto). No afirmar resultados para Chile sin estimación.