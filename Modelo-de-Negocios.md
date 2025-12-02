# Modelo de Negocios

### Problema/dolor del cliente
En un local de sushi, así como en cualquier local de venta para particulares mediante retiro o delivery, hay ciertas tareas que son necesarias para mantener el negocio funcionando, pero que haciéndolas a mano pueden llegar a ser muy tediosas:
- Atender llamadas o canales de chat para tomar y confirmar los pedidos.
- Confirmar pagos manualmente antes de empezar a armar un pedido.
- Indicar a la cocina que deben empezar a armar el pedido.
- Informar desde cocina hacia despacho que el pedido está listo.
- Mantener un seguimiento del estado del despacho.
- Control de inventario.
- Actualizar el catálogo de productos disponibles.
- Auditar el negocio sin tener registros consistentes.

### Propuesta de valor
¿Cómo mitigamos estos dolores del dueño del local y sus trabajadores? Proveemos al local una solución informática enfocada en centralizar estas tediosas tareas en un servicio web fácil de usar y administrar.
- Automatización de la caja: El usuario paga de forma digital, automatizándose el proceso de registro de pago y orden de pedido para la cocina.
- Seguimiento del despacho: Automatizamos el proceso de despacho, el personal de delivery recibe una notificación para retirar el pedido y la información de envío ya la agregó el mismo usuario durante la compra. El repartidor puede administrar los pedidos y se mantendrá un registro en nuestro sistema centralizado.
- Control absoluto sobre el negocio: Los administradores son capaces de controlar el inventario y actualizar el catálogo disponible, que se verá reflejado inmediatamente para los clientes. También podrán controlar accesos, permisos y cuentas para los distintos trabajadores del local.

### Público objetivo
Entre nuestros potenciales clientes se encuentran locales pequeños y medianos de sushi. Los locales grandes (cadenas con múltiples locales) probablemente tengan sus soluciones ya implementadas a medida.

### Tamaño de mercado
De acuerdo a una publicación de *XBREIN*, al año 2024 existían 5.183 locales de sushi, de los cuales el 97.2% corresponden a locales no pertenecientes a grandes cadenas, dejándonos con unos 5030 locales objetivo.
Una meta factible y muy lograble a corto plazo es quedarnos con el 2% de esta cifra: 100 locales.

### Modelo de ingresos
Nuestro modelo consiste en un modelo Business to Business, vendiendo el software como un SaaS aprovechando la disponibilidad de nubes a bajo costo. ¿Qué venderemos? El acceso a una instancia personalizada para el local respectivo mediante suscripción mensual, hosteada en DigitalOcean.
Cobraremos en base a tiers correspondientes al tamaño del local con expansiones disponibles en cualquier momento:
- Tier 1, *Emprendimiento*: $ 20.000 mensual
    - 1 cuenta de administrador.
    - 1 cuenta de cajero.
    - 5 cuentas de delivery.
- Tier 2, *Pequeña empresa*: $ 40.000 mensual
    - 2 cuentas de administrador.
    - 4 cuentas de cajero.
    - 10 cuentas de delivery.
- Tier 3, *Mediana empresa*: $ 80.000 mensual
    - 4 cuentas de administrador.
    - 10 cuentas de cajero.
    - Ilimitadas cuentas de delivery.
Todos nuestros planes incluyen cuentas ilimitadas de clientes.
Además, se pueden pagar cuentas adicionales para cualquiera de los Tiers:
    - 1 administrador: $ 10.000
    - 1 cajero: $ 5.000
    - 1 delivery: $ 2.000
