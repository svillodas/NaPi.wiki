# Instalación

Hemos instalado la imagen docker de NodeRed tal y como documentamos en la wiki [utils](https://github.com/svillodas/NaPi/wiki/utils). El flow que utilizamos en nuestro caso es similar al de cloudlet, pero en este caso se utiliza el broker del dispositivo fog siempre que sea posible para reducir la latencia de respuesta. Por seguridad y redundancia remitimos los datos al cloud.
## NodeRed del dispositivo Fog (Raspberry) 

<img width="1026" height="699" alt="Captura de pantalla 2026-01-09 a las 18 16 11" src="https://github.com/user-attachments/assets/7366bd69-1a91-417b-be46-db7d4b064cc2" />

## Dashboard de control del dispositivo Fog (Raspberry)

<img width="1026" height="699" alt="Captura de pantalla 2026-01-09 a las 18 23 46" src="https://github.com/user-attachments/assets/c45e4b76-194f-408f-bf98-584df1663033" />


## Flow del NodeRed de Cloudlet
[Archivo](https://github.com/svillodas/NaPi/blob/main/fog.json)