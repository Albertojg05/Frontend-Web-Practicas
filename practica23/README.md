# Frontend-Web-Practicas

## PRACTICA 23 - El panel del gimnasio: el buscador con RxJS

#### 1. ¿qué diferencia hay entre un signal y un Observable?
Un signal siempre tiene un valor actual que puedes leer al instante y sirve para el estado de la vista. Un Observable es un flujo de eventos en el tiempo y sirve para manejar operaciones asíncronas con operadores como debounceTime o switchMap.
#### 2. ¿qué problema evita switchMap y qué pasaría con mergeMap?
switchMap cancela la petición anterior si llega una nueva búsqueda, evitando que respuestas viejas y lentas sobrescriban el resultado actual. Con mergeMap, todas las peticiones seguirían corriendo en paralelo y se mostraría en pantalla la última en llegar, aunque fuera de una búsqueda vieja.
#### 3. ¿qué pasa si se quita catchError y la API se apaga?
El error mata al flujo principal del Observable, dejándolo cerrado para siempre: aunque se vuelva a prender la API después, el buscador ya no volvería a funcionar hasta recargar la página.