## Evidencias y Capturas de Pantalla

A continuación se muestran las capturas de ejecución que validan el despliegue de OpenLDAP, la estructura del directorio y la autenticación web en Apache:

### 1. Verificación del árbol base del directorio (`ldapsearch`)
Consulta ejecutada tras la instalación y reconfiguración de `slapd`:
![Verificación del árbol base LDAP](capturas/Captura%20de%20pantalla%202026-12-12%20225331.png)

### 2. Creación de Unidades Organizativas y Grupo `webusers`
Importación de los archivos `unidades_organizativas.ldif` y `grupos.ldif`:
![Importación de OUs y grupo webusers](capturas/Captura%20de%20pantalla%202026-12-12%20230501.png)

### 3. Generación de contraseña cifrada (`slappasswd`) y alta del usuario `jdoe`
Generación del hash `{SSHA}` para la contraseña del usuario de prueba:
![Generación de hash con slappasswd](capturas/Captura%20de%20pantalla%202026-12-12%20230957.png)

Carga del usuario `jdoe` en el directorio y comprobación de autenticación mediante `ldapwhoami`:
![Alta de jdoe y prueba ldapwhoami](capturas/Captura%20de%20pantalla%202026-12-12%20231810.png)

### 4. Creación y verificación de la cuenta de consulta (`ldap-reader`)
Alta de `cn=ldap-reader` y comprobación de lectura de usuarios mediante `ldapsearch`:
![Alta de ldap-reader y búsqueda de usuario](capturas/Captura%20de%20pantalla%202026-12-12%20232453.png)

Comprobación de lectura del grupo `webusers` mediante `ldapsearch`:
![Búsqueda de grupo webusers con ldap-reader](capturas/Captura%20de%20pantalla%202026-12-12%20232606.png)

### 5. Configuración y activación de autenticación LDAP en Apache
Definición de la directiva `<Location "/privado">` en `/etc/apache2/conf-available/ldap-auth.conf`:
![Archivo de configuración ldap-auth.conf](capturas/Captura%20de%20pantalla%202026-12-12%20233331.png)

Activación de los módulos `ldap` y `authnz_ldap`, validación de sintaxis (`configtest`) y recarga del servicio:
![Activación de módulos y recarga de Apache](capturas/Captura%20de%20pantalla%202026-12-12%20233505.png)

### 6. Pruebas de acceso HTTP desde `curl`
Acceso autorizado (`HTTP/1.1 200 OK`) con el usuario `jdoe` y su contraseña válida:
![Acceso autorizado 200 OK](capturas/Captura%20de%20pantalla%202026-12-12%20233631.png)

Acceso denegado (`HTTP/1.1 401 Unauthorized`) al introducir credenciales incorrectas:
![Acceso denegado 401 Unauthorized](capturas/Captura%20de%20pantalla%202026-12-12%20233753.png)
