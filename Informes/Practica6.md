# Informe Práctica 6: Configuración de un Servidor DNS y Web (con integración DHCP)

## 1. Propósito
Implementación y verificación de un servicio de resolución de nombres de dominio (**DNS**) integrado junto al servicio **DHCP** en un único servidor de infraestructura (`Server0`, `192.168.1.2`), configurando registros de tipo **A** (*Address Record*) para traducir nombres de dominio amigables a direcciones IPv4 y permitiendo que los clientes configurados dinámicamente accedan mediante navegador web y utilidades de diagnóstico hacia un servidor HTTP interno (`Web_Server`).

---

## 2. Tabla de Direccionamiento

| Dispositivo | Modelo | Interfaz | Modo IP | Dirección IPv4 | Máscara de Subred | Default Gateway | DNS Server |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Server0 (DHCP/DNS)** | Server-PT | FastEthernet0 | Estática | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` | `192.168.1.2` |
| **Web_Server** | Server-PT | FastEthernet0 | Estática | `192.168.1.3` | `255.255.255.0` | `192.168.1.1` | `192.168.1.2` |
| **Switch0** | 2960-24TT | Fa0/1 – Fa0/4 | Capa 2 | No requiere | No aplica | No aplica | No aplica |
| **PC0** | PC-PT | FastEthernet0 | **DHCP** | `192.168.1.10` *(dinámica)* | `255.255.255.0` | `192.168.1.1` | `192.168.1.2` |
| **PC1** | PC-PT | FastEthernet0 | **DHCP** | `192.168.1.11` *(dinámica)* | `255.255.255.0` | `192.168.1.1` | `192.168.1.2` |

---

## 3. Procedimiento y Desarrollo

### 3.1. Montaje físico y direccionamiento estático de los servidores
1. Partiendo de la infraestructura de la práctica anterior, se mantuvo `Server0` (`192.168.1.2/24`) como servidor centralizado de servicios de red (DHCP + DNS) y se incorporó un segundo servidor (`Web_Server`) con IP estática `192.168.1.3/24` conectado al puerto `Fa0/4` de `Switch0`.
2. Se actualizó el ámbito (*pool*) DHCP en `Server0` estableciendo el campo **DNS Server** en `192.168.1.2`, garantizando que `PC0` y `PC1` recibieran automáticamente la dirección de su propio servidor DNS al renovar su concesión IP.

![Topología de red con servidor unificado DHCP/DNS, servidor Web y clientes](../Capturas/topologia_p6.png)

### 3.2. Configuración del Servidor Web (`Web_Server`)
En la pestaña **Services → HTTP** de `Web_Server`, se verificó que los servicios HTTP y HTTPS estuvieran activos (`On`) y se editó el archivo `index.html` para personalizar la página de bienvenida del portal corporativo.

![Configuración del servicio HTTP en Web_Server](../Capturas/web_service.png)

### 3.3. Configuración de registros en el Servidor DNS (`Server0`)
En la pestaña **Services → DNS** de `Server0`, se activó el servicio (`On`) y se dieron de alta los registros de recursos de tipo **A** necesarios para asociar los nombres de dominio con sus respectivas direcciones IPv4:
* `www.universidad.edu` → `192.168.1.3` (`A Record`)
* `ns1.universidad.edu` → `192.168.1.2` (`A Record`)

![Configuración de registros DNS en Server0](../Capturas/dns_service.png)

### 3.4. Verificación mediante `nslookup`, `ping` y navegador web
1. Tras renovar la configuración DHCP en los clientes (`ipconfig /renew`), se ejecutó `nslookup www.universidad.edu` en `PC0` para comprobar que el servidor `192.168.1.2` resolvía correctamente el dominio hacia `192.168.1.3`.
2. Se lanzó un `ping www.universidad.edu`, verificando la traducción transparente del dominio a IP y la conectividad ICMP sin pérdida de paquetes.
3. Finalmente, desde el navegador web de los clientes (`Desktop → Web Browser`), se accedió a `http://www.universidad.edu`, cargando correctamente la página alojada en `Web_Server`.

![Pruebas de resolución con nslookup y ping](../Capturas/comprobacion_dns.png)
![Acceso vía navegador web](../Capturas/comprobacion_web_dns.png)

---

## 4. Comandos Utilizados

* **`ipconfig /renew`** *(Ejecutado en PC)*: Renueva la concesión DHCP en los equipos clientes para absorber el nuevo parámetro de servidor DNS (`192.168.1.2`) configurado en `Server0`.
* **`nslookup <nombre_dominio>`** *(Ejecutado en PC)*: Herramienta de diagnóstico de red que consulta directamente al servidor DNS configurado en el equipo para verificar la resolución de un nombre de dominio y mostrar tanto la dirección IP del servidor que responde (`192.168.1.2`) como la IP asociada al dominio consultado (`192.168.1.3`).
* **`ping <nombre_dominio>`** *(Ejecutado en PC)*: Ejecuta previamente una consulta DNS para traducir el nombre de dominio a su dirección IPv4 correspondiente y, a continuación, envía paquetes ICMP *Echo Request* para comprobar la conectividad con el servidor destino.

---

## 5. Conceptos Teóricos

* **Protocolo DNS (*Domain Name System*):** Sistema jerárquico y distribuido (opera habitualmente sobre el puerto **53** UDP/TCP) cuya función principal es traducir nombres de dominio legibles por humanos (como `www.universidad.edu`) en direcciones IPv4 o IPv6 numéricas que los dispositivos de red utilizan para enrutar paquetes.
* **Registro tipo A (*Address Record*):** Tipo de registro fundamental dentro de una zona DNS que vincula directamente un nombre de host o dominio con una dirección IPv4 de 32 bits.
* **Integración DHCP + DNS:** En entornos reales, el servidor DHCP es el encargado de comunicar automáticamente a todos los clientes cuál es la dirección IP de su servidor DNS preferido. Si un equipo cliente carece de servidor DNS configurado (`0.0.0.0`), la conectividad de capa de red y transporte sigue operativa usando direcciones IP directas (ej. `http://192.168.1.3`), pero falla cualquier acceso mediante nombres de dominio.