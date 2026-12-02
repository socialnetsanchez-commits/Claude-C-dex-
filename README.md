# Indicadores TradingView · Pine Script v6

| Archivo | Para qué |
|---|---|
| [`CH_Zone_Signals.pine`](CH_Zone_Signals.pine) | **Principal: CH Zone Signals by Sanchez.** Zonas BUY/SELL de temporalidades superiores, order blocks swing, sesiones y perfil de liquidez de cada día (en vivo). |
| [`CEP_Confirmation_Engine_Pro.pine`](CEP_Confirmation_Engine_Pro.pine) | Capa de 13 filtros para validar las señales de cualquier otro indicador. |
| [`CH_Footprint_Signals.pine`](CH_Footprint_Signals.pine) | **CH Footprint Signals by Sanchez.** Construye el footprint de cada vela con velas de segundos y marca con una burbuja los clímax de volumen agresivo que se agotan (señal AGOTAMIENTO, probada con datos reales de order flow), con el color de la orden (verde compra, rojo venta), entrada, stop, objetivos y una tabla que mide el acierto en tu gráfico. Pensado para Alertsify; también vale para TradingView con cualquier plan. |
| [`CH_Absorption.pine`](CH_Absorption.pine) | **CH Absorption by Sanchez.** Absorción en 3 pasos (nivel → esfuerzo sin resultado → recompensa) con burbujas de order flow con el número de contratos, banda del nivel, panel de los pasos, caja de entrada/stop/objetivo 1:3 y tabla de resultados. Para 1 min. |
| [`CH_CVD.pine`](CH_CVD.pine) | Panel inferior con el CVD (delta acumulado) para acompañar a CH Absorption. |
| [`CH_Order_Flow.pine`](CH_Order_Flow.pine) | **CH Order Flow by Sanchez.** Footprint dentro de cada vela (vendidos × comprados por fila, calor de volumen, POC, imbalances, stacks), delta y volumen por vela, CVD, panel de order flow y la señal probada AGOTAMIENTO con su tabla de resultados. |

> No es asesoramiento financiero. Ningún indicador garantiza resultados. Mide siempre fuera de muestra antes de arriesgar dinero.

## CH Zone Signals by Sanchez

Muestra cuatro cosas:

| Herramienta | Qué ves |
|---|---|
| **Zonas BUY / SELL** | Cajas **M15 SELL**, **M30 BUY**, **H1 SELL**... Solo se aceptan las que van a favor de la EMA 50 y de la estructura mayor de su temporalidad. Calculadas con velas cerradas, no repintan. |
| **Order blocks swing** | Solo los que van a favor de la EMA 200 y de la estructura mayor (4 veces el swing) y tienen volumen por encima de la media en su origen. El texto **OB ★★★** indica cuántos criterios de calidad cumple. Los **OB A+** (borde grueso) están además dentro de una zona BUY/SELL de temporalidad superior. Cada OB lleva una línea discontinua en su **50 %** como referencia de entrada. |
| **Sesiones** | Cajas de **Tokio**, **Londres** y **Nueva York** que crecen con el rango de cada sesión, con el nombre debajo. Cada una usa la hora de su ciudad, así que el horario de verano se ajusta solo. Se conservan los últimos 10 días (configurable). |
| **Perfil de liquidez diario** | Un perfil por día, anclado al inicio del día: barras claras (compradores) y oscuras (vendedores), **POC** rojo y **VAH/VAL** discontinuos. Los días anteriores quedan dibujados (4 por defecto, hasta 7) y el día en curso se recalcula **en vivo** en cada tick. Opción **Datos compradores × vendedores**: escribe `28.16K × 37.96K` en cada fila y el total del día debajo. |

Todo es personalizable: temporalidades de las zonas, filtros, invalidación, colores, transparencias, etiquetas, línea del 50 % y tabla de reacción.

**Diseño:**

- **Zonas:** relleno suave, borde de entrada marcado (por donde llega el precio), borde lejano punteado y una etiqueta tipo píldora a la derecha (`▼ H1 SELL`, `▲ M30 BUY`).
- **OB:** relleno suave del color de su dirección y etiqueta `OB ★★★` arriba a la derecha. Los **A+** llevan borde y texto dorados.
- **Tabla:** tipo tarjeta con el título *CH Zone Signals · by Sanchez*. El acierto aparece en verde (≥ 60 %), ámbar (45–60 %) o rojo (< 45 %).
- **Fondo del gráfico (oscuro o claro):** adapta los textos y la tabla para que se lean bien.

Estos cambios son solo visuales: la detección y los filtros son idénticos a la versión anterior.

### Cómo se calculan los datos de compradores y vendedores

Por defecto el perfil usa **velas de temporalidad inferior**, por ejemplo velas de 1 minuto dentro de cada vela de 15 minutos, igual que el perfil de volumen de TradingView:

- Cada vela inferior suma su volumen **en su propio rango de precio**.
- Cuenta como **compradora** si cierra por encima de su apertura y como **vendedora** si cierra por debajo. Si es un doji, se reparte mitad y mitad.
- Si un día antiguo no tiene datos inferiores disponibles, se usa la vela del gráfico como respaldo.

Comprobación con 209 días reales de EUR/USD (un gráfico de 4 h con velas inferiores de 1 h):

| | Resultado |
|---|---|
| Compras + ventas = volumen real del día | 209 de 209 días |
| Días en que el método aproximado (vela entera) daba **otro POC** | 64 % (2,9 filas de media, hasta 17) |
| Error medio del % comprador con el método aproximado | 14,6 puntos (hasta 45) |

Por eso el método aproximado solo queda como opción (*Velas del gráfico*). En CFD como XAUUSD el volumen es de ticks; en futuros como NQ es volumen real.

**Límite de dibujos:** TradingView permite 500 cajas por indicador y, si se superan, borra las más antiguas. Por eso las sesiones se limitan a los últimos días y los perfiles anteriores a 7.

### Cómo se eligieron los filtros (datos reales)

Se replicó la lógica del indicador en Python y se midió la **reacción**: tras el primer toque, el precio se aleja al menos 1,5 ATR antes de que una vela cierre al otro lado de la zona. Si las dos cosas pasan en la misma vela, cuenta como fallo.

- **Datos:** EUR/USD 1 h, S&P 500 diario y Google diario.
- **Separación:** el 60 % inicial (dentro de muestra) se usó para elegir y el 40 % final (fuera de muestra) para comprobar.

| | Dentro de muestra | Fuera de muestra |
|---|---|---|
| OB con los filtros anteriores (desplazamiento + FVG) | 50 % (243 toques) | 43 % (158) |
| **OB con EMA 200 + estructura mayor + volumen** | **66 %** (167) | **66 %** (82) |
| Zonas sin filtro | 64 % (133) | 77 % (93) |
| **Zonas con EMA 50 + estructura mayor de su TF** | **68,5 %** (73) | **84 %** (50) |

**Lo que no funcionó** y por eso se quitó o es opcional:

- El FVG y el desplazamiento rebajaban la reacción.
- El descuento/premium no aportaba.
- El barrido de liquidez era inestable.
- "Solo BOS" queda como opción: mejora fuera de muestra pero no dentro.

**Advertencia honesta:** no son datos de NQ en 5 minutos, y las muestras son de decenas o cientos de casos. Ningún porcentaje está garantizado en tu mercado. Por eso el indicador trae una **tabla que mide la reacción en tu propio gráfico**. Con menos de 30 toques aparece "poca muestra".

### Segunda ronda de pruebas (qué se añadió y qué se descartó)

| Idea | Dentro de muestra | Fuera de muestra | Decisión |
|---|---|---|---|
| OB dentro de una zona de TF superior | 84 % (19) frente a 63 % (139) | 100 % (2) frente a 64,5 % (76) | **Añadido** como OB A+, con fila propia en la tabla |
| OB tocado ≤ 50 velas frente a más antiguo | 61 % frente a 72,5 % | 66 % frente a 64 % | Descartado: el efecto no es estable |
| Toque en horario Londres/NY frente a fuera | 80 % frente a 54 % | 59 % frente a 91 % | Descartado: el efecto se invierte |
| Mostrar hasta 3 zonas por TF en vez de la última | 68 % frente a 69 % | 75 % frente a 82 % | Descartado: empeora |

Los OB A+ tienen muy pocos casos fuera de muestra (2). Por eso no se usan como filtro, solo se resaltan, y la tabla los mide aparte en tu gráfico.

### Errores corregidos en esta versión

- **El toque inmediato inflaba la estadística:** un OB recién creado podía contar como "tocado" sin que el precio hubiera salido antes de la zona. Ahora el toque solo cuenta tras salir por completo, y lo mismo vale para las zonas.
- **Las zonas no se medían:** ahora tienen su propia medición.
- **La estructura mayor no seguía al swing:** ahora es 4 veces la longitud del swing y se ajusta si cambias esa longitud.

### Tercera ronda: errores y pruebas de las zonas

**Error corregido:** una zona de temporalidad superior solo desaparecía cuando cerraba la vela de esa temporalidad. Mientras tanto, en tu gráfico el precio podía haber cerrado ya al otro lado y la zona seguía dibujada como válida. Ahora desaparece en cuanto tu gráfico la invalida (por cierre o por mecha, según el ajuste *Invalidación*).

**Ideas probadas para subir la reacción de las zonas (todas descartadas):**

| Idea | Resultado | Decisión |
|---|---|---|
| EMA 200 del gráfico a favor | Sin efecto: las zonas filtradas ya la cumplen | Descartada |
| Barrido de liquidez | 60 % frente a 69 % dentro; 83 % frente a 74 % fuera | Descartada: el efecto se invierte entre tramos |
| Solape con zona de otra temporalidad | Muy pocos casos (5 y 9) | Descartada |
| Vela de ruptura ≥ 1 ATR | +3 a 4 puntos con poca muestra | Descartada: probable ruido |
| Solo zonas grandes (> 1 ATR) | Sube el porcentaje, pero en múltiplos del riesgo no mejora | Descartada: sería engañoso (exige un stop mayor) |

Los filtros actuales (EMA 50 + estructura mayor de su temporalidad) siguen siendo los mejores encontrados con estos datos.

### Acierto por lado (BUY / SELL) y medida en R

La tabla muestra ahora las zonas **BUY** y **SELL** por separado, con dos medidas:

- **≥ 1,5 ATR:** el precio se aleja 1,5 ATR del gráfico tras el toque, antes de cerrar al otro lado.
- **≥ 1,5 R:** el precio se aleja 1,5 veces el riesgo, entendiendo como riesgo entrar en el borde de la zona con el stop en el borde lejano (altura de la zona, mínimo 1 ATR).

**En temporalidades bajas como M3, fíate de la columna R.** El ATR de 3 minutos es muy pequeño comparado con una zona de M15/H1, así que la medida en ATR sale inflada.

Con los datos de prueba (no son M3 ni NQ):

| Zonas | ≥ 1,5 ATR (dentro / fuera de muestra) | ≥ 1,5 R (dentro / fuera de muestra) |
|---|---|---|
| BUY | 74 % / 92 % (53 / 37) | 49 % / 54 % (47 / 28) |
| SELL | 57 % / 57 % (21 / 14) | 32 % / 8 % (19 / 12) |

Los tres mercados de prueba estuvieron sobre todo en tendencia alcista, lo que favorece a las zonas BUY. Hay pocos casos SELL. Para M3 y NQ, la cifra que cuenta es la que mida la tabla en tu gráfico.

### Comprobaciones hechas

- Pasa el analizador sintáctico de Pine Script.
- Revisados: indentación, declaraciones antes de uso, número de argumentos y tamaño de las tuplas.
- No hay lecturas del historial dentro de llamadas condicionales.
- No se ha podido compilar dentro de TradingView desde este entorno. Si el editor muestra un error, pégalo y se corrige.

### Alertas

Nuevo OB alcista/bajista · Nuevo OB A+ · Precio vuelve a un OB alcista/bajista · Precio vuelve a un OB A+ · Precio vuelve a una zona BUY/SELL.

---

## CH Footprint Signals by Sanchez

Construye el **footprint** de cada vela (compras y ventas agresivas por fila de precio, delta, POC e imbalances) y marca con una **burbuja el precio exacto** donde aparece la señal:

- **Verde = COMPRA (BUY).** **Rojo = VENTA (SELL).**
- **Tamaño de la burbuja = volumen relativo** del clímax. Es solo informativo: en las pruebas, más volumen no dio mejores resultados.
- **Al pasar el ratón** por la burbuja ves todo: tipo, precio, entrada, stop (en precio y en ATR), TP1/TP2, delta, volumen y por qué salió.
- **Tabla "Resultados en este gráfico"**: mide el acierto de cada señal en tu propio gráfico.

### Señal principal: AGOTAMIENTO

Es la única de las tres señales originales que pasó las pruebas con datos reales.

| | BUY | SELL |
|---|---|---|
| **Qué pasa** | Clímax **vendedor**: volumen ≥ 2× la media, delta ≤ −20 %, cierre en el 30 % inferior de la vela y nuevo mínimo de 10 velas | Clímax **comprador**: volumen ≥ 2×, delta ≥ +20 %, cierre en el 30 % superior y nuevo máximo de 10 velas |
| **Idea** | Los vendedores agresivos que entraron tarde quedan atrapados | Los compradores agresivos que entraron tarde quedan atrapados |
| **Entrada** | Cierre de la vela del clímax | Cierre de la vela del clímax |
| **Stop** | Bajo el mínimo + 0,05 ATR (mínimo 0,2 ATR de riesgo) | Sobre el máximo + 0,05 ATR |
| **Se descarta si** | El stop queda a más de 0,6 ATR | Igual |
| **Objetivos** | TP1 = 1R, **TP2 = 2R** (el que dejó ventaja con costes) | Igual |
| **Burbuja** | En la fila con más ventas agresivas de la parte baja | En la fila con más compras agresivas de la parte alta |

Se opera **en contra** del clímax. Es lo contrario de la antigua señal AGRESIÓN, que seguía al clímax y perdía en todas las pruebas.

**ABSORCIÓN** y **STACK IMB** siguen en el indicador, pero **desactivadas** y marcadas como experimentales. Actívalas solo para medirlas en tu gráfico con la tabla de resultados.

### Cómo se probó

- **Datos:** BTC/USDT y ETH/USDT de Binance, julio-octubre de 2026, **velas de 1 segundo con el volumen agresor real** (21 millones de velas). Con eso se construyó el footprint real y el footprint aproximado del indicador.
- **Medición:** cada señal se resolvió segundo a segundo. Si stop y objetivo se tocaban en el mismo segundo, contaba como pérdida. Plazo máximo: 48 velas.
- **Separación:** se eligió con el 60 % inicial (dentro de muestra) y se comprobó con el 40 % final (fuera de muestra) sin tocar nada.
- **Costes:** 0,03 ATR por operación, que en NQ equivale aproximadamente a la comisión más un tick de deslizamiento.

**No son datos de NQ, YM ni oro.** No hay datos de segundos de futuros accesibles desde este entorno. El order flow de cripto se parece, pero no es igual. Por eso la tabla del indicador mide en tu gráfico.

### Resultados

**Indicador anterior** (valores por defecto: STACK + ABSORCIÓN + AGRESIÓN):

| | Señales | Gana 1R | Media por operación |
|---|---:|---:|---:|
| BTC dentro / fuera de muestra | 3.216 / 2.200 | 47,6 % / 47,0 % | −0,10 R / −0,11 R |
| ETH dentro / fuera de muestra | 3.000 / 2.048 | 49,1 % / 48,6 % | −0,07 R / −0,08 R |

No tenía ventaja. STACK generaba alrededor del 90 % de las señales y acertaba como una moneda al aire. AGRESIÓN ganaba solo el 29-36 % a 1R dentro de muestra.

**Indicador nuevo** (AGOTAMIENTO con los valores por defecto):

| | Señales | Gana 1R | Gana 2R | Media a 2R con costes |
|---|---:|---:|---:|---:|
| BTC dentro de muestra | 407 | 57,0 % | 45,5 % | **+0,25 R** |
| BTC fuera de muestra | 248 | 53,2 % | 44,0 % | **+0,20 R** |
| ETH dentro de muestra | 406 | 57,9 % | 42,6 % | **+0,17 R** |
| ETH fuera de muestra | 266 | 57,5 % | 43,6 % | **+0,19 R** |

- Positivo **los 4 meses** en los dos símbolos (BTC: +0,12 / +0,35 / +0,29 / +0,16 R; ETH: +0,13 / +0,23 / +0,08 / +0,28 R).
- **Peor racha:** 11-12 pérdidas seguidas. **Peor caída:** 15 R (BTC) y 25 R (ETH). Arriesga poco por operación.
- El objetivo de 1R acierta más, pero con costes queda casi a cero. **La ventaja está en el TP2 (2R).**
- A 2R basta con acertar más del 33 % para ganar.

### Qué se probó y se descartó

| Idea | Resultado | Decisión |
|---|---|---|
| Método de compra/venta: dirección de la vela, posición del cierre, regla del tick o mezcla | Dirección de la vela es la que más se parece al delta real (correlación 0,71-0,73 en 15 s; posición del cierre 0,30-0,48) | Se mantiene la dirección de la vela |
| Velas intrabar de 5 s, 15 s, 30 s o 60 s | 5 s se parece más al footprint real (0,76-0,79), pero **las señales no mejoran**: AGOTAMIENTO da lo mismo con 1 min, 15 s, 5 s o el footprint real | Se mantiene 15 s (más ligero) |
| STACK a mercado, con racha ≥ 4, a favor de la EMA o en el retesteo de la zona | Pierde en todas (−0,04 a −0,28 R) | Desactivada |
| ABSORCIÓN: 7.680 combinaciones de filtros y entradas (confirmación, límite al 50 %, EMA, VWAP) | De las 50 mejores dentro de muestra, **0** positivas fuera de muestra en los dos símbolos | Desactivada: era sobreoptimización |
| AGRESIÓN a favor del clímax | Pierde en todas | Sustituida por AGOTAMIENTO (la operación contraria) |
| AGOTAMIENTO con volumen de 1,5× a 3× y delta del 15 % al 30 % | Positivo en todas las combinaciones | Se mantienen 2× y 20 %: no depende del ajuste fino |
| Exigir barrido del máximo/mínimo de 10 velas | Mejora ETH (+0,12 → +0,17 R dentro de muestra) y empeora algo BTC (+0,35 → +0,26 R) | Añadido: mejora el peor de los dos |
| Riesgo máximo de 0,6 ATR | Las señales con stop > 0,6 ATR perdían en los dos símbolos y en los dos tramos | Añadido |
| Filtro de tendencia EMA 50 para AGOTAMIENTO (a favor o en contra) | Sin mejora estable | No se usa |
| Más volumen o más delta = mejor señal | No: no hay relación estable | La "fuerza" 0-100 se ha quitado |

### Errores corregidos

- **La tabla de resultados habría engañado** si mirase solo la vela del gráfico. Con stops ajustados, una vela de 5 min toca a menudo stop y objetivo a la vez, y contarlo como pérdida daba un 36 % de acierto cuando el real era del 56 %. Ahora resuelve el orden con las velas de 15 s. En la comprobación da 55,1 % frente al 55,6 % real a 1R, y 44,9 % frente a 44,9 % a 2R.
- **La "fuerza" 0-100 no medía nada:** sus pesos eran inventados y no predecían el resultado. Se ha quitado.
- **AGRESIÓN iba en el sentido equivocado:** seguía al clímax y perdía. Ahora es AGOTAMIENTO, la operación contraria.
- **Stops demasiado lejanos:** ahora se descartan las señales con stop a más de 0,6 ATR.

### Cómo se construye el footprint

Alertsify acepta Pine Script, pero no tiene la función `request.footprint()` de TradingView (da el error *Unknown type 'footprint'*). Por eso el indicador construye el footprint con `request.security_lower_tf()`:

1. Pide las **velas pequeñas** de dentro de cada vela: 15 s en gráficos de 5 min (5 s en 1 min, 30 s en 15 min, 1 min en 1 h).
2. Cada vela pequeña cuenta como **compra agresiva** si cierra por encima de su apertura y como **venta agresiva** si cierra por debajo. Si es un doji, decide el cierre anterior; si tampoco, va mitad y mitad.
3. Su volumen se **reparte entre las filas de precio** que cubre.
4. Con las filas se calculan el delta, el POC y los imbalances en diagonal.
5. Si una vela no tiene datos de segundos, se usa 1 minuto. El panel lo indica.

Comparado con el footprint real (volumen agresor real de cada segundo), el delta de cada vela coincide en signo el 72-77 % de las veces con velas de 15 s.

### Qué ves en el gráfico

- **Burbuja** en el precio exacto de la señal y **etiqueta** encima o debajo: `▼ SELL · AGOTAMIENTO`, `@ precio · Vol 3.1×`.
- **Niveles de la última señal:** entrada, SL (naranja discontinuo), TP1 y TP2.
- **Panel:** estado del footprint (filas, ticks por fila y datos intrabar usados), delta y volumen de la vela, CVD del día, imbalances y última señal.
- **Resultados en este gráfico:** para cada tipo de señal, número de señales, % que llegan a 1R y a 2R antes del stop, y media en R a 2R. En gris cuando hay menos de 30 señales. No incluye comisiones.

### Configuración recomendada

| Input | Valor inicial | Para qué sirve |
|---|---:|---|
| AGOTAMIENTO | Activada | La señal probada |
| Vol ≥ × / \|Δ\| ≥ % / Cierre ≥ % | 2 / 20 / 70 | Funcionó igual con valores cercanos: no hace falta afinarlos |
| Barre el máx./mín. de | 10 velas | El clímax tiene que marcar un nuevo extremo |
| Margen / riesgo mín. / riesgo máx. | 0,05 / 0,2 / 0,6 ATR | Stop más allá del extremo. Se descartan los stops demasiado lejanos |
| TP1 / TP2 | 1R / 2R | Gestiona hacia el TP2: es donde estuvo la ventaja |
| Modo | Al cierre de vela | Así se probó. "Tiempo real" no está probado |
| ABSORCIÓN / STACK | Desactivadas | Solo para medirlas en tu gráfico |
| Datos intrabar | Automáticos (15 s en 5 min) | Si el panel dice "sin segundos", la tabla de resultados es algo más pesimista |
| Timeframe | 5 min | Es el que se probó |

### Alertas

1. Crea una alerta (en Alertsify o TradingView) y elige *CH Footprint Signals by Sanchez*.
2. En condición elige **"Cualquier llamada a la función alert()"**. Recibes el lado, el tipo, el precio de la burbuja, la entrada, el SL, el TP1 y el TP2.
3. Para un bot, pon *Formato del mensaje = JSON (webhook)*:
   ```json
   {"ticker":"CME_MINI:NQ1!","tf":"5","side":"sell","type":"agotamiento","price":27463.5,"entry":27461.25,"sl":27467.5,"tp1":27455,"tp2":27448.75,"delta":1834,"vol_rel":2.8,"risk_atr":0.31}
   ```
4. También hay alertas fijas: *Footprint · BUY*, *Footprint · SELL* y *cualquier señal*.

### Cómo validarlo en NQ sin engañarse

- Carga el indicador en NQ de 5 min con el máximo historial que permita Alertsify y mira la tabla **Resultados en este gráfico**.
- Necesitas **al menos 30 señales** (mejor 100) antes de sacar conclusiones.
- Si en NQ el % a 2R queda por debajo del 33 %, la señal no funciona en ese mercado: no la operes.
- Prueba antes en el **modo Replay** o en demo. Calcula el tamaño de la posición con el riesgo en puntos que da cada señal.

### Limitaciones

- **Probado en cripto, no en NQ.** Es la limitación principal: el resultado en NQ puede ser distinto.
- **Rachas:** en las pruebas hubo hasta 12 pérdidas seguidas. Con un riesgo fijo pequeño por operación, eso se aguanta; con uno grande, no.
- **Stops ajustados** (mediana de 0,2-0,3 ATR: unos 5-8 puntos si el ATR de 5 min de NQ ronda 20-30). El deslizamiento en noticias puede ser mayor que el supuesto.
- El footprint es **reconstruido** con velas de segundos. No es el libro de órdenes.
- En XAUUSD (CFD) el volumen es de ticks del bróker. Para oro, mejor GC/MGC.
- **No se ha podido compilar dentro de Alertsify ni de TradingView** desde este entorno. Si el editor muestra un error, pégalo y se corrige.

### Comprobaciones hechas

- Revisión estructural del código: indentación, paréntesis, comillas, variables declaradas antes de usarse y sin sintaxis de métodos. Solo usa funciones que ya usan los otros indicadores del repositorio.
- La lógica de las señales y de la tabla de resultados se replicó en Python y se midió con los datos reales descritos arriba.

---

## CH Order Flow by Sanchez

**Footprint dentro de cada vela**, como en ATAS o Sierra Chart, más el resumen de order flow y la señal probada AGOTAMIENTO.

| Qué ves | Cómo leerlo |
|---|---|
| **Números de cada fila** | `vendidos × comprados` agresivos en ese precio. También se puede mostrar el volumen o el delta de la fila |
| **Fondo de la fila** | Mapa de calor del volumen (azul poco, naranja mucho). Opcional: verde/rojo según el delta |
| **Borde amarillo** | POC de la vela (fila con más volumen) |
| **Texto verde / rojo** | Imbalance comprador / vendedor en diagonal (≥ 300 %, como en ATAS) |
| **Barra lateral verde / roja** | Stack: 3 o más imbalances seguidos |
| **Debajo de cada vela** | `Δ +320` (delta) y `V 4.1K` (volumen). Al pasar el ratón: delta %, volumen relativo y CVD |
| **Panel** | Volumen relativo, delta, CVD del día, POC, imbalances, stack, última señal y datos usados |
| **▲ COMPRA / ▼ VENTA · AGOTAMIENTO** | La señal que mejor salió en las pruebas (ver CH Footprint Signals), con entrada, SL, TP1 y TP2 y su tabla de resultados |

El footprint se dibuja en las **últimas 12 velas** (hasta 60). TradingView y Alertsify permiten 500 cajas por indicador, y cada fila es una caja. Acerca el zoom para leer los números.

### ¿Qué tan correctos son los números?

El footprint se reconstruye con **velas de 5 segundos**: cada una cuenta como compra si cierra arriba y como venta si cierra abajo, y su volumen se reparte entre las filas que cubre. Se comparó con el footprint **real** (volumen agresor de cada segundo de Binance, BTC y ETH, 3.000 velas por caso):

| Dato | Con velas de 5 s | Con velas de 15 s | Fiabilidad |
|---|---|---|---|
| Volumen total de cada fila | correlación 0,86-0,96 | 0,76-0,91 | **Alta** |
| POC de la vela | exacto 64-78 %, ±1 fila 78-89 % | ±1 fila 62-81 % | **Alta** |
| Signo del delta de la vela | acierta 75-80 % | 71-77 % | Media-alta |
| Reparto compra/venta de cada fila | correlación 0,32-0,59 | 0,36-0,47 | **Estimado** |

Por eso:

- El fondo por defecto es el **calor del volumen**, que es el dato fiable.
- Los números `vendidos × comprados` de cada fila hay que leerlos como **estimación**. El panel lo recuerda.
- Usa **5 s** (por defecto en gráficos de hasta 5 min). Si tu plataforma tiene velas de 1 s, elige `1S` en *Datos intrabar* para más precisión.

No es el bid/ask tick a tick de un software de order flow dedicado.

### Configuración

| Input | Por defecto | Para qué |
|---|---|---|
| Tamaño de fila | Automático (NQ 1 pt en 5 min, 0,5 pt en 1 min) | 8-25 filas por vela se leen bien. El panel dice cuántas hay |
| Datos intrabar | 5 s | Velas con las que se reconstruye el footprint |
| Últimas velas | 12 | Cuántas velas llevan footprint |
| Números en cada fila | Vendidos × Comprados | También volumen, delta o sin números |
| Color de fondo | Volumen (calor) | O delta verde/rojo |
| Imbalance | 300 % · fila con ≥ 25 % del volumen medio | Como en ATAS |
| Stack | 3 filas | Imbalances seguidos |
| AGOTAMIENTO | Activada, valores probados | Ver CH Footprint Signals |

### Alertas

- *Cualquier llamada a la función alert()*: la señal AGOTAMIENTO con entrada, SL, TP1 y TP2 (texto o JSON).
- Alertas fijas: *COMPRA / VENTA (agotamiento)*, *Stack comprador* y *Stack vendedor*. Los stacks **no son señales de entrada**: en las pruebas, operarlos perdía.

### Limitaciones

- **Reparto compra/venta por fila estimado**, como se explica arriba.
- Solo las últimas velas llevan footprint, por el límite de 500 cajas.
- Usa `last_bar_index` para saber cuáles son las últimas velas. Si Alertsify no lo reconoce, mándame el error y lo cambio.
- **No se ha podido compilar dentro de Alertsify** desde este entorno.

---

## CH Absorption by Sanchez

Indicador de **absorción en 3 pasos** con burbujas de order flow, al estilo del vídeo de referencia:

| Paso | Qué pide | Qué ves |
|---|---|---|
| **① Nivel** | El nivel tiene que existir **antes**: soporte/resistencia (mínimo/máximo de 10 velas a cada lado), máximo/mínimo del día anterior o un nivel manual. **Sin nivel, no hay señal.** | Banda violeta con su nombre (`SOPORTE`, `MÍN. DÍA ANT.`…) |
| **② Esfuerzo sin resultado** | El precio llega al nivel y los agresores empujan (CVD en contra), pero **el precio no atraviesa el nivel** | Burbujas violeta en el nivel, etiqueta amarilla `ESFUERZO 920 vendidos · RESULTADO 0 ticks · CVD ↓` y la banda se ilumina (`NIVEL CLAVE · ABSORCIÓN`) |
| **③ Recompensa** | En las 5 velas siguientes, una vela a favor (cierre arriba y delta positivo) con la burbuja compradora dentro del cuerpo | Etiqueta `▲ COMPRA · R:R 1:3`, caja cian del objetivo, caja violeta del stop y líneas de entrada |

- **Stop:** justo por debajo de lo más bajo de la absorción (+0,05 ATR).
- **Objetivo:** 3R (R:R 1:3).
- **Si el precio vuelve a atravesar la absorción, la idea era incorrecta.** El indicador marca `✗ STOP`, o `+3R ✓` si llega al objetivo.
- **SELL:** lo mismo al revés en resistencias.

Una **burbuja grande en el mínimo no es absorción todavía**: el indicador nunca entra solo por una burbuja.

### Qué se ve en el gráfico

- **Burbujas, solo las relevantes:** la mayor fila de agresión **dentro de un nivel clave** mientras el precio está en él (ventas en soporte, compras en resistencia), con el **número de contratos dentro**, más la burbuja de la vela de entrada. Solo aparecen si superan 1,5× la media de las últimas 50 velas, y el tamaño crece con el volumen. Con *Burbujas = Todas las grandes* se ven las de todas las velas, como antes.
- **Niveles:** banda con su nombre (`RESISTENCIA ×2`, `MÁX. SESIÓN ANT.`, `MÍN. OVERNIGHT`…). El `×2` / `×3` indica cuántas veces se ha formado un máximo o mínimo en ese mismo precio (doble techo, triple suelo).
- **Velas** violeta (bajistas) y cian (alcistas). Se puede desactivar.
- **Panel de los 3 pasos:** en qué paso está el nivel más avanzado, el esfuerzo, el resultado en ticks y el CVD del episodio.
- **Resultados en este gráfico:** cuántas señales llegan a 1R y a 3R antes del stop, y la media en R.
- **CH CVD** (archivo aparte, [`CH_CVD.pine`](CH_CVD.pine)): el panel inferior con el CVD, como en el vídeo.

### Valores por defecto

| Paso | Valor | Para qué |
|---|---|---|
| ① Nivel | Mín./máx. de 10 velas a cada lado, día anterior, **sesión regular anterior y overnight (NQ)**, hasta 3 manuales; ancho ±0,25 ATR; niveles casi iguales **fusionados** | El nivel existe antes de que llegue el precio |
| ② Velas en el nivel | De 2 a 6 | Un episodio, no una vela suelta |
| ② Esfuerzo mínimo | 0,2× el volumen medio de una vela | Que haya agresión real dentro del nivel |
| ② Resultado máximo | **0**: el precio no cotiza al otro lado del nivel | Es la condición que marca la diferencia en las pruebas |
| ② CVD | En contra (los agresores empujan) | Agresores atrapados |
| ② Burbuja relevante | Al menos una fila de agresión **dentro del nivel** ≥ 1,5× la media | Que haya una burbuja importante justo en el soporte/resistencia |
| ③ Recompensa | En las 5 velas siguientes: vela a favor con delta a favor y la burbuja dentro del cuerpo | "Aceptado" |
| Stop | Lo más bajo (alto) de la absorción ± 0,05 ATR | "El stop va debajo de la absorción" |
| Objetivo | 3R | R:R 1:3 |
| Sesión | Entradas solo de 09:30 a 16:00 NY | Precaución para NQ (no probada) |
| Timeframe | **1 min** | Es donde se probó y donde mostró algo de ventaja |

### Cómo se probó

- **Datos:** BTC/USDT y ETH/USDT de Binance, julio-octubre de 2026, **velas de 1 segundo con el volumen agresor real** (los mismos 21 millones de velas que CH Footprint Signals). El footprint se reconstruye con velas de 5 s, igual que hace el indicador en 1 min.
- **Medición:** cada operación se resolvió segundo a segundo. Stop y objetivo en el mismo segundo cuenta como pérdida. Plazo: 120 velas.
- **Separación:** se eligió con el 60 % inicial y se comprobó con el 40 % final.
- **Costes:** 0,08 ATR por operación. En 1 min el ATR es pequeño, así que la comisión y un tick de deslizamiento pesan más que en 5 min.

### Resultados (1 min)

**El método tal como lo cuenta el vídeo** (resultado de hasta 0,4 ATR, esfuerzo ≥ 0,4×, cierre por encima de la absorción y burbuja en el cuerpo) **perdía fuera de muestra**:

| | Señales fuera de muestra | Llegan a 3R | Media a 3R |
|---|---:|---:|---:|
| BTC | 34 | 21 % | −0,23 R |
| ETH | 56 | 16 % | −0,41 R |

**Lo que sí mostró algo de ventaja** es la versión estricta: el precio **no cotiza al otro lado del nivel** mientras el CVD va en contra. Es la idea del vídeo ("venden mucho y el precio no baja") llevada al extremo. Con los valores por defecto:

| | Señales | Llegan a 1R | Llegan a 3R | Media a 3R (con costes) |
|---|---:|---:|---:|---:|
| BTC dentro de muestra | 103 | 64 % | 41 % | +0,52 R |
| BTC fuera de muestra | 75 | 59 % | 28 % | **+0,02 R** |
| ETH dentro de muestra | 80 | 55 % | 39 % | +0,45 R |
| ETH fuera de muestra | 85 | 61 % | 34 % | **+0,28 R** |

- Positivo **los 4 meses** juntando los dos símbolos: +0,24 / +0,82 / +0,20 / +0,16 R.
- Peor caída: 27 R (343 señales en 4 meses, sumando los dos símbolos).
- A 3R basta con acertar más del 25 % para ganar.

**Hay que leerlo con prudencia:**

- **Fuera de muestra, BTC queda prácticamente a cero.** La ventaja depende del mercado y del periodo.
- La condición "resultado 0" se descubrió mirando los datos, también la parte fuera de muestra. Después se comprobó con 216 variantes (ancho del nivel, fuerza del nivel, velas mínimas, filtros de la recompensa): 102 fueron positivas en los cuatro tramos. De media dieron +0,35 / +0,22 R en BTC (dentro / fuera) y +0,20 / **+0,01** R en ETH. **Es una ventaja pequeña y frágil.**
- Entrar en el nivel **sin exigir absorción** (solo con una vela a favor tras tocarlo) ya daba +0,05 a +0,17 R. La absorción estricta añade algo encima, pero buena parte del resultado viene del nivel, del stop ajustado y del objetivo 3R.

### Qué se probó y se descartó

| Idea del vídeo | Resultado con datos reales | Decisión |
|---|---|---|
| "Una burbuja grande en el mínimo no es absorción" | Cierto: comprar al instante pierde a 1R (−0,20 a −0,28 R) | El indicador nunca entra solo por una burbuja |
| Mucho esfuerzo = mejor señal | No: a más esfuerzo, igual o peor | Esfuerzo mínimo bajo (0,2×) |
| Resultado pequeño (hasta 0,2-0,4 ATR atravesando el nivel) | Pierde la ventaja | Resultado 0 |
| Cierre por encima de la absorción | Quita señales buenas (ETH empeora) | Desactivado (opcional) |
| Burbuja compradora dentro del cuerpo | Mejora dentro de muestra; fuera, mixto | Activado, como en el vídeo |
| Gráfico de 5 min | Media de todas las variantes en torno a cero | Úsalo en 1 min |

### Versión 2: niveles y burbujas

**¿Marca bien las resistencias y los soportes?** Se midió en el primer toque de cada nivel si el precio se aleja al menos 1 ATR antes de que una vela cierre al otro lado. En 1 min eso pasa a menudo por puro azar, así que se comparó con **niveles colocados al azar**. Son miles de toques, así que la diferencia es fiable:

| Tipo de nivel | Reacción BTC (dentro / fuera) | Reacción ETH (dentro / fuera) |
|---|---|---|
| Al azar (referencia) | 72 % / 70 % | 75 % / 73 % |
| Mín./máx. de 5 velas | 73 % / 73 % | 77 % / 74 % |
| **Mín./máx. de 10 velas (el del indicador)** | 76 % / 74 % | 81 % / 77 % |
| Mín./máx. de 20 velas | 78 % / 77 % | 84 % / 80 % |
| Mín./máx. de 15 min | 81 % / 77 % | 85 % / 81 % |

- Los soportes y resistencias del indicador **reaccionan más que el azar** (+4 a +5 puntos), y los más fuertes aún más.
- Pero en las **entradas por absorción**, pasar a niveles más fuertes no mejoró de forma medible: salen menos señales y el resultado queda dentro del ruido. Por eso se mantienen los de 10 velas.
- **Comprobación visual** en velas reales de 1 min: las resistencias quedan en los máximos de giro, los soportes en los mínimos y desaparecen cuando una vela cierra al otro lado. **Fallo encontrado:** un doble techo creaba **dos resistencias superpuestas** que duplicaban señales. Ahora se fusionan en una sola marcada como `×2`.

**Mejoras medidas** (1 min, costes 0,08 ATR, media por operación a 3R):

| | BTC dentro | BTC fuera | ETH dentro | ETH fuera |
|---|---:|---:|---:|---:|
| Versión 1 | +0,38 R (81) | −0,05 R (64) | +0,21 R (67) | +0,29 R (78) |
| + fusión de niveles | +0,51 R (77) | −0,01 R (62) | +0,34 R (64) | +0,35 R (69) |
| **+ burbuja relevante ≥ 1,5× en el nivel (versión 2)** | **+0,40 R (32)** | **+0,06 R (21)** | **+0,55 R (24)** | **+0,63 R (23)** |

*Entre paréntesis, el número de señales.*

- Con la versión 2 llegan a **1R el 53-70 %** de las señales y a **3R el 29-43 %**.
- Es positiva **los 4 meses**: +0,09 / +0,98 / +0,38 / +0,23 R (antes +0,15 / +0,57 / +0,21 / +0,05).
- **Muestra pequeña:** unas 100 señales en 4 meses sumando los dos mercados. La mejora es consistente, pero con tan pocas operaciones puede ser en parte ruido.

**Probado y descartado:**

| Idea | Resultado | Decisión |
|---|---|---|
| Burbuja ≥ 2× (más exigente) | Peor dentro de muestra | 1,5× |
| Resistencia rota pasa a ser soporte (cambio de polaridad) | Peor en BTC (−0,22 R fuera) | No se usa |
| Sin límite de 8 niveles (caducan en 1 día) | Igual | Se mantiene el límite |
| Añadir POC y área de valor del día anterior | Igual o peor | No se usa |

**Para NQ (no probado con datos de NQ):** se añaden el **máximo y mínimo de la sesión regular anterior** (09:30-16:00 NY) y el **máximo y mínimo overnight**, que son los niveles clásicos de NQ, y un **filtro de sesión** (entradas solo de 09:30 a 16:00 NY), porque fuera de esa franja el volumen de NQ es muy bajo. Las pruebas son de cripto, que no tiene sesiones. Para medirlo en NQ hacen falta velas de NQ: exporta NQ1! a CSV desde Alertsify o TradingView (lo ideal, velas de segundos; si no, de 1 min) y se repite todo el estudio con tus datos.

### Alertas

1. Crea una alerta y elige *CH Absorption by Sanchez* → **"Cualquier llamada a la función alert()"**.
2. Recibes dos avisos:
   - **Paso ②** (`⏳ Absorción en SOPORTE…`): prepárate, todavía no hay entrada.
   - **Paso ③** (`🟢 COMPRA · absorción confirmada`): con la entrada, el stop y el objetivo.
3. Hay formato JSON para webhook.

### Cómo usarlo sin engañarse

- Ponlo en **NQ de 1 min** y añade **CH CVD** debajo.
- Mira la tabla **Resultados en este gráfico**: necesitas al menos 30 señales. Si menos del 25 % llega a 3R, en NQ no funciona y no deberías operarlo.
- Pruébalo antes en **Replay** o en demo.

### Limitaciones

- **Probado en cripto, no en NQ.** En BTC, fuera de muestra, quedó a cero.
- **Pocas señales:** con la versión 2, unas 12 por mercado y mes en las pruebas (24 h de cripto). En NQ, con el filtro de sesión, serán menos. No es un indicador de muchas entradas.
- Las burbujas y el esfuerzo salen del **footprint reconstruido** con velas de 5 s. Es una aproximación: no es el bid/ask tick a tick del vídeo.
- Los niveles son automáticos (soportes, resistencias, día anterior y sesiones de NQ). Si tú marcas mejores niveles, ponlos en *Niveles manuales*.
- **No se ha podido compilar dentro de Alertsify** desde este entorno. Si da un error, mándame una captura.

---

## Confirmation Engine Pro (CEP)

Capa de confirmación para TradingView. Toma una señal de compra o venta y solo la deja pasar si el contexto, la fuerza, la calidad de la vela y el riesgo están a favor. Puede funcionar sola o **encima de cualquier otro indicador** (modo *Externa*).

### Objetivo

La mayoría de los indicadores de señales fallan por las mismas razones: dan señales contra la tendencia, en mercados laterales, en velas débiles, después de que el precio ya se ha movido o con un stop que no compensa. CEP filtra cada una de esas causas y además **mide** el resultado de cada señal en R (múltiplos del riesgo).

### Lógica

| Paso | Qué hace |
|---|---|
| 1. Señal base | Giro de Supertrend, cruce de EMAs o la señal de **tu** indicador (modo *Externa*). |
| 2. Memoria | Los filtros tienen hasta *N* barras (3 por defecto) para confirmar la señal base. Cada señal base se usa una sola vez. |
| 3. Puntuación | 13 filtros: precio vs EMA 200, pendiente de la EMA, tendencia en TF superior, ADX, DI+/DI−, RSI sin extremos, MACD, Choppiness, volumen, régimen de ATR, vela con cuerpo, anti-persecución y vela no gigante. Hacen falta 10 de 13 por defecto. |
| 4. Tendencia obligatoria | Aunque la puntuación sea alta, nunca opera contra la EMA, su pendiente o el TF superior. |
| 5. Gatillo | La entrada exige un **cierre** por encima del máximo (compra) o por debajo del mínimo (venta) de la vela de setup en ≤ 3 barras. Se cancela si cierra al otro lado de esa vela. |
| 6. Riesgo | Stop por ATR o swing. Si el stop queda a menos de 0,75 ATR se ensancha hasta ese mínimo; si supera 3 ATR, la señal se descarta. TP1, TP2 y TP3 en 1R, 2R y 3R con parciales del 33/33/34 %. Breakeven tras TP1 y stop a TP1 tras TP2. |
| 7. Control | Señal solo al cierre de vela, espera tras cerrar una operación, máximo diario, filtro de sesión y cierre al final de sesión. |

**Entrada larga:** señal base alcista vigente, tendencia obligatoria a favor, puntuación ≥ mínimo, cierre por encima del máximo de la vela de setup y riesgo entre el mínimo y el máximo en ATR.
**Entrada corta:** lo mismo en espejo.
**Invalidación del setup:** cierre por debajo del mínimo de la vela de setup (o por encima del máximo en cortos), fin de la ventana o pérdida de la tendencia.
**Salida:** stop, TP3, señal base contraria (opcional) o fin de sesión (opcional).

Las etiquetas muestran el grado: **A+** (todos los filtros), **A** (≥ 85 %), **B** (≥ 70 %) y **C**. Pasa el ratón sobre la etiqueta para ver entrada, stop y objetivos.

### Usarlo con tu indicador actual

1. Añade tu indicador y CEP al mismo gráfico.
2. En CEP, ve a **Señal base → Generador de señal → Externa (otro indicador)**.
3. Elige el formato según lo que dibuje tu indicador:
   - **Dos series:** una salida vale > 0 en compra y otra en venta. Es lo típico de `plotshape`; si no aparece en la lista, añade a tu indicador `plot(buy ? 1 : 0, "Buy", display = display.data_window)` y lo mismo para venta.
   - **Una serie:** una salida que vale +1 en compra y −1 en venta.
   - **Línea:** una línea (por ejemplo, una media o un trailing stop). Compra cuando el precio la cruza hacia arriba y vende cuando la cruza hacia abajo.
4. En **Externa · compra** (y **venta**), selecciona la salida correspondiente de tu indicador.

### Configuración recomendada inicial

| Input | NQ / YM (5 m) | Oro GC / XAUUSD (15 m) | Para qué sirve |
|---|---:|---:|---|
| Generador de señal | Supertrend 3 / 10 | Supertrend 3 / 10 | Señal base |
| TF superior | 60 | 240 | Tendencia de fondo |
| Confirmaciones mínimas | 10 | 10 | Exigencia del filtro |
| ADX ≥ | 20 | 18 | Evitar mercado sin fuerza |
| Operar solo en sesión | 0930-1600 NY | 0300-1200 NY | Londres + Nueva York en oro |
| Cerrar al terminar la sesión | Sí | Opcional | Evitar mantener posiciones de noche |
| Stop | ATR × 1,5 | ATR × 1,5–2 | El oro tiene mechas más largas |
| Máx. operaciones por día | 2–3 | 2–3 | Evitar sobreoperar |
| Coste ida+vuelta (ticks) | 2 | GC: 2 · XAUUSD: 25–35 | Comisión, slippage y spread |
| Estadísticas desde | Fecha de corte | Fecha de corte | Separar datos de ajuste y de prueba |

El **tamaño sugerido** del panel usa `syminfo.pointvalue` (NQ 20 $/punto, YM 5 $, GC 100 $). Si sale menos de 1 contrato, usa micros (MNQ, MYM, MGC = 1/10) o no operes.

### Alertas

1. Haz clic en **Crear alerta** y elige *Confirmation Engine Pro* en Condición.
2. Opción A, con niveles en el mensaje (recomendada): **Cualquier llamada a la función alert()**. Envía entrada, SL, TP1, TP2, TP3 y grado. Sirve también para webhook.
3. Opción B: elige una condición concreta (*Compra confirmada*, *Venta confirmada*, *TP1/TP2/TP3*, *Stop loss*, *Stop protegido*, *Salida anticipada* o *Setup pendiente*).
4. Para las entradas, usa la frecuencia **Una vez por cierre de barra**. Para TP y SL, **Una vez por barra** si quieres el aviso en cuanto se toca el nivel.

### Validación sin engañarse

1. Fija **Estadísticas desde** en una fecha de corte. Ajusta parámetros solo con datos anteriores y juzga solo con los posteriores (fuera de muestra).
2. Exige al menos 200 operaciones en total y más de 30 fuera de muestra. El panel avisa con "muestra pequeña" si hay menos de 30.
3. Mira el profit factor (> 1,3), la expectativa (> 0,15R), el drawdown máximo en R y la racha perdedora máxima, no solo el porcentaje de acierto.
4. Comprueba la sensibilidad: cambia ±20 % el ADX, el ATR del stop y las confirmaciones mínimas. Si el resultado se hunde, el ajuste no es robusto.
5. Compáralo con la señal base sin filtros (pon *Confirmaciones mínimas* = 0 y desactiva *Tendencia obligatoria* y *Gatillo*). Los filtros deben mejorar la expectativa, no solo reducir el número de operaciones.
6. Las estadísticas usan un supuesto conservador: si el stop y un objetivo caen en la misma vela, cuenta el stop. Ya descuentan los costes configurados.

### Riesgos y limitaciones

- **Menos señales:** con 10 de 13 filtros y gatillo habrá días sin operaciones. Es intencionado.
- **Filtros correlacionados:** DI, MACD y RSI suelen coincidir. Una puntuación alta no equivale a 13 pruebas independientes.
- **Noticias (CPI, FOMC, NFP):** el filtro de ATR evita parte del ruido, pero no conoce el calendario. No operes en los minutos alrededor de noticias de alto impacto.
- **Mercado lateral:** Choppiness y ADX lo reducen, pero no lo eliminan. Una tendencia que se agota sigue pareciendo tendencia unas barras.
- **Modelo de ejecución:** entra al cierre de la vela de señal. En vivo habrá slippage. Ajusta los ticks de coste a tu bróker.
- **Es un indicador, no una estrategia:** las estadísticas son una aproximación. Para un backtest completo con comisiones y órdenes reales hace falta convertirlo en `strategy()`.
- **Repintado:** las decisiones se toman al cierre y el TF superior usa solo velas cerradas. Con *Señales solo al cierre de vela* desactivado, la señal puede aparecer y desaparecer dentro de la vela en curso.
