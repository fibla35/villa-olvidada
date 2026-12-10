# Villa Olvidada — Historial de versiones

## Cómo funcionan los números
- **versionName** (lo que ve el jugador, p. ej. 1.1.0): se cambia a mano en `package.json` → `"version"`.
  - Arreglo pequeño: 1.1.0 → 1.1.1
  - Novedades (zonas, eventos, funciones): 1.1.0 → 1.2.0
  - Cambio grande: 1.x → 2.0.0
- **versionCode** (el número interno que Google Play exige que siempre suba): se calcula solo en cada build, son los minutos desde el 1/1/2026. Siempre es mayor que el anterior, aunque se repita un build o se cambie de repositorio. No hay que tocarlo nunca.
- **Clave de firma**: siempre la misma (`villaolvidada-upload.jks`). Si se pierde, hay que pedir a Google un cambio de clave de subida.

## Para sacar una actualización
1. Hacer los cambios y subir `version` en `package.json`.
2. Apuntar aquí qué cambia (sirve también para el texto de "Novedades" de Google Play).
3. Push a main → en la rama `apk` sale el AAB firmado. En el mensaje del build aparecen la versión y el versionCode.
4. Subir el AAB en Play Console → Producción (o Prueba cerrada) → Crear versión.

## Versiones
| Versión | Fecha | Novedades |
| --- | --- | --- |
| 1.2.0 | 10 dic 2026 | Avisos en el móvil (energía llena y cofre listo, se pueden desactivar en Ajustes). Mejorar generadores también con gemas. Los eventos vuelven cada año con sus premios. El baúl vende solo lo más antiguo al pasar de 40 objetos. Acto 5 más suave (capítulos finales ~8 h de energía en vez de ~11 h). |
| 1.1.4 | 10 dic 2026 | Revisión completa (bot que juega los 74 capítulos y los 8 eventos). Arreglado: un generador podía no aparecer si el tablero estaba lleno al cambiar de capítulo. Nuevo: mejorar generadores con monedas (antes decía "junta dos iguales" pero no había forma). Premio diario se abre solo una vez al día. Pantallas pequeñas (320 px) arregladas. Dificultad final algo más suave. |
| 1.1.3 | 4 dic 2026 | Salir del juego: botón en la pantalla de inicio y en Ajustes, con confirmación. El botón atrás de Android cierra ventanas, vuelve al pueblo o pregunta si quieres salir. Se guarda la partida al salir o al pasar a segundo plano, y la música se reanuda bien al volver. |
| 1.1.2 | 4 dic 2026 | Optimización: gráficos en modo bajo automáticamente en móviles modestos; el sonido se pausa del todo cuando la app pasa a segundo plano (ahorra batería). |
| 1.1.1 | 3 dic 2026 | Baúl de recuerdos: los objetos de familias que el capítulo no usa se guardan solos y vuelven cuando hacen falta (se pueden vender). Fusión: solo se juntan los 2 objetos que arrastras. |
| 1.1.0 | 2 dic 2026 | Primera versión para Google Play: 74 capítulos, 8 eventos, decoraciones, logros, compras y anuncios, 3 idiomas, nuevo icono y pantalla de carga nekgen. |
