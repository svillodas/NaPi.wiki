

<img width="818" height="504" alt="Captura de pantalla 2025-11-30 a las 18 33 31" src="https://github.com/user-attachments/assets/b43d19fd-8678-4689-9a0f-f3b52e907d53" />

Para validar o funcionamento do sistema antes de despregalo nos dispositivos físicos, realizouse unha simulación completa empregando Node-RED. Esta plataforma permitiu reproducir o comportamento dos sensores, procesar os datos como o faría o ESP32 e verificar a lóxica de detección de alarmas.

A proba estruturouse da seguinte maneira:

1. Simulación de sensores

Creouse unha función denominada “Simulador sensores”, que xera periodicamente valores ficticios equivalentes aos enviados polos sensores reais:

Lecturas do pulsómetro

Valores do acelerómetro

Estado do sensor PIR

Pulsación do botón de pánico

Temperatura ambiente (para completar a proba con Openweather)

Os datos publícanse por MQTT para simular a comunicación.

2. Recepción dos datos en Node-RED

A través do nodo “MUIoT-NaPi-Group3”, configurouse a conexión MQTT para recibir as mensaxes simuladas. Cada tipo de dato entrante dividiuse en nodos independentes:

Pulsómetro

Acelerómetro

Movemento na sala

Botón de pánico

Temperatura ambiente

Cada fluxo incluíu nodos de debug, que permitiron visualizar en tempo real os valores recibidos e confirmar que a comunicación era correcta.

3. Lóxica de detección da alarma

Os datos simulados alimentan unha función chamada “Detección alarma”, encargada de aplicar as mesmas regras que se usarán no dispositivo real:

Caída detectada polo acelerómetro

Ausencia de movemento tras o impacto

Falta de pulso ou pulso anómalo

Pulsación manual do botón de pánico

Se se cumpre algún destes criterios, a función activa o estado de alarma.
Finalmente, un nodo de saída representa a mensaxe “Alarma activada”.

4. Validación da solución

Grazas a esta montaxe puidéronse comprobar:

A correcta transmisión dos datos.

O procesamento da lóxica de detección.

O comportamento das alertas.

A integración co broker MQTT.

Este método permitiu garantir que o deseño era funcional antes de integralo nos sensores e no ESP32 físicos e visualizalos coa ferramenta de dashboard

<img width="730" height="639" alt="Captura de pantalla 2025-11-30 a las 18 32 39" src="https://github.com/user-attachments/assets/4b3a488e-d7cb-4de5-9a11-5c49aa7e23f1" />


