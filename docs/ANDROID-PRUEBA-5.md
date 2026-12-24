# Android 0.12.1-test5 · Idiomas

Prueba experimental del 24 de diciembre de 2026, pendiente de aprobación. Parte de `246bf37ded738a6ca83e7b5942b966dba141830a` en la rama `test/android-0.12.1-apk5`.

## Alcance

La prueba 4 solo cambiaba la etiqueta del selector. Ahora el botón del globo en la esquina superior derecha permite usar Español, Italiano, English, Deutsch y Français. El idioma inicial es español. La selección se guarda en el dispositivo en `ludoGongoniaLanguageV1`. Si el almacenamiento no está disponible, la elección se mantiene durante la sesión.

El catálogo integrado en el juego contiene 138 entradas por idioma con textos para la portada, historia, estadísticas, Consejo, sorteo, desempate, partida, mensajes de captura y victoria, resumen y accesibilidad. Se conservan las canciones, los nombres propios de los reinos y los nombres escritos por los jugadores. En los botones ilustrados los rótulos traducibles se muestran sobre los recursos originales. El logotipo central de la portada con sus dos cintas queda en español como parte del arte aprobado.

## Pruebas

- En Edge se probaron los cinco idiomas en 320 × 568, 360 × 600, 360 × 702, 390 × 844, 412 × 915, 768 × 1024, 640 × 320, 702 × 360, 844 × 390 y 1024 × 768. Se ajustaron la alineación de los rótulos en tableta y el ancho del título francés. Las 50 combinaciones superaron la comprobación final de tamaños de los textos de inicio y configuración.
- Se comprobó la navegación a historia, ajustes, estadísticas y sorteo en los cinco idiomas, además de la conservación de nombres con caracteres especiales, la selección de bot y el silencio. Al recargar con francés seleccionado se recuperó la preferencia.
- En español se verificaron los controles de volumen, el sorteo con dos bots, cuatro cambios de orientación con una tirada pendiente y el movimiento posterior. Se mantuvieron las medidas de JUGAR, el anuncio y Volver.
- Se completó en italiano una partida acelerada de cuatro bots con secuencia reproducible. Hubo 498 lanzamientos, 480 movimientos y 29 capturas. La clasificación final mostró cuatro filas en el mismo orden que la prueba 4. El tiempo medido desde el inicio de la pista entrante hasta la pausa de la saliente fue de 458 ms en Edge. Se comprobó por simulación el fundido de 450 ms al 25 %, 50 % y 100 %.
- APK local `Ludo-Gongonia-0.12.1-test5.apk`, 12 718 404 bytes, Android 7 o posterior, paquete `com.gongoniaworks.ludo.prueba5`, versión interna 5. Firma v2 de prueba e integridad comprobadas. SHA-256 `2e9cc9c1fbace538618e02493168f1095e05ec9067d3fb103e012afc6fb5eb69`. El flujo de GitHub genera una compilación independiente con otra firma de prueba.

## Pendiente en un teléfono Android

Instalar junto a Prueba 4. Elegir un idioma, cerrar el juego y abrirlo de nuevo. Revisar en ambas orientaciones los textos pequeños de la portada y el Consejo, los turnos y las estadísticas. Comprobar el inicio de música y el paso del sorteo a la partida. Antes de aprobar una versión estable queda pendiente la revisión por hablantes nativos de los textos traducidos.
