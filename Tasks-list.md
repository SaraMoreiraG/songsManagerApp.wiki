## 🔧 Setup inicial

### Crear Proyecto Angular
`ng new songsManagerApp --routing --style=css`
`cd songsManagerApp`

### Configurar TailwindCss
`npm install -D tailwindcss@3.4.1 autoprefixer@10.4.0 postcss`
`npx tailwindcss init`

### Configurar Json Server
* `npm install json-server --save-dev`
* Crear server/db.json con contenido inicial:
`{`
  `"songs": [`
    `{ "id": 1, "title": "Imagine", "artist": "John Lennon", "year": 1971 }`
  `]`
`}`
* Agregar script en package.json:
`"scripts": {`
  `"start:server": "json-server --watch server/db.json --port 3000"`
`}`

* Run: `npm run start:server`

### Configurar Traducciones Con NgxTranslate

### Estructurar Carpetas Base (core, shared, features, assets, i18n)

### Configurar Routing Básico

### Inicializar StateStore (NgRx, SignalStore o BehaviorSubjects)

⚙️ Lógica y servicios

 crearModeloCancion

 crearServicioCanciones

 implementarGetCanciones

 implementarPostCancion

 implementarPutCancion

 implementarDeleteCancion

 manejarErroresApi

 implementarSpinnersYLoaders

🎨 Tareas de UI (Backlog UI)

📄 Listado de canciones

 crearComponenteListaCanciones

 mostrarListaCanciones

 mostrarEstadoCargaCanciones

 mostrarMensajeError

➕ Crear canción

 crearComponenteFormularioCancion

 implementarValidacionFormulario

 mostrarMensajeExitoAlCrear

✏️ Editar canción

 reutilizarFormularioParaEditar

 precargarDatosCancion

 mostrarMensajeExitoAlEditar

🗑 Eliminar canción

 implementarBotonEliminar

 mostrarConfirmacionEliminar

 mostrarMensajeExitoAlEliminar

🌍 Internacionalización

 crearArchivosTraduccion

 traducirTextosInterfaz

📱 Responsive y diseño

 aplicarEstilosResponsive

 aplicarEstilosMobileFirst

 usarClasesTailwindDeUtilidad

🧪 Testing

 testearServicioCanciones

 testearFormularioCancion

 testearComponenteListaCanciones

