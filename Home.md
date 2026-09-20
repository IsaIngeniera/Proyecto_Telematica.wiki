# Plataforma Distribuida de Telemetría y Gestión de Infraestructura Inteligente

¡Bienvenido a la Wiki oficial del proyecto de Telemática! 

## Descripción General del Proyecto

Este sistema surge de la necesidad de una organización encargada de administrar infraestructura inteligente, la cual requiere una plataforma capaz de monitorear instalaciones distribuidas geográficamente en tiempo real. Para dar solución a esta necesidad, el sistema se estructura en torno a tres actores principales que interactúan entre sí:

* **Servidor Central:** Es el núcleo del sistema. Se encarga de recibir y procesar las mediciones de los dispositivos, atender múltiples clientes simultáneamente, identificar equipos y detectar valores anómalos. A partir de esto, genera alertas, responde consultas de los operadores y garantiza la continuidad del servicio gestionando desconexiones y errores sin interrupciones abruptas.
* **Nodos de Telemetría:** Un conjunto de cinco o más dispositivos IoT simulados que operan de manera simultánea. Cada nodo cuenta con un identificador único, localiza al servidor central mediante resolución DNS y reporta periódicamente variables como temperatura, humedad, consumo energético, vibración y estado operativo, siendo capaz de manejar errores de comunicación sin detener su funcionamiento.
* **Cliente Operador:** Es el responsable de la interacción humana con el sistema a través de una interfaz gráfica sencilla e intuitiva. Permite consultar los nodos activos, visualizar las últimas mediciones, revisar la información de un dispositivo específico, consultar las alertas generadas y verificar el estado general de la plataforma.

La comunicación entre estos tres actores se implementa mediante un **protocolo de aplicación diseñado desde cero** y específico para este sistema. Este protocolo define el formato de los mensajes, los intercambios permitidos y las respuestas esperadas, garantizando una transmisión de información clara, ordenada y confiable.

## Integrantes del Equipo

Este proyecto fue desarrollado para la materia *Internet Arquitectura y Protocolos* de la Universidad EAFIT por:

* Yan Frank Ríos López
* Isabella Cadavid Posada
* Isabella Ocampo Sánchez
* Wendy Vanessa Atehortua Chaverra

## Navegación de la Wiki

Explora las siguientes secciones para conocer los detalles técnicos y de implementación del sistema:

* [[Protocolo de Aplicación]]: Documentación detallada del protocolo de aplicación propio basado en texto. Incluye la estructura de los mensajes, los comandos disponibles, el formato de las respuestas esperadas y los códigos de error.
* [[Recursos]]: Material complementario, archivos de configuración, referencias y guías adicionales utilizadas a lo largo del desarrollo y despliegue del proyecto.