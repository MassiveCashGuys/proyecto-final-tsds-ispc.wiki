***
Basándose en los requerimientos funcionales del proyecto ARGBroker Demo, se solicita:

# 1- Identificar las clases del sistema, atributos y métodos.
**Clase: Inversor**

Atributos:
- id de tipo de documento
- cuit
- número de documento
- nombre
- apellido
- Tipo de documento, id de tipo de documento
- Portfolio, id portafolio
- User, user
- Tipo de inversor, id de tipo de inversor

Métodos:
* crear inversor
* modificar inversor
***

**Clase: Tipo de Inversor**

Atributos:
- id de tipo de inversor
- nombre

Métodos:
* editar nombre
***

Clase: Tipo de Documento

Atributos:
- id de tipo documento
- nombre

Métodos: 
* editar nombre
***

Clase: Transaccion

Atributos:
- id de transaccion
- fecha y hora
- cantidad acciones
- precio
- comision de broker
- transaccion 
- Accion, id de accion
- Inversor cuit
- Tipo de transaccion, id de Tipo de transaccion 

Métodos: 
* crear transaccion
***


Clase: Tipo de Transaccion

Atributos:
- id de tipo de transaccion
- nombre

Métodos: 
* editar nombre
***

Clase: User

Atributos:
- user
- contraseña
- perfil, id de perfil

Métodos: 
* crear usuario
* login
* logout
* recuperar contrasena
***

Clase: Perfil

Atributos:
- id de perfil
- nombre
- permiso, id de permiso

Métodos: 
* editar nombre
***

Clase: Permiso

Atributos:
- id de permiso
- nombre

Métodos: 
* editar nombre
***

Clase: Portafolio

Atributos:
- id de portafolio
- ganancia total
- saldo de cuenta
- perdida total

Métodos: 
* Calcular total invertido
* Listar cantidad de acciones compradas
* Calcular ganancia
* Calcular perdida
***


Clase: Detalle de Portafolio

Atributos:
- id de detalle portafolio
- cantidad de acciones compradas
- precio por accion
- monto invertido
- perdida
- ganancia
- portafolio, id de portafolio
- accion, id de accion

Métodos: 
* calcular ganancia
* calcular perdida
* cargar datos de accion
***



Clase: Accion

Atributos:
- id de accion
- simbolo
- nombre
- cantidad de compra diaria
- precio de venta actual
- cantidad de venta diaria
- apertura
- minimo diario
- maximo diario
- ultimo cierre
- cuit de la empresa

Métodos: 
* Listar acciones
***



Clase: Empresa

Atributos:
- cuit
- nombre
- razon social
***

# 2- Nombrar las clases, atributos y métodos en base a la nomenclatura acordada con el equipo.

Nuestro equipo definió utilizar las siguientes nomenclaturas:

* Clases y entidades -> Upper Camel Case. 

* Metodos -> Lower Camel Case. 

* Atributos -> minúscula y en caso de espacios en ER usar _ .

**Clase: Inversor**

Atributos:
- id_tipo_documento
- cuit
- nro_documento
- nombre
- apellido
- Tipodocumento_id_tipo_documento
- Portfolio_id_portafolio
- User_user
- Tipoinversor_id_tipo_inversor

Métodos:
* crear_inversor()
* modificar_inversor()
***

**Clase: TipoInversor**

Atributos:
- id_tipo_inversor
- nombre

Métodos:
* editar_nombre()
***

Clase: TipoDocumento

Atributos:
- id_tipo_documento
- nombre

Métodos: 
* editar_nombre()
***

Clase: Transaccion

Atributos:
- id_transaccion
- fecha_hora
- cantidad_acciones
- precio
- comision_broker
- transaccioncol
- Accion_id_accion
- Inversor_cuit
- Tipotransaccion_id_Tipo_transaccion 

Métodos: 
* crear_transaccion()
***


Clase: TipoTransaccion

Atributos:
- id_tipo_transaccion
- nombre

Métodos: 
* editar_nombre()
***

Clase: User

Atributos:
- user
- contrasena
- perfil_id_perfil

Métodos: 
* crear_usuario()
* login()
* logout()
* recuperar_contrasena()
***

Clase: Perfil

Atributos:
- id_perfil
- nombre
- permiso_id_permiso

Métodos: 
* editar_nombre()
***

Clase: Permiso

Atributos:
- id_permiso
- nombre

Métodos: 
* editar_nombre()
***

Clase: Portafolio

Atributos:
- id_portafolio
- ganancia_total
- saldo_cuenta
- perdida_total

Métodos: 
* Calcular_total_ invertido()
* Listar_cantidad_de_acciones _compradas()
* Calcular_ganancia()
* Calcular_perdida()
***


Clase: DetallePortafolio

Atributos:
- id_detalle_portafolio
- cantidad_acciones_compradas
- precio_por_accion
- monto_invertido
- perdida
- ganancia
- portafolio_id_portafolio
- accion_id_accion

Métodos: 
* calcular_ganancia()
* calcular_perdida()
* cargar_datos_de_accion()
***



Clase: Accion

Atributos:
- id_accion
- simbolo
- nombre
- cantidad_compra_diaria
- precio_venta_actual
- cantidad_venta_diaria
- apertura
- minimo_diario
- maximo_diario
- ultimo_cierre
- empresa_cuit

Métodos: 
* Listar acciones()
***



Clase: Empresa

Atributos:
- cuit
- nombre
- razon_social

***
# 4- Realizar el diagrama de Clases:
![diagrama_de_clases](https://github.com/MassiveCashGuys/proyecto-final-tsds-ispc/assets/1327770/3da35edc-51bd-4518-86fe-ab97850a7ba9)


