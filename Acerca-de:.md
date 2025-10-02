El Sistema de Administración de Citas es una aplicación en Java 11 que permite gestionar un consultorio clínico mediante un menú en consola.
El sistema ofrece:

Control de acceso con administradores (usuario/contraseña).

Alta de doctores (ID, nombre, especialidad).

Alta de pacientes (ID, nombre).

Creación y gestión de citas (fecha, hora, motivo, doctor, paciente).

Persistencia en archivos CSV dentro de la carpeta db/ (no se suben a Git).

Portabilidad total: se compila como FAT JAR con Maven (plugin Shade).