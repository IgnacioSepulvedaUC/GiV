---
title: "WP1 — Liquidez, fondeo y Banco Central"
subtitle: "Mandato autónomo para el agente investigador | GIV Conductual Chile"
lang: es
geometry: margin=2.2cm
fontsize: 11pt
---

## 1. Pregunta y alcance
Reconstruir y explicar empíricamente cómo las operaciones monetarias del BCCh, los factores autónomos y los descalces individuales de liquidez modifican las decisiones de fondeo, intermediación y exposición de los agentes. Estimar la transmisión desde overnight hacia DAP/IIF, repos, swaps y bonos. No imponer equilibrio, optimización bancaria, cobertura perfecta ni una regla de política normativa. Separar resultados descriptivos, predictivos y causales. Leer README_WP0.md y respetar sus contratos.

## 2. Datos y auditoría inicial
Solicitar/inventariar reservas por banco, encaje y períodos de cumplimiento, operaciones BCCh (anuncios, adjudicaciones, liquidaciones, vencimientos, tasas, garantías), facilidades, PDBC, repos, interbancario, DAP/IIF, balances, cashflows contractuales, colateral libre/comprometido, márgenes, flujos fiscales y otros factores autónomos, TPM y curvas, transacciones RFL/derivados, patrimonio y flujos FFMM. No presuponer disponibilidad. Registrar frecuencia, perímetro, unidad, moneda, identificadores, fechas de información y liquidación; separar operaciones nuevas de renovaciones. Verificar instrumentos y régimen operacional vigentes en cada fecha. Mantener datos institucionales en entorno autorizado.

## 3. Reconstrucción contable
Definir reservas R_it y cambios por liquidación efectiva:

$$\Delta R_{it}=BC_{it}+AUT_{it}+IB_{it}+OTHER_{it}+e_{it}$$

BC es flujo neto firmado de operaciones BCCh, AUT factores autónomos, IB transferencias interbancarias netas, OTHER otros movimientos identificados y e residuo. En perímetro cerrado, $\sum_i IB_{it}=0$. No confundir reservas con depósitos del público, ni adjudicación con caja efectiva. Separar principal, interés y vencimientos. No sumar dos veces repos y colateral.

Construir escalera de caja incremental y acumulada ON, 1W, 1M, 3M, 6M, 1Y, distinguiendo flujos contractuales, esperados y realizados. Definir brecha $L_{it}(h)$ como recursos líquidos disponibles más entradas previstas menos salidas previstas hasta $h$. Reportar reservas, activos líquidos realizables con haircut, capacidad de fondeo no utilizada y márgenes por separado. Probar escenarios de depósitos sin vencimiento contractual y documentar supuestos. No confundir brecha de caja con repricing ni con métricas regulatorias oficiales.

## 4. Limpieza y cuadres
Aplicar reglas WP0: raw inmutable, clean y flags; detectar extremos con MAD/cuantiles por banco, instrumento y régimen, revisar unidades, calendario, eventos y duplicados de patas. No winsorizar episodios de estrés ni grandes operaciones auténticas. Cuadrar reservas agregadas e individuales con residuos explícitos, en CLP y relativos a stock/volumen. No imputar operaciones para cerrar identidades; tolerancias por fuente, frecuencia y perímetro. Mostrar sensibilidad a datos faltantes y rezagos; distinguir cero de desconocido.

## 5. Secuencia empírica
1. Describir distribución de reservas, concentración, brechas, vencimientos y costo marginal de fondeo por banco y régimen. Separar cantidad agregada de distribución.
2. Estimar reacción operacional BCCh: distribución de monto, tipo y momento de operación condicional a información disponible antes de decidir (reservas previstas, vencimientos, desviación ON–TPM, calendario, régimen). Separar decisión TPM de gestión de liquidez; comparar modelos lineales, hurdle y no lineales simples. No interpretar residuo como shock exógeno automáticamente.
3. Estimar conducta bancaria: probabilidad de operar, dirección, instrumento, monto y plazo condicionales a brechas, colateral, costo de fondeo, exposición de duración, historia y estado agregado. Separar sistémicos/no sistémicos y balance/inversiones sin duplicar balances; si no hay mesa, usar etiqueta desconocida o mezcla probabilística validada.
4. Estimar FFMM MM: suscripciones/rescates, vencimientos, reinversión, sustitución DAP/IIF/repos y selección de contraparte. Incluir otros arquetipos cuando tengan participación material.
5. Estimar transmisión dinámica: spreads ON–TPM, DAP/IIF y repos por plazo, posteriormente curvas swap y físicas. Usar regresiones panel y proyecciones locales como baseline, controlar anuncios monetarios, calendario, shocks macro y factores comunes predeterminados. Distinguir cantidades y precios; usar timestamp y evitar simultaneidad no identificada.
6. Evaluar interacción liquidez–duración con WP2: cambios de cobertura, ventas físicas, márgenes y capacidad de intermediación. No imponer signo ni monotonicidad por plazo.

## 6. Identificación para WP6
Construir candidatos: vencimientos contractuales predeterminados, factores autónomos inesperados respecto a pronósticos disponibles, innovaciones operacionales BCCh y shocks idiosincráticos de fondeo. Residualizar factores comunes sin usar información futura; preservar pesos rezagados y microdatos. GIV candidato $Z_t=\sum_i(s_{i,t-1}-1/N)u_{it}$, con pesos normalizados y universo documentado. No usar residuos de cuadre como shocks. Vencimientos anticipados pueden estar precubiertos; operaciones BCCh reaccionan endógenamente; factores fiscales pueden afectar directamente precios. Evaluar relevancia, exclusión, anticipación, placebos, sensibilidad leave-one-out y concentración. Para IV multivariado verificar rango y fuerza; reportar inferencia robusta a instrumentos débiles y dependencia temporal. Si no hay identificación defendible, entregar asociaciones, no causalidad.

## 7. Resultados obligatorios
En notebooks/01_liquidity_monetary.ipynb: inventario y calidad; puente de reservas; escalera de caja; heatmaps banco × plazo; distribución de brechas y concentración; series de inyección/drenaje y ON–TPM; curvas de fondeo por sector; funciones de respuesta observadas con intervalos; respuestas dinámicas por horizonte y régimen; episodios históricos seleccionados por criterios previos; comparación fuera de muestra con persistencia y modelos lineales; tabla de candidatos IV y limitaciones. No Excel ni reportes intermedios.

## 8. Contratos y código
Consumir states, liquidity, balance, trades, curves de WP0. Entregar tablas canónicas con fecha económica, fecha disponible, agent_id, moneda, bucket, medida, unidad, fuente, flags: liquidity_state; bc_operations; funding_actions; liquidity_innovations. Entregar funciones en src/liquidity.py, src/monetary.py, src/funding.py con interfaz documentada: estimate_behavior(panel, config), predict_actions(state, history, rng), update_reserves(state, settled_flows), candidate_shocks(panel). Mantener parámetros y semillas en config; simulación no necesita optimizador de equilibrio. Usar procesamiento columnar y modelos jerárquicos simples antes de ML complejo.

## 9. Subagentes y aceptación
A: auditoría y contabilidad reservas; B: BCCh y régimen operacional; C: conducta bancos/FFMM; D: transmisión e instrumentos; E: validación independiente. Coordinador consolida un notebook reproducible. Pruebas sintéticas: transferencia interna conserva reservas, inyección/drenaje cambia reservas con signo correcto, vencimiento revierte principal según contrato, no doble conteo colateral, ausencia de look-ahead. Validación temporal por bloques, sin split aleatorio; evaluar MAE, calibración de probabilidades, cuantiles y episodios de estrés. No fabricar resultados si faltan bases. Handoff a WP2/3/4/5/6/7: estados, funciones conductuales, innovaciones candidatas, incertidumbre y cobertura.

## 10. Lecturas de partida
Revisar documentación operacional y estadísticas BCCh según período; Gabaix y Koijen, Granular Instrumental Variables; Jordà (2005), Estimation and Inference of Impulse Responses by Local Projections. Verificar referencias y pertinencia antes de citarlas; elaborar brief dentro del notebook. No presentar revisión bibliográfica como evidencia empírica chilena.