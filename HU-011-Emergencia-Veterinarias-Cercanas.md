# HU-011 — Emergencia: Veterinarias Cercanas (🔴)

> 👤 **Responsable:** Juan Rodriguez · 🌿 **Rama:** `feature/HU-011-emergencia` · 🔀 **Merge a develop:** `36786e1`

## 📋 Identificación

| Campo              | Valor                                   |
| ------------------ | --------------------------------------- |
| **ID**             | HU-011                                  |
| **Título**         | Emergencia — veterinarias cercanas      |
| **Módulo**         | Semáforo                                |
| **Prioridad**      | Media                                   |
| **Estado**         | ✅ Terminada (en `develop`)              |
| **RF asociado**    | RF-011                                  |
| **Responsable**    | Juan Rodriguez                          |
| **Commits**        | 6                                       |
| **Tests nuevos**   | 8 backend + 6 frontend                  |
| **Pantalla nueva** | `/staff/emergencia` — Configurar emergencia |

---

## 📖 Historia

> **Como** cliente con una mascota en una situación urgente,
> **quiero** ver rápidamente veterinarias cercanas y números de emergencia,
> **para** actuar de inmediato, sabiendo que GroomingSpa no atiende emergencias médicas.

---

## ✅ Criterios de Aceptación

| CA | Criterio | Estado | Cómo se verifica |
| -- | -------- | ------ | ---------------- |
| CA-011.1 | Veo mapa y números sin llenar formularios | ✅ **mejorado** (funciona sin conexión) | ambos archivos de test |
| CA-011.2 | Mapa de veterinarias cercanas a la ubicación del negocio | ✅ **corregido** (sin clave de mapas no había mapa) | `Emergency.test.tsx` |
| CA-011.3 | Al menos una clínica 24 h y la línea de emergencias animales | ✅ **nuevo** (nada lo garantizaba) | ambos archivos de test |
| CA-011.4 | El staff edita los números en "Configurar emergencia" | ✅ **nuevo** (la pantalla no existía) | ambos archivos de test |

---

## 🛠️ Qué se desarrolló

### 1. No existía "Configurar emergencia" (CA-011.4)
- **Problema:** el endpoint `PUT /emergency-info` existía, pero **ninguna pantalla lo usaba**: el staff no podía cambiar los números que ven los clientes sin tocar la base de datos.
- **Solución:** nueva pantalla `/staff/emergencia` (tarjeta 🚨 en el panel de staff). Permite agregar y quitar números, cambiar el tipo, el nombre y el teléfono de cada uno, y editar la búsqueda del mapa. Mientras nadie guarde nada, avisa que el cliente solo ve la línea 123.

### 2. Nada garantizaba la clínica 24 horas (CA-011.3)
- **Problema:** se podía guardar una lista con un solo número cualquiera. El valor por defecto era *"Línea de emergencias animales — 123"* y no había ninguna clínica.
- **Solución:** cada número tiene un **tipo**: `clinica_24h`, `linea_emergencia` u `otro`. El backend no deja guardar sin al menos uno de los dos primeros, y el teléfono solo admite números, espacios, `+`, `-` y paréntesis. Los números guardados antes se devuelven como `otro`, así que no se rompe nada.
- ⚠️ **No se inventó ningún teléfono.** El sistema no trae una clínica 24 horas por defecto porque depende de la ciudad del local: **el staff debe cargarla al desplegar.**

### 3. Sin clave de mapas, el cliente no veía mapa (CA-011.2)
- **Problema:** si no estaba `VITE_MAPS_API_KEY`, el **cliente** veía *"Mapa no disponible (falta configurar VITE_MAPS_API_KEY en el .env)"*, un mensaje técnico que no le servía para nada en una emergencia.
- **Solución:** sin clave se muestra el botón **"🗺️ Abrir mapa de veterinarias cercanas"**, que abre Google Maps con la búsqueda configurada (ese enlace no necesita clave). Para que el mapa quede "cerca del negocio", el staff escribe la dirección del local en la búsqueda.

### 4. Si la API fallaba, la pantalla quedaba vacía (CA-011.1)
- Ahora, si no se puede consultar la información, igual se muestra la línea 123 con el aviso *"llama a la línea 123"*.
- Los números van **antes** del mapa, primero las clínicas 24 h, y cada uno es un enlace `tel:` para llamar con un toque.

---

## 🧾 Commits

| # | Hash | Tipo | Mensaje | Archivos | Líneas |
| - | ---- | ---- | ------- | -------- | ------ |
| 1 | `f88281b` | feat | tipo de cada número y exigir clínica 24 h y línea de emergencias | `emergency-info.schema.ts`, `emergency-info.service.ts` | +58 −10 |
| 2 | `46280b9` | feat | pantalla "Configurar emergencia" para el staff | `StaffEmergencyPage.tsx`, `App.tsx`, `StaffHomePage.tsx`, `api/` y `types/emergency.ts` | +264 −2 |
| 3 | `b5fbe5e` | fix | la pantalla funciona sin conexión y sin clave de mapas, con los números por tipo | `EmergencyPage.tsx` | +78 −25 |
| 4 | `2c55273` | test | pruebas de aceptación de la información de emergencia | `hu-011-emergencia.test.ts` | +140 |
| 5 | `b2a94b6` | test | pruebas de la pantalla de emergencia y de su configuración | `Emergency.test.tsx` | +124 |
| 6 | `f39a463` | docs | tipos de número, pantalla de configuración, mapa sin clave y aviso para el despliegue | `HU-011…md`, `RF-011…md` | +36 −8 |

**Autor de todos los commits:** Juan Rodriguez `<wikimrpikels@gmail.com>`

---

## 📏 Reglas de Negocio

| ID     | Regla |
| ------ | ----- |
| RN-110 | `GET /emergency-info` es público (sin sesión). |
| RN-111 | Solo el staff modifica (`PUT`). |
| RN-112 | No crea citas ni reportes. |
| RN-113 | La clave del mapa sale de una variable de entorno. |
| RN-114 | *(nueva)* Cada número tiene `category`; el `PUT` exige `clinica_24h` y `linea_emergencia`. |
| RN-115 | *(nueva)* Formato del teléfono y máximo 20 números. |
| RN-116 | *(nueva)* `configured: false` mientras nadie guarde; los números antiguos se devuelven como `otro`. |
| RN-117 | *(nueva)* Sin clave, se enlaza a Google Maps sin clave. |

---

## 🔄 Flujo técnico

```
Cliente /app/emergencia
   GET /emergency-info (público)
     ├─ ok ──▶ números ordenados (clínica 24 h → línea → otros), cada uno con tel:
     └─ error ──▶ línea 123 + "llama a la línea 123"
   ¿VITE_MAPS_API_KEY?
     ├─ sí ──▶ iframe Maps Embed (q = searchQuery)
     └─ no ──▶ enlace google.com/maps/search/?api=1&query=searchQuery

Staff /staff/emergencia
   GET ──▶ formulario (aviso si configured = false)
   Guardar ──▶ valida en el navegador ──▶ PUT /emergency-info
       sin clinica_24h ──▶ 422 "Agrega al menos una clínica veterinaria 24 horas."
       sin linea_emergencia ──▶ 422 "Agrega la línea de emergencias animales."
       teléfono con letras ──▶ 422
       cliente ──▶ 403 · sin sesión ──▶ 401
       200 ──▶ "Información de emergencia guardada. Los clientes ya la ven."
```

---

## 🧪 Pruebas

**Backend — `be/src/tests/hu-011-emergencia.test.ts` (8 tests)**
- público y con valores por defecto (`configured: false`)
- el staff guarda y el GET público lo devuelve; un cliente recibe 403 y sin sesión 401
- 422 sin clínica 24 h, sin línea de emergencias y con un teléfono con letras
- los números guardados sin categoría se devuelven como `otro`

**Frontend — `fe/src/__tests__/pages/Emergency.test.tsx` (6 tests)**
- números sin formularios con la clínica primero y enlace `tel:`; enlace a Google Maps sin clave; línea 123 si la API falla
- el staff agrega un número y guarda; no deja guardar sin clínica 24 h; aviso de "sin configurar"

### Prueba manual
1. Como cliente: 🔴 → se ven la línea 123 y el botón del mapa; el botón abre Google Maps.
2. Como staff: **Configurar emergencia** → aparece el aviso de "sin configurar".
3. Agregar una clínica real (tipo *Clínica veterinaria 24 horas*) y escribir la dirección del local en la búsqueda → Guardar.
4. Quitar la clínica e intentar guardar → *"Agrega al menos una clínica veterinaria 24 horas."*
5. Volver como cliente → la clínica aparece primera.

---

## 📂 Archivos involucrados

| Capa | Archivo | Cambio en esta HU |
| ---- | ------- | ----------------- |
| BE | `be/src/modules/emergency-info/emergency-info.schema.ts` | ✏️ `category`, formato del teléfono, regla CA-011.3 |
| BE | `be/src/modules/emergency-info/emergency-info.service.ts` | ✏️ `configured`, compatibilidad con datos anteriores |
| BE | `be/src/tests/hu-011-emergencia.test.ts` | 🆕 |
| FE | `fe/src/pages/staff/StaffEmergencyPage.tsx` | 🆕 |
| FE | `fe/src/App.tsx`, `fe/src/pages/staff/StaffHomePage.tsx` | ✏️ ruta y tarjeta |
| FE | `fe/src/pages/client/EmergencyPage.tsx` | ✏️ sin conexión, sin clave, orden por tipo |
| FE | `fe/src/types/emergency.ts`, `fe/src/api/emergency.ts` | ✏️ `category`, `configured` |
| FE | `fe/src/__tests__/pages/Emergency.test.tsx` | 🆕 |
| Docs | `HU-011…md`, `RF-011…md` | ✏️ |

---

## 🏁 Definición de Hecho (DoD)

- [x] Todos los criterios de aceptación verificados.
- [x] Pruebas automáticas en verde.
- [x] Sin errores de lint y build correcto.
- [x] Mergeado a `develop` (`36786e1`).
- [x] Documentación actualizada.
- [ ] Cargar el número real de una clínica 24 horas en el ambiente de entrega (pendiente del equipo).
- [ ] PR revisado por otro integrante en GitHub (pendiente).
