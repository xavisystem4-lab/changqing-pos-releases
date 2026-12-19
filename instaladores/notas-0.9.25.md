# Chongqing POS 0.9.25

- Inventario: se corrigió que un insumo quedara en «NaN» (por ejemplo Coca regular) y que el valor del inventario saliera «$NaN». Si un insumo tenía la existencia o el costo vacíos, ahora se toman como 0 y las entradas, los ajustes y la toma de inventario vuelven a sumar bien.
- Si una toma de inventario se empezó con un insumo dañado, al aplicarla queda exactamente lo que se contó.
