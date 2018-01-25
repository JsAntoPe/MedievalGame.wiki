Una implementacion del patron observer usando la libreria de ReactiveX. Se usa el timeObserver, el cual emite un numero de un stream infinito cada intervalo de tiempo fijado. Mediante el metodo subscribe en el servicio de recolector, se toma la notificacion despreciando el valor emitido y se realiza un incremento de los recursos según el valor del recolector.
Hay otro timeobserver en el servicio timer, con otros intervalos para realizar avisos al servicio de emisión de eventos, igualmente este desprecia el valor emitido por el observer.

[https://github.com/ReactiveX/rxjs](https://github.com/ReactiveX/rxjs)
[https://www.learnrxjs.io/](https://www.learnrxjs.io/)