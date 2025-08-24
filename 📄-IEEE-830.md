# 📄 Documento IEEE 830 - MiCoachFit

Para visualizar el documento visita [aquí](https://docs.google.com/document/d/19a12pkY7JVMvKMxUbwWaVdL0T6LTZSXbjDqcyQK_oWA/edit?usp=sharing)

| Fecha | Revisión | Autor           | Verificado dep. Calidad.  |
|-------|----------|-----------------|--------------------------|
| 2025  | 1.0.0    | 1A Developres   | Eric Heredia             |


## 1. Introducción

Este documento es una Especificación de Requisitos Software (ERS) para el Sistema de información para la gestión de la App Web MiCoachFit. Esta especificación se ha estructurado basándose en las directrices dadas por el estándar IEEE Práctica Recomendada para Especificaciones de Requisitos Software ANSI/IEEE 830, 1998, en combinación con las prácticas propias de las metodologías ágiles para garantizar que los requisitos y la evolución del proyecto.


## 1.1 Propósito

El presente documento tiene como propósito definir las especificaciones funcionales, para el desarrollo de una aplicación web que permitirá simplificar la gestión de clases grupales coordinadas por entrenadores personales. La app web busca brindar a los coaches una herramienta intuitiva que les permita organizar sus horarios, controlar la capacidad de sus clases y ofrecer a sus clientes una experiencia de reserva de turnos fluida y sencilla.

## 1.2 Alcance

Esta especificación de requisitos está dirigida al usuario del sistema, principalmente entrenadores personales que gestionan clases grupales, y tiene como propósito definir las funcionalidades esenciales de la aplicación web MiCoachFit. El sistema permitirá a los coaches organizar sus horarios, establecer la capacidad máxima de cada clase y facilitar a sus clientes la reserva de turnos de manera autónoma y sencilla.
El alcance de esta aplicación incluye:
*  La creación y gestión de clases grupales por parte del entrenador.
*  La configuración de cupos máximos por clase.
*  Un sistema de reservas accesible para los alumnos.
*  La visualización de horarios disponibles.
*  La notificación de confirmaciones o cancelaciones de turnos.

Quedan fuera del alcance en esta etapa funcionalidades como pagos en línea, seguimiento de rendimiento físico o integración con dispositivos externos. Estas podrían considerarse en futuras versiones.


## 1.3 Alcance

Este documento describe el desarrollo de una aplicación web orientada al seguimiento de hábitos saludables. El alcance del proyecto Bienestar Plus contempla el desarrollo de una aplicación web dinámica full-stack orientada al seguimiento de hábitos saludables en jóvenes y adultos. El sistema estará compuesto por un frontend desarrollado en Angular (TypeScript) y un backend construido con Django (Python), garantizando una arquitectura robusta, escalable y segura.


## 1.4 Personal Involucrado

| Nombre                       | Rol              | Categoría Profesional  | Responsabilidad          | Información de Contacto                   |
|------------------------------|----------------- |------------------------|--------------------------|-------------------------------------------|
| Carlos Balbastro             | Scrum Master     | Estudiante             | Desarrollo               | caebalbastro@gmail.com                    |
| Dario Bosque                 | Developer        | Estudiante             | Desarrollo               | dariobosque@gmail.com                   |
| Eric Heredia                 | Developer        | Estudiante             | Desarrollo               | ericvheredia@gmail.com              |
| Maximino Moyano              | Developer        | Estudiante             | Desarrollo               | maxgelmax21@gmail.com                      |
| Kiara Fernandez              | Developer        | Estudiante             | Desarrollo               | kiarifer2005@gmail.com              |
| Tiago Nievas                 | Developer        | Estudiante             | Desarrollo               | tiagonievas30@gmail.com                  |

## 1.7 Definiciones, Acrónimos y Abreviaturas

| Nombre        | Descripción                                                                          |
|---------------|--------------------------------------------------------------------------------------|
| Usuario       | Persona que usará el sistema para gestionar procesos.                                |
| SIS-I         | Sistema de Información Web para la Gestión de Procesos Administrativos y Académicos. |
| ERS           | Especificación de Requisitos de Software.                                             |
| RF            | Requerimiento Funcional.                                                             |
| RNF           | Requerimiento No Funcional.                                                          |
| Moodle        | Aula Virtual.                                                                        |
| MCF           | App Web MiCoachFit.                                                                  |
| DER           | Diagrama de Entidad Relación.                                                        |
| ARIA          | Accessible Rich Internet Applications.                                               |
| NVDA          | NonVisual Desktop Access.                                                            |
| JAWS          | Job Access With Speech.                                                              |


## 1.8 Referencias

- IEEE Computer Society. *IEEE Recommended Practice for Software Requirements Specifications*. IEEE Std 830-1998.

## 1.9 Resumen del Documento

Este documento orientado con el estándar IEEE 830 busca detallar las funciones de la app MiCoachFit (MCF) que permite a personal trainers gestionar de mejor manera clases grupales brindándoles herramientas para visualizar horarios disponibles, número de participantes y gestión de turnos usuarios.

# 2. Descripción General

## 2.1 Perspectiva del Producto

**BienestarPlus** será una aplicación web autónoma accesible desde navegadores modernos, diseñada para el registro y seguimiento de hábitos diarios de salud. No requerirá instalaciones locales ni dependerá de integraciones externas. Su diseño será responsivo para adaptarse tanto a computadoras como a dispositivos móviles.

## 2.2 Características de los Usuarios

### Usuario Primario

- **Formación:** Entrenadores Personales.
- **Actividades Principales:** Ofrecen clases grupales y buscan limitar los participantes para mejor seguimiento..

### Usuario Secundario

- **Formación:** Personas/Alumnos.
- **Actividades Principales:** Asistencia a las clases y reservan sus turnos a través de la plataforma/app..

## 2.3 Restricciones

- La aplicación será exclusivamente web y requerirá conexión a Internet.
- Compatible con navegadores modernos (Chrome, Firefox, Edge).
- Se utilizarán tecnologías como HTML, CSS, JavaScript, y posiblemente Angular.
- No se incluirán bases de datos, autenticación segura ni cálculos en tiempo real en esta versión inicial.

# 3. Requisitos Específicos

## 3.1 Requerimientos Funcionales

### Gestión de Horarios de Clases

- **RF-01:** Creación de clases grupales con detalles como tipo de entrenamiento, duración, lugar y capacidad máxima de los alumnos.
- **RF-02:** Definición de días y horarios de las clases. 
- **RF-03:** Posibilidad de editar o cancelar clases.

### Gestión de Reservas

- **RF-04:** Permitir el registro de nuevos usuarios mediante formulario.
- **RF-05:** Permitir inicio de sesión de usuarios registrados.
- **RF-06:** Validar credenciales e informar errores de inicio de sesión.

### Gestión de Personas/Alumnos

- **RF-07:** Registro de alumnos con información básica (nombre y apellido, correo, teléfono).
- **RF-08:** Historial de reservas por alumno.
- **RF-09:** Posibilidad de comunicarse con alumnos (mensajes integrando con otros medios como whatsapp).
- **RF-10:** Mensajes de notificación o alerta para dar aviso de eventualidades (clases suspendidas, promociones, otros).

### Módulo de Notificaciones

- **RF-11:** Enviar recordatorios diarios para completar registros.
- **RF-12:** Permitir al usuario activar o desactivar notificaciones.

## 3.2 Requerimientos No Funcionales

### Diseño Responsivo

- **RNF-01:** La aplicación debe adaptarse automáticamente a distintos tamaños de pantalla (PC, tablet, smartphone).
- **RNF-02:** Se utilizarán tecnologías como CSS  y frameworks como Bootstrap para garantizar una experiencia fluida en cualquier dispositivo. 

### Rendimiento

- **RNF-03:** El sistema debe cargar las páginas en menos de 3 segundos bajo condiciones normales de red.
- **RNF-04:** Las operaciones de reserva, edición de clases y autenticación deben ejecutarse en tiempo real sin demoras perceptibles. 

### Seguridad

- **RNF-05:** Toda la comunicación entre cliente y servidor debe estar cifrada mediante HTTPS.
- **RNF-06:** Los datos personales y credenciales de los usuarios serán almacenados de forma segura utilizando algoritmos de hash y encriptación.
- **RNF-07:** Se aplicarán políticas de control de acceso para evitar que usuarios no autorizados accedan a funciones restringidas.

### Accesibilidad para personas con discapacidad visual

- **RNF-08:** La interfaz será compatible con lectores de pantalla como NVDA y JAWS.
- **RNF-09:** Se utilizarán etiquetas ARIA y estructuras semánticas para facilitar la navegación.
- **RNF-10:** Se garantizará un contraste adecuado entre texto y fondo, y se ofrecerá la posibilidad de aumentar el tamaño de fuente.

### Diseño Modular

- **RNF-11:** La aplicación debe estar diseñada de forma modular, permitiendo que sus componentes (gestión de clases, reservas, autenticación, etc.) estén desacoplados y sean independientes.
- **RNF-12:** Esto facilitará el mantenimiento, la escalabilidad y la incorporación de nuevas funcionalidades sin afectar al sistema completo.
- **RNF-13:** Cada módulo debe tener una responsabilidad clara y comunicarse con otros mediante interfaces bien definidas.


## 3.1.1 Product Backlog

| ID            | Descripción                                                                          |
|---------------|--------------------------------------------------------------------------------------|
| US01          | Como entrenador personal, quiero tener un calendario digital donde pueda ver todas mis clases grupales programadas, para poder organizar mi semana de forma eficiente y no tener conflictos de horario y sobrepoblación.                                |
| US01          | Como cliente de un entrenador personal, quiero poder ver horarios de clases disponibles y reservar mi lugar en una clase específica según mi preferencia.                                |