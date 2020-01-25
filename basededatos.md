# Bases de datos y migraciones

Esta página la compone la base de datos y los diferentes archivos de migraciones.

* Base de datos

Se utilizo el manejador de base de datos relacional MySQL, que trae por defecto Laragon, y se utilizó como base de datos una creada directamente en el manejador con el nombre de "onsitelogic".s

``` SQL
CREATE DATABASE `onsitelogic` 
```

* ER

![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/basededatos.png)


* Create de las tablas :

Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\database\migrations\2020_01_15_004820_create_tables_insert.php

Este lo que contiene son las tablas del E/R para que al ejecutar un:

``` PHP
php artisan migrate
``` 
te genere todas las tablas del modelo.

* Insert de prueba

Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\database\migrations\2020_01_15_214242_insert_tables.php

Este lo que contiene son los insert de prueba para cada tabla, una particularidad es que en este archivo se encuentran todos los insert correspondiente al llenado completo de los lugares (estado, municipio y parroquia) de Venezuela, después están los insert con los participantes, los eventos y el historial_usuario_evento, que es la relación entre los participantes y el evento, esto para que al ejecutar un:

``` PHP
php artisan migrate
``` 
te genere toda la información para el modelo.


* Stored Procedured

Estos archivo lo puedes encontrar en las rutas:

\Onsitelogic-web\database\migrations\2020_01_15_223146_create_participantes_table_and_storesprocedured.php

\Onsitelogic-web\database\migrations\2020_01_15_223501_create_eventos_table_and_storesprocedured.php


Este contiene los Stored Procedured de participantes y eventos, que funcionan para quitarle responsabilidad a lo que es el Controller en Laravel y asignarle esta responsabilidad a la base de datos, en el de participantes se encuentras los SP correspondientes a la inserción, actualización y eliminación de participantes, además de la actualización de la asistencia y la inserción en la tabla historial_usuario_evento, por su parte en el de eventos se encuentra solo los SP relacionados a la inserción, actualización y eliminación de eventos.