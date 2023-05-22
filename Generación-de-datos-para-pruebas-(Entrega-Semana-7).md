# Entrega semana 7

## Instrucciones de ejecución de escenarios

A continuación se puede encontrar las instrucciones para la ejecución de los escenarios de prueba con generación de datos.

1. Clonar el repositorio con el comando: `git clone https://github.com/zearkiatos/tests-e2e-poc.git` y ubicarse en la rama develop
2. Abrir el proyecto de pruebas clonado en su editor de preferencia, sugerimos Visual Studio Code
3. Ejecución del proyecto de cypress 
3.1.  ingresar a la carpeta tests-e2e-poc/cypress con el comando cd 
3.2. ejecutar el comando `npm install` para que las dependencias del proyecto se instalen
3.3. ejecutar las pruebas con el comando `cypress open` o si se desea en modo headless con el comando `cypress aun headless`. 
4. Ejecución del proyecto de kraken 
4.1.  ingresar a la carpeta tests-e2e-poc/kraken con el comando cd 
4.2. ejecutar el comando `npm install` para que las dependencias del proyecto se instalen
4.3. ejecutar las pruebas con el comando `npx kraken-node run` 
5. Los 120 escenarios creados para esta entrega pueden encontrarse en las carpetas: apriori-tests , pseudo-random-tests , random-tests dentro de la ruta tests-e2e-poc/cypress/e2e para cypress.
![image](https://github.com/zearkiatos/tests-e2e-poc/assets/48004607/db0deec8-780a-40c4-976b-4a968e6b6917)
En el caso de kraken los escenarios creados pueden encontrarse dentro del archivo  ghost.feature  en la ruta tests-e2e-poc/kraken/features/ghost.feature y los escenarios para las pruebas de generación de datos pueden ser ubicados a partir de la línea 382 correspondiente al escenario número 14.
![image](https://github.com/zearkiatos/tests-e2e-poc/assets/48004607/39d63327-2791-4e29-a0e9-3469fe569f1d)



Nota: si se ejecuta en un sistema Mac o Linux utilizar el comando sudo. 

## 120 Escenarios de prueba
A continuación se relacionan los 120 escenarios de prueba con generación de datos.

Escenario | Descripción de escenario | Herramienta | Estrategía | Generación de datos
-- | -- | -- | -- | --
1 | [Ingresar al sistema correctamente y ver sitio](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-signin-site-apriori.cy.js) | cypress | Pool de datos a priori | fixture
2 | [Ingreso fallido debido a correo electrónico incorrecto](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-signin-site-user-incorrect-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
3 | [Ingreso fallido debido a contraseña incorrecta](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/pseudo-random-tests/test-signin-site-password-incorrect-pseudorandom.cy.js) | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
4 | [Crear una nueva página](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-create-page-random.cy.js) | cypress | Escenario aleatorio | Faker
5 | [Crear una nueva página con campos opcionales](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-create-page-optional-fields-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
6 | [Crear una página con título con caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/pseudo-random-tests/test-create-page-title-with-special-characters-pseudorandom.cy.js) | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
7 | [Crear una página con una división o divider en el body](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-create-page-with-divider-random.cy.js) | cypress | Escenario aleatorio | Faker
8 | [Crear una página con título con longitud superior al limite (255)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-create-post-longer-title-apriori.cy.js) | cypress | Pool de datos a priori | admin
9 | [Crear una página con título con longitud inferior al limite (255)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-create-page-maximum-length-minus-one-title-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
10 | [Crear un nuevo post](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-create-new-post-random.cy.js) | cypress | Escenario aleatorio | Faker
11 | [Crear un nuevo Post con campos opcionales](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-create-post-optional-fields-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
12 | [Crear un Post con título con caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/pseudo-random-tests/test-create-post-title-with-special-characters-pseudorandom.cy.js) | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo
13 | [Crear un post con una división o divider en el body](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-create-post-with-divider-random.cy.js) | cypress | Escenario aleatorio | Mockaroo
14 | [Crear un Post con título con longitud superior al limite (255)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-create-post-longer-title-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
15 | [Crear un Post con título con longitud inferior al limite (255)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-create-post-maximum-length-minus-one-title-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
16 | [Crear un nuevo tag](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-create-tag-random.cy.js) | cypress | Escenario aleatorio | Faker
17 | [Crear un nuevo tag con el nombre de más de 191 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/pseudo-random-tests/test-create-tag-with-longer-title--pseudorandom.cy.js) | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
18 | [Crear un nuevo tag con la descripción de más de 500 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/pseudo-random-tests/test-create-tag-with-longer-description--pseudorandom.cy.js) | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
19 | [Crear un nuevo tag con un color válido](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/pseudo-random-tests/test-create-tag-with-valid-color-pseudorandom.cy.js) | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
20 | [Crear un nuevo tag con un color no válido](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/pseudo-random-tests/test-create-tag-with-invalid-color-pseudorandom.cy.js) | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
21 | [Invitar a un miembro a ghost](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-invite-member-random.cy.js) | cypress | Escenario aleatorio | Faker
22 | [Invitar a un miembro a ghost con una cuenta de correo de longitud superior a la máxima (80)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-invite-member-with-longer-email-random.cy.js) | cypress | Escenario aleatorio | Faker
23 | [Invitar a un miembro a ghost con un correo no válido](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-invite-member-with-invalid-email-random.cy.js) | cypress | Escenario aleatorio | Faker
24 | [Ingresar al sistema correctamente y ver sitio](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L598) | kraken | Pool de datos a priori | Mockaroo
25 | [Ingreso fallido debido a correo electrónico incorrecto](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L608) | kraken | Pool de datos a priori | Mockaroo
26 | [Ingreso fallido debido a contraseña incorrecta](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L619) | kraken | Pool de datos a priori | Mockaroo
27 | [Crear una nuevo tag](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L630) | kraken | Escenario aleatorio | Faker
28 | [Crear un nuevo tag con el nombre de más de 191 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L654) | kraken | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
29 | [Crear un nuevo tag con la descripción de más de 500 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L674) | kraken | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
30 | [Crear un nuevo tag con un color no válido](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L697) | kraken | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
31 | [Profile -Actualizar campo fullName vacio](https://github.com/zearkiatos/tests-e2e-poc/blob/dc51c00306419665f180f87ecfd06633b20c1e80/cypress/cypress/e2e/test-update-profile.cy.js#LL157C7-L157C33)o | cypress | Escenario aleatorio | Faker
32 | [Profile -Actualizar campo email vacio](https://github.com/zearkiatos/tests-e2e-poc/blob/dc51c00306419665f180f87ecfd06633b20c1e80/cypress/cypress/e2e/test-update-profile.cy.js#LL184C7-L184C29)| cypress | Escenario aleatorio | Faker
33 | [Profile -Actualizar campo Location vacio](https://github.com/zearkiatos/tests-e2e-poc/blob/dc51c00306419665f180f87ecfd06633b20c1e80/cypress/cypress/e2e/test-update-profile.cy.js#L211)| cypress | Escenario aleatorio | Faker
34 | [Profile -Actualizar campo Website vacio](https://github.com/zearkiatos/tests-e2e-poc/blob/dc51c00306419665f180f87ecfd06633b20c1e80/cypress/cypress/e2e/test-update-profile.cy.js#L238) | cypress | Escenario aleatorio | Faker
35 | [Profile -Crear campo Fabook profile vacio](https://github.com/zearkiatos/tests-e2e-poc/blob/dc51c00306419665f180f87ecfd06633b20c1e80/cypress/cypress/e2e/test-update-profile.cy.js#L265) | cypress | Escenario aleatorio | Faker
36 | [Profile -Actualizar campo Twiter profile vacio](https://github.com/zearkiatos/tests-e2e-poc/blob/dc51c00306419665f180f87ecfd06633b20c1e80/cypress/cypress/e2e/test-update-profile.cy.js#L292) | cypress | Escenario aleatorio | Faker
37 | [Profile -Actualizar campo Bio  vacio](https://github.com/zearkiatos/tests-e2e-poc/blob/dc51c00306419665f180f87ecfd06633b20c1e80/cypress/cypress/e2e/test-update-profile.cy.js#L319) | cypress | Escenario aleatorio | Faker
38 | [Profile -Actualizar campo fullName caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L16) | cypress | Pool de datos a priori | Mockaroo
39 | [Profile -Actualizar campo Slug caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L43) | cypress | Pool de datos a priori | Mockaroo
40 | [Profile -Actualizar campo email caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L70) | cypress | Pool de datos a priori | Mockaroo
41 | [Profile -Actualizar campo Location caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#LL97C1-L97C1) | cypress | Pool de datos a priori | Mockaroo
42 | [Profile -Actualizar campo Website caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L124) | cypress | Pool de datos a priori | Mockaroo
43 | [Profile -Crear campo Facebook profile caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L151) | cypress | Pool de datos a priori | Mockaroo
44 | [Profile -Crear campo Twiter profile caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L177) | cypress | Pool de datos a priori | Mockaroo
45 | [Profile -Actualizar campo Bio profile caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L204) | cypress | Pool de datos a priori | Mockaroo
46 | [Profile -Actualizar campo fullName con longitud superior a 200 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L240) | cypress | Pool de datos a priori | Mockaroo
47 | [Profile -Actualizar campo Slug con longitud superior a 200 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L267) | cypress | Pool de datos a priori | Mockaroo
48 | [Profile -Actualizar campo email con longitud superior a 200 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L294) | cypress | Pool de datos a priori | Mockaroo
49 | [[Profile -Actualizar campo Location con longitud superior a 200 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L332) | cypress | Pool de datos a priori | Mockaroo
50 | [[Profile -Actualizar campo Website con longitud superior a 200 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L359) | cypress | Pool de datos a priori | Mockaroo
51 | [[Profile -Crear campo Fabook profile con longitud superior a 200 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L386) | cypress | Pool de datos a priori | Mockaroo
52 | [[Profile -Actualizar campo Twiter profile con longitud superior a 200 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L412) | cypress | Pool de datos a priori | Mockaroo
53 | [[Profile -Actualizar campo Bio  con longitud superior a 200 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L439) | cypress | Pool de datos a priori | Mockaroo
54 | [[Profile -Actualizar campo old password vacio](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/test-update-password.cy.js#L99) | cypress | Escenario aleatorio | Faker
55 | [[Profile -Actualizar campo new Password vacio](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/test-update-password.cy.js#L122) | cypress | Escenario aleatorio | Faker
56 |[ Profile -Actualizar campo Verify Password con password incorrecta](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/test-update-password.cy.js#L147)| cypress | Escenario aleatorio | Faker
57 | [[Profile -Actualizar campo old password con longitud superior a 200 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-password-profile-page.cy.js#L13)| cypress | Pool de datos a priori | Mockaroo
58 | [[Profile -Actualizar campo new Password con longitud superior a 200 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-password-profile-page.cy.js#L37) | cypress | Pool de datos a priori | Mockaroo
59 | [[Profile -Verificar que la Bio reciba 200 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L467) | cypress | Pool de datos a priori | Mockaroo
60 | [[Profile -Verificar que la Bio reciba menos de 200 caracteres ](https://github.com/zearkiatos/tests-e2e-poc/blob/849d0ff956c9ea19f2571710c9fdfe55c0a0b48b/cypress/cypress/e2e/apriori-tests/test-update-profile-page-apriori.cy.js#L508)| cypress | Pool de datos a priori | Mockaroo
61 | [Post programados (publicar con campos vacios)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-create-scheduled-post-apriori.cy.js) | Cypress | Pool de datos a priori | Mockaroo
62 | [Post programados (publicar post con markdown)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/pseudo-random-tests/test-create-scheduled-post-pseudo-random.cy.js) | Cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
63 | [Post programados (publicar con campos vacios)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L382) | Kraken | Pool de datos a priori | Mockaroo
64 | [Post programados (publicar post con markdown)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L405) | Kraken | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
65 | [Post publicados (publicar post con HTML)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/apriori-tests/test-create-scheduled-post-apriori.cy.js) | Cypress | Pool de datos a priori | Mockaroo
66 | [Post publicados (publicar post con bookmark)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/pseudo-random-tests/test-create-scheduled-post-pseudo-random.cy.js#L58) | Cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
67 | [Post publicados (publicar post con HTML)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L433) | Kraken | Pool de datos a priori | Mockaroo
68 | [Post publicados (publicar post con bookmark)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L461) | Kraken | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
69 | [General Settings publication info (Change timezone)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/apriori-tests/test-publication-setting-page-apriori.cy.js#L13) | Cypress | Pool de datos a priori | Mockaroo
70 | [General Settings publication info (Site title empty)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-publication-setting-page-random-test.cy.js) | Cypress | Pool de datos a priori | Mockaroo Api
71 | [General Settings publication info (Change timezone)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L489) | Kraken | Pool de datos a priori | Mockaroo
72 | [General Settings publication info (Site title empty)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L505) | Kraken | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
73 | [Diseño Navegación (Agregar link de navegación con dato aleatorio)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/pseudo-random-tests/test-design-page-pseudo-random-test.cy.js) | Cypress | Pool de datos a priori | Mockaroo
74 | [Diseño Navegación (Agregar opción a menú secundario)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/pseudo-random-tests/test-design-page-pseudo-random-test.cy.js#L11) | Cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
75 | [Diseño Navegación (Agregar link de navegación con dato aleatorio)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/random-tests/test-design-page-random-test.cy.js#L10) | Cypress | Escenario aleatorio | faker
76 | [Diseño Navegación (Agregar opción a menú secundario)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/kraken/features/ghost.feature) | Kraken | Pool de datos a priori | Mockaroo
77 | [Diseño Navegación (Agregar menú secundario vacio con link pseudo aleatorio)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/kraken/features/ghost.feature) | Kraken | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
78 | [Diseño Navegación (Agregar dato aleatorio menu principal)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/ghost.feature#L523) | Kraken | Escenario aleatorio | faker
79 | [Code Injection (Agregar footer con dato a priori)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/apriori-tests/test-code-injection-page-apriori.cy.js#L16) | Cypress | Pool de datos a priori | Mockaroo
80 | [Code Injection (Agregar header con dato pseudo aleatorio)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/pseudo-random-tests/test-code-injection-page-pseudo-random.cy.js#L12) | Cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
81 | [Code Injection (Agregar footer con dato a priori)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/kraken/features/ghost.feature) | Kraken | Escenario aleatorio | faker
82 | [Code Injection (Agregar header con dato pseudo aleatorio)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/kraken/features/ghost.feature) | Kraken | Pool de datos a priori | Mockaroo
83 | [General setting (meta data title)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-publication-setting-page-apriori.cy.js) | Cypress | Pool de datos a priori | Mockaroo
84 | [General setting (meta data (title)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/kraken/features/ghost.feature) | Kraken | Pool de datos a priori | Mockaroo
85 | [Post scheduled error en fecha de publicación](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-create-scheduled-post-apriori.cy.js) | Cypress | Pool de datos a priori | Mockaroo
86 | [Post scheduled error en fecha de publicación](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/kraken/features/ghost.feature) | Kraken | Pool de datos a priori | Mockaroo
87 | [General setting public language](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-publication-setting-page-random-test.cy.js) | Cypress | Escenario aleatorio | faker
88 | [General setting public language](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/kraken/features/ghost.feature) | Kraken | Escenario aleatorio | faker
89 | [General setting (Social Account)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-publication-setting-page-random-test.cy.js) | Cypress | Escenario aleatorio | faker
90 | [General setting (Social Account)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/kraken/features/ghost.feature) | Kraken | Escenario aleatorio | faker
91 | [Editar un tag existente](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/random-tests/test-update-tag-random.cy.js) | cypress | Escenario aleatorio | Faker
92 | [Editar un tag existente con nombre vacío](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/random-tests/test-update-tag-empty-name-random.cy.js) | cypress | Escenario aleatorio | Faker
93 | [Editar un tag con un nombre mayor a 500 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/random-tests/test-update-tag-caracters-name-random.cy.js) | cypress | Escenario aleatorio | Faker
94 | [Editar un tag habilitar opción Facebook Descripción](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/random-tests/test-update-tag-facebook-description-random.cy.js) | cypress | Escenario aleatorio | Faker
95 | [Editar un Post existente](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/random-tests/test-update-post-random.cy.js) | cypress | Escenario aleatorio | Faker
96 | [Editar un Post con más de 5000 caracteres en el cuerpo](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-update-post-max-characters-random.cy.js) | cypress | Escenario aleatorio | Faker
97 | [Agregar nuevo miembro](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/random-tests/test-add-member-post-random.cy.js) | cypress | Escenario aleatorio | Faker
98 | [Agregar miembros con un correo de formato inválido](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-add-member-invalid-email-random.cy.js) | cypress | Escenario aleatorio | Faker
99 | [Agregar un nuevo miembro con todos los campos opcionales y obligatorios](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-add-member-all-fields-random.cy.js) | cypress | Escenario aleatorio | Faker
100 | [Editar una página existente](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/random-tests/test-update-page-random.cy.js#L24) | cypress | Escenario aleatorio | Faker
101 | [Editar página con su contenido de más de 3000 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-update-page-max-characters-random.cy.js) | cypress | Escenario aleatorio | Faker
102 | [Editar miembros con nombre de 500 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-update-member-max-name-random.cy.js) | cypress | Escenario aleatorio | Faker
103 | [Editar miembro con correo válido y nombre con más 300 caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-update-member-valid-mail-incorrect-name.cy.js) | cypress | Escenario aleatorio | Faker
104 | [Editar Tags habilitando opción Code Injection con parrafo de 1000 caracteres (Header)](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/random-tests/test-update-tag-code-injection-random.cy.js#L17) | cypress | Escenario aleatorio | Faker
105 | [Editar miembro agregando Tag con 800 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-update-member-adding-tag-max-value-random.cy.js) | cypress | Escenario aleatorio | Faker
106 | [Editar Tags habilitando opción Code Injection con parrafo de 1000 caracteres (Footer)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-update-tag-code-injection-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
107 | [Editar un tag habilitar opción Twitter Descripción](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-update-tag-twitter-description-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
108 | [Editar un tag habilitar opción Meta data Descripción](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-update-tag-meta-description-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
109 | [Editar un tag habilitar opción Meta data URL incorrecta](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-update-tag-meta-url-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
110 | [Editar un tag habilitar opción Meta data Titulo con más de 300 caracteres](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-update-tag-meta-title-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
111 | [Editar un tag habilitar opción Twitter Titulo - Correcto](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-update-tag-twitter-title-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
112 | [Editar un tag habilitar opción Facebook Titulo - Unicamente caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-update-tag-facebook-title-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
113 | [Editar un tag asignando un color Hexagecimal incorrecto](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-update-tag-wrong-color-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
114 | [Realizar la búsqueda de un miembro existente](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-search-existing-member-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
115 | [Editar un Tag existente con todos los campos opcionales y obligatorios](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-update-tag-all-fields-random.cy.js) | cypress | Escenario aleatorio | Faker
116 | [Editar un Tag existente con todos los campos opcionales y obligatorios unicamente con caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-update-tag-all-fields-special-characters-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
117 | [Editar un Tag existente con campos únicamente numericos](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-update-tag-all-fields-numbers-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
118 | [Agregar nuevo miembro con campos únicamente numericos](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-add-member-all-fields-numbers-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
119 | [Editar un Tag únicamente con campos opcionales](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-update-tag-optional-fields-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
120 | [Editar un Miembro únicamente con campos opcionales](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-update-member-optional-fields-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo

</pre>

## Descripción de las estrategias usadas.

* Para las pruebas ejecutadas hemos usado tres estrategias de generación de datos: Pool de datos a priori, Pool de datos (pseudo) aleatorio dinámico y Escenario aleatorio.
* Las estrategias de generación de datos se usaron en 120 escenarios de prueba con la siguiente distribución: 

Estrategia | Total Escenarios
-- | --
Escenario aleatorio | 42
Pool de datos (pseudo) aleatorio dinámico | 19
Pool de datos a priori | 59


Herramienta de pruebas | Total
-- | --
Cypress | 98
Kraken | 22


### ¿Cómo se integran?

* ### Escenario aleatorio: 
Para la generación de datos aleatorios se hizo uso de faker js tanto para cypress y como para kraken. Faker ya se estaba utilizando desde la primera versión de los escenarios por tanto para esta entrega solo fue necesario reutilizar lo ya implementado en los escenarios que hizo falta. Para integrarlo se instaló el paquete faker js con el comando: 
`npm install --save-dev @faker-js/faker` . 
Para usarlo dentro de cypress se importó en cada archivo de escenario de pruebas con la siguiente sentencia: 
`const { faker } = require('@faker-js/faker');` .  
En el caso de kraken para hacer uso de faker se instaló en el proyecto de pruebas de kraken con el comando: 
`npm install --save-dev @faker-js/faker`
y luego en el archivo [step.js](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/features/web/step_definitions/step.js#L3) se incluyó la siguiente sentencia para hacer uso de la librería 
`const { faker } = require('@faker-js/faker');`.
 Una vez importado el paquete tanto para kraken como para cypress se hizo uso de faker asignando a variables la ejecución de alguno de los métodos de generación de datos que faker provee por ejemplo: 
`menuRandomUrl = faker.internet.url();` 

* ### Pool de datos (pseudo) aleatorio dinámico:
Para la generación de datos (pseudo) aleatorio dinámico usamos Mock apis de Mockaroo configurando un conjunto de apis para cada escenario a partir de esquemas de datos definidos.

![image](https://github.com/zearkiatos/tests-e2e-poc/assets/48004607/2749a2b5-2a6b-4699-9c41-26aef0614f79)


![image](https://github.com/zearkiatos/tests-e2e-poc/assets/48004607/49864d76-dd9d-4459-8702-6da7761d6975)


En el caso de cypress se hizo uso del método request incorporado en cypress para realizar llamados al api con el metodo GET, la lógica del consumo de las apis se delegó a clientes de api que se pueden encontrar en la carpeta [clientApi](https://github.com/zearkiatos/tests-e2e-poc/tree/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/clientApi).

![image](https://github.com/zearkiatos/tests-e2e-poc/assets/48004607/45888a68-d30d-4ce8-bad6-9187c0f31cb1)


En el caso de Kraken fue necesaria la instalación del paquete axios para el consumo de las apis expuestas por mockaroo también utilizando el método GET.  Para instalar axios utilizamos el comando `npm install axios`.  Una vez instalado axios se crearon un conjunto de clientes para el consumo de apis que se pueden ubicar en la carpeta [clientApi](https://github.com/zearkiatos/tests-e2e-poc/tree/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/clientApi) y al igual que con cypress se consumió las apis de mockaroo desde los clientes de api construidos:

![image](https://github.com/zearkiatos/tests-e2e-poc/assets/48004607/cacc6e45-f2a8-4e63-9852-e74b989d8dc1)


* ### Pool de datos a priori:
Para la generación de datos a priori se hizo uso esquemas de Mockaroo generando archivos en formato json que fueron importados al proyecto y que se incluyeron en la carpeta Mock/data tanto para [cypress](https://github.com/zearkiatos/tests-e2e-poc/tree/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/mock/data) como para [kraken](https://github.com/zearkiatos/tests-e2e-poc/tree/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/kraken/mock/data)

![image](https://github.com/zearkiatos/tests-e2e-poc/assets/48004607/131a6e32-dda8-424f-a25a-8b3c75e1f159)

![image](https://github.com/zearkiatos/tests-e2e-poc/assets/48004607/f5f5e26c-826c-49bd-a7f3-c84d29693d28)


También se consideró en el escenario de [inicio de sesión exitoso](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/e2e/apriori-tests/test-signin-site-apriori.cy.js#L4) (para el caso de cypress) el uso de un archivo de fixture como pool de datos a priori debido a que se hizo uso del  archivo existente ([login-data.json](https://github.com/zearkiatos/tests-e2e-poc/blob/4bab2fca300af7ea37d9d5352b8cb2445af2ee16/cypress/cypress/fixtures/login-data.json)) donde reposan los datos de inicio de sesión.




### Defectos detectados.

Id | Defecto | 
-- | -- | 
[97](https://github.com/zearkiatos/tests-e2e-poc/issues/97)|Ghost revela información que vulnera las cuentas de usuario al iniciar sesión|
[98](https://github.com/zearkiatos/tests-e2e-poc/issues/98)|Ghost revela información que vulnera las contraseñas de los usuarios al iniciar sesión|
[99](https://github.com/zearkiatos/tests-e2e-poc/issues/99)|Ghost permite crear una página sin título|
[100](https://github.com/zearkiatos/tests-e2e-poc/issues/100)|Ghost permite crear páginas con títulos que tienen caracteres especiales|
[101](https://github.com/zearkiatos/tests-e2e-poc/issues/101)|Ghost no debería permitir crear un post con un titulo con caracteres especiales un post debería tener un título legible|
[102](https://github.com/zearkiatos/tests-e2e-poc/issues/102)|Mensaje incorrecto al invitar un miembro con una dirección de correo extensa|
[104](https://github.com/zearkiatos/tests-e2e-poc/issues/104)|Ghost permite crear un post sin título|
[105](https://github.com/zearkiatos/tests-e2e-poc/issues/105)|Ghost permite agregar cualquier texto al modificar idioma de publicación|
[108](https://github.com/zearkiatos/tests-e2e-poc/issues/108)|Ghost - Error en la creación de Tags sin nombre|
[109](https://github.com/zearkiatos/tests-e2e-poc/issues/109)|Ghost - Error en la actualización de una página existente|