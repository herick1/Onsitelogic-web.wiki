# Pagina del manejo de lugares dinamicamente en el create y update

Una particularidad interesante es el hecho del llenado dinamico del Lugar para la dirección del participante o del evento

esto se hace con la ayuda de contenedores y vistas dinamicas para el llenado del select y sera explicado a continuación

![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/lugar-select.png)

primero en la vista create o update se tienen tres contenedores en html siempre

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
El cual el coontenedor del estado se llena estaticamente ya que corresponde al primer select que no es dinamico, pero los otros dos estan vacios y son llamados dinamicamente, para esto se ejecuta un script en este mismo html para que capture los cambios provenientes del select de estado y de municipio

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
A su vez estos scripts lo que hacen es hacer una petición get con la información del select del muncipio o de la parroquia que necesiten para que estos seteen el valor de los contenedores en el html

Estos sripts llaman a los siguientes routers

``` PHP
Route::get('/lugar/buscadorMunicipio','LugarController@buscadorMunicipio');

Route::get('/lugar/buscadorParroquia','LugarController@buscadorParroquia');

```
este archivo lo puedes encontrar en la ruta \Onsitelogic-web\routes\web.php

Estos router llaman a su vez a LugarController que dentro de él contiene la petición a la base de datos para que te devuelva dicho municipio o parroquia con el valor del request seleccionado , no se muestra aqui este codigo ya que representa todo el codigo ubicado en la ruta  \Onsitelogic-web\app\Http\Controllers\LugarController.php 

A su vez dicho controlador llama a las siquientes vistas mencionadas para que en ellas se hagan los select y puedan ser capturados por los scripts como codigo html

``` PHP
\Onsitelogic-web\resources\views\lugares\selectMunicipio.blade.php
\Onsitelogic-web\resources\views\lugares\selectParroquia.blade.ph 
```
