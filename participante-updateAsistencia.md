# Pagina de Actualización de asistencia de un participante

Esta pagina la compone principalmente botones y un modal que se abre cuando pulsas sobre el boton de No (punto 2 de la imagen) el corresponde a que no hayas seleccionado ningun evento previamente (punto 1 de la imagen)y se abre el modal de equivocación ( punto 3 de la imagen), en caso de qu la asistencia se cambie correctamente hay que selecionar un evento punto 4 de la imagen) y clickiar sobre los botones (Yes/No) segun sea el caso (punto 5 de la imagen).


![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/participante-updateAsistencia.png)


Codigo asociado a esta vista

* Router:


``` PHP

Route::post('UpdateAsistencia/{id?}/{asistencia?}', ['as' => 'UpdateAsistencia', 'uses'=> 'ParticipanteController@UpdateAsistencia'])->where('id' , "[0-9]+")->where('asistencia' , "[0-1]+");

//este get solo es necesario porque si ocurre una eventualidad con el post el puede agarrar el router get y devolverte a la vista inicial sin que se explote la aplicacion
Route::get('UpdateAsistencia/{id?}/{asistencia?}', 'ParticipanteController@index');

```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\routes\web.php

Esto lo que hace es hacer las llamadas post a la función UpdateAsistencia del ParticipanteController, ademas existe un get para esta función por si se ocurre el caso de que quieres refrescar la pagna y esta en URL esta opción activada no explote la aplicación.


* Controller

``` PHP
     public function UpdateAsistencia($id, $asistencia) 
    {
        DB::select('CALL sp_update_asistencia(:p0, :p1)',
                array(
                    'p0' => $id,
                    'p1' => $asistencia

                ));
        $participantes_lista = DB::select(DB::raw("SELECT p.* , h.asistencia, h.id as idHistorial
                                                   FROM Participante p, historial_usuario_evento h, historial_usuario_evento j
                                                   WHERE p.id=h.fk_participante AND 
                                                   h.fk_evento=j.fk_evento AND j.id = $id
                                                   ORDER BY h.asistencia DESC, cedula"
        ));
        $eventos = DB::select(DB::raw("SELECT id, nombre
                                       from Evento"
        ));
        $estados = DB::select(DB::raw("SELECT * 
                                        FROM Lugar 
                                        where tipo = 'Estado'"
        ));
        //esto es para no perder los datos del select del index al refrescar la pagina
        $eventoAntesSeleccionado=null;
        $eventoAntesSeleccionados=DB::select(DB::raw("SELECT e.id, e.nombre
                                                    from Evento e, historial_usuario_evento h
                                                    WHERE e.id=h.fk_evento AND h.id = $id"
        ));
        foreach ($eventoAntesSeleccionados as $evento) {
            $eventoAntesSeleccionado=$evento;
        }
        $mensajeDeexito="updated the assistance";
        return view('participantes.index' , compact('participantes_lista', 'eventos', 'estados', 'eventoAntesSeleccionado','mensajeDeexito'));
    }
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\app\Http\Controllers\ParticipanteController.php

Esto lo que hace es la llamada post para cambiar la asistencia de los participantes, par esto se pasa por parametro la id correspondiente de la tabla "historial_usuario_evento" y el valor boleano de la asistencia (1/0) y este llama a su vez a un stored procedured que actualiza dicha información, despues de esto lo que se hace es el llenado normal de la tabla index con sus respectivos parametros (para ver mas información visitar la pagina principal de los participantes en esta wiki).


* View

``` HTML
     @if($participante->asistencia == 1)
        @if($participante->idHistorial != 0)
                <form style="display:inline" method="POST" action="{{route('UpdateAsistencia', [$participante->idHistorial,0])}}">
                    {!!csrf_field()!!}
                        <button class="btn btn-success"  type="submit" style="width: 50px;">
                        Yes
                        </button>                 
                </form>
            @else
                <button data-toggle="modal" data-target="#updateasistenciaModal"class="btn btn-success" style="width: 50px;">
                Yes
                </button>
            @endif
        @else
            @if($participante->idHistorial != 0)
                <form style="display:inline" method="POST" action="{{route('UpdateAsistencia', [$participante->idHistorial, 1])}}">
                    {!!csrf_field()!!}
                        <button class="btn btn-danger"  type="submit" style="width: 50px;">
                        No
                        </button>                 
                </form>
            @else
                <button class="btn btn-danger" data-toggle="modal" data-target="#updateasistenciaModal" style="width: 50px;">
                No
                </button>
            @endif
    @endif 

    <!-- modal de updateasistencia sin haber puesto un evento-->
    <div class="modal fade" id="updateasistenciaModal" tabindex="-1" role="dialog" aria-hidden="true">
        <div class="modal-dialog modal-dialog-centered" role="document">
            <div class="modal-content">
              <div class="modal-header">
                <h5 class="modal-title" id="exampleModalLongTitle">Choose an event first</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                  <span aria-hidden="true">&times;</span>
                </button>
              </div>
              <div class="modal-body" style="font-weight: normal;">
                To be able to update an attendance you must first select an event
              </div>
              <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-dismiss="modal">Close</button>
              </div>
            </div>
        </div>
    </div>                 
            
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\resources\views\participantes\tabla.blade.php

En este archivo se llena lo que corresponde a los botones como sea el caso de que no se haya seleccionado ningun evento anteriormente y se mueste el modal, o que si se hay seleccionado un evento y se puede  hacer la llamada a la funcion UpdateAsistencia.
