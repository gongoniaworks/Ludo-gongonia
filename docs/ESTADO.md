# Estado del proyecto · 14 de diciembre de 2026

## v0.12.1 experimental · orientación horizontal

La rama `fix/v0.12.1-orientacion-horizontal` parte de `f47fe4e7699e70a6313c13ef464e64bd05e528f9`, base documentada de v0.12.0. Su único cambio funcional aborda el P0. El sorteo manual de bots y los demás hallazgos siguen pendientes. La aprobación de estabilidad y la integración en `main` requieren autorización.

En la base, al pulsar **Jugar** se añade `hidden` a Inicio. En horizontal, desde la relación ancho/alto 1,15, la declaración `display:block!important` de `#homeScreen.home-screen` gana por especificidad frente a `.hidden`. Su posición fija y su `z-index:100` permiten que cubra el tablero cuando se retiran el Consejo y el Sorteo. La partida ya está en curso.

La corrección excluye de esa regla a Inicio cuando tiene la clase `hidden`. Se verificó el acceso al tablero y la conservación de la partida al girar en navegador. Las pruebas físicas siguen pendientes. [Registro de pruebas](PRUEBAS.md#v0121-experimental)

## Base y entornos

- **Versión de desarrollo** `v0.12.0`, funcionalmente idéntica a `v0.11.4`. Línea base auditada en `main`, commit `ee4096f1bc0d0c6c099d048214930cdcef2671ce`. La aprobación de estabilidad está pendiente. [GitHub activo](https://github.com/gongoniaworks/Ludo-gongonia/tree/main)
- **Web activa** Cloudflare Pages identifica el despliegue de producción `c506eef0-2f2e-4c00-8a04-33eacb6fddc6` con el commit `f47fe4e` de `main`. El título de la página muestra `v0.11.0` y el pie horizontal muestra `v0.11.3`, ambos rótulos heredados. [Juego publicado](https://ludo-gongonia.pages.dev)
- **Referencia histórica de solo consulta** El `index.html` auditado coincide por SHA de archivo con el de `e33b68b7cb28ed92ce8d87757ec0665401d7be0e`. [Repositorio histórico](https://github.com/gongoniaworks/Ludo-Gongonia-Seguridad) · [Cloudflare histórico](https://ludo-gongonia-preview.pages.dev)

## Problemas conocidos y resultados comprobados en v0.12.0

| Prioridad | Evidencia de auditoría | Estado |
|---|---|---|
| P0 | Tras pulsar **Comenzar partida** a `844 × 390`, el tablero se inicializó pero Inicio quedó por encima y recibió los clics. En CSS horizontal, `#homeScreen.home-screen` fuerza `display:block!important` y `z-index:100` pese a `hidden`. Al pasar a `390 × 844` apareció la misma partida con el mismo turno observado antes de girar. | Reproducido en la web publicada y explicado en código. |
| P1 | En el sorteo de dos reinos, el bot básico de Brunia esperó la pulsación manual. El sorteo depende del botón, mientras la partida tiene su propio planificador de bots. | Reproducido en la web publicada y explicado en código. |
| P2 | El aviso inicial de Partida pide `6`, mientras la regla admite `1` o `6` para salir. Resultados puede asignar un puesto al último reino aunque aún tenga fichas fuera de meta. | Comprobado en código. Falta validar el cierre completo en ejecución y definir el criterio exacto de clasificación del último reino. |

## Comportamiento actual y alcance futuro

| Área | Comportamiento actual en v0.12.0 | Pendiente de implementación |
|---|---|---|
| Ajustes y Compras | Ambos accesos reutilizan un diálogo informativo. La marca y la versión están en el pie horizontal de Inicio. | Reunir Ajustes y créditos en una vista. Conservar Compras como ventana superpuesta a Inicio al preparar la tienda. |
| Publicidad | Inicio horizontal tiene un hueco visual. El cierre actual muestra Resultados después de la celebración de victoria. | Incorporar espacios adaptables que dejen libres tablero y controles. Guardar el resultado, intentar el anuncio y mostrar las estadísticas finales, incluso ante error, ausencia de anuncio o tiempo agotado. |
| Recuperación | El estado de partida está en memoria. El navegador guarda únicamente estadísticas agregadas de partidas terminadas. | Guardar y restaurar la sesión, incluida la ronda de sorteo o la tirada pendiente y sus movimientos legales. Conservar los acumulados y registrar una sola finalización por partida. |
| Idiomas | Cinco opciones en el selector. Los textos del juego permanecen en español. | Traducir la interfaz y conservar la preferencia. |
| Android | La versión actual se ejecuta como web estática. | Integrar Capacitor y preparar el AAB de v1.0 para Google Play, manteniendo la web de Cloudflare. |

## Riesgos y trabajo pendiente

- **Temporizadores y concurrencia.** El análisis encontró esperas de tiradas, capturas y cambios de turno que podrían continuar tras abandonar una vista o reiniciar. Es un riesgo inferido del código. Falta reproducirlo con entradas rápidas y cambios de sesión.
- **Persistencia.** Se silencian los errores de escritura de los acumulados. Quedan pendientes la migración y la validación de los acumulados tras recarga.
- **Orientación y tacto.** A la auditoría original se suman las pruebas de v0.12.1 con dos personas, inicio en ambas orientaciones y giros en Sorteo y Partida. Faltan pruebas físicas, una partida completa hasta Resultados, bot avanzado y desempates forzados.
- **Recursos y audio.** Falta inventariar variantes de imágenes y comprobar tamaño, alineación táctil, disponibilidad sin conexión y licencias de distribución del audio, incluidos los efectos remotos.
- **Siguiente paso.** Validar el P0 experimental en dispositivos físicos y revisar los resultados antes de decidir su integración. El P1 y las propuestas de [arquitectura objetivo](ARQUITECTURA.md) quedan para intervenciones posteriores.
