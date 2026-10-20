# 📜 Historial de Commits

- [Sprint 3 — Semáforo y mascotas (HU-009 a HU-012)](#️-sprint-3--semáforo-y-mascotas)
- [Sprint 2 — Autenticación, parte 2 (HU-005 a HU-008)](#️-sprint-2--autenticación-parte-2)
- [Sprint 1 — Autenticación (HU-001 a HU-004)](#-historial-de-commits--sprint-1-autenticación)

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
