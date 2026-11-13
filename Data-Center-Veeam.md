1. [[Clase 1: Arquitectura Jerárquica y Diseño de Redes]]
# 

---

## 1. Arquitectura Jerárquica de Red (Modelo de 3 Capas)

El modelo de diseño jerárquico permite construir redes escalables, fiables y fáciles de administrar dividiendo la infraestructura en capas bien definidas.

```
                  +-----------------------------------+
                  |            CAPA CORE              |
                  |  (Conmutación de alta velocidad)  |
                  +-----------------------------------+
                                    |
                                    |
                  +-----------------------------------+
                  |        CAPA DE DISTRIBUCIÓN       |
                  |  (Enrutamiento, ACLs, Políticas)  |
                  +-----------------------------------+
                                    |
                                    |
                  +-----------------------------------+
                  |          CAPA DE ACCESO           |
                  | (Conexión de dispositivos finales)|
                  +-----------------------------------+
```

### Funciones por Capa

1. **Capa Core (Núcleo):**
   * **Objetivo principal:** Transporte masivo y ultrarrápido de paquetes sin demoras.
   * **Características:** Alta disponibilidad, máxima redundancia, conmutación de Capa 2/Capa 3 pura sin inspección densa de paquetes.
   * **Evita:** Filtros complejos (ACLs), inspección de seguridad o manipulación de tráfico que ralentice el reenvío.

2. **Capa de Distribución:**
   * **Objetivo principal:** Punto de agregación para la capa de acceso y delimitación de dominios de difusión.
   * **Características:** 
     * Enrutamiento entre VLANs (Inter-VLAN Routing).
     * Aplicación de políticas de seguridad (Listas de Control de Acceso / ACLs).
     * Calidad de Servicio (QoS).
     * Definición de fronteras de broadcast y agregación de rutas.

3. **Capa de Acceso:**
   * **Objetivo principal:** Conectar a los usuarios finales y dispositivos periféricos a la red.
   * **Características:** 
     * Asignación de VLANs y segmentación.
     * Seguridad de puertos (*Port Security*, *802.1X*, *DHCP Snooping*).
     * Suministro de energía sobre Ethernet (*PoE/PoE+*).

---

### Problemas con el Modelo Preventivo en Cascada y Limitaciones de STP

Cuando la topología conecta múltiples switches de acceso en serie (cadena/cascada) en lugar de conectarlos directamente en estrella a la capa de distribución, surgen fallas graves:

```
[Distribución]
      |
  [Switch 1] --- [Switch 2] --- [Switch 3] --- ... --- [Switch N] (Cascada excesiva)
```

1. **Límite de Radio en STP (Diameter limit):**
   * El protocolo *Spanning Tree Protocol* (STP) asume por defecto un radio de red máximo de **7 saltos** (propaga el mensaje BPDU con parámetros de tiempo como *Max Age* y *Hello Time* calculados para esa distancia).
   * Cuando la cadena de switches supera los 7 saltos, las tramas BPDU caducan antes de recorrer toda la red.

2. **Formación de Bucles (Loops):**
   * Al fallar la llegada a tiempo de las BPDUs, STP no detecta la topología completa. 
   * Los enlaces de respaldo no se bloquean adecuadamente, activando trayectorias duplicadas y generando **tormentas de broadcast (broadcast storms)** que colapsan la red.

3. **Estrategia Preventiva:**
   * Rediseñar la topología a **Estrella Extendida** (cada switch de acceso conectado directamente a dos switches de distribución).
   * Migrar la capa de distribución y acceso a enlaces de **Capa 3 (Routing en el acceso)** para eliminar el uso de STP.
   * Implementar tecnologías de agregación multichasis (M-LAG/vPC) o apilamiento (*Stacking*).

---

## 2. Metodología de Diseño de Redes

Un proceso estructurado asegura que la infraestructura responda a las necesidades del negocio a corto y largo plazo (siguiendo marcos como **PPDIOO** de Cisco).

```
   +--------------------+
   | 1. Requerimientos  |
   +--------------------+
             |
             v
   +--------------------+
   | 2. Diseño Lógico   |
   +--------------------+
             |
             v
   +--------------------+
   | 3. Diseño Físico   |
   +--------------------+
             |
             v
   +--------------------+
   | 4. Validación / PoC|
   +--------------------+
```

1. **Análisis de Requerimientos:**
   * Levantamiento de información empresarial (crecimiento proyectado, nivel de SLA/disponibilidad requerido).
   * Perfil del tráfico: Patrones de tráfico **Norte-Sur** (cliente a servidor/internet) vs. **Este-Oeste** (servidor a servidor).

2. **Diseño Lógico:**
   * Plan de direccionamiento IP (IPv4 / IPv6).
   * Estructura de VLANs y dominios de difusión.
   * Selección del protocolo de enrutamiento (OSPF, EIGRP, BGP).
   * Definición del modelo de redundancia y seguridad.

3. **Diseño Físico:**
   * Selección de modelos de hardware (Switches, Routers, Firewalls).
   * Especificaciones del cableado estructurado (Cat 6A, Fibra Óptica Monomodo/Multimodo).
   * Dimensionamiento de energía (UPS, fuentes redundantes) y climatización en racks.

4. **Prueba de Concepto y Validación (PoC):**
   * Simulación o implementación en laboratorio para verificar tiempos de convergencia, fallover y rendimiento antes de la fase de despliegue.

---

## 3. Redes en el Data Center

### Modelo Tradicional de Data Center (3 Capas)

En entornos de centros de datos clásicos, el modelo se adapta especificando roles orientados a servidores:

* **Core de Data Center:** Interconexión de alta velocidad entre múltiples módulos o PODs de servidores, almacenamiento (SAN) y borde hacia Internet/WAN.
* **Agregación:** Equivalente a la capa de distribución. Aquí se consolidan los servicios avanzados de red (Firewalls, Balanceadores de Carga - ADC, Inspección IDS/IPS).
* **Acceso:** Conexión directa a los bastidores de servidores física y virtualmente.
  * *Top of Rack (ToR):* Switch instalado en la parte superior del rack de servidores.
  * *End of Row (EoR):* Switch centralizado para toda la fila de racks.

> **Nota de tendencia:** En Data Centers modernos se adopta la arquitectura **Leaf-Spine** (de 2 capas) utilizando protocolos como **VXLAN y EVPN** para ofrecer latencia determinista y soportar eficientemente el tráfico Este-Oeste masivo.

---

## 4. Diseño de Switching de Alta Disponibilidad (HA con 2 Switches)

Para eliminar los puntos únicos de falla (SPOF) utilizando un par de switches sin crear bucles de Capa 2:

```
          [Switch HA 1] <==== Enlace de Control ====> [Switch HA 2]
                \                                         /
                 \                                       /
                  +======== LACP / EtherChannel ========+
                                     |
                             [Servidor / Client]
```

### Tecnologías Principales de Alta Disponibilidad

1. **Stacking (Apilamiento Físico):**
   * **Mecanismo:** Varios switches se conectan mediante un cable backplane dedicado y operan como un **único switch lógico**.
   * **Plano de Control:** Unificado (un solo switch maestro gestiona el plano de control y la IP de administración).

2. **M-LAG / vPC (Multi-Chassis Link Aggregation / Virtual PortChannel):**
   * **Mecanismo:** Permite crear un enlace agregador (LACP) conectado a dos switches físicos independientes.
   * **Plano de Control:** Independiente (cada switch mantiene su propia CPU y archivo de configuración).
   * **Ventajas:**
     * Arquitectura **Activo-Activo** (aprovecha todo el ancho de banda sin bloquear puertos).
     * **Redundancia:** Si un switch falla, el tráfico conmuta de inmediato por el otro miembro del enlace multichasis.
     * **Eliminación de STP:** Al ver el cliente a los dos switches como uno solo a nivel de LACP, STP no detecta bucles y deja todos los enlaces activos.

3. **FHRP (First Hop Redundancy Protocols):**
   * Utilizado cuando la redundancia se requiere en el gateway por defecto (Capa 3).
   * Protocolos: **HSRP** (Cisco), **VRRP** (Estándar abierto), **GLBP** (Balanceo de carga activo).
   * Proporcionan una IP y dirección MAC virtual compartida entre ambos switches.