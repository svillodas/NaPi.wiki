# Instalación

Hemos instalado la imagen docker de NodeRed tal y como documentamos en la wiki [utils](https://github.com/svillodas/NaPi/wiki/utils). El flow que utilizamos en nuestro caso es similar al de cloudlet, pero en este caso se utiliza el broker del dispositivo fog siempre que sea posible para reducir la latencia de respuesta. Por seguridad y redundancia remitimos los datos al cloud.
## NodeRed del dispositivo Fog (Raspberry) 

<img width="1024" height="699" alt="Captura de pantalla 2026-01-09 a las 18 27 20" src="https://github.com/user-attachments/assets/2392fe30-d8b3-4e63-90e0-1178cfa988d9" />


## Dashboard de control del dispositivo Fog (Raspberry)

<img width="1024" height="699" alt="Captura de pantalla 2026-01-09 a las 18 27 38" src="https://github.com/user-attachments/assets/f440f6ca-1b0b-4b43-902b-34350bbb0692" />


## Flow del NodeRed de Cloudlet
[Archivo](https://github.com/svillodas/NaPi/blob/main/fog.json)