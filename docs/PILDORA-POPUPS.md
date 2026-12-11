# Píldora POPUPS al pie

El crédito de POPUPS acompaña cada proyecto público. Se coloca al final del contenido, en el pie, con el logo oficial proporcionado por el propietario.

## Reglas visuales y de enlace

- Asset oficial: `assets/popups-logo.png` (recorte del archivo original entregado). Mantener también `assets/popups-logo-original.png` como fuente.
- Enlace: `https://somospopups.github.io/Portfolio/`.
- Abrir en otra pestaña con `target="_blank" rel="noopener"`.
- Texto accesible, incluyendo “POPUPS”.
- Fondo oscuro, borde claro, el acento verde neón del logo y un estilo tipo sticker/píldora; adaptar proporciones al proyecto.
- Situarla al final del footer en cada página pública o vista pública del sistema. Revisarla en escritorio y móvil.
- No tapar contenido ni fijarla sobre controles importantes. La ubicación base es el final de la página, salvo que el diseño aprobado por el propietario indique otra cosa.
- No reemplazar el logo por una letra, emoji o marca generada. No alterar su forma ni proporción.

## HTML de referencia

```html
<div class="popups-credit">
  <a class="popups-credit__link"
     href="https://somospopups.github.io/Portfolio/"
     target="_blank" rel="noopener"
     aria-label="Desarrollado por POPUPS — visitar el portfolio">
    <img src="assets/popups-logo.png" alt="POPUPS" class="popups-credit__logo">
    <span class="popups-credit__copy">
      <strong>Tu experiencia, a tu ritmo.</strong>
      <small>Desarrollado por <b>POPUPS</b> ↗</small>
    </span>
  </a>
</div>
```

## CSS base adaptable

```css
.popups-credit { display:flex; justify-content:center; padding:1rem 1rem 1.4rem; }
.popups-credit__link {
  display:inline-flex; align-items:center; gap:.65rem;
  padding:.38rem 1rem .38rem .42rem; border-radius:999px;
  color:#fff; background:#0b0b0b; border:2px solid #fff;
  text-decoration:none; transform:rotate(-2deg);
  box-shadow:0 5px 0 #000, 0 14px 26px -14px #000c;
  transition:transform .25s ease;
}
.popups-credit__link:hover,
.popups-credit__link:focus-visible { transform:rotate(0) scale(1.04); }
.popups-credit__link:focus-visible { outline:3px solid #C5F711; outline-offset:4px; }
.popups-credit__logo { display:block; width:96px; height:40px; object-fit:contain; }
.popups-credit__copy { display:flex; flex-direction:column; line-height:1.1; }
.popups-credit__copy strong { font-size:.9rem; }
.popups-credit__copy small { margin-top:.25rem; font-size:.58rem; letter-spacing:.14em; text-transform:uppercase; }
.popups-credit__copy b { color:#C5F711; }
@media(max-width:560px) {
  .popups-credit__logo { width:78px; height:34px; }
  .popups-credit__copy strong { font-size:.8rem; }
}
```

Ajustar `src` a la ubicación real del asset en cada repo. Evitar cargar el logo desde el repositorio playbook en producción: copiarlo al proyecto para que no dependa de un host externo.
