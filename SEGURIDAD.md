# Seguridad y privacidad · Modo supervisado

## Código docente
El código de desbloqueo existe únicamente en Google Apps Script. No se almacena en `index.html` ni en `config.js`.

## Protección del desbloqueo
- Validación en servidor.
- Comparación de código en Apps Script.
- Máximo de intentos incorrectos.
- Bloqueo temporal ante intentos repetidos.

## Incidencias
El navegador registra únicamente eventos técnicos de la evaluación:
- pérdida de foco;
- cambio de pestaña;
- salida de pantalla completa;
- recarga;
- intento de navegación interna.

No utiliza cámara, micrófono, geolocalización ni captura de pantalla.

## Evidencia
La evidencia oficial registra:
- número de incidencias;
- detalle de cada incidencia;
- estado final de supervisión;
- desbloqueos docentes;
- si la evaluación llegó a bloquearse.

## Limitación técnica
El modo supervisado reduce cambios de contexto y deja trazabilidad, pero no puede garantizar control absoluto del entorno físico ni de otros dispositivos.
