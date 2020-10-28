Proyecto "Atypical" pagina web para contratación de servicio de coaching de videojuegos.

Mi nombre es Santiago Albarracin recibido de la carrera de desarrollador web full stack en Digital House.
El proyecto fue 100% desarrollado por mi incluyendo HTML, CSS(SASS), Javascript(Jquery) y node.js con express como framework.
Utilizo MongoDB como base de datos.
Arquitectura MVC ( modelo, vista, controlador ) con enrutado.
Manejo de CRUD.

-Pagina de principal(landing page) con registro, login y autenticación de usuarios (session).
-Pagina de coachs de para cada videojuego.
-Pagina de usuario.
-Rol de admin con posiblidad de eliminar coachs y agregar nuevos coachs.
-Mensajes flash para log in, log out, registro, agregado de coachs, etc.
-Media queries (adaptable a mobile/tablet).
-Animaciones CSS/JS.

Posee seeder para llenar la base de datos de coachs, para utilizar el mismo escribir en consola el comando => node seed/coachseedernew.js
El seeder rellenara la base de datos con 20 coachs para cada juego!

Los npm instalados en el proyecto son: 
    "bcryptjs": "^2.4.3",
    "body-parser": "^1.19.0",
    "connect-flash": "^0.1.1",
    "express": "^4.17.1",
    "express-handlebars": "^5.1.0",
    "express-session": "^1.17.1",
    "faker": "^5.1.0",
    "jquery": "^3.5.1",
    "method-override": "^3.0.0",
    "mongoose": "^5.10.5",
    "multer": "^1.4.2",
    "passport": "^0.4.1",
    "passport-local": "^1.0.0"
    "handlebars": "^4.5.0"


