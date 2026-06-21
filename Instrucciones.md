# Documentación de Infraestructura y Servicios: Proyecto de Arquitectura de Nube
### Integrantes
*Aranda Cázares Daniel Alejandro*
*Huerta Saavedra Evelyn Itzel*
*Tejeda Zúñiga Andrés Antoine*

## 1. Implementación de Sistema de Archivos en Red (NFS) con Autenticación Segura
Como parte de la infraestructura de almacenamiento distribuido, se implementó un servidor NFS (Network File System) sobre AlmaLinux. Esto permite que múltiples clientes dentro de la red compartan y accedan a directorios centralizados, facilitando la persistencia de datos en el entorno de nube.

### 1.1. Configuración de Exportaciones (`/etc/exports`)
Las políticas de acceso y compartición de directorios se definen en el archivo `/etc/exports`. La configuración actual expone dos volúmenes principales con diferentes niveles de seguridad y sincronización:

```
/scratch *(rw,async,no_subtree_check,no_root_squash,sec=krb5p)
/home    *(rw,sync,no_subtree_check)
```

**Análisis de los parámetros configurados:**
- **`/scratch`**: Este directorio está configurado para un acceso más flexible, pero con una capa de seguridad criptográfica robusta.

- `rw`: Otorga permisos de lectura y escritura.   

 - `async`: Mejora el rendimiento permitiendo que el servidor responda a las peticiones antes de que los cambios se escriban físicamente en el disco (ideal para directorios de uso temporal o de alto tráfico).    

 - `no_subtree_check`: Desactiva la verificación de subárboles, mejorando la fiabilidad y el rendimiento cuando los archivos cambian de nombre o se mueven con frecuencia.

 - `no_root_squash`: Permite que el usuario _root_ del cliente mantenga sus privilegios de _root_ sobre este directorio compartido (debe usarse con precaución en entornos de producción).

 - **`sec=krb5p`**: Es el nivel más alto de seguridad de Kerberos. La "p" significa _privacy_, lo que garantiza que tanto la autenticación como la carga útil (los datos transferidos) estén encriptados en tránsito, un requisito vital en arquitecturas de nube para evitar la interceptación de datos.

- **`/home`**: Directorio destinado a los archivos personales de los usuarios.

- Se utiliza `sync` en lugar de `async` para priorizar la integridad de los datos; el servidor no confirmará la escritura hasta que los cambios estén físicamente guardados en el almacenamiento, previniendo la corrupción en caso de fallas eléctricas o caídas del sistema.     

## 2. Arquitectura de Base de Datos Relacional(`ArquiNubeV2`)
Para la capa de persistencia de datos de la aplicación, se diseñó un modelo relacional utilizando MySQL/MariaDB. El esquema está orientado a la gestión de una plataforma educativa, manejando usuarios, asignaturas y matriculaciones.

### 2.1. Credenciales de Conexión
El servicio de base de datos se expone con los siguientes parámetros de conexión:
- **Base de datos:** `ArquiNubeV2`
- **Usuario:** `arquinube`
- **Contraseña:** `ArquiNube2026`
### 2.2. Modelo de Datos y Esquema SQL
El modelo consta de tres entidades principales. Se ha optado por el uso de llaves primarias de tipo `VARCHAR(6)` para los identificadores de personas (probablemente matrículas o claves de empleado) y un campo `ENUM` para gestionar los roles con estrictas reglas de negocio.

```sql
-- Tabla principal de identidades y control de acceso
CREATE TABLE People (
        id VARCHAR(6) PRIMARY KEY,
        name VARCHAR(100) NOT NULL,
        email VARCHAR(100) NOT NULL,
        password VARCHAR(256) NOT NULL, -- Longitud adecuada para almacenar hashes de contraseñas (ej. SHA-256 o Argon2)
        role ENUM('admin', 'professor', 'student') NOT NULL,
        is_authorized TINYINT(1) NOT NULL
);

-- Tabla de asignaturas asociadas a un profesor
CREATE TABLE Classes (
        id INT PRIMARY KEY AUTO_INCREMENT,
        name VARCHAR(100) NOT NULL,
        professor_id VARCHAR(6) NOT NULL,
        FOREIGN KEY (professor_id) REFERENCES People(id)
);

-- Tabla puente para la relación Muchos-a-Muchos entre estudiantes y clases
CREATE TABLE Enrollments (
        student_id VARCHAR(6),
        class_id INT,
        grade DECIMAL(4,2), -- Permite calificaciones como 10.00 o 9.50
        PRIMARY KEY (student_id, class_id), -- Llave primaria compuesta para evitar duplicidad de inscripciones
        FOREIGN KEY (student_id) REFERENCES People(id),
        FOREIGN KEY (class_id) REFERENCES Classes(id)
);
```

## 3. Implementación de Servidor de Correo (Postfix, Dovecot y Seguridad)
Para dotar a la infraestructura de capacidades de comunicación autónoma, se configuró una pila de correo completa en AlmaLinux. Esta pila no solo maneja el envío y recepción, sino que incluye medidas antispam, antivirus y acceso web.

### 3.1. Instalación de Paquetes y Apertura de Puertos
El ecosistema de correo requiere múltiples componentes para funcionar de manera segura. Se instalaron los siguientes paquetes:
- **Postfix y postfix-mysql:** Actúa como el Agente de Transferencia de Correo (MTA) para enrutar y entregar correos, con soporte para consultar buzones virtuales en la base de datos MySQL.
- **Dovecot y dovecot-mysql:** Actúa como el Agente de Entrega de Correo (MDA), permitiendo a los clientes recuperar sus correos vía IMAP/POP3.
- **SpamAssassin y ClamAV:** Capa de seguridad para filtrar correo no deseado y analizar adjuntos maliciosos (Amavisd funciona como el puente entre estos y Postfix).
- **Roundcubemail:** Cliente de correo web (Webmail) para acceso desde el navegador.

Se habilitaron los protocolos necesarios en el firewall del sistema:

```bash
sudo systemctl enable --now postfix
sudo firewall-cmd --permanent --add-service=smtp       # Puerto 25
sudo firewall-cmd --permanent --add-service=smtps      # Puerto 465 (Seguro)
# Nota: Si el servicio 'submission' (Puerto 587) falla al agregarse, 
# se puede habilitar manualmente indicando el puerto con: 
# sudo firewall-cmd --permanent --add-port=587/tcp
sudo firewall-cmd --permanent --add-service=imap       # Puerto 143
sudo firewall-cmd --permanent --add-service=imaps      # Puerto 993 (Seguro)
sudo firewall-cmd --permanent --add-service=pop3       # Puerto 110
sudo firewall-cmd --permanent --add-service=pop3s      # Puerto 995 (Seguro)
sudo firewall-cmd --reload
```

### 3.2. Configuración y Validación de Postfix
Es una buena práctica crear copias de respaldo de los archivos de configuración originales antes de modificarlos. Tras editar el archivo principal de enrutamiento (`main.cf`), se debe verificar la sintaxis para evitar caídas del servicio:

```bash
sudo cp /etc/postfix/main.cf /etc/postfix/main.cf.backup
sudo nvim /etc/postfix/main.cf
# Comprobación de errores de sintaxis (Una salida vacía indica que todo está correcto)
sudo postfix check
sudo systemctl reload postfix
```

Para validar el flujo interno de correo, se puede realizar una prueba de bucle local:

```bash
echo "Test email" | mail -s "Test Subject" user@localhost
```

_Nota de diagnóstico:_ Si el comando parece no hacer nada y posteriormente el sistema indica "you have new email", significa que la entrega local está funcionando correctamente y el correo fue depositado en el buzón local del usuario. Para pruebas externas, se recomienda enviar correos a cuentas del dominio local (ej. `arquitecturanube02-01@ldap-server`).

### 3.3. Configuración de Dovecot y Generación de Certificados SSL/TLS
Para garantizar que las contraseñas y los correos de los usuarios no viajen en texto plano por la red, se implementó cifrado TLS. Se generó un certificado autofirmado mediante OpenSSL, especificando los datos organizacionales correspondientes a la Universidad Autónoma de San Luis Potosí (UASLP):

```bash
sudo systemctl enable --now dovecot

# Generación de la llave privada y el certificado X.509
sudo openssl req -new -x509 -days 365 -nodes \
    -keyout /etc/ssl/private/dovecot.pem \
    -out /etc/ssl/certs/dovecot.pem \
    -subj "/C=MX/ST=San Luis Potosi/L=San Luis Potosi/O=UASLP/CN=ldap-server.evelyn.com"
    
# Restricción de permisos por seguridad (Solo el usuario root debe poder leer la llave privada)
sudo chmod 600 /etc/ssl/private/dovecot.pem
sudo chmod 644 /etc/ssl/certs/dovecot.pem

# Volcado de la configuración actual para revisar parámetros
sudo doveconf -n

sudo systemctl restart dovecot
```

Con esta configuración, el servidor LDAP/Correo (`ldap-server.evelyn.com`) está listo para gestionar peticiones seguras de acceso a los buzones.

## 4. Configuración del Entorno de Red y Resolución de Nombres (`/etc/hosts`)
Para garantizar la interconexión y el correcto direccionamiento de los servidores dentro de la infraestructura local sin depender críticamente de un servidor DNS externo durante las fases de despliegue, se configuró el archivo de mapeo estático `/etc/hosts`:
```
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
10.250.1.49 ldap-server.evelyn.com
10.250.1.51 client2.evelyn.com
```

### 4.1. Análisis del Direccionamiento IP
- **Mapeo de Loopback:** Se mantienen las directivas estándar para IPv4 (`127.0.0.1`) e IPv6 (`::1`) para asegurar que los servicios internos que se comunican localmente resuelvan de forma correcta.

- **`10.250.1.49` (`ldap-server.evelyn.com`)**: IP asignada al nodo centralizado de la infraestructura, el cual aloja el directorio LDAP, el servidor de bases de datos y la pila completa de correo (Postfix/Dovecot).

- **`10.250.1.51` (`client2.evelyn.com`)**: IP correspondiente a un nodo cliente autenticado que consumirá los recursos compartidos distribuidos en la arquitectura de red.

## 5. Almacenamiento Compartido Distribuido (Actualización de NFS)
En concordancia con el direccionamiento de red establecido, se actualizó el archivo de configuración `/etc/exports` del servidor NFS para segmentar y exportar los directorios domésticos de los usuarios gestionados de manera centralizada:

```
/home/ldap_users *(rw,sync,no_root_squash)
```

**Parámetros de operación aplicados:**
- **`/home/ldap_users`**: Directorio raíz destinado exclusivamente a almacenar los perfiles y archivos de los usuarios que se autentican mediante la infraestructura de directorio (LDAP).

- **`sync`**: Forzado de sincronización estricta. Las solicitudes de escritura del cliente se confirman solo cuando los bloques de datos se han persistido físicamente en el almacenamiento del servidor, minimizando el riesgo de corrupción de datos en escrituras simultáneas.

- **`no_root_squash`**: Permite que las operaciones iniciadas por el usuario _root_ en el cliente mantengan privilegios de superusuario en el sistema de archivos del servidor, una directiva requerida para la provisión automática y asignación de permisos de carpetas _home_ de nuevos usuarios.

## 6. Configuración Avanzada y Consolidación de Dovecot
Para establecer un entorno seguro de entrega y acceso de correo mediante los protocolos IMAP, POP3 y el protocolo de transporte LMTP, se procedió a la edición detallada de las directivas del servicio Dovecot mediante sus archivos modulares independientes.

### 6.1. Configuración General (`dovecot.conf`)
El archivo maestro define el comportamiento global de las instancias y demonios del servidor IMAP/POP3:

```
protocols = imap pop3 lmtp
listen = *, ::
login_trusted_networks = 10.250.1.0/24
base_dir = /var/run/dovecot/
```

- **Redes de Confianza (`login_trusted_networks`)**: Define el segmento `10.250.1.0/24` como una red segura. Las conexiones provenientes de este rango omiten ciertas restricciones estrictas de inicio de sesión y permiten la delegación de autenticación (útil para la integración fluida con proxies de correo o el cliente de Webmail Roundcube).

- **`listen = *, ::`**: Fuerza al servicio a escuchar peticiones entrantes en todas las interfaces de red disponibles, tanto en la pila IPv4 como en IPv6. 

### 6.2. Directivas de Autenticación y Seguridad de Accesos (`10-auth.conf`)
El subsistema de autenticación se configuró bajo un esquema de control de texto plano condicional y formatos estandarizados:
- **`disable_plaintext_auth = no`**: Permite el comando de autenticación en texto plano (`LOGIN` / `PLAIN`). _Nota de Arquitectura:_ Aunque esta opción está habilitada, la seguridad global no se ve comprometida debido a las restricciones forzadas en la capa SSL/TLS detalladas en la sección 6.4.

- **`auth_username_format = %n`**: Esta variable de formateo descarta la porción del dominio (si es proporcionada por el cliente) al realizar las consultas en las bases de datos de autenticación. Por ejemplo, si un usuario intenta ingresar como `user@evelyn.com`, Dovecot buscará internamente únicamente al registro `user`.

- **`auth_mechanisms = plain login`**: Habilita explícitamente los mecanismos estándar compatibles con la gran mayoría de los agentes de usuario de correo (MUA).

- **Inclusiones del Sistema**: Se activa el archivo externo `!include auth-system.conf.ext` para enlazar las consultas de contraseñas de los usuarios locales del sistema operativo (`/etc/passwd` y `/etc/shadow`).

### 6.3. Ubicación y Abstracción de Buzones (`10-mail.conf`)
Para normar el almacenamiento físico de los correos recibidos por cada usuario, se aplicó la especificación del formato industrial **Maildir**:

```
mail_location = maildir:~/Maildir
first_valid_uid = 1000
last_valid_uid = 0
mail_privileged_group = mail
mbox_write_locks = fcntl
```

- **`mail_location = maildir:~/Maildir`**: Define que cada correo se almacene como un archivo individual dentro del directorio del usuario (en lugar de un único archivo monolítico como en `mbox`), lo que incrementa sustancialmente el rendimiento de concurrencia y previene bloqueos destructivos de buzón.

- **Control de UID (`first_valid_uid = 1000`)**: Restringe el acceso al servicio exclusivamente a usuarios reales del sistema (cuyos identificadores únicos inician en 1000), bloqueando explícitamente cualquier intento de login por parte de cuentas de sistema o servicios (`daemons`, `root`, etc.).

- **`mail_privileged_group = mail`**: Concede privilegios temporales al grupo del sistema `mail` para la correcta inicialización y gestión de archivos de bloqueo sobre los buzones.

### 6.4. Endurecimiento de la Capa de Cifrado Criptográfico (`10-ssl.conf`)
Para proteger las credenciales y los datos de correo contra ataques de intercepción (_Man-In-The-Middle_), se implementaron políticas restrictivas de cifrado forzado:
```
ssl = required
ssl_cert = </etc/pki/dovecot/certs/dovecot.pem
ssl_key = </etc/pki/dovecot/private/dovecot.pem
ssl_protocols = !SSLv3 !TLSv1 !TLSv1.1
ssl_cipher_list = ECDHE+AESGCM:ECDHE+AES256:ECDHE+AES128:!RSA:!aNULL:!MD5:!DSS
ssl_prefer_server_ciphers = yes
```

- **`ssl = required`**: Desactiva por completo las conexiones IMAP y POP3 inseguras tradicionales. Los clientes están obligados a iniciar una sesión cifrada mediante STARTTLS o SSL/TLS directo; las conexiones en texto plano solo son toleradas para la interfaz loopback local.

- **Rutas de Certificados**: Especifica la ubicación de los certificados criptográficos X.509 generados anteriormente.

- **Depreciación de Protocolos Inseguros (`ssl_protocols`)**: Bloquea explícitamente suites vulnerables como SSLv3, TLSv1 y TLSv1.1, forzando el uso exclusivo de TLSv1.2 y superiores.

- **Lista de Cifrados Sólidos (`ssl_cipher_list`)**: Configura el uso prioritario de algoritmos basados en curvas elípticas y cifrado autenticado de bloques (`ECDHE+AESGCM`), inhabilitando cifrados antiguos e inseguros como RSA puro, MD5 o DSS.

- **`ssl_prefer_server_ciphers = yes`**: Determina que, en la fase de negociación de la sesión cifrada, prevalezca el orden de seguridad establecido por el servidor sobre las preferencias declaradas por el software cliente.

## 7. Capa de Inspección de Contenido, Antivirus y Antispam
Para blindar los flujos de comunicación electrónica contra amenazas externas, se implementó un proxy de filtrado de contenido intermedio empleando **Amavisd-new**, el cual interactúa de manera directa con **SpamAssassin** y el motor de antivirus **ClamAV**.

### 7.1. Reglas Globales de Filtrado de Spam (`local.cf`)
El comportamiento de SpamAssassin se rige por políticas heurísticas de puntuación para discriminar de forma automatizada los correos no solicitados:

```
required_score 5.0
required_hits 5
report_safe 0
rewrite_header Subject [SPAM]
use_bayes 1
bayes_auto_learn 1
bayes_auto_expire 1
```

- **Umbral de Activación (`required_score 5.0`)**: Cualquier correo electrónico entrante que tras ser evaluado por las reglas internas sume un puntaje igual o superior a `5.0` será clasificado formalmente como Spam.

- **`rewrite_header Subject [SPAM]`**: Modifica la cabecera original del correo agregando la etiqueta `[SPAM]` en el asunto, alertando al usuario visualmente sin necesidad de eliminar o descartar el mensaje de forma destructiva.

- **Filtros Bayesianos (`use_bayes 1` y `bayes_auto_learn 1`)**: Activa el motor de aprendizaje estadístico. El sistema analiza de manera autónoma las características de los correos limpios y maliciosos que transitan por el servidor, optimizando con el paso del tiempo la precisión de las detecciones futuras.

### 7.2. Integración y Enrutamiento con Amavisd (`amavisd.conf`)
Amavisd actúa como el orquestador principal que intercepta los correos enviados por Postfix, los procesa a través de los escáneres y toma decisiones con base en el veredicto:
- **Configuración del Host**: Se asocian el dominio y nombre de la máquina correspondientes al servidor: `$mydomain = 'ldap-server.evelyn.com'` y `$myhostname = 'ldap-server.evelyn.com'`.

- **Mecanismo de Escaneo de Virus (`@av_scanners`)**: El archivo define de forma nativa la integración con el demonio de ClamAV (`clamdscan`), pasándole los archivos de correo en tránsito de manera optimizada mediante descriptores de archivos con la opción `--fdpass`.

- **Políticas de Destino Final (_Destinies_)**: Define el comportamiento del servidor cuando una amenaza es detectada en su totalidad:
    - `$final_virus_destiny = D_DISCARD;`: Los correos confirmados con virus son destruídos/descartados silenciosamente para evitar infecciones en la red.
    - `$final_spam_destiny = D_DISCARD;`: El spam con un puntaje crítico es descartado de forma directa según las directivas del sistema.
    - `$final_banned_destiny = D_BOUNCE;`: Correos con archivos de extensiones explícitamente prohibidas (ej. `.exe`, `.pif`, `.scr`) son rebotados emitiendo una notificación de fallo al emisor.
    
- **Puertos de Intercambio de Correo con Postfix**:
    - El tráfico entrante a evaluar ingresa a Amavisd por el puerto local `$inet_socket_port = 10024;`.
    - Una vez escaneado y validado como "limpio", el correo es reinyectado de vuelta a Postfix a través de la política `ORIGINATING` que reenvía los datos al puerto local `10025` (`forward_method => 'smtp:[127.0.0.1]:10025'`).

## 8. Integración de Autenticación Centralizada con SSSD (System Security Services Daemon)
Para consolidar la arquitectura de gestión de identidades, se implementó y configuró el demonio **SSSD** (`sssd.conf`). Este componente actúa como la capa de abstracción y caché de seguridad entre el sistema operativo AlmaLinux (a través de los subsistemas NSS y PAM) y el servidor de directorio LDAP centralizado, permitiendo que los usuarios de la red inicien sesión de forma transparente en los nodos cliente.

### 8.1. Arquitectura y Parámetros del Archivo de Configuración (`/etc/sssd/sssd.conf`)
```ini, TOML
[sssd]
services = nss, pam
domains = default

[domain/default]
id_provider = ldap
ldap_uri = ldap://localhost
ldap_search_base = dc=ldap-server,dc=evelyn,dc=com
cache_credentials = True
ldap_tls_reqcert = allow
```

### 8.2. Desglose e Impacto de las Directivas de Identidad
- **Sección `[sssd]` (Servicios Globales):**
    - `services = nss, pam`: Define los módulos del sistema operativo que interactuarán con SSSD. **NSS (Name Service Switch)** se encarga de resolver nombres de usuarios, grupos y directorios _home_ (haciendo que los comandos `id` o `getent passwd` reconozcan a los usuarios de LDAP), mientras que **PAM (Pluggable Authentication Modules)** gestiona las políticas de autenticación y validación de contraseñas al momento del inicio de sesión.
    
    - `domains = default`: Especifica el espacio de nombres de búsqueda activo para las consultas de identidad.
    
- **Sección `[domain/default]` (Configuración del Proveedor):**
    - `id_provider = ldap`: Establece de forma explícita que la fuente de verdad para la resolución de IDs, UID, GID y pertenencia a grupos se delegará al protocolo LDAP.
    
    - `ldap_uri = ldap://localhost`: Define la ruta de acceso al árbol de directorio. En este escenario, al estar configurado en el nodo central (`ldap-server.evelyn.com`), apunta a la interfaz local de bucle.
    
    - `ldap_search_base = dc=ldap-server,dc=evelyn,dc=com`: Determina el Nombre Distinguido (DN) base del árbol a partir del cual el demonio realizará las búsquedas jerárquicas de usuarios y grupos organizacionales, limitando el alcance de las consultas para optimizar el rendimiento.
    
    - `cache_credentials = True`: Activa el almacenamiento en caché local de los hashes de credenciales validadas. Esta es una directiva fundamental en arquitecturas de nube distribuida; si el servidor LDAP central llega a experimentar intermitencias de conectividad o alta latencia, los usuarios que ya hayan iniciado sesión previamente podrán seguir autenticándose y operando en los nodos utilizando la caché local desconectada.
    
    - `ldap_tls_reqcert = allow`: Configura la flexibilidad en la negociación TLS. Al establecerse en `allow`, el demonio solicita un certificado al servidor LDAP; si no se proporciona o es autofirmado, la conexión se acepta de igual manera, previniendo interrupciones por problemas de confianza estricta de certificados durante el despliegue de la infraestructura de laboratorio.

## 9. Configuración Avanzada del Agente de Transferencia de Correo (Postfix: `main.cf`)
El archivo `/etc/postfix/main.cf` rige las políticas globales, el enrutamiento de transporte y la seguridad criptográfica del MTA. Tras la limpieza e integración de la base de datos de usuarios virtuales y certificados, se parametrizó el archivo para soportar operaciones de nivel empresarial y asegurar las comunicaciones salientes y entrantes.

### 9.1. Análisis de las Directivas Clave de Operación
- **Nivel de Compatibilidad (`compatibility_level = 2`):** Fuerza a Postfix a utilizar comportamientos y valores por defecto modernos y seguros propios de las versiones recientes, evitando la carga de configuraciones obsoletas o inseguras de versiones heredadas (como Postfix 2.x).

- **Parámetros de Red y Enrutamiento Base:**
    - El archivo enlaza el servidor con la identidad del sistema a través de variables dinámicas que se asocian con el nombre de host completamente calificado (FQDN), asegurando que el comando `HELO`/`EHLO` en las transacciones SMTP se identifique correctamente ante otros servidores como `ldap-server.evelyn.com`.

### 9.2. Configuración de la Seguridad Criptográfica (Capa TLS)
Para cumplir con los estándares modernos de privacidad y evitar ataques de escucha pasiva, Postfix comparte y reutiliza los certificados generados originalmente en el ecosistema Dovecot, unificando la administración de llaves del servidor:

```
smtpd_tls_cert_file = /etc/ssl/certs/dovecot.pem
smtpd_tls_key_file = /etc/ssl/certs/dovecot.pem
smtp_tls_CApath = /etc/pki/tls/certs
smtp_tls_CAfile = /etc/pki/tls/certs/ca-bundle.crt
smtpd_tls_security_level = may
smtpd_tls_auth_only = yes
smtpd_tls_loglevel = 1
smtpd_tls_received_header = yes
smtpd_tls_session_cache_timeout = 3600s
tls_random_source = dev:/dev/urandom
```

**Explicación de las directivas TLS:**
- **`smtpd_tls_security_level = may`**: Implementa TLS oportunista para conexiones entrantes. El servidor anunciará soporte para cifrado (`STARTTLS`) a los remitentes externos; si el servidor remoto lo soporta, la sesión se cifra; de lo contrario, se degrada a texto plano para asegurar la recepción del correo.
  
- **`smtpd_tls_auth_only = yes`**: Directiva crítica de seguridad. Prohíbe explícitamente a los clientes enviar comandos de autenticación SASL (nombre de usuario y contraseña) a través de conexiones de puerto 25 inseguras. Los comandos de login solo se procesarán si la sesión ya ha sido negociada y cifrada con TLS.
  
- **`smtpd_tls_loglevel = 1`**: Habilita un nivel de bitácora moderado en los registros del sistema (`/var/log/maillog`), guardando un resumen del tipo de cifrado, la longitud de la llave y la suite de cifrado utilizada en cada transacción, lo cual facilita auditorías de seguridad futuras.
  
- **`smtpd_tls_received_header = yes`**: Incluye información detallada del estado del cifrado TLS directamente en la cabecera `Received:` del correo electrónico entregado al buzón del usuario final, permitiendo verificar la integridad del transporte.
  
- **`tls_random_source = dev:/dev/urandom`**: Utiliza el pool de entropía no bloqueante del kernel de Linux para alimentar el generador pseudoaleatorio de OpenSSL, asegurando rapidez en la generación de llaves criptográficas efímeras de sesión sin ralentizar el flujo de procesamiento de correos.
  

## 10. Arquitectura de Procesos y Flujo de Filtrado de Contenido (Postfix: `master.cf`)
El archivo `/etc/postfix/master.cf` define la matriz de servicios y daemons de transporte que se ejecutan en segundo plano, determinando cómo interactúan los componentes internos de Postfix y cómo se integran con proxies y sockets externos.

### 10.1. Habilitación y Endurecimiento del Servicio de Entrega de Clientes (`submission`)
El puerto tradicional SMTP (`25`) está reservado estrictamente para la transferencia entre servidores de correo de la red. Para el envío de correos por parte de los usuarios finales (MUA/Webmail), se habilitó y personalizó el servicio **`submission`** en el puerto **`587`**:

```
submission inet n       -       n       -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_security_level=encrypt
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_client_restrictions=permit_sasl_authenticated,reject
```

**Análisis de las modificaciones del servicio:**
- **`smtpd_tls_security_level=encrypt`**: A diferencia del puerto 25, en el puerto de `submission` el cifrado TLS **no es opcional**. Se fuerza y obliga al cliente a iniciar TLS de manera mandatoria; cualquier intento de comunicación sin cifrado es rechazado inmediatamente.
  
- **`smtpd_sasl_auth_enable=yes`**: Activa el soporte para la autenticación de usuarios por medio de SASL, delegando la validación de las cuentas de correo a Dovecot a través de sockets UNIX compartidos.
  
- **`smtpd_client_restrictions=permit_sasl_authenticated,reject`**: Aplica una política de tolerancia cero para mitigar el riesgo de que el servidor sea utilizado como un _Open Relay_ (retransmisor de spam). Solo se permite procesar y enrutar correos salientes si el usuario ha completado satisfactoriamente el proceso de autenticación SASL; cualquier otra petición de envío es bloqueada de inmediato.

### 10.2. Arquitectura de Integración en Bucle con Amavisd (Antivirus/Antispam)
Para implementar el filtrado de contenido de manera transparente sin romper la cadena de transporte de Postfix, se configuró una arquitectura en bucle cerrado de dos etapas (_Dual-Sendmail/Dual-Instance-like_).

Primero, el servicio SMTP estándar intercepta el correo entrante y lo desvía hacia el filtro mediante un pipe de entrega dedicado:

```
amavis unix -    -    n    -    2 smtp
  -o smtp_data_done_timeout=1200
  -o smtp_send_xforward_command=yes
```

- **`amavis unix ...`**: Define un servicio de transporte local de tipo Unix que pasa los correos al socket del demonio Amavisd. La directiva `maxproc = 2` limita el número de subprocesos simultáneos de envío para proteger el consumo de memoria RAM del servidor de base de datos.
  
- **`smtp_send_xforward_command=yes`**: Fuerza a Postfix a transmitirle a Amavisd las cabeceras e información original del cliente (como su dirección IP real y su estado de autenticación), lo que permite que SpamAssassin aplique reglas de reputación precisas basadas en el origen real del mensaje, y no en la dirección de bucle local (`127.0.0.1`).

Posteriormente, tras procesar, analizar y validar que el contenido del mensaje está libre de amenazas, Amavisd reinyecta el correo electrónico de vuelta al flujo de Postfix utilizando una instancia dedicada de escucha configurada exclusivamente en el puerto local **`10025`**:

```
127.0.0.1:10025 inet n  -       n       -       -       smtpd
  -o content_filter=
  -o local_recipient_maps=
  -o relay_recipient_maps=
  -o smtpd_restriction_classes=
  -o smtpd_client_restrictions=
  -o smtpd_helo_restrictions=
  -o smtpd_sender_restrictions=
  -o smtpd_recipient_restrictions=permit_mynetworks,reject
  -o mynetworks=127.0.0.0/8
  -o smtpd_error_sleep_time=0
  -o smtpd_soft_bounce=no
```

**Análisis del receptor post-filtrado (Puerto 10025):**
- **`content_filter=`**: **Crucial.** Se vacía este parámetro de manera intencional para romper el bucle infinito. Esto le indica a Postfix que los correos recibidos en este puerto en específico ya han sido inspeccionados previamente y deben seguir directo hacia la fase de entrega final al buzón del usuario sin ser enviados de nuevo a Amavisd.
  
- **Desactivación de restricciones (`smtpd_*_restrictions=`)**: Se eliminan las comprobaciones de listas negras, chequeos de cabeceras HELO y mapas de destinatarios remotos. Dado que el correo ya pasó los filtros de seguridad, relajar estos parámetros ahorra ciclos de CPU y acelera la escritura en disco.
  
- **`mynetworks=127.0.0.0/8` y `permit_mynetworks,reject`**: Restringe la escucha de este puerto única y exclusivamente a la interfaz local del servidor. Ningún nodo externo de la red de la nube puede inyectar tráfico por el puerto 10025; solo el proceso local de Amavisd está autorizado para entregar datos en esta fase, garantizando la integridad de la cadena de confianza del correo.

## 11. Implementación de la Interfaz de Programación de Aplicaciones (API Backend)
Para dotar a la arquitectura de nube de capacidades transaccionales web y manejo de lógica de negocio, se desarrolló una API RESTful asíncrona de alto rendimiento. Esta capa intermedia actúa como el puente de comunicación entre las interfaces de usuario (clientes) y el sistema de base de datos no relacional de la infraestructura.

### 11.1. Aprovisionamiento del Entorno de Ejecución y Dependencias
Dado que la aplicación está construida sobre el ecosistema Python, se documentó el proceso de arranque del entorno de ejecución:

- **Bootstrapping del Gestor de Paquetes (`get-pip.py`):** Para garantizar que el servidor cuente con la versión más reciente y compatible del instalador de paquetes de Python sin depender exclusivamente de los repositorios del sistema operativo (los cuales suelen estar desactualizados), se incluyó el script de aprovisionamiento `get-pip.py`. Este script descarga e instala dinámicamente el entorno de `pip` necesario para la aplicación.
  
- **Resolución de Dependencias (`requirements.txt`):** El entorno virtual de la aplicación se configura mediante un archivo estricto de requerimientos. Las bibliotecas más críticas de la arquitectura incluyen:
    - **`fastapi` y `uvicorn`**: Conforman el núcleo del backend, proporcionando el framework web asíncrono y el servidor ASGI de alto rendimiento, respectivamente.
    - **`pymongo`**: El controlador oficial de MongoDB para Python, utilizado para la interacción directa y no bloqueante con el motor de base de datos NoSQL.
    - **`passlib` y `bcrypt`**: Bibliotecas de seguridad criptográfica implementadas para la gestión de identidades, el cálculo de hashes seguros y la validación de contraseñas de los usuarios.
    - **`pydantic` y `email_validator`**: Capa de validación de datos estructurales y de formato de correos electrónicos en las peticiones entrantes.
    - 
### 11.2. Arquitectura de la Aplicación y Conectividad (`main.py`)
El código fuente principal del backend (`main.py`) establece la inicialización del servidor y las reglas de integración con los componentes de la red central.

- **Inicialización y Políticas CORS:** Se instanció la aplicación mediante la clase `FastAPI()`. Para evitar bloqueos por políticas de mismo origen (Same-Origin Policy) en los navegadores web de los clientes, se configuró el middleware `CORSMiddleware`. Actualmente, los orígenes permitidos (`allow_origins`) están configurados con el comodín `["*"]`, permitiendo peticiones desde cualquier nodo; así como la permisión total de métodos HTTP y cabeceras (`allow_methods=["*"], allow_headers=["*"]`). _(Nota técnica: Para entornos de producción definitivos, esta política debe restringirse exclusivamente a las IPs o dominios de los frontends)._
  
- **Conexión al Motor de Base de Datos:** La aplicación inicializa un objeto `MongoClient` apuntando a la URI `mongodb://10.250.1.49:27017/`. Es destacable que esta dirección IP (`10.250.1.49`) corresponde exactamente al nodo central (`ldap-server.evelyn.com`) definido previamente en la configuración de red (`/etc/hosts`), consolidando este servidor como el núcleo de persistencia de datos. La base de datos objetivo definida para las colecciones es `nube_db`.

### 11.3. Seguridad y Gestión de Identidades (Endpoints REST)
El backend delega la administración de cuentas y autenticación a través de rutas específicas (`endpoints`), implementando un modelo de validación segura:

- **Cifrado de Credenciales:** En lugar de almacenar las contraseñas en texto plano, la aplicación utiliza `CryptContext` configurado explícitamente con el esquema `bcrypt` (un algoritmo de hashing adaptativo e intensivo en cómputo) y deprecia esquemas anteriores (`deprecated="auto"`).
  
- **Endpoint de Registro (`POST /register`):** 
	1. Recibe una carga útil con `username`, `email`, `full_name` y `password`.
    2. Realiza una validación preventiva contra la colección `db.users` para evitar duplicidad, retornando un error HTTP 400 si el correo ya está registrado.
    3. Si el usuario es nuevo, procesa la contraseña a través de la función `get_password_hash` y almacena el documento final en MongoDB.
  
- **Endpoint de Autenticación (`POST /login`):**
    1. Requiere el `email` y la `password` del cliente.
    2. Consulta la base de datos buscando el documento correspondiente al correo.
    3. Utiliza la función `verify_password` para comparar el hash criptográfico almacenado en la base de datos contra la contraseña recibida en la petición. Si la verificación falla o el usuario no existe, emite un error HTTP 401 (Unauthorized).
    
- **Endpoint de Consulta (`GET /users`):** Recupera y formatea la colección completa de usuarios, proyectando los datos para excluir por seguridad campos sensibles como el hash de la contraseña y el identificador interno de Mongo (`_id`), retornando un arreglo limpio.

### 11.4. Despliegue y Ejecución en Segundo Plano (`nohup.out`)
Para mantener el servicio del backend operativo de forma persistente e independiente de la sesión de terminal del administrador (SSH), se empleó la utilidad del sistema `nohup` (No Hang Up) combinada con el servidor Uvicorn.

El archivo de bitácora de salida estándar (`nohup.out`) documenta la inicialización exitosa del servicio en producción:

```
INFO:     Started server process [23956]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

- **Análisis de la Bitácora:** El log confirma que el demonio de Uvicorn (bajo el PID `23956`) superó exitosamente la secuencia de arranque asíncrona de FastAPI ("Application startup complete").
- 
- **Binding de Interfaz:** El servicio quedó vinculado y a la escucha en la dirección comodín `0.0.0.0` sobre el puerto `8000`. Esto significa que la API RESTful está expuesta de manera pública a través de todas las interfaces de red del servidor, lista para aceptar el tráfico entrante de los nodos cliente de la arquitectura de nube.

## 12. Capa de Presentación y Consumo de API (Frontend Web)
Para proveer a los usuarios de una interfaz gráfica interactiva que interactúe con los servicios de backend, se desarrolló una capa de presentación o "Frontend" utilizando tecnologías web estándar (HTML5, CSS3 y JavaScript nativo o "Vanilla JS"). Esta capa está diseñada bajo el patrón de _Single Page Application (SPA)_ simulada, donde las peticiones de datos se realizan de forma asíncrona sin necesidad de recargar el navegador.

### 12.1. Arquitectura de Conectividad y Peticiones Asíncronas
En todos los módulos del frontend, la comunicación con el backend (FastAPI) se implementó utilizando la `Fetch API` de JavaScript para manejar promesas asíncronas (`async/await`).

Es de destacar que las URIs de los _endpoints_ están configuradas (hardcoded) para apuntar estáticamente a la dirección IP `10.250.1.51` a través del puerto `8000`. Arquitectónicamente, esto confirma un diseño distribuido: la capa de presentación desde el navegador del usuario se comunica con la capa de procesamiento (Backend) alojada en el nodo `client2.evelyn.com`, la cual a su vez consulta la base de datos en el servidor central (`ldap-server.evelyn.com`).

### 12.2. Flujo de Control de Acceso y Gestión de Sesiones
El sistema implementa un mecanismo de sesión ligero manejado íntegramente en el lado del cliente mediante la API de _Web Storage_ del navegador (`localStorage`).

- **Módulo de Autenticación (`index.html`):** 
	1. Actúa como el punto de entrada a la plataforma, presentando un formulario para la recolección de credenciales (`email` y `password`).
    2. Al interceptar el evento `submit` del formulario, previene la recarga nativa de la página (`e.preventDefault()`) y empaqueta las credenciales en un objeto JSON (`JSON.stringify`).
    3. Envía la carga útil mediante una petición HTTP `POST` a la ruta `http://10.250.1.51:8000/login`.
    4. Si la validación en el servidor es exitosa, el frontend establece una "sesión" almacenando el correo del usuario en el caché local del navegador mediante el comando `localStorage.setItem('userEmail', email)` y redirige el flujo hacia el panel principal (`window.location.href = 'dashboard.html'`).
  
- **Módulo de Registro (`register.html`):**
    1. Proporciona una interfaz ampliada para capturar `username`, `full_name`, `email` y `password`.
    2. Empaqueta los datos con los nombres de atributos exactos esperados por el modelo _Pydantic_ del backend y los transmite vía `POST` al _endpoint_ `/register`.
    3. Una vez insertado el documento en la base de datos de MongoDB de forma exitosa, notifica al usuario mediante un `alert` nativo y lo redirige automáticamente a la pantalla de inicio de sesión (`index.html`) para que inicie su nueva sesión.

### 12.3. Panel de Control y Renderizado Dinámico del DOM (`dashboard.html`)
La interfaz del panel de control es una vista protegida y dinámica, responsable de consumir y visualizar la información consolidada de los usuarios del sistema.

- **Capa de Protección de Ruta (Client-Side Route Guard):** Para evitar accesos no autorizados a la vista del panel, el script ejecuta un disparador en el evento `DOMContentLoaded`. Inmediatamente consulta el estado del `localStorage`; si la clave `userEmail` no existe (lo que implica que el usuario no superó el proceso de login), detiene la carga visual y redirige al visitante forzosamente de regreso a `index.html`.
  
- **Consumo de la Colección de Usuarios:**
    Tras verificar la sesión, el script lanza una petición HTTP `GET` al _endpoint_ `http://10.250.1.51:8000/users`. El backend responde con un arreglo JSON que contiene los documentos públicos de todos los usuarios registrados en el clúster.
    
- **Manipulación del DOM y Población de Tablas:**
    Utilizando las funciones nativas del árbol de objetos del documento, el script localiza el cuerpo de la tabla (`document.getElementById('usersTable')`) y entra en un ciclo iterativo (`users.forEach()`). En cada iteración, inyecta de forma dinámica nuevas filas (`<tr>`) y celdas (`<td>`) con interpolación de plantillas literales (Template Literals de ES6) para colocar el `username`, `full_name` y `email` correspondientes a cada objeto recuperado.
    
- **Cierre de Sesión (Logout):**
    El flujo de salida cuenta con una función vinculada a un botón que, al ser accionado, ejecuta el comando de purga `localStorage.removeItem('userEmail')`. Esto destruye el rastro de la sesión actual en el navegador y devuelve al usuario a la página de login, asegurando que la información de la tabla no permanezca visible o accesible.

## 13. Tareas Automatizadas y Sincronización de Estado (Cron)
Para garantizar la consistencia de los datos en tiempo real y la disponibilidad persistente de los servicios de aplicación, se implementó un sistema de orquestación de tareas programadas utilizando el demonio `cron` del sistema operativo AlmaLinux.

### 13.1. Arquitectura de Tareas Programadas (`crontab.txt`)
Las tareas definidas operan en dos modos: intervalos cíclicos de alta frecuencia y ejecución única en eventos del sistema (reinicio).
#### 13.1.1. Sincronización Dinámica de Dominios de Correo (Postfix/LDAP)
La primera tarea cíclica garantiza que Postfix reconozca dinámicamente nuevos usuarios o dominios creados en el directorio central:

```sh
*/5 * * * * ldapsearch -x -H ldap://localhost:389 -b "dc=arquinube,dc=local" -D "cn=Manager,dc=arquinube,dc=local" -w ArquiNubeV2 '(uid=*)' | grep uid | awk -F': ' '{print $2}' > /srv/postfix/mysql-domains.cf
```

- **Intervalo**: Se ejecuta **cada 5 minutos** (`*/5`).
- **Análisis del Comando**:
    1. Utiliza el cliente `ldapsearch` para realizar una consulta autenticada (`-x -D... -w...`) contra el servidor LDAP local (`-H ldap://localhost:389`).
    2. Filtra la búsqueda (`'(uid=*)'`) para extraer todos los objetos que poseen un atributo `uid` (identificador de usuario) dentro de la base de búsqueda `dc=arquinube,dc=local`.
    3. Aplica un _pipeline_ (`|`) para filtrar solo las líneas que contienen "uid" (`grep uid`) y posteriormente extrae únicamente el valor del identificador (`awk -F': ' '{print $2}'`).
    4. **Impacto en Postfix**: El resultado final (una lista limpia de UIDs) sobrescribe el archivo `/srv/postfix/mysql-domains.cf`. Este archivo es utilizado por Postfix como un mapa de transporte o dominio virtual, permitiendo que el servidor MTA acepte y enrute correos dinámicamente para cualquier usuario válido existente en LDAP sin necesidad de recargas manuales del servicio.

#### 13.1.2. Sincronización General de Estado y Logs
La segunda tarea cíclica asegura la ejecución periódica de lógica de negocio adicional y mantiene una bitácora de auditoría:

```sh
*/5 * * * * /usr/bin/python3 /opt/sync_script.py >> /var/log/ldap_sync.log 2>&1
```

- **Intervalo**: Se ejecuta **cada 5 minutos** (`*/5`) de forma síncrona con la tarea anterior.
- **Comando**: Invoca el intérprete de Python 3 para ejecutar el script `/opt/sync_script.py`.
- **Impacto**: La salida estándar (`stdout`) y los errores estándar (`stderr`, mediante `2>&1`) se concatenan (`>>`) en el archivo `/var/log/ldap_sync.log`. Esto permite el monitoreo continuo de la tarea de sincronización, crucial para diagnosticar fallas de conectividad entre el backend y el servidor de identidad.

#### 13.1.3. Autoarranque de la API del Backend al Inicio del Sistema
Para garantizar la alta disponibilidad del servicio web (API) sin intervención manual tras un reinicio del nodo, se configuró una tarea de arranque directo:

```sh
@reboot /usr/bin/python3 /opt/start_api.py
```

- **Evento**: Se ejecuta una única vez inmediatamente después de que el sistema operativo completa la secuencia de _boot_ (`@reboot`).
- **Impacto**: Ejecuta el script `/opt/start_api.py`. Este script es el responsable de inicializar el servidor ASGI (probablemente _Uvicorn_ con _FastAPI_, como se documentó anteriormente en la sección 11), levantando la API del backend en el puerto `8000` del nodo `client2.evelyn.com`.

## 14. Síntesis de la Arquitectura y Flujo de Datos
Con base en los diagramas lógicos y la configuración técnica detallada en las secciones precedentes, la arquitectura de nube híbrida se consolida bajo un modelo de **Tres Nodos Principales** interconectados mediante una red privada VPN (virtual o física) que proporciona aislamiento y seguridad criptográfica.

### 14.1. Análisis Topológico de la Red
El diagrama de arquitectura ilustra la estructura jerárquica y el flujo de comunicación:

1. **Red Privada VPN (Canal Central):** Todos los componentes están unidos por una red privada segura. Esta capa es fundamental para permitir que los protocolos críticos (SMTP/IMAP, NFS, LDAP, MySQL/API) operen entre nodos sin exposición a la red pública, manteniendo la integridad de las direcciones IP privadas (`10.250.1.x`).
   
2. **Nodo Maestro (`ldap-server.evelyn.com` - 10.250.1.49):**
    Actúa como el núcleo de persistencia y servicios centralizados:
    - **Identidad y Autenticación (LDAP Master):** Aloja la "LDAP Database", siendo la única fuente de verdad para usuarios, grupos y políticas del sistema (SSSD, NFS, Postfix).
      
    - **Base de Datos de Aplicación (MySQL Database):** Aloja el motor de MySQL. Esta instancia almacena los datos operativos de la aplicación educativa (`ArquiNubeV2`).
      
    - **Correo Electrónico (Postfix Server y Roundcube):** Gestiona el flujo SMTP. Roundcube, el cliente webmail, se ejecuta en este nodo para permitir el acceso directo de los usuarios a sus buzones.
      
    - **Almacenamiento (NFS Server):** Exporta los directorios `/home/ldap_users` a la red.
    
3. **Nodo Cliente 1 (`client1`):**
    Representado en el diagrama como el consumidor de identidad y almacenamiento:
    - Utiliza **SSSD** (integrado con LDAP Client) para autenticar usuarios remotos.
    - Monta los directorios compartidos del **NFS Server**.
    
4. **Nodo Cliente 2 y Backend (`client2.evelyn.com` - 10.250.1.51):**
    En este nodo se localiza la lógica de negocio y la interfaz hacia el usuario final (como se documentó en la sección 11):
    - **API (Python Backend):** Ejecuta la aplicación FastAPI en el puerto `8000`.
      
    - **Persistencia Distribuida:** Cuando el frontend (navegador) interactúa con los endpoints de la API en este nodo, la aplicación Python (FastAPI) inicia conexiones de red hacia la dirección IP del Nodo Maestro (`10.250.1.49`) para leer o escribir datos operativos en el servidor MySQL (`ArquiNubeV2`).
      
    - **Sistema:** Al igual que el Cliente 1, este nodo también monta almacenamiento NFS y autentica usuarios vía LDAP (como se ve en el diagrama "LDAP Client" y "NFS" conectados).

### 14.2. Mapa Integrado de Tecnologías

El siguiente mapa resume la interacción de los componentes por capa:

|**Capa Arquitectónica**|**Tecnologías Implementadas**|**Rol y Ubicación**|
|---|---|---|
|**Persistencia (Datos)**|**LDAP (Master)**|Fuente de Identidad (Nodo 1: 10.250.1.49)|
||**MySQL**|Base de Datos Operativa (Nodo 1: 10.250.1.49)|
|**Middleware / Lógica**|**Python (FastAPI)**|API Backend y Sincronización (Nodo 2: 10.250.1.51)|
||**SSSD**|Integración de Identidad (Nodos Clientes 1 y 2)|
|**Servicios de Red**|**Postfix**|Agente de Correo MTA (Nodo 1: 10.250.1.49)|
||**NFS**|Almacenamiento Compartido (Servidor en Nodo 1)|
|**Presentación (UI)**|**HTML5/JS (Vanilla)**|Interfaz Web (Frontends distribuidos)|
||**Roundcube**|Cliente Webmail (Alojado en Nodo 1)|

### 14.3. Flujos de Datos Críticos
- **Autenticación del Sistema (SSSD/LDAP):** El proceso de login (`PAM`) en cualquier cliente lanza una consulta cifrada a través de la VPN al **LDAP Master** (10.250.1.49). Si la validación es exitosa, se autoriza el acceso al sistema operativo y se montan sus directorios NFS.
  
- **Autenticación y Operación de la Aplicación (FastAPI/MySQL):** El frontend (navegador) envía credenciales vía `fetch()` al backend Python (`10.250.1.51:8000`). El backend Python inicia una consulta SQL remota al servidor MySQL (`10.250.1.49`) para verificar las credenciales y recuperar el perfil del usuario.
  
- **Flujo de Correo Seguro (SMTP):** Al enviar un correo, Postfix (Nodo 1) recibe el mensaje, Amavisd lo inspecciona vía ClamAV/SpamAssassin en bucle local y, si está limpio, Postfix lo entrega al buzón Maildir en NFS.
![[Pasted image 20260525232225.png|697]]

## 15. Casos de Uso del Sistema (Use Cases)
Para comprender la interacción de los diferentes actores con la arquitectura desplegada, se han definido los siguientes casos de uso. Estos modelan tanto la capa de la aplicación web educativa como los servicios base de la infraestructura de nube.

### 15.1. Actores del Sistema
- **Estudiante / Profesor:** Usuario final que interactúa con la plataforma web (Frontend) para gestionar su aprendizaje o impartir clases.
  
- **Administrador del Sistema:** Usuario con privilegios elevados (`admin`) encargado de la gestión de identidades, enrolamiento y monitoreo.
  
- **Usuario de Red (LDAP):** Entidad abstracta que engloba a cualquier usuario con credenciales centralizadas, con derecho a consumir almacenamiento y correo electrónico.

### 15.2. Casos de Uso: Plataforma Web Educativa (API & MySQL)
#### CU-01: Registro de Nueva Identidad Web
- **Actor:** Estudiante / Profesor.
- **Flujo Principal:** 
	1. El actor ingresa a la vista de registro (`register.html`).
    2. Completa el formulario con su nombre, correo, contraseña y selecciona su rol (student/professor).
    3. El Frontend emite una petición asíncrona `POST /register` a la API en FastAPI.
    4. La API procesa la contraseña (hashing con `bcrypt`) y almacena el registro en la tabla `People` de la base de datos MySQL.
    5. El sistema notifica el éxito y redirige al inicio de sesión.

#### CU-02: Autenticación y Generación de Sesión
- **Actor:** Todos los usuarios web.
- **Flujo Principal:**
    1. El actor ingresa sus credenciales en la pantalla principal (`index.html`).
    2. El Frontend envía la carga útil vía `POST /login` al backend.
    3. La API consulta MySQL y verifica el hash criptográfico.
    4. Al ser exitoso, el Frontend almacena el correo en el `localStorage` del navegador (generando la sesión) y redirige al usuario al panel principal.

#### CU-03: Visualización de Directorio de Usuarios (Dashboard)
- **Actor:** Administrador / Profesor.
- **Flujo Principal:**
    1. El actor accede a la vista protegida del panel (`dashboard.html`).
    2. El sistema verifica localmente la existencia de una sesión activa.
    3. Se emite una petición `GET /users` hacia el backend.
    4. La API extrae la colección de usuarios desde MySQL y la retorna en formato JSON.
    5. El Frontend renderiza dinámicamente el DOM, poblando la tabla con la información de los usuarios registrados.

### 15.3. Casos de Uso: Infraestructura y Servicios de Nube
#### CU-04: Autenticación Descentralizada en Nodos (SSSD/LDAP)
- **Actor:** Usuario de Red.
- **Flujo Principal:**
    1. El actor intenta iniciar sesión a nivel de sistema operativo en cualquier nodo cliente (ej. `client1` o `client2`).
    2. El servicio PAM del sistema operativo delega la petición al demonio SSSD.
    3. SSSD consulta de forma segura el directorio LDAP central en el nodo maestro (`10.250.1.49`).
    4. Si las credenciales son válidas, se concede el acceso al sistema sin necesidad de que el usuario exista en los archivos locales (`/etc/passwd`).

#### CU-05: Consumo de Almacenamiento Persistente Distribuido (NFS)
- **Actor:** Usuario de Red.
- **Flujo Principal:**
    1. Tras una autenticación exitosa (CU-04), el sistema operativo del cliente solicita acceso a los archivos del usuario.
    2. El cliente NFS monta dinámicamente el directorio remoto `/home/ldap_users` exportado por el servidor maestro.
    3. El actor lee y escribe archivos; los cambios se sincronizan de forma estricta (`sync`) a través de la red privada hacia el almacenamiento centralizado, garantizando la persistencia ante fallos del nodo cliente.

#### CU-06: Envío y Recepción de Correo Electrónico Seguro
- **Actor:** Usuario de Red.
- **Flujo Principal (Envío):**
    1. El actor redacta un correo desde la interfaz web de Roundcube.
    2. El mensaje es inyectado al servidor Postfix a través del puerto de `submission` (587), obligando el uso de cifrado TLS.
    3. Postfix delega el mensaje a Amavisd, el cual ejecuta escaneos antispam (SpamAssassin) y antivirus (ClamAV).
    4. Al resultar limpio, el correo es enrutado hacia su destino final.
    
- **Flujo Secundario (Recepción):**
    1. Dovecot gestiona la entrega del mensaje en formato `Maildir` dentro del directorio del usuario.
    2. El actor accede a Roundcube (vía IMAP) para consultar su buzón actualizado.
