# Documento de Arquitectura
# DrawIt!!!

## Integrantes:
* Nicole Vanessa Montaña Gómez
* Daniel Esteban Ramos Jiménez
* Yeison Steven Barreto Rodríguez

## Resumen:
La propuesta de nuestro proyecto es crear una plataforma interactiva que usa la técnica de gamificación que permite aprender mientras te diviertes, puede usarse en el ámbito académico, familiar, personal. Similar a Kakoot!, Pinturillo, Quizizz, ofrece la posibilidad de interactuar en tiempo real con los diversos participantes dentro de la sala.

## Descripción:
Para nuestra propuesta nos basamos en Kahoot!, Quizizz con referencia al estilo didáctico y evaluativo que estos tienen, y con Pinturillo nos guiamos en el formato lúdico y gráfico para que los participantes logren dibujar con libertar en el tablero propuesto.
El objetivo de realizar este proyecto es crear un producto educativo divertido con el cual se podrán evaluar aspectos de dibujo o con el simple motivo de distraerse. Buscamos enfocarnos en la enseñanza o práctica de diversos conceptos mediante un mecanismo más artístico, para suplir con los deseos o necesidades del participante.

## Funcionalidades:
Las funcionalidades de que tiene nuestro juego según su rol son:
 	 
![image](https://user-images.githubusercontent.com/79550161/206377092-1081ce3e-b570-4506-b390-74b83a9bfa51.png)
![image](https://user-images.githubusercontent.com/79550161/206377112-70877369-2881-4e5f-91d9-2b433530c839.png)

### Detalles de las funcionalidades:
* Visualizar pantalla participante: El creador de la partida puede visualizar cada una de las pantallas de los jugadores que se unan a la parida, observando en tiempo real lo que los participantes están dibujando.
* Agregar pregunta: El creador de la partida debe agregar una pregunta que haga referencia al objetivo de la partida en el espacio correspondiente.
* Agregar pista: El creador de la partida podrá agregar una pista con el fin de ayudar a los demás participantes, utilizando el botón correspondiente.
* Crear una partida: Un usuario podrá crear una partida, si tiene los permisos necesarios, para iniciar con el juego, y permitir que los demás participantes se unan.
* Seleccionar ganador: El creador de la partida podrá escoger a un solo ganador entre los demás participantes, al seleccionar la opción que aparece al oprimir su nombre.
* Visualizar la pregunta:  Un participante podrá visualizar la pregunta dada por el creador de la partida en el espacio correspondiente, para poder empezar a pintar.
* Visualizar la pista: El participante podrá visualizar la pista dada por el creador de la partida si es el primero en oprimir el botón de Obtener pista.
* Dibujar: La aplicación cuenta con un espacio para que el participante pueda dibujar por medio de puntos lo deseado.
* Se una a una partida: Un usuario podrá unirse a una partida si tiene los permisos necesarios.

## Supuestos:
* Los usuarios poseen una conexión estable y veloz, evitando que se presenten inconsistencias por la latencia.
* El usuario ya esta previamente registrado en el directorio de ingreso del juego, para determinar los permisos necesarios.

## Restricciones:
* Los servicios usados para la realización de la aplicación deben pertenecer a Microsoft Azure.
* La aplicación debe cumplir con cada uno de los atributos de calidad especificados, uno de disponibilidad, dos de seguridad y uno de mantenibilidad.
* La arquitectura planteada e implementada debe permitir escalar horizontalmente.
* Al implementar la arquitectura se debe observar una separación física de los componentes.
* El profesor debe aprobar los dos atributos de calidad de seguridad planteados.
* Se debe implementar un ciclo de integración continua.
* Se debe escanear el código por medio de SonarQube.
