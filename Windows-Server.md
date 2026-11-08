# Fundamentos de virtualización

Antecedentes: Antes era "un servidor, una aplicación": se malgastaba energía en recursos que no se utilizaban, como CPU y memoria.


Virtualización: Crea versiones virtuales de recursos físicos, como servidores, redes y almacenamiento. 
Hypervisor: Es el software que crea y ejecuta máquinas virtuales y asigna recursos. 
Virtual Machine: Una computadora simulada con su propio sistema operativo, aislada de las demás. 

Capa 1, hardware físico (máquina real (CPU, RAM, disco, red)
Capa 2, hipervisor: Se instala sobre el hardware, divide los recursos y los reparte entre las VMs.
Capa 3, Máquinas Virtuales: VM 1, VM 2, VM 3, todas en el mismo hardware físico y con diferente sistemas operativos.

//El procesador debe tener VT-x ó AMD-V activado en el BIOS/UEFI del equipo. 

