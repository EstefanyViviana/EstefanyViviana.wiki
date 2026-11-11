## Hypervisor
> Bare metal: Servidor que aún no está virtualizada.
> En un servidor bare metal no sé quiere correr multiples aplicaciones, un problema asociado son los puertos de red y red TCP, capa de transporte.

> "Santa trinidad" : HS>OS>APP, Relación 1 a 1. Si seguimos ese concepto para bare metal estaremos sobredimensionando los recursos para solo una aplicación.

Solución: La solución es virtualizar los recursos físicos disponibles y el tipo de software que me permite realizar esto es el hipervisor. Lo cual me permite instalar muchas instancias de MV.\
El hypervisor crea un ambiente único para cada instancia de MV, le hace creer a cada instancia de MV que tienen esos recursos disponibles solo para cada MV. 

## Tipos de Hypervisor:
* Tipo 1 : Directo cargado al hardware como: Hyper-v, ESxi. Proxmox, KVM. Para features empresariales. 
* Tipo 2 : Este es cargado sobre el S.O (Windows, Linux) como: Virtual box, vmware, fusion, parallels. Para labs y pruebas. 

> Rack de caja de pizza, más largos que anchos. 

## Comparativa configuración tradicional aplicación vs virtualización. 

<img width="594" height="330" alt="image" src="https://github.com/user-attachments/assets/0c822bf0-b33f-4b4d-b74c-822e4c8abb97" />\
Tomada de Papo Network

> Local Storage en el host, en el caso de los host para virtualizar. 



