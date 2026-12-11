# Playbook de proyectos POPUPS

Guía reusable para que una IA trabaje en los proyectos de POPUPS siguiendo el mismo flujo: entender el repo actual, construir y probar, preparar una publicación fácil con ZIP + BAT, cuidar la píldora de marca al pie y dejar todos los enlaces directos.

## Cómo usarlo al empezar cada proyecto

1. Pegale a la IA el enlace público de este repositorio.
2. Pegale el enlace del repositorio del proyecto.
3. Si ya existe un sitio, pasale también su URL pública y explicá qué cambio querés.
4. Pedile que siga `AGENTS.md` y `docs/FLUJO-ZIP-BAT.md` completos antes de tocar archivos.

Prompt listo para copiar: [`PROMPT-INICIO-IA.md`](PROMPT-INICIO-IA.md).

## Reglas no negociables

- **Settings de Pages desde la primera respuesta:** incluir siempre el enlace directo `https://github.com/OWNER/REPO/settings/pages` para un sitio estático y guiar para elegir **Deploy from a branch → `main` → `/(root)` → Save**, como en la captura de referencia. Si `main` todavía no existe porque el repo está vacío, dar el enlace igual desde el comienzo; hacer el commit/push inicial con el BAT y volver enseguida a Settings para guardar `main`/`(root)`. No esperar a que el usuario lo pida. Usar GitHub Actions solo si el proyecto realmente necesita un build o el usuario lo pide.
- **Publicación fácil:** entregar ZIP listo para extraer y `PUBLICAR.bat` listo para doble clic. El usuario no debería abrir terminal, editar código, resolver conflictos ni copiar archivos manualmente.
- **Píldora POPUPS:** usar el logo oficial de `assets/popups-logo.png`, poner la píldora al final de cada página pública del proyecto y enlazarla al [Portfolio POPUPS](https://somospopups.github.io/Portfolio/). No quitarla ni dejarla fuera de una nueva página.
- **Links al cierre:** terminar cada respuesta con enlaces directos útiles: ZIP, repo, Settings de Pages, Actions/publicación, preview y URL pública, según aplique. No inventar un enlace de preview ni decir que algo está online hasta comprobarlo.
- **Gratis primero:** usar opciones sin costo por defecto. Antes de incluir una opción paga, preguntar «¿Querés que busque una opción gratuita o evaluamos una de pago?» y esperar aprobación explícita. No activar billing ni cargos sin autorización.
- **Seguridad:** nunca pedir, escribir o guardar tokens, contraseñas, cookies, claves privadas o secretos en el chat, BAT, ZIP o repo. La autenticación se hace en GitHub/Git Credential Manager.

## Archivos principales

- [`AGENTS.md`](AGENTS.md): instrucciones obligatorias para las IAs/agentes.
- [`CONTEXTO-POPUPS.md`](CONTEXTO-POPUPS.md): perfil de la empresa, valores y portfolio público.
- `skills/`: dirección de arte, diseño de producto y motion graphics para evitar interfaces genéricas y elevar cada entrega.
- [`docs/FLUJO-ZIP-BAT.md`](docs/FLUJO-ZIP-BAT.md): procedimiento de publicación y configuración de Pages.
- [`docs/PILDORA-POPUPS.md`](docs/PILDORA-POPUPS.md): uso del logo y componente de crédito.
- [`PROMPT-INICIO-IA.md`](PROMPT-INICIO-IA.md): texto para pegar al empezar un proyecto.
- `assets/popups-logo.png`: logo oficial optimizado para la píldora.
- `assets/popups-logo-original.png`: archivo original tal como fue entregado.

## Sobre la guía

Este repo contiene el proceso, no las credenciales ni el código privado de los proyectos. Al comenzar una tarea, la IA debe comprobar el estado actual del repo destino y adaptar los pasos a lo que exista realmente.
