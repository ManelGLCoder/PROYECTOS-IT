#### 🚀 Mi Portafolio de Proyectos IT & Infraestructura

¡Hola! Soy **Manel Gisbert López**, técnico y especialista en infraestructura de TI. Bienvenido a mi repositorio central de portafolio. Aquí coordino y documento mis laboratorios prácticos, arquitecturas de hardware y gestión de sistemas. 

#### 📂 Índice de Proyectos

A continuación se detallan los proyectos y laboratorios técnicos que he desarrollado, ordenados por categorías. Cada enlace contiene la documentación técnica completa, metodologías y evidencias visuales. 

#### 🛠️ Hardware y Soporte Avanzado

* **[01_Optimización Térmica y Restauración de Rendimiento en Entorno Windows 10](./proyectos/mantenimiento-pc-w10/README.md)** 

  * **Descripción:** Auditoría técnica de rendimiento y mantenimiento correctivo/preventivo profundo sobre una arquitectura Intel/NVIDIA para mitigar problemas de degradación térmica (*thermal throttling*).
  * **Impacto Clave:** Reducción neta de **14°C** en la temperatura máxima de la CPU y eliminación de fallos por sobrecalentamiento bajo pruebas de estrés sintético (Cinebench).
  * **Core Stack:** HWiNFO64, Cinebench, FurMark, Instrumentación de precisión ESD.

  
* **[02_Reingeniería de Red Local, Fortificación de Perímetro y Despliegue de Arquitectura Zero Trust](./proyectos/reingeneria-red-local/README.md)**

  * **Descripción:** Reestructuración de topología de red doméstica mediante segmentación física en puente de Capa 2 y endurecimiento estricto basado en host (*host-based hardening*) en Capa 4 sobre un activo crítico (**Steam Machine bajo SteamOS / Arch Linux**).
  * **Impacto Clave:** Aislamiento local del 100% de dispositivos IoT/visitas, invisibilidad total (Stealth Mode) de sockets internos frente a escaneos y eliminación del Doble NAT mediante infraestructura Mesh en Modo AP.
  * **Core Stack:** `iptables` (Netfilter Kernel), `curl` síncrono, Sagemcom F@st 5657, TP-Link Deco M4R, tablas ARP (`ip neighbor`).
  
#### 🖥 Virtualización e Infraestructura de Servidores

* **[03_Despliegue de Servidor de Virtualización Bare-Metal con Proxmox VE e Integración en Red Segura](./proyectos/despliegue-servidor-virtual/README.md)**
    * **Descripción:** Reconversión de una torre de hardware dedicado en un hipervisor Tipo 1 (**Proxmox VE 9** sobre Debian 13 *Trixie*) integrado en el segmento cableado seguro (`192.168.45.0/24`), con separación física de almacenamiento híbrido (SSD + HDD por UUID), cortafuegos perimetral (`pve-firewall`) y protocolo de reversión (*rollback*) documentado.
    * **Impacto Clave:** Infraestructura base operativa para alojar máquinas virtuales y contenedores de laboratorio con aislamiento de red, canal comunitario actualizado y ~932 GiB de almacenamiento masivo persistente para backups e ISOs.
    * **Core Stack:** Proxmox VE 9 (KVM/LXC), Debian 13 (Trixie), Linux Bridge (`vmbr0` / `nic0`), `pve-firewall`, Ventoy Dual Multiboot, `parted` / `fstab` (UUID).

##### 🔒 Servicios Internos, Seguridad de Red y Automatización

* **[04_Despliegue de Servicio de Inferencia Local y Automatización de Backups en Red Segmentada](./proyectos/inferencia-local-backups/README.md)** 
  * **Descripción:** Implementación práctica de comunicación cliente-servidor entre **Windows 11** (192.168.45.40) y **SteamOS / Arch Linux** (192.168.45.10) dentro de la subred segura 192.168.45.0/24, desplegando un motor de inferencia local bajo demanda (**Ollama**) aislado por reglas de cortafuegos bidireccionales y respaldado mediante copias de seguridad automatizadas hacia **Proxmox VE** (192.168.45.30).
  * **Impacto Clave:** Aislamiento estricto del puerto TCP 11434 mediante reglas por IP origen/destino, operativa bajo demanda con **0% consumo residual** de GPU/RAM en reposo y respaldo diario automatizado con comprobación previa de socket (TCP 22).
  * **Core Stack:** Ollama (qwen2.5:7b, qwen2.5-coder:7b, bge-m3), Windows Defender Firewall, iptables, Bash Scripting (/dev/tcp), SSH/SCP, systemd (User Timers), Obsidian (*Smart Composer*).

##### 🛠️ Tecnologías y Competencias Centrales

* **Hardware & Sistemas:** Diagnóstico avanzado de fallos de hardware, mantenimiento preventivo/correctivo, gestión térmica, ensamblaje y auditoría de componentes de servidores/PCs.
* **Redes, Virtualización y Seguridad:** Segmentación de red (192.168.45.0/24), endurecimiento perimetral con cortafuegos (iptables, pve-firewall, Windows Defender Firewall), hipervisores Tipo 1 (**Proxmox VE 9**) y administración Linux/Windows.
* **Automatización y Herramientas:** Scripting en Bash, programación de tareas nativas con systemd (user timers), transferencias cifradas SSH/SCP, HWiNFO64, Cinebench, FurMark y herramientas nativas de administración.
* **Seguridad Operativa:** Protocolos de desenergización, mitigación de descargas electrostáticas (ESD) y manejo seguro de compuestos químicos (Alcohol isopropílico al 99.9%).

#### 📫 Contacto

* **LinkedIn:** [linkedin.com/in/manelgisbertlopez](https://www.linkedin.com/in/manelgisbertl%C3%B3pez/)
* **Email:** manelglcoder@gmail.com
