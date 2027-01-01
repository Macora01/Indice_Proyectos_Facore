# Índice de Proyectos Facore

> **Instrucciones para el asistente IA:**
> Lee este archivo, muestra el listado de proyectos al usuario y pregunta:
> **"¿En cuál de estos proyectos trabajamos hoy?"**
> Una vez que el usuario elija, lee el `manual-tecnico.md` del proyecto correspondiente antes de empezar.

---

## Proyectos

| # | Proyecto | Estado | Manual Técnico | Pendiente crítico |
|---|---|---|---|---|
| 1 | ProGesVen v2 | 🟢 Estable | [ver](https://raw.githubusercontent.com/Macora01/ProGesVen/v2/docs/manual-tecnico.md) | Recuperar ventas recientes si Hostinger restaura contenedor v1 |
| 2 | facore-inventory v2 | 🟡 En curso | [ver](https://raw.githubusercontent.com/Macora01/facore-inventory/v2/TECH.md) | Cargar remanente PV-2025 y cambiar contraseña admin |
| 3 | SII Extractor | 🟡 En curso | [ver](https://github.com/Macora01/sii-extractor/blob/main/SII_EXTRACTOR.md) (repo privado, requiere login) | Alertas Discord del worker; apagar el cron del Mac tras la mensual de noviembre; validar monetización con pilotos |
| 4 | qre-clau (lector QR, qrc.facore.cl) — v01.14.01 | 🟡 En curso | [ver](https://github.com/Macora01/qre-clau/blob/main/README.md) (repo privado, requiere login) | Probar en el teléfono la cámara y "Compartir" |
| 5 | Simulaciones (videos para Instagram) | 🟡 En curso | Sin repositorio (código en los archivos del proyecto de Claude) | Revisar los ocho videos antes de publicarlos |
| 6 | Reporte VLT diario y cierre por localidad — v01.04.02 | 🟡 En curso | Sin repositorio (rutina programada en el proyecto "Reporte VLT diario" de Claude) | Definir la localidad de Volante 01, 02 y 03 |
| 7 | IG mario.collado.50 (publicación diaria) — v02.01.02 | 🟡 En curso | Sin repositorio (contenido en OneDrive, `Claude/Proyectos/Instagram mc50`) | Preparar el lote 03 antes del 28 de enero de 2027 |
| 8 | Energía solar casa (estudio, plan y cotización) — v01.01.02 | 🟡 En curso | Sin repositorio (documento privado en el proyecto "Energía solar casa" de Claude) | Pedir tres cotizaciones a instaladores autorizados por la SEC |

---

## Estados

| Ícono | Significado |
|---|---|
| 🟢 | Estable — sin pendientes urgentes |
| 🟡 | En curso — trabajo activo |
| 🔴 | Bloqueado — esperando algo externo |
| ⚫ | Pausado — sin actividad reciente |
| ✅ | Terminado |

---

## Notas Energía solar casa (2027-01-01)

- **v01.01.01:** primer plan con alternativas, cotización referencial, diseño, calendario 2027 y lista de exigencias para los instaladores
- **v01.01.02:** generación, ahorro y retorno recalculados con los datos reales del techo
- Pendiente: cotizaciones formales y visita técnica

---

## Notas IG mario.collado.50 (2026-12-31)

- Rutina diaria a las 20:00 (hora de Chile): publica el post y la historia aprobados en el `calendario.json` de cada lote
- **Lote 02 v02.01.02:** tres SIticias nuevas (órix árabe, Amazonía y paneles solares enchufables) reemplazan tres piezas repetidas el 12, 13 y 25 de enero de 2027
- **Registro de temas v01.01.02:** `registro-temas.json` reúne lo publicado, lo programado y lo descartado, para no repetir temas sin un avance relevante

---

## Notas Reporte VLT diario (2026-12-28)

- **v01.01.01:** rutina diaria a las 22:00 (hora de Chile) en el proyecto "Reporte VLT diario" de Claude. Lee las ventas del día en Haulmer y hace dos cosas:
  - **Carga VLT:** calcula la venta sin IVA (total / 1,19) y el número de ventas de VLT, los muestra a Mario y, solo con su "apruebo" en el hilo, los ingresa en el portal de Vivo
  - **Cierre por localidad:** monto, número de ventas y ticket promedio por localidad y total del negocio, en el hilo y por correo
- Cálculo validado con los datos del 21 al 27 de diciembre. Prueba de escritura en el portal hecha con una corrección del día 27
- Requisitos: Mac encendido, con Chrome y la app de Claude abiertos, y sesiones de Haulmer y Vivo abiertas. Las claves y los códigos los ingresa siempre Mario
- WhatsApp evaluado y descartado por ahora: exige la API de WhatsApp Business de Meta
- **v01.01.02:** primera ejecución automática completa (28 de diciembre): lectura, cierre, aprobación, ingreso en Vivo y comprobación. La sesión de Vivo caduca en menos de 2 horas, así que Mario ingresa el código cada noche en el Mac
- **v01.02.01:** reportes mensuales en Excel, `Vivo_AAAA_MM.xlsx` y `FACORE_AAAA_MM.xlsx`, guardados en la carpeta Reportes de OneDrive y actualizados cada noche. Script `reportes/generar_reportes.py` en los archivos del proyecto de Claude
- **v01.02.02:** se omiten las transacciones de menos de $500 en la carga, el cierre y los reportes (script v01.01.02)
- **v01.02.03 (2026-12-29):** la rutina se separa en dos tareas independientes: cierre, correo y Excel a las 22:00 (sin aprobación) y carga en Vivo a las 22:10 (con ingreso y aprobación de Mario)
- **v01.03.01 (2026-12-29):** nuevo Libro de Ventas mensual de VLT en Excel (fecha, venta neta, venta con IVA, cantidad y totales), cuadrado con el portal de Vivo
- **v01.03.02 (2026-12-29):** el Libro de Ventas se actualiza cada noche y se envía adjunto al correo del cierre del último día de cada mes
- **v01.03.03 (2026-12-29):** el cierre diario agrega una columna de ventas en efectivo por punto de venta, leída de Haulmer > Informes > Ventas
- **v01.03.04 (2026-12-29):** el correo del cierre se envía también a un segundo destinatario, solo informativo
- **v01.04.01 (2026-12-29):** las ventas en efectivo (Haulmer > Ventas > filtro Venta Efectivo) se suman a la carga en Vivo, al cierre, a los Excel mensuales y al Libro de Ventas
- **v01.04.02 (2026-12-31):** el correo del cierre va siempre sin adjuntos (con adjunto se veía ilegible en el iPhone) y el Libro de Ventas de fin de mes sale en un correo aparte; si Haulmer falla al generar el archivo del mes, se pide solo el día y se une al anterior. Primer cierre de mes completo en Vivo: libro subido y período cerrado, con aprobación
- Pendiente: definir la localidad de Volante 01, 02 y 03

---

## Notas Simulaciones (2026-12-24)

- Simulaciones en video vertical (1080x1920) para Reels de Instagram. Lista de 50 ideas en el chat del proyecto "Simulaciones" de Claude; van 8
- **Motor de combustión de 4 tiempos v01.01.01:** MP4 de 26,6 s con sonido sintetizado. Video y código en la carpeta `motor-4-tiempos/` de los archivos del proyecto
- **Motor eléctrico v01.01.01** (corriente continua con escobillas): MP4 de 36 s sin sonido, con portada. Video y código en la carpeta `motor-electrico/` de los archivos del proyecto
- **Seis simulaciones nuevas, todas v01.01.01**, en MP4 con sonido y con el video y el código en su carpeta de los archivos del proyecto:
  - Cerradura de cilindro: 36 s, `cerradura-cilindro/`
  - Central hidroeléctrica: 48 s, `central-hidroelectrica/`
  - Péndulo doble: 26,7 s, `pendulo-doble/`
  - Órbitas y velocidad de escape: 43 s, `orbitas-escape/`
  - Corazón bombeando: 32 s, `corazon/`
  - Interés compuesto: 33 s, `interes-compuesto/`
- Pendiente: que Mario revise los videos y su audio antes de publicarlos

---

## Notas qre-clau (2026-12-16)

- Versión normalizada a vVV.RR.MM: `frontend/src/version.js` pasa de `01.13.001` a `01.13.02`; se muestra en la pantalla de login
- [PR #1](https://github.com/Macora01/qre-clau/pull/1) cerrado sin fusionar: el formato vVV.RR.MM llegó a main dentro del PR #4. Deploy manual en Coolify
- **v01.13.03 fusionada en main ([PR #2](https://github.com/Macora01/qre-clau/pull/2)):** lector más robusto. Corrige que los escaneos con cámara ignoraran cambios de cantidad/categoría/ubicación hechos tras abrir la cámara, y que el escáner quedara pausado sin salida si el servidor rechazaba un código. Sesión expirada guarda el código en la cola local. Mensajes de cámara específicos con botón "Reintentar cámara"; QR abre la cámara trasera directo con cuadro cuadrado.
- **v01.13.04 fusionada en main ([PR #3](https://github.com/Macora01/qre-clau/pull/3)):** guardar y eliminar archivos en lote en "Archivos CSV". Casilla por archivo y "Seleccionar todos", descarga de los seleccionados en un ZIP de CSV o de XLSX, y "Eliminar seleccionados" con doble confirmación (solo borra los ya descargados). Parte de la rama del PR #2: fusionarlo trae también #1 y #2 sin conflictos
- **v01.14.01 fusionada en main ([PR #4](https://github.com/Macora01/qre-clau/pull/4)):** enviar y dar formato en "Archivos CSV". Botón "Enviar" por archivo y para seleccionados: elegir, reordenar y renombrar columnas (más fecha y hora separadas), fila de títulos y separador CSV; se guarda como plantilla. Compartir nativo en el teléfono (WhatsApp, Gmail…) con el archivo adjunto, WhatsApp vía wa.me en el computador, y correo con adjunto si se configuran las variables `SMTP_*` en Coolify (si no, abre el programa de correo). Apilado sobre el PR #3: fusionarlo trae #1, #2 y #3
- **v01.14.01 desplegada (2026-12-16):** redeploy manual en Coolify (panel ahora en coolify.facore.cl, proyecto qre-clau > production), commit 30851ae, login muestra v01.14.01
- **Correo directo activo (2026-12-16):** la app envía los archivos con adjunto desde `QRC <qr@facore.cl>` vía Stalwart (`mail.facore.cl`, puerto **465** SSL; el 587 no está abierto). Variables `SMTP_*` en Coolify; la contraseña la cargó Mario. Prueba enviada y login SMTP verificado desde el contenedor
- Ideas pendientes (no implementadas): linterna en la cámara, pausar la cámara al cambiar de pestaña, aviso visual de duplicado antes de guardar

---

## Notas ProGesVen v2 (2026-10-17)

- BD PostgreSQL recreada en Coolify (host: `seyef4iwtgxtobwevyhfgvsp`)
- Datos migrados: 188 productos, 19 ubicaciones, 107 ventas históricas, 11 bazares, 10 puntos de venta
- Ventas recientes (posteriores a oct-2025) perdidas con contenedor v1 — pendiente consulta a Hostinger
- Dominio `ventas.facore.cl` apunta a v2 ✅
- **Skill `reporte-ventas-bi` publicada (2026-10-17, v01.03.04):** genera el informe de ventas en PDF (3 páginas, lenguaje simple) desde el xlsx de reporte de ventas (hojas Resumen, Por período, Detalle). Preparada para los 8 puntos de venta y el consolidado (probada solo con Pueblo del Inglés). Pie "Ventas SIGLA AAAA-MM-DD" y "Pág. N de M". Siglas: VLT (Vivo Los Trapenses), SDG (Santo Domingo), PDI (Pueblo del Inglés), CDO (Concept Dominicos), CLI (Concept Linderos), CAL (Concept Aldea), CML (Concept Mil Estilos), CAM (Concept Campera); BI = consolidado
- Dónde está: repo ProGesVen, rama `v2`, carpeta `.claude/skills/reporte-ventas-bi/` (SKILL.md, scripts/analizar.py, scripts/render_pdf.sh, plantilla/). Entró por los PR #1, #2 y #3, sin tocar la app. No requiere deploy: el deploy en Coolify es manual y la versión v01.03.04 solo se verá en el pie de la app cuando se despliegue
- Cómo se usa: subir el xlsx y decir punto de venta y período. Las correcciones de costo se pasan con `--costo PREFIJO=VALOR`. En la app de escritorio de Claude se carga en Configuración, Skills, Agregar (zip); la app exige nombre en minúsculas con guiones y descripción sin signos `<` ni `>`
- Datos del reporte a tener en cuenta: el costo queda fijado al momento de la venta (si se corrige en la BD, como pasó con `BI6561`, las ventas ya registradas conservan el valor anterior); un descuento por compra de varias prendas se registra completo en una sola línea
- Origen del xlsx por confirmar: trae costo, margen y temporada (PV-2627), campos que ProGesVen no maneja (su `models.py` no tiene costos). Posible origen: facore-inventory; si es así, conviene mover la skill a ese repo
- Pendiente: probar un informe real en la app de escritorio (el PDF necesita Chrome o Chromium; si no hay, la skill entrega el HTML para guardarlo como PDF) y confirmar el origen del xlsx

---

## Notas SII Extractor (2026-10-09)

- Acceso restringido por usuario (rol `propietario`) implementado el 2026-09-04
- Clave del usuario `mario` reseteada (las claves son hash bcrypt en `frontend/auth_config.yaml`; no se recuperan, solo se resetean). Guardarla en el gestor de claves
- Pin `pyarrow==25.0.1` en `frontend/requirements.txt`: `pyarrow 26.0.0` (publicado el 2026-10-09) rompía el login de `streamlit 1.35.0` al reconstruir la imagen. Las dependencias transitivas siguen sin fijar
- La base PostgreSQL (`xe4yydacmt34t6t1sn4411z8`) estaba detenida en Coolify: la API daba 500 y el frontend mostraba "Error conectando a la API". Se inició de nuevo; el volumen de datos se había conservado. Causa de la detención: desconocida
- Deploy del frontend (`e3t5e592xt26526v8gt3elnp`): manual en https://coolify.facore.cloud
- Cron mensual del Mac (launchd, día 6) fallaba en silencio desde agosto: usaba `/usr/bin/python3` (3.9, sin Playwright). Corregido en v01.02.04: `run_mensual.sh` elige el primer Python que tenga Playwright. Agosto y septiembre 2026 de Boa Ideia cargados a mano
- Prueba exitosa del extractor en el VPS: el SII acepta el ingreso desde el servidor (Chrome en contenedor `mcr.microsoft.com/playwright/python:v1.60.0-noble` + Xvfb). Base para un worker en Coolify que actualice datos desde la app sin depender del Mac
- **v02.01.01 publicada (2026-10-09):** interfaz rediseñada (Streamlit 1.65, tema sobrio, navegación nueva, Inicio/Consultas/Facturas), dependencias fijadas, y actualización de datos desde la app con un worker en el servidor (`sii-worker`, Coolify `ndti7fh34s5wr7xv4xpmdifp`) que además hace la mensual del día 6. Verificado con septiembre 2026 de Boa Ideia y María Cecilia
- Seguridad: `/facturas/*` respondía sin API key; corregido y desplegado (v01.02.05). Coolify clona el repo privado con la GitHub App `gith-macora01` en las tres apps
- **v02.02.01 publicada (2026-10-09):** fase 3 — usuarios en la base de datos (migrados con sus mismas claves), Mi cuenta (cada uno cambia su contraseña) y Administración rediseñada. Llave de la cookie rotada (COOKIE_KEY en Coolify). La API filtra el período con año y mes juntos
- **v02.02.02 publicada (2026-10-10):** API_KEY y clave de PostgreSQL rotadas (`ops/rotar_llaves.py`, lo corre Mario), sin secretos en el código, `auth_config.yaml` eliminado, errores 500 sin traceback. Verificado: llave vieja 401, API y base ok
- Análisis de monetización (ver manual): multiusuario en una sola instancia, VPS aparte para clientes de pago, validar con 3–5 pilotos antes de construir
- **Respaldos (2026-10-11):** la base no tenía ninguno; ahora diario 03:00 en Coolify (7 locales, verificado). Falta copia fuera del VPS
- Pendiente: copia externa de respaldos, alertas Discord del worker (necesita el webhook), desactivar el cron del Mac tras la mensual de noviembre

---

*Última actualización: 2027-01-01*
