# Características del Sistema

# HU001 Registro de Usuario
4.1.1 Descripción y propósito 
El requerimiento de registros de usuario implica la creación de un sistema que permita a los usuarios registrarse en una plataforma. Este sistema debe incluir campos básicos como nombre, correo electrónico, contraseña, y cualquier otra información relevante según las necesidades del proyecto.

El propósito de este requerimiento es permitir que los usuarios creen cuentas personales en la plataforma, lo que les permitirá acceder a funcionalidades exclusivas, personalizar su experiencia y mantener un historial de sus actividades. Además, facilita la gestión de usuarios para los administradores del sistema.

4.1.2 Criterios de aceptación 

1.	Formulario de Registro: El formulario debe incluir campos obligatorios como nombre, correo electrónico y contraseña.
2.	Validación de Datos: El sistema debe validar que el correo electrónico tenga un formato correcto y que la contraseña cumpla con los requisitos de seguridad (por ejemplo, longitud mínima, inclusión de caracteres especiales).
3.	Confirmación de Registro: Después de completar el registro, el usuario debe recibir un correo electrónico de confirmación.
4.	Inicio de Sesión: Los usuarios registrados deben poder iniciar sesión con su correo electrónico y contraseña.
5.	Gestión de Errores: El sistema debe proporcionar mensajes de error claros y específicos si el registro falla (por ejemplo, si el correo electrónico ya está en uso).
6.	Seguridad: Los datos de los usuarios deben ser almacenados de manera segura, cumpliendo con las normativas de protección de datos.

![image](https://github.com/user-attachments/assets/0473b7f5-5651-4536-83ee-02b80bb6137f)

# Revision 

| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Diery         |
| Consistente             | ok          | Yeraldin      |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Diery         |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

# HU002 REGISTRO DE EMPRESA 

4.2.1 Descripción y Prioridad

El requerimiento de registros de empresa implica la creación de un sistema que permita a las empresas registrarse en una plataforma. Este sistema debe incluir campos esenciales como nombre de la empresa, dirección, número de identificación fiscal, correo electrónico de contacto, y cualquier otra información relevante según las necesidades del proyecto.

El propósito de este requerimiento es permitir que las empresas creen cuentas en la plataforma, lo que les permitirá acceder a funcionalidades específicas para negocios, gestionar sus perfiles, y utilizar servicios exclusivos. Además, facilita la administración y seguimiento de las empresas registradas para los administradores del sistema.

4.2.2 Criterios de Aceptación
1.	Formulario de Registro: El formulario debe incluir campos obligatorios como nombre de la empresa, dirección, número de identificación fiscal y correo electrónico de contacto.
2.	Validación de Datos: El sistema debe validar que el correo electrónico tenga un formato correcto y que el número de identificación fiscal sea válido.
3.	Confirmación de Registro: Después de completar el registro, la empresa debe recibir un correo electrónico de confirmación.
4.	Inicio de Sesión: Las empresas registradas deben poder iniciar sesión con su correo electrónico y contraseña.
5.	Gestión de Errores: El sistema debe proporcionar mensajes de error claros y específicos si el registro falla (por ejemplo, si el correo electrónico ya está en uso).
6.	Seguridad: Los datos de las empresas deben ser almacenados de manera segura, cumpliendo con las normativas de protección de datos.


![image](https://github.com/user-attachments/assets/1371142b-4449-4bc9-bbd6-41e8cc1eb445)

# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | ok          | Diery       |


# HU004 Iniciar sección a usuarios ya registrados.

4.3.1 Descripción y Prioridad 

Descripción
El requerimiento de iniciar sesión permite a los usuarios que ya se han registrado en la plataforma acceder a sus cuentas mediante la autenticación de sus credenciales (correo electrónico y contraseña).

Propósito
El propósito de este requerimiento es proporcionar a los usuarios registrados un método seguro y eficiente para acceder a sus cuentas personales. Esto les permite utilizar las funcionalidades exclusivas de la plataforma, gestionar su información personal y realizar acciones específicas según sus permisos.

4.3.2 Criterios de Aceptación

1.	Formulario de Inicio de Sesión: El formulario debe incluir campos para el correo electrónico y la contraseña.
2.	Validación de Credenciales: El sistema debe verificar que el correo electrónico y la contraseña ingresados coincidan con los datos almacenados en la base de datos.
3.	Gestión de Errores: Si las credenciales son incorrectas, el sistema debe mostrar un mensaje de error claro y específico.
4.	Recuperación de Contraseña: Debe haber una opción para que los usuarios recuperen su contraseña en caso de olvido, generalmente mediante un enlace enviado al correo electrónico registrado.
5.	Seguridad: Las credenciales deben ser transmitidas y almacenadas de manera segura, utilizando técnicas de cifrado adecuadas.
6.	Sesión Activa: Una vez autenticado, el usuario debe permanecer conectado hasta que decida cerrar sesión o hasta que la sesión expire por inactividad.


![image](https://github.com/user-attachments/assets/3ef2eaae-afc1-4a45-93e3-df35b0d30cca)

# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | ok          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |


# IDENTIFICADOR HU005
Nombre Recuperación de contraseña.

## Descripción

El requerimiento de recuperación de contraseña permite a los usuarios restablecer su contraseña en caso de que la hayan olvidado. Este proceso generalmente implica la verificación de la identidad del usuario a través de su correo electrónico registrado.

## Propósito
El propósito de este requerimiento es proporcionar a los usuarios un método seguro y eficiente para recuperar el acceso a sus cuentas sin necesidad de intervención manual por parte del soporte técnico. Esto mejora la experiencia del usuario y reduce la carga de trabajo del equipo de soporte.

## Criterios de Aceptación

Formulario de Recuperación: El formulario debe incluir un campo para que el usuario ingrese su correo electrónico registrado.
Envío de Enlace de Restablecimiento: El sistema debe enviar un enlace de restablecimiento de contraseña al correo electrónico proporcionado, si coincide con un usuario registrado.

Verificación de Identidad: El enlace de restablecimiento debe ser único y tener una validez limitada en el tiempo para garantizar la seguridad.
Formulario de Nueva Contraseña: Al hacer clic en el enlace, el usuario debe ser redirigido a un formulario donde pueda ingresar y confirmar una nueva contraseña.

Validación de Nueva Contraseña: La nueva contraseña debe cumplir con los requisitos de seguridad establecidos (por ejemplo, longitud mínima, inclusión de caracteres especiales).

Confirmación de Restablecimiento: Una vez que la contraseña ha sido restablecida, el usuario debe recibir una confirmación de que el proceso se ha completado con éxito.

Seguridad: Todos los datos y enlaces deben ser transmitidos y almacenados de manera segura, utilizando técnicas de cifrado adecuadas

# Revision 

| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | ok          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | ok          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

# Identificador  HU006
Nombre Crear perfil de usuario profesional que incluya información personal.

## Descripción
El requerimiento de crear un perfil de usuario profesional implica la implementación de un sistema que permita a los usuarios registrar y gestionar un perfil profesional en la plataforma. Este perfil debe incluir información personal relevante como nombre, dirección, experiencia laboral, habilidades, y cualquier otra información que sea pertinente para el contexto profesional.

## Propósito
El propósito de este requerimiento es proporcionar a los usuarios una manera de presentar sus credenciales profesionales de manera organizada y accesible. Esto facilita la conexión con otros profesionales, la búsqueda de oportunidades laborales y la gestión de su identidad profesional en línea.

## Criterios de Aceptación
Formulario de Creación de Perfil: El formulario debe incluir campos obligatorios como nombre, dirección, experiencia laboral, habilidades y una foto de perfil.

 Validación de Datos: El sistema debe validar que los campos obligatorios estén completos y que la información ingresada tenga el formato correcto (por ejemplo, fechas en formato válido).

Edición de Perfil: Los usuarios deben poder editar su perfil en cualquier momento para actualizar su información.
Privacidad y Seguridad: Los datos personales deben ser almacenados de manera segura y los usuarios deben tener control sobre qué información es visible públicamente.

Visualización del Perfil: El perfil debe ser visualizable tanto por el usuario como por otros usuarios de la plataforma, según las configuraciones de privacidad.

Interfaz de Usuario: La interfaz debe ser intuitiva y fácil de usar, permitiendo a los usuarios navegar y actualizar su perfil sin dificultades

# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |


# Identificador Hu007

Nombre Editar perfil.

## Descripción
El requerimiento de editar perfil permite a los usuarios modificar la información de su perfil personal o profesional en la plataforma. Esto incluye actualizar datos como nombre, dirección, experiencia laboral, habilidades, foto de perfil, y cualquier otra información relevante.

## Propósito

El propósito de este requerimiento es proporcionar a los usuarios la flexibilidad de mantener su información actualizada y precisa. Esto es crucial para asegurar que los perfiles reflejen la información más reciente y relevante, mejorando la interacción y la confianza entre los usuarios de la plataforma.

## Criterios de Aceptación
Acceso a la Edición: Los usuarios deben poder acceder a la opción de editar su perfil desde su cuenta.

Formulario de Edición: El formulario debe permitir la modificación de todos los campos relevantes del perfil, incluyendo nombre, dirección, experiencia laboral, habilidades y foto de perfil.

Validación de Datos: El sistema debe validar que los datos ingresados cumplan con los formatos requeridos (por ejemplo, formato de correo electrónico, longitud mínima de la contraseña).

Confirmación de Cambios: Después de guardar los cambios, el usuario debe recibir una confirmación de que su perfil ha sido actualizado correctamente.
Seguridad: Los datos deben ser transmitidos y almacenados de manera segura, utilizando técnicas de cifrado adecuadas.

Interfaz de Usuario: La interfaz debe ser intuitiva y fácil de usar, permitiendo a los usuarios editar su perfil sin dificultades

# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

# Identificador HU008

Nombre Permitir cargue de una foto de perfil.

## Descripción
El requerimiento de permitir el cargue de una foto de perfil implica la implementación de una funcionalidad que permita a los usuarios subir una imagen que se utilizará como su foto de perfil en la plataforma. Esta imagen debe ser visible en su perfil y en otras áreas relevantes de la plataforma.

## Propósito
El propósito de este requerimiento es proporcionar a los usuarios la capacidad de personalizar su perfil con una imagen que los represente. Esto mejora la experiencia del usuario, facilita la identificación visual y añade un toque personal a los perfiles.

## Criterios de Aceptación
Formulario de Cargue: El formulario debe incluir una opción para seleccionar y subir una imagen desde el dispositivo del usuario.

Formatos de Imagen: El sistema debe aceptar formatos de imagen comunes como JPEG, PNG y GIF.

Tamaño de Archivo: El sistema debe restringir el tamaño máximo del archivo de imagen para asegurar un rendimiento óptimo (por ejemplo, 5 MB).

Previsualización de Imagen: Antes de guardar, el usuario debe poder ver una previsualización de la imagen seleccionada.

Validación de Imagen: El sistema debe validar que el archivo subido es una imagen y cumple con los requisitos de formato y tamaño.

Almacenamiento Seguro: Las imágenes deben ser almacenadas de manera segura, utilizando técnicas de cifrado adecuadas para proteger la privacidad del usuario.

Actualización de Perfil: Una vez subida, la imagen debe ser visible en el perfil del usuario y en otras áreas relevantes de la plataforma.
Interfaz de Usuario: La interfaz debe ser intuitiva y fácil de usar, permitiendo a los usuarios subir y cambiar su foto de perfil sin dificultades.

# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |



# Identificador HU009
Nombre Permite hacer un banner personalizado.

## Descripción
El requerimiento de permitir la creación de un banner personalizado implica la implementación de una funcionalidad que permita a los usuarios diseñar y subir banners personalizados en la plataforma. Estos banners pueden ser utilizados para promociones, anuncios o personalización de perfiles.

## Propósito
El propósito de este requerimiento es proporcionar a los usuarios la capacidad de personalizar su espacio en la plataforma con banners que reflejen su identidad, promociones o mensajes específicos. Esto mejora la experiencia del usuario y permite una mayor personalización y creatividad.

## Criterios de Aceptación

Formulario de Creación de Banner: El formulario debe permitir a los usuarios seleccionar y subir una imagen desde su dispositivo, así como añadir texto y otros elementos gráficos.

Formatos de Imagen: El sistema debe aceptar formatos de imagen comunes como JPEG, PNG y GIF.

Tamaño de Archivo: El sistema debe restringir el tamaño máximo del archivo de imagen para asegurar un rendimiento óptimo (por ejemplo, 10 MB).
Previsualización del Banner: Antes de guardar, el usuario debe poder ver una previsualización del banner personalizado.

Validación de Imagen: El sistema debe validar que el archivo subido es una imagen y cumple con los requisitos de formato y tamaño.

Almacenamiento Seguro: Los banners deben ser almacenados de manera segura, utilizando técnicas de cifrado adecuadas para proteger la privacidad del usuario.

Interfaz de Usuario: La interfaz debe ser intuitiva y fácil de usar, permitiendo a los usuarios crear y modificar sus banners sin dificultades


# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

# Identificador HU017
Nombre Permite hacer Publicaciones.

## Descripción
El requerimiento de permitir hacer publicaciones implica la implementación de una funcionalidad que permita a los usuarios crear y compartir contenido en la plataforma. Este contenido puede incluir texto, imágenes, videos y enlaces, dependiendo de las capacidades de la plataforma.

## Propósito
El propósito de este requerimiento es proporcionar a los usuarios una manera de interactuar y compartir información con otros miembros de la plataforma. Esto fomenta la participación, el intercambio de ideas y la creación de una comunidad activa y comprometida.

## Criterios de Aceptación

Formulario de Publicación: El formulario debe permitir a los usuarios ingresar texto, subir imágenes y videos, y añadir enlaces.

Validación de Contenido: El sistema debe validar que el contenido cumple con las políticas de la plataforma (por ejemplo, sin contenido ofensivo o inapropiado).

Previsualización de Publicación: Los usuarios deben poder ver una previsualización de su publicación antes de compartirla.

Gestión de Publicaciones: Los usuarios deben poder editar o eliminar sus publicaciones después de haberlas compartido.

Interacción con Publicaciones: Otros usuarios deben poder interactuar con las publicaciones mediante comentarios, “me gusta” y compartidos.

Seguridad y Privacidad: Las publicaciones deben ser almacenadas de manera segura y los usuarios deben tener control sobre la visibilidad de su contenido (por ejemplo, público, solo amigos, privado).

Notificaciones: Los usuarios deben recibir notificaciones sobre las interacciones con sus publicaciones (por ejemplo, comentarios, “me gusta”).

# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

# Identificador HU019
NOMBRE Crear actualizaciones de estado o artículos.

## Descripción
El requerimiento de crear actualizaciones de estado o artículos implica la implementación de una funcionalidad que permita a los usuarios publicar contenido en la plataforma. Este contenido puede ser en forma de breves actualizaciones de estado o artículos más largos y detallados.

## Propósito

El propósito de este requerimiento es proporcionar a los usuarios una manera de compartir información, pensamientos, noticias y otros contenidos relevantes con su red o el público en general. Esto fomenta la interacción, el intercambio de ideas y la creación de una comunidad activa y comprometida.

## Criterios de Aceptación

Formulario de Publicación: El formulario debe permitir a los usuarios ingresar texto, subir imágenes y videos, y añadir enlaces.

Validación de Contenido: El sistema debe validar que el contenido cumple con las políticas de la plataforma (por ejemplo, sin contenido ofensivo o inapropiado).

Previsualización de Publicación: Los usuarios deben poder ver una previsualización de su actualización de estado o artículo antes de compartirlo.

Gestión de Publicaciones: Los usuarios deben poder editar o eliminar sus actualizaciones de estado o artículos después de haberlos compartido.

Interacción con Publicaciones: Otros usuarios deben poder interactuar con las publicaciones mediante comentarios, “me gusta” y compartidos.

Seguridad y Privacidad: Las publicaciones deben ser almacenadas de manera segura y los usuarios deben tener control sobre la visibilidad de su contenido (por ejemplo, público, solo amigos, privado).

Notificaciones: Los usuarios deben recibir notificaciones sobre las interacciones con sus publicaciones (por ejemplo, comentarios, “me gusta”).

# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

# IDENTIFICADOR HU020
NOMBRE publicar actualizaciones de estado o artículos.

## Descripción
El requerimiento de publicar actualizaciones de estado o artículos se refiere a la necesidad de una plataforma o sistema que permita a los usuarios compartir información relevante y actualizada. Esto puede incluir noticias, blogs, actualizaciones de proyectos, o cualquier otro tipo de contenido que mantenga a la audiencia informada y comprometida.

## Propósito
El propósito de este requerimiento es proporcionar una herramienta eficaz para la comunicación y difusión de información. Esto ayuda a mantener a la audiencia informada sobre eventos, cambios, y novedades importantes, fomentando la interacción y el compromiso continuo.

## Criterios de Aceptación
Claridad y Precisión: El contenido debe ser claro, preciso y fácil de entender, sin errores gramaticales ni de ortografía.

Relevancia: El contenido debe ser relevante para la audiencia objetivo y alineado con los objetivos de la plataforma.

Originalidad: El contenido debe ser original y no infringir derechos de autor. Se debe evitar el plagio.

Formato: El contenido debe seguir un formato específico, como el uso de títulos, subtítulos, párrafos, y listas según sea necesario.

Multimedia: Si se incluyen imágenes, videos u otros medios, estos deben ser de alta calidad y relevantes para el contenido.
Frecuencia de Publicación: Debe establecerse una frecuencia de publicación para mantener el contenido actualizado (por ejemplo, semanal, mensual).

Aprobación: Todo contenido debe pasar por un proceso de revisión y aprobación antes de ser publicado para asegurar que cumple con los estándares de calidad.

# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

# IDENTIFICADOR HU021
Nombre Compartir contenido multimedia (imagen, videos, documentos).

## Descripción
El sistema permitirá a los usuarios compartir contenido multimedia, incluyendo imágenes, videos y documentos, a través de la plataforma. Los usuarios podrán subir archivos desde sus dispositivos y compartirlos con otros usuarios o grupos dentro de la aplicación.

## Propósito
El propósito de este requerimiento es mejorar la interacción y colaboración entre los usuarios al permitirles compartir fácilmente contenido multimedia relevante. Esto facilitará la comunicación visual y documental, enriqueciendo la experiencia del usuario y aumentando la eficiencia en la colaboración.

## Criterios de Aceptación

Subida de Archivos:
Los usuarios deben poder subir imágenes, videos y documentos desde sus dispositivos.
El sistema debe soportar los formatos de archivo más comunes (JPEG, PNG, MP4, PDF, etc.).
Los archivos subidos no deben exceder un tamaño máximo predefinido (por ejemplo, 100 MB).

Visualización y Descarga:
Los usuarios deben poder visualizar imágenes y videos directamente en la plataforma.
Los documentos deben ser descargables para su visualización fuera de línea.
La calidad de las imágenes y videos debe mantenerse durante la subida y visualización.

Compartir con Usuarios/Grupos:
Los usuarios deben poder seleccionar destinatarios específicos (individuales o grupos) para compartir el contenido.
El sistema debe notificar a los destinatarios cuando se comparte nuevo contenido con ellos.

Seguridad y Permisos:
Solo los usuarios autenticados deben poder subir y compartir contenido.
Los permisos de acceso deben ser configurables, permitiendo al usuario definir quién puede ver o descargar el contenido compartido.

Interfaz de Usuario:
La interfaz para subir y compartir contenido debe ser intuitiva y fácil de usar.
Debe haber una confirmación visual de que el archivo se ha subido y compartido correctamente.

# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

#  IDENTIFICADOR HU022
Nombre Implementar una funcionalidad de “me gusta” en publicaciones. 

## Descripción
El sistema permitirá a los usuarios indicar que les gusta una publicación mediante un botón de “me gusta”. Esta funcionalidad estará disponible en todas las publicaciones dentro de la plataforma, incluyendo textos, imágenes, videos y documentos compartidos.

## Propósito
El propósito de este requerimiento es aumentar la interacción y el compromiso de los usuarios con el contenido compartido en la plataforma. Al permitir que los usuarios expresen su aprobación o interés en las publicaciones, se fomenta una mayor participación y se proporciona retroalimentación positiva a los creadores de contenido.

## Criterios de Aceptación
Interfaz de Usuario:
Debe haber un botón de “me gusta” claramente visible en cada publicación.
El botón debe cambiar de estado (por ejemplo, color o icono) cuando un usuario haga clic en él para indicar que ha dado “me gusta”.

Funcionalidad:
Los usuarios deben poder dar “me gusta” a cualquier publicación.
Los usuarios deben poder retirar su “me gusta” haciendo clic nuevamente en el botón.
El número total de “me gusta” debe actualizarse en tiempo real y mostrarse junto al botón.

Notificaciones:
Los creadores de contenido deben recibir una notificación cuando alguien le da “me gusta” a su publicación.
Las notificaciones deben incluir el nombre del usuario que dio “me gusta” y un enlace a la publicación.

Seguridad y Permisos:
Solo los usuarios autenticados deben poder dar “me gusta” a las publicaciones.
Los usuarios no deben poder dar “me gusta” más de una vez a la misma publicación.

Almacenamiento y Rendimiento:
Los “me gusta” deben almacenarse de manera eficiente en la base de datos para minimizar el impacto en el rendimiento.
El sistema debe ser capaz de manejar un gran volumen de “me gusta” sin degradar el rendimiento.

# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

# IDENTIFICADOR HU023
Nombre Implementar una funcionalidad de “comentarios” en publicaciones

## Descripción
El sistema permitirá a los usuarios agregar comentarios a las publicaciones dentro de la plataforma. Esta funcionalidad estará disponible para todas las publicaciones, incluyendo textos, imágenes, videos y documentos compartidos.

## Propósito
El propósito de este requerimiento es fomentar la interacción y el diálogo entre los usuarios, permitiéndoles compartir opiniones, hacer preguntas y proporcionar retroalimentación sobre las publicaciones. Esto enriquecerá la experiencia del usuario y promoverá una comunidad más activa y comprometida.

## Criterios de Aceptación

Interfaz de Usuario:
Debe haber un campo de texto claramente visible para que los usuarios puedan escribir sus comentarios.
Los comentarios deben mostrarse en un formato de lista debajo de la publicación correspondiente.
Cada comentario debe mostrar el nombre del usuario que lo hizo y la fecha/hora en que fue publicado.

Funcionalidad:
Los usuarios deben poder agregar, editar y eliminar sus propios comentarios.
os comentarios deben actualizarse en tiempo real sin necesidad de recargar la página.
Debe haber un límite de caracteres para cada comentario (por ejemplo, 500 caracteres).

Notificaciones:
Los creadores de contenido deben recibir una notificación cuando alguien comente en su publicación.
Los usuarios deben recibir notificaciones si alguien responde a sus comentarios.

Seguridad y Permisos:
Solo los usuarios autenticados deben poder agregar comentarios.
Debe haber un sistema de moderación para reportar y gestionar comentarios inapropiados.
Los permisos de edición y eliminación deben estar restringidos al autor del comentario y a los administradores.

Almacenamiento y Rendimiento:
Los comentarios deben almacenarse de manera eficiente en la base de datos para minimizar el impacto en el rendimiento.
El sistema debe ser capaz de manejar un gran volumen de comentarios sin degradar el rendimiento.

# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

# IDENTIFICADOR HU024
Nombre Búsqueda de Perfiles.

## Descripción
El sistema permitirá a los usuarios buscar perfiles de otros usuarios dentro de la plataforma. Esta funcionalidad incluirá la capacidad de buscar por nombre, ubicación, intereses y otros atributos relevantes del perfil.

## Propósito
El propósito de este requerimiento es facilitar la conexión y la interacción entre los usuarios al permitirles encontrar y descubrir perfiles de interés. Esto mejorará la experiencia del usuario al hacer la plataforma más navegable y socialmente interactiva.

## Criterios de Aceptación
Interfaz de Usuario:
Debe haber una barra de búsqueda claramente visible en la página de perfiles.
Los resultados de búsqueda deben mostrarse de manera clara y ordenada, con información básica del perfil (nombre, foto, ubicación).

Funcionalidad de Búsqueda:
Los usuarios deben poder buscar perfiles utilizando diferentes filtros como nombre, ubicación, intereses, etc.
Los resultados de búsqueda deben actualizarse en tiempo real a medida que el usuario escribe en la barra de búsqueda.
Debe haber una opción para ver el perfil completo de los resultados de búsqueda.

Exactitud y Relevancia:
Los resultados de búsqueda deben ser precisos y relevantes según los términos de búsqueda ingresados.
El sistema debe manejar errores tipográficos comunes y sugerir correcciones.

Seguridad y Privacidad:
Solo los usuarios autenticados deben poder realizar búsquedas de perfiles.
Los usuarios deben tener la opción de configurar la visibilidad de su perfil en las búsquedas (público, solo amigos, privado).

Rendimiento:
La funcionalidad de búsqueda debe ser rápida y eficiente, proporcionando resultados en un tiempo razonable.
El sistema debe ser capaz de manejar un gran volumen de búsquedas sin degradar el rendimiento.

# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

# IDENTIFICADOR HU028
Nombre Implementar un motor de búsqueda para que los usuarios puedan buscar ofertas de empleo.

## Descripción
El sistema permitirá a los usuarios buscar ofertas de empleo dentro de la plataforma. Esta funcionalidad incluirá la capacidad de buscar por diferentes criterios como título del trabajo, ubicación, tipo de empleo, y otros filtros relevantes.

## Propósito
El propósito de este requerimiento es facilitar la búsqueda de oportunidades laborales para los usuarios, permitiéndoles encontrar empleos que se ajusten a sus habilidades, intereses y ubicación. Esto mejorará la experiencia del usuario al hacer la plataforma más útil y atractiva para quienes buscan empleo.

## Criterios de Aceptación

Interfaz de Usuario:
Debe haber una barra de búsqueda claramente visible en la página de ofertas de empleo.
Los resultados de búsqueda deben mostrarse de manera clara y ordenada, con información básica del empleo (título, empresa, ubicación, tipo de empleo).

Funcionalidad de Búsqueda:
Los usuarios deben poder buscar empleos utilizando diferentes filtros como título del trabajo, ubicación, tipo de empleo (tiempo completo, medio tiempo, remoto), y fecha de publicación.
Los resultados de búsqueda deben actualizarse en tiempo real a medida que el usuario escribe en la barra de búsqueda.
Debe haber una opción para ver la descripción completa del empleo y aplicar directamente desde la plataforma.

Exactitud y Relevancia:
Los resultados de búsqueda deben ser precisos y relevantes según los términos de búsqueda ingresados.
El sistema debe manejar errores tipográficos comunes y sugerir correcciones.

Seguridad y Privacidad:
Solo los usuarios autenticados deben poder realizar búsquedas de ofertas de empleo.
Los datos personales de los usuarios deben estar protegidos y no compartidos sin su consentimiento.

Rendimiento:
La funcionalidad de búsqueda debe ser rápida y eficiente, proporcionando resultados en un tiempo razonable.
El sistema debe ser capaz de manejar un gran volumen de búsquedas sin degradar el rendimiento.


# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

# IDENTIFICADOR HU030
Nombre Permitir a las empresas publicar ofertas de empleo.

## Descripción
El sistema permitirá a las empresas crear y publicar ofertas de empleo en la plataforma. Las empresas podrán ingresar detalles sobre las vacantes, incluyendo título del puesto, descripción, requisitos, ubicación y tipo de empleo.

## Propósito
El propósito de este requerimiento es proporcionar a las empresas una herramienta eficaz para atraer y reclutar talento. Al permitir que las empresas publiquen sus ofertas de empleo directamente en la plataforma, se facilita el proceso de contratación y se incrementa la visibilidad de las oportunidades laborales para los usuarios.

## Criterios de Aceptación

Interfaz de Usuario:
Debe haber un formulario claramente visible y fácil de usar para que las empresas ingresen los detalles de las ofertas de empleo.
El formulario debe incluir campos para título del puesto, descripción, requisitos, ubicación, tipo de empleo (tiempo completo, medio tiempo, remoto), y 
fecha de publicación.

Funcionalidad de Publicación:
Las empresas deben poder guardar borradores de sus ofertas de empleo antes de publicarlas.
Las ofertas de empleo deben ser publicadas inmediatamente después de ser enviadas y aprobadas.
Las empresas deben poder editar y eliminar sus ofertas de empleo en cualquier momento.

Notificaciones:
Los usuarios deben recibir notificaciones sobre nuevas ofertas de empleo que coincidan con sus intereses y perfiles.
Las empresas deben recibir confirmaciones de publicación y notificaciones sobre el estado de sus ofertas (por ejemplo, si han sido aprobadas o rechazadas).

Seguridad y Permisos:
Solo las cuentas de empresa verificadas deben poder publicar ofertas de empleo.
Debe haber un sistema de moderación para revisar y aprobar las ofertas de empleo antes de que sean visibles para los usuarios.

Rendimiento:
La funcionalidad de publicación debe ser rápida y eficiente, permitiendo a las empresas publicar ofertas sin demoras significativas.
El sistema debe ser capaz de manejar un gran volumen de ofertas de empleo sin degradar el rendimiento.


# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

# DENTIFICADOR HU031
Nombre Permitir a los usuarios postularse a las ofertas de empleo.

## Descripción
El sistema permitirá a los usuarios postularse a las ofertas de empleo publicadas en la plataforma. Los usuarios podrán enviar sus solicitudes directamente a través de la plataforma, adjuntando su currículum y otros documentos relevantes.

## Propósito
El propósito de este requerimiento es facilitar el proceso de solicitud de empleo para los usuarios, permitiéndoles postularse de manera rápida y eficiente a las ofertas de trabajo que les interesen. Esto mejorará la experiencia del usuario y aumentará las oportunidades de empleo al simplificar el proceso de postulación.

## Criterios de Aceptación
Interfaz de Usuario:
Debe haber un botón claramente visible en cada oferta de empleo que permita a los usuarios iniciar el proceso de postulación.
El formulario de postulación debe ser intuitivo y fácil de usar, permitiendo a los usuarios adjuntar su currículum y otros documentos relevantes.

Funcionalidad de Postulación:
Los usuarios deben poder completar y enviar su solicitud directamente desde la plataforma.
Los usuarios deben recibir una confirmación de que su solicitud ha sido enviada exitosamente.
Las empresas deben recibir notificaciones cuando un usuario se postule a una de sus ofertas de empleo.

Gestión de Documentos:
Los usuarios deben poder adjuntar múltiples documentos (por ejemplo, currículum, carta de presentación, certificados) a su solicitud.
Los documentos adjuntos deben ser almacenados de manera segura y accesible solo para la empresa que publicó la oferta de empleo.

Seguridad y Privacidad:
Solo los usuarios autenticados deben poder postularse a las ofertas de empleo.
Los datos personales y documentos de los usuarios deben estar protegidos y solo ser accesibles para las empresas correspondientes.

Rendimiento:
La funcionalidad de postulación debe ser rápida y eficiente, permitiendo a los usuarios enviar sus solicitudes sin demoras significativas.
El sistema debe ser capaz de manejar un gran volumen de postulaciones sin degradar el rendimiento.

# IDENTIFICADOR HU032
Nombre Implementar una sección para que los usuarios puedan ver y gestionar sus postulaciones.

## Descripción
El sistema permitirá a los usuarios ver y gestionar sus postulaciones a ofertas de empleo directamente desde su perfil. Esta sección incluirá una lista de todas las postulaciones realizadas, con detalles sobre el estado de cada una (por ejemplo, en revisión, aceptada, rechazada).

## Propósito
El propósito de este requerimiento es proporcionar a los usuarios una herramienta centralizada para monitorear y gestionar sus solicitudes de empleo. Esto mejorará la experiencia del usuario al ofrecer una visión clara y organizada de sus postulaciones, facilitando el seguimiento y la gestión de sus oportunidades laborales.

## Criterios de Aceptación
Interfaz de Usuario:
Debe haber una sección claramente visible en el perfil del usuario dedicada a las postulaciones.
Cada postulación debe mostrar información relevante como el título del empleo, la empresa, la fecha de postulación y el estado actual.

Funcionalidad de Gestión:
Los usuarios deben poder ver una lista de todas sus postulaciones.
Los usuarios deben poder filtrar y ordenar las postulaciones por diferentes criterios (por ejemplo, fecha, estado).
Los usuarios deben poder retirar su postulación si así lo desean.

Actualización de Estado:
El estado de cada postulación debe actualizarse en tiempo real según las acciones de la empresa (por ejemplo, en revisión, aceptada, rechazada).
Los usuarios deben recibir notificaciones cuando el estado de una postulación cambie.

Seguridad y Privacidad:
Solo los usuarios autenticados deben poder acceder y gestionar sus postulaciones.
La información de las postulaciones debe estar protegida y solo ser accesible para el usuario y la empresa correspondiente.

Rendimiento:
La sección de gestión de postulaciones debe ser rápida y eficiente, permitiendo a los usuarios ver y actualizar sus postulaciones sin demoras significativas.
El sistema debe ser capaz de manejar un gran volumen de postulaciones sin degradar el rendimiento.


# Revision 


| Criterios de aceptación | Comentario | Realizado Por |
|-------------------------|------------|---------------|
| Completo                | x          | Yeraldin      |
| Consistente             | x          | Diery         |
| Negociable              | ok         | Yeraldin      |
| Valiosa                 | x          | Diery         |
| Estimable               | x          | Yeraldin      |
| Pequeña                 | ok         | Diery         |
| Comprobable             | x          | Yeraldin      |

# IDENTIFICADOR HU034
Nombre Implementar un sistema donde las empresas puedan comunicarse con sus candidatos o posibles empleados en tiempo real. 

## Descripción
El sistema permitirá a las empresas comunicarse en tiempo real con sus candidatos o posibles empleados a través de la plataforma. Esta funcionalidad incluirá chat en vivo, videollamadas y mensajes instantáneos, facilitando una comunicación directa y eficiente durante el proceso de selección.

## Propósito
El propósito de este requerimiento es mejorar la eficiencia y la calidad del proceso de selección de personal, permitiendo una comunicación más rápida y efectiva entre las empresas y los candidatos. Esto ayudará a reducir los tiempos de respuesta, mejorar la experiencia del candidato y aumentar las tasas de contratación.

## Criterios de Aceptación
Interfaz de Usuario:
Debe haber una interfaz de chat claramente visible y accesible tanto para las empresas como para los candidatos.
La interfaz debe soportar chat en vivo, videollamadas y mensajes instantáneos.
Las conversaciones deben estar organizadas y ser fáciles de seguir, con opciones para buscar y filtrar mensajes.

Funcionalidad de Comunicación:
Las empresas deben poder iniciar conversaciones con los candidatos en tiempo real.
Los candidatos deben recibir notificaciones instantáneas cuando una empresa les envíe un mensaje.
Debe haber opciones para programar y realizar videollamadas directamente desde la plataforma.

Seguridad y Privacidad:
Solo los usuarios autenticados deben poder acceder a la funcionalidad de comunicación.
Las conversaciones deben estar encriptadas para garantizar la privacidad y seguridad de la información compartida.
Los usuarios deben poder bloquear o reportar comunicaciones inapropiadas.

Historial y Almacenamiento:
El sistema debe almacenar el historial de conversaciones para referencia futura.
Los usuarios deben poder acceder y revisar sus conversaciones pasadas en cualquier momento.
Debe haber opciones para archivar o eliminar conversaciones antiguas.

Rendimiento:
La funcionalidad de comunicación debe ser rápida y eficiente, permitiendo interacciones en tiempo real sin demoras significativas.
El sistema debe ser capaz de manejar un gran volumen de comunicaciones simultáneas sin degradar el rendimiento.


# Mapa de historia de Usuario 

## link mapa de historias de usuario

https://lucid.app/lucidchart/3f522088-8d79-40e3-9c6d-c4227fcd5b59/edit?viewport_loc=-650%2C-1675%2C27750%2C12375%2CuKIi6zSvZGrz&invitationId=inv_80773ff5-fffc-4146-b35b-989a43e8f392

![mapa de historia de usuario](https://github.com/user-attachments/assets/232b59b6-9f76-412c-a1f4-217158393561)







