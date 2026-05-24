# Taller: Integración de RabbitMQ con Spring Boot

## Entorno utilizado
- **Sistema Operativo:** Windows
- **IDE:** Visual Studio Code
- **Java:** 17
- **Spring Boot:** 3.2.5
- **RabbitMQ:** 4.3.1
- **Erlang:** 27.3.4.11

---

## 1. Instalación de Erlang

RabbitMQ requiere Erlang para funcionar. Se descargó el instalador desde el repositorio oficial de Erlang/OTP:

**URL de descarga:** `https://www.erlang.org/download.html`

Se descargó el archivo `otp_win64_27.3.4.11.exe` y se instaló como **Administrador** con las opciones por defecto.



---

## 2. Instalación de RabbitMQ

Se descargó el instalador desde la documentación oficial:

**URL:** `https://www.rabbitmq.com/docs/install-windows`

Se descargó `rabbitmq-server-4.3.1.exe` y se instaló como **Administrador**.



---

## 3. Configuración de RabbitMQ

### 3.1 Habilitar el plugin de administración

Se abrió PowerShell como Administrador y se ejecutaron los siguientes comandos:

```powershell
cd "C:\Program Files\RabbitMQ Server\rabbitmq_server-4.3.1\sbin"
.\rabbitmq-plugins.bat enable rabbitmq_management
```

### 3.2 Solución del problema de cookie de Erlang

El CLI de RabbitMQ no podía autenticarse con el servidor por un problema con el cookie de Erlang. Se solucionó copiando el cookie del servidor al directorio del usuario:

```powershell
Copy-Item "C:\Windows\System32\config\systemprofile\.erlang.cookie" "C:\Users\<usuario>\.erlang.cookie" -Force
```

### 3.3 Reiniciar e iniciar RabbitMQ

```powershell
net stop RabbitMQ
net start RabbitMQ
.\rabbitmqctl.bat start_app
```

### 3.4 Verificación del servidor

Se verificó que RabbitMQ estaba corriendo correctamente:

```powershell
.\rabbitmqctl.bat status
```

<!-- CAPTURA 3: Salida del comando rabbitmqctl status mostrando el servidor activo -->

### 3.5 Acceso al panel de administración

Se abrió el navegador en `http://localhost:15672` con las credenciales:
- **Usuario:** guest
- **Contraseña:** guest

<!-- CAPTURA 4: Panel de administración de RabbitMQ en el navegador -->

### 3.6 Crear usuario administrador

Se creó un usuario `admin` con permisos completos:

```powershell
.\rabbitmqctl.bat add_user admin admin
.\rabbitmqctl.bat set_user_tags admin administrator
.\rabbitmqctl.bat set_permissions -p / admin ".*" ".*" ".*"
```

---

## 4. Creación del Proyecto Spring Boot

Se generó el proyecto desde [https://start.spring.io](https://start.spring.io) con la siguiente configuración:

| Campo | Valor |
|-------|-------|
| Project | Maven |
| Language | Java |
| Spring Boot | 3.2.5 |
| Group | tutoriales.rabbitmq.spring |
| Artifact | tutorial-rabbitmq-spring |
| Packaging | Jar |
| Java | 17 |
| Dependency | Spring for RabbitMQ (AMQP) |

<!-- CAPTURA 5: Pantalla de start.spring.io con la configuración del proyecto -->

Se descargó el ZIP, se descomprimió y se abrió en VS Code.

<!-- CAPTURA 6: Proyecto abierto en VS Code mostrando la estructura de archivos -->

---

## 5. Implementación

### 5.1 Estructura del proyecto

```
src/main/java/tutoriales/rabbitmq/spring/tutorial_rabbitmq_spring/
├── TutorialRabbitmqSpringApplication.java
├── RabbitMqConfig.java
└── Receiver.java
```

### 5.2 Clase `Receiver.java`

Esta clase es el **consumidor** de mensajes. Recibe e imprime cada mensaje que llega a la cola.

```java
package tutoriales.rabbitmq.spring.tutorial_rabbitmq_spring;

public class Receiver {

    public static final String RECEIVE_METHOD_NAME = "receiveMessage";

    public void receiveMessage(String message) {
        System.out.println("[Receiver] ha recibido el mensaje \"" + message + '"');
    }
}
```

### 5.3 Clase `RabbitMqConfig.java`

Esta clase configura todos los componentes de RabbitMQ: la cola, el exchange, el binding y el listener.

```java
package tutoriales.rabbitmq.spring.tutorial_rabbitmq_spring;

import org.springframework.amqp.core.Binding;
import org.springframework.amqp.core.BindingBuilder;
import org.springframework.amqp.core.Queue;
import org.springframework.amqp.core.TopicExchange;
import org.springframework.amqp.rabbit.connection.ConnectionFactory;
import org.springframework.amqp.rabbit.listener.SimpleMessageListenerContainer;
import org.springframework.amqp.rabbit.listener.adapter.MessageListenerAdapter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RabbitMqConfig {

    public static final String EXCHANGE_NAME = "exchange_name";
    public static final String ROUTING_KEY = "routing_key";

    private static final String QUEUE_NAME = "queue_name";
    // Nota: Se cambió a true para compatibilidad con RabbitMQ 4.x
    // Las colas no duraderas (false) están deprecadas en versiones modernas
    private static final boolean IS_DURABLE_QUEUE = true;

    @Bean
    Queue queue() {
        return new Queue(QUEUE_NAME, IS_DURABLE_QUEUE);
    }

    @Bean
    TopicExchange exchange() {
        return new TopicExchange(EXCHANGE_NAME);
    }

    @Bean
    Binding binding(Queue queue, TopicExchange exchange) {
        return BindingBuilder.bind(queue).to(exchange).with(ROUTING_KEY);
    }

    @Bean
    SimpleMessageListenerContainer container(ConnectionFactory connectionFactory,
                                             MessageListenerAdapter listenerAdapter) {
        SimpleMessageListenerContainer container = new SimpleMessageListenerContainer();
        container.setConnectionFactory(connectionFactory);
        container.setQueueNames(QUEUE_NAME);
        container.setMessageListener(listenerAdapter);
        return container;
    }

    @Bean
    Receiver receiver() {
        return new Receiver();
    }

    @Bean
    MessageListenerAdapter listenerAdapter(Receiver receiver) {
        return new MessageListenerAdapter(receiver, Receiver.RECEIVE_METHOD_NAME);
    }
}
```

**Descripción de cada Bean:**

| Bean | Función |
|------|---------|
| `queue()` | Crea la cola donde llegan los mensajes |
| `exchange()` | Crea el exchange tipo Topic (enrutador) |
| `binding()` | Conecta la cola al exchange con una routing key |
| `container()` | Define quién escucha la cola |
| `receiver()` | Registra el objeto consumidor |
| `listenerAdapter()` | Le dice a Spring qué método llamar al recibir un mensaje |

### 5.4 Clase `TutorialRabbitmqSpringApplication.java`

Esta clase es el **productor** de mensajes. Al arrancar la aplicación, envía el mensaje `"Hello world!"` al exchange.

```java
package tutoriales.rabbitmq.spring.tutorial_rabbitmq_spring;

import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class TutorialRabbitmqSpringApplication implements CommandLineRunner {

    private static final String MESSAGE = "Hello world!";

    @Autowired
    RabbitTemplate rabbitTemplate;

    public static void main(String[] args) {
        SpringApplication.run(TutorialRabbitmqSpringApplication.class, args);
    }

    @Override
    public void run(String... args) {
        System.out.println("[Application] Enviando el mensaje \"" + MESSAGE + "\"...");
        rabbitTemplate.convertAndSend(
            RabbitMqConfig.EXCHANGE_NAME,
            RabbitMqConfig.ROUTING_KEY,
            MESSAGE
        );
    }
}
```

---

## 6. Configuración de conexión

Se configuró el archivo `src/main/resources/application.properties`:

```properties
spring.application.name=tutorial-rabbitmq-spring
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
spring.rabbitmq.username=admin
spring.rabbitmq.password=admin
spring.rabbitmq.requested-heartbeat=60
spring.rabbitmq.connection-timeout=30000
spring.rabbitmq.virtual-host=/
```

---

## 7. Archivo pom.xml

Se usó Spring Boot 3.2.5 (compatible con RabbitMQ 4.x) en lugar de la versión 4.x que genera start.spring.io por defecto:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.5</version>
        <relativePath/>
    </parent>
    <groupId>tutoriales.rabbitmq.spring</groupId>
    <artifactId>tutorial-rabbitmq-spring</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-amqp</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 8. Ejecución

Con RabbitMQ corriendo, se ejecutó la aplicación desde la terminal de VS Code:

```powershell
mvn spring-boot:run
```

<!-- CAPTURA 7: Terminal de VS Code mostrando el comando mvn spring-boot:run -->

### Resultado obtenido

```
[Application] Enviando el mensaje "Hello world!"...
[Receiver] ha recibido el mensaje "Hello world!"
```

<!-- CAPTURA 8: Terminal mostrando la salida final con los dos mensajes del productor y consumidor -->

---

## 9. Flujo del sistema

```
Productor                  Exchange              Cola              Consumidor
(Application)  ────────►  (exchange_name)  ───► (queue_name) ───► (Receiver)
"Hello world!"             routing_key                            receiveMessage()
```

---

## 10. Problemas encontrados y soluciones

| Problema | Causa | Solución |
|----------|-------|----------|
| `rabbitmq-plugins` no reconocido | PATH de RabbitMQ no configurado | Navegar a la carpeta `sbin` y usar `.\rabbitmq-plugins.bat` |
| Panel `localhost:15672` no carga | Plugin de administración deshabilitado | Ejecutar `.\rabbitmq-plugins.bat enable rabbitmq_management` |
| Error de cookie de Erlang | Cookie diferente entre servidor y CLI | Copiar cookie con `Copy-Item` desde `System32\config\systemprofile` |
| `Connection reset` en la app | Cola no durable deprecada en RabbitMQ 4.x | Cambiar `IS_DURABLE_QUEUE` de `false` a `true` |
| Paquete incorrecto en clases Java | Spring Initializr generó subpaquete diferente | Actualizar `package` en los 3 archivos Java |

---

## 11. Notas sobre compatibilidad

El tutorial original fue escrito para Spring Boot 1.2.6 y RabbitMQ antiguo. Al usar versiones modernas fue necesario:

- Usar **Spring Boot 3.2.5** en lugar de 4.x para compatibilidad con la librería AMQP.
- Cambiar la cola a **durable (`true`)** porque RabbitMQ 4.x deprecó las colas no duraderas (`transient_nonexcl_queues`).
- Crear un usuario `admin` ya que el usuario `guest` tiene restricciones adicionales en versiones nuevas.
