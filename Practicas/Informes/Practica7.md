# Informe Práctica 7: Configuración de Enrutamiento Estático

## 1. Propósito
Diseño, configuración y verificación de una infraestructura de red compuesta por tres subredes diferenciadas (`192.168.1.0/24`, `10.0.0.0/30` y `192.168.2.0/24`) interconectadas mediante dos enrutadores (`R1` y `R2`), implementando rutas estáticas bidireccionales mediante el comando `ip route` en Cisco IOS para garantizar la comunicación extremo a extremo entre redes remotas no conectadas directamente.

---

## 2. Tabla de Direccionamiento

| Dispositivo | Modelo | Interfaz | Dirección IPv4 | Máscara de Subred | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | 2911 | GigabitEthernet0/0 | `192.168.1.1` | `255.255.255.0` | No aplica |
| **R1** | 2911 | GigabitEthernet0/1 | `10.0.0.1` | `255.255.255.252` | No aplica |
| **R2** | 2911 | GigabitEthernet0/1 | `10.0.0.2` | `255.255.255.252` | No aplica |
| **R2** | 2911 | GigabitEthernet0/0 | `192.168.2.1` | `255.255.255.0` | No aplica |
| **Switch0** | 2960-24TT | Gi0/1, Fa0/1 | No requiere (Capa 2) | No aplica | No aplica |
| **Switch1** | 2960-24TT | Gi0/1, Fa0/1 | No requiere (Capa 2) | No aplica | No aplica |
| **PC0** | PC-PT | FastEthernet0 | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` |
| **PC1** | PC-PT | FastEthernet0 | `192.168.2.10` | `255.255.255.0` | `192.168.2.1` |

---

## 3. Procedimiento y Desarrollo

### 3.1. Montaje físico y direccionamiento de los equipos finales
1. Se desplegó la topología compuesta por dos equipos finales (`PC0` y `PC1`), dos conmutadores (`Switch0` y `Switch1`) y dos routers (`R1` y `R2`), interconectados mediante cable de cobre directo (*Copper Straight-Through*).
2. Se configuró el direccionamiento IPv4 estático en `PC0` (`192.168.1.10/24`) y `PC1` (`192.168.2.10/24`), asignando a cada uno la dirección IP de la interfaz LAN de su router local como **Default Gateway**.

![Topología de dos routers con enlace WAN y dos redes LAN](../Capturas/topologia_p7.png)

### 3.2. Configuración de interfaces y rutas estáticas en `R1` y `R2`
1. En **R1**, se configuraron y activaron (`no shutdown`) las interfaces `Gi0/0` (LAN izquierda) y `Gi0/1` (enlace punto a punto con máscara `/30`), añadiendo posteriormente la ruta estática hacia la red remota `192.168.2.0/24` a través del siguiente salto `10.0.0.2`.
2. En **R2**, se configuraron y activaron las interfaces `Gi0/0` (LAN derecha) y `Gi0/1` (enlace punto a punto), añadiendo la ruta estática de retorno hacia `192.168.1.0/24` apuntando a `10.0.0.1`.
3. Se guardaron ambas configuraciones en la memoria no volátil (`copy running-config startup-config`).

![Configuración CLI de interfaces y rutas estáticas en R1](../Capturas/config_int_r1.png)

### 3.3. Inspección de tablas de enrutamiento
Se ejecutó el comando `show ip route` en ambos routers para verificar la presencia de las dos redes directamente conectadas (identificadas con el código **`C`**) junto con la nueva ruta estática aprendida manualmente (identificada con el código **`S`**).

![Tablas de enrutamiento mostrando rutas conectadas (C) y estáticas (S)](../Capturas/tabla_enr_r1.png)

### 3.4. Verificación de ruta (`tracert`) y conectividad ICMP (`ping`)
1. Desde la línea de comandos de `PC0`, se ejecutó `tracert 192.168.2.10`, comprobando los tres saltos exactos del trayecto: `192.168.1.1` → `10.0.0.2` → `192.168.2.10`.
2. Se lanzó un `ping 192.168.2.10` desde `PC0`, confirmando la comunicación bidireccional exitosa sin pérdida de paquetes.

![Resultado de tracert y ping extremo a extremo entre PC0 y PC1](../Capturas/tracert_ping_pc0.png)

---

## 4. Comandos Utilizados

* **`ip route <red_destino> <máscara_destino> <ip_siguiente_salto>`** *(Cisco IOS - Configuración Global)*: Define manualmente una ruta estática en la tabla de enrutamiento indicando qué interfaz o dirección IP del router vecino debe utilizarse para alcanzar una subred remota.
* **`show ip route`** *(Cisco IOS - Modo Privilegiado)*: Muestra la tabla de enrutamiento IPv4 completa del router, diferenciando mediante códigos el origen de cada ruta (`C` para redes directamente conectadas, `L` para direcciones locales de interfaz y `S` para rutas estáticas).
* **`tracert <dirección_IP>`** *(Ejecutado en PC)*: Herramienta de diagnóstico que rastrea y muestra cada uno de los saltos (routers intermedios) que atraviesa un paquete IP hasta alcanzar el host destino.
* **`ping <dirección_IP>`** *(Ejecutado en PC)*: Verifica la conectividad de capa de red y el correcto enrutamiento bidireccional entre dos equipos situados en subredes separadas por múltiples routers.

---

## 5. Conceptos Teóricos

* **Enrutamiento Estático:** Método de configuración manual de las tablas de enrutamiento por parte del administrador de red. Ofrece máxima previsibilidad, bajo consumo de CPU/ancho de banda y alta seguridad en redes pequeñas o enlaces punto a punto, aunque no se adapta automáticamente ante caídas de enlaces ni escala bien en topologías grandes.
* **Subred `/30` (`255.255.255.252`) en enlaces entre routers:** Máscara de subred optimizada para conexiones punto a punto entre dos enrutadores, ya que proporciona exactamente 4 direcciones IP totales: 1 dirección de red, 1 dirección de broadcast y **2 direcciones útiles para hosts** (una para cada extremo del enlace), evitando el desperdicio de direccionamiento IPv4.
* **Bidireccionalidad del enrutamiento:** Para que exista comunicación efectiva entre dos redes remotas, **todos los routers intermedios** deben conocer tanto la ruta de ida hacia el destino como la ruta de vuelta hacia el origen. Si falta la ruta de retorno en el router destino, los paquetes llegarán al equipo final pero las respuestas serán descartadas en el camino de vuelta.