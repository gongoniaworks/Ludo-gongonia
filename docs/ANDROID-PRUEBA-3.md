# Android · Prueba 3 · 23 de diciembre de 2026

Base de prueba 2 `5a2da856`. Interfaz y audio `92c28b40`. Configuración de compilación Android `f3607bc6`. Rama experimental. Pendiente de aprobación y prueba física.

## Diagnóstico y alcance

- Inicio vertical usaba una portada 2:3 centrada y una segunda copia desenfocada. Se recuperó el fondo #071a33. En teléfonos altos se distribuyen las zonas de la misma imagen de 1024 × 1536 sin deformar el tablero. El menú intermedio usa reglas excluyentes para evitar que a 360 × 600 se superpongan las zonas táctiles.
- Partida horizontal reservaba 78 px de alto para cabecera y márgenes y fijaba el dado en 160 px. La cabecera pasa al lateral y el dado comparte fila con el jugador. En horizontal estrecha la lista de jugadores muestra un resumen y el color del reino. Las reglas, coordenadas y recursos no se han cambiado.
- El inicio esperaba un gesto. El cliente Android local solicita reproducción sin gesto previo, con una llamada de inicio en la página. Nivel de las dos pistas al 50 % por defecto. Un toque en el control de Inicio recorre silencio, 25 %, 50 %, 100 %, 50 %, 25 % y silencio. Se respeta el silencio al cambiar de pantalla y al regresar del segundo plano. El audio del dispositivo se mantiene intacto.

## Pruebas realizadas

En Edge para Windows, archivos locales con vistas de prueba de tamaño fijo en píxeles CSS. En la comparativa se desactivó el sonido. Las pruebas de sorteo y rotación usaron tiradas controladas. Las vistas de prueba no se empaquetan.

| Pantalla | Tablero cuadrado | Dado | Lateral con 4 jugadores |
|---|---:|---:|---|
| 702 × 360, prueba 2 | 282 | 160 | 158 px de desborde |
| 702 × 360, prueba 3 | 346 | 94 | sin desborde |
| 844 × 390 | 376 | 101 | sin desborde |
| 640 × 320 | 306 | 67 | sin desborde |
| 1024 × 768 | 723 | 136 | sin desborde |

- Se comprobó el centro de los ocho controles de Inicio a 360 × 599, 360 × 600, 360 × 601, 360 × 702, 390 × 844, 768 × 1024, 702 × 360, 844 × 390 y 1024 × 768. Se abrió y cerró Estadísticas, Compras, Ajustes e Historia.
- En una partida con una persona y dos bots se giró en el sorteo y lanzaron ambos bots. Se verificó un seis pendiente con cuatro opciones legales, conservación del turno, resultado, habilitación y posición de fichas tras cuatro giros y movimiento de salida. Simulación adicional de desempate y tiradas de ambos tipos de bot.
- Edge dejó en pausa el audio inicial en la prueba sin gesto. Se verificaron el 50 %, controles de volumen, persistencia del silencio y reproducción manual de la pista de partida. Simulación de inicio, cambio de pista, suspensión, reanudación y reintento. Lectura del DEX local que confirmó la llamada setMediaPlaybackRequiresUserGesture(false) antes de loadUrl.
- Instalador generado localmente con firma de prueba independiente, no obtenido de Actions. Comprobaciones locales de firma v2, integridad de las 13 entradas y ambas pistas. El flujo de GitHub usa la cadena de Android y una firma de prueba independiente. No se debe intercambiar su APK con este como actualización.

Archivo `Ludo-Gongonia-0.12.1-test3.apk` de 12 677 720 bytes. SHA-256 `6f425345b31b99605c1119c19e6b647adaf6e0ab6c9fa2ff503ae60250e3c328`.

## Pendiente

Instalación en Android, sonido antes del primer toque, pausa al minimizar, tacto físico en ambas orientaciones, textos largos y escala del sistema. También quedan por comprobar una partida completa, capturas, resultados y dispositivos iPad. La prueba no modifica main ni declara una versión estable.
