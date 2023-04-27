# Problema de modelado conceptual.
## Descripción del ejemplo.

Este ejemplo es **original**. La idea que tuvimos como equipo fue la de adaptar e implementar los modelos de datos que manejan los diferentes gimnasios en la ciudad de Cali, basándonos también en nuestras experiencias personales.

## Modelos conceptuales.
### Modelo conceptual usando la notación de Chen.
El enlace al modelo conceptual del ejemplo usando la notación de Chen se encuentra [en el siguiente enlace.](https://drive.google.com/file/d/1h7NzFOnP2HZ8ZSzdpOk1uNiFU8zcygUr/view?usp=sharing)
### Modelo conceptual usando Datamodeler.

## Formato de especificación de las entidades, atributos.
### Entidad Cliente:
|Nombre|Cliente|
|---|------|
|Definición|Es la persona que va a pagar por una suscripción para poder entrenar en el gimnasio.|
|Tipo|Fuerte|

|Nombre|Definición|Dominio|¿Es primaria?|¿Es única?|¿Es obligatoria?|
|---|---|---|---|---|---|
|idCliente|
|Nombres|
|Apellidos|
|Edad|

### Entidad Instructor:
|Nombre|Instructor|
|---|------|
|Definición|Es la persona encargada de entrenar a uno o varios clientes del gimnasio.|
|Tipo|Fuerte|

|Nombre|Definición|Dominio|¿Es primaria?|¿Es única?|¿Es obligatoria?|
|---|---|---|---|---|---|
|NoIdentificación|
|Sueldo|
|Nombres|
|Apellidos|

### Entidad Suscripción:
|Nombre|Suscripción|
|---|------|
|Definición|Es el modelo de pago que utiliza el gimnasio para brindar sus servicios a los clientes.|
|Tipo|Fuerte|

|Nombre|Definición|Dominio|¿Es primaria?|¿Es única?|¿Es obligatoria?|
|---|---|---|---|---|---|
|IdSuscripción|
|Estado|
|Precio|

### Entidad Acudiente:
|Nombre|Acudiente|
|---|------|
|Definición|Es la persona encargada de responder por un cliente en caso de que sufra algún percance dentro del gimnasio.|
|Tipo|Débil|

|Nombre|Definición|Dominio|¿Es primaria?|¿Es única?|¿Es obligatoria?|
|---|---|---|---|---|---|
|Nombre|
|Apellido|
|Teléfono|
|Parentesco|

### Entidad TipoSuscripción:
|Nombre|TipoSuscripción|
|---|------|
|Definición|Representa el tiempo de vida de una suscripción de acuerdo a los tipos de pagos que se realizan. Es decir, pagos mensuales, trimestrales, semestrales, etc.
|Tipo|Secundaria|

|Nombre|Definición|Dominio|¿Es primaria?|¿Es única?|¿Es obligatoria?|
|---|---|---|---|---|---|
|Mensual|
|Trimestral|
|Semestral|
|Anual|

## Transformación paso a paso del modelo ER a un esquema relacional.

## Prompts de ChatGPT.