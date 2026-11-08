# Fundamentos de virtualización

Antecedentes: Antes era "un servidor, una aplicación": se malgastaba energía en recursos que no se utilizaban, como CPU y memoria.


Virtualización: Crea versiones virtuales de recursos físicos, como servidores, redes y almacenamiento.\
Hypervisor: Es el software que crea y ejecuta máquinas virtuales y asigna recursos.\
Virtual Machine: Una computadora simulada con su propio sistema operativo, aislada de las demás. 

Capa 1, hardware físico (máquina real (CPU, RAM, disco, red).\
Capa 2, hipervisor: Se instala sobre el hardware, divide los recursos y los reparte entre las VMs.\
Capa 3, Máquinas Virtuales: VM 1, VM 2, VM 3, todas en el mismo hardware físico y con diferente sistemas operativos.


> El procesador debe tener VT-x ó AMD-V activado en el BIOS/UEFI del equipo. 

## Tipos de Hypervisor
* Tipo 1 : Bare metal, directo sobre el hardware, como Microsoft Hyper-V, VMWare ESXi, KVM. Usado en centro de datos y servidores\
* Tipo 2 : Hosted, como un programa sobre Windows, macOS , Linux, como lo son VMwa Workstation, Oracle VirtualBox

> VMware ESXi/Worksation (Tipo 1/ Tipo 2) : ESXi en servidores y workstation es gratis.\
> Proxmox VE (Tipo 1 KVM) código abierto.\
> Microsoft Hyper-V (Tipo 1): Windows server y windows 11, pro , enterprise, education.\
> VirtualBox (Tipo 2) código abierto, corre en win, macOS, Linux, opción lab.\
> KVM (Tipo 1) código abierto, integrado a Linux desde el 2007, covierte a linux en hipervisor.

## ¿VM ó Contenerdor?
|          | Virtual Machine | Container |
|:--------:| :-------------: | :-------: |
|SO|Incluye su propio SO y kernel|Comparte kernel del SO anfitrión|
|Peso Arranque|Más pesada, tarda en arrancar|Más liviano, arranca rápido|

## Beneficios
* Menos servidores, energía y espacio. 
* Aislamiento, un fallo en un MV no afecta el resto.
* Rápidez, un servidor se crea en minutos.
* Seguridad, snapshot lo que permite volver atrás si algo sale mal.



