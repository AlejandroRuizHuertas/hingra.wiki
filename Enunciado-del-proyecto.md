# Gestión de boxes
Una cadena de talleres de coches quiere automatizar el proceso de reservas de boxes, así como la gestión
de piezas de recambio en el almacén que se usan en cada reparación. 
Los mecánicos usan estas piezas para
la reparación de cada una de las averías; estos recambios deben ser repuestos en el almacén a medida que
se van terminando, para poder asegurar que las reparaciones se hacen en el mínimo tiempo posible y así
garantizar la satisfacción del cliente.
## Reserva de boxes
Los clientes de los talleres pueden llamar por teléfono para reservar un box, y le atenderá el jefe de taller.
El jefe de taller tiene a su disposición una aplicación donde aparecen los diez turnos que cada box tiene al
día. Si el usuario llega con tiempo al taller se le asigna el box y el jefe de taller lo marca como ocupado y le
asigna un mecánico; si el cliente se retrasa al menos 20 minutos al llegar al box, el sistema cancela
inmediatamente la reserva y la pone en estado de disponible. Para la cadena de talleres es muy importante
saber cuánto tiempo pasa cada usuario en el box, que puede estar en alguno de los siguientes estados:

• **Libre**: si nadie la ha reservado

• **Reservada**: si alguien ha hecho una reserva

• **Ocupada**: cuando los mecánicos están usando el box

• **Pidiendo**: Si el mecánico está elaborando una lista de repuesto que se necesita

• **En espera de respuesta**: si los mecánicos están esperando los repuestos necesarios

• **Servidos**: si los mecánicos están reemplazando las piezas que han pedido

• **Esperando la cuenta**: si los clientes están satisfechos con la reparación y han pedido la cuenta.

• **Pagando**: si los clientes ya tienen la cuenta en el box.

• **En Preparación**: cuando los clientes se han retirado del box, y los mecánicos están preparando para que vuelva a estar libre.

Todas estas transacciones deben almacenarse para poder ser analizadas convenientemente, de cara a
mejorar el servicio de la cadena de talleres.

## Pedidos de las piezas de recambio
Una vez que los clientes han dejado su coche en el box, los mecánicos asignados lo inspeccionan para
realizar un diagnóstico. Los mecánicos disponen de dispositivos que les dan soporte en la gestión de los
boxes, y les permiten secuenciar los estados; incluso puede avisarles para que acudan a el box cuando haya
transcurrido un tiempo prefijado para cada uno de los estados. Los mecánicos deben esperar un tiempo de
cortesía (este parámetro forma parte del sistema de calidad en la atención a los clientes), y son
cuidadosamente seleccionados por la dirección de la cadena de talleres.
Cuando el mecánico entra en un box, debe seleccionar el número de box en el dispositivo, y
automáticamente se guarda la hora en la que empieza a dedicarle atención a los clientes en cada uno de
los estados. Los mecánicos evalúan la avería y generan una lista con las piezas de recambio que pueden
necesitar para proceder a la reparación; cada lista consiste en un conjunto de códigos que codifican las
piezas que deben cambiarse. El mecánico tendrá a su disposición información sobre la disponibilidad de
cada una de las piezas compatibles que se podrían utilizar en la reparación, para dado el caso, aconsejar
oportunamente a los clientes. Cuando el mecánico valida que es factible proceder a la reparación de la
avería, el sistema comprobará que en almacén hay disponibilidad de todas las piezas de recambio que
pueden hacer falta, da por cerrada la lista y lanza la petición al almacén para que las traigan al box.
Cuando las piezas están disponibles en el box, los mecánicos empiezan con la reparación en un plazo no
superior al establecido, y pueda terminarse la reparación.

## Box, Almacén y Control de piezas de respuestas
En Almacén se realiza una previsión de las piezas que más se cambian; como se suele saber a priori las
piezas que suele tener cada reparación, y en función de la previsión realizada, se aprovisiona el almacén y
se actualiza la base de datos de almacén con las cantidades necesarias de las piezas que se suelen usar en
cada reparación.
Desde los boxes se actualiza el almacén de piezas disponibles (stock) cada vez que se procede a la
reparación de un coche; cuando las reservas de una determinada pieza de recambio caen por debajo de un
determinado umbral de calidad, el sistema lanza una alarma a almacén para que aprovisione más piezas.
Es fundamental para el almacén llevar un control de las piezas empleadas en las reparaciones efectuadas
cada día para optimizar la toma de decisión para la previsión de las reparaciones.

## Pago y liberación del box
Cuando los clientes han terminado, piden al mecánico la cuenta, momento en el cual, se cierra
definitivamente el pedido del box y se establece el estado del box a “esperando la cuenta”. El mecánico
solicita al sistema que imprima la cuenta que consistirá en todas las piezas reemplazadas y la mano de obra
que se han empleado. Los clientes pueden pagar la cuenta en efectivo o usando tarjeta de crédito. Una vez
que se ha confirmado el pago, el box pasa a estar en el estado de “en preparación” hasta que los mecánicos
terminan de prepararlo, que la marcarán como “Libre”.

## Realización de estadísticas
La cadena de talleres está interesada en la realización de determinadas estadísticas, tales como:
1. Tiempo medio de espera para asignar un box,
2. Tiempo medio de reparación de las averías,
3. Tiempo medio de generación de la cuenta,
4. Tiempo medio de preparación para que quede el box libre.
Todas estas estadísticas se pueden generar por talleres, o por ciudad.