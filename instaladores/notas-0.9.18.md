# Chongqing POS 0.9.18

- Bowls: ya no salen como comanda en la impresora de cocina al pedir la cuenta o cobrar. Cada bowl lleva su propio ticket de bowl desde que se pesa. En la orden aparece «Ticket de bowl».
- Ajustes → Datos del restaurante: el nombre, RFC, teléfono, dirección y mensaje al pie ahora sí se guardan y salen en el ticket, la precuenta y el corte. Valida que el RFC sea correcto.
- Historial de turnos: nueva columna «Fecha» y selector de mes (se ve mes por mes, con número de turnos y ventas del mes). El historial no se borra: se guarda completo.
- Inventario de bebidas: si un producto no tiene receta, al venderlo se descuenta el insumo que se llama igual (ej. «Coca Cola» descuenta «Coca-Cola»). En Menú → Editar producto se puede escoger a mano qué insumo y cuánto descuenta por cada venta.
