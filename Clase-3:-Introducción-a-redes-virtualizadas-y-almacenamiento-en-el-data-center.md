# Arquitectura de Red de Data Center: Virtualización, VLANs y Enrutamiento ROAS

## Contexto y Propósito del Diseño

En entornos de infraestructura y centros de datos modernos, uno de los principales retos es lograr que múltiples servicios alojados en servidores virtualizados operen de forma **aislada, segura y escalable**, sin necesidad de desplegar decenas de interfaces físicas o cables independientes por cada segmento de red.

Este diagrama modela una arquitectura híbrida que integra **virtualización de servidores** con **conmutación y enrutamiento físico**, resolviendo tres necesidades habituales de infraestructura:

1. **Segmentación lógica desde el hipervisor:** Separar el tráfico de distintas máquinas virtuales (por ejemplo, servicios de aplicación, bases de datos o gestión) desde su origen mediante redes virtuales (*VLANs / Port Groups*).
2. **Optimización de enlaces físicos (802.1Q & ROAS):** Consolidar el tráfico de múltiples VLANs a través de un único enlace físico troncal hacia el núcleo de red, delegando el enrutamiento entre subredes a un router mediante subinterfaces lógicas (*Router on a Stick*).
3. **Integración con infraestructura física dedicada:** Comunicar el clúster virtualizado con servidores físicos aislados (*bare-metal*) mediante enlaces punto a punto eficientes entre enrutadores.

---

## Flujo de Tráfico y Arquitectura por Capas

### 1. Capa de Virtualización (Clúster y Virtual Switch)
El clúster físico (*Rack - Cluster N1*) ejecuta un hipervisor que aloja tres máquinas virtuales (`VM 1`, `VM 2` y `VM 3`). 
* Cada máquina virtual está conectada a un **Port Group** específico dentro del **Virtual Switch** (`VLAN 10`, `VLAN 20` y `VLAN 30`)[cite: 5].
* El *Virtual Switch* opera estrictamente en **Capa 2**, conmutando tramas y etiquetándolas bajo el estándar **IEEE 802.1Q** antes de enviarlas por la tarjeta de red física (*NIC Uplink*) del servidor hacia el switch de acceso.

### 2. Capa de Acceso y Conmutación (Switch 1)
**Switch 1** actúa como puente de Capa 2 entre la infraestructura virtual y el enrutamiento central[cite: 5]:
* Tanto el puerto conectado al hipervisor (`ge 0/0/0`) como el puerto conectado al router (`ge 0/0/1`) están configurados en **modo troncal (`Trunk VLAN 10, 20, 30`)**.
* Al transportar únicamente tramas etiquetadas de múltiples VLANs, ninguno de estos puertos físicos requiere dirección IP.

### 3. Enrutamiento Inter-VLAN (Router 1 - Esquema ROAS)
Cuando una máquina virtual de la `VLAN 10` necesita comunicarse con otra de la `VLAN 20` o alcanzar redes externas, el tráfico sube hasta **Router 1**:
* Bajo el modelo **Router on a Stick (ROAS)**, la interfaz física `ge 0/0/0` se divide en tres **subinterfaces lógicas** encapsuladas en `802.1Q` (`ge 0/0/0.10`, `ge 0/0/0.20` y `ge 0/0/0.30`).
* Cada subinterfaz funciona como la puerta de enlace (*Default Gateway*) de su respectiva VLAN, permitiendo aplicar políticas de control de acceso (ACLs) o enrutamiento entre segmentos.

### 4. Conectividad Punto a Punto y Servidores Físicos (Router 2)
Para conectar el entorno virtualizado con el segmento de servidores físicos dedicados:
* **Router 1** y **Router 2** se interconectan mediante un enlace punto a punto con máscara **`/31`** (`11.0.0.10/31` y `11.0.0.11/31`), aplicando el estándar **RFC 3021** para aprovechar ambas direcciones IP sin desperdiciar direcciones de red ni *broadcast*.
* **Router 2** gestiona la red local `172.16.0.0/24`, donde se aloja el **Servidor de Torre** (`172.16.0.2/24`).

---

## Diagrama de red Data Center

<img 
  src="https://github.com/user-attachments/assets/4a505e8c-f266-4178-a753-20fb22ce8fb4" 
  alt="1 Diagrama red básica" 
  style="max-width: 100%; height: auto;" 
/>

## Tabla de Direccionamiento

| Dispositivo | Interfaz | VLAN / Segmento | Dirección IP | Máscara | Gateway | Rol en la Topología |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Virtual Machine 1** | Virtual NIC | VLAN 10 | `192.160.0.14` | `/24` | `192.160.0.1` | Carga de trabajo virtual (VLAN 10) |
| **Virtual Machine 2** | Virtual NIC | VLAN 20 | `190.167.0.13` | `/24` | `190.167.0.1` | Carga de trabajo virtual (VLAN 20) |
| **Virtual Machine 3** | Virtual NIC | VLAN 30 | `192.168.30.15` | `/24` | `192.168.30.1` | Carga de trabajo virtual (VLAN 30)|
| **Virtual Switch** | Port Groups | VLANs 10, 20, 30 | *Sin IP (L2)* | N/A | N/A | Segmentación virtual de tráfico |
| **Switch 1** | `ge 0/0/0` – `ge 0/0/1` | Trunk 802.1Q | *Sin IP (L2)* | N/A | N/A | Transporte troncal hacia Router 1[cite:|
| **Router 1** | `ge 0/0/0.10` | VLAN 10 | `192.160.0.1` | `/24` | N/A | Subinterfaz *Gateway* VLAN 10 |
| **Router 1** | `ge 0/0/0.20` | VLAN 20 | `190.167.0.1` | `/24` | N/A | Subinterfaz *Gateway* VLAN 20 |
| **Router 1** | `ge 0/0/0.30` | VLAN 30 | `192.168.30.1` | `/24` | N/A | Subinterfaz *Gateway* VLAN 30 |
| **Router 1** | `ge 0/0/1` | Enlace P2P | `11.0.0.10` | `/31` | N/A | Interconexión WAN/Core con Router 2 |
| **Router 2** | `ge 0/0/0` | Enlace P2P | `11.0.0.11` | `/31` | N/A | Interconexión WAN/Core con Router 1 |
| **Router 2** | `ge 0/0/1` | LAN Servidores | `172.16.0.1` | `/24` | N/A | *Gateway* red de servidores físicos |
| **Servidor de Torre** | `ge 1` | LAN Servidores | `172.16.0.2` | `/24` | `172.16.0.1` | Servidor físico dedicado (*Bare-metal*) |

---

## Conceptos Clave Aplicados
* **IEEE 802.1Q (VLAN Tagging):** Etiquetado de tramas Ethernet para transportar múltiples redes lógicas sobre un mismo enlace físico.
* **Router on a Stick (ROAS):** Enrutamiento entre VLANs utilizando subinterfaces lógicas en un único puerto físico de router.
* **Port Groups en Virtualización:** Equivalente virtual a los puertos de acceso/VLAN en un conmutador físico para aislar máquinas virtuales.
* **Subredes `/31` (RFC 3021):** Optimización del espacio de direccionamiento IPv4 en enlaces punto a punto entre enrutadores.



# Arquitectura de Red de Data Center: Redes de Almacenamiento

Las matrices de almacenamiento a menudo se denominan incorrectamente como SAN.\
SAN es la red de area de almacenamiento, es la forma en como accedemos a la matriz. 

Storage Local: Estos son propensos a fallas cuando se colocan directamente al server. 
> Los servidores actualmente no contienen storage local, se desarrollaron las matrices de arreglos de almacenamiento basadas en red (SAN). Podemos hablar de matriz hasta de 50, 70, 100 discos y dependen del proveedor y modelo implementado. Estás matrices son modulares, es decir que podemos agregar más discos.\
> Beneficios: 1. Proteger el disco y redundancia.\ 2. Mejoramos la utilización, es dedir que no de desperdicia disco.\ 3. Agregar features propias del fábricante para administrar, utilizar  y proteger los datos.\
> RAID es una tecnología utiizada para redundacia de datos dentro de servidores locales. 


## NAS: Solución casera, Sinology, QNAP, DROBO

Tipicamente son S.O y el objetivo es encender el storage y proveer ese almacenamiento a todos los dispositivos que quieran consumir almacenamiento. Usan SMB que sirve para folders y archivos en Windows. Algunos soportan RAID. 

> Es un servidor con sistema operativo que presenta almacenamiento. 

## RAID : Técnica redundacia y velocidad. 

* RAID 0: POOL (Ruleta rusa) si se pierde un disco, se pierde todo 
* RAID 5: Complementan con paridad, se sacrifica un disco y los demás se reponen ante falla. Pero en el proceso de cambio de disco falle otro y se pierda todo. 
* RAID 6: Se sacrifican 2 discos para paridad y se obtiene doble redundancia, si uno falla hay otro para tolerar fallas mientras se realiza el cambio. 


## Diferencias Claves y similitud

* NAS es un servidor con sistema operativo que comparte sus recuros de almacenamiento a quién se conencte. Usa file storage. 
> Se ve como una recurso o carpeta compartida. 

* SAN es una conexión directa a una matriz de almacenamiento y puede llegar a utilizar protocolos como ISCSI y FC, usa block storage. 
> Se ve com un disco duro directo o únidad local. 

* Como similitud ambas pueden usuar técnicas de configuración de redundancia y velocidad basadas en la tecnología RAID. 

