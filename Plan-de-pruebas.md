# Plan de Pruebas para la Aplicación Android VinilosApp
## 1. Introducción
Este documento describe el plan de pruebas para la aplicación VinilosApp para Android desarrollada en Kotlin. El objetivo de este plan es definir las actividades de prueba que se llevarán a cabo durante el ciclo de vida del proyecto. 

## 2. Objetivos de las Pruebas
El objetivo principal de las pruebas es asegurar la calidad de la aplicación, garantizando que todas las funcionalidades trabajen como se espera y que se cumplan los requisitos del usuario.

## 3. Funcionalidades a Probar
Sprint 1:
> * Ver listado de álbumes
> * Ver detalle de un álbum

Sprint 2:
> * Ver listado de artistas
> * Ver detalle de un artista
> * Ver listado de colecciones

Sprint 3:
> * Ver detalle de una colección
> * Crear un álbum
> * Asociar tracks con un álbum

## 4. Estrategia de Pruebas
Se realizarán varios tipos de pruebas, incluyendo:

* <u>Pruebas manuales:</u> Se realizarán pruebas manuales para verificar la funcionalidad y usabilidad de la aplicación.
* <u>Pruebas de regresión:</u> Se realizarán pruebas de regresión para asegurar que las nuevas características o modificaciones no rompan la funcionalidad existente.
* <u>Pruebas de unidad:</u> Se utilizará JUnit para realizar pruebas de unidad en el código de Kotlin.
* <u>Pruebas end-to-end:</u> Se utilizará Espresso para realizar pruebas end-to-end en la aplicación.

## 5. Criterios de Aceptación
Los criterios de aceptación para cada prueba se definirán con base en los requisitos del usuario. Cada funcionalidad debe trabajar como se espera y debe cumplir con los requisitos del usuario.

## 6. Programación de las Pruebas
Las pruebas se programarán para ser realizadas durante las etapas de desarrollo y antes de las liberaciones de la aplicación.

## 7. Recursos Necesarios
Para realizar las pruebas se necesitarán los siguientes recursos:

* Emulador virtual de dispositivo Android que cuente mínimo con la versión Lollipop del sistema operativo
* Android Studio para pruebas de unidad y end-to-end (Espresso)