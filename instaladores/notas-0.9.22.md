# Chongqing POS 0.9.22

- Comandas repetidas: cada comanda (por su número #) sale una sola vez en cada zona. Si algo intenta mandarla otra vez (por ejemplo al cobrar), el POS la detiene. Solo vuelve a salir con «Imprimir» desde Cocina.
- Los tickets llegan a Windows con su nombre («Comanda #12 Barra»), y los de modo gráfico también esperan su turno por impresora.
- Ajustes → Impresoras por zona → «Últimas impresiones»: lista de lo que el POS mandó a cada impresora, con hora y número de comanda.
- Ajustes → Impresoras por zona → «Cola de Windows»: muestra los tickets atorados en Windows (los que pueden salir después, repetidos) y permite quitarlos.
