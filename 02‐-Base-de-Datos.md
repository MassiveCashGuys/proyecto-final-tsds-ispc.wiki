# 1_ Identificar las entidades principales del sistema
Las principales entidades del sistema son:

* **Inversor** - Corresponde a los usuarios que utilizan la aplicación
* **Acciones** - Representa la cotización de las acciones disponibles para la compra-venta en el mercado
* **Portafolios** - Panel del usuario donde puede ver el estado actual de sus acciones
* **DetallePortafolio** - Detalla cada movimiento realizado en el portafolio del usuario
* **Transacciones** - Corresponde a la operación de compra o venta del usuario

***

# 2_ Definir los atributos para cada entidad
Atributos de las entidades

**Inversor:**
* A. Tipo_Documento
* B. Numero_Documento (PK)
* C. nombre
* D. apellido
* E. email
* F. contraseña
* G. Saldo_Inicial

**Acciones:**
* A. id_accion (PK)
* B. id_empresa (FK)
* C. nombre_empresa
* D. símbolo
* E. ultimo_Operando
* F. cantidad_Compra_diaria
* G. precio_Compra_actual
* H. precio_Venta_actual
* I. cantidad_Venta_diaria
* J. apertura
* K. mínimo_diario
* L. máximo_diario
* M. ultimo_Cierre

**Portafolios:**
* A. id_Portafolio (PK)
* B. id_Inversor (FK)
* C. total_Invertido
* D. saldo_Cuenta
* E. ganancia_total
* F. perdida_total

**DetallePortafolio:**
* A. id_Detalle_Portfolio (PK)
* B. id_Portafolio (FK)
* C. id_Acción (FK)
* D. cantidad_comprada
* E. monto_invertido
* F. ganancia_accion
* G. perdida_accion

**Transacciones:**
* A. id_Transaccion (PK)
* B. id_Inversor (FK)
* C. id_Acción (FK)
* D. tipo transacción
* E. cantidad
* F. precio
* G. fecha_hora
* H. comisión

**Empresa:**
* A. cuit (PK)
* B. nombre
* B. pais
* B. ingresos_anuales

***

# 3_ Establecer las relaciones entre las entidades identificadas
* La tabla TipoDocumento tiene una relacion 1 a 1 con la tabla Inversor
* La tabla Inversor tiene una relacion 1 a 1 con la tabla User
* la tabla User tiene una relacion 1 a 1 con la tabla Perfil
* La tabla Perfil tiene una relacion 1 a 1 con la tabla Permiso
* La tabla Inversor tiene una relacion 1 a 1 con la tabla Portafolio
* La tabla Portafolio tiene una relacion 1 a M con la tabla DetallePortafolio
* la tabla Inversor tiene una relacion 1 a 1 con la tabla Transaccion
* la tabla Transaccion tiene una relacion 1 a 1 con la tabla Accion
* La tabla TipoTransaccion tiene una relacion 1 a 1 con la tabla Transaccion
* La tabla Empresa tiene una relacion M a 1 con la tabla Acciones
* La tabla TipoInversor tiene una relacion 1 a 1 con la tabla Inversor

***

# 4_ Proceso de Normalización de la base de datos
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

***

# 5_ Crear el modelo relacional resultante de la normalización

![BASE DE DATOS NORMALIZADA](https://i.postimg.cc/L5VX7QHY/336270259-598c5a40-b234-44d5-8632-f6dc282e7368.png)

***

# 6_ Documentar el diseño de la base de datos

**Descripción de las Tablas**

*Inversor

> * Descripción: Representa a los usuarios que utilizan la aplicación.
> * Atributos:
> * Tipo_Documento: Tipo de documento de identificación del inversor.
> * Numero_Documento (PK): Número de documento único del inversor.
> * nombre: Nombre del inversor.
> * apellido: Apellido del inversor.
> * email: Correo electrónico del inversor.
> * contraseña: Contraseña del inversor.
> * Saldo_Inicial: Saldo inicial asignado al inversor.
> * id_tipo_inversor (FK): Tipo de inversor (conservador, medio, agresivo).