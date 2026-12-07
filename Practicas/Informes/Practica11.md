# Memoria Técnica — Práctica 11: Traducción Estática de Direcciones de Red (NAT Estática)

## 1. Propósito
Configuración, verificación y auditoría de **NAT Estática (*Static Network Address Translation*)** en un router de frontera Cisco IOS mediante **Cisco Packet Tracer**, estableciendo un mapeo bidireccional permanente uno a uno (`1:1`) entre la dirección IPv4 privada de un servidor web corporativo interno y una dirección IPv4 pública dedicada para permitir su acceso desde Internet sin exponer el direccionamiento interno de la red local.

---

## 2. Tabla de Direccionamiento

| Dispositivo | Modelo | Interfaz | Dirección IPv4 | Máscara de Subred | Default Gateway | Rol / Dominio NAT |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SRV_WEB** | Server-PT | `FastEthernet0` | `192.168.10.50` | `255.255.255.0` | `192.168.10.1` | Servidor interno (`Inside Local`) |
| **SW1** | 2960-24TT | `Fa0/1`, `Gi0/1` | No requiere (Capa 2) | No aplica | No aplica | Conmutador de acceso LAN |
| **R_EDGE** | 2911 | `GigabitEthernet0/0` | `192.168.10.1` | `255.255.255.0` | No aplica | Interfaz interna (`ip nat inside`) |
| **R_EDGE** | 2911 | `GigabitEthernet0/1` | `209.165.200.226` | `255.255.255.248` | No aplica | Interfaz pública (`ip nat outside`) |
| **R_ISP** | 2911 | `GigabitEthernet0/0` | `209.165.200.225` | `255.255.255.248` | No aplica | Enlace WAN hacia `R_EDGE` |
| **R_ISP** | 2911 | `GigabitEthernet0/1` | `8.8.8.1` | `255.255.255.0` | No aplica | Gateway red externa (Internet) |
| **PC_EXTERNO** | PC-PT | `FastEthernet0` | `8.8.8.10` | `255.255.255.0` | `8.8.8.1` | Cliente externo (`Outside Global`) |

* **Dirección IPv4 Pública asignada para NAT Estática (`Inside Global`):** `209.165.200.227` (perteneciente al bloque `/29` del enlace público).

---

## 3. Procedimiento y Desarrollo

### 3.1. Montaje de la topología y conectividad base
1. Se desplegó la topología dividida en dos dominios claramente diferenciados: la red interna privada (`192.168.10.0/24`) compuesta por `SRV_WEB`, `SW1` y la interfaz interna de `R_EDGE`, y la red externa pública simulando Internet a través de `R_ISP` y `PC_EXTERNO` (`8.8.8.0/24`).
2. Se configuró el direccionamiento IPv4 estático en todos los nodos conforme a la tabla de direccionamiento y se personalizó el servicio **HTTP** en `SRV_WEB`.
3. En `R_EDGE` se configuró una **ruta estática por defecto** (`0.0.0.0 0.0.0.0`) apuntando hacia el salto siguiente del operador (`209.165.200.225`), verificando que `R_ISP` careciera de rutas hacia el rango privado `192.168.10.0/24` (simulando el comportamiento real de los routers troncales de Internet, que descartan el tráfico dirigido a direcciones RFC 1918).

![Topología física de la Práctica 11 y configuración de ruta por defecto en R_EDGE](../Capturas/topologia_p11.png)

### 3.2. Definición de dominios NAT y mapeo estático en R_EDGE
1. Se asignaron los roles de traducción en las interfaces de frontera de `R_EDGE`: `ip nat inside` en `GigabitEthernet0/0` (lado LAN) e `ip nat outside` en `GigabitEthernet0/1` (lado ISP).
2. Mediante el comando global `ip nat inside source static 192.168.10.50 209.165.200.227`, se estableció el mapeo estático permanente entre la dirección interna del servidor (`Inside Local`) y su dirección pública asignada (`Inside Global`).

![Interfaces inside/outside en R_EDGE](../Capturas/nat_translations.png)

### 3.3. Pruebas de validación y auditoría de traducciones
1. **Aislamiento del direccionamiento privado:** Desde `PC_EXTERNO` (`8.8.8.10`), se intentó realizar un `ping` y una petición web directamente hacia la IP privada `192.168.10.50`, comprobando que `R_ISP` rechazaba los paquetes al no existir rutas hacia redes privadas.
2. **Acceso público mediante NAT Estática:** Desde el navegador web de `PC_EXTERNO`, se accedió a `http://209.165.200.227`, verificando que `R_EDGE` interceptaba la petición en su interfaz externa, traducía la IP de destino `209.165.200.227` por `192.168.10.50` y entregaba correctamente la página corporativa alojada en `SRV_WEB`.
3. **Auditoría en CLI:** Se ejecutaron `show ip nat translations` y `show ip nat statistics` en `R_EDGE`, confirmando tanto la entrada estática permanente (`---`) como la entrada de sesión TCP activa generada durante la conexión HTTP de `8.8.8.10` y el incremento de traducciones exitosas (`hits`).

![Acceso web desde PC_EXTERNO a http://209.165.200.227](../Capturas/web_access.png)
![Salida de show ip nat statistics](../Capturas/nat_statistics.png)

---

## 4. Comandos Utilizados

* **`ip route 0.0.0.0 0.0.0.0 <ip-siguiente-salto>`** *(Cisco IOS - Configuración Global)*: Define la ruta estática por defecto en el router de frontera para encaminar todo el tráfico con destino a Internet hacia el router del proveedor de servicios (`R_ISP`).
* **`ip nat inside`** *(Cisco IOS - Configuración de Interfaz)*: Marca la interfaz física o subinterfaz conectada a la red local privada como dominio interno de origen para las traducciones NAT.
* **`ip nat outside`** *(Cisco IOS - Configuración de Interfaz)*: Marca la interfaz conectada a la red pública o ISP como dominio externo de salida para las traducciones NAT.
* **`ip nat inside source static <ip-privada> <ip-publica>`** *(Cisco IOS - Configuración Global)*: Crea una entrada permanente en la tabla NAT que traduce de forma bidireccional una dirección *Inside Local* hacia una dirección *Inside Global* específica.
* **`show ip nat translations`** *(Cisco IOS - Modo Privilegiado)*: Muestra la tabla de traducciones NAT activas y estáticas, detallando protocolo y las cuatro direcciones asociadas (*Inside global*, *Inside local*, *Outside local* y *Outside global*).
* **`show ip nat statistics`** *(Cisco IOS - Modo Privilegiado)*: Presenta el resumen de interfaces configuradas como *inside* y *outside*, el total de traducciones activas y los contadores de aciertos (*hits*) y fallos (*misses*).

---

## 5. Conceptos Teóricos

* **NAT Estática (*Static NAT*):** Mecanismo de traducción de direcciones que establece una correspondencia fija uno a uno (`1:1`) entre una dirección IPv4 privada y una dirección IPv4 pública. Resulta imprescindible cuando un recurso interno (como un servidor web, de correo o VPN) debe ser accesible de forma predecible desde Internet mediante una IP pública constante.
* **Terminología de Direcciones NAT en Cisco IOS:** Cisco clasifica cada dirección IP según su ubicación física (*Inside* para la red propia, *Outside* para la red externa) y según la perspectiva de red (*Local* vista desde la red interna, *Global* vista desde Internet):
  * **Inside Local (`192.168.10.50`):** Dirección IP privada real asignada al host dentro de la LAN.
  * **Inside Global (`209.165.200.227`):** Dirección IP pública válida con la que el host interno es identificado desde Internet.
  * **Outside Global (`8.8.8.10`):** Dirección IP pública real asignada al host remoto en la red externa.
  * **Outside Local (`8.8.8.10`):** Dirección IP con la que el host externo es visto desde la red interna (coincide con *Outside Global* cuando no se realiza traducción sobre las direcciones externas).