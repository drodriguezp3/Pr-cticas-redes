# Informe Práctica 9: Enrutamiento Inter-VLAN (Router-on-a-Stick)

## 1. Propósito
Diseño, configuración y verificación de una arquitectura de enrutamiento entre redes virtuales (**Inter-VLAN Routing**) empleando la técnica *Router-on-a-Stick*. Se segmentó una red corporativa en tres VLANs departamentales (`VLAN 10`, `VLAN 20` y `VLAN 30`) con subredes IPv4 independientes, interconectando un conmutador de Capa 2 (`SW1`) con un router (`R1`) mediante un único enlace físico troncal (**IEEE 802.1Q**) dividido en subinterfaces lógicas para habilitar la comunicación controlada de Capa 3 entre departamentos.

---

## 2. Tabla de Direccionamiento

| Departamento | VLAN ID | Nombre VLAN | Dispositivo | Interfaz / Puerto | Dirección IPv4 | Máscara de Subred | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Enlace Troncal** | Todas | Trunk 802.1Q | **SW1** | Gi0/1 | No aplica (Capa 2) | No aplica | No aplica |
| **Administración** | `10` | `ADMIN` | **R1** (Subif) | Gi0/0.10 | `192.168.10.1` | `255.255.255.0` | No aplica |
| **Administración** | `10` | `ADMIN` | **PC0** | Fa0/1 (SW1) | `192.168.10.11` | `255.255.255.0` | `192.168.10.1` |
| **Ventas** | `20` | `VENTAS` | **R1** (Subif) | Gi0/0.20 | `192.168.20.1` | `255.255.255.0` | No aplica |
| **Ventas** | `20` | `VENTAS` | **PC1** | Fa0/2 (SW1) | `192.168.20.11` | `255.255.255.0` | `192.168.20.1` |
| **Soporte Técnico** | `30` | `SOPORTE` | **R1** (Subif) | Gi0/0.30 | `192.168.30.1` | `255.255.255.0` | No aplica |
| **Soporte Técnico** | `30` | `SOPORTE` | **PC2** | Fa0/3 (SW1) | `192.168.30.11` | `255.255.255.0` | `192.168.30.1` |

---

## 3. Procedimiento y Desarrollo

### 3.1. Montaje físico y direccionamiento de los equipos finales
1. Se desplegó la topología compuesta por un router (`R1`), un conmutador (`SW1`) y tres equipos finales (`PC0`, `PC1` y `PC2`), conectados mediante cable de cobre directo (*Copper Straight-Through*).
2. Se configuraron direcciones IPv4 estáticas pertenecientes a tres subredes distintas (`192.168.10.0/24`, `192.168.20.0/24` y `192.168.30.0/24`) en los equipos clientes, asignando a cada uno la IP de su futura subinterfaz en el router como **Default Gateway**.

![Topología Router-on-a-Stick con 3 VLANs y enlace troncal](../Capturas/topologia_p9.png)

### 3.2. Configuración de VLANs, puertos de acceso y enlace Trunk en `SW1`
A través de la CLI de `SW1`, se crearon las VLANs `10 (ADMIN)`, `20 (VENTAS)` y `30 (SOPORTE)`. Los puertos `Fa0/1`, `Fa0/2` y `Fa0/3` se configuraron en modo acceso (`switchport mode access`) para sus respectivos departamentos, mientras que el puerto ascendente `Gi0/1` hacia `R1` se configuró en modo troncal (`switchport mode trunk`).

![Configuración CLI de VLANs y puerto trunk en SW1](../Capturas/config_sw1.png)

### 3.3. Configuración de subinterfaces 802.1Q en `R1`
En `R1`, se activó administrativamente la interfaz física `GigabitEthernet0/0` (`no shutdown`) sin asignarle dirección IP y se crearon tres subinterfaces lógicas (`Gi0/0.10`, `Gi0/0.20` y `Gi0/0.30`), configurando en cada una el etiquetado **IEEE 802.1Q** (`encapsulation dot1Q <vlan_id>`) junto con la dirección IPv4 de puerta de enlace correspondiente.

![Configuración CLI de subinterfaces dot1Q en R1](../Capturas/config_subint_r1.png)

### 3.4. Verificación de enlace troncal, tabla de enrutamiento y conectividad Inter-VLAN
1. Se ejecutó `show interfaces trunk` en `SW1` para confirmar que `Gi0/1` operaba bajo encapsulación `802.1q` en estado `trunking`, permitiendo el tránsito de las VLANs 10, 20 y 30.
2. Se inspeccionó `show ip route` en `R1`, verificando que las tres subredes figuraban como directamente conectadas (`C`) a través de sus respectivas subinterfaces.
3. Desde `PC0` (VLAN 10), se ejecutaron pruebas `ping` hacia `PC1` (VLAN 20) y `PC2` (VLAN 30), confirmando el enrutamiento exitoso entre subredes aisladas en Capa 2.

![Verificación de trunk](../Capturas/trunk_sw1.png)
![Tabla de enrutamiento](../Capturas/enr_r1.png)
![Pruebas ping Inter-VLAN](../Capturas/ping_intervlan.png)

---

## 4. Comandos Utilizados

* **`switchport mode trunk`** *(Cisco IOS - Configuración de Interfaz en Switch)*: Configura el puerto físico de un conmutador para operar permanentemente como enlace troncal capaz de transportar tráfico etiquetado de múltiples VLANs simultáneamente.
* **`interface <interfaz>.<número>`** *(Cisco IOS - Configuración Global en Router)*: Crea y accede a una subinterfaz lógica asociada a una interfaz física del router (ej. `GigabitEthernet0/0.10`).
* **`encapsulation dot1Q <vlan_id>`** *(Cisco IOS - Configuración de Subinterfaz)*: Asocia la subinterfaz lógica con un identificador de VLAN específico mediante el estándar de etiquetado IEEE 802.1Q, determinando qué tramas etiquetadas procesará dicha subinterfaz.
* **`show interfaces trunk`** *(Cisco IOS - Modo Privilegiado en Switch)*: Muestra los puertos troncales activos en el switch, su modo de negociación, el protocolo de encapsulación (`802.1q`) y el listado de VLANs permitidas y activas en el enlace.
* **`show ip route`** *(Cisco IOS - Modo Privilegiado en Router)*: Verifica que cada subinterfaz aparece registrada en la tabla de enrutamiento IPv4 como una red directamente conectada (`C`).

---

## 5. Conceptos Teóricos

* **Router-on-a-Stick:** Arquitectura de enrutamiento Inter-VLAN en la que un único enlace físico Ethernet entre un switch y un router se divide lógicamente en múltiples subinterfaces, permitiendo enrutar tráfico entre varias VLANs sin necesidad de consumir una interfaz física del router por cada red virtual.
* **Estándar IEEE 802.1Q:** Protocolo estándar de etiquetado de tramas Ethernet en enlaces troncales que inserta una cabecera adicional de **4 bytes** (*Tag*) dentro de la trama original para identificar el **VLAN ID** (12 bits, permitiendo hasta 4094 VLANs) al que pertenece cada paquete al viajar entre switches o hacia un router.
* **Asociación Subinterfaz–VLAN:** Aunque por buena práctica administrativa el número de la subinterfaz suele coincidir con el número de la VLAN (ej. `Gi0/0.20` para la VLAN 20), el parámetro que vincula técnicamente la subinterfaz con su red virtual es exclusivamente el identificador numérico declarado en el comando `encapsulation dot1Q <vlan_id>`.