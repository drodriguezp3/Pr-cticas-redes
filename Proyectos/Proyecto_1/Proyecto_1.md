# Memoria Técnica — Proyecto Integrador Final: Diseño e Implementación de la Red Corporativa Multisite (NovaTech S.L.)

## 1. Propósito
Diseño, despliegue y validación integral de la infraestructura de red corporativa de **NovaTech S.L.** mediante **Cisco Packet Tracer**, interconectando la **Sede Central** (departamentos de Administración, Ventas e Invitados) con el **Centro de Datos (CPD)**. El proyecto unifica segmentación de Capa 2 mediante **VLANs y enlaces troncales 802.1Q**, enrutamiento **Inter-VLAN (Router-on-a-Stick)**, enrutamiento dinámico redundante mediante **OSPF** sobre una topología WAN triangular con tolerancia a fallos, provisión centralizada de servicios **DHCP (con DHCP Relay), DNS y HTTP**, y control de acceso perimetral mediante una **ACL Estándar** que aísla la red de invitados respecto a los servidores corporativos.

---

## 2. Tabla de Direccionamiento

### 2.1. Routers de Sede, Respaldo y CPD
| Dispositivo | Modelo | Interfaz | Dirección IPv4 | Máscara de Subred | Descripción / Función |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R_CENTRAL** | 2911 | `GigabitEthernet0/0.10` | `192.168.10.1` | `255.255.255.0` | Gateway VLAN 10 (`ADMIN`) + DHCP Relay |
| **R_CENTRAL** | 2911 | `GigabitEthernet0/0.20` | `192.168.20.1` | `255.255.255.0` | Gateway VLAN 20 (`VENTAS`) + DHCP Relay |
| **R_CENTRAL** | 2911 | `GigabitEthernet0/0.30` | `192.168.30.1` | `255.255.255.0` | Gateway VLAN 30 (`INVITADOS`) + DHCP Relay |
| **R_CENTRAL** | 2911 | `GigabitEthernet0/1` | `10.0.13.1` | `255.255.255.252` | Enlace WAN Principal hacia `R_CPD` |
| **R_CENTRAL** | 2911 | `GigabitEthernet0/2` | `10.0.12.1` | `255.255.255.252` | Enlace WAN Respaldo 1 hacia `R_BACKUP` |
| **R_BACKUP** | 2911 | `GigabitEthernet0/1` | `10.0.12.2` | `255.255.255.252` | Enlace WAN Respaldo 1 hacia `R_CENTRAL` |
| **R_BACKUP** | 2911 | `GigabitEthernet0/2` | `10.0.23.1` | `255.255.255.252` | Enlace WAN Respaldo 2 hacia `R_CPD` |
| **R_CPD** | 2911 | `GigabitEthernet0/0` | `172.16.10.1` | `255.255.255.0` | Gateway CPD + ACL `out` (`ip access-group 1 out`) |
| **R_CPD** | 2911 | `GigabitEthernet0/1` | `10.0.13.2` | `255.255.255.252` | Enlace WAN Principal hacia `R_CENTRAL` |
| **R_CPD** | 2911 | `GigabitEthernet0/2` | `10.0.23.2` | `255.255.255.252` | Enlace WAN Respaldo 2 hacia `R_BACKUP` |

### 2.2. Conmutadores, Servidores y Equipos Clientes
| Dispositivo | Modelo | Interfaz / Puerto | Dirección IPv4 | Máscara de Subred | Default Gateway | DNS Server |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SW_CENTRAL** | 2960-24TT | `Gi0/1` (Trunk), `Fa0/1–Fa0/3` (Access) | No requiere (Capa 2) | No aplica | No aplica | No aplica |
| **SW_CPD** | 2960-24TT | `Gi0/1`, `Fa0/1–Fa0/2` | No requiere (Capa 2) | No aplica | No aplica | No aplica |
| **SRV_INFRA** | Server-PT | `FastEthernet0` | `172.16.10.10` | `255.255.255.0` | `172.16.10.1` | `172.16.10.10` |
| **SRV_WEB** | Server-PT | `FastEthernet0` | `172.16.10.20` | `255.255.255.0` | `172.16.10.1` | `172.16.10.10` |
| **PC_ADMIN** | PC-PT | `FastEthernet0` (`VLAN 10`) | `192.168.10.11` *(DHCP)* | `255.255.255.0` | `192.168.10.1` | `172.16.10.10` |
| **PC_VENTAS** | PC-PT | `FastEthernet0` (`VLAN 20`) | `192.168.20.11` *(DHCP)* | `255.255.255.0` | `192.168.20.1` | `172.16.10.10` |
| **PC_INVITADOS** | PC-PT | `FastEthernet0` (`VLAN 30`) | `192.168.30.11` *(DHCP)* | `255.255.255.0` | `192.168.30.1` | `172.16.10.10` |

---

## 3. Procedimiento y Desarrollo

### 3.1. Despliegue físico, segmentación en Capa 2 y Router-on-a-Stick
1. Se montó la topología multisite completa interconectando los equipos de la Sede Central (`PC_ADMIN`, `PC_VENTAS`, `PC_INVITADOS`) a `SW_CENTRAL`, los servidores (`SRV_INFRA`, `SRV_WEB`) a `SW_CPD` y los tres routers (`R_CENTRAL`, `R_BACKUP`, `R_CPD`) formando un núcleo WAN triangular con subredes `/30`.
2. En `SW_CENTRAL` se crearon las VLANs `10` (`ADMIN`), `20` (`VENTAS`) y `30` (`INVITADOS`), asignando los puertos de acceso `Fa0/1`, `Fa0/2` y `Fa0/3` respectivamente y configurando el puerto `Gi0/1` hacia `R_CENTRAL` en modo troncal **802.1Q**.
3. En `R_CENTRAL` se activó la interfaz física `GigabitEthernet0/0` y se crearon las subinterfaces lógicas `Gi0/0.10`, `Gi0/0.20` y `Gi0/0.30` con encapsulación `dot1Q` y sus respectivas direcciones IP de puerta de enlace.

![Topología física multisite](Capturas/topologia_proyecto_1.png)
![Configuración de VLANs e Inter-VLAN en Sede Central](Capturas/config_vlan.png)

### 3.2. Enrutamiento dinámico redundante con OSPF
1. Se configuró el proceso **OSPF 1 (área 0)** en `R_CENTRAL` (`router-id 1.1.1.1`), `R_BACKUP` (`router-id 2.2.2.2`) y `R_CPD` (`router-id 3.3.3.3`), anunciando exclusivamente las redes directamente conectadas de cada router con sus máscaras *wildcard* exactas (`0.0.0.255` para redes `/24` y `0.0.0.3` para enlaces punto a punto `/30`).
2. Se verificó la formación de adyacencias OSPF en estado `FULL` entre los tres routers y la instalación de las rutas dinámicas (`O`) en la tabla de enrutamiento.
3. Mediante `tracert` hacia `172.16.10.10`, se comprobó que el tráfico cursaba por el camino directo (`10.0.13.2`) y que, al deshabilitar administrativamente la interfaz del enlace principal (`Gi0/1`), OSPF reconvergía automáticamente desviando el tráfico a través de `R_BACKUP` (`10.0.12.2` → `10.0.23.2`).

![Adyacencias OSPF, tabla de rutas de R_CENTRAL](Capturas/ospf_rcentral.png)
![Trazado de ruta con conmutación normal y posteriormente con fallo](Capturas/tracert.png)

### 3.3. Servicios centralizados DHCP, DNS y portal Web
1. En `SRV_INFRA` (`172.16.10.10`) se configuró el servicio **DHCP** con tres *pools* independientes (`POOL_ADMIN`, `POOL_VENTAS` y `POOL_INVITADOS`), reservando las diez primeras direcciones de cada subred (comenzando la asignación en `.11`) y distribuyendo la puerta de enlace correspondiente junto con la dirección del servidor DNS (`172.16.10.10`).
2. En cada subinterfaz de `R_CENTRAL` (`Gi0/0.10`, `Gi0/0.20`, `Gi0/0.30`) se configuró el agente **DHCP Relay** mediante `ip helper-address 172.16.10.10` para reenviar como tráfico *unicast* las peticiones *broadcast* de los clientes hacia el CPD.
3. En `SRV_INFRA` se habilitó el servicio **DNS** creando un registro tipo `A` que resuelve `intranet.novatech.com` hacia `172.16.10.20`, y en `SRV_WEB` se personalizó el código HTML del portal corporativo **HTTP**.

![Configuración de pools DHCP](Capturas/pools_dhcp.png)
![Configuración de registros DNS](Capturas/reg_dns.png)
![Configuración de SRV_INFRA como DNS](Capturas/srv_dns.png)
![Obtención dinámica de IP en los clientes](Capturas/din_ip.png)

### 3.4. Seguridad perimetral mediante ACL Estándar y pruebas de validación
1. En `R_CPD` se definió la **ACL Estándar `10`** para impedir el acceso de la subred de invitados (`192.168.30.0/24`) hacia la red de servidores del CPD (`172.16.10.0/24`), aplicando la regla de denegación sobre el rango invitado seguida de `permit any` para autorizar al resto de departamentos.
2. La ACL se aplicó en sentido de salida (`ip access-group 10 out`) en la interfaz `GigabitEthernet0/0` de `R_CPD` (interfaz más cercana al destino donde converge el tráfico tanto del enlace principal como del de respaldo).
3. Finalmente se validó el conjunto de la red:
   * `PC_ADMIN` y `PC_VENTAS` resolvieron correctamente `intranet.novatech.com` mediante `nslookup` y cargaron la intranet corporativa en el navegador web.
   * `PC_INVITADOS` mantuvo su concesión DHCP operativa pero fue bloqueado al intentar acceder a `172.16.10.10` o `http://intranet.novatech.com` (`Destination host unreachable` / `Request Timeout`), verificando el incremento de coincidencias (`matches`) mediante `show access-lists` en `R_CPD`.

![Validación de acceso web desde Administración](Capturas/web_admin.png)
![Validación de acceso web desde Ventas](Capturas/web_ventas.png)
![Bloqueo en Invitados](Capturas/web_invitados.png)
![ACL](Capturas/acl.png)

---

## 4. Comandos Utilizados

* **`vlan <id>` / `switchport mode access` / `switchport access vlan <id>` / `switchport mode trunk`** *(Cisco IOS - Switch)*: Segmenta los puertos del conmutador en dominios de difusión independientes y habilita el etiquetado **IEEE 802.1Q** en el enlace hacia el router para transportar múltiples VLANs por un único enlace físico.
* **`interface GigabitEthernet0/0.<subinterfaz>` / `encapsulation dot1Q <vlan>`** *(Cisco IOS - Router)*: Crea subinterfaces lógicas asociadas a cada identificador VLAN para realizar enrutamiento *Inter-VLAN* (*Router-on-a-Stick*).
* **`ip helper-address <ip-servidor-dhcp>`** *(Cisco IOS - Configuración de Subinterfaz)*: Activa el agente **DHCP Relay**, capturando paquetes *broadcast* UDP destinados al puerto `67` y reenviándolos como paquetes *unicast* hacia el servidor DHCP centralizado en otra subred.
* **`router ospf <id>` / `router-id <rid>` / `network <red> <wildcard> area <área>`** *(Cisco IOS - Configuración Global)*: Inicializa el protocolo de enrutamiento dinámico **OSPF**, asigna un identificador único al router y anuncia las interfaces pertenecientes a cada subred dentro del área especificada.
* **`access-list <1-99> {deny | permit} <origen> <wildcard>` / `ip access-group <num> out`** *(Cisco IOS)*: Define y aplica en sentido saliente una **ACL Estándar** que filtra paquetes según su dirección IPv4 de origen en la interfaz de acceso al CPD.
* **`show ip ospf neighbor` / `show ip route` / `show access-lists`** *(Cisco IOS - Modo Privilegiado)*: Comandos de auditoría utilizados para verificar la convergencia de vecinos OSPF (`FULL`), las rutas dinámicas aprendidas (`O`) y los contadores de paquetes filtrados (`matches`) por la ACL.

---

## 5. Conceptos Teóricos

* **Enrutamiento Inter-VLAN (*Router-on-a-Stick*) y Encapsulación 802.1Q:** Técnica mediante la cual un único enlace físico entre un switch y un router transporta tráfico de múltiples VLANs insertando una cabecera de 4 bytes (*tag 802.1Q*) en cada trama Ethernet para que las subinterfaces del router enruten entre subredes distintas.
* **Protocolo OSPF (*Open Shortest Path First*) y Convergencia Redundante:** Protocolo de enrutamiento dinámico de estado de enlace (*Link-State*) que utiliza el algoritmo **SPF (Dijkstra)** y el ancho de banda acumulado (*coste*) como métrica. Ante la caída de un enlace primario en una topología mallada o triangular, los routers intercambian actualizaciones LSA y recalculan automáticamente la ruta alternativa sin intervención manual.
* **Agente DHCP Relay:** Mecanismo imprescindible en redes segmentadas donde el servidor DHCP reside en una subred remota; convierte los mensajes *DHCP Discover* (de difusión limitada, que los routers bloquean por defecto) en mensajes *unicast* dirigidos al servidor centralizado, insertando la dirección IP de la interfaz receptora (`giaddr`) para que el servidor identifique qué *pool* de direcciones asignar.
* **Ubicación Estratégica de ACLs Estándar:** Dado que una ACL estándar evalúa exclusivamente la dirección IP de origen, debe aplicarse en la interfaz de salida más próxima al destino protegido; en topologías redundantes, ubicarla en el router de borde del destino (`R_CPD`) garantiza que la política de filtrado se aplique uniformemente con independencia de la ruta WAN utilizada.