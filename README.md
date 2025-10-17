# Publish-Subscribe-Redis

## Descripción
Este proyecto es una aplicación de ejemplo que implementa el patrón **Publish/Subscribe** usando **Redis** como message broker y el framework **Spring Boot**. Permite demostrar cómo varios listeners pueden recibir mensajes publicados en un canal específico, facilitando la comunicación asíncrona y desacoplada entre componentes.

## Arquitectura
La arquitectura sigue el patrón clásico de **Pub/Sub**:

- **Productor (Producer):** Publica mensajes en un canal de Redis.
- **Broker (Redis):** Recibe los mensajes y los distribuye a todos los listeners suscritos al canal.
- **Listeners (Receivers):** Se suscriben al canal y procesan los mensajes recibidos.

```
+-----------+         +-----------+         +-----------+
| Producer  |<------->|  Redis    |<------->| Listener  |
+-----------+         +-----------+         +-----------+
```

- El productor envía mensajes a un canal llamado `PSChannel`.
- Redis distribuye cada mensaje a todos los listeners registrados en ese canal.
- Cada listener procesa el mensaje de forma independiente.

## ¿Para qué sirve?
- Permite desacoplar la lógica de producción y consumo de mensajes.
- Facilita la escalabilidad y la comunicación asíncrona entre servicios o componentes.
- Es útil en sistemas distribuidos, microservicios, notificaciones en tiempo real, etc.

## ¿Cómo se hizo?
1. **Creación del proyecto:**
   - Se generó un proyecto Maven con el arquetipo `maven-archetype-quickstart`.
2. **Dependencias:**
   - Se añadieron las dependencias de `spring-boot-starter-data-redis` y `javax.inject` en el `pom.xml`.
3. **Configuración de Redis:**
   - Se creó una clase de configuración (`PSRedisConnectionConfiguration`) para definir la conexión a Redis usando propiedades externas.
   - El archivo `application.properties` define el host y puerto de Redis.
4. **Contenedor de Listeners:**
   - Se implementó `PSRedisListenerContainer` para gestionar los listeners de Redis.
5. **Template de Redis:**
   - Se creó `PSRedisTemplate` para facilitar el envío de mensajes tipo String.
6. **Receivers:**
   - Se implementó la clase `Receiver` que recibe y procesa los mensajes del canal.
7. **Productor:**
   - La clase `Producer` registra varios listeners y publica mensajes en el canal `PSChannel`.

## Ejecución
1. **Levantar una instancia de Redis (por ejemplo, usando Docker):**
   ```sh
   docker run --name some-redis -p 45000:6379 -d redis
   ```
2. **Ejecutar la aplicación:**
   ```sh
   mvn spring-boot:run
   ```

## Uso en entornos reales

En un entorno de producción, la aplicación se ejecuta como un servicio que permanece activo y escucha continuamente los eventos publicados en Redis:

- Los listeners (receptores) están registrados y el contenedor de mensajes mantiene la conexión abierta, esperando nuevos mensajes en el canal.
- El productor puede ser cualquier otro servicio o componente que publique mensajes en el canal cuando ocurran eventos relevantes.
- La aplicación no finaliza automáticamente, sino que sigue corriendo indefinidamente, procesando cada mensaje que llega.
- Es ideal para sistemas de notificaciones, procesamiento de eventos en tiempo real, microservicios y arquitecturas desacopladas.

De esta forma, el sistema es reactivo y asíncrono, permitiendo manejar eventos en tiempo real de manera eficiente y escalable.

## Estructura del proyecto
```
Publish-Subscribe-Redis/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/co/edu/escuelaing/arsw/
│   │   │   ├── PSRedisPrimerAppStarter.java
│   │   │   ├── connection/
│   │   │   │   ├── PSRedisConnectionConfiguration.java
│   │   │   │   ├── PSRedisListenerContainer.java
│   │   │   │   ├── PSRedisTemplate.java
│   │   │   ├── producer/Producer.java
│   │   │   ├── receiver/Receiver.java
│   │   ├── resources/application.properties
│   ├── test/
│       └── ...
```

## Tutorial

[Publish-Subscribe-Redis](/Publish-Subscribe-Redis/Spring-%20PublishSubscribe-REDIS.pdf)