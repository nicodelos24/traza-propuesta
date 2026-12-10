# Verificación de la propuesta TRAZA

## Alcance y procedencia

Tarea t_b4d6ced5, tablero kanban-global. Base del repositorio: b955f470b39f953b35f934b88cb578d6b2c5580c.
Los únicos entregables nuevos pertenecen a diseno/propuesta-visual/. La propuesta no usa el store, no importa el dominio y no llama a la app en vivo.

Se revisaron las 13 rutas del catálogo de src/ui/navegacion.ts contra los archivos de app/(tabs) y app/(gestion). La comprobación programática devolvió 13/13, sin rutas omitidas. datos.js documenta 43 grupos de accesos funcionales, seis superficies compartidas y 29 propuestas de texto. Un grupo puede contener más de una variante de acción (por ejemplo, crear/editar).

TRAZA se observó en vivo, build 0.5.86, commit mostrado b955f47. Los datos de sus ejemplos no se copiaron a las maquetas.
La navegación directa por URL a /agenda falló; se siguió con los accesos internos reales. Se recorrieron Inicio, Agenda, Producción, Stock, Entradas, Recetario, Pedidos, Compras, Proveedores, Finanzas, Inventario, Auditoría y Ajustes, sin guardar ni restaurar datos.

Ropa V2 se revisó en vivo en https://aplicacion-ropa.appdedicada.workers.dev. Xime se tomó de la captura local /home/nico/Documents/GitHub/Xime-clases/capturas-v6/hoy-360-oscuro.png. Su URL histórica de GitHub Pages devolvió 404: no se atribuyen a la versión actual publicada los rasgos de esa captura.

## Superficie de navegador

El panel nativo no está disponible en esta sesión CLI. Hubo tres intentos y dos esperas reales de 30 segundos. Se usó el Chromium visible del MCP chrome-visual, no browser_exec ni un navegador headless.

La carpeta de la propuesta se sirvió exclusivamente en 127.0.0.1:8937. GET /index.html devolvió 200. No se sirvió la raíz del repositorio.

El MCP bloqueó file://. Por eso la apertura directa del archivo local no se verificó en navegador; sí la navegación por HTTP local. Los HTML referencian únicamente datos.js y las capturas locales, sin fuentes, librerías ni imágenes de internet. LEEME incluye el servidor opcional para navegadores que restrinjan file://.

## Matriz visual final

Se renderizaron y capturaron las 16 combinaciones:

- Direcciones A y B.
- Inicio y Producción.
- Viewports CSS de 390 y 320 px.
- Claro y oscuro.
- Alto de captura de 844 px.

En las 16 mediciones finales:

- innerWidth = clientWidth = scrollWidth = ancho pedido.
- Ningún control visible de la app medía menos de 44 px de ancho o alto.
- color-scheme coincidía con el tema solicitado.
- El acceso final Todas las secciones quedaba por encima de la barra al llegar al final.

La barra tiene seis destinos diarios con rótulo completo; Producción ocupa 46,52 px de texto en una celda de 51,67 px a 320. Es una medición de escritorio con viewport móvil, no una prueba física con dedos.

El CTA Abrir producción del Inicio quedó completamente visible sobre la barra en las ocho combinaciones de Inicio. Además de las 16 capturas iniciales hay ocho capturas del final del desplazamiento en oscuro y cuatro hojas de formulario de ensayo en oscuro. Total: 28 PNG en capturas/; dimensiones comprobadas con Pillow. Las cuatro hojas se recapturaron una vez finalizadas sus animaciones para que el texto no quedara translúcido en la evidencia.

Se inspeccionaron visualmente las cuatro láminas de contacto de las 16 capturas, el final de Producción B a 320 y la hoja A a 320. Las láminas de contacto son pruebas incidentales, no entregables nuevos.

## Interacciones ejecutadas

Ocho recorridos completos (A/B × 390/320 × claro/oscuro), todos aprobados:

1. Inicio → Abrir producción.
2. Mañana vacío; tocar Mañana otra vez no avanza otro día.
3. Ayer con una línea completa; volver a Hoy con tres líneas.
4. Pendiente muestra dos líneas; Completo una; Todo tres.
5. Contar existencias: validación vacía, escribir 12 y revisar texto de ejemplo.
6. Cerrar con Escape.
7. Registrar producción: escribir 2 y revisar; cerrar no altera la cantidad registrada de la tarjeta.
8. Agregar al plan: cambiar producto, escribir cantidad, probar Otra línea y cancelar.
9. Menú con 13 destinos; seleccionar la sección actual también cierra la hoja.
10. Alternar tema.

Se abrieron los 13 destinos desde Menú. En las 11 rutas esquemáticas se pulsaron los 34 grupos de acceso mostrados: todos abrieron una hoja de alcance o navegaron al destino previsto. Los otros nueve grupos del inventario pertenecen a Inicio y Producción y se representan mediante los recorridos y enlaces de esas vistas. Esto verifica accesibilidad de la propuesta, no la operación real de compras, stock, cobros ni permisos.

Movimiento real observado mediante document.getAnimations(): animación de pantalla de 220 ms en ejecución; con prefers-reduced-motion: reduce no quedaron animaciones en ejecución tras cambiar la vista. También hay respuesta de botón y apertura de hoja; no hay bucles decorativos.

Foco: Shift+Tab desde Cerrar permanece dentro de la hoja; Tab desde el último control vuelve a Cerrar. Escape cierra, devuelve el foco a Menú y retira aria-hidden de la app. El fondo queda cubierto por el velo y el foco queda contenido.

Durante las pruebas aparecieron fallos de hit testing al cerrar hojas y reconstruir el contenido en variantes que usaban el aislamiento inert del navegador. No se ocultaron con force:true. La versión final usa velo, foco contenido y aria-hidden para el fondo; con esa versión se repitieron exitosamente los ocho recorridos y los 34 accesos esquemáticos. Los intentos fallidos no se cuentan como aprobados.

La última consulta de consola de la propuesta devolvió 0 errores y 0 advertencias.

## Índice, comparación y revisión de textos

El índice se midió a 1440, 390 y 320: scrollWidth = clientWidth en los tres. El navegador de escritorio conserva una barra de desplazamiento de 15 px en el índice, no en los teléfonos del prototipo.

Se verificaron 13 tarjetas de inventario, 29 filas de texto y 16 variantes en la matriz. Al seleccionar Producción / 320 / oscuro, ambos iframes reportaron innerWidth 320, pantalla produccion y su dirección correcta.

Se descargó traza-decisiones.json con dirección A, navegación propuesta y primera fila aprobada como ensayo. Se leyó el flujo de descarga: 29 decisiones de texto y los campos elegidos coincidían. Después se restablecieron los selectores a Pendiente. Ese archivo de prueba no es una aprobación del dueño ni forma parte de la entrega.

La cuenta ficticia del saldo se comprobó en Node: 6.400 − 1.600 = 4.800. No se utiliza como dato ni cálculo de la aplicación real.

## Comprobaciones del repositorio

Se ejecutó bash .githooks/pre-commit con las dependencias ya instaladas del repositorio, enlazadas localmente en el worktree de propuesta. Resultado exit_code 0:

- TypeScript: aprobado.
- Vitest: 98 archivos, 1203 pruebas aprobadas.
- Documentos: de acuerdo con el proyecto, 1203 tests.
- Auditoría de cifras: 15 comprobaciones aprobadas.
- Sello: aprobado, 0.5.84 respecto de su padre.
- Coordinación: aprobado; aviso por ausencia de la carpeta agente-desarrollador.

Vitest emitió un aviso sobre el futuro configLoader native de Vite. No se cambió configuración para silenciarlo.

Se verificó también la sintaxis de datos.js y de los scripts inline de los dos HTML con node --check. No se ejecutaron npm run build ni npm run verificar completo: exportar habría cambiado el sello de la app y los recorridos de esta tarea son los del HTML independiente, no un build modificado de Traza.

## Pendiente por decisión, no por implementación inconclusa

- Elegir A o B y ajustar intensidad visual si el dueño lo pide.
- Aprobar o rechazar Menú único + seis destinos diarios.
- Confirmar individualmente los 29 textos y los filtros propuestos.
- Diseñar en alta fidelidad las otras rutas después de elegir dirección.
- Si se implementa, repetir matrices por permisos, estados de error, teclado móvil, áreas seguras y dispositivo físico; esta propuesta no demuestra que la app implementada conserve esas invariantes.
- File:// y teléfono físico no verificados.

No hubo push, merge ni despliegue. Las pruebas no guardaron datos en TRAZA en vivo.
