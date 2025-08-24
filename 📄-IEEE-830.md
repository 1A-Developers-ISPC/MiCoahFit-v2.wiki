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

- **RF-06:** Permitir el registro de nuevos usuarios mediante formulario.
- **RF-07:** Permitir inicio de sesión de usuarios registrados.
- **RF-08:** Validar credenciales e informar errores de inicio de sesión.

### Módulo de Registro de Hábitos

- **RF-09:** Permitir el registro diario de alimentación, sueño, ejercicio e hidratación.
- **RF-10:** Almacenar cada registro con fecha y hora.

### Módulo de Notificaciones

- **RF-11:** Enviar recordatorios diarios para completar registros.
- **RF-12:** Permitir al usuario activar o desactivar notificaciones.

## 3.1.1 Product Backlog

| ID   | Historia de Usuario                                                                                                             | Prioridad | Estado    |
|------|----------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|
| US01 | Como usuario, quiero poder ver al llegar al ingresar al sitio una landing page a la que volver como HOME del sitio.                             | ALTA      | Completada |
| US02 | Como usuario, quiero poder ver una página informativa con la descripción del proyecto y el equipo de trabajo.                                                        | ALTA      | Completada |
| US03 | Como usuario, quiero registrarme con mi correo electrónico y contraseña para poder crear una cuenta.      | ALTA      | Completada |
| US04 | Como usuario, quiero ver una navbar que me permita navegar por las diferentes secciones del sitio de manera cómoda.                                         | ALTA     | Completada |
| US05 | Como usuario, quiero ver un footer que contenga la información pertinente de la organización, como logo, ubicación, contacto, redes sociales.                                        | ALTA     | Completada |
| US06 | Como usuario, quiero iniciar sesión para acceder a mis datos registrados.                             | BAJA     | Completada |
| US07 | Como usuario, al iniciar sesión quiero poder ver la página de mi perfil, que muestre mis datos y la sección mis hábitos, con acceso a la sección de mi Tablero.                                                   | ALTA      | Completada |
| US08 | Como usuario, quiero cargar, ver, editar, borrar, mis hábitos diarios de alimentación, sueño, ejercicio e hidratación para llevar un seguimiento en mi perfil.                                                 | ALTA      | Completada |
 | US09 | Como usuario, quiero ver barras de progreso semanales/mensuales para motivarme a mejorar en mi Tablero.                                                 | BAJA      | Completada |
| US10 | Como usuario, quiero recibir recordatorios diarios para no olvidar completar mis hábitos.                                                 | BAJA      | Pendiente |
| US11 | Como usuario, quiero ver una checklist diaria del progreso de mis objetivos de bienestar completados.                                                 | BAJA      | Pendiente |
| US12 | Como usuario, quiero ver un resumen general de mi rendimiento en el dashboard.                                                 | BAJA      | Completada |
| US13 | Como administrador, quiero visualizar estadísticas generales de uso del sistema                                                 | BAJA | Pendiente |