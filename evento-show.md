# Página de ver detalles de un evento

Esta página la compone principalmente un modal que se abre cuando pulsas sobre la información básica de un evento (punto 1 de la imagen), a su vez se abre el modal con toda la información referida al evento( punto 2 de la imagen).


![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/evento-show.png)


## Código asociado a esta vista:

* Router:


``` PHP

Route::resource('eventos', 'EventoController');

```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\routes\web.php

Esto lo que hace es la llamada Get a la función show del EventoController para la vista de los detalles del evento.

* Controller

``` PHP
    public function show($id)
    {
        //es un select de una id 
        $evento = DB::table('Evento')->where('id',$id)->first();

        $eventos_listas = DB::select(DB::raw("SELECT p.* , l3.nombre as parroquia, l2.nombre as municipio , l1.nombre as estado
                                        FROM Evento p, lugar l1, lugar l2, lugar l3
                                        where p.id=$id and p.fk_Lugar= l3.id and l3.fk_Lugar = l2.id and l2.fk_Lugar= l1.id"
        ));
        foreach ($eventos_listas as $eventoID) {
            $evento=$eventoID;
        }
        return view('eventos.show', compact('evento'));
    }
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\app\Http\Controllers\EventoController.php

Esto lo que hace es la llamada Get del evento y con la ID pasada por parámetro, en esta se ejecuta una función para tener al evento que cumpla con esa ID,  y lo que hace a su vez es buscarlo para que traiga su información y la información referente a su ubicación, posteriormente se llena lo que es la vista show donde están todos los campos de ese evento. 


* View

``` HTML
    <td>
        <a onclick="selecionadoShow({{$evento->id}})" data-toggle="modal" data-target="#showModal" type="button"  >
            {{$evento->nombre}}
        </a>
    </td>         
    <td>
        <a onclick="selecionadoShow({{$evento->id}})" data-toggle="modal" data-target="#showModal" type="button"  >
            {{$evento->tipo}}
        </a>
    </td>
    <td>
        <a onclick="selecionadoShow({{$evento->id}})" data-toggle="modal" data-target="#showModal" type="button"  >
            {{$evento->fecha_inicio}}
        </a>
    </td>
    <td>
        <a onclick="selecionadoShow({{$evento->id}})" data-toggle="modal" data-target="#showModal" type="button"  >
            {{$evento->fecha_fin}}
        </a>
    </td>

    <div class="modal fade" id="showModal">
        <div class="modal-dialog modal-lg modal-dialog-centered">
            <div class="modal-content">
                <div class="modal-header">
                    <h4>Show event</h4>
                    <button type="button" class="close" data-dismiss="modal">
                        <span>×</span>
                    </button>
                </div>
                <div class="modal-body" id="contenedorDeModalShow">
                </div>
            </div>
        </div>
    </div>
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\resources\views\eventos\tabla.blade.php

En este archivo se llena lo que corresponde a los botones que llaman al modal del show, el modal se llena dinámicamente, este sirve como contenedor de lo que es la llamada Get hecha por los botones a la función partcipante.show.

El contenido del "contenedorDeModalShow" es la vista "eventos.show" , esta vista está en la ruta \Onsitelogic-web\resources\views\eventos\show.blade.php , a diferencia de la vista de crear que está incluida en el Index, esta es llamada dinámicamente por un script que se ejecuta cada vez que uno presiona los botones que tiene el evento (ver imagen el punto 1).


Código del script

``` JavaScript
    selecionadoShow = function(id){
        fetch(`/eventos/`+id,{ method:'get' })
        .then(response  =>  response.text() )
        .then(html      =>  {   document.getElementById("contenedorDeModalShow").innerHTML = html ;
                                document.getElementById("texto").value = ""
         })
    }
```

Con esto el Script ejecuta una petición Get para traer el contenido de la vista show y pegarlo en el modal.
