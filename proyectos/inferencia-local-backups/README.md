# Caso de Estudio: Laboratorio de Inferencia Local y Seguridad de Red

Este proyecto recoge mi práctica montando un **servicio de IA local dentro de mi red doméstica** (`192.168.45.0/24`) para comunicar dos equipos con sistemas operativos distintos (**Windows 11** y **SteamOS / Arch Linux**).

El objetivo principal del laboratorio no ha sido solo hacer funcionar la herramienta, sino aprender a **proteger un servicio interno mediante reglas de firewall** para que no quede abierto a toda la red, y a **automatizar copias de seguridad diarias** hacia mi servidor **Proxmox** (**Proyecto 03**) usando herramientas propias de Linux.

📝 **Nota de Documentación:** Si quieres ver los comandos exactos, las reglas de firewall y los archivos de configuración paso a paso, puedes consultar el **[📖 Informe Detallado](INFORME_DETALLADO.md)**.

## 🛠 Equipos Utilizados en el Laboratorio

* **Servidor de Cómputo (Windows):** Portátil MSI Pulse 15 (Windows 11, gráfica NVIDIA RTX) con IP `192.168.45.40`. Ejecuta **Ollama** bajo demanda (puerto `11434`) con los modelos `qwen2.5:7b`, `qwen2.5-coder:7b` y `bge-m3`.
* **Equipo Cliente (Linux):** Steam Machine con **SteamOS (Arch Linux)** e IP `192.168.45.10`. Desde aquí utilizo **Obsidian** (con el plugin _Smart Composer_) conectado al portátil por red local para consultar mis apuntes sin depender de internet.
* **Servidor de Respaldo:** Servidor **Proxmox VE** (`pve01`, IP `192.168.45.30`), donde guardo automáticamente las copias de seguridad de mis apuntes en el disco secundario `HDD_Data`.

## 🏗️ Arquitectura y Topología de Red

El ecosistema distribuye la carga de trabajo entre tres nodos de la subred `192.168.45.0/24` aplicando el principio de mínimo privilegio:

```text
+-----------------------------------------------------------------------+

|                       SUBRED SEGURA 192.168.45.0/24                   |
|                                                                       |
|  +---------------------------------+                                  |
|  | [ Steam Machine ] (.10)         |                                  |
|  | - SO: SteamOS (Arch Linux)      |                                  |
|  | - Rol: Cliente / Estudio        |                                  |
|  | - Obsidian (Apuntes/Temarios)   |                                  |
|  | - Navegador -> Open WebUI       |                                  |
|  | - Firewall: iptables estricto   |                                  |
|  +----------------+----------------+                                  |
|                   |                                                   |
|                   | Tráfico autorizado solo a .40 (11434 / 8080)     |
|                   v                                                   |
|  +---------------------------------+      +------------------------+  |
|  | [ Portátil MSI Pulse 15 ] (.40)|      | [ Proxmox VE 9 ] (.30) |  |
|  | - SO: Windows 11 Home           |      | - Nodo: pve01          |  |
|  | - Rol: Nodo Inferencia GPU      |      | - Almacenamiento:      |  |
|  | - Ollama (RTX 8GB VRAM):        |      |   HDD_Data (1TB)       |  |
|  |   * llama3.1:8b (Estudio/Notas) |      | - Rol: Backups Bóveda  |  |
|  |   * qwen2.5-coder:7b (Proyectos)|      |   (vía SSH desde .10)  |  |
|  | - Firewall: Solo acepta .10     |      +------------------------+  |
|  +---------------------------------+                                  |
+-----------------------------------------------------------------------+
```


## 📈 Pasos que Seguí para Montarlo

Para aprender a gestionar el servicio de forma ordenada y segura, dividí la práctica en cuatro pasos:

1. **Instalación y arranque bajo demanda en Windows:** Configuré **Ollama** en el portátil (`192.168.45.40`) para que aceptara conexiones desde mi red local (`OLLAMA_HOST=0.0.0.0`). Además, desactivé su inicio automático en Windows para encenderlo solo cuando quiero hacer pruebas y ahorrar memoria RAM y gráfica el resto del tiempo.
2. **Aislamiento con Firewall en ambos equipos:** Para que ningún otro dispositivo de la casa pudiera conectarse al servicio, creé una regla en el **Firewall de Windows** (`"Aislamiento IA Local"`) que bloquea cualquier acceso al puerto `11434` que no venga de mi Steam Machine (`192.168.45.10`). En Linux también ajusté **`iptables`** para permitir solo el tráfico de salida necesario.
3. **Conexión desde Obsidian:** Configuré el plugin _Smart Composer_ en mi equipo Linux apuntando a la IP interna del portátil (`http://192.168.45.40:11434`) y generé un índice local de mis notas usando el modelo `bge-m3`.
4. **Automatización de copias de seguridad (`systemd`):** Creé una tarea programada nativa en Linux (`~/.config/systemd/user/`) que se ejecuta todos los días a las **20:00**. Antes de copiar nada, el script comprueba si el servidor Proxmox (`.30`) está encendido y accesible por SSH (puerto `22`), y entonces envía una copia de mi carpeta de apuntes mediante `scp`.

## ✅ Resultados Conseguidos

- **Comunicación restringida:** Comprobé con pruebas de conexión (`curl`) que la Steam Machine se conecta sin problemas a la API del portátil, mientras que el resto de equipos de la red quedan bloqueados.
- **Control de recursos:** Al dejar el servicio apagado por defecto y arrancarlo solo cuando lo necesito, mantengo el rendimiento normal de mi portátil en el día a día.
- **Backups automáticos funcionando:** Mis apuntes de estudio se respaldan solos cada tarde en Proxmox sin que tenga que acordarme de hacerlo a mano.
- **Procedimiento de limpieza (Rollback):** Dejé documentado cómo desactivar el temporizador en Linux y borrar las reglas de firewall si en algún momento quiero desmontar el laboratorio.

## 💡 Conclusiones

Este proyecto me ha permitido unir varios conceptos de redes, sistemas y automatización en un entorno práctico real, sacando tres aprendizajes claros:

* **La importancia de asegurar los servicios internos:** Aunque se trate de una red doméstica, configurar reglas de firewall por IP y puerto (`Windows Firewall` + `iptables`) me ha ayudado a interiorizar cómo proteger servicios internos para que no queden expuestos innecesariamente.
* **Criterio práctico entre local y nube:** Esta prueba me ha servido para comprobar de primera mano que los modelos locales ligeros (7B) son útiles para practicar arquitectura, privacidad y búsquedas sobre mis propios apuntes, pero en el día a día resultan limitados frente a modelos en la nube. Por eso he decidido mantener el servicio configurado bajo demanda y apagado por defecto.
* **Valor de la automatización nativa en Linux:** Aprender a combinar scripts en Bash, claves SSH y temporizadores de usuario con `systemd` para respaldar mi documentación en Proxmox ha sido una de las partes más útiles y aplicables a cualquier puesto de soporte o administración de sistemas.

[↩ Volver al Portafolio Principal](../../README.md)
