# Sistema de Citas de Consultorio Médico

Acerca de

En este sistema de citas se puede acceder como administrador o como usuario (doctor, paciente), donde el administrador tiene credenciales para ingresar al menú de opciones donde puede registrar nuevos usuarios, crear citas y relacionarlas entre ellos, así como eliminar cualquier dato que haya dado de alta, mientras que los usuarios solo pueden iniciar sesión con credenciales otorgadas previamente en el registro para ver las citas que tienen programadas.


Proyecto

Descripcion de Clases:`
* Clase Main: contiene la mayor parte del desarrollo del programa que hace valor a la interaccion con el humano: menus, impresiones, registro de las modificaciones en archivos CSV, etc. 
* Clase Usuario: contiene atributos base (id, contraseña, rol) para despues extender a las demas clases.
* Clase Administrador: contiene los metodos principales para dar de alta a los usuarios.
* Clase Doctor: contiene un atributo extra (especialidad) de la extension Usuario, asi como el metodo para ver sus citas.
* Clase Paciente: contiene un atributo extra (edad) de la extension Usuario, asi como el metodo para ver sus citas.
* Clase Cita: contiene los atributos base para la creación de la cita (folio, fecha, hora, motivo).
* Clase SistemaCitas contiene las listas de los usuarios y citas registradas, asi como los metodos para eliminar cita y usuario.

Diagrama de flujo

![Diagrama de flujo-Evidencia-Computación en JAVA](https://github.com/user-attachments/assets/f7b5a72e-6a10-46eb-b59a-f299dbcef5f0)





