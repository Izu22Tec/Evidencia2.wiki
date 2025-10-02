1. Instalación

Instalar Java 11 JDK (Adoptium Temurin recomendado).

Instalar Apache Maven 3.8+ (descargar aquí).

Clonar este repositorio:

git clone https://github.com/TU_USUARIO/consultorio-citas.git
cd consultorio-citas

2. Ejecución local (desde IntelliJ o terminal)
mvn compile
mvn exec:java -Dexec.mainClass="com.consultorio.Main"

Usuario inicial:

Usuario: admin

Contraseña: admin123

3. Empaquetado FAT JAR
mvn clean package -DskipTests
java -jar target/consultorio-citas-1.0.0.jar

La carpeta db/ se genera automáticamente con los CSV (admins.csv, doctores.csv, etc.).

Los archivos CSV están ignorados en Git para no subir datos sensibles.

4. Estructura de ramas y tagging

master → versión estable.

develop → rama de integración.

feature/* → ramas por funcionalidad.

Flujo típico:

git checkout -b feature/crear_cita
# ... commits ...
git checkout develop
git merge --no-ff feature/crear_cita
git push

git checkout master
git merge --no-ff develop
git tag v1.0
git push
git push --tags