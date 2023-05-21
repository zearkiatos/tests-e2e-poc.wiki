## Entrega semana 7

|Escenario|Descripción Escenario|Herramienta|Estrategia|Herramienta Generación de datos|
|---------|---------------------|-----------|----------|-------------------------------|
|1|Ingresar al sistema correctamente y ver sitio|cypress|




Ingresar al sistema correctamente y ver sitio | cypress | Pool de datos a priori | fixture
-- | -- | -- | --
Ingreso fallido debido a correo electrónico incorrecto | cypress | Pool de datos a priori | Mockaroo
Ingreso fallido debido a contraseña incorrecta | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
Crear una nueva página | cypress | Escenario aleatorio | Faker
Crear una nueva página con campos opcionales | cypress | Pool de datos a priori | Mockaroo
Crear una página con título con caracteres especiales | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
Crear una página con una división o divider en el body | cypress | Escenario aleatorio | Faker
Crear una página con título con longitud superior al limite (255) | cypress | Pool de datos a priori | admin
Crear una página con título con longitud inferior al limite (255) | cypress | Pool de datos a priori | Mockaroo
Crear un nuevo post | cypress | Escenario aleatorio | Faker
Crear un nueva Post con campos opcionales | cypress | Pool de datos a priori | Mockaroo
Crear un Post con título con caracteres especiales | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo
Crear un post con una división o divider en el body | cypress | Escenario aleatorio | Mockaroo
Crear un Post con título con longitud superior al limite (255) | cypress | Pool de datos a priori | Mockaroo
Crear un Post con título con longitud inferior al limite (255) | cypress | Pool de datos a priori | Mockaroo
Crear un nuevo tag | cypress | Escenario aleatorio | Faker
Crear un nuevo tag con el nombre de más de 191 caracteres | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
Crear un nuevo tag con la descripción de más de 500 caracteres | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
Crear un nuevo tag con un color válido | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
Crear un nuevo tag con un color no válido | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
Invitar a un miembro a ghost | cypress | Escenario aleatorio | Faker
Invitar a un miembro a ghost con una cuenta de correo de longitud superior a la máxima (80) | cypress | Escenario aleatorio | Faker
Invitar a un miembro a ghost con un correo no válido | cypress | Escenario aleatorio | Faker
Ingresar al sistema correctamente y ver sitio | kraken | Pool de datos a priori | Mockaroo
Ingreso fallido debido a correo electrónico incorrecto | kraken | Pool de datos a priori | Mockaroo
Ingreso fallido debido a contraseña incorrecta | kraken | Pool de datos a priori | Mockaroo
Crear una nuevo tag | kraken | Escenario aleatorio | Faker
Crear un nuevo tag con el nombre de más de 191 caracteres | kraken | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
Crear un nuevo tag con la descripción de más de 500 caracteres | kraken | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
Crear un nuevo tag con un color no válido | kraken | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api

</pre>