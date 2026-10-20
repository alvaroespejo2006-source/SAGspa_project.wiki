# HU-010 — Reportar Síntoma Leve (🟡)

> 👤 **Responsable:** Yesid Valencia · 🌿 **Rama:** `feature/HU-010-reporte-sintoma` · 🔀 **Merge a develop:** `9156afd`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-010                                  |
| **Título**         | Reportar síntoma leve                   |
| **Módulo**         | Semáforo                                |
| **Prioridad**      | Alta                                    |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-010                                  |
| **Depende de**     | HU-012 (mascotas registradas), HU-018 (el staff revisa y recomienda) |
| **Responsable**    | Yesid Valencia                          |
| **Commits**        | 6                                       |
| **Tests nuevos**   | 9 backend + 5 frontend                  |

---

## 📖 Historia

> **Como** cliente,
> **quiero** elegir la opción amarilla del semáforo y describir los síntomas de mi mascota,
> **para** que alguien del staff los revise y me indique si necesito traerla o llevarla a un veterinario.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-010.1 | Formulario con mis mascotas, síntoma y días | ✅ | `SymptomReportPage.test.tsx` |
| CA-010.2 | Síntoma vacío → mensaje pidiendo completarlo | ✅ **corregido** (bug de espacios) | ambos archivos de test |
| CA-010.3 | Envío → *"Reporte enviado. Alguien del staff lo revisará pronto."* | ✅ | ambos archivos de test |
| CA-010.4 | "Mis reportes" con la recomendación del staff | ✅ **mejorado** | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. 🐞 Se podía enviar un síntoma de solo espacios (CA-010.2)
- **Causa:** el schema era `z.string().min(3).max(500).trim()`. Zod aplica las reglas **en orden**: `"     "` (5 espacios) pasaba `min(3)` y **después** se recortaba a `""`. Se guardaba un reporte con el síntoma vacío.
- **Solución:** `.trim()` va primero. Es el mismo tipo de bug que se corrigió en HU-002 y HU-005 con el correo.

### 2. Mensajes en inglés y sin validación en la pantalla (CA-010.2)
- Si faltaban los días, zod respondía *"Expected number, received nan"*. Ahora todos los mensajes están en español: *"Describe el síntoma de tu mascota."*, *"Indica hace cuántos días tiene el síntoma."*
- La pantalla valida antes de enviar y muestra el error debajo de cada campo.
- Los días van de 1 a 365. Antes no había máximo y se podía escribir 99999.

### 3. "Mis reportes" (CA-010.4)
- `GET /symptom-reports/me` trae `pet: { id, name }`; antes el frontend tenía que cruzar los reportes con la lista de mascotas.
- Si el staff todavía no revisó un reporte, ahora lo dice: *"El staff todavía no ha revisado este reporte."* Antes simplemente no aparecía nada.

### 4. Igual que en HU-009
- Sin mascotas, también entrando por URL, se muestra el aviso en vez del formulario.
- Si alguna carga falla, se muestra el error.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Archivos | Líneas |
| - | ---- | ---- | ------- | -------- | ------ |
| 1 | `a6e8db4` | fix | el síntoma de solo espacios ya no pasa y mensajes de validación en español | `symptom-reports.schema.ts` | +22 −4 |
| 2 | `74a6480` | feat | "Mis reportes" incluye el nombre de la mascota | `symptom-reports.service.ts`, `api/` y `types/symptom-reports.ts` | +23 −5 |
| 3 | `7e32d02` | fix | validar el reporte, aviso sin mascotas y estado de la recomendación | `SymptomReportPage.tsx` | +122 −59 |
| 4 | `5191ee7` | test | pruebas de aceptación del reporte de síntoma leve | `hu-010-reporte-sintoma.test.ts` | +176 |
| 5 | `3e5a476` | test | pruebas del reporte de síntoma leve y "Mis reportes" | `SymptomReportPage.test.tsx` | +108 |
| 6 | `e594c2b` | docs | reglas del síntoma y los días, mensajes reales y recomendación pendiente | `HU-010…md`, `RF-010…md` | +13 −5 |

**Autor de todos los commits:** Yesid Valencia `<ysvalenciarejercito@gmail.com>`

---

## 📏 Reglas de Negocio

| ID     | Regla |
| ------ | ----- |
| RN-100 | Solo un cliente crea reportes (el staff recibe 403). |
| RN-101 | La mascota debe ser del cliente autenticado. |
| RN-102 | `symptom` obligatorio: de 3 a 500 caracteres **sin contar los espacios de los extremos** *(corregido)*. |
| RN-103 | `daysWithSymptom` es un entero de 1 a 365 *(máximo nuevo)*. |
| RN-104 | Todo reporte nace `pending`. |
| RN-105 | No hay diagnóstico ni medicamento, solo síntoma y recomendación. |
| RN-107 | *(nueva)* "Mis reportes" incluye el nombre de la mascota. |
| RN-108 | *(nueva)* Los errores 422 están en español. |

---

## 🔄 Flujo técnico

```
/app/sintoma ──▶ sin mascotas ──▶ aviso, sin formulario
   enviar ──▶ validateForm (navegador): mascota, síntoma (trim), días 1–365
         ──▶ POST /symptom-reports
               zod: trim → min(1) → min(3) → max(500) ── falla ──▶ 422 (en español)
               mascota de otro cliente ──▶ 403
               201 { status: "pending", recommendation: null }
         ──▶ "Reporte enviado. Alguien del staff lo revisará pronto."

Staff (HU-018): PUT /staff/symptom-reports/:id { recommendation } ──▶ status "reviewed"

GET /symptom-reports/me ──▶ [{ …, pet: { name }, recommendation }]
   con recomendación ──▶ "Recomendación: …"
   sin recomendación ──▶ "El staff todavía no ha revisado este reporte."
```

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-010-reporte-sintoma.test.ts` (9 tests)**
- 422 sin síntoma, **con un síntoma de solo espacios (y no se guarda)**, sin días, con 0 y con 400 días
- 201 `pending` con el síntoma recortado
- mascota de otro cliente → 403; el staff no puede crear reportes → 403
- la recomendación del staff aparece en "Mis reportes" con el nombre de la mascota

**Frontend — `fe/src/__tests__/pages/SymptomReportPage.test.tsx` (5 tests)**
- campos del formulario, síntoma vacío, envío con el texto recortado, recomendación y "aún no revisado", aviso sin mascotas

### Prueba manual
1. Como cliente con mascota: 🟡 → escribir solo espacios en el síntoma → *"Describe el síntoma de tu mascota."*
2. Completar bien → *"Reporte enviado…"*; en "Mis reportes" aparece *"El staff todavía no ha revisado este reporte."*
3. Como staff: **Reportes de síntomas** → dejar una recomendación.
4. Volver como cliente → se ve la recomendación.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio en esta HU |
| ---- | ------- | ----------------- |
| BE | `be/src/modules/symptom-reports/symptom-reports.schema.ts` | ✏️ orden de `trim`, mensajes, máximo de días |
| BE | `be/src/modules/symptom-reports/symptom-reports.service.ts` | ✏️ `listMyReports` con la mascota |
| BE | `be/src/tests/hu-010-reporte-sintoma.test.ts` | 🆕 |
| FE | `fe/src/pages/client/SymptomReportPage.tsx` | ✏️ validaciones, aviso, estado de la recomendación |
| FE | `fe/src/api/symptom-reports.ts`, `fe/src/types/symptom-reports.ts` | ✏️ `MySymptomReport` |
| FE | `fe/src/__tests__/pages/SymptomReportPage.test.tsx` | 🆕 |
| Docs | `HU-010…md`, `RF-010…md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Todos los criterios de aceptación verificados.
- [x] Pruebas automáticas en verde.
- [x] Sin errores de lint y build correcto.
- [x] Mergeado a `develop` (`9156afd`).
- [x] Documentación actualizada.
- [ ] PR revisado por otro integrante en GitHub (pendiente).
