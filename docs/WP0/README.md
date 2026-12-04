# WP0 — Granular Financial State Reconstruction
## Mandato para el agente investigador | GIV Conductual Chile

### 1. Objetivo
Construir un panel histórico reproducible del estado financiero chileno que permita estimar decisiones observadas, identificar shocks granulares y posteriormente simular 14 arquetipos. No resolver equilibrio, optimizar preferencias ni asumir cobertura perfecta. La duración física es la exposición primaria como hipótesis contrastable; swaps transfieren o adquieren duración y pueden generar necesidades de caja. El BCCh es un agente que crea/drena reservas, no un simple control macro.

### 2. Insumos esperados (inventariar antes de programar)
- Stocks DCV por sector; posiciones NR por agente y custodio local; transacciones NR potencialmente identificadas solo por custodio.
- Stocks AFP, bancos y FFMM por agente, con rezagos; tablas de desarrollo, precios, curvas y características de bonos.
- Transacciones RFL e IIF, swaps CLP/UF, seguros de inflación, CCS y, si existen, FX/NDF.
- Balances bancarios, patrimonio y flujos de fondos; solicitar reservas, repos, operaciones monetarias BCCh, pasivos contractuales y garantías si no están disponibles.

No inventar columnas, fechas, unidades ni identificadores. Entregar inventario con cobertura temporal, frecuencia, granularidad, fecha de disponibilidad, moneda, unidad, claves, duplicados, faltantes y limitaciones. Diferenciar fecha económica, registro, liquidación y publicación. No usar información futura en estados predictivos.

### 3. Contratos de datos
Definir tablas canónicas, con claves explícitas y metadatos de procedencia:

| Tabla | Clave mínima | Contenido |
|---|---|---|
| agents | agent_id, valid_from | sector, custodio, clasificación, vigencia |
| instruments | instrument_id, valid_from | moneda, emisor, vencimiento, cupón, indexación, convención |
| positions | date, agent_id, instrument_id, book | nominal firmado, valor, moneda, fuente |
| trades | trade_id, leg_id | fecha/hora, liquidación, contraparte, nominal, precio, dirección |
| cashflows | instrument_id, payment_date, leg_id | principal, interés, indexación, moneda |
| curves | date, curve_id, tenor | tasa, convención, calidad |
| balance | date, agent_id, account_id | monto, moneda, repricing, disponibilidad |
| liquidity | date, agent_id, maturity_bucket | reservas, entradas, salidas, colateral, fondeo |
| states | date, agent_id, market, currency, node | stock, flujo, KRD, brechas, flags |

Conservar fuentes crudas inmutables; normalizar identificadores con vigencia; registrar conversiones y versiones. Usar CLP como unidad de reporte configurable, mantener moneda original y distinguir UF de CLP indexado. No sumar nominales de monedas distintas. Documentar FX/UF de conversión. No duplicar tenencias de custodios y beneficiarios.

### 4. Secuencia de ejecución
1. Auditoría y perfilado: conteos, duplicados exactos y económicos, cobertura, discontinuidades, cambios de esquema, distribuciones por instrumento/sector/fecha. Distinguir cero, faltante y no aplicable.
2. Maestro de instrumentos: validar vencimientos, cupones, amortizaciones, calendarios, indexación y patas de derivados. Resolver mapeos con evidencia; dejar ambiguos en cuarentena.
3. Reconstrucción stock-flujo: separar compras/ventas, emisiones, amortizaciones, vencimientos, transferencias, novaciones y reclasificaciones. Calcular residuo nominal y monetario por agente e instrumento. Distinguir fecha de negociación y liquidación. No convertir residuo automáticamente en flujo inesperado.
4. Valoración: construir curvas de descuento/proyección según contrato; comparar precios observados y teóricos sin reemplazar los primeros. Calcular DV01/KRD por bumps simétricos, convexidad opcional, exposición FX y UF. Documentar signo: KRD positivo para posición que pierde valor cuando sube la tasa. Swaps por patas, netear solo tras valoración. Evitar doble conteo de derivados y subyacentes.
5. Balance bancario: separar activos y pasivos, exposición física, sintética y residual; reconstruir repricing y cashflows. Si no existe identificación de mesa, mantener balance consolidado y etiqueta funcional desconocida. No inferir ALM solo porque una operación reduce riesgo.
6. Liquidez: construir escalera contractual ON, 1W, 1M, 3M, 6M, 1Y; reservas, flujos, fondeo, colateral libre y márgenes por separado. No tratar capacidad de fondeo como caja realizada. Identificar operaciones BCCh y factores autónomos; distinguir redistribución interbancaria de creación agregada.
7. Estados y flujos: generar panel granular y vistas sectoriales, con fecha de información disponible, indicadores de calidad y residuos. Separar variación de riesgo por transacciones, roll-down, mercado y cambios de modelo.
8. Compresión preliminar: conservar microdatos para GIV; generar vistas por arquetipo, momentos internos y categoría residual. No entrenar clasificaciones definitivas en WP0.

### 5. Limpieza y tolerancias
Usar mediana/MAD o cuantiles robustos por grupos comparables como detectores, no como reglas automáticas de eliminación. Revisar extremos con eventos, cambios de unidad, vencimientos y fuentes alternativas. Mantener raw, clean y flags; documentar toda exclusión. No winsorizar shocks auténticos ni transacciones grandes por defecto. Reportar residuos absolutos y relativos a una escala robusta (stock inicial, final y volumen). Tolerancias por fuente, instrumento y frecuencia, calibradas y aprobadas; distinguir redondeo, rezagos, cobertura incompleta y discrepancias inexplicadas. No exigir cuadre perfecto cuando las fuentes tienen perímetros distintos. No imputar operaciones para cerrar balances. Si se estima un ajuste, mantenerlo separado y con incertidumbre.

### 6. Taxonomía provisional
NR arbitrador/pasivo; AFP líder/seguidor; FFMM MM/duración/balanceado; CSV renta fija larga corporativa; corredoras intermediación; banca sistémica y no sistémica, cada una con balance/inversiones; BCCh. Total 14 unidades conductuales. Residual contable fuera de los 14. Los libros bancarios comparten balance consolidado. Etiquetas probabilísticas o desconocidas cuando corresponda; no duplicar stocks al agregar. Mantener distribución de descalces positivos/negativos, concentración, cuantiles y covarianzas relevantes.

### 7. Resultados obligatorios en Jupyter
- Cobertura y calidad por fuente y fecha; mapa de faltantes; tabla de residuos y casos extremos con trazabilidad.
- Stocks nominales y valorizados por sector/moneda; reconciliación stock-flujo; contribuciones de transacciones, vencimientos y valoración.
- Heatmaps KRD físico, sintético y neto por sector, banco, moneda y nodo; distribución de descalces y cobertura, no solo promedio.
- Escaleras de liquidez y repricing; reservas y operaciones BCCh si disponibles; concentración de fondeo y colateral.
- Matriz de cobertura de contrapartes y custodios; exposición no atribuible.
- Comparación micro versus agregado y pérdida de información; conclusiones, limitaciones y preguntas para WP1–WP6.

### 8. Repositorio y ejecución
```
notebooks/00_data_reconstruction.ipynb
src/io.py
src/cleaning.py
src/instruments.py
src/reconciliation.py
src/exposures.py
src/liquidity.py
src/states.py
config/data_contracts.yaml
config/conventions.yaml
tests/
```
Resultados, tablas y gráficos dentro del notebook; no Excel ni reportes intermedios. Funciones puras y testeables en Python; configuración centralizada; procesamiento por bloques y formatos columnares si el volumen lo exige. No subir datos institucionales a servicios externos. Usar datos sintéticos para pruebas unitarias. Notebook ejecutable de principio a fin, con versiones, semillas y parámetros registrados.

### 9. División interna del agente
Subagente A: inventario, identificadores y limpieza. B: instrumentos, cashflows y valoración. C: reconciliación y posiciones. D: balance bancario y liquidez. E: validación independiente y agregación. Coordinador define contratos y signos antes de paralelizar; revisa incompatibilidades y consolida un único notebook. Si falta una base, avanzar con módulos independientes y registrar bloqueo, no fabricar resultados.

### 10. Criterios de aceptación
- Claves únicas donde corresponde; integridad referencial y trazabilidad de cada transformación.
- Pruebas de bono fijo, amortizable, swap par y posiciones opuestas; suma KRD aproximadamente igual al DV01 paralelo bajo bumps consistentes; tolerancia documentada.
- Identidades stock-flujo y balance evaluadas con residuos explícitos; no confundir errores de medición con shocks.
- Pruebas de liquidación, moneda, signos, ausencia de look-ahead y conservación de reservas en transferencias internas.
- Agregación conserva cantidades aditivas y reporta pérdida de heterogeneidad; posiciones no atribuidas quedan en residual.
- Entrega reproducible con resultados reales solo donde existan datos; cada hipótesis marcada como descriptiva, predictiva o causal pendiente.

### 11. Handoff
WP1 recibe reservas, fondeo y escalera de liquidez; WP2 KRD y descalces; WP3 curvas y flujos por nodo; WP4 estados y acciones con fechas de información; WP5 contrapartes y cobertura; WP6 panel micro, pesos rezagados y candidatos a innovaciones contractuales. WP0 no certifica exogeneidad ni estima efectos causales. Leer theoretical_framework_WP0.tex como especificación matemática complementaria.