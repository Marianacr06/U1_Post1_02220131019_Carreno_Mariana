VIOLACIONS SOLID 
1. SINGLE RESPOSIBILITY PRINCIPLE (EL PRICIPIO DE UNICA RESPOSABILIDAD) El OrderManager tiene multiples resposabilidades como crear pedidos, calcular impuestos
guardar en archivo, notificar, generar reporte.

2. OPEN/CLOSED PRINCIPLE(EL PRINCIPIO ABIERTO/CERRADO) Para agregar un nuevo descuento se debe modificar el metodo CreateOrder().

3. EL PRINCIPIO DE INVERSION DE DEPENDENCIA : dependen de fileWriter y system.out.

4. El codigo original usaba list<String[]> para representar pedidos, esto es mal encapsulacion porque un arreglo no protege los datos.
