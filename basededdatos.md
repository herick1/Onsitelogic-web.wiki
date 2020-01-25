# Bases de datos y migraciones

Esta pagina la composicion de la base de datos y los diferentes archivos de migraciones

* Base de datos

Se utilizo el manejador de base de datos realacional mysql que trae por defecto laragon enlazado, y se utilizo como base de datos una creada directamente en el manejador con el nombre de "onsitelogic"

``` SQL
CREATE DATABASE `onsitelogic` 
```

* ER

![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/basededatos.png)


* Create de las tablas :

Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\database\migrations\2020_01_15_004820_create_tables_insert.php

En este lo que contiene son las tablas del E/R para que al ejecutar un:

``` PHP
php artisan migrate
``` 

te genere todas las tablas del modelo.

* Insert de prueba

Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\database\migrations\2020_01_15_214242_insert_tables.php

En este lo que contiene son las insert de prueba para cada tabla, una particularidad aqui es que al principio se encuentran todos los insert correspondiente al llenado completo de los lugares (estado, municipio y parroquia) de Venezuela, despues estan los insert con los participantes, los eventos y el historial_usuario_evento, que es la relación entre los participantes y el evento, esto para que a ejecutar un:

``` PHP
php artisan migrate
``` 

te genere todas la información para el modelo.


* Stored Procedured

Estos archivo lo puedes encontrar en las rutas:

\Onsitelogic-web\database\migrations\2020_01_15_223146_create_participantes_table_and_storesprocedured.php

\Onsitelogic-web\database\migrations\2020_01_15_223501_create_eventos_table_and_storesprocedured.php


En este lo que contiene son los stored procedured de particpantes y de eventos que funcionan para quitarle responsabilidad a lo que es el controller de laravel y asignarle esta responsabilidad a la base de datos, en el de participantes se encuentras los sp correspondientes a la insercion, actualizacion y eliminacion de participantes ademas de la actualizacion de la asistencia y la inserccion en la tabla historial_usuario_evento, por su parte en el de eventos se encuentra solo los sp relacionados a la insercion, actualizacion y eliminacion de eventos.