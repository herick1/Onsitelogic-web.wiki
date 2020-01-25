# Página de creación de un evento

Esta página la componen principalmente un modal que se abre cuando pulsas sobre el botón de “Create a event" (punto 1 de la imagen), y se abre el modal ( punto 2 de la imagen) para por ultimo darle click al botón de Proceed o Close según sea el caso, y con esto realizar la creación del evento.


![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/evento-create.png)


## Código asociado a esta vista.

* Router:


``` PHP

Route::resource('eventos', 'EventoController');

```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\routes\web.php

Esto lo que hace es hacer las llamadas Get y Post a las funciones Store y Create del EventoController según sea el caso.

* Controller

``` PHP
    public function create()
    {
        $estados = DB::select(DB::raw("SELECT * 
                                        FROM Lugar 
                                        where tipo = 'Estado'"
        ));
        return view('eventos.create', compact('estados'));
    }
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\app\Http\Controllers\EventoController.php

Esto lo que hace es la llamada Get para abrir la vista Create,  solo se le pasa por parámetro los estados, ya que estos son necesarios para el Select del HTML adentro del mismo.


``` PHP
    public function store(\App\Http\Requests\EventoRequest  $request)
    {

        $this->validate($request, ['fecha_fin' => ['date', new \App\Rules\validarFechas($request->input('fecha_inicio'))], 
                                   'parroquiaSelect' => [ new \App\Rules\validarLugar($request->input('parroquiaSelect'))]

        ]);

        if( $request->input('parroquiaSelect') > 0) {
            DB::select('CALL sp_insert_evento(:p0, :p1, :p2, :p3, :p4, :p5)',
                    array(
                        'p0' =>  $request->input('tipo'),
                        'p1' =>  $request->input('nombre'),
                        'p2' =>  $request->input('cantidad_de_personas'),
                        'p3' =>  $request->input('fecha_inicio'),
                        'p4' =>  $request->input('fecha_fin'),
                        'p5' => $request->input('parroquiaSelect'),
            )); 
            $p0 =$request->input('tipo');
            $p1 =  $request->input('nombre');
            $p2 =  $request->input('cantidad_de_personas');
            $p3 =  $request->input('fecha_inicio');
            $p4 =  $request->input('fecha_fin');
            $p5 = $request->input('parroquiaSelect');
            //buscamos la id del evento
            $eventosID = DB::select(DB::raw("SELECT id
                                              FROM Evento
                                              WHERE tipo = '$p0' and nombre = '$p1'
                                              and cantidad_de_personas = $p2
                                              and fecha_inicio = '$p3'
                                              and fecha_fin =  '$p4'
                                              and fk_Lugar = $p5"
            ));
            foreach ($eventosID as $eventoID) {
                $id_evento=$eventoID->id;
            }
            $participantes = DB::select(DB::raw("SELECT id
                                           from Participante"
            )); 
            //insertamos al participante en toda la tabla de historial_usuario_evento
            //TODO se puede hacer directo con un trigger (revisar stored procedured en DDL)
            foreach ($participantes as $participante) {
                DB::select('CALL sp_insertar_historial(:p0, :p1, :p2)',
                    array(
                        'p0' =>  0,
                        'p1' =>  $participante->id,
                        'p2' =>  $id_evento,
                ));
            }
            $mensajeDeexito="created";
        }
        else{
            $mensajeDeexito=null;
        } 
        $estados = DB::select(DB::raw("SELECT * 
                                        FROM Lugar 
                                        where tipo = 'Estado'"
        ));    
        $eventos_lista = DB::table('Evento')->get();
        return view('eventos.index' , compact('eventos_lista', 'estados', 'mensajeDeexito'));
    }
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\app\Http\Controllers\EventoController.php

Esto lo que hace es la llamada Post al momento de recibir un formulario del Create, y para esta función primero se valida que el Request sea válido, posteriormente se hacen unas validaciones adicionales para el caso en que la parroquia sea nula o que el evento tenga la fecha de inicio se menor a la fecha fin, si el mismo cumple con todas estas validaciones entonces se procede a llenar el Stored Procedured de insertar con los datos del Request asociado (ver base de datos y migraciones en esta wiki) , posteriormente a esta creación se llama al evento para obtener su ID asignada y poder así llenar el otro Stored Procedured que es referente a la tabla N:N de "historial_usuario_evento" en la cual se enlaza ese evento con todos los participantes, luego de esto se crea un mensaje de éxito para que sea mostrado en el Index, y luego se hace de nuevo el llenado de los parámetros que necesita el Index de evento (ver página inicial de eventos aquí en esta wiki).


* View


``` HTML
    <div id="create" class="modal fade" role="dialog">
      <div class="modal-dialog modal-lg">
        <!-- Modal content-->
        <div class="modal-content">
          <div class="modal-header">
            <h4>Create a new event</h4>
            <button type="button" class="close" data-dismiss="modal">&times;</button>
          </div>
          <div class="modal-body">
                <div class="text-left">
                <form method="POST" action="{{ route('eventos.store') }}">
                {!!csrf_field()!!}
                @include('eventos.create')
          </div>
          <div class="modal-footer">
          </div>
        </div>
      </div>
    </div>

    <div class="modal fade stick-up CreatenYesNoModal" tabindex="-1" role="dialog" aria-labelledby="CreatenYesNoModal" id="CreatenYesNoModal" aria-hidden="true">
        <div class="modal-dialog modal-dialog-centered">
            <div class="modal-content">
                <div class="modal-header">
                    <h4 id="messageBox2" class="modal-title">Confirm create event</h4>
                </div>
                <div class="modal-body" style="font-weight: normal;">
                    Are you sure to create this event?
                </div>
                <div class="modal-footer" style="text-align: center !important">
                    <input  data-toggle="modal" class="btn btn-info" type="submit" value="Proceed" >
                    <button type="button" class="btn btn-default" data-dismiss="modal">Back</button>
                </div>
            </div>
        </div>
    </div>
    </form>
</form>
```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\resources\views\eventos\index.blade.php

En este archivo se llena lo que corresponde al modal para mostrar la creación del evento con su respectivo modal interno para hacer la confirmación de dicha creación, además de su respectivo formulario el cual está contenido en lo que es la vista "eventos.create" , esta vista está en la ruta \Onsitelogic-web\resources\views\eventos\create.blade.php


* Particularidades

Una particularidad interesante es el hecho del llenado dinámico del Lugar para la dirección del evento para esto puede ver la sección de lugar dinámico aquí en esta wiki.

También está el maneja de validaciones por parte del servidor , y del cliente para esto puede ver los archivos de Rules y Request dentro del código del repositorio.
