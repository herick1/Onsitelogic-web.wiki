# Pagina de ver detalles de un participante

Esta pagina lo compone principalmente un modal que se abre cuando pulsas sobre la información basica de un participante (punto 1 de la imagen), a su vez se abre el modal con toda la información referida al participante( punto 2 de la imagen).


![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/participante-show.png)


## Codigo asociado a esta vista:

* Router:


``` PHP

Route::resource('participantes', 'ParticipanteController');

```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\routes\web.php

Esto lo que hace es hacer la llamada get a la función ahow del ParticipanteController para la vista de los detalles del participante.

* Controller

``` PHP
    public function show($id)
    {
        //es un select de una id 
        $participante = DB::table('Participante')->where('id',$id)->first();

        //presentar formulario para actualizar mensaje
        $participantes_listas = DB::select(DB::raw("SELECT p.* , l3.nombre as parroquia, l2.nombre as municipio , l1.nombre as estado
                                        FROM Participante p, lugar l1, lugar l2, lugar l3
                                        where p.id=$id and p.fk_Lugar= l3.id and l3.fk_Lugar = l2.id and l2.fk_Lugar= l1.id
                                        ORDER BY cedula"
        ));
        foreach ($participantes_listas as $participanteID) {
            $participante=$participanteID;
        }
        return view('participantes.show', compact('participante'));
    }
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\app\Http\Controllers\ParticipanteController.php

Esto lo que hace es la llamada get del participante y con la id pasada por parametro se ejecuta una función para tener al participante que cumpla con esa id y lo que hace a su vez es buscarlo para que traiga en las columnas del select la información referente a su ubicación y osteriormente se llena lo que es la vista show donde estan todos los campos de ese participante. 



* View

``` HTML
    <td>
        <a onclick="selecionadoShow({{$participante->id}})" data-toggle="modal" data-target="#showModal" type="button"  >
                {{$participante->cedula}}
        </a>
    </td>
    <td>
        <a onclick="selecionadoShow({{$participante->id}})" data-toggle="modal" data-target="#showModal"type="button" >
            {{$participante->pimer_nombre}}&nbsp;{{$participante->segundo_nombre}}
        </a>
    </td>         
    <td>
        <a onclick="selecionadoShow({{$participante->id}})" data-toggle="modal" data-target="#showModal" type="button" >
            {{$participante->primer_apellido}}&nbsp;{{$participante->segundo_apellido}}
        </a>
    </td>
    <td>
        <a onclick="selecionadoShow({{$participante->id}})" data-toggle="modal" data-target="#showModal" type="button" >
            {{$participante->email}}
        </a>
    </td>

     <!-- modal de show-->
    <div class="modal fade" id="showModal">
        <div class="modal-dialog modal-lg modal-dialog-centered">
            <div class="modal-content">
                <div class="modal-header">
                    <h4>Show participant </h4>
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
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\resources\views\participantes\tabla.blade.php

En este archivo se llena lo que corresponde a los botones que llaman al modal del show, el modal se llena dinamicamente, este sirve como contenedor de lo que es la llamda get hecha por los botones a la función partcipante.show.

El contendido del "contenedorDeModalShow" es la vista "participantes.show" , esta vista esta en la ruta \Onsitelogic-web\resources\views\participantes\show.blade.php , a diferencia de la vista de crear que esta incluida en el index esta es llamada dinamicamente por un script que se ejecuta cada vez que uno preciona los botones que tiene el participante (ver imagen el punto 1).


codigo del script

``` JavaScript
    selecionadoShow = function(id){
        fetch(`/participantes/`+id,{ method:'get' })
        .then(response  =>  response.text() )
        .then(html      =>  {   document.getElementById("contenedorDeModalShow").innerHTML = html ;
                                document.getElementById("texto").value = ""
         })
    }
```

Con esto el script ejecuta una petición get para traer el contendio de la vista show y pegarlo en el modal.


