***
Basándose en los requerimientos funcionales del proyecto ARGBroker Demo, se solicita:
***
# 1- Identificar las clases del sistema, atributos y métodos.

Clase: Inversor
---------------------------------
### Atributos:
- id_tipo_documento
- cuit
- nro_documento
- nombre
- apellido
- Tipodocumento_id_tipo_documento
- Portfolio_id_portafolio
- User_user
- Tipoinversor_id_tipo_inversor
---------------------------------
### Métodos:
* crear_inversor()
* modificar_inversor()
---------------------------------

Clase: TipoInversor
--------------------------
### Atributos:
- id_tipo_inversor
- nombre
--------------------------
### Métodos:
* editar_nombre()
--------------------------

Clase: TipoDocumento
--------------------------
### Atributos:
- id_tipo_documento
- nombre
--------------------------
### Métodos: 
* editar_nombre()
--------------------------

Clase: Transaccion
--------------------------
### Atributos:
- id_transaccion
- fecha_hora
- cantidad_acciones
- precio
- comision_broker
- transaccioncol
- Accion_id_accion
- Inversor_cuit
- Tipotransaccion_id_Tipo_transaccion 
--------------------------
### Métodos: 
* crear_transaccion()
--------------------------


Clase: TipoTransaccion
--------------------------
### Atributos:
- id_tipo_transaccion
- nombre
--------------------------
### Métodos: 
editar_nombre()
--------------------------

Clase: User
--------------------------
### Atributos:
- user
- contrasena
- perfil_id_perfil
--------------------------
### Métodos: 
crear_usuario()
login()
logout()
recuperar_contrasena()
--------------------------

Clase: Perfil
--------------------------
### Atributos:
- id_perfil
- nombre
- permiso_id_permiso
--------------------------
### Métodos: 
editar_nombre()
--------------------------

Clase: Permiso
--------------------------
### Atributos:
- id_permiso
- nombre
--------------------------
### Métodos: 
editar_nombre()
--------------------------

Clase: Portafolio
-----------------------
### Atributos:
- id_portafolio
- ganancia_total
- saldo_cuenta
- perdida_total
-----------------------
### Métodos: 
Calcular_total_ invertido()
Listar_cantidad_de_acciones _compradas()
Calcular_ganancia()
Calcular_perdida()
-----------------------


Clase: DetallePortafolio
--------------------------
### Atributos:
- id_detalle_portafolio
- cantidad_acciones_compradas
- precio_por_accion
- monto_invertido
- perdida
- ganancia
- portafolio_id_portafolio
- accion_id_accion
--------------------------
### Métodos: 
calcular_ganancia()
calcular_perdida()
cargar_datos_de_accion()
--------------------------



Clase: Accion
--------------------------
### Atributos:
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
--------------------------
### Métodos: 
Listar acciones()
--------------------------



Clase: Empresa
--------------------------
### Atributos:
- cuit
- nombre
- razon_social
- empresacol
--------------------------


