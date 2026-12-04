# Chongqing POS 0.9.19

- Corrige comandas que a veces salían dos veces en cocina (la segunda minutos después). Si la impresora tardaba en confirmar, el sistema lo tomaba como error y volvía a imprimir en otro modo aunque ya se había impreso. Ahora solo reintenta cuando es seguro que no llegó nada a la impresora; si quedó en duda, avisa en pantalla en lugar de repetir.
- Un ticket a la vez por impresora: dos comandas al mismo tiempo ya no se cruzan.
- La impresión directa es más rápida: el controlador se prepara una sola vez y no en cada ticket.
