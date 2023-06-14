# Problema de modelado conceptual.
## Descripción del ejemplo.

Este ejemplo es **original**. La idea que tuvimos como equipo fue la de adaptar e implementar los modelos de datos que manejan los diferentes gimnasios en la ciudad de Cali, basándonos también en nuestras experiencias personales.

## Modelos conceptuales.
### Modelo conceptual usando la notación de Chen.
El enlace al modelo conceptual del ejemplo usando la notación de Chen se encuentra [en el siguiente enlace.](https://drive.google.com/file/d/1h7NzFOnP2HZ8ZSzdpOk1uNiFU8zcygUr/view?usp=sharing)
### Modelo conceptual usando Datamodeler.
El proyecto en datamodeler se encuentra en este mismo repositorio.


![](https://github.com/Bloque-SID/problema-de-modelado-t-3/blob/main/Ejercicio%20Gym/Gym%20image.png)



## Formato de especificación de las entidades, atributos.
### Entidad Cliente:
|Nombre|Cliente|
|---|------|
|Definición|Es la persona que va a pagar por una suscripción para poder entrenar en el gimnasio.|
|Tipo|Fuerte.|

|Nombre|Definición|Dominio|¿Es primaria?|¿Es única?|¿Es obligatoria?|
|---|---|---|---|---|---|
|NoId|Número de documento del cliente.|Cadena de texto con tamaño menor a 11 caracteres.|✔️|✔️|✔️|
|Nombres|Nombre(s) completos del cliente.|Cadena de texto con tamaño menor a 50 caracteres.|||✔️|
|Apellidos|Apellidos completos del cliente.|Cadena de texto con tamaño menor a 50 caracteres.|||✔️|
|Edad|Edad del cliente.|Número natural entre 18 y 90.|||✔️|

### Entidad Instructor:
|Nombre|Instructor|
|---|------|
|Definición|Es la persona encargada de entrenar a uno o varios clientes del gimnasio.|
|Tipo|Fuerte.|

|Nombre|Definición|Dominio|¿Es primaria?|¿Es única?|¿Es obligatoria?|
|---|---|---|---|---|---|
|NoIdentificación|Número de documento del instructor.|Cadena de texto con tamaño menor a 11 caracteres.|✔️|✔️|✔️|
|Sueldo|Sueldo que recibe un instructor mensualmente.|Número natural entre 0.0 y 10000000.0|||✔️|
|Nombres|Nombre(s) completos del instructor.|Cadena de texto con tamaño menor a 50 caracteres.|||✔️|
|Apellidos|Apellidos completos del instructor.|Cadena de texto con tamaño menor a 50 caracteres.|||✔️|

### Entidad Suscripción:
|Nombre|Suscripción|
|---|------|
|Definición|Es el modelo de pago que utiliza el gimnasio para brindar sus servicios a los clientes.|
|Tipo|Fuerte.|

|Nombre|Definición|Dominio|¿Es primaria?|¿Es única?|¿Es obligatoria?|
|---|---|---|---|---|---|
|IdSuscripción|Identificador único de la suscripción.|Número natural entre 1 y 5000.|✔️|✔️|✔️|
|Estado|Estado de la suscripción.|Una cadena de texto con tamaño menor a 9 caracteres. Solo admite los siguiente 2 valores: "Activo" o "Inactivo".|||✔️|
|Precio|Es el precio de la suscripción.|Número decimal entre 0.0 y 2000000.0|||✔️|

### Entidad Acudiente:
|Nombre|Acudiente|
|---|------|
|Definición|Es la persona encargada de responder por un cliente en caso de que sufra algún percance dentro del gimnasio.|
|Tipo|Débil.|

|Nombre|Definición|Dominio|¿Es primaria?|¿Es única?|¿Es obligatoria?|
|---|---|---|---|---|---|
|Nombres|Nombre(s) del acudiente asociado a un cliente.|Cadena de texto con tamaño menor a 50 caracteres.|||✔️|
|Apellidos|Apellidos del acudiente asociado a un cliente.|Cadena texto con tamaño menor a 50 caracteres.|||✔️|
|Teléfono|Teléfono del acudiente asociado a un cliente.|Cadena de texto con tamaño menor a 11 caracteres.||✔️|✔️|
|Parentesco|Parentesco del acudiente asociado a un cliente.|Cadena de texto con tamaño menor a 25 caracteres.|||✔️|

### Entidad TipoSuscripción:
|Nombre|TipoSuscripción|
|---|------|
|Definición|Representa el tiempo por el que un cliente puede comprar una suscripción. Es decir, pagos mensuales, trimestrales, semestrales, etc.
|Tipo|Secundaria.|

|Nombre|Definición|Dominio|¿Es primaria?|¿Es única?|¿Es obligatoria?|
|---|---|---|---|---|---|
|IdTipoSuscripción|Es el identificador del tipo de la suscripción.|Número natural entre 1 y 4.|✔️|✔️|✔️|
|Tipo|Representa el tiempo de vida de una suscripción de acuerdo al tipo de pago que se realiza.|Cadena de texto con tamaño menor a 11 caracteres. Solo admite los siguientes valores: "Mensual", "Trimestral", "Semestral" y "Anual".||✔️|✔️|

## Transformación paso a paso del modelo ER a un esquema relacional.
Las llaves primarias se representarán subrayadas, las llaves foráneas estarán en cuadros de color azul. Se usará el algoritmo de transformación proporcionado en el curso:

## Paso 1
**avillota: acudiente es una entidad débil que debe ser transformada en el paso 2**
![image](https://user-images.githubusercontent.com/94185605/235264799-99aa133b-d2c7-4ad5-ae87-3733184ec1d6.png)

## Paso 2
**avillota: suscripción es una entidad que debe ser transformada en el paso 1**
![image](https://user-images.githubusercontent.com/94185605/235264212-8f2e0b74-90fc-4f60-b77c-88fbe71f2007.png)

## Paso 3
![image](https://user-images.githubusercontent.com/94185605/235264419-cfebeda5-543c-4d9d-b393-5f513d2a3487.png)

## Paso 4
![image](https://user-images.githubusercontent.com/94185605/235265004-5d6ccb0c-ce73-4690-8171-9b9ff5b3b98f.png)
![image](https://user-images.githubusercontent.com/94185605/235265019-dbc705d0-c2c6-4fe3-99f2-78aebc5c6b4d.png)

## Paso 5
![image](https://user-images.githubusercontent.com/94185605/235265347-4daf4ea6-aa84-4296-b904-9d23f988fa53.png)


## Prompts de ChatGPT.
<img width="758" alt="image" src="https://user-images.githubusercontent.com/78438087/235225233-3e92b612-96ae-4713-aeb6-2fe3750c0fae.png">
<img width="745" alt="image" src="https://user-images.githubusercontent.com/78438087/235225317-64ad3cc7-4e87-47f9-bc47-60cd0fff1d7b.png">
<img width="710" alt="image" src="https://user-images.githubusercontent.com/78438087/235225361-ce0830aa-19a5-4eb5-bdae-32bc916f7105.png">
<img width="745" alt="image" src="https://user-images.githubusercontent.com/78438087/235225416-d6d08b20-4966-45a8-9e20-bd54d06d32a3.png">
<img width="692" alt="image" src="https://user-images.githubusercontent.com/78438087/235225473-bc4b8af5-133b-466c-9808-5ab573d57e20.png">
<img width="641" alt="image" src="https://user-images.githubusercontent.com/78438087/235225518-00f28bcb-3c67-4781-9030-70335937e169.png">
<img width="713" alt="image" src="https://user-images.githubusercontent.com/78438087/235225577-d989f401-a8f8-4ad1-8358-163b3f594811.png">
<img width="678" alt="image" src="https://user-images.githubusercontent.com/78438087/235225674-c39d818f-5d7d-4c4d-9ed6-a26f07e24842.png">
<img width="682" alt="image" src="https://user-images.githubusercontent.com/78438087/235225733-7b07e714-d744-4b70-a402-fe6124014e38.png">
<img width="610" alt="image" src="https://user-images.githubusercontent.com/78438087/235225789-d81c9518-0f75-43f5-a505-3bb61b540309.png">
<img width="684" alt="image" src="https://user-images.githubusercontent.com/78438087/235225876-3e4a2f7b-76ed-47a6-9964-1a47c26a3894.png">
<img width="656" alt="image" src="https://user-images.githubusercontent.com/78438087/235225920-2b54572a-302a-4fd7-8d6d-72cc326fbe2a.png">
<img width="684" alt="image" src="https://user-images.githubusercontent.com/78438087/235226057-7faf287c-fc51-43cb-b7f5-2c6d7ffcfc5b.png">
<img width="654" alt="image" src="https://user-images.githubusercontent.com/78438087/235226109-284ce927-7588-4423-b153-f70e28571447.png">
<img width="556" alt="image" src="https://user-images.githubusercontent.com/78438087/235226181-885662a7-0fd3-4cb5-8a67-868b7d11acae.png">
<img width="666" alt="image" src="https://user-images.githubusercontent.com/78438087/235226247-1a033d8f-21e4-4270-bf2a-7ecec8dc5115.png">
<img width="626" alt="image" src="https://user-images.githubusercontent.com/78438087/235226328-13e05324-48a9-48e9-bb19-9a272c405650.png">
<img width="620" alt="image" src="https://user-images.githubusercontent.com/78438087/235226380-cd1d8324-13fa-46cf-83fd-ead364cc3ef2.png">
<img width="588" alt="image" src="https://user-images.githubusercontent.com/78438087/235226428-2eb0259b-affe-4eb2-888a-ec8aa30e9a37.png">
<img width="670" alt="image" src="https://user-images.githubusercontent.com/78438087/235226514-f341c48f-ce64-4371-9ad5-12510b3fa28d.png">
<img width="526" alt="image" src="https://user-images.githubusercontent.com/78438087/235226555-50657346-94cc-41d1-8af1-ec6a837c6a6f.png">
<img width="675" alt="image" src="https://user-images.githubusercontent.com/78438087/235226604-2549e308-048d-4f28-bbc0-08f486842df8.png">
<img width="617" alt="image" src="https://user-images.githubusercontent.com/78438087/235226652-64094c21-1dbc-4c43-844e-0dc84ca0db4e.png">
<img width="579" alt="image" src="https://user-images.githubusercontent.com/78438087/235226715-611caf59-2336-4daf-ad81-7ab5daf83e5a.png">
<img width="675" alt="image" src="https://user-images.githubusercontent.com/78438087/235226826-71aa24e4-cbfd-45a0-a226-e54f3349aec9.png">
<img width="571" alt="image" src="https://user-images.githubusercontent.com/78438087/235226861-39cbd7dc-a9bd-4146-8c5a-d6af400bbe84.png">
<img width="656" alt="image" src="https://user-images.githubusercontent.com/78438087/235226913-4994d6c1-4535-49a5-91c9-8b8e64b46be1.png">
<img width="599" alt="image" src="https://user-images.githubusercontent.com/78438087/235226971-e75ecd79-a45c-478a-9a4e-96e573c0beac.png">
<img width="656" alt="image" src="https://user-images.githubusercontent.com/78438087/235227026-35775d4e-4471-4a8f-ad8c-e4819995db09.png">
<img width="623" alt="image" src="https://user-images.githubusercontent.com/78438087/235227080-1b927d72-1e5d-447c-afba-48c19d42739f.png">
<img width="600" alt="image" src="https://user-images.githubusercontent.com/78438087/235227164-ed71177c-a9e6-4eea-8972-271f95f522d1.png">
<img width="550" alt="image" src="https://user-images.githubusercontent.com/78438087/235227199-d40271e6-19c0-4aa8-a7d6-6402b161a067.png">
<img width="652" alt="image" src="https://user-images.githubusercontent.com/78438087/235227250-a337f351-36ab-4ed6-b1d9-69204c5703f5.png">
<img width="637" alt="image" src="https://user-images.githubusercontent.com/78438087/235227314-d7b4eec3-312c-4c18-934d-8fc1267b2731.png">
<img width="687" alt="image" src="https://user-images.githubusercontent.com/78438087/235227378-95e7a947-c20e-4b40-bf9f-92345c57bf12.png">
<img width="647" alt="image" src="https://user-images.githubusercontent.com/78438087/235227419-616a73fe-1e58-4958-8c72-cacac7e1c9c2.png">
<img width="654" alt="image" src="https://user-images.githubusercontent.com/78438087/235227457-298e9f38-1a21-4d2b-a6d2-225ed83badac.png">
<img width="605" alt="image" src="https://user-images.githubusercontent.com/78438087/235227498-aad4f002-5284-4165-98dd-c7ef86555933.png">
<img width="658" alt="image" src="https://user-images.githubusercontent.com/78438087/235227533-bf283eac-e512-467f-afce-4df3b6409c2f.png">
<img width="626" alt="image" src="https://user-images.githubusercontent.com/78438087/235227602-9c8f087e-74bf-4ac8-9119-3e5314e38651.png">
<img width="595" alt="image" src="https://user-images.githubusercontent.com/78438087/235227644-b075ebd4-31e6-4009-98fe-e329640d2d42.png">
<img width="642" alt="image" src="https://user-images.githubusercontent.com/78438087/235227674-c38518e3-a6cb-41ee-9e48-39f0fa83a3b9.png">
<img width="654" alt="image" src="https://user-images.githubusercontent.com/78438087/235227707-96a173dc-617b-4d6e-8e13-de6065edf60a.png">
