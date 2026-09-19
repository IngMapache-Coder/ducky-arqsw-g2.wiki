<html><head></head><body><h1>Guía de contribución — Ducky</h1>
<p><strong>Arquitectura de Software · UFPS · 2026-II · Grupo 2</strong></p>
<p>Este documento define <strong>cómo se nombran las ramas</strong> y <strong>cómo se escriben los commits</strong> en el repositorio de código.</p>
<blockquote>
<p>La documentación del proyecto (ADR, diagramas, escenarios de calidad, entregas) vive en la <a href="https://claude.ai/wiki">Wiki</a> y no se versiona aquí.</p>
</blockquote>
<hr>
<h2>1. Ramas</h2>
<h3>Ramas permanentes</h3>

Rama | Propósito
-- | --
main | Versión estable. Solo recibe merges desde develop.
develop | Integración del trabajo en curso. Base de todas las ramas nuevas.

</body></html># Guía de contribución — Ducky

**Arquitectura de Software · UFPS · 2026-II · Grupo 2**

Este documento define **cómo se nombran las ramas** y **cómo se escriben los commits** en el repositorio de código.

> La documentación del proyecto (ADR, diagramas, escenarios de calidad, entregas) vive en la [[Wiki](https://claude.ai/wiki)](../../wiki) y no se versiona aquí.

---

## 1. Ramas

### Ramas permanentes

| Rama | Propósito |
|---|---|
| `main` | Versión estable. Solo recibe merges desde `develop`. |
| `develop` | Integración del trabajo en curso. Base de todas las ramas nuevas. |

No se hace push directo a `main`. Toda rama de trabajo sale de `develop` y vuelve a `develop`.

```bash
git checkout develop
git pull origin develop
git checkout -b feat/qr-dinamico
```

### Nombrado

**Formato:**

```
<tipo>/<descripcion-corta-en-kebab-case>
```

Si el trabajo corresponde a un issue, se antepone el número:

```
<tipo>/<numero-issue>-<descripcion-corta>
```

### Tipos permitidos

| Tipo | Se usa para |
|---|---|
| `feat` | Funcionalidad nueva. |
| `fix` | Corrección de un error. |
| `refactor` | Cambio interno que no altera el comportamiento. |
| `test` | Pruebas. |
| `chore` | Configuración, dependencias, estructura, CI. |

### Reglas

- Todo en **minúsculas**, palabras separadas por guion (`-`).
- Sin tildes, sin `ñ`, sin espacios, sin caracteres especiales.
- Máximo **50 caracteres** en total.
- La descripción dice **qué se hace**, no quién lo hace.
- Una rama por cambio. Se borra después del merge.

### Ejemplos

Correcto:

```
feat/pago-qr-dinamico
feat/14-envio-por-celular
fix/saldo-negativo-en-reintento
refactor/servicio-de-saldos
test/idempotencia-de-pagos
chore/configurar-docker-compose
```

Incorrecto:

```
Juan                        ← nombre de persona
arreglos                    ← no dice qué se arregla
nueva-rama                  ← vacía de significado
feature/pagoQRDinamico      ← tipo inválido y camelCase
fix_saldo_negativo          ← guiones bajos y sin barra
```

---

## 2. Commits

Usamos **Conventional Commits**, en una sola línea. **Sin cuerpo y sin pie.**

**Formato:**

```
<tipo>(<alcance>): <descripción en imperativo>
```

### Reglas

- **Tipo** en minúscula, de la tabla de abajo.
- **Alcance** opcional, entre paréntesis: `pagos`, `qr`, `saldos`, `kyc`, `recargas`, `conciliacion`, `notificaciones`, `auth`.
- **Descripción** en **imperativo presente** y en español: «agregar», «corregir», «actualizar» — no «agregué» ni «agregando».
- Empieza en minúscula y **sin punto final**.
- Máximo **72 caracteres** en total.
- Un commit = un cambio con sentido propio. Nada de «avances varios».

### Tipos de commit

| Tipo | Cuándo usarlo |
|---|---|
| `feat` | Funcionalidad nueva. |
| `fix` | Corrección de un error. |
| `refactor` | Reorganización sin cambio de comportamiento. |
| `style` | Formato, indentación, nombres. No cambia comportamiento. |
| `test` | Pruebas. |
| `chore` | Configuración, dependencias, mantenimiento. |
| `revert` | Revierte un commit anterior. |

### Ejemplos

Correcto:

```
feat(qr): generar QR dinamico por comercio
feat(pagos): validar monto maximo por transaccion
fix(saldos): evitar saldo negativo en reintento de pago
refactor(pagos): extraer validaciones a un servicio aparte
test(pagos): cubrir caso de peticion duplicada
chore: agregar configuracion de docker-compose
```

Incorrecto:

```
cambios                              ← sin tipo ni significado
Update index.js                      ← mensaje automático de GitHub
feat: Agregué el pago por QR.        ← pasado, mayúscula inicial y punto
fix: arreglé el bug y ademas cambié la config y subí pruebas
                                     ← tres cambios en un commit
```

### Antes de hacer commit

- Revisa con `git diff --staged` que no estás subiendo archivos de más.
- No subas: `node_modules/`, `.env`, credenciales, builds ni archivos temporales.

---

## 3. Resumen rápido

| Acción | Formato | Ejemplo |
|---|---|---|
| Rama | `<tipo>/<kebab-case>` | `feat/pago-qr-dinamico` |
| Commit | `<tipo>(<alcance>): <imperativo>` | `feat(qr): generar QR dinamico por comercio` |
| Base de la rama | siempre `develop` | — |