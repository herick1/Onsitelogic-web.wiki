# Página de eliminación de un participante

Esta página la compone principalmente un modal que se abre cuando pulsas sobre el botón de “Delete” en un participante (punto 1 de la imagen), a su vez se abre el modal ( punto 2 de la imagen), para que se pueda dar click al botón de Delete o Close, según sea el caso (punto 3 de la imagen).


![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/participante-delete.png)


## Código asociado a esta vista:

* Router:


``` PHP

Route::resource('participantes', 'ParticipanteController');

```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\routes\web.php

Esto lo que hace es hacer las llamadas delete a la función destroy del ParticipanteController para la eliminación del participante.

* Controller

``` PHP
   public function destroy($id)
    {
        DB::select('CALL sp_delete_participante(:p0)',
                array(
                    'p0' => $id
                ));
        //llenado de la busqueda del evento para que quede igual de como estaba antes de hacer el eliminar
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
        $mensajeDeexito="deleted";
        return view('participantes.index' , compact('participantes_lista', 'eventos', 'estados', 'eventoAntesSeleccionado', 'mensajeDeexito'));
    }
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\app\Http\Controllers\ParticipanteController.php

Esto lo que hace es la llamada delete del participante y con la ID pasada por parámetro, en esta función se ejecuta un Stored Procedured que elimina al participante (para ver este esté Stored Procedured puede visitar la sección de base de datos y migraciones de esta wiki), después de esto se llama a las funciones básicas con sus respectivos Selects que pintan la vista del Index (para mayor información visitar la página de la página principal de participantes de esta wiki).

* View

``` HTML
    <a data-toggle="modal" data-target="#eliminarModal{{$participante->id}}">
        <button class="btn btn-danger">
        Delete 
        </button>
    </a>
    <div class="modal fade" id="eliminarModal{{$participante->id}}">
        <div class="modal-dialog modal-dialog-centered" role="document">
            <div class="modal-content">
              <div class="modal-header">
                <h5 class="modal-title" id="exampleModalLongTitle">Delete participant</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                  <span aria-hidden="true">&times;</span>
                </button>
              </div>
              <div class="modal-body">
                Are you sure to delete this participant?
              </div>
              <div class="modal-footer">

                <form style="display:inline" method="POST" action="{{route('participantes.destroy',$participante->id)}}">
                        {!!method_field('DELETE')!!}
                        {!!csrf_field()!!}
                        <button class="btn btn-danger" type="submit">Delete</button>                 
                </form>
                    <button type="button" class="btn btn-secondary" data-dismiss="modal">Close</button>
              </div>
            </div>
        </div>
    </div>
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\resources\views\participantes\tabla.blade.php

En este archivo se encuentra primero  un botón que al pulsarlo te despliega un modal, el cual te muestra el mensaje para la eliminación, en este se llena el formulario y si se da click en el botón Delete dentro del modal se ejecuta el formulario de llama a la función destroy del participante.

