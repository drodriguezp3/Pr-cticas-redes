# Informe Práctica 3: Interconexión de dos redes diferentes mediante un Router

## 1. Propósito
Diseño, configuración y verificación de una topología de red compuesta por dos subredes de área local independientes (`192.168.1.0/24` y `192.168.2.0/24`) interconectadas a través de un enrutador de Capa 3 (`Router0`), configurando el parámetro *Default Gateway* en los equipos finales y habilitando las interfaces de red mediante la interfaz de línea de comandos (CLI) de Cisco IOS.

---

## 2. Tabla de Direccionamiento

| Dispositivo | Modelo | Interfaz | Dirección IPv4 | Máscara de Subred | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Router0 (R1)** | 2911 | GigabitEthernet0/0 | `192.168.1.1` | `255.255.255.0` | No aplica |
| **Router0 (R1)** | 2911 | GigabitEthernet0/1 | `192.168.2.1` | `255.255.255.0` | No aplica |
| **Switch0** | 2960-24TT | Gi0/1, Fa0/1 | No requiere (Capa 2) | No aplica | No aplica |
| **Switch1** | 2960-24TT | Gi0/1, Fa0/1 | No requiere (Capa 2) | No aplica | No aplica |
| **PC0** | PC-PT | FastEthernet0 | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` |
| **PC1** | PC-PT | FastEthernet0 | `192.168.2.10` | `255.255.255.0` | `192.168.2.1` |

---

## 3. Procedimiento y Desarrollo

### 3.1. Montaje de la topología y cableado
1. Se desplegaron en el área de trabajo un router (`Router0`), dos conmutadores (`Switch0` y `Switch1`) y dos equipos finales (`PC0` y `PC1`) distribuidos en dos segmentos de red diferenciados.
2. Se interconectaron todos los dispositivos mediante cable de cobre directo (*Copper Straight-Through*):
   * Red izquierda (`192.168.1.0/24`): `PC0` (`Fa0`) a `Switch0` (`Fa0/1`), y `Switch0` (`Gi0/1`) a `Router0` (`Gi0/0`).
   * Red derecha (`192.168.2.0/24`): `PC1` (`Fa0`) a `Switch1` (`Fa0/1`), y `Switch1` (`Gi0/1`) a `Router0` (`Gi0/1`).

![Topología de dos redes conectadas por un router](../Capturas/topologia_red.png)

### 3.2. Configuración de red en los equipos finales
Se asignó el direccionamiento IPv4 estático a `PC0` y `PC1`, incorporando en esta ocasión la dirección IP de su respectiva interfaz del router como **Default Gateway** para permitir la salida de paquetes hacia redes externas.

![Configuración IPv4 y Default Gateway en los PCs](../Capturas/config_ip_default_gateway.png)

### 3.3. Configuración de interfaces del Router mediante CLI
Se accedió a la consola de administración de `Router0`, asignándole el nombre de host `R1`, configurando las direcciones IPv4 de las interfaces `GigabitEthernet0/0` y `GigabitEthernet0/1`, y activándolas administrativamente mediante el comando `no shutdown`. Finalmente, se guardó la configuración activa en la memoria no volátil (NVRAM).

![Configuración CLI de las interfaces del Router](../Capturas/config_interfaces_router.png)

### 3.4. Inspección de la tabla de enrutamiento y prueba de conectividad
1. Se ejecutó `show ip route` en `R1` para confirmar que ambas redes conectadas directamente figuraban activas en la tabla de enrutamiento.
2. Desde `PC0` (`192.168.1.10`), se ejecutó un `ping` hacia `PC1` (`192.168.2.10`), verificando el enrutamiento exitoso entre subredes distintas.

![Tabla de enrutamiento](../Capturas/tabla_enrutamiento.png)
![Ping PC0 a PC1](../Capturas/ping_pc0_pc1.png)

---

## 4. Comandos Utilizados

* **`enable`** *(Cisco IOS - Modo Usuario)*: Permite escalar privilegios desde el modo EXEC de usuario (`>`) hacia el modo EXEC privilegiado (`#`).
* **`configure terminal`** *(Cisco IOS - Modo Privilegiado)*: Accede al modo de configuración global (`(config)#`) para modificar parámetros generales del dispositivo o entrar en submodos de interfaz.
* **`hostname <nombre>`** *(Cisco IOS - Configuración Global)*: Asigna un nombre identificativo al router dentro de la red (en este caso, `R1`).
* **`interface <tipo_y_número>`** *(Cisco IOS - Configuración Global)*: Selecciona una interfaz física específica (ej. `GigabitEthernet0/0`) para aplicarle parámetros de red.
* **`ip address <IP> <máscara>`** *(Cisco IOS - Configuración de Interfaz)*: Asigna una dirección IPv4 y su máscara de subred a la interfaz seleccionada.
* **`no shutdown`** *(Cisco IOS - Configuración de Interfaz)*: Activa administrativamente una interfaz del router (que por defecto viene apagada), cambiando su estado físico y de protocolo a *up*.
* **`copy running-config startup-config`** *(Cisco IOS - Modo Privilegiado)*: Guarda la configuración actual almacenada en la memoria RAM (`running-config`) hacia la memoria NVRAM (`startup-config`) para evitar su pérdida ante un reinicio.
* **`show ip route`** *(Cisco IOS - Modo Privilegiado)*: Muestra la tabla de enrutamiento IPv4 del router, indicando las redes conocidas, su origen (`C` para directamente conectadas, `L` para la IP local de la interfaz) y la interfaz de salida correspondiente.
* **`ping <dirección_IP>`** *(Ejecutado en PC)*: Verifica la conectividad extremo a extremo entre dos hosts situados en subredes diferentes a través del router.

---

## 5. Conceptos Teóricos

* **Función del Router (Capa 3 - Red):** Dispositivo encargado de interconectar redes lógicas distintas y tomar decisiones de reenvío de paquetes basándose en las direcciones IP de destino y en su tabla de enrutamiento. Además, los routers **segmentan dominios de broadcast**, impidiendo que el tráfico de difusión de una LAN se propague hacia otras redes.
* **Puerta de enlace predeterminada (*Default Gateway*):** Dirección IP de la interfaz local del router a la que un host envía todos aquellos paquetes cuyo destino pertenece a una subred distinta a la suya propia. Sin un *Default Gateway* configurado, un equipo queda limitado a comunicarse exclusivamente dentro de su misma red local.
* **Estado administrativo de interfaces en Cisco IOS:** A diferencia de los switches (cuyos puertos vienen activos por defecto), las interfaces de los routers Cisco se encuentran administrativamente apagadas (`administratively down`) de fábrica por seguridad, requiriendo el comando explícito `no shutdown` para entrar en servicio.