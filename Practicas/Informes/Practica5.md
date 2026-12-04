# Informe Práctica 5: Configuración de un Servidor DHCP

## 1. Propósito
Implementación y verificación del servicio de configuración dinámica de hosts (**DHCP**) sobre una red de área local (`192.168.1.0/24`), configurando un servidor dedicado (`Server0`) con direccionamiento estático y un ámbito (*pool*) de concesiones para asignar automáticamente direcciones IPv4, máscaras de subred, puerta de enlace predeterminada y servidor DNS a tres equipos clientes (`PC0`, `PC1` y `PC2`).

---

## 2. Tabla de Direccionamiento

| Dispositivo | Modelo | Interfaz | Modo IP | Dirección IPv4 | Máscara de Subred | Default Gateway | DNS Server |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Server0** | Server-PT | FastEthernet0 | Estática | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` | No aplica |
| **Switch0** | 2960-24TT | Fa0/1 – Fa0/4 | Capa 2 | No requiere | No aplica | No aplica | No aplica |
| **PC0** | PC-PT | FastEthernet0 | **DHCP** | `192.168.1.10` *(dinámica)* | `255.255.255.0` | `192.168.1.1` | `8.8.8.8` |
| **PC1** | PC-PT | FastEthernet0 | **DHCP** | `192.168.1.11` *(dinámica)* | `255.255.255.0` | `192.168.1.1` | `8.8.8.8` |
| **PC2** | PC-PT | FastEthernet0 | **DHCP** | `192.168.1.12` *(dinámica)* | `255.255.255.0` | `192.168.1.1` | `8.8.8.8` |

---

## 3. Procedimiento y Desarrollo

### 3.1. Montaje físico y direccionamiento estático del Servidor
1. Se desplegó la topología compuesta por un servidor (`Server0`), un conmutador (`Switch0`) y tres equipos clientes (`PC0`, `PC1` y `PC2`), conectados mediante cable de cobre directo (*Copper Straight-Through*) a los puertos `Fa0/1` hasta `Fa0/4`.
2. Se configuró manualmente una dirección IPv4 estática en `Server0` (`192.168.1.2/24`), requisito indispensable para que un servidor de infraestructura mantenga una ubicación fija y accesible en la red.

![Topología de red](../Capturas/topologia_p5.png)
![Configuración estática del servidor DHCP](../Capturas/config_ip_server.png)

### 3.2. Configuración del ámbito (Pool) del servicio DHCP
Dentro de la pestaña **Services → DHCP** de `Server0`, se habilitó el servicio (`On`) y se definió el conjunto de parámetros de red (`serverPool`) a distribuir entre los clientes:
* **Default Gateway:** `192.168.1.1`
* **DNS Server:** `8.8.8.8`
* **Dirección IP inicial (*Start IP Address*):** `192.168.1.10` (reservando el rango `.1` – `.9` para servidores y equipos de red).
* **Máscara de subred:** `255.255.255.0`
* **Número máximo de usuarios:** `50`

![Configuración del servicio y pool DHCP en Server0](../Capturas/config_serv_dhcp.png)

### 3.3. Solicitud de configuración automática en los clientes
En los equipos `PC0`, `PC1` y `PC2`, se cambió el modo de configuración de red de *Static* a **DHCP**, obteniendo confirmación inmediata (`DHCP request successful`) junto con la asignación correlativa de direcciones IPv4 (`192.168.1.10`, `.11` y `.12`) y el resto de parámetros configurados en el servidor.

![Obtención automática de parámetros IPv4 mediante DHCP en los clientes](../Capturas/config_ip_pc0_dhcp.png)

### 3.4. Verificación en consola, renovación de concesión y conectividad
1. Se ejecutó `ipconfig /all` en `PC0` para auditar todos los parámetros recibidos, verificando tanto la dirección del servidor DHCP concesionario (`192.168.1.2`) como el DNS y la puerta de enlace.
2. Se realizaron pruebas de liberación (`ipconfig /release`) y renovación (`ipconfig /renew`) de la concesión, comprobando posteriormente la conectividad ICMP (`ping`) entre los clientes configurados dinámicamente.

![Pruebas de ping](../Capturas/ping_pc0_pc1ypc_2_dhcp.png)
![Renovación de IP](../Capturas/renew_pc0.png)

---

## 4. Comandos Utilizados

* **`ipconfig /all`** *(Ejecutado en PC)*: Muestra la configuración completa de los adaptadores de red del equipo, incluyendo si DHCP está habilitado, la dirección IPv4 asignada, la máscara, la puerta de enlace, el servidor DNS y la IP del servidor DHCP que otorgó la concesión.
* **`ipconfig /release`** *(Ejecutado en PC)*: Libera la dirección IPv4 dinámica actual asignada por el servidor DHCP, dejando la interfaz sin direccionamiento (`0.0.0.0`) hasta que se solicite una nueva concesión.
* **`ipconfig /renew`** *(Ejecutado en PC)*: Fuerza al cliente DHCP a iniciar un nuevo proceso de negociación con el servidor para solicitar o renovar una dirección IPv4 y sus parámetros asociados.
* **`ping <dirección_IP>`** *(Ejecutado en PC)*: Comprueba la conectividad de capa de red entre los equipos clientes tras recibir sus direcciones de forma dinámica.

---

## 5. Conceptos Teóricos

* **Protocolo DHCP (*Dynamic Host Configuration Protocol*):** Protocolo de red cliente-servidor (opera sobre UDP en los puertos **67** para el servidor y **68** para el cliente) que automatiza la asignación centralizada de direcciones IP y parámetros de configuración de red, evitando conflictos de IP duplicadas y reduciendo la carga administrativa.
* **Proceso de negociación DORA:** Intercambio de cuatro mensajes mediante el cual un cliente obtiene su configuración IPv4:
  1. **DHCP Discover (Descubrimiento):** El cliente, que aún carece de IP (`0.0.0.0`), envía un mensaje de difusión (*broadcast* a `255.255.255.255` y MAC `FF:FF:FF:FF:FF:FF`) para localizar servidores DHCP disponibles en la red local.
  2. **DHCP Offer (Oferta):** El servidor recibe el descubrimiento y responde ofreciendo una dirección IP disponible de su *pool* junto con el tiempo de concesión (*lease time*).
  3. **DHCP Request (Solicitud):** El cliente acepta formalmente los parámetros ofrecidos comunicando al servidor que desea utilizar dicha dirección.
  4. **DHCP Acknowledge / ACK (Confirmación):** El servidor registra la asignación en su tabla de concesiones y confirma al cliente que puede comenzar a operar con esa configuración.