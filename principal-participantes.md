# Página principal de participantes

Esta página es la primera que se abre en nuestra aplicación, y en la misma se observa el layout con la barra lateral y horizontal (puntos 1 y 2 de la imagen), el Select HTML de eventos (punto 3 de la imagen), el input del buscador (punto 4 de la imagen), y todos los botones referentes a lo que es el CRUD de participantes(puntos 5, 6 y 7 de la imagen).


![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/pantalla-principal-participante.png)


## Código asociado a esta vista

* Router:


``` PHP
Route::get('/', [ 'as' => 'home' , 'uses'=> 'ParticipanteController@index' ]);

Route::resource('participantes', 'ParticipanteController');

```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\routes\web.php

Esto lo que hace es las llamadas get a la pagina inicial.

* Controller

``` PHP
    public function index()
    {
        $participantes_lista = DB::select(DB::raw("SELECT p.* , 0 as asistencia, 0 as idHistorial
                                                   FROM Participante p
                                                    ORDER BY cedula"
        ));
        $eventos = DB::select(DB::raw("SELECT id, nombre
                                       from Evento"
        ));
        $estados = DB::select(DB::raw("SELECT * 
                                        FROM Lugar 
                                        where tipo = 'Estado'"
        ));
        $eventoAntesSeleccionado= null;
        $mensajeDeexito=null;
        return view('participantes.index' , compact('participantes_lista', 'eventos', 'estados', 'eventoAntesSeleccionado','mensajeDeexito'));
    }

```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\app\Http\Controllers\ParticipanteController.php

Esto lo que hace es la llamada a la base de datos para llenar a los participantes para poder llenar la tabla de participantes , junto con esto se llena el Select HTML de eventos, y se le pasa también para un Select que se encuentra en el Create de los estados a llenar, las demás variables son inicializadas en null ya que corresponden a otras funcionalidades cuando se inicializa de nuevo la vista del Index.

* View

Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\resources\views\participantes\index.blade.php

En este archivo se llena la tabla con los participantes, el Select HTML de eventos y se abren los mensajes de éxito o fracaso de una transacción, no se incluye código ya que algunos componentes se especifican más adelante en esta wiki.



