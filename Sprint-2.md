## Retrospectiva Sprint 2
![Retrospectiva Sprint 2](https://github.com/jjpenad/MISW4203-AppMoviles/assets/97612376/387873ac-345f-4ab9-9888-a8c5b2bbac24)

## Gráfica de velocidad iteración 1 
![Gráfico de Velocidad Iteración 1](https://github.com/jjpenad/MISW4203-AppMoviles/assets/97612376/d268c400-0114-4ab9-bdba-8661c3d762cb)

## Microoptimizaciones
### Uso de corrutinas
1. Como se observa en la siguiente imagen, todos nuestros ViewModels hacen uso del distpacher Default cuando traen la información de los diferentes servicios, principalmente por el proceso de copia que hacen por cada elemento recibido
![image](https://github.com/jjpenad/MISW4203-AppMoviles/assets/60227671/05e3025c-3968-4573-9404-88ccb45dfb2f)

2. Todos nuestros servicios hacen uso del Dispatcher IO para las operaciones de red y llamados al Backend REST 
![image](https://github.com/jjpenad/MISW4203-AppMoviles/assets/60227671/dc1aa4ae-3426-4119-b339-f5389a243957)

