# Laboratorio Kali Linux – Configuración de VirtualBox

## Índice
1. [Elección del Sistema Operativo (Guest)](#1-elección-del-sistema-operativo-guest)
2. [Instalación de Guest Additions y Secuencia de Red](#2-instalación-de-guest-additions-y-secuencia-de-red)
3. [Configuración Final de Red y Justificación Técnica](#3-configuración-final-de-red-y-justificación-técnica)
4. [Creación y Uso de Instantáneas (Snapshots)](#4-creación-y-uso-de-instantáneas-snapshots)
5. [Evidencias del Sistema en Funcionamiento](#5-evidencias-del-sistema-en-funcionamiento)

---

## 1. Elección del Sistema Operativo (Guest)

Para este laboratorio se seleccionó **Kali Linux** como sistema operativo invitado (*Guest*) debido a que es una distribución basada en Debian diseñada específicamente para auditorías de seguridad, pruebas de penetración (*pentesting*) y análisis forense. Incluye de forma nativa un amplio conjunto de herramientas preconfiguradas (como Nmap, Wireshark, Metasploit y Burp Suite), lo que agiliza el despliegue del entorno de pruebas sin necesidad de compilar o instalar dependencias manualmente desde cero.

---

## 2. Instalación de Guest Additions y Secuencia de Red

Para dejar el entorno operativo antes de aislarlo por completo, se siguió la secuencia recomendada:

1. **Configuración inicial en modo NAT:** Se inició la máquina virtual con el adaptador de red en modo **NAT** para permitir que el sistema tuviera salida a internet y pudiera descargar actualizaciones de repositorios y paquetes necesarios.
2. **Instalación de VirtualBox Guest Additions:** Con conectividad activa, se instalaron los paquetes de integración (`virtualbox-guest-x11` / imagen ISO de Guest Additions) y se reinició la máquina virtual. Esto habilitó el ajuste automático de resolución de pantalla, el portapapeles bidireccional y la integración fluida del puntero con el equipo anfitrión (*Host*).
3. **Migración a Red Interna:** Una vez verificada la correcta instalación de las herramientas y sin requerir más acceso externo, se modificó el adaptador de red a **Red interna** para comenzar las prácticas en un entorno aislado.

---

## 3. Configuración Final de Red y Justificación Técnica

Se configuró la máquina virtual Kali Linux utilizando el modo **Red interna (*Internal Network*)** en VirtualBox.

![Configuración de Red Interna en VirtualBox](images/configuracion-red-interna.png)

### Justificación técnica

* **Criterio de salida a internet:** Dado que las herramientas base y las *Guest Additions* ya fueron instaladas previamente mediante NAT, la máquina virtual **no necesita salida a internet** durante la ejecución de las pruebas de laboratorio. Operar sin conexión externa evita fugas accidentales de tráfico de escaneo o explotación hacia redes públicas.
* **Red interna vs. Solo-Anfitrión (*Host-Only*):** Elegí **Red interna** porque crea un segmento de red virtual exclusivo entre las máquinas virtuales conectadas al mismo nombre de red, manteniendo un aislamiento total respecto de la red física y del equipo anfitrión. A diferencia del modo **Solo-Anfitrión** —que crea una interfaz virtual en el *Host* permitiendo comunicación directa entre la VM y la computadora física—, la Red interna impide cualquier contacto con el sistema operativo anfitrión, protegiéndolo ante posibles compromisos durante prácticas ofensivas.
* **Descarte de modo Puente (*Bridged*):** No utilicé el modo Puente porque conectaría la máquina virtual directamente a la red física local como un nodo más, exponiéndola a otros dispositivos reales y aumentando la superficie de ataque y los riesgos de seguridad.

---

## 4. Creación y Uso de Instantáneas (Snapshots)

Una vez finalizada la configuración base y el aislamiento de red, se creó la primera instantánea de la máquina virtual con el nombre **`Instalación Base Limpia`**.

![Snapshot Instalación Base Limpia](images/snapshot-base-limpia.png)

### Procedimiento de reversión ante experimentos fallidos

Esta instantánea funciona como punto de restauración íntegro. En próximas prácticas, si una prueba modifica archivos críticos del sistema, corrompe configuraciones o compromete la estabilidad del entorno, el laboratorio se revertirá siguiendo estos pasos:

1. Apagar la máquina virtual Kali Linux.
2. Abrir el administrador de **Instantáneas (*Snapshots*)** de la VM en VirtualBox.
3. Seleccionar el estado **`Instalación Base Limpia`** y hacer clic en **Restaurar**.
4. Desmarcar la opción de crear una nueva instantánea del estado actual (dañado) e iniciar nuevamente la máquina virtual en su estado original limpio.

---

## 5. Evidencias del Sistema en Funcionamiento

Capturas del entorno Kali Linux configurado y operativo tras aplicar los ajustes de red e integración:

![Escritorio y terminal de Kali Linux](images/sistema-funcionando-1.png)

![Verificación de interfaz de red en Kali Linux](images/sistema-funcionando-2.png)
