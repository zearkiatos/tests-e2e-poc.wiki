## Entrega semana 7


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
31 | Profile -Actualizar campo fullName vacio | cypress | Escenario aleatorio | Faker
32 | Profile -Actualizar campo email vacio | cypress | Escenario aleatorio | Faker
33 | Profile -Actualizar campo Location vacio | cypress | Escenario aleatorio | Faker
34 | Profile -Actualizar campo Website vacio | cypress | Escenario aleatorio | Faker
35 | Profile -Crear campo Fabook profile vacio | cypress | Escenario aleatorio | Faker
36 | Profile -Actualizar campo Twiter profile vacio | cypress | Escenario aleatorio | Faker
37 | Profile -Actualizar campo Bio  vacio | cypress | Escenario aleatorio | Faker
38 | Profile -Actualizar campo fullName caracteres especiales | cypress | Pool de datos a priori | Mockaroo
39 | Profile -Actualizar campo Slug caracteres especiales | cypress | Pool de datos a priori | Mockaroo
40 | Profile -Actualizar campo email caracteres especiales | cypress | Pool de datos a priori | Mockaroo
41 | Profile -Actualizar campo Location caracteres especiales | cypress | Pool de datos a priori | Mockaroo
42 | Profile -Actualizar campo Website caracteres especiales | cypress | Pool de datos a priori | Mockaroo
43 | Profile -Crear campo Fabook profile caracteres especiales | cypress | Pool de datos a priori | Mockaroo
44 | Profile -Crear campo Twiter profile caracteres especiales | cypress | Pool de datos a priori | Mockaroo
45 | Profile -Actualizar campo Bio profile caracteres especiales | cypress | Pool de datos a priori | Mockaroo
46 | Profile -Actualizar campo fullName con longitud superior a 200 caracteres | cypress | Pool de datos a priori | Mockaroo
47 | Profile -Actualizar campo Slug con longitud superior a 200 caracteres | cypress | Pool de datos a priori | Mockaroo
48 | Profile -Actualizar campo email con longitud superior a 200 caracteres | cypress | Pool de datos a priori | Mockaroo
49 | Profile -Actualizar campo Location con longitud superior a 200 caracteres | cypress | Pool de datos a priori | Mockaroo
50 | Profile -Actualizar campo Website con longitud superior a 200 caracteres | cypress | Pool de datos a priori | Mockaroo
51 | Profile -Crear campo Fabook profile con longitud superior a 200 caracteres | cypress | Pool de datos a priori | Mockaroo
52 | Profile -Actualizar campo Twiter profile con longitud superior a 200 caracteres | cypress | Pool de datos a priori | Mockaroo
53 | Profile -Actualizar campo Bio  con longitud superior a 200 caracteres | cypress | Pool de datos a priori | Mockaroo
54 | Profile -Actualizar campo old password vacio | cypress | Escenario aleatorio | Faker
55 | Profile -Actualizar campo new Password vacio | cypress | Escenario aleatorio | Faker
56 | Profile -Actualizar campo Verify Password con password incorrecta | cypress | Escenario aleatorio | Faker
57 | Profile -Actualizar campo old password con longitud superior a 200 caracteres | cypress | Pool de datos a priori | Mockaroo
58 | Profile -Actualizar campo new Password con longitud superior a 200 caracteres | cypress | Pool de datos a priori | Mockaroo
59 | Profile -Verificar que la Bio reciba 200 caracteres | cypress | Pool de datos a priori | Faker
60 | Profile -Verificar que la Bio reciba menos de 200 caracteres | cypress | Pool de datos a priori | Faker
</pre>