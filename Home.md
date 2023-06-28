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

![photo1686102158](https://github.com/CodeSystem2022/LosBorbocoders-TercerSemestre/assets/95186593/8bb9f52f-2b75-4abc-8ba5-6fa8173ee153)