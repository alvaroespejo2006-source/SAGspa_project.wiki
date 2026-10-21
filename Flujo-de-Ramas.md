# 🌿 Flujo de Ramas

El repositorio trabaja con **tres ramas permanentes**. Nadie hace commits directos sobre ellas: todo entra por Pull Request.

```
feature/HU-XXX-...  ──PR──▶  develop  ──PR──▶  STG  ──PR──▶  main
   (cada integrante)       (integración)    (pruebas)    (producción / entrega)
```

| Rama      | Propósito                                                                                      | Quién hace merge          |
| --------- | ---------------------------------------------------------------------------------------------- | ------------------------- |
| `develop` | Integra el avance diario de las tareas que asigna el Scrum Master.                             | Cualquier integrante, tras revisión de otro integrante |
| `STG`     | *Staging*: versión candidata del sprint. Aquí se prueba todo junto antes de entregar.           | Scrum Master (Duvan Doncel) |
| `main`    | Versión estable que se presenta / entrega. Solo recibe lo que ya fue probado en `STG`.          | Scrum Master (Duvan Doncel) |

---

## 🔁 Paso a paso para trabajar una Historia de Usuario

1. **Actualizar `develop`**
   ```bash
   git checkout develop
   git pull origin develop
   ```
2. **Crear la rama de la HU** a partir de `develop`
   ```bash
   git checkout -b feature/HU-001-registro-cliente
   ```
3. **Trabajar y hacer commits pequeños** usando [Conventional Commits](https://www.conventionalcommits.org/es/):
   ```bash
   git commit -m "feat(auth): validar teléfono obligatorio en el registro (HU-001)"
   ```
4. **Subir la rama**
   ```bash
   git push -u origin feature/HU-001-registro-cliente
   ```
5. **Abrir un Pull Request hacia `develop`** en GitHub. En la descripción:
   - Enlace a la página de la HU en esta wiki.
   - Lista de criterios de aceptación cumplidos.
   - Capturas de pantalla si hay cambios visuales.
6. **Otro integrante revisa y aprueba** el PR. Luego se hace merge y se borra la rama.

### Al final del sprint
- El Scrum Master abre un PR `develop → STG`. El equipo prueba el sistema completo en `STG`.
- Si todo pasa, se abre un PR `STG → main` para la entrega.
- Si aparece un error en `STG`, se corrige con una rama `fix/...` desde `develop` y se repite el ciclo.

---

## 📦 Repositorio

https://github.com/alvaroespejo2006-source/SAGspa_project

| Rama | Estado actual |
| ---- | ------------- |
| `develop` | Proyecto base + Sprint 1 (HU-001 a HU-004) + Sprint 2 (HU-005 a HU-008) + Sprint 3 (HU-009 a HU-012) + Sprint 4 (HU-013 a HU-016) + Sprint 5 (HU-017 a HU-020) + Sprint 6 (HU-021 a HU-023) — **las 23 HU** |
| `STG` | Las 23 HU — merge `2524bd3` (develop → STG, 2026-10-20) |
| `main` | Las 23 HU — merge `6d81a12` (STG → main, 2026-10-20). Mismo contenido que `develop`. |

```bash
# Primera vez: clonar y trabajar desde develop
git clone https://github.com/alvaroespejo2006-source/SAGspa_project.git
cd SAGspa_project
git checkout develop
```

---

## 🏷️ Convención de nombres

| Tipo de rama | Formato                           | Ejemplo                              |
| ------------ | --------------------------------- | ------------------------------------ |
| Historia     | `feature/HU-XXX-descripcion-corta` | `feature/HU-002-inicio-sesion`       |
| Corrección   | `fix/descripcion-corta`            | `fix/mensaje-token-expirado`         |
| Documentación | `docs/descripcion-corta`          | `docs/wiki-hu-001-a-004`             |

| Prefijo de commit | Uso                                  |
| ----------------- | ------------------------------------ |
| `feat:`           | Nueva funcionalidad                   |
| `fix:`            | Corrección de un error                |
| `docs:`           | Solo documentación                    |
| `test:`           | Agregar o corregir pruebas            |
| `refactor:`       | Cambio de código sin cambiar comportamiento |
| `chore:`          | Configuración, dependencias, Docker   |

---

## 🔒 Protección de ramas (configurar en GitHub)

En **Settings → Branches → Add branch protection rule**, para `main`, `STG` y `develop`:

- ✅ *Require a pull request before merging*
- ✅ *Require approvals* (mínimo 1)
- ✅ *Do not allow bypassing the above settings*

Así nadie puede subir cambios directo a las ramas principales por accidente.
