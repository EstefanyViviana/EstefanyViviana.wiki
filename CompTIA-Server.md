# 🖥️ Apuntes: Administración de Servidores e Infraestructura de Red

Este repositorio contiene mis notas de estudio sobre arquitectura de servidores, servicios fundamentales de red, seguridad perimetral y modelos de despliegue (físico, virtual y nube), alineados con los objetivos de la certificación **CompTIA Server+ (SK0-005)**.

---

## 📋 Tabla de Contenidos
1. [Hardware de Servidores y Continuidad de Negocio](#1-hardware-de-servidores-y-continuidad-de-negocio)
2. [Arquitectura Cliente-Servidor y Mapa de Roles](#2-arquitectura-cliente-servidor-y-mapa-de-roles)
3. [Servicios de Red, Puertos y Seguridad](#3-servicios-de-red-puertos-y-seguridad)
4. [Servidores de Archivos y Web](#4-servidores-de-archivos-y-web)
5. [Arquitectura de Aplicaciones Modernas y Despliegue](#5-arquitectura-de-aplicaciones-modernas-y-despliegue)

---

## 1. Hardware de Servidores y Continuidad de Negocio

### Factores de Forma y Componentes Clave
* **Factores de forma:** Servidores compactos y de montaje en rack (*Rack Mount* con estructura estándar, ej. Dell PowerEdge).
* **Componentes principales:**
  * *Bare Metal* e hipervisores.
  * CPU y módulos de memoria RAM.
  * Tarjetas de interfaz de red (NIC integradas y expandibles).
  * Controladoras RAID y unidades de almacenamiento (discos duros / SSD).

### Dominios del Examen CompTIA Server+ (SK0-005)
| Dominio | Tema | Peso en el Examen |
| :--- | :--- | :---: |
| **1.0** | Instalación y gestión de hardware de servidor | 18% |
| **2.0** | Administración de servidores | 30% |
| **3.0** | Seguridad y recuperación ante desastres | 24% |
| **4.0** | Resolución de problemas (*Troubleshooting*) | 28% |

### Planes de Continuidad
* **BCP (*Business Continuity Plan*):** Plan estratégico para mantener las operaciones críticas del negocio durante una interrupción.
* **BIA (*Business Impact Analysis*):** Análisis de impacto al negocio para identificar sistemas críticos y tiempos máximos de inactividad tolerables.
* **DRP (*Disaster Recovery Plan*):** Plan técnico para restaurar la infraestructura de TI tras un desastre (ej. conmutación por error entre *Sistema A* y *Sistema B*).

---

## 2. Arquitectura Cliente-Servidor y Mapa de Roles

Un servidor entrega servicios y contenidos de forma centralizada a múltiples estaciones de trabajo simultáneamente a través de la red.

### Flujo de Peticiones Comunes
* *"Necesito una dirección IP"* $\rightarrow$ **Servidor DHCP**
* *"¿Quién es `www.google.com`?"* $\rightarrow$ **Servidor DNS**
* *"Ábreme este documento"* $\rightarrow$ **Servidor de Archivos**
* *"Muéstrame esta página"* $\rightarrow$ **Servidor Web**

### Proceso DORA (Asignación Dinámica de IP en DHCP)
1. **D - Discover** *(Cliente $\rightarrow$ Broadcast)*: El cliente busca servidores DHCP disponibles en la red.
2. **O - Offer** *(Servidor $\rightarrow$ Cliente)*: El servidor ofrece una dirección IP disponible.
3. **R - Request** *(Cliente $\rightarrow$ Servidor)*: El cliente acepta y solicita formalmente la IP ofrecida.
4. **A - Acknowledge** *(Servidor $\rightarrow$ Cliente)*: El servidor confirma y entrega la concesión (*lease*) de la IP.

### Mapa de Roles de Servidor
* **Infraestructura:** NTP, DNS, DHCP.
* **Directorio:** Active Directory Domain Services (AD DS).
* **Archivos:** File Server.
* **Web:** IIS, Apache, NGINX (atienden peticiones HTTP/HTTPS).
* **Aplicación:** Lógica de negocio (ej. procesamiento de pagos).
* **Base de Datos:** SQL Server, MySQL, PostgreSQL (persistencia de datos).

---

## 3. Servicios de Red, Puertos y Seguridad

### Capas de Red y Buenas Prácticas
* **Capa 1 (Red Corporativa / Interna):** Aloja los servidores internos, incluyendo el **NTP interno** (por seguridad, los clientes deben sincronizar su reloj contra un servidor interno) y el **DNS interno**.
* **Capa 2 (Firewall / Perímetro):** Separa la red corporativa de redes externas (Internet / *DNS Forwarders*).
  > ⚠️ **Nota de Troubleshooting:** Si un firewall bloquea el puerto **UDP 53**, fallará la resolución de nombres (DNS), haciendo que los servicios parezcan caídos para los usuarios aunque el servidor web esté funcionando correctamente.

### Tabla de Protocolos y Puertos Esenciales
| Servicio / Protocolo | Transporte / Puerto | Función Principal |
| :--- | :---: | :--- |
| **DHCP** | `UDP 67 / 68` | Asignación dinámica de direcciones IP |
| **DNS** | `UDP / TCP 53` | Resolución de nombres de dominio a IP |
| **NTP** | `UDP 123` | Sincronización de hora en todos los equipos |
| **HTTP** | `TCP 80` | Tráfico web estándar |
| **HTTPS** | `TCP 443` | Tráfico web cifrado y seguro |
| **SSH** | `TCP 22` | Administración remota segura (CLI) |
| **RDP** | `TCP 3389` | Escritorio remoto (Windows) |
| **LDAP** | `TCP / UDP 389` | Consultas a servicios de directorio (AD) |
| **SMB** | `TCP 445` | Compartición de archivos e impresoras en red |

---

## 4. Servidores de Archivos y Web

### Servidores de Archivos (*File Servers*)
* Permiten definir **cuotas de espacio** para las estaciones de trabajo y controlar **permisos granulares** (lectura, escritura, ejecución) por departamentos (ej. *Ventas, Finanzas, RR. HH. - Confidencial*).
* En **Windows Server**, la seguridad combina la identidad de **Active Directory (AD)** con permisos de sistema de archivos **NTFS** y el protocolo de red **SMB**.

### Comparativa de Servidores Web
Entregables estáticos (HTML, CSS, imágenes) y puerta de entrada a aplicaciones:

| Servidor Web | Plataforma | Características Principales |
| :--- | :--- | :--- |
| **IIS** *(Internet Information Services)* | Windows Server | Se instala como rol nativo; integración directa con Active Directory y .NET. |
| **Apache HTTP Server** | Multiplataforma (Linux/Win) | Código abierto, altamente flexible y extensible mediante módulos. |
| **NGINX** | Multiplataforma (Linux/Win) | Alto rendimiento y baja huella de memoria; ideal para alta concurrencia, *proxy inverso* y *balanceo de carga*. |

---

## 5. Arquitectura de Aplicaciones Modernas y Despliegue

### Arquitectura en Capas (Ejemplo: E-Commerce)
```text
[Cliente: Navegador / App] 
       │  (1. Envía petición HTTP/HTTPS)
       ▼
[Servidor Web (Front-End)] 
       │  (2. Muestra interfaz y catálogo de productos)
       ▼
[Servidor de Aplicaciones (Back-End)] 
       │  (3. Ejecuta lógica de negocio / procesa pago)
       ▼
[Base de Datos (SQL / NoSQL)] 
          (4. Guarda y confirma el pedido)
```

### Modelos de Infraestructura
El rol lógico del servidor es el mismo sin importar dónde se aloje:
* **Físico (*On-Premises*):** Hardware dedicado instalado en el centro de datos local.
* **Virtual:** Múltiples máquinas virtuales (VM) ejecutándose sobre un hipervisor que reparte recursos físicos (`vCPU`, `RAM`, almacenamiento).
* **Nube Pública (*Cloud*):** Infraestructura bajo demanda alojada en proveedores externos (AWS, Azure, GCP) con esquema de **pago por uso / tiempo de encendido**.