* Realizar inicio de sesión
##### CU01:Realizar inicio de sesión

| Campo  | Información |
| ------------- | ------------- |
| Nombre| Stiven Fernando Baquero Herrera |
| Descripción  | El usuario profesor ingresa dos datos indispensables usuario y contraseña donde seleccionara el botón iniciar sesión.  |
| Datos de entrada  | Usuario, Contraseña |
| Datos de Salida  | Inicio de sesión|
| Actor  | Profesor   |

Flujo

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Ingresa los datos usuario y contraseña|  |
| 2)Click en el botón iniciar sesión y contraseña|  |
| |3)El sistema valida información ingresada |
| |4)Otorga acceso al profesor |

Excepciones

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Ingresa los datos usuario y contraseña|  |
| 2)Click en el botón iniciar sesión y contraseña|  |
| |3)Contraseña o usuario incorrecto |
| |4)Prueba de 3 veces cierra el aplicativo |
* Realizar registro usuario


##### CU02:Realizar registro usuario
| Campo  | Información |
| ------------- | ------------- |
| Nombre| Stiven Fernando Baquero Herrera |
| Descripción  | El usuario profesor puede realizar el registro de otro profesor o estudiante dentro del aplicativo seleccionando el botón registro y diligenciando los datos solicitados..  |
| Datos de entrada  | profesor,nombres,apellidos,sku,cedula,usuario,semestre, |
| Datos de Salida  | Registro realizado correctamente entrega contraseña y usuario |
| Actor  | Profesor   |

Flujo

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón registrar|  |
| 2)Diligencia los datos solicitados:Profesor,nombres,apellidos,sku,cedula,usuario,semestre,|  |
| |3)El sistema carga los datos en la base de datos |
| |4)Registro realizado, otorga usuario y contraseña |

Excepciones

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón registrar|  |
| 2)Diligencia los datos solicitados:Profesor,nombres,apellidos,sku,cedula,usuario,semestre,|  |
| |3)Datos faltantes o campos sin diligenciar |
| |4)El sistema si no llena los datos no deja avanzar debe salir de la ventana |

* Crear estudiante
##### CU03:Crear estudiante
| Campo  | Información |
| ------------- | ------------- |
|| Nombre| Stiven Fernando Baquero Herrera |
| Descripción  | El usuario profesor puede realizar el registro de otro profesor o estudiante dentro del aplicativo seleccionando el botón registro y diligenciando los datos solicitados..  |
| Datos de entrada  | Estudiante,nombres,apellidos,sku,cedula,usuario,semestre, |
| Datos de Salida  | Registro realizado correctamente entrega contraseña y usuario |
| Actor  | Profesor   |

Flujo

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón registrar|  |
| 2)Diligencia los datos solicitados:Estudiante,nombres,apellidos,sku,cedula,usuario,semestre,|  |
| |3)El sistema carga los datos en la base de datos |
| |4)Registro realizado, otorga usuario y contraseña |

Excepciones

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón registrar|  |
| 2)Diligencia los datos solicitados: Estudiante,nombres,apellidos,sku,cedula,usuario,semestre,|  |
| |3)Datos faltantes o campos sin diligenciar |
| |4)El sistema si no llena los datos no deja avanzar debe salir de la ventana |

* Modificar estudiante
##### CU04:Modificar estudiante
| Campo  | Información |
| ------------- | ------------- |
| Nombre| Stiven Fernando Baquero Herrera |
| Descripción  | El usuario profesor es el único perfil que puede editar datos del estudiante como nombres apellidos sku o cedula, seleccionando el botón modificar perfil  |
| Datos de entrada  | Datos a editar |
| Datos de Salida  | Modificación exitosa|
| Actor  | Profesor   |

Flujo

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Ingresa al aplicativos seleccionamos botón modificar perfil puede consultarlo por cedula o sku |  |
| 2)Modifica los datos necesarios en el perfil escogido o seleccionado|  |
| |3)El carga los campos editados en la base de datos del aplicativo |
| |4)Modificación o ajuste exitoso |

Excepciones

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Ingresa al aplicativos seleccionamos botón modificar perfil puede consultarlo por cedula o sku |  |
| 2)Modifica los datos necesarios en el perfil escogido o seleccionado|  |
| |3)Datos faltantes o campos sin diligenciar |
| |4)El sistema si no llena los datos no deja avanzar debe salir de la ventana |

* Crear semestre
##### CU05:Crear semestre
| Campo  | Información |
| ------------- | ------------- |
| Nombre| Stiven Fernando Baquero Herrera |
| Descripción  | El usuario profesor es el único perfil que puede crear un semestre seleccionando el botón crear semestre asignamos nombre,id y sku damos guardar registro |
| Datos de entrada  | Nombre,id,sku |
| Datos de Salida  | Registro creado correctamente|
| Actor  | Profesor   |

Flujo

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón registrar semestre|  |
| 2)Diligencia los datos solicitados: Id,nombres,sku,|  |
| |3)El sistema carga los datos en la base de datos |
| |4)Registro realizado |

Excepciones

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón registrar semestre|  |
| 2)Diligencia los datos solicitados: Id,nombres,sku,|  |
| |3)Datos faltantes o campos sin diligenciar |
| |4)El sistema si no llena los datos no deja avanzar debe salir de la ventana |

* Crear Materia
##### CU06:Crear Materia
| Campo  | Información |
| ------------- | ------------- |
| Nombre| Stiven Fernando Baquero Herrera |
| Descripción  | El usuario profesor es el único perfil que puede crear un materia seleccionando el botón crear materia asignamos nombre,credito y sku damos guardar registro |
| Datos de entrada  | Nombre,credito,sku |
| Datos de Salida  | Registro creado correctamente|
| Actor  | Profesor   |

Flujo

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón registrar materia|  |
| 2)Diligencia los datos solicitados: nombres,credito,sku,|
| |3)El sistema carga los datos en la base de datos |
| |4)Registro realizado |

Excepciones

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón registrar semestre|  |
| 2)Diligencia los datos solicitados:nombres,credito,sku,|
| |3)Datos faltantes o campos sin diligenciar |
| |4)El sistema si no llena los datos no deja avanzar debe salir de la ventana |

* Modificar materia
##### CU07:Modificar materia
| Campo  | Información |
| ------------- | ------------- |
| Nombre| Stiven Fernando Baquero Herrera |
| Descripción  | El usuario profesor es el único perfil que puede modificar un materia seleccionando el botón modificar materia damos guardar registro |
| Datos de entrada  | Damos a modificar |
| Datos de Salida  | Registro Modificado correctamente|
| Actor  | Profesor   |

Flujo

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón modificar  materia|  |
| 2)Diligencia los datos solicitados a modificar,|
| |3)El sistema carga los datos en la base de datos |
| |4)Modificacion realizado |

Excepciones

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón modificar  materia|  |
| 2)Diligencia los datos solicitados a modificar,|
| |3)Datos faltantes o campos sin diligenciar |
| |4)El sistema si no llena los datos no deja avanzar debe salir de la ventana |


* Crear actividad
##### CU08:Crear actividad
| Campo  | Información |
| ------------- | ------------- |
| Nombre| Stiven Fernando Baquero Herrera |
| Descripción  | El usuario profesor es el único perfil que puede crear una actividad  seleccionando el botón crear actividad  asignamos nombre y sku damos guardar registro |
| Datos de entrada  | Nombre,sku |
| Datos de Salida  | Registro creado correctamente|
| Actor  | Profesor   |

Flujo

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón registrar actividad|  
| 2)Diligencia los datos solicitados: nombres,sku,|
| |3)El sistema carga los datos en la base de datos |
| |4)Registro realizado |

Excepciones

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón modificar  materia|  |
| 2)Diligencia los datos solicitados a modificar,|
| |3)Datos faltantes o campos sin diligenciar |
| |4)El sistema si no llena los datos no deja avanzar debe salir de la ventana |


* Modificar actividad

##### CU09:Modificar actividad
| Campo  | Información |
| ------------- | ------------- |
| Nombre| Stiven Fernando Baquero Herrera |
| Descripción  | El usuario profesor es el único perfil que puede modificar una actividad seleccionando el botón modificar actividad damos guardar registro |
| Datos de entrada  | Damos a modificar |
| Datos de Salida  | Registro Modificado correctamente|
| Actor  | Profesor   |

Flujo

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón modificar  actividad|  |
| 2)Diligencia los datos solicitados a modificar,|
| |3)El sistema carga los datos en la base de datos |
| |4)Modificacion realizado |

Excepciones

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón modificar  materia|  |
| 2)Diligencia los datos solicitados a modificar,|
| |3)Datos faltantes o campos sin diligenciar |
| |4)El sistema si no llena los datos no deja avanzar debe salir de la ventana |


* Registrar nota
##### CU010:Registrar nota
| Campo  | Información |
| ------------- | ------------- |
| Nombre| Stiven Fernando Baquero Herrera |
| Descripción  | El usuario profesor es el único perfil que puede crear una nota  seleccionando el botón crear nota  asignamos nota guardar registro |
| Datos de entrada  | Nota |
| Datos de Salida  | Registro creado correctamente|
| Actor  | Profesor   |

Flujo

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón registrar nota|  
| 2)Diligencia los datos solicitados:nota|
| |3)El sistema carga los datos en la base de datos |
| |4)Registro realizado |

Excepciones

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón modificar  Nota|  |
| 2)Diligencia los datos solicitados a crear,|
| |3)Datos faltantes o campos sin diligenciar |
| |4)El sistema si no llena los datos no deja avanzar debe salir de la ventana |

* Modificar Nota
##### CU011:Modificar Nota
| Campo  | Información |
| ------------- | ------------- |
| Nombre| Stiven Fernando Baquero Herrera |
| Descripción  | El usuario profesor ingresa dos datos indispensables usuario y contraseña donde seleccionara el botón iniciar sesión.  |
| Datos de entrada  | Usuario, Contraseña |
| Datos de Salida  | Inicio de sesión|
| Actor  | Profesor   |

Flujo

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón modificar  nota|  |
| 2)Diligencia los datos solicitados a modificar,|
| |3)El sistema carga los datos en la base de datos |
| |4)Modificacion realizado |

Excepciones

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón modificar  Nota|  |
| 2)Diligencia los datos solicitados a modificar,|
| |3)Datos faltantes o campos sin diligenciar |
| |4)El sistema si no llena los datos no deja avanzar debe salir de la ventana |


* Consultar notas
##### CU012:Consultar notas
| Campo  | Información |
| ------------- | ------------- |
| Nombre| Stiven Fernando Baquero Herrera |
| Descripción  | El usuario profesor y estudiantes pueden consultar las notas y resultado de las notas seleccionando el botón consultar nota diligenciando el dato cedula |
| Datos de entrada  | Cedula o sku del  estudiante si desea realizar un filtro|
| Datos de Salida  | Notas del estudiante|
| Actor  | Profesor   |

Flujo

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón consular nota|  |
| 2)Diligencia los datos solicitados a consultar,|
| |3)El sistema carga los datos en la base de datos |
| |4)Datos obtenidos  |
Excepciones

| Actor  | Sistema|
| ------------- | ------------- |
| 1)Click en el botón consular nota|  |
| 2)Diligencia los datos solicitados a consultar,|
| |3)Datos faltantes o campos sin diligenciar |
| |4)El sistema no obtiene los datos |
