# Informe Práctica 4: Segmentación lógica de red mediante VLANs

## 1. Propósito
Segmentación lógica de una red de área local mediante la creación y configuración de tres redes virtuales independientes (**VLAN 10**, **VLAN 20** y **VLAN 30**) sobre un único conmutador de Capa 2 (`SW1`), asignando puertos físicos en modo acceso a cada departamento y verificando tanto la conectividad interna dentro de cada VLAN como el aislamiento total del tráfico entre distintas VLANs.

---

## 2. Tabla de Direccionamiento

| Departamento | VLAN ID | Nombre VLAN | Dispositivo | Puerto Switch | Dirección IPv4 | Máscara de Subred |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Administración** | `10` | `ADMIN` | **PC0** | Fa0/1 | `192.168.10.11` | `255.255.255.0` |
| **Administración** | `10` | `ADMIN` | **PC1** | Fa0/2 | `192.168.10.12` | `255.255.255.0` |
| **Ventas** | `20` | `VENTAS` | **PC2** | Fa0/3 | `192.168.10.21` | `255.255.255.0` |
| **Ventas** | `20` | `VENTAS` | **PC3** | Fa0/4 | `192.168.10.22` | `255.255.255.0` |
| **Soporte Técnico** | `30` | `SOPORTE` | **PC4** | Fa0/5 | `192.168.10.31` | `255.255.255.0` |
| **Soporte Técnico** | `30` | `SOPORTE` | **PC5** | Fa0/6 | `192.168.10.32` | `255.255.255.0` |

---

## 3. Procedimiento y Desarrollo

### 3.1. Montaje físico y direccionamiento IPv4 de los equipos
1. Se desplegó un conmutador (`2960-24TT`) y seis equipos finales (`PC0` a `PC5`), interconectándolos mediante cable de cobre directo (*Copper Straight-Through*) en los puertos `Fa0/1` hasta `Fa0/6`.
2. Se configuraron direcciones IPv4 estáticas dentro del bloque `192.168.10.0/24` en todos los hosts para demostrar posteriormente que, aun compartiendo el mismo rango de red IP, la segmentación en Capa 2 impide la comunicación entre distintas VLANs.

![Topología de red segmentada en 3 VLANs](../Capturas/topologia_p4.png)

### 3.2. Creación de VLANs y asignación de puertos en modo acceso
A través de la CLI del conmutador (renombrado a `SW1`), se crearon las VLANs `10`, `20` y `30` con sus respectivos nombres identificativos. Posteriormente, se agruparon los puertos por pares mediante `interface range`, configurándolos en modo acceso (`switchport mode access`) y vinculándolos a su departamento correspondiente.

![Configuración CLI de creación de VLANs y asignación de puertos](../Capturas/config_vlan_switch.png)

### 3.3. Inspección de la base de datos de VLANs
Se ejecutó el comando `show vlan brief` para confirmar que las tres VLANs figuraban en estado activo (`active`) y que los puertos `Fa0/1` a `Fa0/6` habían sido reasignados correctamente fuera de la VLAN 1 predeterminada.

![Resultado del comando show vlan brief](../Capturas/tabla_vlans_switch.png)

### 3.4. Pruebas de conectividad Intra-VLAN y aislamiento Inter-VLAN
1. **Comunicación Intra-VLAN:** Se lanzaron pruebas `ping` entre `PC0` y `PC1` (ambos en la VLAN 10) y entre `PC2` y `PC3` (ambos en la VLAN 20), obteniendo respuesta exitosa sin pérdida de paquetes.
2. **Aislamiento Inter-VLAN:** Se lanzaron pruebas `ping` desde `PC0` (VLAN 10) hacia `PC2` (VLAN 20) y `PC4` (VLAN 30), resultando en tiempo de espera agotado (*Request timed out*), demostrando la separación efectiva de los dominios de broadcast.

![Pruebas de ping intra-VLAN exitosas y aislamiento inter-VLAN desde PC0](../Capturas/ping_pc0_pc1ypc2.png)
![Pruebas de ping intra-VLAN exitosas y aislamiento inter-VLAN desde PC2](../Capturas/ping_pc2_pc3_pc4.png)

---

## 4. Comandos Utilizados

* **`vlan <id>`** *(Cisco IOS - Configuración Global)*: Crea una nueva red virtual identificada por su número único (ej. `vlan 10`) y accede al submodo de configuración de VLAN (`(config-vlan)#`).
* **`name <nombre>`** *(Cisco IOS - Configuración de VLAN)*: Asigna una etiqueta descriptiva a la VLAN creada (ej. `ADMIN`, `VENTAS`, `SOPORTE`) para facilitar su administración.
* **`interface range <tipo> <inicio> - <fin>`** *(Cisco IOS - Configuración Global)*: Permite seleccionar simultáneamente un bloque contiguo de puertos físicos (ej. `FastEthernet0/1 - 2`) para aplicarles la misma configuración en lote.
* **`switchport mode access`** *(Cisco IOS - Configuración de Interfaz)*: Fuerza el puerto del switch a operar de forma permanente como puerto de acceso dedicado a dispositivos finales (sin negociación de enlace troncal).
* **`switchport access vlan <id>`** *(Cisco IOS - Configuración de Interfaz)*: Asigna el puerto de acceso seleccionado a una VLAN específica.
* **`show vlan brief`** *(Cisco IOS - Modo Privilegiado)*: Muestra un resumen de todas las VLANs existentes en el switch, su estado operativo y los puertos físicos asignados a cada una.

---

## 5. Conceptos Teóricos

* **VLAN (*Virtual Local Area Network*):** Método de creación de redes lógicas independientes dentro de una misma infraestructura física de conmutación. Cada VLAN constituye un **dominio de broadcast independiente**, mejorando la seguridad, el rendimiento y la organización departamental sin necesidad de adquirir switches físicos separados.
* **Puerto de Acceso (*Access Port*):** Puerto de un conmutador configurado para transportar tráfico perteneciente a una única VLAN específica, destinado normalmente a conectar equipos finales como ordenadores, impresoras o servidores.
* **Enrutamiento Inter-VLAN (*Inter-VLAN Routing*):** Dado que los switches de Capa 2 aíslan completamente el tráfico entre distintas VLANs, para permitir la comunicación controlada entre departamentos diferentes es necesario introducir un dispositivo de Capa 3 (como un router mediante la técnica *Router-on-a-Stick* o un switch multicapa) conectado a través de un enlace troncal (**Trunk**, estándar **IEEE 802.1Q**).