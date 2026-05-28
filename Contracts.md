Restricciones tecnológicas:



* lenguaje de programación PHP
* Framework Laravel
* Sistema de gestión de bases de datos PostgreSQL
* Contenerizacion con Docker







Restricciones funcionales:



* Las cuentas deben contar con un identificador (sea nombre de usuario o id) único y una contraseña con requerimientos de seguridad mínimos (mínimo de 7 caracteres, mayúsculas y minúsculas, inclusión de uno o mas símbolos) y opcionalmente la inclusión de controles de seguridad adicionales (Factor de verificación en dos pasos)
* Las cuentas de rol participante solo tienen permisos para inscribirse y dar de baja su inscripción a los eventos, además de visualizar los eventos pasados y futuros a realizar
* Las cuentas de rol Organizador pueden crear, modificar y eliminar eventos, asignarles un cupo mínimo y máximo, un rango de fechas para inscripción, una fecha propia de realización del evento, y la asignación de uno o varios certificados según condiciones de participación especificas (asistencia, aprobación, participación en calidad de autor / expositor), además de modificar la visualización de eventos de la lista publica, inscribir a otras cuentas de participantes al evento, generar comentarios y encuestas de satisfacción, informes
* Las cuentas de rol Disertante pueden ser asignadas a uno o varios eventos con la calidad de autor / expositor



