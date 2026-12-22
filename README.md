 Plataforma de Tutorías Académicas Universitarias

Sistema web diseñado para organizar, programar y dar seguimiento a las tutorías académicas dentro de una universidad, conectando a estudiantes, tutores y coordinadores académicos en un entorno centralizado y trazable.

Objetivo del proyecto
Facilitar la coordinación de tutorías académicas mediante una plataforma web que permita a los tutores publicar sus horarios disponibles, a los estudiantes buscar y reservar sesiones sin cruces de horario, y al coordinador académico supervisar la demanda y el cumplimiento de asistencia por asignatura.

Problema que resuelve
Cuando la gestión de tutorías depende de mensajes informales o acuerdos verbales, los estudiantes desconocen qué tutores tienen disponibilidad real, los horarios se solapan u olvidan y las inasistencias dejan espacios desaprovechados. Este sistema centraliza el proceso, automatiza las confirmaciones y aplica reglas claras de asistencia.

 Funcionalidades principales
 Gestión de usuarios y control de acceso por rol: Registro, inicio de sesión y vistas diferenciadas para Estudiante, Tutor y Coordinador académico (RNF-03).
 Gestión de disponibilidad del tutor: Publicación y actualización de bloques horarios disponibles por asignatura (HU-02).
 Búsqueda y reserva de tutorías: Consulta de tutores por asignatura/motivo y reserva con validación de disponibilidad para evitar horarios duplicados (RF-01, RF-02).
 Confirmaciones, calendario y recordatorios: Notificación automática al reservar o cancelar y registro en el calendario de las partes (RF-03, RF-04).
 Control de inasistencias y reportes: Registro de ausencias, bloqueo preventivo según política institucional y reportes por asignatura para coordinación (RF-05).

Arquitectura del sistema: Frontend y Backend
El sistema adopta una arquitectura cliente-servidor organizada por capas, separando la presentación de la lógica de negocio y la persistencia de datos:

Frontend (Interfaz web): Aplicación web con la que interactúan el estudiante, el tutor y el coordinador académico. Presenta los formularios de acceso, los filtros de búsqueda de tutores, el calendario de disponibilidad, la gestión de reservas/cancelaciones y los paneles de seguimiento según el rol.
  
Backend (API y lógica de negocio): Recibe las solicitudes del cliente, valida la identidad y los permisos por rol, ejecuta las reglas del dominio (evitar reservas simultáneas en el mismo horario, liberar cupos al cancelar y aplicar bloqueos por inasistencias) y gestiona la persistencia en la base de datos relacional, además de conectarse mediante adaptadores con servicios externos de correo y calendario.
  
Comunicación: Ambos componentes se comunican mediante peticiones HTTPS a una API REST intercambiando datos en formato JSON. Esta separación permite actualizar la interfaz de usuario sin alterar las reglas de negocio del servidor.

 Herramientas utilizadas
Metodología: Marco de trabajo ágil Scrum (Sprints, Product Backlog, historias de usuario y priorización).
Modelado UML y Arquitectura: Visual Paradigm Online (diagramas de casos de uso, clases, secuencia, actividades y arquitectura de alto nivel).
Gestión y Control de Versiones: Git, GitHub, GitHub Issues y GitHub Projects.
Stack tecnológico proyectado: HTML, CSS y JavaScript (Frontend); Node.js y Express (Backend API REST); Base de datos relacional (SQL).

 Estructura del repositorio
docs: Documentación técnica del proyecto (especificación de requisitos, modelos UML, arquitectura inicial y gestión del avance).
frontend: Estructura base de la interfaz web por roles.
backend: Estructura base de servicios, rutas de API y reglas de negocio.
database: Esquema relacional de entidades del sistema.

Estado actual del proyecto
Versión actual: v0.1.0 (Cierre técnico documental y estructura base).
Completado: Definición de requisitos (RF y RNF), historias de usuario con criterios de aceptación, modelado UML completo, diseño arquitectónico cliente-servidor por capas, planificación en GitHub Projects y estructura inicial del repositorio.
- En revisión / progreso: Prototipo de acceso por rol (Issue 3), flujo de búsqueda (Issue 4) y reserva con control de horarios simultáneos (Issue 5).
- Próximo paso técnico: Implementar el módulo de disponibilidad horaria del tutor (Issue 6) como base para habilitar las reservas activas.
