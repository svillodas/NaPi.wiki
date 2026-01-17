# Instalación

Hemos instalado la imagen docker de NodeRed tal y como documentamos en la wiki [utils](https://github.com/svillodas/NaPi/wiki/utils). El flow que utilizamos en nuestro caso es similar al de cloudlet, pero en este caso se utiliza el broker del dispositivo fog siempre que sea posible para reducir la latencia de respuesta. 
## NodeRed del dispositivo Fog (Raspberry) 

<img width="1024" height="765" alt="Captura de pantalla 2026-01-09 a las 19 30 22" src="https://github.com/user-attachments/assets/2cb9da47-c01c-4ecb-ba77-e7de2917a58a" />


## Dashboard de control del dispositivo Fog (Raspberry)

<img width="1024" height="699" alt="Captura de pantalla 2026-01-09 a las 18 27 38" src="https://github.com/user-attachments/assets/f440f6ca-1b0b-4b43-902b-34350bbb0692" />


## Flow del NodeRed del dispositivo Fog
[Archivo](https://github.com/svillodas/NaPi/blob/main/fog.json)

## Estrategia de reconexión

Para garantizar la redundancia, los dispositivos establecen una conexión prioritaria con el nodo Fog. En caso de fallo o pérdida de conexión, el sistema realiza una conmutación automática (failover) hacia el Cloudlet.

Ambas capas se mantienen sincronizadas para asegurar la integridad de la comunicación: los mensajes pueden transitar por cualquiera de los dos canales activos, garantizando así la entrega de información a los dispositivos y asegurando una alta disponibilidad. Finalmente, tanto el Cloudlet como el nodo Fog replican sus datos hacia el Cloud central para asegurar la persistencia y el histórico de la información.

<img width="577" height="438" alt="Captura de pantalla 2026-01-17 a las 12 16 06" src="https://github.com/user-attachments/assets/37d1bb54-53e8-4c62-9abc-c52f54d5a017" />
