# Práctica 3: Sistema de Logging Distribuido con RabbitMQ (Patrón Topics) 🐇📝
Este repositorio contiene la implementación de la Práctica 3 de Sistemas Distribuidos (integrada con la API de IS2). El proyecto añade un sistema de registro de eventos (logs) asíncrono y distribuido utilizando el bróker de mensajería RabbitMQ.

## 🌟 Mejora del Proyecto Final Integrada: 
En lugar de utilizar un patrón de difusión simple (Fanout), este proyecto implementa un enrutamiento avanzado mediante Topics. Esto permite clasificar los logs por su nivel de severidad y que los visores se suscriban únicamente a los mensajes que les interesan.

## 📌 Descripción del Proyecto
El sistema está diseñado para desacoplar la generación de logs de su visualización, mejorando el rendimiento de la API y permitiendo la monitorización remota.

Publicador (API): Intercepta los logs generados por el sistema (Entity Framework, controladores, etc.) y los publica en un Exchange de RabbitMQ enviando el nivel del log como RoutingKey (ej: information, error, critical).

Suscriptor (Log Viewer): Una aplicación de consola corporativa e interactiva que genera su propia cola efímera (temporal y exclusiva) y se enlaza al exchange mediante un topic específico introducido por el usuario.

## ✨ Características Principales
  * 🎯 **Enrutamiento por Topics (Topic Exchange):**

Soporta filtrado de mensajes. Puedes lanzar un visor que escuche solo errores (error), solo información (information), o todo el tráfico (#).

  * 🖥️ **Visor de Logs Visualmente Avanzado:**

Formateo de consola enriquecido con colores e iconos según el nivel de severidad (💀 Critical, ❌ Error, ⚠️ Warning, ℹ️ Info, 🐛 Debug).

Cajas de diseño especial para mostrar las trazas de las excepciones (Stack Traces) de forma limpia.

Resaltado automático de consultas SQL en los mensajes de log.

 * ⚡ **Colas Efímeras:**

Cada visor que se ejecuta crea automáticamente una cola temporal única. Si el visor se cierra, la cola se destruye, evitando que los mensajes se acumulen infinitamente en RabbitMQ consumiendo memoria.

 * 🛡️ **Tolerancia a Fallos:**

Validación de conexión y aviso crítico visual si el bróker de RabbitMQ no está disponible.

## 🏗️ Arquitectura
  * **`AppForSEII2526.API (Productor)`:** Configurada con un proveedor de Logger personalizado (RabbitMQLoggerProvider).

Serializa los eventos a formato JSON y los publica en el exchange logs.

  * **`LogViewer (Consumidor)`:**

Aplicación de consola independiente.

Deserializa los mensajes JSON recibidos y los imprime formateados en tiempo real.

  * **`RabbitMQ (Bróker)`:**

Actúa como intermediario, recibiendo los mensajes y dirigiéndolos a las colas correspondientes basándose en las reglas de los Topics.

## 🛠️ Tecnologías Utilizadas
  * **Lenguaje: C# / .NET (SDK compatible)**

  * **Librerías: RabbitMQ.Client**

  * **Mensajería: RabbitMQ (Desplegado vía Docker)**

  * **Formatos de datos: JSON (System.Text.Json)**
