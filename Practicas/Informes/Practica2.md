# Informe Práctica 2: Escalado de red local (6 hosts) y análisis de tráfico

## 1. Propósito
Ampliación de una red de área local (LAN) mediante la conexión de seis equipos finales (`PC0` a `PC5`) a un mismo conmutador (`Switch0`) dentro de un único dominio de broadcast (`192.168.1.0/24`), verificando el aprendizaje dinámico de múltiples direcciones MAC y analizando paso a paso el comportamiento de las tramas ARP (difusión) e ICMP (unidifusión) en el modo simulación.

---

## 2. Tabla de Direccionamiento

| Dispositivo | Modelo | Interfaz | Dirección IPv4 | Máscara de Subred | Gateway | Puerto Switch |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **PC0** | PC-PT | FastEthernet0 | `192.168.1.10` | `255.255.255.0` | No aplica | Fa0/1 |
| **PC1** | PC-PT | FastEthernet0 | `192.168.1.20` | `255.255.255.0` | No aplica | Fa0/2 |
| **PC2** | PC-PT | FastEthernet0 | `192.168.1.30` | `255.255.255.0` | No aplica | Fa0/3 |
| **PC3** | PC-PT | FastEthernet0 | `192.168.1.40` | `255.255.255.0` | No aplica | Fa0/4 |
| **PC4** | PC-PT | FastEthernet0 | `192.168.1.50` | `255.255.255.0` | No aplica | Fa0/5 |
| **PC5** | PC-PT | FastEthernet0 | `192.168.1.60` | `255.255.255.0` | No aplica | Fa0/6 |
| **Switch0** | 2960-24TT | Fa0/1 – Fa0/6 | No requiere (Capa 2) | No aplica | No aplica | — |

---

## 3. Procedimiento y Desarrollo

### 3.1. Ampliación de la topología y direccionamiento IPv4
1. Partiendo de la infraestructura de la práctica anterior, se añadieron cuatro nuevos equipos finales (`PC2`, `PC3`, `PC4` y `PC5`) al espacio de trabajo.
2. Se conectaron los nuevos hosts a los puertos `Fa0/3`, `Fa0/4`, `Fa0/5` y `Fa0/6` de `Switch0` utilizando cable de cobre directo (*Copper Straight-Through*).
3. Se configuraron las direcciones IPv4 estáticas correspondientes (de `.30` a `.60`) con máscara `255.255.255.0` en cada nuevo equipo, dejando sin configurar el *Default Gateway* al tratarse de tráfico exclusivamente intra-red.

### 3.2. Pruebas de conectividad ICMP entre los nuevos hosts
Desde la línea de comandos de `PC0`, se lanzaron peticiones `ping` hacia `PC2`, `PC3`, `PC4` y `PC5`, confirmando la comunicación exitosa (0% de pérdida de paquetes) en toda la red local.

![Resultados ping PC0-PC2 y PC0-PC3](../Capturas/resultados_ping1.png)

![Resultados ping PC0-PC4 y PC0-PC5](../Capturas/resultados_ping_2.png)

### 3.3. Verificación de la tabla de direcciones MAC ampliada
Tras generar tráfico entre todos los equipos, se accedió a la CLI de `Switch0` para verificar que el conmutador había aprendido y mapeado dinámicamente las seis direcciones MAC físicas asociadas a los puertos `Fa0/1` hasta `Fa0/6`.

![Tabla direcciones MAC del switch](../Capturas/tabla_dir_mac_2.png)

### 3.4. Análisis de captura de paquetes (Modo Simulación)
Se activó el modo **Simulation** filtrando únicamente los protocolos **ARP** e **ICMP**, y se envió una unidad de datos de protocolo simple (*Simple PDU*) desde `PC0` hacia `PC5`. El flujo observado fue el siguiente:

1. **Resolución ARP (*Broadcast*):** Al desconocer la dirección física de `PC5`, `PC0` genera una petición ARP que llega a `Switch0`. El switch inunda (*flood*) la trama reenviándola por todos los puertos activos excepto por el de origen (`Fa0/1`).
2. **Respuesta ARP (*Unicast*):** `PC1`, `PC2`, `PC3` y `PC4` descartan el paquete al no coincidir la IP destino. `PC5` reconoce su dirección IP y devuelve una respuesta ARP con su dirección MAC hacia `Switch0`, el cual aprende el puerto `Fa0/6` y reenvía la respuesta únicamente a `PC0`.
3. **Tráfico ICMP (*Unicast*):** Una vez conocida la MAC destino, `PC0` envía la solicitud de eco ICMP. `Switch0` consulta su tabla CAM y conmuta la trama directamente al puerto `Fa0/6` sin saturar al resto de equipos. Finalmente, `PC5` responde con el eco ICMP siguiendo la ruta inversa hacia `PC0`.

![Flujo de paquetes ARP e ICMP en modo simulación](../Capturas/flujo_paquetes.png)

---

## 4. Comandos Utilizados

* **`ping <dirección_IP>`** *(Ejecutado en PC)*: Envía paquetes de solicitud de eco ICMP (*Echo Request*) hacia la dirección IPv4 especificada y espera una respuesta (*Echo Reply*), permitiendo verificar la conectividad de red extremo a extremo y la latencia.
* **`show mac address-table`** *(Ejecutado en Switch Cisco IOS)*: Muestra la tabla de conmutación (CAM) del switch, verificando que las 6 direcciones MAC de los hosts han sido registradas dinámicamente (`DYNAMIC`) junto a sus puertos físicos asignados (`Fa0/1` a `Fa0/6`).

---

## 5. Conceptos Teóricos

* **Protocolo ICMP (*Internet Control Message Protocol*):** Protocolo de control de la capa de red (Capa 3 del modelo OSI) utilizado para diagnosticar el estado de la comunicación, medir tiempos de respuesta (mediante herramientas como `ping`) y notificar errores en la entrega de paquetes IP (como destino inalcanzable o tiempo excedido).
* **Diferencia entre Broadcast y Unicast:**
  * **Broadcast (Difusión):** Trama o paquete enviado desde un nodo hacia **todos** los dispositivos pertenecientes al mismo dominio de broadcast (excepto el puerto emisor). En Capa 2 utiliza la dirección MAC destino `FF:FF:FF:FF:FF:FF`.
  * **Unicast (Unidifusión):** Comunicación punto a punto entre **un único emisor y un único destinatario** identificado de forma inequívoca por su dirección MAC e IP específicas, permitiendo al switch conmutar el tráfico exclusivamente por el puerto de destino.