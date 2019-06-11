







==================================================
Instituto Tecnológico de Costa Rica

Área académica de Ingeniería en computadores
Taller de Programación

Primer Semestre
Documentación

Profesor:
Alejandro Vargas Chaves

Estudiantes:
Mauro Andrés Navarro Obando
Axel Cordero Martínez


Grupo: 05                                                           Año: 2019
==================================================

 
Introducción

      El presente proyecto es un punto clave en el inicio de la comprensión de los campos que comprende la carrera de Ingeniería en computadores. Este proyecto es una continuación del segundo proyecto, el cual se tiene que ver un poco más enfocado a la parte de la creación de una buena interfaz gráfica, adaptada a un ambiente de carreras de formula 1. Se espera mejorar la interfaz en comparación con la del proyecto pasado.
Se espera poder mejorar la manejo que se tiene sobre programación y electrónica y poder desarrollar el proyecto correctamente o al menos la mayoría del mismo, lograr añadirle ciertas nuevas funciones al carro y tener buenas bases para futuros proyectos. Realmente se espera que al final del proyecto se haya logrado obtener una mejor comprensión general y también al menos tener una idea de conexión de Sockets, programación en arduino, entre otras cosas y que el carro tenga al menos una funcionalidad apropiada y que realice todos o la mayoría de los procesos solicitados para el mismo. Además de que la interfaz gráfica permita al usuario tener un mejor uso y comprensión del programa.


 
Objetivo General
Crear una interfaz grafica adaptada a un ambiente de fórmula 1, así como mejorar ciertos aspectos del carro.

Objetivos Específicos
•	Mejorar el carro en aspectos como el manejo y la respuesta con la conexión de Sockets
•	Crear una nueva interfaz, la cual comprenda muchos más detalles, como el manejo de automóviles, pilotos, 
        escuderías
•	Pasar el carro a una placa perforada
•	Crear una interfaz con buna estética y que sea fácil de comprender por el usuario
•	 Construir un software que aplique los principios de programación aprendidos
•	 Aplicar métodos de ordenamiento de datos vistos en clase

 
Desarrollo

-Diseño

I)	Hardware:
El Diseño del Hardware será intentando imitar en lo más posible un automóvil, así como se implementó en el proyecto anterior, pero se le añadirán algunas nuevas funciones como el que encienda las luces traseras cuando está detenido, y que se vea más presentable en cuanto a cables y placa perforada.

II)	Software:
Se tomará como Software la parte de la interfaz gráfica, la cual se basará en lo que es presentar ventanas con las que el usuario puede interactuar, ya sea escogiendo pilotos, autos, escuderías, o realizando un test drive con el que el auto pueda ser manejado apropiadamente, también se buscará que se vea estético y que tenga imágenes de fondo relacionadas con las carreras de Fórmula I.




-Diagramas de módulos
I)	Diagrama del circuito
 
-Partes:
•	Node MCU
•	Relé derecho
•	Relé izquierdo
•	Componente 74LS164
•	8 leds
•	Batería recargable (5V)
•	Baterías AA (6,1V)
•	Fotoresistencia
II)	Diagrama Hardware – Software

-Partes:
•	Node MCU
•	Componente 74LS164
•	Fotoresistencia
•	8 leds
•	Socket
•	Lógica de python
•	Lógica de arduino
•	Interfaz





III)	Diagrama de clases
-Las clases principales que deberían de ser utilizadas, son las que se encarguen de manejar:
•	Pilotos: la cual debe de contener Nombre, edad, nacionalidad, temporada, cantidad de competencias, participación destacada, competencias fallidas, RGP, REP, índice ganador de escudería.

•	Autos: la cual principalmente debe manejar Marca, Modelo, País, Foto, Año de temporada, Estado del vehículo , Consumo de los motores, Sensores, Peso, Eficiencia, Opción para agregar autos.

•	Escuderías: que debe presentar el nombre, logo, ubicación, patrocinadores, opción para visualizar pilotos y automóviles.



Discusion:
Los estudiantes no tuvieron muchos problemas, pero no se pudo concluir todo el proyecto en un estado de perfección, por ejemplo: tuvimos errores con implementar imágenes en una ventana exterior de la principal, solo de fondo, y con pickle los estudiantes si pudieron hacer que funcione a un cierto nivel pero les costó, lo que se pudo implementar fue una interfaz con mucha estética y fácil para el usuario interactuar, y se pudo implementar todo a orientación de objetos, con una interfaz de test drive que sirve pero con tal vez muchos errores.
Pudieron crear todas las ventanas pedidas, que la mayoría funcionan, los estudiantes encontraron un bug con las imágenes que no me cargaban y al meterles un botón “falso” lo cual tira un error hace que las imágenes aparezcan, pero desaparecen los botones de una ventana.
Pero además de eso, todo en su estado funcional y correcto.


 
Conlcusiones
•	Se logró mejorar el carro, pero no tanto como se hubiera querido, no se tuvo de mucho tiempo para el carro, ya que la mayoría fue dedicada a la parte de software, a diferencia del proyecto pasado.

•	Realmente se lograron implementar todas las  ventanas que se pidió en la tarea, pero estás no funcionan de la mejor manera, o de la manera que se quería en un principio.

•	Se hizo el intento de pasar a placa perforada, y la interfaz si tiene una buena estética, imágenes de fondo relacionadas al tema y es compresible por el usuario.

•	Si se lograron implementar los conocimientos vistos en clase, sobre todo la parte de la programación orientada a objetos que era el cabio principal de este proyecto a comparación de los anteriores, aunque la verdad se siente como que faltó un poco de preparación antes de empezar con este tipo de programación.

•	No se lograron utilizar métodos de ordenamiento, pues no se tuvo la oportunidad de llegar a ese punto de desarrollo en el programa.
