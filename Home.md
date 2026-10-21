# 🐾 Super Amigos Grooming Spa — Wiki del Proyecto

Plataforma web para la gestión de un spa de grooming de mascotas: registro de clientes, citas de grooming, reporte de síntomas, emergencias, tienda de productos y panel administrativo para el staff.

| Campo        | Valor                                                       |
| ------------ | ----------------------------------------------------------- |
| Tipo         | Proyecto formativo — SENA                                   |
| Equipo       | 4 integrantes (metodología Scrum)                           |
| Backend      | Express 5 + TypeScript + Prisma ORM + PostgreSQL 17         |
| Frontend     | React 19 + Vite + TailwindCSS 4 + React Router 7            |
| Infra        | Docker Compose (`db`, `mailpit`, `be`, `fe`)                |

---

## 🏁 Estado del proyecto — las 23 historias terminadas

| Sprint | Historias | Tests backend | Tests frontend |
| ------ | --------- | ------------- | -------------- |
| Inicio | Proyecto base | 56 | 28 |
| 1 — Autenticación | HU-001 a HU-004 | 80 | 52 |
| 2 — Autenticación, parte 2 | HU-005 a HU-008 | 114 | 73 |
| 3 — Semáforo y mascotas | HU-009 a HU-012 | 150 | 98 |
| 4 — Catálogos y tienda | HU-013 a HU-016 | 186 | 113 |
| 5 — Panel del staff | HU-017 a HU-020 | 213 | 129 |
| 6 — Inventario y ventas | HU-021 a HU-023 | **235** | **140** |

### ⚠️ Pendientes antes de entregar
- ✅ `develop → STG → main` ya promovido (merges `2524bd3` y `6d81a12`, aprobados por el Scrum Master). `main` tiene las 23 HU.
- Cargar en **Configurar emergencia** el teléfono real de una clínica veterinaria 24 horas (HU-011).
- Revisión de PR por otro integrante: ninguna HU tiene todavía un PR revisado en GitHub.
- Límite conocido: al renovar la sesión, el refresh token anterior sigue siendo válido hasta que expira (HU-006).

---

## 👥 Equipo y asignaciones — Sprint 6 (Inventario y ventas)

Último sprint. Quedaban 3 historias: Alvaro, Yesid y Juan tomaron una cada uno, y Duvan (Scrum Master) se encargó de la integración y de la rama `fix/timeout-tests-frontend`.

| Integrante | Historia de usuario | Rama | Commits | Estado |
| ---------- | ------------------- | ---- | ------- | ------ |
| **Alvaro Espejo** | [[HU-021 — Pedidos a Proveedor\|HU-021-Pedidos-a-Proveedor]] | `feature/HU-021-pedidos-proveedor` | 5 | ✅ En `develop` |
| **Yesid Valencia** | [[HU-022 — Reporte de Ventas\|HU-022-Reporte-de-Ventas]] | `feature/HU-022-reporte-ventas` | 5 | ✅ En `develop` |
| **Juan Rodriguez** | [[HU-023 — Registro de Venta Manual\|HU-023-Registro-de-Venta-Manual]] | `feature/HU-023-venta-manual` | 5 | ✅ En `develop` |
| **Duvan Doncel** | Integración y estabilidad de pruebas | `fix/timeout-tests-frontend` | 1 | ✅ En `develop` |

### Bugs encontrados y corregidos — Sprint 6

| HU | Bug |
| -- | --- |
| HU-021 | **Recibir un pedido a proveedor al mismo tiempo sumaba el stock varias veces:** 3 de 20 recepciones se aplicaron. |
| HU-023 | **Ventas de mostrador simultáneas podían dejar el stock negativo:** 2 de 20 se registraron por la última unidad. |
| HU-022 | El reporte cortaba los días en UTC: lo vendido después de las 7 p.m. caía en el día (o el mes) siguiente. |
| HU-022 | Los pedidos se contaban el día en que se hicieron y no el día en que se pagaron. |
| HU-021 | La fecha de recepción usaba el día UTC; las filas incompletas del pedido se descartaban en silencio. |
| Pruebas | Una prueba del frontend fallaba por tiempo con la máquina ocupada (`fix/timeout-tests-frontend`). |

---

## 👥 Equipo y asignaciones — Sprint 5 (Panel del staff)

Mismo orden de asignación y el mismo flujo del Sprint 4: cada HU se integró a `develop` al terminar.

| Integrante | Historia de usuario | Rama | Commits | Estado |
| ---------- | ------------------- | ---- | ------- | ------ |
| **Alvaro Espejo** | [[HU-017 — Agenda del Día\|HU-017-Agenda-del-Dia]] | `feature/HU-017-agenda-citas` | 5 | ✅ En `develop` |
| **Yesid Valencia** | [[HU-018 — Revisar Reportes de Síntomas\|HU-018-Revisar-Reportes-de-Sintomas]] | `feature/HU-018-revision-sintomas` | 5 | ✅ En `develop` |
| **Juan Rodriguez** | [[HU-019 — Gestión de Pedidos\|HU-019-Gestion-de-Pedidos]] | `feature/HU-019-gestion-pedidos` | 6 | ✅ En `develop` |
| **Duvan Doncel** | [[HU-020 — Gestión de Proveedores\|HU-020-Gestion-de-Proveedores]] | `feature/HU-020-gestion-proveedores` | 6 | ✅ En `develop` |

### Resultado del Sprint 5 en `develop`

| Verificación | Antes del sprint | Después |
| ------------ | ---------------- | ------- |
| Tests backend (`pnpm test` en `be/`) | 186 ✅ | **213 ✅** |
| Tests frontend (`pnpm test` en `fe/`) | 113 ✅ | **129 ✅** |
| Lint backend y frontend | ✅ | ✅ |
| Build backend (`tsc`) y frontend (`vite build`) | ✅ | ✅ |

### Bugs encontrados y corregidos — Sprint 5

| HU | Bug |
| -- | --- |
| HU-019 | **Cancelar un pedido al mismo tiempo devolvía el stock varias veces:** con 20 cancelaciones, el stock quedó en 7 y en 23 en vez de 5. |
| HU-018 | **Dos respuestas al mismo reporte se pisaban:** con 5 simultáneas se guardaron las 5, cada una encima de la anterior. |
| HU-017 | Desde las 7:00 p.m., la agenda de "hoy" mostraba las citas de mañana (UTC, igual que HU-009). |
| HU-018 | Una recomendación de solo espacios dejaba el reporte "revisado" y vacío. |
| HU-020 | La pantalla del staff **no permitía editar** un proveedor (igual que servicios y productos en el Sprint 4). |
| HU-019 | Solo se podían ver los pedidos pendientes; la HU pide listar por estado. |
| HU-020 | `.email()` antes de `.trim()`: un correo con espacios fallaba; el teléfono era texto libre. |

> 🔎 **Cómo verificamos los bugs de concurrencia:** cada prueba se corrió contra el código **anterior** y falló; con el arreglo pasa. Dos pruebas (las 7:30 p.m. de la agenda y las cancelaciones de pedidos) **no** detectaban el bug en su primera versión: la de la agenda tenía las dos citas a la misma hora, y con 5 cancelaciones las transacciones a veces terminaban en orden. Se corrigieron hasta que fallaron con el código viejo.

---

## 👥 Equipo y asignaciones — Sprint 4 (Catálogos y tienda)

Mismo orden de asignación. En este sprint cada HU se integró a `develop` **apenas terminó** y la siguiente rama salió de ahí, porque HU-015 y HU-016 tocan la misma pantalla de la tienda. Así no hubo conflictos.

| Integrante | Historia de usuario | Rama | Commits | Estado |
| ---------- | ------------------- | ---- | ------- | ------ |
| **Alvaro Espejo** | [[HU-013 — Listado de Mascotas\|HU-013-Listado-de-Mascotas]] | `feature/HU-013-listado-mascotas` | 5 | ✅ En `develop` |
| **Yesid Valencia** | [[HU-014 — Catálogo de Servicios\|HU-014-Catalogo-de-Servicios]] | `feature/HU-014-catalogo-servicios` | 6 | ✅ En `develop` |
| **Juan Rodriguez** | [[HU-015 — Catálogo de Productos\|HU-015-Catalogo-de-Productos]] | `feature/HU-015-catalogo-productos` | 7 | ✅ En `develop` |
| **Duvan Doncel** | [[HU-016 — Carrito y Pedido\|HU-016-Carrito-y-Pedido]] | `feature/HU-016-carrito-pedido` | 5 + 2 de estilo | ✅ En `develop` |

### Resultado del Sprint 4 en `develop`

| Verificación | Antes del sprint | Después |
| ------------ | ---------------- | ------- |
| Tests backend (`pnpm test` en `be/`) | 150 ✅ | **186 ✅** |
| Tests frontend (`pnpm test` en `fe/`) | 98 ✅ | **113 ✅** |
| Lint backend y frontend | ✅ | ✅ |
| Build backend (`tsc`) y frontend (`vite build`) | ✅ | ✅ |

### Bugs encontrados y corregidos — Sprint 4

| HU | Bug |
| -- | --- |
| HU-016 | **Con compras simultáneas el stock quedaba negativo:** 5 pedidos por 1 unidad → los 5 confirmados y stock −4. |
| HU-013 | Un id mal formado en la URL (`/services/abc`) respondía **500** en 8 módulos. |
| HU-014 | La pantalla del staff **no permitía editar** un servicio (ni su precio). |
| HU-015 | La pantalla del staff **no permitía editar** precio ni stock de un producto. |
| HU-015 | La tienda no mostraba la categoría y decía "Sin stock" en vez de "Agotado". |
| HU-016 | No había un carrito visible ni botón "Agregar al carrito"; los mensajes de stock mostraban el UUID del producto. |
| HU-014 / HU-015 | Nombre de solo espacios aceptado; precio enorme → 500; mensajes en inglés al editar. |

### 🧹 Arreglos de proceso
- `fix/estilo-pruebas-sprint3`: las pruebas de HU-010 a HU-012 quedaron con comillas dobles porque `be/` no tenía `.prettierrc`. Se corrigieron y se agregó `be/.prettierrc`, igual al del frontend.

---

## 👥 Equipo y asignaciones — Sprint 3 (Semáforo y mascotas)

Mismo orden de asignación: cada integrante toma la siguiente historia.

| Integrante | Historia de usuario | Rama | Commits | Estado |
| ---------- | ------------------- | ---- | ------- | ------ |
| **Alvaro Espejo** | [[HU-009 — Agendar Cita de Grooming\|HU-009-Agendar-Cita-de-Grooming]] | `feature/HU-009-cita-grooming` | 8 | ✅ En `develop` |
| **Yesid Valencia** | [[HU-010 — Reportar Síntoma Leve\|HU-010-Reportar-Sintoma-Leve]] | `feature/HU-010-reporte-sintoma` | 6 | ✅ En `develop` |
| **Juan Rodriguez** | [[HU-011 — Emergencia: Veterinarias Cercanas\|HU-011-Emergencia-Veterinarias-Cercanas]] | `feature/HU-011-emergencia` | 6 | ✅ En `develop` |
| **Duvan Doncel** | [[HU-012 — Registro de Mascota\|HU-012-Registro-de-Mascota]] | `feature/HU-012-registro-mascota` | 5 | ✅ En `develop` |

### Resultado del Sprint 3 en `develop`

| Verificación | Antes del sprint | Después |
| ------------ | ---------------- | ------- |
| Tests backend (`pnpm test` en `be/`) | 114 ✅ | **150 ✅** |
| Tests frontend (`pnpm test` en `fe/`) | 73 ✅ | **98 ✅** |
| Lint backend y frontend | ✅ | ✅ |
| Build backend (`tsc`) y frontend (`vite build`) | ✅ | ✅ |

### Bugs encontrados y corregidos — Sprint 3

| HU | Bug |
| -- | --- |
| HU-009 | Desde las 7:00 p.m. no se podía agendar para mañana: "mañana" se calculaba en UTC (backend y selector de fecha). |
| HU-009 | Los errores de validación (422) se mostraban como JSON en **todas** las pantallas. |
| HU-009 | "Mis citas" mostraba "Servicio" cuando el servicio ya estaba desactivado. |
| HU-009 | En el semáforo, un error de red se mostraba como "no tienes mascotas registradas". |
| HU-010 | Se podía enviar un síntoma de solo espacios (se guardaba vacío). |
| HU-011 | No existía la pantalla "Configurar emergencia": el staff no podía editar los números. |
| HU-011 | Nada garantizaba que hubiera una clínica 24 horas; sin clave de mapas el cliente veía un mensaje técnico. |
| HU-012 | Se podía registrar una mascota con nombre de solo espacios; el sexo era texto libre. |
| HU-010 / HU-012 | Mensajes de validación de zod en inglés ("Expected number, received nan"). |

### ⚠️ Pendiente para el despliegue
- Cargar en **Configurar emergencia** el teléfono real de una clínica veterinaria 24 horas cercana al local. El sistema no trae uno por defecto.

---

## 👥 Equipo y asignaciones — Sprint 2 (Autenticación, parte 2)

Mismo orden de asignación que el Sprint 1: cada integrante toma la siguiente historia.

| Integrante | Historia de usuario | Rama | Commits | Estado |
| ---------- | ------------------- | ---- | ------- | ------ |
| **Alvaro Espejo** | [[HU-005 — Recuperación de Contraseña\|HU-005-Recuperacion-de-Contrasena]] | `feature/HU-005-recuperacion-password` | 8 | ✅ En `develop` |
| **Yesid Valencia** | [[HU-006 — Renovación de Sesión\|HU-006-Renovacion-de-Sesion]] | `feature/HU-006-renovacion-sesion` | 6 | ✅ En `develop` |
| **Juan Rodriguez** | [[HU-007 — Perfil de Usuario\|HU-007-Perfil-de-Usuario]] | `feature/HU-007-perfil-usuario` | 7 | ✅ En `develop` |
| **Duvan Doncel** | [[HU-008 — Creación de Cuenta de Staff\|HU-008-Creacion-de-Cuenta-de-Staff]] | `feature/HU-008-creacion-cuenta-staff` | 7 + 1 fix | ✅ En `develop` |

### Resultado del Sprint 2 en `develop`

| Verificación | Antes del sprint | Después |
| ------------ | ---------------- | ------- |
| Tests backend (`pnpm test` en `be/`) | 80 ✅ | **114 ✅** |
| Tests frontend (`pnpm test` en `fe/`) | 52 ✅ | **73 ✅** |
| Lint backend y frontend | ✅ | ✅ |
| Build backend (`tsc`) y frontend (`vite build`) | ✅ | ✅ |

### Bugs encontrados y corregidos — Sprint 2

| HU | Bug |
| -- | --- |
| HU-005 | El aviso de "enlace expirado" solo aparecía después de escribir la nueva contraseña, y era el mismo mensaje para inválido, usado y expirado. |
| HU-005 | Al restablecer la contraseña se llegaba al login sin ningún mensaje de éxito. |
| HU-005 | Con el límite de intentos superado (429), la pantalla igual decía "recibirás un enlace". |
| HU-006 | El rate limit del login también contaba `/auth/refresh`: varios usuarios en la misma red recibían 429 al renovar y eran expulsados al login. |
| HU-006 | Un corte de red durante la renovación cerraba la sesión aunque siguiera siendo válida. |
| HU-007 | En el celular la cabecera no mostraba el nombre del usuario (`hidden sm:flex`). |
| HU-007 | `/users/me` respondía 404 (no 401) para una cuenta eliminada, en contra del RF-007. |
| HU-008 | No existía el listado de staff que pide CA-008.4. |
| HU-005 / HU-008 | El mismo bug de HU-002: `.email()` antes de `.trim()` respondía 422 a un correo con espacios. |
| Pruebas | Con la suite completa, algunos tests con bcrypt superaban los 5 s de Vitest (`fix/timeout-tests-bcrypt`). |

### Pendientes conocidos
- El refresh token anterior sigue siendo válido después de rotar (JWT sin estado). Ver HU-006.
- `docs/referencia-tecnica/api-endpoints.md` tiene una segunda mitad duplicada y desactualizada (en inglés, desde "Health Check" de la línea ~520). Conviene borrarla en una rama `docs/`.

---

## 👥 Equipo y asignaciones — Sprint 1 (Autenticación)

**Scrum Master:** Duvan Doncel. Asigna las tareas de cada sprint, aprueba los PR `develop → STG` y `STG → main`, y valida los criterios nuevos agregados a las HU.

| Integrante | Historia de usuario | Rama | Commits | Estado |
| ---------- | ------------------- | ---- | ------- | ------ |
| **Alvaro Espejo** | [[HU-001 — Registro de Cliente\|HU-001-Registro-de-Cliente]] | `feature/HU-001-registro-cliente` | 6 | ✅ En `develop` |
| **Yesid Valencia** | [[HU-002 — Inicio de Sesión\|HU-002-Inicio-de-Sesion]] | `feature/HU-002-inicio-sesion` | 6 | ✅ En `develop` |
| **Juan Rodriguez** | [[HU-003 — Verificación de Email\|HU-003-Verificacion-de-Email]] | `feature/HU-003-verificacion-email` | 7 | ✅ En `develop` |
| **Duvan Doncel** | [[HU-004 — Cambio de Contraseña\|HU-004-Cambio-de-Contrasena]] | `feature/HU-004-cambio-password` | 8 | ✅ En `develop` |

📜 Detalle de todos los commits: [[Historial de Commits|Historial-de-Commits]]

### Resultado del sprint en `develop`

| Verificación | Antes del sprint | Después |
| ------------ | ---------------- | ------- |
| Tests backend (`pnpm test` en `be/`) | 56 ✅ | **80 ✅** |
| Tests frontend (`pnpm test` en `fe/`) | 28 ✅ | **52 ✅** |
| Lint backend y frontend | ✅ | ✅ |
| Build del frontend (`pnpm build`) | ✅ | ✅ |

### Bugs encontrados y corregidos

| HU | Bug |
| -- | --- |
| HU-001 | El botón *"Crear cuenta"* no se deshabilitaba durante el envío: permitía registrar dos veces. |
| HU-002 | Un correo con espacios alrededor daba error 422 en el login. |
| HU-003 | Todos los fallos del enlace mostraban el mismo mensaje; con un enlace expirado el usuario quedaba bloqueado sin salida. |
| HU-003 | En desarrollo (StrictMode) la verificación se enviaba dos veces y podía mostrar error aunque la cuenta se activó. |
| HU-004 | Escribir mal la contraseña actual podía cerrar la sesión (respondía 401). |
| HU-004 | Al cambiar la contraseña, las sesiones robadas seguían activas hasta 7 días. |

---

## 📚 Contenido de la wiki

### Proceso de trabajo
- [[Flujo de Ramas|Flujo-de-Ramas]] — cómo usamos `develop`, `STG` y `main`.
- [[Historial de Commits|Historial-de-Commits]] — todos los commits del sprint, por integrante.

### Historias de Usuario — Módulo de Autenticación

| ID     | Historia                                                     | Prioridad | Responsable | Estado |
| ------ | ------------------------------------------------------------ | --------- | ----------- | ------ |
| HU-001 | [[Registro de Cliente\|HU-001-Registro-de-Cliente]]          | Alta      | Alvaro Espejo | ✅ Terminada |
| HU-002 | [[Inicio de Sesión\|HU-002-Inicio-de-Sesion]]                | Alta      | Yesid Valencia | ✅ Terminada |
| HU-003 | [[Verificación de Email\|HU-003-Verificacion-de-Email]]      | Alta      | Juan Rodriguez | ✅ Terminada |
| HU-004 | [[Cambio de Contraseña\|HU-004-Cambio-de-Contrasena]]        | Media     | Duvan Doncel | ✅ Terminada |
| HU-005 | [[Recuperación de Contraseña\|HU-005-Recuperacion-de-Contrasena]] | Media | Alvaro Espejo | ✅ Terminada |
| HU-006 | [[Renovación de Sesión\|HU-006-Renovacion-de-Sesion]]       | Media     | Yesid Valencia | ✅ Terminada |
| HU-007 | [[Perfil de Usuario\|HU-007-Perfil-de-Usuario]]             | Media     | Juan Rodriguez | ✅ Terminada |
| HU-008 | [[Creación de Cuenta de Staff\|HU-008-Creacion-de-Cuenta-de-Staff]] | Media | Duvan Doncel | ✅ Terminada |

| HU-009 | [[Agendar Cita de Grooming\|HU-009-Agendar-Cita-de-Grooming]] | Alta | Alvaro Espejo | ✅ Terminada |
| HU-010 | [[Reportar Síntoma Leve\|HU-010-Reportar-Sintoma-Leve]]     | Alta      | Yesid Valencia | ✅ Terminada |
| HU-011 | [[Emergencia: Veterinarias Cercanas\|HU-011-Emergencia-Veterinarias-Cercanas]] | Media | Juan Rodriguez | ✅ Terminada |
| HU-012 | [[Registro de Mascota\|HU-012-Registro-de-Mascota]]         | Alta      | Duvan Doncel | ✅ Terminada |

| HU-013 | [[Listado de Mascotas\|HU-013-Listado-de-Mascotas]]         | Media     | Alvaro Espejo | ✅ Terminada |
| HU-014 | [[Catálogo de Servicios\|HU-014-Catalogo-de-Servicios]]     | Alta      | Yesid Valencia | ✅ Terminada |
| HU-015 | [[Catálogo de Productos\|HU-015-Catalogo-de-Productos]]     | Media     | Juan Rodriguez | ✅ Terminada |
| HU-016 | [[Carrito y Pedido\|HU-016-Carrito-y-Pedido]]               | Media     | Duvan Doncel | ✅ Terminada |

| HU-017 | [[Agenda del Día\|HU-017-Agenda-del-Dia]]                   | Alta      | Alvaro Espejo | ✅ Terminada |
| HU-018 | [[Revisar Reportes de Síntomas\|HU-018-Revisar-Reportes-de-Sintomas]] | Alta | Yesid Valencia | ✅ Terminada |
| HU-019 | [[Gestión de Pedidos\|HU-019-Gestion-de-Pedidos]]           | Media     | Juan Rodriguez | ✅ Terminada |
| HU-020 | [[Gestión de Proveedores\|HU-020-Gestion-de-Proveedores]]   | Media     | Duvan Doncel | ✅ Terminada |

| HU-021 | [[Pedidos a Proveedor\|HU-021-Pedidos-a-Proveedor]]         | Media     | Alvaro Espejo | ✅ Terminada |
| HU-022 | [[Reporte de Ventas\|HU-022-Reporte-de-Ventas]]             | Media     | Yesid Valencia | ✅ Terminada |
| HU-023 | [[Registro de Venta Manual\|HU-023-Registro-de-Venta-Manual]] | Media   | Juan Rodriguez | ✅ Terminada |

> ✅ **Avance: 23 de 23 historias terminadas.**

---

## 🧩 Formato de cada página de HU

1. **Identificación** — responsable, rama, commits, tests.
2. **Historia** — *Como / Quiero / Para*.
3. **Criterios de aceptación** — con su estado y el test que lo verifica.
4. **Qué se desarrolló** — problema encontrado → solución.
5. **Commits** — hash, tipo, mensaje, archivos y líneas.
6. **Reglas de negocio, flujo técnico y contrato de la API.**
7. **Pruebas** — automáticas y manuales.
8. **Archivos involucrados** y **Definición de Hecho**.
