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

¡Por supuesto! Aquí tienes un ejemplo de cómo podrías estructurar una wiki en GitHub que indique el modelo de trabajo Scrum para un proyecto universitario, utilizando los campos "To Do", "Progress" y "Done" en GitHub Projects:

## Modelo de Trabajo Scrum para Proyecto Universitario

### Descripción

El modelo de trabajo Scrum es un enfoque ágil utilizado en la gestión de proyectos, especialmente en entornos donde los requisitos pueden cambiar con frecuencia. Este modelo se basa en la colaboración, la transparencia y la adaptabilidad, lo que lo hace adecuado para proyectos universitarios donde los equipos enfrentan desafíos y plazos ajustados.

<h4>Metodología de Trabajo</4>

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

<h4>Reuniones y Roles</h4>

<p>Además de la organización de tareas en GitHub Projects, también llevamos a cabo reuniones periódicas para mantenernos actualizados y abordar cualquier problema o impedimento. Estas son algunas de las prácticas y roles que hemos adoptado:</p>

<p>- <b>Sprint Planning</b>: Antes de cada sprint, realizamos una reunión de planificación para seleccionar las tareas a incluir en el sprint y establecer objetivos claros.</p>
<p>- <b>Daily Stand-up</b>: Realizamos reuniones diarias de seguimiento, donde cada miembro del equipo comparte su progreso, menciona cualquier impedimento y coordina las tareas restantes.</p>
<p>- <b>Sprint Review</b>: Al final de cada sprint, llevamos a cabo una revisión para demostrar el trabajo completado al cliente o profesor y recibir retroalimentación.</p>
<p>- <b>Scrum Master</b>: Hemos designado a un miembro del equipo como Scrum Master, quien es responsable de facilitar el proceso Scrum, coordinar reuniones y resolver impedimentos.</p>


![photo1686102158](https://github.com/CodeSystem2022/LosBorbocoders-TercerSemestre/assets/95186593/8bb9f52f-2b75-4abc-8ba5-6fa8173ee153)