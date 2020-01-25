# Página de Actualización de un participante

Esta página la compone principalmente un modal que se abre cuando pulsas sobre el botón de Update (punto 1 de la imagen), se abre el modal ( punto 2 de la imagen), para darle click al botón de Proceed o Close según sea el caso, y con esto poder realizar la actualización del participante.


![](https://github.com/herick1/Onsitelogic-web/blob/master/public/captures/participante-update.png)


## Código asociado a esta vista

* Router:


``` PHP

Route::resource('participantes', 'ParticipanteController');

```
este archivo lo puedes encontrar en la ruta \Onsitelogic-web\routes\web.php

Esto lo que hace es las llamadas Get y Post a la funciones edit y update del ParticipanteController según sea el caso.

* Controller

``` PHP
    public function edit($id)
    {
        //presentar formulario para actualizar mensaje
        $participantes_listas = DB::select(DB::raw("SELECT p.* , l3.id as parroquiaID , l3.nombre as parroquiaNombre,
                                        l2.id as municipioID, l2.nombre as municipioNombre, l1.id as estadoID , l1.nombre as estadoNombre
                                        FROM Participante p, lugar l1, lugar l2, lugar l3
                                        where p.id=$id and p.fk_Lugar= l3.id and l3.fk_Lugar = l2.id and l2.fk_Lugar= l1.id
                                        ORDER BY cedula"
        ));
        //esto lo hago asi ya que primero lo busco pero el problema es que este participante no tiene las columnas que me faltan del lugar , es por esto que lo traigo asi 
        $participantes_lista=DB::table('Participante')->where('id',$id)->first();
        foreach ($participantes_listas as $participanteID) {
            $participantes_lista=$participanteID;
            $estadoID= $participanteID->estadoID;
            $municipioID= $participanteID->municipioID;
        }
        $estados = DB::select(DB::raw("SELECT * 
                                        FROM Lugar 
                                        where tipo = 'Estado'"
        ));
        $municipios = DB::select(DB::raw("SELECT * 
                                        FROM Lugar 
                                        where fk_Lugar = $estadoID and tipo = 'Municipio'"
        ));
        $parroquias = DB::select(DB::raw("SELECT * 
                                        FROM Lugar 
                                        where fk_Lugar = $municipioID and tipo = 'Municipio'"
        ));
        return view('participantes.edit', compact('participantes_lista', 'estados', 'municipios', 'parroquias'));
    }

```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\app\Http\Controllers\ParticipanteController.php

Esto lo que hace es la llamada Get para abrir la vista Update y solo se le pasa por parámetro la ID de ese participante,  este lo busca y genera un tabla con los atributos del participante y los campos correspondiente a su dirección como lo es el estado, el municipio y la parroquia a la cual corresponde,  con estos datos llama a la vista edit para que la misma pueda pintarse con estos datos.


``` PHP
   public function update(\App\Http\Requests\ParticipanteRequest $request, $id)
    {
        $this->validate($request,[ 'parroquiaSelect' => [ new \App\Rules\validarLugar($request->input('parroquiaSelect'))],
                                   'cedula' => [ new \App\Rules\validarParticpanteRepetidoUpdate($id, $request->input('primer_nombre'),
                                                                              $request->input('segundo_nombre'),
                                                                              $request->input('primer_apellido'),
                                                                              $request->input('segundo_apellido'),
                                                                              $request->input('fecha_de_nacimiento'))]
        ]);

        //por si se ejecuta un parroquia igual a 0 
        if($request->input('parroquiaSelect') > 0){
            DB::select('CALL sp_update_participante(:p0, :p1, :p2, :p3, :p4, :p5, :p6, :p7, :p8, :p9, :p10)',
                    array(
                        'p0' =>  $id,
                        'p1' =>  $request->input('cedula'),
                        'p2' =>  $request->input('email'),
                        'p3' =>  $request->input('primer_nombre'),
                        'p4' =>  $request->input('segundo_nombre'),
                        'p5' =>  $request->input('primer_apellido'),
                        'p6' =>  $request->input('segundo_apellido'),
                        'p7' =>  $request->input('fecha_de_nacimiento'),
                        'p8' => $request->input('telefono'),
                        'p9' => $request->input('tipo'),
                        'p10' => $request->input('parroquiaSelect'),
                    ));            

            $mensajeDeexito="updated";
        }
        else{
            $mensajeDeexito=null;
        }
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
        return view('participantes.index' , compact('participantes_lista', 'eventos', 'estados', 'eventoAntesSeleccionado', 'mensajeDeexito'));
    }

```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\app\Http\Controllers\ParticipanteController.php

Esto lo que hace es la llamada Put al momento de recibir un formulario del edit, y para esta función primero se validan que el Request sea válido , posteriormente se hacen unas validaciones adicionales para el caso en que la parroquia sea nula o que el participante sea repetido, si el mismo cumple con todas estas validaciones entonces se procede a llenar el Stored Procedured de actualizar al participante con los datos del Request asociado (ver base de datos y migraciones en esta wiki), posteriormente a esta actualización se crea un mensaje de éxito para que sea mostrado en el Index,  luego se hace de nuevo el llenado de los parámetros que necesita el Index de participantes (ver página inicial de participantes aquí en la wiki).

* View


``` HTML
    <form method="POST" action="{{ route('participantes.update', $participante->id) }}">
                {!!method_field('PUT')!!}
                {!!csrf_field()!!}  
    <div id="actualizarModal{{$participante->id}}" class="modal fade" role="dialog">
      <div class="modal-dialog modal-lg">
        <!-- Modal content-->
        <div class="modal-content">
          <div class="modal-header">
            <h4>Update participant</h4>
            <button type="button" class="close" data-dismiss="modal">&times;</button>
          </div>
            <div class="text-left">
          <div class="modal-body" id="contenedorDeModalActualizar{{$participante->id}}">
          </div>
          <div class="modal-footer">
          </div>
        </div>
      </div>
    </div>

    <div class="modal fade stick-up UpdateYesNoModal{{$participante->id}}" tabindex="-1" role="dialog" aria-labelledby="UpdateYesNoModal{{$participante->id}}" id="UpdateYesNoModal{{$participante->id}}" aria-hidden="true">
        <div class="modal-dialog modal-dialog-centered">
            <div class="modal-content">
                <div class="modal-header">
                    <h4 id="messageBox2" class="modal-title">Confirm update participant</h4>
                </div>
                <div class="modal-body" style="font-weight: normal;">
                    Are you sure to update this participant?
                </div>
                <div class="modal-footer" style="text-align: center !important">
                    <input  data-toggle="modal" class="btn btn-info" type="submit" value="Proceed" >
                </div>
            </div>
        </div>
    </div>
    </form>
</form>

```
Este archivo lo puedes encontrar en la ruta \Onsitelogic-web\resources\views\participantes\tabla.blade.php

En este archivo se llena lo que corresponde al modal para mostrar la actualización del participante con su respectivo modal interno para hacer la confirmación de dicha actualización, además de su respectivo formulario el cual está contenido en lo que es la vista "participantes.update" , esta vista está en la ruta \Onsitelogic-web\resources\views\participantes\update.blade.php , a diferencia de la vista de crear que está incluida en el index esta es llamada dinámicamente por un script que se ejecuta cada vez que uno presiona el botón del Update (ver imagen el punto 1).

Código del botón:

``` HTML
    <a data-toggle="modal" data-target="#actualizarModal{{$participante->id}}" >
        <button class="btn btn-primary" onclick="selecionadoActualizar({{$participante->id}})">
        Update
        </button>
    </a>
```

Código del script

``` JavaScript
    selecionadoActualizar = function(id){
        fetch(`/participantes/`+id+`/edit`,{ method:'get' })
        .then(response  =>  response.text() )
        .then(html      =>  {   document.getElementById("contenedorDeModalActualizar"+id).innerHTML = html ;
                                document.getElementById("texto").value = ""
         })
    }
```

Con esto el script ejecuta una petición Get para traer el contenido del formulario del edit y pegarlo en el modal, en el modal es donde se puede mandar la petición PUT para el update del participante.


* Particularidades

Una particularidad interesante es el hecho del llenado dinámico del Lugar para la dirección del participante para esto puede ver la sección de lugar dinámico aquí en esta wiki.

También está el maneja de validaciones por parte del servidor , y del cliente para esto puede ver los archivos de Rules y Request dentro del código del repositorio.
