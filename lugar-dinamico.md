# Página del manejo de lugares dinamicamente en el create y update

Una particularidad interesante es el hecho del llenado dinámico del Lugar para la dirección del participante o del evento.

Esto se hace con la ayuda de contenedores y vistas dinámicas para el llenado del Select y será explicado a continuación.

![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/lugar-select.png)

Primero en la vista Create o Update se tienen tres contenedores en html siempre.

``` HTML
    <label for="lugar"><b>Address</b></label>
    <div class="row p-3">
        <div id="contenedor1">
            <b>State</b>
            <select id="estadoSelect" class="card text-left p-2" onchange="estado()">
                <option Select value="0">Select a state</option>
                @foreach($estados as $estado)
                    <option  value="{{$estado->id}}">{{$estado->nombre}}</option>
                @endforeach
            </select>
        </div>
        <div id="contenedor2">
            <b>Municipality</b>
            <select id="municipioSelect" class="card text-left p-2">
                <option value="0">select a municipality</option>
            </select>
        </div>          
        <div id="contenedor3">
            <b>Parish</b>
            <select  id="parroquiaSelect" class="card text-left p-2">
                <option>Select a parish</option>
            </select>
        </div>
    </div>  

```
El cual el contenedor del estado se llena estáticamente ,ya que corresponde al primer Select el cual no es dinámico, los otros dos Select se llenan pero están vacíos, y estos son llamados dinámicamente, para esto se ejecuta un script en este mismo HTML para que capture los cambios provenientes del Select del estado y del municipio.

``` JavaScript

    estado = function(){

        fetch(`/lugar/buscadorMunicipio?estado=${document.getElementById("estadoSelect").value}`,{ method:'get' })
        .then(response  =>  response.text() )
        .then(html      =>  {   document.getElementById("contenedor2").innerHTML = html;
                                document.getElementById("contenedor3").innerHTML = '<b>Parish</b><select id="parroquiaSelect" class="card text-left p-2"><option>Select a parish</option></select>'
        })
    }
    buscarParroquia = function(){

        fetch(`/lugar/buscadorParroquia?municipio=${document.getElementById("municipioSelect").value}`,{ method:'get' })
        .then(response  =>  response.text() )
        .then(html      =>  {   document.getElementById("contenedor3").innerHTML = html
        })
    }

```
A su vez estos scripts lo que hacen es una petición Get con la información del Select del municipio o de la parroquia que necesiten, para que estos seteen el valor de los contenedores en el HTML.

Estos scripts llaman a los siguientes Routers.

``` PHP
Route::get('/lugar/buscadorMunicipio','LugarController@buscadorMunicipio');

Route::get('/lugar/buscadorParroquia','LugarController@buscadorParroquia');

```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\routes\web.php

Estos Routers llaman a su vez a LugarController, dentro de él contiene la petición a la base de datos que te devuelve dicho municipio o parroquia con el valor del Request seleccionado, no se muestra aquí este código ya que representa todo el código ubicado en la ruta \Onsitelogic-web\app\Http\Controllers\LugarController.php 

A su vez dicho controlador llama a las siguientes vistas, para que en ellas se pinte el HTML con los Select y puedan ser capturados por los scripts como código HTML.

``` PHP
\Onsitelogic-web\resources\views\lugares\selectMunicipio.blade.php
\Onsitelogic-web\resources\views\lugares\selectParroquia.blade.ph 
```
