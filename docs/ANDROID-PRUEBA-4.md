# Ludo de Gongonia · Android 0.12.1-test4

24 de diciembre de 2026 · Candidata para prueba física. Pendiente de aprobación de José Armando.

## Entrega

- Base de test3 en `d9135ed6c50b3aa77db7f010efcd11b558a039fe`. Rama de trabajo `test/android-0.12.1-apk4`, independiente de producción.
- Interfaz y sonido en `a63c528880ec1a648366fd55bb5ca00f1cc5bd55`.
- Archivo `Ludo-Gongonia-0.12.1-test4.apk`, 12 682 300 bytes. Android 7.0 o posterior. Identificador `com.gongoniaworks.ludo.prueba4`, versión interna 4. Se instala junto a Prueba 3 y tiene datos propios.
- SHA-256 del APK entregado en Drive, comprobado después de subirlo, `ca2c097fbbee7b0fdc51bed691410e0ba1ff102678f004cba58fc2ff461d1d1b`.
- Empaquetado local con firma v2 de prueba. Se comprobó la firma, el resumen de integridad, las 13 entradas, el manifiesto, la cabecera DEX y la sintaxis del juego. El archivo de Drive corresponde a esta compilación local. Una compilación independiente del flujo de GitHub usará una firma de prueba distinta.

## Cambios comprobados

1. El anuncio vertical tiene un 30 % más de altura. La ampliación es uniforme, con recorte simétrico de los extremos del paisaje y marco dorado. El arte original sigue intacto.
2. JUGAR y su zona táctil crecen un 8 % en vertical. Se midieron el centro y ambos extremos. En horizontal el botón ya ocupaba el ancho disponible y conserva su tamaño, igual que el anuncio.
3. Volver reutiliza el botón de la ilustración del Consejo. La zona táctil más pequeña observada fue de 83 × 48 píxeles CSS, sin invadir el título. Falta confirmar la respuesta física en Android.
4. Música y Efectos comparten una fila con estados breves e independientes. En 360 × 702 el contenedor pasó de 114 a 50 píxeles de alto. Se verificó que cada control cambia su estado sin alterar el otro.
5. La pista de partida se precarga. El fundido de 450 ms comienza cuando se confirma su reproducción y termina deteniendo y rebobinando la pista anterior. Se conserva el volumen inicial del 50 %. En Edge se registraron 21 muestras simultáneas de volumen y 457 ms desde el inicio de la pista entrante hasta la pausa de la saliente. Esta medición observa eventos de reproducción, no la salida acústica del teléfono.

Los diez recursos gráficos y musicales se cotejaron con los originales. El empaquetado conserva el alias local `routa.mp3`. Sin cambios en el tablero, fichas, dados, reglas o lógica de los bots.

## Regresión

Comparación en Edge con el contenido web empaquetado. Las capturas de inicio y de la parte superior del Consejo se tomaron en ventanas de 360 × 702 a la misma escala. Los valores de pantalla de la tabla se expresan en píxeles CSS.

| Ventana | JUGAR | Alto anuncio | Zona de Volver | Fila de sonido antes y después |
| --- | ---: | ---: | ---: | ---: |
| 320 × 568 | +8 % | +30 % | 83 × 48 | 114 → 50 |
| 360 × 600 y 360 × 702 | +8 % | +30 % | 94 × 48 | 114 → 50 |
| 390 × 844 | +8 % | +30 % | 101 × 48 | 114 → 50 |
| 412 × 915 | +8 % | +30 % | 107 × 48 | 114 → 50 |
| 768 × 1024 | +8 % | +30 % | 148 × 56 | 64 → 50 |
| 640 × 320, 702 × 360 y 844 × 390 | 0 % | 0 % | 148 × 56 | 64 → 50 |
| 1024 × 768 | 0 % | 0 % | 164 × 62 | 64 → 50 |

- Inicio, estadísticas, compras, ajustes, historia, Consejo y vuelta al menú. Sin desbordamiento vertical de la portada en los tamaños medidos.
- Sorteo con giro de pantalla y dos bots automáticos. Con un seis pendiente, cuatro giros conservaron el turno y las opciones de salida. Se pudo mover la ficha a continuación.
- Partida con cuatro reinos y 16 fichas en Edge. Se aceleraron los tiempos de juego en la prueba y se fijó una secuencia reproducible de dados. Dos bots básicos y dos avanzados completaron 498 tiradas, 480 movimientos y 29 capturas. La clasificación mostró cuatro filas en el orden azul, verde, rojo y amarillo. La aceleración y la secuencia fija se usaron solo en el banco de pruebas.
- Comprobaciones con reloj simulado al 25 %, 50 % y 100 %, inicio retrasado de la pista, peticiones repetidas, cambio de nivel, silencio, regreso al menú y pausa al ocultar la ventana. Los bots, el desempate y la cancelación del sorteo también pasaron sus pruebas.

## Pendiente en el celular

1. Instalar Prueba 4 junto a Prueba 3. Abrir en frío con volumen multimedia audible y comprobar el inicio automático al 50 % del volumen interno. Edge en escritorio dejó el audio en pausa hasta la interacción. En el APK se verificó la opción de WebView que permite iniciar el audio sin un gesto.
2. Verificar el anuncio y JUGAR, pulsar Volver en los extremos y comprobar el espacio con el título y los estandartes. Repetir en horizontal.
3. Probar el paso del sorteo a la partida con auriculares y altavoz, al 50 % y en silencio. Verificar que no se oye un corte, que no queda una segunda pista activa y que los efectos responden de forma independiente.
4. Girar durante el sorteo y con un movimiento pendiente, minimizar y volver al juego. Revisar la comodidad de los controles en una partida con cuatro reinos.

La validación en un dispositivo físico y la aprobación del usuario siguen pendientes. Esta prueba no sustituye a test3.
