# Bienvenido a Los Borbocoders wiki!

## Introduccion
Esta wiki proporciona información detallada sobre el desarrollo de código.

El repositorio abarca el proyecto integrador para la Tecnicatura de Programación de la UTN. 
El proyecto se trata de una VIRTUAL WALLET es una billetera virtual, que puede ser muy util de aplicar para cuando se requiere manejar depositos, utilizando registros de usuarios, autenticación, control de saldos y depositos. Todo esto en el lenguaje de Python con una conexión a la base de datos PostgreSQL.
PostgreSQL es una base de datos relacional que permite crear, gestionar y consultar base de datos relacionales de gran tamaño.

## Team

* [Martín Ojeda](https://github.com/ojedam13)
* [Paulina Rodriguez](https://github.com/Houndss)
* [Emilse Zalazar](https://github.com/KnowMadDev)
* [Axel Fornerod](https://github.com/Axelforn)
* [Javier Gomez](https://github.com/javigoall)
* [Kevin Córdoba](https://github.com/knlc01)
* [Alessandra Marcano](https://github.com/AlessandraMarcano)
* [Matias Didzius](https://github.com/Matias-99)
* [Augusto Britos](https://github.com/agusb95)

##### SCRUM MASTER : Augusto Britos

<h2>¿Qué contiene la Virtual Wallet?</h2>



<h4>1.Registro de usuarios</h4>

<p>- Tiene una función que solicita al usuario un nombre, un email y un password. </p>

<p>- Verifica si el usuario existe y almacena esta información en la base. </p>

<p>- Si no existe sale el siguiente mensaje de error ('Ya existe un usuario con ese nombre o correo electrónico.'). </p>

<p>- Existe una tabla para almacenar los usuarios.<p>


<h4>2.Autenticación</h4> 

<p>- Hay una función que solicita al usuario datos de login (user y password). </p>
  
<p>- Comprueba si los datos ingresados coinciden con los almacenados en la base de datos y permita el acceso si la autenticación es exitosa. </p>


<h4>3.Saldo de la cuenta</h4> 

<p>- Hay una función que recupera y muestra el saldo actual del usuario.  </p>

<p>- Existe una tabla para almacenar las cuentas y saldos de cuentas de los usuarios en la base.  </p>


<h4>4.Depósito</h4>

<p>- Hay una función que solicita al usuario el monto a depositar. </p>
<p>- Ademas actualiza el saldo en la base de datos sumando el del deposito. </p>


<h4>5.Retiro</h4>

<p>- Hay una función que solicita al usuario el monto a retirar que además verifique si el saldo disponible es suficiente para realizar el retiro.  </p>
<p>- En tal caso que se actualiza el saldo en la base restando el monto retirado. </p>


<h2>Metodología de Trabajo</h2>

<p>En nuestro proyecto, hemos adoptado el modelo de trabajo Scrum y utilizamos la funcionalidad de GitHub Projects para organizar nuestras tareas. Hemos creado tres columnas principales en nuestro tablero de proyecto: "To Do", "Progress" y "Done". </p>

<h5>To Do</h5>

<p>En la columna "To Do", listamos todas las tareas pendientes que deben abordarse durante el proyecto. Estas tareas se derivan del Product Backlog, que es una lista priorizada de elementos de trabajo definidos en colaboración con el cliente o el profesor del curso.</p>

<p>Cada tarea en la columna "To Do" se representa mediante un issue en GitHub, que contiene información relevante sobre la tarea, como una descripción detallada, criterios de aceptación y asignación a un miembro del equipo.</p>

 ![image](https://github.com/CodeSystem2022/LosBorbocoders_ProyectoFinal/assets/80652770/5cc06b88-3463-45cc-b147-7b1c0eead9ef)


<h5>Progress</h5>

<p>Cuando un miembro del equipo comienza a trabajar en una tarea, la mueve a la columna "Progress" en GitHub Projects. Esto indica que la tarea está en proceso y que alguien está trabajando activamente en ella. Es importante actualizar el estado de las tareas regularmente y realizar seguimientos para garantizar un progreso constante.</p>

 ![image](https://github.com/CodeSystem2022/LosBorbocoders_ProyectoFinal/assets/80652770/9c357b4d-11e1-4c3e-8119-9df062c7a79a)


<h5>Done</h5>

<p>Una vez que se completa una tarea, se mueve a la columna "Done". Esto indica que la tarea ha sido finalizada y cumple con los criterios de aceptación establecidos. Al mover una tarea a la columna "Done", el equipo puede obtener una visión clara de las tareas completadas y medir el progreso general del proyecto.</p>

 ![image](https://github.com/CodeSystem2022/LosBorbocoders_ProyectoFinal/assets/80652770/edae2e7c-08fe-498e-9f1e-859b8a026a9a)

<h2>Issues</h2>

<h4>Título</h4>

<p>Las tareas tienen un título que indica la acción a realizar</p>

![image](https://github.com/CodeSystem2022/LosBorbocoders_ProyectoFinal/assets/80652770/d3fe2aca-00d0-4fec-9320-a2b4f46eaddf)

<h4>Assigned</h4>

<p>La función "assigned" se refiere a la asignación de un issue o una tarea específica a un colaborador del proyecto.Cuando un issue está asignado a alguien, esa persona es notificada de su asignación y se le considera responsable de abordar y resolver el problema. Esto ayuda a organizar y distribuir las tareas entre los miembros del equipo y facilita el seguimiento del progreso del proyecto.</p>

![image](https://github.com/CodeSystem2022/LosBorbocoders_ProyectoFinal/assets/80652770/40df7ea6-f963-4ea1-8632-d5569e108e70)

<h4>Label</h4>

<p>Las labels se representan como etiquetas de texto que se asignan a los elementos para proporcionar información adicional sobre ellos. Estas etiquetas suelen tener colores asociados, lo que facilita la identificación visual rápida de la categoría</p>

![image](https://github.com/CodeSystem2022/LosBorbocoders_ProyectoFinal/assets/80652770/2f8ad0f8-422e-485a-af8a-c606eb560caa)

<h4>Milestone</h4>

<p>Un milestone se utiliza para agrupar un conjunto de tareas o problemas relacionados que deben completarse en un período de tiempo determinado o como parte de una meta específica. Representa un punto de referencia o un hito importante en el progreso del proyecto.</p>

![image](https://github.com/CodeSystem2022/LosBorbocoders_ProyectoFinal/assets/80652770/13875c4f-500d-4f8d-bb77-7609e840a2ec)

<h4>Status</h4>

<p>El status se refiere al estado actual de un issue, pull request u otro elemento dentro de un proyecto. Proporciona información sobre el estado actual del elemento y su progreso.

El estado de un issue o pull request puede ser representado por diferentes etiquetas o categorías que indican su estado actual. Algunos ejemplos comunes de estados incluyen:</p>
     <ul>
        <li>To Do</li>
        <li>In Progress</li>
        <li>Done</li>
      </ul>

![image](https://github.com/CodeSystem2022/LosBorbocoders_ProyectoFinal/assets/80652770/9bb858ba-1289-452d-8921-8b9119e21bdb)

<h4>Repository</h4>
<p>Esta etiqueta dice el repositorio que corresponde a la issue. Los repositorios son fundamentales para la colaboración y el desarrollo de proyectos de software. Proporcionan un entorno centralizado para el almacenamiento de código fuente, el seguimiento de cambios y la colaboración entre los miembros del equipo.</p>

![image](https://github.com/CodeSystem2022/LosBorbocoders_ProyectoFinal/assets/80652770/b10f2535-dbcc-41cb-b4e8-5ac098a72b0a)

<h4>Comentario</h4>
<p>Los comentarios en las issues permiten a los colaboradores del proyecto a compartir sus opiniones, sugerencias, soluciones o cualquier otra información relevante relacionada con el problema en cuestión</p>

 ![image](https://github.com/CodeSystem2022/LosBorbocoders_ProyectoFinal/assets/80652770/a913861d-0236-4cc2-a89a-a5116a0d785f)



<h3>Reuniones y Roles</h3>

<p>Además de la organización de tareas en GitHub Projects, también llevamos a cabo reuniones periódicas para mantenernos actualizados y abordar cualquier problema o impedimento. Estas son algunas de las prácticas y roles que hemos adoptado:</p>

<p>- <b>Sprint Planning</b>: Antes de cada sprint, realizamos una reunión de planificación para seleccionar las tareas a incluir en el sprint y establecer objetivos claros.</p>
<p>- <b>Daily Stand-up</b>: Realizamos reuniones diarias de seguimiento, donde cada miembro del equipo comparte su progreso, menciona cualquier impedimento y coordina las tareas restantes.</p>
<p>- <b>Sprint Review</b>: Al final de cada sprint, llevamos a cabo una revisión para demostrar el trabajo completado al cliente o profesor y recibir retroalimentación.</p>
<p>- <b>Scrum Master</b>: Hemos designado a un miembro del equipo como Scrum Master, quien es responsable de facilitar el proceso Scrum, coordinar reuniones y resolver impedimentos.</p>


![photo1686102158](https://github.com/CodeSystem2022/LosBorbocoders-TercerSemestre/assets/95186593/8bb9f52f-2b75-4abc-8ba5-6fa8173ee153)