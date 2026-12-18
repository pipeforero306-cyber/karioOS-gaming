# Novedades de KairoOS

## 1.2 — próximamente

En pruebas. La descarga actual sigue siendo la 1.0. Incluye todo lo de la 1.1, que no se publicó por separado.

**Drivers**
- Durante la instalación se bajan de Windows Update los drivers que faltan o tienen versión nueva: gráfica, chipset, red, Wi-Fi, sonido, Bluetooth...
- Aviso de los dispositivos que siguen con problemas (sin driver, no arrancan, driver dañado) y de la gráfica sin driver.
- El firmware (BIOS) no se toca: eso se hace desde la web del fabricante.
- Botón **Drivers** en KairoOS Center para repetirlo cuando quieras. El diagnóstico del hardware también avisa de los dispositivos con problemas.

**Juegos**
- Nuevas librerías: .NET 10 Desktop Runtime, XNA Framework 4.0 y .NET Framework 3.5.

**Kairo Buscar**
- Alt + Espacio desde cualquier sitio: apps, juegos, ajustes y acciones (bloquear, reiniciar, apagar) mientras escribes.
- Lo más usado sale primero. Sustituye al icono de búsqueda de Windows en la barra.

**Estilo propio**
- Explorador de archivos translúcido (mod de Windhawk), a juego con el menú Inicio.
- Cursores de KairoOS (17, con los de carga animados), en varios tamaños para cualquier escala de pantalla.
- Sonidos de KairoOS para el inicio de sesión, errores, avisos, información, papelera, notificaciones, dispositivos y UAC.
- Imagen de cuenta con Kairós para las cuentas sin foto propia.
- Configuración de Windows sin las páginas de anuncios (Inicio, Insider, Vincular teléfono, Familia, copia de OneDrive, Uso del dispositivo).

**Modo consola**
- Kairo Home se abre nada más iniciar sesión, antes que los programas de inicio, y tapa el escritorio mientras Windows termina de entrar.

**Correcciones**
- El punto de restauración se crea siempre, también al reaplicar KairoOS (antes Windows lo saltaba si había otro de las últimas 24 horas).
- La copia de KairoOS en Program Files incluye todas las apps, para reaplicar y actualizar sin fallos.

## 1.1 — no publicada por separado

Todo esto llega con la 1.2.

**Kairo Home**
- Pantalla de juegos a pantalla completa: Steam, Epic Games y los juegos que añadas, con sus portadas.
- Se maneja con mando (Xbox o compatible), teclado o ratón.
- Plataformas instaladas a un clic, y accesos a KairoOS Center, escritorio, reiniciar y apagar.
- Modo consola opcional: el PC arranca directamente en Kairo Home.
- Muy ligera: no lee el mando durante las partidas y solo se redibuja cuando algo cambia.

**Bienvenida**
- Se abre una vez al terminar de instalar: apps, color de KairoOS (7 a elegir), modo consola y fondo animado.

**Tienda de KairoOS** (sustituye a Ninite)
- Apps de gaming y del día a día instaladas solas desde su fuente oficial o la Microsoft Store, sin anuncios.
- En la Bienvenida y en KairoOS Center › Apps.

**KairoOS Center**
- Pestaña Apps: la tienda.
- Pestaña Juegos: Kairo Home, modo consola y perfiles por juego (gráfica dedicada y prioridad alta).
- Pestaña Actualizar: actualizaciones de KairoOS sin reinstalar, comprobadas con SHA-256.

**Para cualquier equipo**
- En PCs modestos (menos de 7 GB de RAM o 4 hilos o menos) empieza con menos efectos para ir más fluido.
- Sonidos propios de KairoOS para notificaciones y dispositivos.

## 1.0 — octubre de 2026

Primera versión pública.

**Instalación**
- Instalador propio de KairoOS: idioma, disco, edición (Home/Pro) y cuenta local, sin las pantallas de configuración de Windows ni cuenta de Microsoft obligatoria.
- "Instalación avanzada" de respaldo con el instalador normal de Windows.
- Pantalla "Preparando tu sistema gaming" durante el primer inicio, sin ventanas de comandos ni menú Inicio por encima.
- Wi-Fi integrado en la pantalla de KairoOS cuando no hay cable de red.
- Español e inglés: instalador, pantallas de KairoOS y Windows.

**Sistema**
- Limpieza de apps preinstaladas, OneDrive, anuncios y sugerencias, con punto de restauración previo.
- Ajustes recomendados de Chris Titus Tech WinUtil, aplicados automáticamente.
- Rendimiento:
  - Plan Gaming en torre.
  - En portátil, energía automática enchufado/batería, también en portátiles "Modern Standby".
- Seguridad comprobada y reforzada: Defender, firewall, UAC y Windows Update activos; SMBv1 y ejecución automática de USB desactivados.
- Steam, Epic Games, Discord, Visual C++ 2008-2022, DirectX 9-11 y .NET 8.

**Estilo**
- Fondo animado RGB, decodificado en la tarjeta gráfica y en pausa al jugar a pantalla completa o con batería.
- Barra de tareas y menú Inicio "Kairós".
- Logo de arranque de KairoOS, compatible con Secure Boot, con guía paso a paso.

**Herramientas**
- KairoOS Center:
  - Datos del equipo y uso de procesador y memoria en directo.
  - Planes de energía y hercios máximos de la pantalla.
  - Interruptores de rendimiento, diagnóstico y liberar temporales.
- Mantenimiento: tras una actualización grande de Windows, KairoOS ofrece volver a aplicar sus ajustes.
