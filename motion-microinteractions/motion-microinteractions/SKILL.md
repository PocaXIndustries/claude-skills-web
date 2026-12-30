---
name: motion-microinteractions
description: Aplica transiciones CSS y animaciones ligeras con buen FPS, timing natural y soporte obligatorio para prefers-reduced-motion.
---


# Motion & Microinteractions


## Reglas de movimiento
- Anima principalmente `transform` y `opacity`; evita animar `width`, `height`, `top`/`left` o `box-shadow` pesados en bucle.
- Usa curvas `cubic-bezier` cortas (150ms–350ms para UI; entradas suaves sin retrasos eternos).
- Respeta siempre `@media (prefers-reduced-motion: reduce)` desactivando desplazamientos bruscos.
- Nunca bloquees la lectura ni ocultes contenido crítico esperando scroll.


## Entregables
- Tokens de duración y easing en CSS.
- Interacciones táctiles claras para móvil (sin depender de `:hover` para funciones críticas).