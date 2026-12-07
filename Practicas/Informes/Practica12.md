# Memoria Técnica — Práctica 12: Traducción Dinámica de Direcciones de Red (NAT Dinámica con Pool)

## 1. Propósito
Configuración, verificación y auditoría de **NAT Dinámica (*Dynamic Network Address Translation*)** en un router de frontera Cisco IOS mediante **Cisco Packet Tracer**, empleando una **ACL Estándar** como criterio de selección de tráfico interno y un **Pool de direcciones IPv4 públicas** asignadas bajo demanda en relación uno a uno (`1:1`), analizando además el comportamiento del dispositivo frente al agotamiento de direcciones disponibles y la liberación manual de traducciones activas.

---

## 2. Tabla de Direccionamiento

| Dispositivo | Modelo | Interfaz | Dirección IPv4 | Máscara de Subred | Default Gateway | Rol / Dominio NAT |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **PC0** | PC-PT | `FastEthernet0` | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` | Cliente interno 1 (`Inside Local`) |
| **PC1** | PC-PT | `FastEthernet0` | `192.168.10.20` | `255.255.255.0` | `192.168.10.1` | Cliente interno 2 (`Inside Local`) |
| **PC2** | PC-PT | `FastEthernet0` | `192.168.10.30` | `255.255.255.0` | `192.168.10.1` | Cliente interno 3 (`Inside Local`) |
| **SW1** | 2960-24TT | `Fa0/1`–`Fa0/3`, `Gi0/1` | No requiere (Capa 2) | No aplica | No aplica | Conmutador de acceso LAN |
| **R_EDGE** | 2911 | `GigabitEthernet0/0` | `192.168.10.1` | `255.255.255.0` | No aplica | Interfaz interna (`ip nat inside`) |
| **R_EDGE** | 2911 | `GigabitEthernet0/1` | `209.165.200.226` | `255.255.255.248` | No aplica | Interfaz pública (`ip nat outside`) |
| **R_ISP** | 2911 | `GigabitEthernet0/0` | `209.165.200.225` | `255.255.255.248` | No aplica | Enlace WAN hacia `R_EDGE` |
| **R_ISP** | 2911 | `GigabitEthernet0/1` | `8.8.8.1` | `255.255.255.0` | No aplica | Gateway red externa (Internet) |
| **SRV_EXTERNO** | Server-PT | `FastEthernet0` | `8.8.8.8` | `255.255.255.0` | `8.8.8.1` | Servidor público (`Outside Global`) |

* **Pool de Direcciones Públicas (`POOL_PUBLICO`):** Rango de 2 direcciones IPv4 utilizables desde `209.165.200.227` hasta `209.165.200.228` con máscara `255.255.255.248` (`/29`).

---

## 3. Procedimiento y Desarrollo

### 3.1. Montaje de la topología y conectividad base
1. Se desplegó la red interna (`192.168.10.0/24`) conectando tres equipos clientes (`PC0`, `PC1` y `PC2`) al switch `SW1` y este a la interfaz `GigabitEthernet0/0` del router de frontera `R_EDGE`, mientras que el enlace externo (`GigabitEthernet0/1`) se conectó a `R_ISP` y al servidor público `SRV_EXTERNO` (`8.8.8.8`).
2. Se configuró el direccionamiento IPv4 estático en todos los nodos conforme a la tabla y se habilitó el servicio **HTTP** en `SRV_EXTERNO`.
3. En `R_EDGE` se configuró la **ruta estática por defecto** (`0.0.0.0 0.0.0.0`) apuntando hacia `209.165.200.225`, manteniendo `R_ISP` sin rutas hacia el segmento privado `192.168.10.0/24`.

![Topología física de la Práctica 12](../Capturas/topologia_p12.png)
![Tabla de enrutamiento de R_EDGE](../Capturas/enr_p12.png)

### 3.2. Configuración de ACL de selección, Pool público y NAT Dinámica
1. En `R_EDGE` se creó la **ACL Estándar `10`** (`access-list 10 permit 192.168.10.0 0.0.0.255`) para identificar el tráfico procedente de la red privada interna candidato a traducción (sin aplicarla como filtro de interfaz mediante `ip access-group`).
2. Se definió el conjunto de direcciones públicas mediante `ip nat pool POOL_PUBLICO 209.165.200.227 209.165.200.228 netmask 255.255.255.248`, limitando deliberadamente el bloque a **2 direcciones IP públicas** frente a los **3 clientes internos** existentes.
3. Se vinculó la lista `10` con `POOL_PUBLICO` mediante `ip nat inside source list 10 pool POOL_PUBLICO` (omitiendo la palabra clave `overload` para forzar una asignación dinámica estricta `1:1`) y se marcaron los dominios `ip nat inside` en `Gi0/0` e `ip nat outside` en `Gi0/1`.

![POOL_PUBLICO y dominios NAT en R_EDGE](../Capturas/pool_nat.png)
![Configuración de ACL 10](../Capturas/acl_nat.png)

### 3.3. Pruebas de asignación dinámica, agotamiento del pool y liberación de tabla
1. **Asignación dinámica bajo demanda:** Se ejecutó `ping 8.8.8.8` primero desde `PC0` (`192.168.10.10`) y a continuación desde `PC1` (`192.168.10.20`), comprobando que ambos obtenían respuesta ICMP al recibir dinámicamente las dos direcciones públicas disponibles en el pool (`209.165.200.227` y `209.165.200.228`).
2. **Prueba de agotamiento de direcciones:** Con las entradas de `PC0` y `PC1` todavía activas en la tabla NAT, se lanzó `ping 8.8.8.8` desde `PC2` (`192.168.10.30`). Al encontrarse ocupadas las 2 IPs públicas del pool, `R_EDGE` no pudo traducir el paquete y lo encaminó con su IP privada original hacia `R_ISP`, donde fue descartado al no existir rutas hacia redes RFC 1918, provocando mensajes `Request timed out` en `PC2` e incrementando el contador de fallos (`misses`) en `show ip nat statistics`.
3. **Liberación manual y reasignación:** Se ejecutó `clear ip nat translation *` en `R_EDGE` para vaciar las traducciones dinámicas activas y se repitió el `ping 8.8.8.8` desde `PC2`, verificando que en esta ocasión sí obtuvo conectividad al tomar una de las IPs públicas liberadas del pool.

![Pruebas de agotamiento del pool en PC2 y auditoría con show ip nat translations y show ip nat statistics](../Capturas/ping_pc2.png)
![Pruebas de agotamiento del pool en PC2 y auditoría con show ip nat translations y show ip nat statistics](../Capturas/nat_trans.png)
![Pruebas de agotamiento del pool en PC2 y auditoría con show ip nat translations y show ip nat statistics](../Capturas/nat_stats.png)

---

## 4. Comandos Utilizados

* **`access-list <número> permit <red> <wildcard>`** *(Cisco IOS - Configuración Global)*: Define una lista de control de acceso estándar que identifica las direcciones IPv4 privadas autorizadas para ser traducidas por NAT.
* **`ip nat pool <nombre> <ip-inicio> <ip-fin> netmask <máscara>`** *(Cisco IOS - Configuración Global)*: Crea un bloque nombrado de direcciones IPv4 públicas disponibles para asignación dinámica.
* **`ip nat inside source list <acl> pool <nombre-pool>`** *(Cisco IOS - Configuración Global)*: Vincula la ACL de selección de origen interno con el pool público en modo dinámico puro (relación `1:1` sin sobrecarga de puertos).
* **`ip nat inside` / `ip nat outside`** *(Cisco IOS - Configuración de Interfaz)*: Establecen respectivamente los dominios interno (LAN) y externo (WAN/ISP) en las interfaces del router de frontera.
* **`show ip nat translations`** *(Cisco IOS - Modo Privilegiado)*: Muestra las traducciones activas asignadas dinámicamente desde el pool (*Inside global* frente a *Inside local*).
* **`show ip nat statistics`** *(Cisco IOS - Modo Privilegiado)*: Visualiza el porcentaje de ocupación del pool público, las interfaces configuradas y los contadores de aciertos (*hits*) y fallos por agotamiento (*misses*).
* **`clear ip nat translation *`** *(Cisco IOS - Modo Privilegiado)*: Elimina todas las entradas dinámicas activas de la tabla NAT para liberar inmediatamente las direcciones públicas del pool.

---

## 5. Conceptos Teóricos

* **NAT Dinámica (*Dynamic NAT*):** Mecanismo de traducción que asigna bajo demanda una dirección IPv4 pública libre perteneciente a un *pool* predefinido a cada host interno que inicia tráfico hacia el exterior. A diferencia de la NAT estática, la correspondencia no es permanente, sino temporal mientras dura la sesión o el temporizador de inactividad, aunque sigue manteniendo una proporción estricta uno a uno (`1:1`) entre IPs privadas activas e IPs públicas consumidas.
* **Agotamiento del Pool (*Pool Exhaustion*):** Limitación inherente a la NAT dinámica sin sobrecarga cuando el número de clientes internos concurrentes supera el total de direcciones públicas disponibles en el pool. Cuando todas las direcciones están asignadas, los nuevos intentos de conexión no reciben traducción (incrementando el contador `misses` del router) y fallan por *timeout* hasta que algún host previo libera su dirección pública, problema que se resuelve mediante **PAT (*NAT Overload*)**.