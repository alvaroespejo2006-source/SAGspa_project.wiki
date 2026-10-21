# 📜 Historial de Commits

- [Sprint 6 — Inventario y ventas (HU-021 a HU-023)](#️-sprint-6--inventario-y-ventas)
- [Sprint 5 — Panel del staff (HU-017 a HU-020)](#️-sprint-5--panel-del-staff)
- [Sprint 4 — Catálogos y tienda (HU-013 a HU-016)](#️-sprint-4--catálogos-y-tienda)
- [Sprint 3 — Semáforo y mascotas (HU-009 a HU-012)](#️-sprint-3--semáforo-y-mascotas)
- [Sprint 2 — Autenticación, parte 2 (HU-005 a HU-008)](#️-sprint-2--autenticación-parte-2)
- [Sprint 1 — Autenticación (HU-001 a HU-004)](#-historial-de-commits--sprint-1-autenticación)

---

# 🗓️ Sprint 6 — Inventario y ventas

Parte de `71a5b59` (cierre del Sprint 5). Cada HU se integró a `develop` al terminar. Sin conflictos.

## 🌳 Grafo

```text
*   a658336 Merge 'fix/timeout-tests-frontend'        ← Duvan Doncel (1)
*   dc37fc7 Merge 'feature/HU-023-venta-manual'       ← Juan Rodriguez (5)
*   a5c4b28 Merge 'feature/HU-022-reporte-ventas'     ← Yesid Valencia (5)
*   749e209 Merge 'feature/HU-021-pedidos-proveedor'  ← Alvaro Espejo (5)
* 71a5b59 Merge 'feature/HU-020-gestion-proveedores' ← inicio del Sprint 6
```

## 👤 Alvaro Espejo — HU-021 Pedidos a Proveedor

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `0e30ead` | 2026-10-20 21:13 | fix(be): recibir el pedido a proveedor de forma atómica, fecha de Colombia y proveedor activo (HU-021, CA-021.3) | +61 −19 |
| `b268bdd` | 2026-10-20 21:15 | fix(fe): validar el pedido a proveedor, solo proveedores activos y confirmación al recibir (HU-021) | +117 −28 |
| `bdde672` | 2026-10-20 21:16 | test(be): pruebas de aceptación de los pedidos a proveedor, incluidas recepciones simultáneas (HU-021) | +135 |
| `5f7b98f` | 2026-10-20 21:18 | test(fe): pruebas de los pedidos a proveedor del staff (HU-021) | +114 |
| `cd0ce1f` | 2026-10-20 21:18 | docs(HU-021): recepción atómica, proveedor activo, fecha de Colombia y validaciones | +13 −4 |

## 👤 Yesid Valencia — HU-022 Reporte de Ventas

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `c8ce964` | 2026-10-20 21:19 | fix(be): el reporte de ventas usa los días de Colombia y cuenta cada pedido el día en que se pagó (HU-022, CA-022.1) | +56 −9 |
| `a126536` | 2026-10-20 21:20 | fix(fe): reporte de ventas con la fecha local, consulta al abrir, rango validado y desglose app/mostrador (HU-022) | +59 −11 |
| `2c4ad18` | 2026-10-20 21:24 | test(be): pruebas de aceptación del reporte de ventas, incluidos los días de Colombia (HU-022) | +148 |
| `76f202f` | 2026-10-20 21:25 | test(fe): pruebas del reporte de ventas del staff (HU-022) | +82 |
| `e02d317` | 2026-10-20 21:25 | docs(HU-022): días de Colombia, pedidos por fecha de pago, desglose app/mostrador y rango validado | +14 −4 |

## 👤 Juan Rodriguez — HU-023 Registro de Venta Manual

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `5e7ee12` | 2026-10-20 21:26 | fix(be): descontar el stock de forma atómica en la venta de mostrador y nombrar el producto (HU-023, CA-023.3) | +48 −17 |
| `35ca8d0` | 2026-10-20 21:27 | fix(fe): venta de mostrador con mensaje de total y comprador, aviso de búsqueda y stock recargado si algo se agotó (HU-023) | +86 −21 |
| `c9835ac` | 2026-10-20 21:29 | test(be): pruebas de aceptación de la venta de mostrador, incluidas ventas simultáneas (HU-023) | +142 |
| `85d89ea` | 2026-10-20 21:31 | test(fe): pruebas de la venta de mostrador (HU-023) | +119 |
| `f0b1928` | 2026-10-20 21:31 | docs(HU-023): descuento atómico del stock, mensajes de producto agotado y comprador opcional | +11 −3 |

## 🧹 Duvan Doncel — `fix/timeout-tests-frontend`

| Hash | Fecha | Mensaje |
| ---- | ----- | ------- |
| `255ff8a` | 2026-10-20 21:37 | fix(fe): tiempo máximo de 15 s por test, igual que el backend |

## 📊 Resumen por tipo de commit — Sprint 6

| Tipo | Cantidad | Uso |
| ---- | -------- | --- |
| `fix` | 7 | Corrección de bugs (incluye el de tiempos de test) |
| `test` | 6 | Pruebas automáticas (3 backend + 3 frontend) |
| `docs` | 3 | HU y RF |
| **Total** | **16** | + 4 merges |

---

# 🗓️ Sprint 5 — Panel del staff

Parte de `d012efe` (cierre del Sprint 4). Cada HU se integró a `develop` al terminar y la siguiente salió de ahí. Sin conflictos.

## 🌳 Grafo

```text
*   71a5b59 Merge 'feature/HU-020-gestion-proveedores'  ← Duvan Doncel (6)
*   27ea899 Merge 'feature/HU-019-gestion-pedidos'      ← Juan Rodriguez (6)
*   0b5a8ee Merge 'feature/HU-018-revision-sintomas'    ← Yesid Valencia (5)
*   9fe640a Merge 'feature/HU-017-agenda-citas'         ← Alvaro Espejo (5)
* d012efe Merge 'feature/HU-016-carrito-pedido'        ← inicio del Sprint 5
```

## 👤 Alvaro Espejo — HU-017 Agenda del Día

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `0fc20da` | 2026-10-19 21:37 | fix(be): la agenda de "hoy" usa la fecha de Colombia y el mensaje de estado final está en español (HU-017, CA-017.1) | +11 −3 |
| `3c5add4` | 2026-10-19 21:38 | fix(fe): agenda con la fecha local, botones para cambiar de día, "Atendida" y confirmación al cancelar (HU-017) | +95 −16 |
| `6056290` | 2026-10-19 21:40 | test(be): pruebas de aceptación de la agenda del día (HU-017) | +141 |
| `93930e9` | 2026-10-19 21:41 | test(fe): pruebas de la agenda del día del staff (HU-017) | +100 |
| `9c3a87e` | 2026-10-19 21:41 | docs(HU-017): fecha de Colombia, botones de día, "Atendida" y estados finales | +11 −5 |

## 👤 Yesid Valencia — HU-018 Revisar Reportes de Síntomas

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `8ba672e` | 2026-10-19 21:42 | fix(be): recomendación de solo espacios rechazada y revisión atómica del reporte (HU-018, CA-018.2, CA-018.3) | +24 −9 |
| `9981718` | 2026-10-19 21:43 | fix(fe): error debajo de cada reporte, mensaje al enviar la recomendación y fecha del reporte (HU-018) | +59 −13 |
| `6ff5215` | 2026-10-19 21:44 | test(be): pruebas de aceptación de la revisión de síntomas, incluida la revisión simultánea (HU-018) | +129 |
| `92ff296` | 2026-10-19 21:46 | test(fe): pruebas de la bandeja de reportes de síntomas del staff (HU-018) | +111 |
| `bf8e323` | 2026-10-19 21:46 | docs(HU-018): recomendación sin espacios, revisión atómica, mensajes y ruta real del endpoint | +11 −5 |

## 👤 Juan Rodriguez — HU-019 Gestión de Pedidos

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `287cf95` | 2026-10-19 21:47 | fix(be): cerrar el pedido de forma atómica para no devolver el stock dos veces (HU-019, CA-019.3) | +19 −11 |
| `7b04f7c` | 2026-10-19 21:47 | feat(be): listar los pedidos del staff por estado con ?status= (HU-019, CA-019.1) | +24 −6 |
| `4ec0f5a` | 2026-10-19 21:48 | feat(fe): pedidos del staff por estado, fecha del pedido y confirmación al cancelar (HU-019) | +136 −43 |
| `145f9ef` | 2026-10-19 21:51 | test(be): pruebas de aceptación de la gestión de pedidos, incluidas cancelaciones simultáneas (HU-019) | +118 |
| `d65dc74` | 2026-10-19 21:53 | test(fe): pruebas de los pedidos del staff por estado (HU-019) | +87 |
| `aa8bf3c` | 2026-10-19 21:53 | docs(HU-019): pedidos por estado, cierre atómico, mensajes y ruta real del endpoint | +13 −6 |

## 👤 Duvan Doncel — HU-020 Gestión de Proveedores

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `2fa2a4e` | 2026-10-19 21:55 | fix(be): validaciones del proveedor en español, correo y teléfono normalizados y campos que se pueden borrar (HU-020, CA-020.1, CA-020.2) | +51 −11 |
| `303656b` | 2026-10-19 21:55 | feat(be): al eliminar un proveedor, la respuesta dice si se borró o se desactivó (HU-020, CA-020.3) | +8 −1 |
| `396461b` | 2026-10-19 21:56 | feat(fe): editar proveedores, validaciones y confirmación al eliminar (HU-020, CA-020.2) | +146 −33 |
| `fdcf7e5` | 2026-10-19 21:57 | test(be): pruebas de aceptación de la gestión de proveedores (HU-020) | +129 |
| `2e15884` | 2026-10-19 21:58 | test(fe): pruebas de crear, editar y eliminar proveedores (HU-020) | +92 |
| `5dcb984` | 2026-10-19 21:58 | docs(HU-020): edición desde la pantalla, formato de teléfono y correo, campos que se borran y mensaje al eliminar | +11 −4 |

## 📊 Resumen por tipo de commit — Sprint 5

| Tipo | Cantidad | Uso |
| ---- | -------- | --- |
| `feat` | 4 | Funcionalidad nueva |
| `fix` | 6 | Corrección de bugs |
| `test` | 8 | Pruebas automáticas (4 backend + 4 frontend) |
| `docs` | 4 | HU y RF |
| **Total** | **22** | + 4 merges |

---

# 🗓️ Sprint 4 — Catálogos y tienda

Parte de `36a76ff` (cierre del Sprint 3). **Cambio de flujo:** cada HU se integró a `develop` apenas terminó y la siguiente rama salió del `develop` actualizado, porque HU-015 y HU-016 editan la misma pantalla (`ShopPage.tsx`). No hubo conflictos.

## 🌳 Grafo

```text
*   d012efe Merge 'feature/HU-016-carrito-pedido'      ← Duvan Doncel (5)
*   2051160 Merge 'feature/HU-015-catalogo-productos'  ← Juan Rodriguez (7)
*   2f72493 Merge 'feature/HU-014-catalogo-servicios'  ← Yesid Valencia (6)
*   dd458cd Merge 'feature/HU-013-listado-mascotas'    ← Alvaro Espejo (5)
*   a68478a Merge 'fix/estilo-pruebas-sprint3'          ← Duvan Doncel (2)
* 36a76ff Merge 'feature/HU-012-registro-mascota'      ← inicio del Sprint 4
```

## 🧹 Duvan Doncel — `fix/estilo-pruebas-sprint3`

| Hash | Fecha | Mensaje |
| ---- | ----- | ------- |
| `446dc7c` | 2026-10-19 20:59 | style(be): comillas simples y ancho de 100 en las pruebas de HU-010 a HU-012 |
| `b419dd4` | 2026-10-19 20:59 | chore(be): misma configuración de Prettier que el frontend |

## 👤 Alvaro Espejo — HU-013 Listado de Mascotas

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `67f63b6` | 2026-10-19 20:55 | fix(be): un id mal formado en la URL responde 404 en vez de 500 (HU-013) | +53 −9 |
| `3de35a7` | 2026-10-19 20:56 | feat(fe): sección "Mis mascotas" en el inicio del cliente (HU-013) | +32 |
| `c53efe9` | 2026-10-19 21:01 | test(be): pruebas de aceptación del listado de mascotas y de ids mal formados (HU-013) | +81 |
| `5871e82` | 2026-10-19 21:01 | test(fe): pruebas de "Mis mascotas" en el inicio del cliente (HU-013) | +48 |
| `4460cbe` | 2026-10-19 21:01 | docs(HU-013): sección "Mis mascotas" (CA-013.3) e ids mal formados responden 404 | +11 −1 |

## 👤 Yesid Valencia — HU-014 Catálogo de Servicios

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `f70b2ea` | 2026-10-19 21:02 | fix(be): validaciones del servicio en español, nombre sin espacios y topes de precio y duración (HU-014, CA-014.1) | +32 −9 |
| `1f8af32` | 2026-10-19 21:02 | feat(be): al eliminar un servicio, la respuesta dice si se borró o se desactivó (HU-014, CA-014.3) | +10 −1 |
| `cb61069` | 2026-10-19 21:04 | feat(fe): editar servicios (precio incluido), validaciones y confirmación al eliminar (HU-014, CA-014.2) | +132 −28 |
| `211f104` | 2026-10-19 21:05 | test(be): pruebas de aceptación del catálogo de servicios (HU-014) | +167 |
| `1556068` | 2026-10-19 21:06 | test(fe): pruebas de crear, editar y eliminar servicios desde el staff (HU-014) | +100 |
| `27e2aa4` | 2026-10-19 21:06 | docs(HU-014): edición desde la pantalla, topes de precio y duración, y mensaje al eliminar | +11 −4 |

## 👤 Juan Rodriguez — HU-015 Catálogo de Productos

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `9e00c24` | 2026-10-19 21:07 | fix(be): validaciones del producto en español, nombre sin espacios y topes de precio y stock (HU-015, CA-015.3) | +39 −11 |
| `465109a` | 2026-10-19 21:07 | feat(be): al eliminar un producto, la respuesta dice si se borró o se desactivó (HU-015, CA-015.3) | +8 −1 |
| `bb93b2e` | 2026-10-19 21:09 | feat(fe): editar productos (precio y stock), validaciones y confirmación al eliminar (HU-015, CA-015.3) | +138 −31 |
| `a7e289c` | 2026-10-19 21:09 | fix(fe): la tienda muestra la categoría y marca "Agotado" los productos sin stock (HU-015, CA-015.1, CA-015.2) | +23 −5 |
| `8b5e7a4` | 2026-10-19 21:11 | test(be): pruebas de aceptación del catálogo de productos (HU-015) | +143 |
| `4755534` | 2026-10-19 21:11 | test(fe): pruebas del catálogo de productos en la tienda y en el staff (HU-015) | +108 |
| `3a4819e` | 2026-10-19 21:12 | docs(HU-015): edición de precio y stock, "Agotado", topes y mensaje al eliminar | +14 −7 |

## 👤 Duvan Doncel — HU-016 Carrito y Pedido

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `5db091e` | 2026-10-19 21:13 | fix(be): descontar el stock de forma atómica al confirmar un pedido y nombrar el producto agotado (HU-016, CA-016.4) | +49 −17 |
| `f387c45` | 2026-10-19 21:14 | feat(fe): botón "Agregar al carrito", carrito con subtotales y aviso de producto agotado al confirmar (HU-016) | +168 −57 |
| `239a641` | 2026-10-19 21:18 | test(be): pruebas de aceptación del carrito y el pedido, incluida la compra simultánea de la última unidad (HU-016) | +161 |
| `5943850` | 2026-10-19 21:19 | test(fe): pruebas del carrito, la confirmación del pedido y "Mis pedidos" (HU-016) | +146 −1 |
| `c0df5d6` | 2026-10-19 21:19 | docs(HU-016): descuento atómico del stock, mensajes de producto agotado, carrito con subtotales y topes | +15 −5 |

## 📊 Resumen por tipo de commit — Sprint 4

| Tipo | Cantidad | Uso |
| ---- | -------- | --- |
| `feat` | 6 | Funcionalidad nueva |
| `fix` | 5 | Corrección de bugs |
| `test` | 8 | Pruebas automáticas (4 backend + 4 frontend) |
| `docs` | 4 | HU y RF |
| `style` / `chore` | 2 | Formato y configuración de Prettier |
| **Total** | **25** | + 6 merges |

---

# 🗓️ Sprint 3 — Semáforo y mascotas

Todos los commits parten de `f866831` (estado de `develop` al cerrar el Sprint 2). Una rama `feature/...` por HU y merge `--no-ff` a `develop`. **Sin conflictos al integrar.**

## 🌳 Grafo

```text
*   36a76ff Merge 'feature/HU-012-registro-mascota' into develop
|\
| * aad6e0d docs(HU-012) …                      ← Duvan Doncel
| * … (5 commits)
* |   36786e1 Merge 'feature/HU-011-emergencia' into develop
|\ \
| * | f39a463 docs(HU-011) …                    ← Juan Rodriguez
| * | … (6 commits)
* |   9156afd Merge 'feature/HU-010-reporte-sintoma' into develop
|\ \
| * | e594c2b docs(HU-010) …                    ← Yesid Valencia
| * | … (6 commits)
* |   70b13aa Merge 'feature/HU-009-cita-grooming' into develop
|\ \
| * | ac8f402 docs(HU-009) …                    ← Alvaro Espejo
| * | … (8 commits)
|/ /
* f866831 Merge 'fix/timeout-tests-bcrypt'  ← inicio del Sprint 3
```

## 👤 Alvaro Espejo — HU-009 Agendar Cita de Grooming

Autor: `Alvaro Enrique <alvaroespejo2006@gmail.com>` · Rama: `feature/HU-009-cita-grooming`

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `c55d3c1` | 2026-10-19 20:00 | fix(fe): mostrar los mensajes de validación del backend en vez del JSON (HU-009) | +18 −1 |
| `b308a27` | 2026-10-19 20:01 | fix(be): la fecha mínima de la cita se calcula con la hora de Colombia, no UTC (HU-009, CA-009.3) | +39 −6 |
| `7ef4ed9` | 2026-10-19 20:02 | feat(be): "Mis citas" incluye el nombre de la mascota y del servicio (HU-009, CA-009.6) | +24 −4 |
| `bcdd789` | 2026-10-19 20:05 | fix(fe): validaciones con los mensajes de la HU, fecha local, cita "pendiente" y aviso sin mascotas al agendar (HU-009) | +200 −126 |
| `e9fb08f` | 2026-10-19 20:06 | fix(fe): un error al cargar las mascotas no se muestra como "no tienes mascotas" (HU-009, CA-009.2b) | +13 −1 |
| `0c05b65` | 2026-10-19 20:08 | test(be): pruebas de aceptación de agendar cita de grooming (HU-009) | +171 |
| `b5fb262` | 2026-10-19 20:11 | test(fe): pruebas del semáforo, de agendar cita y de los mensajes de validación (HU-009) | +251 |
| `ac8f402` | 2026-10-19 20:11 | docs(HU-009): zona horaria del negocio, códigos 400 de fecha y hora, mensajes reales y "Mis citas" con nombres | +26 −9 |

## 👤 Yesid Valencia — HU-010 Reportar Síntoma Leve

Autor: `Yesid Valencia <ysvalenciarejercito@gmail.com>` · Rama: `feature/HU-010-reporte-sintoma`

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `a6e8db4` | 2026-10-19 20:12 | fix(be): el síntoma de solo espacios ya no pasa y mensajes de validación en español (HU-010, CA-010.2) | +22 −4 |
| `74a6480` | 2026-10-19 20:14 | feat(be): "Mis reportes" incluye el nombre de la mascota (HU-010, CA-010.4) | +23 −5 |
| `7e32d02` | 2026-10-19 20:15 | fix(fe): validar el reporte de síntoma, aviso sin mascotas y estado de la recomendación (HU-010) | +122 −59 |
| `5191ee7` | 2026-10-19 20:18 | test(be): pruebas de aceptación del reporte de síntoma leve (HU-010) | +176 |
| `3e5a476` | 2026-10-19 20:19 | test(fe): pruebas del reporte de síntoma leve y "Mis reportes" (HU-010) | +108 |
| `e594c2b` | 2026-10-19 20:19 | docs(HU-010): reglas del síntoma y los días, mensajes reales y recomendación pendiente | +13 −5 |

## 👤 Juan Rodriguez — HU-011 Emergencia: Veterinarias Cercanas

Autor: `Juan Rodriguez <wikimrpikels@gmail.com>` · Rama: `feature/HU-011-emergencia`

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `f88281b` | 2026-10-19 20:20 | feat(be): tipo de cada número de emergencia y exigir clínica 24 h y línea de emergencias (HU-011, CA-011.3) | +58 −10 |
| `46280b9` | 2026-10-19 20:22 | feat(fe): pantalla "Configurar emergencia" para el staff (HU-011, CA-011.4) | +264 −2 |
| `b5fbe5e` | 2026-10-19 20:23 | fix(fe): la pantalla de emergencia funciona sin conexión y sin clave de mapas, con los números por tipo (HU-011, CA-011.1 a CA-011.3) | +78 −25 |
| `2c55273` | 2026-10-19 20:25 | test(be): pruebas de aceptación de la información de emergencia (HU-011) | +140 |
| `b2a94b6` | 2026-10-19 20:25 | test(fe): pruebas de la pantalla de emergencia y de su configuración (HU-011) | +124 |
| `f39a463` | 2026-10-19 20:26 | docs(HU-011): tipos de número, pantalla de configuración, mapa sin clave y aviso para el despliegue | +36 −8 |

## 👤 Duvan Doncel — HU-012 Registro de Mascota

Autor: `Duvan-Doncel <valentinapaiba1227@gmail.com>` · Rama: `feature/HU-012-registro-mascota`

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `e5c86ac` | 2026-10-19 20:27 | fix(be): nombre de mascota de solo espacios, sexo macho/hembra y mensajes en español (HU-012, CA-012.1) | +37 −5 |
| `40d6e6d` | 2026-10-19 20:28 | fix(fe): validar el formulario de mascota, sexo como lista y errores de carga del listado (HU-012) | +64 −12 |
| `a56e276` | 2026-10-19 20:29 | test(be): pruebas de aceptación del registro de mascota (HU-012) | +171 |
| `b8a9f18` | 2026-10-19 20:30 | test(fe): pruebas del registro de mascota desde el panel de staff (HU-012) | +125 |
| `aad6e0d` | 2026-10-19 20:30 | docs(HU-012): nombre sin espacios, sexo macho/hembra, rango de edad y listado del cliente | +11 −4 |

## 🔀 Merges a `develop` — Sprint 3

| Hash | Rama |
| ---- | ---- |
| `70b13aa` | HU-009 |
| `9156afd` | HU-010 |
| `36786e1` | HU-011 |
| `36a76ff` | HU-012 |

## 📊 Resumen por tipo de commit — Sprint 3

| Tipo | Cantidad | Uso |
| ---- | -------- | --- |
| `feat` | 4 | Funcionalidad nueva |
| `fix` | 9 | Corrección de bugs |
| `test` | 8 | Pruebas automáticas (4 backend + 4 frontend) |
| `docs` | 4 | HU y RF |
| **Total** | **25** | + 4 merges |

---

# 🗓️ Sprint 2 — Autenticación, parte 2

Todos los commits parten de `8230595` (merge de HU-004, estado de `develop` al iniciar el sprint). Mismo flujo que el Sprint 1: una rama `feature/...` por HU, merge `--no-ff` a `develop`.

## 🌳 Grafo

```text
*   f866831 Merge 'fix/timeout-tests-bcrypt' into develop
|\
| * dfaf257 fix(be): tiempo máximo de 15 s por test …   ← Duvan Doncel
|/
*   f69767a Merge 'feature/HU-008-creacion-cuenta-staff' into develop   (conflicto en api-endpoints.md)
|\
| * 5a89f8c docs(HU-008) …                      ← Duvan Doncel
| * … (7 commits)
* |   07149bf Merge 'feature/HU-007-perfil-usuario' into develop
|\ \
| * | f5affc7 docs(HU-007) …                    ← Juan Rodriguez
| * | … (7 commits)
* |   0863a3e Merge 'feature/HU-006-renovacion-sesion' into develop   (conflicto en LoginPage.tsx)
|\ \
| * | 27bded8 docs(HU-006) …                    ← Yesid Valencia
| * | … (6 commits)
* |   1549f56 Merge 'feature/HU-005-recuperacion-password' into develop
|\ \
| * | 2da642c docs(HU-005) …                    ← Alvaro Espejo
| * | … (8 commits)
|/ /
* 8230595 Merge 'feature/HU-004-cambio-password'  ← inicio del Sprint 2
```

### Conflictos al integrar

| Merge | Archivo | Causa | Resolución |
| ----- | ------- | ----- | ---------- |
| `0863a3e` (HU-006) | `fe/src/pages/LoginPage.tsx` | HU-005 y HU-006 agregan un aviso en el mismo lugar del login | Se dejaron los dos: mensaje de éxito (`state`) y sesión expirada (`?sesion=expirada`) |
| `f69767a` (HU-008) | `docs/referencia-tecnica/api-endpoints.md` | HU-007 y HU-008 editan la misma tabla de resumen | Se dejaron las filas de ambas |

---

## 👤 Alvaro Espejo — HU-005 Recuperación de Contraseña

Autor: `Alvaro Enrique <alvaroespejo2006@gmail.com>` · Rama: `feature/HU-005-recuperacion-password`

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `407c0ff` | 2026-10-19 18:53 | fix(be): normalizar el correo y usar el mensaje de la HU en forgot-password (HU-005, CA-005.1) | +5 −2 |
| `621d2b8` | 2026-10-19 18:54 | feat(be): diferenciar enlace de recuperación inválido, usado y expirado, y endpoint para validarlo (HU-005, CA-005.2) | +88 −19 |
| `b3355a5` | 2026-10-19 18:56 | feat(fe): revisar el enlace de recuperación al abrir /reset-password e indicar qué requisito falta (HU-005, CA-005.2) | +80 −14 |
| `2a85463` | 2026-10-19 18:58 | feat(fe): mostrar en el login el mensaje de contraseña restablecida (HU-005, CA-005.3) | +16 −1 |
| `c986c14` | 2026-10-19 18:58 | fix(fe): mensaje de la HU, validación del correo y aviso de límite de intentos en /forgot-password (HU-005, CA-005.1) | +22 −6 |
| `15e2663` | 2026-10-19 19:00 | test(be): pruebas de aceptación de la recuperación de contraseña (HU-005) | +147 |
| `7165101` | 2026-10-19 19:01 | test(fe): pruebas de la recuperación de contraseña (HU-005) | +139 |
| `2da642c` | 2026-10-19 19:02 | docs(HU-005): códigos de error del enlace, endpoint de validación y mensajes reales | +73 −19 |

## 👤 Yesid Valencia — HU-006 Renovación de Sesión

Autor: `Yesid Valencia <ysvalenciarejercito@gmail.com>` · Rama: `feature/HU-006-renovacion-sesion`

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `e5326f4` | 2026-10-19 19:04 | fix(be): límite propio para /auth/refresh, separado del de login (HU-006, CA-006.1) | +24 −1 |
| `7506680` | 2026-10-19 19:05 | fix(fe): cerrar la sesión solo cuando el backend rechaza el refresh token (HU-006, CA-006.2) | +31 −6 |
| `82d2f11` | 2026-10-19 19:06 | feat(fe): aviso de sesión expirada en el login (HU-006, CA-006.2) | +12 −1 |
| `8c5ec53` | 2026-10-19 19:09 | test(be): pruebas de aceptación de la renovación de sesión (HU-006) | +124 |
| `e7f6455` | 2026-10-19 19:10 | test(fe): pruebas del interceptor de renovación de sesión y del aviso en el login (HU-006) | +113 |
| `27bded8` | 2026-10-19 19:11 | docs(HU-006): límite propio del refresh, cierre de sesión solo por rechazo y límite conocido de la rotación | +39 −18 |

## 👤 Juan Rodriguez — HU-007 Perfil de Usuario

Autor: `Juan Rodriguez <wikimrpikels@gmail.com>` · Rama: `feature/HU-007-perfil-usuario`

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `cf704b0` | 2026-10-19 19:12 | fix(be): mensajes del middleware de autenticación en español y solo HS256 (HU-007, CA-007.2) | +9 −4 |
| `28bc71d` | 2026-10-19 19:12 | fix(be): /users/me responde 401 si la cuenta del token ya no existe (HU-007, CA-007.2) | +5 −2 |
| `00328a1` | 2026-10-19 19:13 | fix(fe): mostrar nombre, rol y correo en la cabecera, también en celular (HU-007, CA-007.1) | +18 −4 |
| `b8f298b` | 2026-10-19 19:14 | fix(fe): borrar la sesión al cargar el perfil solo si el token fue rechazado (HU-007, CA-007.2) | +10 −3 |
| `3711e0d` | 2026-10-19 19:15 | test(be): pruebas de aceptación del perfil de usuario (HU-007) | +135 |
| `90f20b1` | 2026-10-19 19:17 | test(fe): pruebas de la cabecera con los datos del usuario y de la carga del perfil (HU-007) | +110 |
| `f5affc7` | 2026-10-19 19:17 | docs(HU-007): mensajes de 401, cuenta eliminada, datos de la cabecera y respuesta real de /users/me | +40 −16 |

## 👤 Duvan Doncel — HU-008 Creación de Cuenta de Staff

Autor: `Duvan-Doncel <valentinapaiba1227@gmail.com>` · Rama: `feature/HU-008-creacion-cuenta-staff`

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `346537b` | 2026-10-19 19:18 | fix(be): mensaje del 403 en español y correo normalizado al crear staff (HU-008, CA-008.1) | +7 −2 |
| `66454fb` | 2026-10-19 19:19 | feat(be): listado de cuentas de staff en GET /api/v1/staff (HU-008, CA-008.4) | +46 −1 |
| `8053bdb` | 2026-10-19 19:20 | feat(fe): listado del equipo de staff en la pantalla de creación de cuentas (HU-008, CA-008.4) | +78 −4 |
| `26580a7` | 2026-10-19 19:21 | fix(fe): validar el formulario de staff y avisar que la cuenta nueva debe verificar su correo (HU-008, CA-008.2) | +57 −6 |
| `e6924b9` | 2026-10-19 19:23 | test(be): pruebas de aceptación de la creación y el listado de staff (HU-008) | +121 |
| `f19adfc` | 2026-10-19 19:24 | test(fe): pruebas de la pantalla de creación de staff y su listado (HU-008) | +115 |
| `5a89f8c` | 2026-10-19 19:24 | docs(HU-008): numeración CA-008, listado de staff, mensajes 403/409 y verificación del correo | +40 −12 |

Rama `fix/timeout-tests-bcrypt` (Scrum Master):

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `dfaf257` | 2026-10-19 19:40 | fix(be): tiempo máximo de 15 s por test para las pruebas con bcrypt | +6 |

## 🔀 Merges a `develop` — Sprint 2

| Hash | Rama |
| ---- | ---- |
| `1549f56` | HU-005 |
| `0863a3e` | HU-006 |
| `07149bf` | HU-007 |
| `f69767a` | HU-008 |
| `f866831` | `fix/timeout-tests-bcrypt` |

## 📊 Resumen por tipo de commit — Sprint 2

| Tipo | Cantidad | Uso |
| ---- | -------- | --- |
| `feat` | 6 | Funcionalidad nueva |
| `fix` | 11 | Corrección de bugs (incluye el fix de tiempos de test) |
| `test` | 8 | Pruebas automáticas (4 backend + 4 frontend) |
| `docs` | 4 | HU, RF y referencia técnica |
| **Total** | **29** | + 5 merges |

---

# 📜 Historial de Commits — Sprint 1 (Autenticación)

Todos los commits parten de `851616f` (estado de `develop` al iniciar el sprint). Cada HU se trabajó en su propia rama `feature/...` y se integró a `develop` con un merge `--no-ff`, para que en el historial quede visible qué entró con cada historia.

## 🌳 Grafo

```text
*   8230595 Merge 'feature/HU-004-cambio-password' into develop
|\
| * 9ea3f99 docs(HU-004) …                      ← Duvan Doncel
| * … (8 commits)
* |   3b8e829 Merge 'feature/HU-003-verificacion-email' into develop
|\ \
| * | e8d333e docs(HU-003) …                    ← Juan Rodriguez
| * | … (7 commits)
* |   daa8330 Merge 'feature/HU-002-inicio-sesion' into develop
|\ \
| * | 97d1b13 docs(HU-002) …                    ← Yesid Valencia
| * | … (6 commits)
* |   a02b80f Merge 'feature/HU-001-registro-cliente' into develop
|\ \
| * | abb4399 test(be) …                        ← Alvaro Espejo
| * | … (6 commits)
|/ /
* 851616f feat(main): update module design      ← inicio del sprint
```

```bash
# Ver el grafo real
git log --oneline --graph develop
# Commits de un integrante
git log --author="Yesid Valencia" --oneline
```

---

## 👤 Alvaro Espejo — HU-001 Registro de Cliente

Autor: `Alvaro Enrique <alvaroespejo2006@gmail.com>` · Rama: `feature/HU-001-registro-cliente`

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `4a9e57e` | 2026-10-16 00:50 | feat(auth): mensaje de teléfono obligatorio en el registro (HU-001, CA-001.2) | +11 −2 |
| `4057448` | 2026-10-16 00:50 | fix(fe): deshabilitar 'Crear cuenta' mientras se envía el registro (HU-001, CA-001.9) | +4 −1 |
| `f1639f4` | 2026-10-16 00:51 | feat(fe): indicar qué requisito de la contraseña falta (HU-001, CA-001.3) | +20 −2 |
| `aa706ed` | 2026-10-16 00:58 | test(fe): pruebas del formulario de registro (HU-001) | +142 |
| `e34a96c` | 2026-10-16 00:59 | docs(HU-001): estado, responsable y mensajes reales de la API | +29 −15 |
| `abb4399` | 2026-10-16 01:09 | test(be): pruebas de aceptación del registro de cliente (HU-001) | +107 |

## 👤 Yesid Valencia — HU-002 Inicio de Sesión

Autor: `Yesid Valencia <ysvalenciarejercito@gmail.com>` · Rama: `feature/HU-002-inicio-sesion`

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `0b5f31d` | 2026-10-16 01:11 | feat(fe): validar correo y contraseña antes de iniciar sesión (HU-002, CA-002.1) | +29 −1 |
| `58b2504` | 2026-10-16 01:12 | fix(be): mensaje del rate limit de auth en español y con formato estándar (HU-002, RN-027) | +5 −1 |
| `e0df865` | 2026-10-16 01:15 | fix(be): normalizar el correo antes de validarlo en el login (HU-002) | +3 −1 |
| `5d0cd2b` | 2026-10-16 01:15 | test(be): pruebas de aceptación del inicio de sesión (HU-002) | +145 |
| `ba150ef` | 2026-10-16 01:17 | test(fe): pruebas del formulario de inicio de sesión (HU-002) | +106 |
| `97d1b13` | 2026-10-16 01:17 | docs(HU-002): rutas reales /app y /staff, responsable y respuestas de la API | +40 −20 |

## 👤 Juan Rodriguez — HU-003 Verificación de Email

Autor: `Juan Rodriguez <wikimrpikels@gmail.com>` · Rama: `feature/HU-003-verificacion-email`

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `6059352` | 2026-10-16 01:21 | feat(be): diferenciar token inválido, usado y expirado al verificar el email (HU-003) | +22 −7 |
| `b5c1e66` | 2026-10-16 01:24 | feat(be): endpoint para reenviar el correo de verificación (HU-003) | +59 |
| `33e5ae6` | 2026-10-16 01:25 | fix(fe): evitar la doble verificación del token en /verify-email (HU-003) | +9 −2 |
| `45e499e` | 2026-10-16 01:26 | feat(fe): mensajes por tipo de error y reenvío del enlace en /verify-email (HU-003) | +111 −13 |
| `a4f6700` | 2026-10-16 01:28 | test(be): pruebas de aceptación de la verificación de email (HU-003) | +142 |
| `d0174d2` | 2026-10-16 01:29 | test(fe): pruebas de la página de verificación de email (HU-003) | +113 |
| `e8d333e` | 2026-10-16 01:29 | docs(HU-003): códigos de error por caso y endpoint de reenvío | +83 −11 |

## 👤 Duvan Doncel — HU-004 Cambio de Contraseña

Autor: `Duvan-Doncel <valentinapaiba1227@gmail.com>` · Rama: `feature/HU-004-cambio-password`

| Hash | Fecha | Mensaje | +/− |
| ---- | ----- | ------- | --- |
| `44337b9` | 2026-10-16 01:31 | fix(be): contraseña actual incorrecta responde 400 INVALID_CURRENT_PASSWORD (HU-004) | +14 −5 |
| `d534004` | 2026-10-16 01:32 | refactor(be): mismo mensaje que la HU cuando la nueva contraseña es igual a la actual (HU-004) | +1 −1 |
| `27bf6ed` | 2026-10-16 01:34 | feat(be): cerrar las demás sesiones al cambiar la contraseña (HU-004) | +45 −8 |
| `73967e6` | 2026-10-16 01:35 | feat(fe): guardar los tokens nuevos después de cambiar la contraseña (HU-004) | +7 −1 |
| `acd2620` | 2026-10-16 01:36 | fix(fe): orden de las validaciones de la nueva contraseña (HU-004) | +4 −2 |
| `609b5c2` | 2026-10-16 01:37 | test(be): pruebas de aceptación del cambio de contraseña (HU-004) | +138 |
| `2c0b006` | 2026-10-16 01:38 | test(fe): pruebas de la página de cambio de contraseña (HU-004) | +104 |
| `9ea3f99` | 2026-10-16 01:39 | docs(HU-004): 400 por contraseña actual incorrecta y cierre de sesiones | +55 −21 |

---

## 🔀 Merges a `develop`

| Hash | HU |
| ---- | -- |
| `a02b80f` | HU-001 |
| `daa8330` | HU-002 |
| `3b8e829` | HU-003 |
| `8230595` | HU-004 |

## 📊 Resumen por tipo de commit

| Tipo | Cantidad | Uso |
| ---- | -------- | --- |
| `feat` | 8 | Funcionalidad nueva |
| `fix` | 6 | Corrección de bugs |
| `refactor` | 1 | Mismo comportamiento, código o texto más claro |
| `test` | 8 | Pruebas automáticas (4 backend + 4 frontend) |
| `docs` | 4 | HU, RF y referencia técnica |
| **Total** | **27** | + 4 merges |
