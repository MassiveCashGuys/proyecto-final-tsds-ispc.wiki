4_ Proceso de Normalización de la base de datos
Aplicamos el proceso de normalización de nuestra base de datos.

Primera forma normal (1FN): En este proceso identificamos las principales entidades del sistema y establecimos las claves primarias y nos aseguramos de que no existan valores repetidos ni redundantes.

Entidades identificadas:

* Inversor 
* Portafolio 
* Detalle Portafolio 
* Transacciones

Segunda forma normal (2FN): En esta parte del proceso nos aseguramos que los atributos no clave sean dependientes de las claves primarias y separamos las en otras entidades.

* Inversor
* Acción 
* Transacción
* Portafolio 
* Detalle Portafolio 
* Empresa 


Tercera forma normal (3FN): En el ultimo proceso de normalización de la base de datos nos aseguramos de que todos los atributos no clave dependen de la clave primaria o de otros atributos clave y que no dependan de un atributo a través de otro, esto eliminando dependencias transitivas. Las entidades finales son las siguientes.

* Inversor
* Tipo de Inversor 
* User 
* Perfil 
* Portafolio 
* Detalle Portafolio 
* Tipo de Documento 
* Permiso 
* Transaccion 
* Accion 
* Tipo de Transaccion 
* Empresa