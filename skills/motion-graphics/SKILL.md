# Skill: Motion graphics e interacción

## Misión

Usar movimiento para explicar una transición, responder a una acción, dar identidad o guiar la atención. El movimiento debe sentirse diseñado para el producto; nunca ser decoración automática.

## Principios

- Cada animación tiene una intención observable: feedback, orientación, continuidad, jerarquía o carácter.
- Prioriza microinteracciones breves y con buen timing; reserva animaciones largas para momentos que lo justifican.
- Mantén consistencia de easing, duración, dirección y distancia entre interacciones equivalentes.
- No bloquees contenido ni navegación para completar animaciones.
- Evita animaciones de scroll, rebotes, parallax, reveals y loops por defecto; úsalos solo con un concepto claro.
- Conserva rendimiento: transforma `opacity`/`transform` cuando sea adecuado, limita efectos costosos y no animes grandes superficies sin necesidad.
- Respeta `prefers-reduced-motion: reduce`; ofrece una experiencia funcional sin movimiento esencial.
- Considera batería, conectividad, dispositivos modestos y uso con una sola mano.
- El movimiento debe reforzar la dirección de arte; no agregar motion al final como adorno.

## Revisión

Probar movimiento real en navegador, a velocidad normal y con reducción de movimiento activada. Revisar que las animaciones no oculten CTA, causen cambios de layout o afecten la lectura. Si el producto no necesita movimiento, la decisión correcta puede ser no animar.
