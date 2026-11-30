# Frontend-Web-Practicas

## PRACTICA 22 - El panel del gimnasio: crear y editar clases

#### 1. si el formulario ya valida, ¿por qué también valida el servidor?
Porque el frontend se puede saltar fácilmente (desde DevTools o Postman); el servidor protege la base de datos.
#### 2. ¿por qué httpResource para leer y HttpClient para crear, editar y eliminar?
httpResource es reactivo y está hecho para lecturas (GET) automáticas; HttpClient es para acciones manuales del usuario (POST, PATCH, DELETE).
#### 3. ¿qué pasa si se olvida el subscribe()?
La petición nunca se envía, porque los Observables no se ejecutan hasta que alguien se suscribe.
#### 4. ¿a qué pieza de React corresponden las rutas hijas (children), el interceptor y el guardia?
children a rutas anidadas con <Outlet/>, el interceptor a interceptores de Axios (o un wrapper de fetch) y el guardia a un <ProtectedRoute>.
#### 5. ¿cuándo se ejecuta el guardia y por qué salir() tiene que navegar al login?
El guardia solo corre al intentar entrar a una ruta. Si ya estás adentro y cierras sesión, no vuelve a ejecutarse solo, por eso salir() te manda manualmente a /login.
#### 6. ¿cómo decide un mismo formulario, con dos rutas, si manda POST o PATCH?
Revisando si hay un id en la URL: sin id manda POST (crear) y con id manda PATCH (editar).
#### 7. ¿por qué el estado del formulario no se puede observar con un computed()?
Porque computed() solo reacciona a Signals, y FormGroup no usa señales internamente.
#### 8. ¿qué diferencia hay entre canActivate y canDeactivate, y qué casos no cubre la guarda de salida?
canActivate controla la entrada a una ruta y canDeactivate la salida. La guarda de salida no cubre cerrar la pestaña, recargar (F5) ni escribir otra URL en el navegador.