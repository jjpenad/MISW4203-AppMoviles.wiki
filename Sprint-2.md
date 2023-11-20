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

3. En todos nuestros elementos visuales hacemos uso de la funcionalidad de DataBinding. De acuerdo a la documentación oficial, esto representa una mejora en comparación de el uso de R.id para el acceso a los objetos visuales.

![image](https://github.com/jjpenad/MISW4203-AppMoviles/assets/60227671/f6e0a248-2d63-42e9-bd8d-9ec19b1a93ae)

![image](https://github.com/jjpenad/MISW4203-AppMoviles/assets/60227671/e8bc370c-c1dc-4a10-b3ef-058a76bb98ae)

![image](https://github.com/jjpenad/MISW4203-AppMoviles/assets/60227671/3e98e4df-8413-4317-bc89-534249d1ac60)

## Perfilamiento
1. Google Pixel XL API 29
![image](https://github.com/jjpenad/MISW4203-AppMoviles/assets/60227671/7d7914fc-7019-4dca-a192-6e8098a71d79)

Las principales vistas con mayor consumo de energia son aquellas que listan información, que en nuestro caso son ArtistList, AlbumList y CollectorList. El uso de memoria se mantiene cerca de 70MB en promedio y el uso de la CPU en promedio fue de 38%.