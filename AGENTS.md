# AGENTS.md — Reglas de trabajo para proyectos POPUPS

Estas instrucciones aplican a cualquier IA o agente que trabaje en un proyecto POPUPS. Leelas antes de cambiar archivos. Si una tarea o supuesto contradice estas reglas, preguntá lo mínimo necesario y priorizá estas reglas.

## 1. Entender antes de modificar

1. Leé `CONTEXTO-POPUPS.md` y consultá el portfolio público como contexto de marca: https://somospopups.github.io/Portfolio/. No inventes servicios, capacidades ni promesas comerciales.
2. Abrí y revisá el repo del proyecto y su documentación vigente. No trabajes sobre una copia vieja si el repositorio ya tiene cambios nuevos.
3. Identificá rama principal, stack, instrucciones, tests, estructura, URL publicada y archivos de despliegue.
4. Si el proyecto incluye interfaz, leé los skills relevantes en `skills/`: dirección de arte, diseño de producto y motion graphics. Definí dirección visual antes de implementar; no uses una plantilla de IA como default.
5. Si la estética cambia radicalmente el resultado y la referencia no está clara, preguntá una cosa concreta; si el usuario ya dio una referencia, interpretala y avanzá con criterio.
6. Conservá cambios ajenos a la tarea. No resetees, reviertas, renombres ni elimines archivos sin una razón clara.
7. Si el repo está vacío, tratá la primera publicación como bootstrap: no asumas que existe `main`, historial, tests ni Pages configurado.
8. Si hay una instrucción del usuario para una tarea concreta, cumplila sin perder estas reglas de seguridad y entrega.

## 2. Prioridad de GitHub Pages y Settings

Para cualquier proyecto nuevo con sitio estático o frontend publicable en Pages:

- **Obligatorio desde la primera respuesta sobre creación/publicación:** entregar el enlace directo a Settings de Pages del repo (`https://github.com/OWNER/REPO/settings/pages`) y decir qué seleccionar. No esperar a que el usuario lo pida ni dejarlo para una respuesta posterior.
- La configuración preferida de POPUPS es: **Build and deployment → Source: Deploy from a branch → Branch: `main` → Folder: `/(root)` → Save**. El `PUBLICAR.bat` debe dejar `index.html` y recursos en la raíz para que esta opción funcione.
- **Secuencia para repo vacío:** compartir el enlace de Settings y la instrucción desde el comienzo; explicar que la rama no aparecerá hasta subir el commit inicial. El usuario ejecuta el BAT para crear `main`; luego abre el mismo enlace de Settings, elige `main` y `/(root)`, pulsa Save y recién entonces Pages publica el sitio.
- Si el proyecto compila un artefacto que no vive en la raíz, explicar antes por qué esa configuración no corresponde y proponer la alternativa apropiada. No mandar automáticamente a GitHub Actions para una página estática simple.
- No afirmar que el sitio está online porque el código se subió. Verificar la configuración, el estado de Actions si aplica y abrir la URL pública. Si hay un 404 o fallo, diagnosticarlo desde el estado real.
- No habilitar ni cambiar settings con una cuenta ajena. Guiar al propietario con el enlace exacto cuando se requiera autenticación.

## 3. Entrega estándar: ZIP + BAT

El usuario prefiere una entrega para Windows sin abrir una terminal ni editar código. Al finalizar un cambio listo para subir:

1. Ejecutá los tests, chequeos y revisión visual disponibles.
2. Prepará un ZIP descargable con un nombre claro y distinto del paquete anterior cuando sea una nueva versión.
3. Incluí un `PUBLICAR.bat` de doble clic y un `LEEME.txt` de instrucciones breves.
4. Para un repo con historial, aplicá el protocolo de `docs/FLUJO-ZIP-BAT.md`: un bundle Git con el commit de esa entrega, basado en el último `origin/main`; BAT clona el repo actual, trae el bundle, aplica el commit sin sobrescribir la rama y hace push.
5. Para un repo nuevo/vacío, usá un BAT de bootstrap que clone el repo vacío, cree `main`, copie el contenido inicial empaquetado, haga un commit y push. No intentes crear un bundle con padre inexistente.
6. Si el repo cambió y el cherry-pick/push no es seguro, abortá sin publicar y prepará otra entrega basada en el estado actual. Nunca pidas al usuario resolver conflictos a mano.
7. No empaquetes credenciales, `.git/config`, archivos de autenticación ni secretos. Dejá que Git Credential Manager abra la autenticación oficial de GitHub.
8. No afirmes haber publicado si el usuario no ejecutó el BAT o si no se pudo verificar el push.

## 4. Píldora POPUPS obligatoria

- Usá el logo oficial de `assets/popups-logo.png` de este playbook; no lo redibujes ni lo sustituyas por una letra genérica.
- La píldora se coloca **al final del contenido, junto al pie** de todas las páginas públicas del proyecto. En una app multipantalla, debe aparecer al final de cada vista pública cuando corresponda.
- Debe enlazar al portfolio oficial: `https://somospopups.github.io/Portfolio/`, abrir de forma segura en otra pestaña (`target="_blank" rel="noopener"`) y tener texto accesible.
- Adaptá tamaño, fondo, borde y microcopy a la estética del proyecto, pero preservá la marca/logo oficial y el enlace. No la tapes con otros elementos ni la elimines en una página nueva.
- Usá el fragmento y las notas de `docs/PILDORA-POPUPS.md` como base.

## 5. Calidad del producto y prioridad de opciones gratuitas

- **La opción por defecto siempre es gratuita.** Priorizá herramientas, hosting, APIs y planes con costo cero que cubran la necesidad razonablemente. No des por hecho que el usuario acepta pagar.
- Antes de proponer o integrar cualquier servicio con costo, consultá explícitamente: **«¿Querés que busque una opción gratuita o evaluamos una de pago?»**. No avances con la alternativa paga hasta recibir aprobación clara.
- Si no existe una alternativa gratis adecuada, o el plan gratis tiene límites importantes, explicá límites, riesgos de consumo, vencimiento o posibles cargos, y pedí autorización antes de crear cuentas, activar facturación o continuar con una opción paga. Nunca ingreses datos de tarjeta ni habilites billing.
- Priorizá experiencia móvil, accesibilidad básica, estados vacíos/errores, botones claros y carga razonable.
- No introduzcas librerías o servicios externos si un sitio estático simple resuelve la tarea.
- **No entregues interfaces con apariencia genérica de IA.** Para cada frontend, definí una dirección de arte específica y aplicá los skills de `skills/`; evitá como defaults los patrones genéricos listados allí. La interfaz debe sentirse hecha para ese negocio, no como una plantilla repetida.
- Usá motion graphics con intención (feedback, continuidad, jerarquía o identidad), no como decoración. Respetá `prefers-reduced-motion` y comprobá que el movimiento no afecte lectura ni rendimiento.
- Antes de entregar, hacé una revisión visual real en desktop y móvil: composición, tipografía, contraste, consistencia de imágenes, responsive, interacciones, píldora POPUPS y estados vacíos/errores. Informá lo que efectivamente validaste.
- Verificá rutas relativas y recursos en la ruta de GitHub Pages del proyecto (`/<repo>/` cuando es un project site).
- Probá los flujos principales en móvil y escritorio cuando sea posible; informá claramente qué se probó y qué queda pendiente.
- Para prototipos, diferenciá claramente simulaciones de pagos, pedidos, autenticación y sincronización real. No prometas operaciones que no existen.
- No borres, reemplaces datos, cambies infraestructura o hagas operaciones irreversibles sin autorización expresa; primero explicá el impacto.
- Usá assets propios, autorizados o proporcionados por el usuario. No reutilices fotos/logos de otros negocios como si fueran propios sin permiso.

## 6. Seguridad y privacidad

- Nunca solicites ni uses tokens, contraseñas, cookies, claves privadas o códigos de recuperación pegados en el chat.
- Nunca incrustes secretos en HTML/JS público, BAT, ZIP, workflow o Git.
- Si un secreto se expone, no lo copies ni lo reutilices; recomendá revocarlo/rotarlo y seguí con un flujo de autenticación seguro.
- Considerá que todo dato guardado en un repo público es público y permanente en el historial.

## 7. Comunicación y enlaces

- Explicá el resultado con lenguaje simple, en español rioplatense si el usuario escribe así.
- Al empezar la publicación de un sitio, priorizá compartir el link directo a **Settings → Pages** y la configuración exacta solicitada.
- **Cada respuesta finaliza con una sección de enlaces directos útiles**, según el estado real: ZIP/entregable, repo, Settings de Pages, Actions, preview y URL pública.
- Si la web aún no está publicada, decilo con claridad y no presentes la URL final como funcional. Si una acción depende del usuario, indicá el paso mínimo concreto.
