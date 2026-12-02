# Informe Práctica 8: Enrutamiento Dinámico mediante OSPF entre 3 Routers

## 1. Propósito
Diseño, configuración y verificación de una topología de red redundante (en anillo triangular) compuesta por tres enrutadores (`R1`, `R2` y `R3`) y cinco subredes, implementando el protocolo de enrutamiento dinámico de estado de enlace **OSPF** (*Open Shortest Path First*) en área única (`area 0`) mediante el uso de máscaras *wildcard* e identificadores de router (`router-id`), comprobando el establecimiento de adyacencias entre vecinos, la selección automática de la ruta óptima y la reconvergencia ante fallos de enlace.

---

## 2. Tabla de Direccionamiento

| Dispositivo | Modelo | Interfaz | Dirección IPv4 | Máscara de Subred | Máscara Wildcard | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** (`1.1.1.1`) | 2911 | GigabitEthernet0/0 | `192.168.1.1` | `255.255.255.0` | `0.0.0.255` | No aplica |
| **R1** (`1.1.1.1`) | 2911 | GigabitEthernet0/1 | `10.0.12.1` | `255.255.255.252` | `0.0.0.3` | No aplica |
| **R1** (`1.1.1.1`) | 2911 | GigabitEthernet0/2 | `10.0.13.1` | `255.255.255.252` | `0.0.0.3` | No aplica |
| **R2** (`2.2.2.2`) | 2911 | GigabitEthernet0/1 | `10.0.12.2` | `255.255.255.252` | `0.0.0.3` | No aplica |
| **R2** (`2.2.2.2`) | 2911 | GigabitEthernet0/2 | `10.0.23.1` | `255.255.255.252` | `0.0.0.3` | No aplica |
| **R3** (`3.3.3.3`) | 2911 | GigabitEthernet0/0 | `192.168.2.1` | `255.255.255.0` | `0.0.0.255` | No aplica |
| **R3** (`3.3.3.3`) | 2911 | GigabitEthernet0/1 | `10.0.13.2` | `255.255.255.252` | `0.0.0.3` | No aplica |
| **R3** (`3.3.3.3`) | 2911 | GigabitEthernet0/2 | `10.0.23.2` | `255.255.255.252` | `0.0.0.3` | No aplica |
| **PC0** | PC-PT | FastEthernet0 | `192.168.1.10` | `255.255.255.0` | No aplica | `192.168.1.1` |
| **PC1** | PC-PT | FastEthernet0 | `192.168.2.10` | `255.255.255.0` | No aplica | `192.168.2.1` |

---

## 3. Procedimiento y Desarrollo

### 3.1. Montaje de la topología triangular y direccionamiento inicial
1. Se desplegaron tres routers Cisco `2911` (`R1`, `R2` y `R3`) interconectados entre sí formando una topología redundante de triángulo mediante subredes punto a punto `/30` (`10.0.12.0/30`, `10.0.23.0/30` y `10.0.13.0/30`), junto con dos segmentos LAN en los extremos (`192.168.1.0/24` y `192.168.2.0/24`) atendidos por `Switch0`/`PC0` y `Switch1`/`PC1`.
2. Se configuraron las direcciones IPv4 estáticas y puertas de enlace en `PC0` y `PC1`, y se levantaron (`no shutdown`) todas las interfaces físicas de los tres enrutadores.

![Topología triangular de tres routers con enlaces redundantes](../Capturas/topologia_p8.png)

### 3.2. Configuración del proceso OSPF y anuncio de redes
En cada enrutador se inició el proceso de enrutamiento dinámico (`router ospf 1`), asignando un identificador único (`router-id` `1.1.1.1`, `2.2.2.2` y `3.3.3.3`) y declarando todas sus redes directamente conectadas mediante sentencias `network` con sus respectivas máscaras *wildcard* dentro del área troncal `area 0`.

![Configuración CLI de OSPF en R1](../Capturas/config_ospf_r1.png)

### 3.3. Verificación de adyacencias y tabla de enrutamiento OSPF
1. Se ejecutó `show ip ospf neighbor` en `R1`, verificando que las adyacencias con sus vecinos `2.2.2.2` (`R2`) y `3.3.3.3` (`R3`) alcanzaron el estado operativo **`FULL`**.
2. Se ejecutó `show ip route` en `R1`, observando las redes aprendidas dinámicamente marcadas con el código **`O`** (*OSPF*) y confirmando que el tráfico hacia `192.168.2.0/24` se encaminaba por el enlace directo hacia `10.0.13.2` al presentar el menor coste acumulado.

![Tabla de enrutamiento con rutas O](../Capturas/tabla_enr_r1_ospf.png)

### 3.4. Prueba de convergencia y tolerancia a fallos
1. Se ejecutó `tracert 192.168.2.10` desde `PC0`, verificando el trayecto óptimo directo (`192.168.1.1` → `10.0.13.2` → `192.168.2.10`).
2. Se simuló una caída del enlace principal apagando administrativamente la interfaz `Gi0/2` en `R1` (`shutdown`). Tras unos segundos de reconvergencia automática, se repitió `tracert 192.168.2.10` desde `PC0`, comprobando que OSPF redirigió el tráfico dinámicamente a través de la ruta de respaldo pasando por `R2` (`192.168.1.1` → `10.0.12.2` → `10.0.23.2` → `192.168.2.10`). Finalmente, se reactivó `Gi0/2`.

![Pruebas de tracert antes y después de la caída del enlace directo](../Capturas/tracert_pc0.png)

---

## 4. Comandos Utilizados

* **`router ospf <id_proceso>`** *(Cisco IOS - Configuración Global)*: Habilita el protocolo de enrutamiento dinámico OSPF en el router e inicia el submodo de configuración del proceso (ej. `router ospf 1`).
* **`router-id <x.x.x.x>`** *(Cisco IOS - Configuración de Router)*: Asigna manualmente un identificador único de 32 bits en formato IPv4 al router dentro del dominio OSPF para facilitar la identificación de vecinos y el cálculo de la topología.
* **`network <red> <wildcard> area <id_área>`** *(Cisco IOS - Configuración de Router)*: Indica qué interfaces del router participarán en el proceso OSPF y qué redes se anunciarán a los vecinos dentro del área especificada (en este caso, `area 0`).
* **`show ip ospf neighbor`** *(Cisco IOS - Modo Privilegiado)*: Muestra el estado de las adyacencias establecidas con los routers vecinos directamente conectados, confirmando que la sincronización de bases de datos ha finalizado (`FULL`).
* **`show ip route`** *(Cisco IOS - Modo Privilegiado)*: Muestra la tabla de enrutamiento IPv4, identificando con el código **`O`** las rutas aprendidas dinámicamente mediante OSPF junto con su distancia administrativa (`110`) y su métrica de coste acumulado.

---

## 5. Conceptos Teóricos

* **Protocolo OSPF (*Open Shortest Path First*):** Protocolo de enrutamiento dinámico de **estado de enlace** (*Link-State*) estándar abierto (RFC 2328) que utiliza el algoritmo **SPF (Dijkstra)** para construir un mapa completo de la topología dentro de un área y calcular la ruta libre de bucles más corta hacia cada destino. Tiene una **distancia administrativa por defecto de 110**.
* **Métrica de Coste en OSPF:** A diferencia de protocolos vector-distancia como RIP (que cuentan saltos), OSPF calcula la mejor ruta sumando el **coste** de cada enlace de salida según su ancho de banda ($\text{Coste} = \frac{10^8}{\text{Ancho de banda en bps}}$). En una topología donde todos los enlaces tienen igual ancho de banda, el camino directo `R1 → R3` presenta menor coste acumulado que `R1 → R2 → R3`, por lo que es elegido como ruta principal mientras la ruta vía `R2` queda disponible como respaldo ante fallos.
* **Máscara Wildcard:** Máscara inversa de 32 bits utilizada en Cisco IOS para indicar qué bits de una dirección de red deben coincidir exactamente (`0`) y qué bits pueden variar (`1`). Se obtiene restando la máscara de subred a `255.255.255.255` (ej. para `/24` es `0.0.0.255`; para `/30` es `0.0.0.3`).