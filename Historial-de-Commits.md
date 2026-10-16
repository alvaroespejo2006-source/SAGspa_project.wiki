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
