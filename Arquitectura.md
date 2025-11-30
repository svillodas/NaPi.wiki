# Arquitectura cloud de la solución

<img width="781" height="617" alt="napi drawio" src="https://github.com/user-attachments/assets/b46acc4d-e343-4cd8-bd76-d97897bbf508" />

A arquitectura do sistema de detección de caídas baséase nun modelo simple de tres capas: nodos IoT, comunicación WiFi e servizos en cloud.

## 1. Nodos IoT

Cada nodo está formado por un ESP32 que integra todos os sensores e actuadores necesarios:

Sensores: botón de pánico, sensor de pulso, sensor PIR e acelerómetro.

Actuadores: buzzer e LED de 3W.

O ESP32 realiza as funcións de lectura dos sensores, detección de caída, activación local das alertas e envío de datos ao cloud mediante WiFi. Non se require unha gateway adicional, xa que o nodo se conecta directamente ao router.

## 2. Comunicación

Os nodos IoT comunícanse co router WiFi doméstico, que proporciona acceso á Internet de forma transparente. A arquitectura permite conectar dun a varios nodos (1..N) sen cambios no sistema.

## 3. Cloud

A capa cloud recibe os datos dos nodos, almacénaos, xestiona alertas e ofrece acceso ás aplicacións de usuario. Aquí procédese ao rexistro de eventos, análise básica e envío de notificacións a familiares ou coidadores.

## 4. Aplicacións de Usuario

As aplicacións móbiles ou web permiten visualizar o estado do usuario e recibir avisos en tempo real cando se produce unha caída ou se pulsa o botón de pánico.