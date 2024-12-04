## Arquitectura

Hemos desarollado una arquitectura con soporte Node-Red, formada por los siguientes sensores y actuadores:sensor de rotura de cristales, sensor de presencia, sensor magnético, botón de pánico y buzzer.
Estos sensores forman parte de un sistema, IoT, de intrusión; que enviará datos a la nube de forma constante. La gestión de datos se hace con Node-Red, pudiendo acceder el cliente fácilmente a los mismos haciendo uso del dashboard asociado.

El sistema desarrollado se estructura en las siguientes capas, que conjuntamente forman y componen la arquitectura que se describe a continuación:
1. Capa de dispositivos físicos IoT (IoT Node Layer)
   Esta capa es la encargada de interactuar con el entorno; recogiendo datos en tiempo real del medio físico: movimiento/presencia, rotura de cristales, forcejeo de puertas y ventanas.
   Es el punto de entrada de datos al sistema; y de ejecución de las órdenes correspondientes.

2. Capa de Gateway
Este dispositivo actúa como un intermediario entre los dispositivos IoT locales y la nube.
Realiza la traducción de protocolos, el filtrado de datos y la agregación de información.
Facilita la conexión de dispositivos que usan tecnologías locales (como Zigbee, LoRa, Wi-Fi) al Internet global.

3. Capa de Comunicación (Internet)
Funciona como el canal de comunicación que conecta los dispositivos locales con la nube.
Asegura que los datos puedan ser transmitidos de manera bidireccional entre los dispositivos IoT y la nube/Internet.

4. Capa de Procesamiento (Node-RED y Computación en la Nube)
Node-RED:
Herramienta de programación visual para integrar flujos de datos entre diferentes dispositivos y servicios.
Actúa como un middleware, conectando sensores, actuadores y sistemas de análisis.
Cloud Computing:
Los datos son procesados, almacenados y analizados en la nube.
Ofrece capacidad para análisis avanzado, gestión de eventos y almacenamiento a largo plazo.

5. Capa de Usuarios
Usuarios:
Representa a los individuos o sistemas que interactúan con la plataforma IoT.
Los usuarios pueden ser operadores, administradores o clientes finales que acceden a los datos o controlan los dispositivos.
Interacción:
Los usuarios reciben notificaciones, toman decisiones o envían comandos a través de interfaces, como aplicaciones móviles o paneles web.


![image](https://github.com/user-attachments/assets/0bd0f7ef-1b74-4268-8265-edc4fac478cf)

