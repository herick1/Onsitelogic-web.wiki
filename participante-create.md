# Pagina de creación de un participante

Esta pagina lo componen principalmente un modal que se abre cuando pulsas sobre el boton de create a participant (punto 1 de la imagen) y se abre el modal ( punto 2 de la imagen) para por ultimo darle click al boton de proceed para poder realizar la creación del participante


![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/participante-create.png)


Codigo asociado a esta vista

* Router:


``` PHP

Route::resource('participantes', 'ParticipanteController');

```
este archivo lo puedes encontrar en la ruta \Onsitelogic-web\routes\web.php

Esto lo que hace es hacer las llamadas get y post a la función store y create del ParticipanteController segun sea el caso

* Controller

``` PHP
    public function create()
    {
        $estados = DB::select(DB::raw("SELECT * 
                                        FROM Lugar 
                                        where tipo = 'Estado'"
        ));
        return view('participantes.create', compact('estados'));
    }

```
este archivo lo puedes encontrar en la ruta \Onsitelogic-web\app\Http\Controllers\ParticipanteController.php

Esto lo que hace es la llamada get para abrir la vista create y solo se le pasa por parametro los estados ya que estos son necesarios para el select adentro del mismo


``` PHP
    public function store(\App\Http\Requests\ParticipanteRequest $request)
    {

        $this->validate($request,[ 'parroquiaSelect' => [ new \App\Rules\validarLugar($request->input('parroquiaSelect'))],
                                   'cedula' => [ new \App\Rules\validarParticpanteRepetido($request->input('primer_nombre'),
                                                                              $request->input('segundo_nombre'),
                                                                              $request->input('primer_apellido'),
                                                                              $request->input('segundo_apellido'),
                                                                              $request->input('fecha_de_nacimiento'))]
        ]);
          
        if($request->input('parroquiaSelect')>0)
        {
            DB::select('CALL sp_insert_participante(:p0, :p1, :p2, :p3, :p4, :p5, :p6, :p7, :p8 , :p9 )',
                    array(
                        'p0' =>  $request->input('cedula'),
                        'p1' =>  $request->input('email'),
                        'p2' =>  $request->input('primer_nombre'),
                        'p3' =>  $request->input('segundo_nombre'),
                        'p4' =>  $request->input('primer_apellido'),
                        'p5' => $request->input('segundo_apellido'),
                        'p6' => $request->input('fecha_de_nacimiento'),
                        'p7' => $request->input('telefono'),
                        'p8' => $request->input('tipo'),
                        'p9' => $request->input('parroquiaSelect'),
                    ));
            //esto lo hago ya que si comparo directamente en el query me da un error
            $p0= $request->input('cedula');
            $p1 = $request->input('email');
            $p2 =  $request->input('primer_nombre');
            $p3 =  $request->input('segundo_nombre');
            $p4 =  $request->input('primer_apellido');
            $p5 = $request->input('segundo_apellido');
            $p6 = $request->input('fecha_de_nacimiento');
            $p7 = $request->input('telefono');
            $p8 = $request->input('tipo');
            $id_participante=0;
            //buscamos la id del participante
            $participantesID = DB::select(DB::raw("SELECT id
                                              FROM Participante
                                              WHERE cedula = $p0 and email = '$p1'
                                              and pimer_nombre = '$p2'
                                              and segundo_nombre = '$p3'
                                              and primer_apellido =  '$p4'
                                              and segundo_apellido = '$p5'
                                              and fecha_de_nacimiento = '$p6'
                                              and telefono = '$p7'
                                              and tipo = '$p8'"
            ));
            foreach ($participantesID as $participanteID) {
                $id_participante=$participanteID->id;
            }
            $eventos = DB::select(DB::raw("SELECT id, nombre
                                           from Evento"
            )); 
            //insertamos al participante en toda la tabla de historial_usuario_evento
            //TODO se puede hacer directo con un trigger (revisar stored procedured en DDL)
            foreach ($eventos as $eventoValue) {
                DB::select('CALL sp_insertar_historial(:p0, :p1, :p2)',
                    array(
                        'p0' =>  0,
                        'p1' =>  $id_participante,
                        'p2' =>  $eventoValue->id,
                ));
            }
            $mensajeDeexito="created";
        }
        else{
            $mensajeDeexito=null;
        }
        $eventos = DB::select(DB::raw("SELECT id, nombre
                                       from Evento"
        )); 
        $participantes_lista = DB::select(DB::raw("SELECT p.* , 0 as asistencia, 0 as idHistorial
                                                   FROM Participante p
                                                    ORDER BY cedula"
        ));
        $estados = DB::select(DB::raw("SELECT * 
                                        FROM Lugar 
                                        where tipo = 'Estado'"
        ));
        $eventoAntesSeleccionado= null;
        return view('participantes.index' , compact('participantes_lista', 'eventos', 'estados', 'eventoAntesSeleccionado', 'mensajeDeexito'));
    }
```
este archivo lo puedes encontrar en la ruta \Onsitelogic-web\app\Http\Controllers\ParticipanteController.php

Esto lo que hace es la llamada post al momento de recibir un formulario del create, y para esta función primero se validan que el request sea valido , posteriormente se hacen unas validaciones adicionales para el caso en que la parroquia sea nula o que el participante sea repetido, si el mismo cumple con todas estas validaciones entoncces se procede a llenar el stored procedured de insertar con lso datos del request asociado (ver base de datos y migraciones en la wiki) , posteriormente a esta creación se llama al participante para obtener su id asignada y poder asi llenar el otro stored procedured que es referente a la tabla de muchos a muchos de "historial_participante_evento" en el cual se enlaza ese participante con todos los eventos, luego de esto se crea un mensaje de exito para que sea mostrado en el index, y luego se hace de nuevo el llenado de los parametros que necesita el index de participante (ver pagina inicial de participantes aqui en la wiki).


* View


``` HTML
    <div class="text-left">
    <form method="POST" action="{{ route('participantes.store') }}">
    {!!csrf_field()!!}
    <div id="create" class="modal fade" role="dialog">
      <div class="modal-dialog modal-lg">
        <!-- Modal content-->
        <div class="modal-content">
          <div class="modal-header">
            <h4>Create a new participant</h4>
            <button type="button" class="close" data-dismiss="modal">&times;</button>
          </div>
          <div class="modal-body">
                @include('participantes.create')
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
                    <h4 id="messageBox2" class="modal-title">Confirm create participant</h4>
                </div>
                <div class="modal-body" style="font-weight: normal;">
                    Are you sure to create this participant?
                </div>
                <div class="modal-footer" style="text-align: center !important">
                    <input  data-toggle="modal" class="btn btn-info" type="submit" value="Proceed" >
                    <button type="button" class="btn btn-default" data-dismiss="modal">Back</button>
                </div>
            </div>
        </div>
    </div>
    </div>
    </form>

```
este archivo lo puedes encontrar en la ruta \Onsitelogic-web\resources\views\participantes\index.blade.php

En este archivo se llena lo que corresponde al modal para mostrar la creación del participante con su respectivo modl interno para hacer la confirmación de dicha creación, ademas de su respectivo formulario el cual esta contenido en lo que es la vista "participantes.create" , esta vista esta en la ruta \Onsitelogic-web\resources\views\participantes\create.blade.php


* Particularidades

Una particularidad interesante es el hecho del llenado dinamico del Lugar para la dirección del participante para esto puede ver la seccion de lugar dinamico aqui en la wiki

Tambien esta el maneja de validaciones por parte del servidor , y del cliente para esto puede ver la seccion de validaciones aqui en la wiki

