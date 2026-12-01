# Indicadores TradingView · Pine Script v6

| Archivo | Para qué |
|---|---|
| [`CH_Zone_Signals.pine`](CH_Zone_Signals.pine) | **Principal: CH Zone Signals by Sanchez.** Zonas BUY/SELL de temporalidades superiores, order blocks swing, sesiones y perfil de liquidez de cada día (en vivo). |
| [`CEP_Confirmation_Engine_Pro.pine`](CEP_Confirmation_Engine_Pro.pine) | Capa de 13 filtros para validar las señales de cualquier otro indicador. |
| [`CH_Footprint_Signals.pine`](CH_Footprint_Signals.pine) | **CH Footprint Signals by Sanchez.** Construye el footprint de cada vela con velas de segundos y marca con una burbuja el precio exacto de la absorción, los imbalances apilados o la agresión, con el color de la orden (verde compra, rojo venta), entrada, stop y objetivos. Pensado para Alertsify; también vale para TradingView con cualquier plan. |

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

Construye el **footprint** de cada vela (compras y ventas agresivas por fila de precio, delta, POC e imbalances) y, cuando el order flow muestra un movimiento relevante, dibuja una **burbuja en el precio exacto** donde ocurre:

- **Verde = COMPRA (BUY).** **Rojo = VENTA (SELL).**
- **Tamaño de la burbuja = fuerza** de la señal (0-100).
- **Al pasar el ratón** por la burbuja ves todo: tipo, precio, entrada, stop, TP1/TP2, delta, volumen y por qué salió.

### Cómo se construye el footprint

Alertsify acepta Pine Script pero no tiene la función `request.footprint()` de TradingView (da el error *Unknown type 'footprint'*). Por eso el indicador construye el footprint él mismo con `request.security_lower_tf()`, la misma función que usa el perfil de liquidez de CH Zone Signals y que en TradingView no exige plan de pago:

1. Pide las **velas pequeñas** de dentro de cada vela: 15 s en gráficos de 5 min (5 s en 1 min, 30 s en 15 min, 1 min en 1 h).
2. Cada vela pequeña cuenta como **compra agresiva** si cierra por encima de su apertura y como **venta agresiva** si cierra por debajo. Si es un doji, decide el cierre anterior y, si tampoco, mitad y mitad.
3. Su volumen se **reparte entre las filas de precio** que cubre, en proporción.
4. Con las filas se calculan el delta, el POC y los **imbalances en diagonal** (compras de una fila frente a ventas de la de debajo, con un 300 % por defecto). Las filas con menos del 25 % del volumen medio no cuentan como imbalance.
5. Si una vela no tiene datos de segundos (por ejemplo, muy antigua), se usa 1 minuto. El panel indica qué datos se están usando.

Es una aproximación: no es el bid/ask tick a tick de un software de order flow dedicado. Cuanto más pequeñas son las velas intrabar, más se parece.

### Las tres señales

| Señal | Qué pasa en el footprint | BUY | SELL | Dónde va la burbuja |
|---|---|---|---|---|
| **ABSORCIÓN** (giro) | Agresores en un extremo de la vela absorbidos por órdenes pasivas | Ventas agresivas abajo (Δ de la región baja ≤ −10 % del volumen), cierre ≥ 60 % del rango, volumen ≥ 1,5× la media y barre el mínimo de las 10 velas previas | Lo contrario arriba | En la fila con más ventas agresivas (BUY) o más compras agresivas (SELL) del extremo |
| **STACK IMB** (iniciativa) | 3 o más filas seguidas con imbalance del mismo lado (300 %) | Racha compradora, delta > 0, cierre en la mitad alta, volumen ≥ la media | Racha vendedora, delta < 0, cierre en la mitad baja | En el centro de la racha. La zona queda dibujada como soporte/resistencia |
| **AGRESIÓN** (participante grande) | Volumen muy alto con delta dominante | Volumen ≥ 2× la media, delta ≥ +20 %, cierre en el 30 % superior | Volumen ≥ 2×, delta ≤ −20 %, cierre en el 30 % inferior | En el POC de la vela |

Si en una vela coinciden varias del mismo lado, se suman (por ejemplo `ABSORCIÓN + STACK IMB`) y la fuerza sube. Si coinciden de lados contrarios, no hay dirección clara y no se marca nada.

**Fuerza (0-100)** = volumen relativo (30) + intensidad del order flow (30) + posición del cierre (15) + contexto (15: barrido del extremo en absorción, a favor de la EMA en las otras dos) + confluencia de señales (10). Por defecto solo se muestran las de fuerza ≥ 40.

### Entrada, stop y objetivos

| | Regla |
|---|---|
| **Entrada** | Cierre de la vela de la señal. En STACK también se indica la zona para una orden límite |
| **Stop (ABSORCIÓN)** | Más allá del extremo de la vela (mínimo en BUY, máximo en SELL) + 0,10 ATR |
| **Stop (STACK)** | Más allá del borde lejano de la zona de imbalances + 0,10 ATR |
| **Stop (AGRESIÓN)** | Mitad de la vela + 0,10 ATR: si el precio pierde la mitad de la vela, la iniciativa ha fallado |
| **Riesgo mínimo** | 0,30 ATR, para que el stop no quede pegado a la entrada |
| **Objetivos** | TP1 = 1 R y TP2 = 2 R. Se dibujan solo para la última señal |
| **Invalidación de una zona STACK** | Una vela cierra al otro lado de la zona, o pasan 100 velas |

### Qué ves en el gráfico

- **Burbuja** en el precio exacto de la señal.
- **Etiqueta** encima o debajo de la vela: `▲ BUY · ABSORCIÓN`, `@ precio · Fuerza 78 ★`. La ★ marca fuerza ≥ 75.
- **Zonas STACK:** cajas que se extienden hasta que el precio las rompe. Rotas quedan punteadas y apagadas.
- **Niveles de la última señal:** entrada, SL (naranja discontinuo), TP1 y TP2.
- **Panel:** estado del footprint (filas por vela, ticks por fila y datos intrabar usados), delta y volumen de la vela actual, CVD del día, imbalances y última señal con sus niveles.

### Configuración recomendada

| Input | Valor inicial | Para qué sirve |
|---|---:|---|
| Tamaño de fila | Automático | NQ 1 pt, ES 0,25, YM 2 pt, oro 0,5 $ por fila en 2-5 min. Ajusta los ticks si el panel pide subir o bajar (lo ideal son 10-40 filas por vela) |
| Datos intrabar | Automáticos | 15 s en 5 min. Si el panel dice "sin segundos", la vela usa 1 min y el footprint es más grueso |
| Imbalance mínimo | 300 % | Como en un footprint clásico. Súbelo a 400 % para menos imbalances y más fuertes |
| Modo | Al cierre de vela | No repinta. "Tiempo real" avisa antes, pero la señal puede desaparecer si deja de cumplirse antes del cierre |
| Fuerza mínima | 40 | Súbela a 60-65 si salen demasiadas señales |
| Velas entre señales | 3 | Evita repetir la misma señal en velas seguidas |
| Filtro EMA | Desactivado | Actívalo (EMA 50) para operar STACK y AGRESIÓN solo a favor de la tendencia |
| Solo en sesión | Desactivado | NQ/YM: 09:30-16:00 Nueva York. Oro: 03:00-12:00 Nueva York (Londres + apertura de NY) |
| Timeframe | 1-5 min | El footprint gana valor en intradía. En 15 min o más, las señales son menos y más lentas |

### Alertas

1. Crea una alerta (en Alertsify o TradingView) y elige *CH Footprint Signals by Sanchez*.
2. En condición elige **"Cualquier llamada a la función alert()"**. Así recibes el mensaje completo: lado, tipo, precio de la burbuja, entrada, SL, TP1, TP2, delta y volumen.
3. Para un bot o un webhook, pon *Formato del mensaje = JSON (webhook)* en el indicador y pega la URL en la pestaña **Notificaciones → Webhook URL**. Ejemplo de mensaje:
   ```json
   {"ticker":"CME_MINI:NQ1!","tf":"5","side":"buy","type":"absorcion + stack","score":78,"price":21350.25,"entry":21356,"sl":21340.75,"tp1":21371.25,"tp2":21386.5,"delta":-1234,"vol_rel":2.1}
   ```
4. También hay alertas fijas: *Footprint · BUY*, *Footprint · SELL*, *cualquier señal* y *Retesteo zona STACK BUY/SELL* (el precio sale de la zona y vuelve a tocarla).

### Cómo validarlo sin engañarse

- Usa **Repetición de barras** en NQ/YM/GC de 1-5 min y anota cada señal: ¿tocó TP1 (1 R) antes que el SL?
- Separa los datos: elige los ajustes con los primeros 2/3 de los días y compruébalos en el último 1/3 sin tocarlos.
- Mide por separado cada tipo (ABSORCIÓN, STACK, AGRESIÓN) y cada lado. Con menos de 30 señales por tipo no hay conclusión.
- Cambia un poco los umbrales (por ejemplo 300 → 350 %, 1,5× → 1,7×). Si el resultado se hunde, no es robusto.
- Incluye comisiones y deslizamiento. En 1 min pueden comerse buena parte del objetivo de 1 R.

### Limitaciones

- **No se ha medido con datos reales.** No ha sido posible descargar velas de segundos de NQ, YM u oro desde este entorno para probar los umbrales fuera de muestra, como sí se hizo con CH Zone Signals. Los valores por defecto son puntos de partida de order flow clásico, no optimizados.
- El footprint es **reconstruido**: clasifica cada vela de segundos entera como compra o venta. No es el libro de órdenes ni el bid/ask tick a tick. Con datos de 1 minuto es bastante más grueso y salen menos imbalances.
- Cuantas más velas pequeñas pide, más pesado es el cálculo. Si la plataforma va lenta o da error de límite, elige *Datos intrabar = Elegidos* con 30 s o 1 min.
- En XAUUSD (CFD) el volumen es de ticks del bróker, no volumen real. Para oro, mejor GC/MGC.
- Antes de noticias fuertes (CPI, NFP, FOMC) el volumen y el delta se disparan y las señales de AGRESIÓN pueden ser solo ruido de la noticia.
- En modo "Tiempo real" la burbuja puede aparecer y desaparecer dentro de la vela. La alerta, en cambio, ya se habrá enviado.

### Comprobaciones hechas

- Revisión estructural del código: indentación, paréntesis, comillas y que todas las variables se declaren antes de usarse.
- Solo usa funciones que ya funcionan en los otros indicadores de este repositorio (`request.security_lower_tf`, arrays con `array.*`, `alert`, tablas), sin sintaxis de métodos, para que el motor de Alertsify las acepte.
- La lógica se replicó en Python y se probó con velas construidas a mano:
  - Detección: 5 velas de footprint (absorción compradora y vendedora, stack comprador, agresión vendedora y vela normal). Las cinco dan el resultado esperado.
  - Construcción desde velas de 15 s: la absorción cae en la fila donde se concentraron las ventas, el stack marca la zona correcta, una vela normal no da señal y la rejilla respeta el límite de 150 filas.
- **No se ha podido compilar dentro de Alertsify ni de TradingView** desde este entorno. Si el editor muestra un error, pégalo y se corrige.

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
