# Informe Práctica 10: Listas de Control de Acceso Estándar (ACL) en Cisco IOS

## 1. Propósito
Diseño, configuración y verificación de una política de seguridad perimetral en Capa 3 mediante **Listas de Control de Acceso Estándar (ACL)** en Cisco IOS. Se interconectaron dos subredes (`192.168.10.0/24` para equipos clientes y `192.168.20.0/24` para servidores internos) a través de un router (`R1`), aplicando una ACL numerada en la interfaz de salida más cercana al destino para bloquear selectivamente el acceso de un host específico (`PC1`) mientras se permite el tráfico legítimo del resto de la red (`PC0`).

---

## 2. Tabla de Direccionamiento

| Dispositivo | Modelo | Interfaz | Dirección IPv4 | Máscara de Subred | Default Gateway | Política de Acceso |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | 2911 | GigabitEthernet0/0 | `192.168.10.1` | `255.255.255.0` | No aplica | Sin filtro |
| **R1** | 2911 | GigabitEthernet0/1 | `192.168.20.1` | `255.255.255.0` | No aplica | `ip access-group 1 out` |
| **SW1** | 2960-24TT | Gi0/1, Fa0/1–Fa0/2 | No requiere (Capa 2) | No aplica | No aplica | No aplica |
| **SW2** | 2960-24TT | Gi0/1, Fa0/1 | No requiere (Capa 2) | No aplica | No aplica | No aplica |
| **PC0** | PC-PT | FastEthernet0 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` | **Permitido** (`permit any`) |
| **PC1** | PC-PT | FastEthernet0 | `192.168.10.20` | `255.255.255.0` | `192.168.10.1` | **Bloqueado** (`deny host`) |
| **Server0** | Server-PT | FastEthernet0 | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` | Destino protegido |

---

## 3. Procedimiento y Desarrollo

### 3.1. Montaje físico, direccionamiento y conectividad inicial
1. Se desplegaron en el área de trabajo dos equipos clientes (`PC0` y `PC1`) conectados a `SW1`, un servidor (`Server0`) conectado a `SW2` y un router central (`R1`) interconectando ambos conmutadores mediante cable de cobre directo (*Copper Straight-Through*).
2. Se configuraron las direcciones IPv4 estáticas y puertas de enlace en los equipos finales y se levantaron las interfaces `Gi0/0` (`192.168.10.1/24`) y `Gi0/1` (`192.168.20.1/24`) en `R1`.
3. Antes de aplicar restricciones, se verificó mediante `ping` que tanto `PC0` como `PC1` alcanzaban correctamente a `Server0` (`192.168.20.10`).

![Topología de red con filtrado ACL](../Capturas/topologia_p10.png)
![Prueba previa de conectividad pc0](../Capturas/ping_prev_pc0.png)
![Prueba previa de conectividad pc1](../Capturas/ping_prev_pc1.png)

### 3.2. Creación y aplicación de la ACL Estándar en `R1`
1. En modo de configuración global de `R1`, se creó la ACL estándar numerada **`1`** mediante dos sentencias ordenadas secuencialmente:
   * `access-list 1 deny host 192.168.10.20` (bloquea explícitamente el tráfico procedente de `PC1`).
   * `access-list 1 permit any` (permite el resto del tráfico evitando el bloqueo total por la denegación implícita).
2. Siguiendo la regla de ubicación para ACLs estándar, se vinculó la lista en sentido de salida (`out`) sobre la interfaz `GigabitEthernet0/1` (`ip access-group 1 out`), que conecta directamente con la red de destino `192.168.20.0/24`.

![Configuración CLI de la ACL estándar y aplicación en Gi0/1](../Capturas/config_acl.png)

### 3.3. Verificación del filtrado y auditoría de contadores
1. Desde `PC1` (`192.168.10.20`), se ejecutó `ping 192.168.20.10`, comprobando que el router rechazaba los paquetes con el mensaje `Destination host unreachable`.
2. Desde `PC0` (`192.168.10.10`), se ejecutó `ping 192.168.20.10`, verificando que el tráfico legítimo seguía fluyendo sin interrupciones (`0% loss`).
3. Finalmente, se ejecutó `show access-lists` en `R1` para auditar los contadores de coincidencias (*matches*) registrados en cada entrada de la lista de control de acceso.

![Pruebas ping desde PC0](../Capturas/ping_pos_pc0.png)
![Pruebas ping desde PC1](../Capturas/ping_pos_pc1.png)
![Salida de show access-lists](../Capturas/show_acl.png)

---

## 4. Comandos Utilizados

* **`access-list <1-99> {deny | permit} <origen> [wildcard]`** *(Cisco IOS - Configuración Global)*: Crea una entrada (ACE) dentro de una ACL estándar numerada filtrando exclusivamente en función de la dirección IPv4 de origen del paquete. La palabra clave `host <ip>` equivale a utilizar la máscara wildcard `0.0.0.0`, mientras que `any` equivale a `0.0.0.0 255.255.255.255`.
* **`ip access-group <número> {in | out}`** *(Cisco IOS - Configuración de Interfaz)*: Activa y aplica una ACL previamente creada sobre una interfaz específica del router en sentido entrante (`in`) o saliente (`out`).
* **`show access-lists`** *(Cisco IOS - Modo Privilegiado)*: Muestra todas las listas de control de acceso configuradas en el dispositivo, el orden numérico de sus secuencias (`10`, `20`...) y el número exacto de paquetes que han coincidido (`matches`) con cada regla.

---

## 5. Conceptos Teóricos

* **ACL Estándar (*Standard Access Control List*):** Lista de reglas secuenciales en Cisco IOS (numeradas del `1` al `99` y del `1300` al `1999`) que evalúa únicamente la **dirección IPv4 de origen** de los paquetes. Debido a que no inspecciona la IP de destino ni los puertos de transporte, debe colocarse **lo más cerca posible del destino** para evitar bloquear inadvertidamente el acceso del host filtrado hacia otras subredes legítimas.
* **Procesamiento Top-Down y Denegación Implícita (`implicit deny any`):** El router compara cada paquete con las reglas de la ACL en orden estricto de arriba hacia abajo; en cuanto encuentra la primera coincidencia, ejecuta la acción (`permit` o `deny`) y deja de evaluar el resto de líneas. Al final de toda ACL existe una instrucción invisible `deny any` que descarta cualquier paquete que no haya coincidido con ninguna regla anterior, motivo por el cual es imprescindible incluir una sentencia explícita `permit any` cuando solo se desea bloquear a un equipo concreto.