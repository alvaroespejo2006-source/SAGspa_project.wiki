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

> Las demás historias (HU-005 a HU-023) se irán agregando a medida que el Scrum Master las asigne.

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
