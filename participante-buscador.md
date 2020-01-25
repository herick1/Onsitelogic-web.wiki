# Página de buscador de un participante

Esta página la compone es el buscador dinámico (punto 1 de la imagen) y la tabla generada del mismo (punto 2 de la imagen).

![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/participante-buscador.png)


## Código asociado a esta vista.

* Router:


``` PHP
    Route::get('/nombre/buscador','ParticipanteController@buscador');
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\routes\web.php

Esto lo que hace es la llamada Get a la función buscador del ParticipanteController para devolver el HTML con la tabla de los campos buscados.


* Controller

``` PHP
    public function buscador(Request $request){
        $idEventoSeleccionado = $request->evento;
        $palabra = $request->texto;
        //si es numerico lo busco por la cedula sino lo busco por los demas campos
        if(is_numeric($palabra)){
            if($idEventoSeleccionado == 0){
                $participantes_lista = DB::select(DB::raw("SELECT p.* , 0 as asistencia, 0 as idHistorial
                                                       FROM Participante p
                                                       where p.cedula like '$palabra%'
                                                       ORDER BY cedula" 
                ));
            }else{
                $participantes_lista = DB::select(DB::raw("SELECT p.* , h.asistencia, h.id as idHistorial
                                                           FROM Participante p, historial_usuario_evento h
                                                           WHERE p.id=fk_participante AND
                                                           h.fk_evento =$idEventoSeleccionado and
                                                           p.cedula like '$palabra%'
                                                           ORDER BY h.asistencia DESC, cedula" 
                ));
            }
        //busqueda por los demas campos
        }else{
            if($idEventoSeleccionado == 0){
                $participantes_lista = DB::select(DB::raw("SELECT DISTINCT p.* , 0 as asistencia, 0 as idHistorial
                                                       FROM Participante p
                                                       where p.pimer_nombre like '$palabra%' or p.segundo_nombre like '$palabra%' or p.primer_apellido like '$palabra%' or p.segundo_apellido like '$palabra%' or p.email like '$palabra%'
                                                       ORDER BY cedula" 
                ));
            }else{
                $participantes_lista = DB::select(DB::raw("SELECT DISTINCT p.* , h.asistencia, h.id as idHistorial
                                                           FROM Participante p, historial_usuario_evento h
                                                           WHERE  p.id=fk_participante AND
                                                                h.fk_evento =$idEventoSeleccionado 
                                                                and (p.pimer_nombre like '$palabra%' or p.segundo_nombre like '$palabra%' or p.primer_apellido like '$palabra%' or p.segundo_apellido like '$palabra%' or p.email like '$palabra%')
                                                            ORDER BY h.asistencia DESC, cedula" 
                ));
            }
        }
        return view('participantes.tabla' , compact('participantes_lista'));      
    }
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\app\Http\Controllers\ParticipanteController.php

Esto lo que hace es la búsqueda de la tabla de los participantes según el texto y el evento, estos pasados por parámetros; Primero se pregunta si el texto es de tipo numérico para poder buscarlo por cedula de identidad, si este es el caso entonces vuelve a preguntar si hay o no un evento seleccionado, esto con el fin de traer la búsqueda asociada o no a ese evento; En caso contrario que no sea numérico busca por los demás campos de tipo texto como lo son los nombres, los apellidos, y el email,  también dependiendo si para esta búsqueda hay o no un evento seleccionado.

Después de esto se llena la tabla con los parámetros de los participantes que cumplen esas condiciones y se devuelve la tabla llenada.


* View


El codigo de la tabla no se incluye ya que corresponde a todo el codigo referente a la ruta \Onsitelogic-web\resources\views\participantes\tabla.blade.php

Pero vamos a explicar cómo esa tabla es llenada dinámicamente en el Index, en el Index HTML tenemos el input donde se hace la búsqueda y un contenedor donde se setea dicha tabla (código a continuación).

``` HTML
    <!-- input -->
     <div class="col-8">
        <div class="input-group" style="width:400px;">
            <input type="text" class="form-control" id="texto" placeholder="Search for...">
            <div class="input-group-append"><span class="btn btn-primary">Search</span></div>
        </div>
    </div>

    <!-- Contenedor-->
    <div id="contenedor" style="min-height: 400px">
        @include('participantes.tabla')
    </div>

```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\resources\views\participantes\index.blade.php

En este archivo se llena al principio el contenedor con la tabla de participantes, y después se setea según el resultado del input al hacer el Get, para setearlo se ejecuta el siguiente script.

Código del script

``` JavaScript
    window.addEventListener('load',function(){
        document.getElementById("texto").addEventListener("keyup", () => {
            if((document.getElementById("texto").value.length)>=1)
                fetch(`/nombre/buscador?texto=${document.getElementById("texto").value}&evento=${document.getElementById("eventoSelect").value}`,{ method:'get' })
                .then(response  =>  response.text() )
                .then(html      =>  {   document.getElementById("contenedor").innerHTML = html  })
            //caso especial que estes borrando todo y quieres denuevo todos los registros de cualquier evento
            //a simple vista parece que es redundante este espacio de codigo pero si se agrega al de arriba 
            //ocurre un internal error
            if((document.getElementById("texto").value.length)==0)
                fetch(`/nombre/buscador?texto=${document.getElementById("texto").value}&evento=${document.getElementById("eventoSelect").value}`,{ method:'get' })
                .then(response  =>  response.text() )
                .then(html      =>  {   document.getElementById("contenedor").innerHTML = html  })
        })
    });
```

Con esto el script ejecuta una petición Get para traer el contenido de la tabla según los parámetros de búsqueda dinámica, y el contenido HTML lo pega en lo que es el contenedor que tenemos más arriba, para hacer que el input mande esa petición dinámicamente se le asigna un "EventListener" el cual se encarga de escuchar cualquier cambio en los valores del input , y luego se pregunta si estos cambios en sus valores es porque el valor de la cadena ha cambiado , si es así entonces que mande la solicitud Get para que busque estos parámetros, también se pregunta si es igual a cero la longitud del valor de la cadena en el input, ya que esto corresponde al caso de que se esté borrando información , y se pone a parte porque sino generaba una excepción.
