## Entrega semana 7

<pre ccp_infra_version="3" ccp_infra_timestamp="1684696914303" ccp_infra_user_hash="3935256508" ccp_infra_copy_id="dc35b7e3-ebc0-48fd-b763-188a27b00e5e" data-ccp-timestamp="1684696914303" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">

Escenario | Descripción de escenario | Herramienta | Estrategía | Generación de datos
-- | -- | -- | -- | --
1 | Ingresar al sistema correctamente y ver sitio | cypress | Pool de datos a priori | fixture
2 | Ingreso fallido debido a correo electrónico incorrecto | cypress | Pool de datos a priori | Mockaroo
3 | Ingreso fallido debido a contraseña incorrecta | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
4 | Crear una nueva página | cypress | Escenario aleatorio | Faker
5 | Crear una nueva página con campos opcionales | cypress | Pool de datos a priori | Mockaroo
6 | Crear una página con título con caracteres especiales | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
7 | Crear una página con una división o divider en el body | cypress | Escenario aleatorio | Faker
8 | Crear una página con título con longitud superior al limite (255) | cypress | Pool de datos a priori | admin
9 | Crear una página con título con longitud inferior al limite (255) | cypress | Pool de datos a priori | Mockaroo
10 | Crear un nuevo post | cypress | Escenario aleatorio | Faker
11 | Crear un nueva Post con campos opcionales | cypress | Pool de datos a priori | Mockaroo
12 | Crear un Post con título con caracteres especiales | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo
13 | Crear un post con una división o divider en el body | cypress | Escenario aleatorio | Mockaroo
14 | Crear un Post con título con longitud superior al limite (255) | cypress | Pool de datos a priori | Mockaroo
15 | Crear un Post con título con longitud inferior al limite (255) | cypress | Pool de datos a priori | Mockaroo
16 | Crear un nuevo tag | cypress | Escenario aleatorio | Faker
17 | Crear un nuevo tag con el nombre de más de 191 caracteres | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
18 | Crear un nuevo tag con la descripción de más de 500 caracteres | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
19 | Crear un nuevo tag con un color válido | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
20 | Crear un nuevo tag con un color no válido | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
21 | Invitar a un miembro a ghost | cypress | Escenario aleatorio | Faker
22 | Invitar a un miembro a ghost con una cuenta de correo de longitud superior a la máxima (80) | cypress | Escenario aleatorio | Faker
23 | Invitar a un miembro a ghost con un correo no válido | cypress | Escenario aleatorio | Faker
24 | Ingresar al sistema correctamente y ver sitio | kraken | Pool de datos a priori | Mockaroo
25 | Ingreso fallido debido a correo electrónico incorrecto | kraken | Pool de datos a priori | Mockaroo
26 | Ingreso fallido debido a contraseña incorrecta | kraken | Pool de datos a priori | Mockaroo
27 | Crear una nuevo tag | kraken | Escenario aleatorio | Faker
28 | Crear un nuevo tag con el nombre de más de 191 caracteres | kraken | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
29 | Crear un nuevo tag con la descripción de más de 500 caracteres | kraken | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
30 | Crear un nuevo tag con un color no válido | kraken | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api

</pre>