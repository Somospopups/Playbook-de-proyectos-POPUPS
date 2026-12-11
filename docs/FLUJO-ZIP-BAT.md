# Flujo de publicación ZIP + BAT

Este es el procedimiento POPUPS para que la IA haga el trabajo técnico y el propietario publique con pasos simples, sin terminal.

## Antes de preparar la entrega

- Revisar el repo destino y su rama `main` actual; confirmar qué está publicado y si el repo está vacío.
- Hacer el cambio desde la versión más reciente y conservar modificaciones existentes.
- Ejecutar tests, chequeos de sintaxis y validación visual/funcional disponibles.
- Para cambios de interfaz, aplicar `skills/` y hacer auditoría visual de desktop y móvil: dirección de arte específica (no genérica de IA), jerarquía, contraste, motion con intención y `prefers-reduced-motion`, assets consistentes, estados y píldora POPUPS.
- Confirmar que la píldora POPUPS está al final de las páginas públicas modificadas.
- No incluir secretos ni credenciales.
- Mantener costo cero como opción predeterminada. Antes de añadir una API, hosting, dominio, integración o servicio de pago, preguntar «¿Querés que busque una opción gratuita o evaluamos una de pago?» y esperar aprobación expresa. No activar facturación.

## Caso A: repo existente, con `main` e historial

Crear un commit que contenga solo los cambios de esta tarea. El bundle debe incluir únicamente ese commit y basarse en el último `origin/main`.

Estructura tipo:

```text
actualizacion-proyecto-vNNN.zip
└── actualizacion-proyecto-vNNN/
    ├── PUBLICAR.bat
    ├── cambio-vNNN.bundle
    └── LEEME.txt
```

El BAT:

1. Comprueba que Git esté instalado; si falta, abre el instalador oficial.
2. Clona el repo del proyecto en una carpeta temporal limpia.
3. Descarga el commit del bundle local y lo aplica con `cherry-pick` sobre la rama actual.
4. Si hay conflicto, aborta y no hace push. No pide al usuario resolverlo.
5. Hace `git push origin main`; Git Credential Manager abre el inicio de sesión oficial si es necesario.
6. Informa si el push terminó correctamente y abre la página de Actions o el sitio.

No usar `git push --force` para publicar una entrega normal.

## Caso B: repo nuevo/vacío

Un repo vacío no tiene commit padre y no admite el flujo de bundle normal. Preparar un ZIP de bootstrap con el contenido inicial del sitio y un `PUBLICAR.bat` específico. **En la primera respuesta sobre ese proyecto, incluir ya el enlace directo de Pages** (`https://github.com/OWNER/REPO/settings/pages`) y avisar que se usará apenas exista `main`.

El BAT:

1. Clona el repo vacío.
2. Crea/cambia la rama local a `main`.
3. Copia el contenido incluido en el ZIP a la raíz del clon.
4. Hace el commit inicial y `git push -u origin main`.
5. No pide token: usa Git Credential Manager.

Inmediatamente después del primer push, el propietario abre el enlace de Settings que recibió desde la primera respuesta y elige `main`/`(root)`.

Si el repo remoto ya tiene contenido al ejecutar el BAT, trabajar desde ese clon y no reemplazar ni borrar archivos desconocidos.

## GitHub Pages: configuración prioritaria

Para un frontend estático simple, la opción de publicación prioritaria es **Deploy from a branch**:

- Enlace directo por proyecto: `https://github.com/OWNER/REPO/settings/pages`
- **Source:** Deploy from a branch
- **Branch:** `main`
- **Folder:** `/(root)`
- Pulsar **Save**

El ZIP debe dejar `index.html` y los recursos en la raíz del repo, o documentar explícitamente otra carpeta si hay motivo. Para un project site, la URL usual es `https://OWNER.github.io/REPO/`.

Si el repo estaba vacío, primero ejecutar el BAT para crear `main`; luego abrir Settings → Pages y guardar `main`/`/(root)`. La URL no se confirma hasta que Pages publique y se pueda abrir. Si aparece 404, revisar primero que el push exista, que Pages esté configurado y que el job de publicación esté en verde.

### Cuándo elegir GitHub Actions

Usarlo cuando el proyecto necesite compilarse (por ejemplo, framework con build) o el usuario lo pida. En ese caso incluir workflow y permisos mínimos; explicar cualquier ajuste requerido en Settings → Pages. No es el primer camino para un `index.html` estático.

## Qué hace el propietario

1. Desde la **primera respuesta**, recibe el enlace directo a Settings → Pages y sabe qué valor seleccionar.
2. Descarga el ZIP desde el enlace que la IA da al final y lo extrae.
3. Hace doble clic en `PUBLICAR.bat`.
4. Autoriza GitHub en el navegador si se abre.
5. En el caso de sitio estático, abre el enlace de Settings que ya recibió, elige **Deploy from a branch → `main` → `/(root)` → Save**.
6. Abre el enlace directo al sitio para confirmar que Pages ya lo publicó; si hay workflow, revisa Actions.

El propietario no debe abrir terminal, editar scripts, crear commits manuales, copiar código o resolver conflictos Git.

## Enlaces que la IA deja al terminar

- ZIP actualizado.
- Repositorio destino.
- Settings → Pages del repo.
- Actions (si se utiliza workflow).
- Preview funcional, si existe.
- URL pública solo si ya se verificó; si no, rotularla como URL esperada/pendiente.
