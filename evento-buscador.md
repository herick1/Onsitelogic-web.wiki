# Página de buscador de un evento

Esta página la compone es el buscador dinámico (punto 1 de la imagen) y la tabla generada del mismo (punto 2 de la imagen).

![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/evento-buscador.png)


## Código asociado a esta vista.

* Router:


``` PHP
Route::get('/evento/buscador','EventoController@buscador');
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\routes\web.php

Esto lo que hace es la llamada Get a la función buscador del EventoController para devolver el HTML con la tabla de los campos buscados.


* Controller

``` PHP
    public function buscador(Request $request){
        $palabra = $request->texto;
        //si es numerico lo busco por la cedula sino lo busco por los demas campos
        if(is_numeric($palabra)){
            $eventos_lista = DB::select(DB::raw("SELECT * 
                                                   FROM Evento
                                                   where id like '$palabra%'" 
            ));
        }else{
            $eventos_lista = DB::select(DB::raw("SELECT DISTINCT * 
                                                   FROM  evento
                                                   where tipo like '$palabra%' or nombre like '$palabra%'" 
            ));
        }
        return view('eventos.tabla' , compact('eventos_lista'));      
    }
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\app\Http\Controllers\EventoController.php

Esto lo que hace es la búsqueda de la tabla de los eventos según el texto, esto pasado por parámetro; Primero se pregunta si el texto es de tipo numérico para poder buscarlo por ID, En caso contrario que no sea numérico busca por los demás campos de tipo texto como lo son los nombre, y el tipo.

Después de esto se llena la tabla con los parámetros de los eventos que cumplen esas condiciones y se devuelve la tabla llenada.


* View


El codigo de la tabla no se incluye ya que corresponde a todo el codigo referente a la ruta \Onsitelogic-web\resources\views\eventos\tabla.blade.php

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
        @include('eventos.tabla')
    </div>

```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\resources\views\eventos\index.blade.php

En este archivo se llena al principio el contenedor con la tabla de eventos, y después se setea según el resultado del input al hacer el Get, para setearlo se ejecuta el siguiente script.

Código del script

``` JavaScript
    window.addEventListener('load',function(){
        document.getElementById("texto").addEventListener("keyup", () => {
            if((document.getElementById("texto").value.length)>=1)
                fetch(`/evento/buscador?texto=${document.getElementById("texto").value}`,{ method:'get' })
                .then(response  =>  response.text() )
                .then(html      =>  {   document.getElementById("contenedor").innerHTML = html  })
            //caso especial que estes borrando todo y quieres denuevo todos los registros de cualquier evento
            //a simple vista parece que es redundante este espacio de codigo pero si se agrega al de arriba 
            //ocurre un internal error
            if((document.getElementById("texto").value.length)==0)
                fetch(`/evento/buscador?texto=${document.getElementById("texto").value}`,{ method:'get' })
                .then(response  =>  response.text() )
                .then(html      =>  {   document.getElementById("contenedor").innerHTML = html  })
        })
    });
```

Con esto el script ejecuta una petición Get para traer el contenido de la tabla según los parámetros de búsqueda dinámica, y el contenido HTML lo pega en lo que es el contenedor que tenemos más arriba, para hacer que el input mande esa petición dinámicamente se le asigna un "EventListener" el cual se encarga de escuchar cualquier cambio en los valores del input , y luego se pregunta si estos cambios en sus valores es porque el valor de la cadena ha cambiado , si es así entonces que mande la solicitud Get para que busque estos parámetros, también se pregunta si es igual a cero la longitud del valor de la cadena en el input, ya que esto corresponde al caso de que se esté borrando información , y se pone a parte porque sino generaba una excepción.
