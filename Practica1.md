# Informe Práctica 1: Interconexión de dos hosts mediante un Switch

## 1. Propósito
Creación y verificación de una red de área local (LAN) básica con dos equipos finales (`PC0` y `PC1`) interconectados a través de un conmutador de Capa 2 (`Switch0`), comprobando la conectividad IPv4 y el aprendizaje dinámico de direcciones físicas (MAC).

---

## 2. Tabla de Direccionamiento

| Dispositivo | Modelo | Interfaz | Dirección IPv4 | Máscara de Subred | Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC0** | PC-PT | FastEthernet0 | `192.168.1.10` | `255.255.255.0` | No aplica |
| **PC1** | PC-PT | FastEthernet0 | `192.168.1.20` | `255.255.255.0` | No aplica |
| **Switch0** | 2960-24TT | Fa0/1, Fa0/2 | No requiere (Capa 2) | No aplica | No aplica |

---

## 3. Procedimiento y Desarrollo

### 3.1. Montaje de la topología y cableado
1. Se añadieron al espacio de trabajo dos equipos finales (`PC0` y `PC1`) y un conmutador (`Switch0`).
2. Se interconectaron ambos equipos al switch mediante cable de cobre directo (*Copper Straight-Through*) en los puertos `Fa0/1` y `Fa0/2`, respectivamente, al tratarse de dispositivos de distintas capas del modelo OSI.

![Topología pequeña LAN](Capturas/Topografía pequeña LAN.png)

### 3.2. Configuración de direcciones IPv4 estáticas
Se configuró manualmente el direccionamiento IPv4 estático y la máscara de subred correspondiente en ambos equipos dentro de la red `192.168.1.0/24`. No se definió *Default Gateway* al tratarse de una comunicación exclusivamente local dentro de la misma subred.

![Configuración de dirección IP estática para PC0](Capturas/Config ip static y subnet mask.png)

### 3.3. Prueba de conectividad (Ping) e inspección de la tabla ARP
Desde la terminal de `PC0`, se verificó la conectividad de capa de red hacia `PC1` mediante el envío de paquetes ICMP y se consultó la resolución de direcciones físicas almacenada en caché.

![Resultado ping PC0 a PC1 y tabla ARP](Capturas/Resultado ping PC0 a PC1 y tabla ARP.png)

### 3.4. Inspección de la tabla de direcciones MAC del Switch
A través de la interfaz de línea de comandos (CLI) de `Switch0`, se comprobó el registro dinámico de las direcciones MAC de ambos equipos asociadas a sus respectivos puertos físicos.

![Tabla direcciones MAC switch](Capturas/Tabla direcciones MAC switch.png)

---

## 4. Comandos Utilizados

* **`ping <dirección_IP>`** *(Ejecutado en PC)*: Envía paquetes de solicitud de eco mediante el protocolo ICMP (*Internet Control Message Protocol*) hacia un host destino para verificar si existe conectividad de red, medir el tiempo de respuesta (latencia) y comprobar si hay pérdida de paquetes.
* **`arp -a`** *(Ejecutado en PC)*: Muestra y permite consultar el contenido actual de la tabla o caché ARP del sistema operativo, listando las correspondencias dinámicas entre direcciones IPv4 y direcciones físicas MAC conocidas en la red local.
* **`show mac address-table`** *(Ejecutado en Switch Cisco IOS)*: Muestra la tabla de conmutación (CAM) del switch, indicando qué direcciones MAC ha aprendido, a qué VLAN pertenecen, si fueron registradas de forma dinámica (`DYNAMIC`) o estática, y por qué puerto físico (`FastEthernet`) son accesibles.

---

## 5. Conceptos Teóricos

* **Protocolo ARP (*Address Resolution Protocol*):** Protocolo de comunicaciones responsable de averiguar la dirección física (MAC) asociada a una dirección lógica (IPv4) dentro de una misma red local (LAN) mediante mensajes de difusión (*broadcast*).
* **Tabla ARP (Caché ARP):** Estructura en memoria donde los dispositivos almacenan temporalmente las asociaciones entre direcciones IP y MAC ya resueltas. Esto optimiza el rendimiento de la red al evitar emitir peticiones ARP repetitivas antes de cada envío.
* **Aprendizaje dinámico en un Switch:** Al encenderse, la tabla MAC del switch está vacía. Cuando recibe una trama procedente de `PC0` por el puerto `Fa0/1`, lee la dirección MAC de origen de la cabecera de Capa 2 y la registra asociada a dicho puerto. Al recibir la respuesta de `PC1` por `Fa0/2`, repite el proceso, construyendo su tabla de reenvío de forma autónoma sin intervención manual.