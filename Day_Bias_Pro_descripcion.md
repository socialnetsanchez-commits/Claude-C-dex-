# TITLE

Day Bias Pro

# DESCRIPTION (ENGLISH)

Day Bias Pro gives you one clear reading at the start of each trading day: bullish, bearish or neutral. The bias is calculated once, on the first bar of the new daily candle, and stays fixed until the next day. It also shows the price level that would prove that bias wrong.

I built it for day traders in forex, futures, metals and indices who want a rule-based context before looking for entries on lower timeframes.

HOW IT WORKS

The bias is a score from -4 to +4 made of three parts:

1. H4 structure. It compares the last two confirmed swing highs and the last two confirmed swing lows. Higher highs and higher lows add 2 points. Lower highs and lower lows subtract 2 points. Anything else is a range and scores 0. If the last H4 close has already broken the swing that holds the structure, it also counts as a range.
2. Daily context. Plus 1 if the 50 EMA is above the 200 EMA on the daily chart, minus 1 if it is below.
3. Previous day close. Plus 1 if the previous day closed in the upper third of its range, minus 1 if it closed in the lower third, 0 if it closed in the middle.

A total of +3 or more is BULLISH. A total of -3 or less is BEARISH. Everything else is NEUTRAL.

WHY THESE PARTS WORK TOGETHER

H4 structure carries the most weight because it is the closest to the intraday move. The daily EMAs keep the bias on the side of the larger trend, so the script never gives a bias against them. The previous close shows who was in control at the end of the last session. When the three disagree, the result is neutral, which is also useful information.

INVALIDATION

With a bullish bias, the invalidation level is the last confirmed H4 swing low. With a bearish bias, it is the last confirmed H4 swing high. If an H1 candle closes beyond that level, the panel shows BIAS INVALIDATED in yellow for the rest of the day.

WHAT YOU SEE ON THE CHART

- A compact panel with bias, score, H4 structure, previous day high, previous day low and status. The numbers next to the score are the points for structure, EMAs and previous close.
- Dashed lines at the previous day high (PDH) and previous day low (PDL).
- A dotted line at the invalidation level.
- A very soft background over the current day range only.

NO REPAINTING

The script uses only H1, H4 and daily candles that were already closed when the chart bar opened, with lookahead off. Swings need several H4 candles to be confirmed, so they appear with a delay. That delay is the cost of not repainting.

HOW TO USE IT

1. Open a chart of H1 or lower with standard candles.
2. Read the bias at the start of the day and look for your own setups in that direction.
3. Treat a neutral or invalidated bias as a reason to be more selective or to stay out.

SETTINGS

Length of both EMAs, H4 swing sensitivity, colors, and options to show or hide the PDH and PDL lines, the invalidation level, the background and the panel.

ALERTS

- Bias change: the new day starts with a different bias from the previous day.
- Bias invalidated: an H1 candle has closed beyond the invalidation level.

Choose Once Per Bar as the frequency.

LIMITATIONS

- It is a context filter, not an entry signal. It does not include stop loss or take profit.
- The start of the day is the one used by the daily candle of each symbol, so it can differ between brokers and markets.
- Sharp reversals and news can invalidate the bias quickly.
- Symbols with little daily history may not have enough data for the 200 EMA. In that case that part scores 0.

This script is for educational purposes and is not financial advice. Past behavior does not guarantee future results.

# DESCRIPCIÓN (ESPAÑOL)

Day Bias Pro te da una lectura clara al empezar cada día: alcista, bajista o neutral. El bias se calcula una sola vez, en la primera vela del nuevo día, y se mantiene fijo hasta el siguiente. También muestra el nivel de precio que demostraría que ese bias era erróneo.

Lo he creado para daytraders de forex, futuros, metales e índices que quieren un contexto basado en reglas antes de buscar entradas en temporalidades menores.

CÓMO FUNCIONA

El bias es una puntuación de -4 a +4 formada por tres partes:

1. Estructura en H4. Compara los dos últimos swing highs y los dos últimos swing lows confirmados. Máximos y mínimos crecientes suman 2 puntos. Máximos y mínimos decrecientes restan 2 puntos. Lo demás es rango y vale 0. Si el último cierre de H4 ya ha roto el swing que sostiene la estructura, también cuenta como rango.
2. Contexto diario. Suma 1 si la EMA 50 está por encima de la EMA 200 en el gráfico diario y resta 1 si está por debajo.
3. Cierre del día anterior. Suma 1 si cerró en el tercio superior de su rango, resta 1 si cerró en el tercio inferior y vale 0 si cerró en el centro.

Un total de +3 o más es ALCISTA. Un total de -3 o menos es BAJISTA. El resto es NEUTRAL.

POR QUÉ ESTAS PARTES FUNCIONAN JUNTAS

La estructura de H4 pesa más porque es la más cercana al movimiento intradía. Las EMAs diarias mantienen el bias del lado de la tendencia mayor, así que el indicador nunca da un bias en su contra. El cierre anterior muestra quién tenía el control al final de la última sesión. Cuando las tres partes no coinciden, el resultado es neutral, y eso también es información útil.

INVALIDACIÓN

Con bias alcista, el nivel de invalidación es el último swing low confirmado de H4. Con bias bajista, es el último swing high confirmado de H4. Si una vela de H1 cierra más allá de ese nivel, el panel muestra BIAS INVALIDATED en amarillo durante el resto del día.

QUÉ VES EN EL GRÁFICO

- Un panel compacto con bias, puntuación, estructura H4, máximo del día anterior, mínimo del día anterior y estado. Los números junto a la puntuación son los puntos de estructura, EMAs y cierre anterior.
- Líneas discontinuas en el máximo (PDH) y el mínimo (PDL) del día anterior.
- Una línea punteada en el nivel de invalidación.
- Un fondo muy suave solo sobre el rango del día actual.

SIN REPINTADO

El indicador usa solo velas de H1, H4 y diarias que ya estaban cerradas cuando abrió la vela del gráfico, con lookahead desactivado. Los swings necesitan varias velas de H4 para confirmarse, así que aparecen con retraso. Ese retraso es el precio de no repintar.

CÓMO USARLO

1. Abre un gráfico de H1 o inferior con velas normales.
2. Lee el bias al empezar el día y busca tus propias entradas en esa dirección.
3. Toma un bias neutral o invalidado como motivo para ser más selectivo o quedarte fuera.

AJUSTES

Longitud de las dos EMAs, sensibilidad de los swings de H4, colores y opciones para mostrar u ocultar las líneas PDH y PDL, la invalidación, el fondo y el panel.

ALERTAS

- Bias change: el nuevo día empieza con un bias distinto al del día anterior.
- Bias invalidated: una vela de H1 ha cerrado más allá del nivel de invalidación.

Elige Una vez por barra como frecuencia.

LIMITACIONES

- Es un filtro de contexto, no una señal de entrada. No incluye stop loss ni take profit.
- El inicio del día es el de la vela diaria de cada símbolo, así que puede variar entre brokers y mercados.
- Los giros bruscos y las noticias pueden invalidar el bias con rapidez.
- Los símbolos con poco histórico diario pueden no tener datos suficientes para la EMA 200. En ese caso esa parte vale 0.

Este indicador tiene fines educativos y no es asesoramiento financiero. El comportamiento pasado no garantiza resultados futuros.
