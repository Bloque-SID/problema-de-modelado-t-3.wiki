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
|NoIdentificación|Número de documento del instructor|Cadena de texto con tamaño menor a 11 caracteres|✔️|✔️|✔️|
|Sueldo|Sueldo que recibe un instructor mensualmente|Número natural entre 0.0 y 10000000.0||||
|Nombres|Nombre completo del instructor|Cadena de texto con tamaño menor a 50 caracteres|||✔️|
|Apellidos|Apellidos completos del instructor|Cadena de texto con tamaño menor a 50 caracteres|||✔️|

### Entidad Suscripción:
|Nombre|Suscripción|
|---|------|
|Definición|Es el modelo de pago que utiliza el gimnasio para brindar sus servicios a los clientes.|
|Tipo|Fuerte|

|Nombre|Definición|Dominio|¿Es primaria?|¿Es única?|¿Es obligatoria?|
|---|---|---|---|---|---|
|IdSuscripción|Identificador único de la suscripción|Número natural entre 1 y 500|✔️|✔️|✔️|
|Estado|Estado de la suscripción. Puede ser "activo" o "inactivo"|Una cadena de texto con 2 posibles valores: activo o inactivo|||✔️|
|Precio|Es el precio de la suscripción|Número decimal entre 0.0 y 2000000.0|||✔️|

### Entidad Acudiente:
|Nombre|Acudiente|
|---|------|
|Definición|Es la persona encargada de responder por un cliente en caso de que sufra algún percance dentro del gimnasio.|
|Tipo|Débil|

|Nombre|Definición|Dominio|¿Es primaria?|¿Es única?|¿Es obligatoria?|
|---|---|---|---|---|---|
|Nombres|Nombres del acudiente asociado a un cliente|Cadena de texto con tamaño menor a 50 caracteres|||✔️|
|Apellidos|Apellidos del acudiente asociado a un cliente|Cadena texto con tamaño menor a 50 caracteres|||✔️|
|Teléfono|Teléfono del acudiente asociado a un cliente|Cadena de texto con tamaño menor a 11 caracteres||✔️|✔️|
|Parentesco|Parentesco del acudiente asociado a un cliente|Cadena de texto con tamaño menor a 25 caracteres||✔️|✔️|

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