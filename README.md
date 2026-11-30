Laboratorio Kali Linux – Configuración de VirtualBox

1. Configuración de red

Se configuró la máquina virtual Kali Linux utilizando el modo Red interna (Internal Network) en VirtualBox.

<img width="1502" height="856" alt="Captura de pantalla 2026-11-30 a la(s) 7 19 57 p  m" src="https://github.com/user-attachments/assets/99c2e252-14fb-4a48-ae15-d75d127c43a3" />


Justificación técnica

Elegí el modo Red interna porque permite que las máquinas virtuales conectadas a la misma red interna puedan comunicarse entre sí, manteniendo el aislamiento respecto de la red física y del equipo anfitrión. Esto resulta conveniente para realizar prácticas de laboratorio y pruebas de seguridad en un entorno controlado, sin afectar otros dispositivos de la red real. No utilicé el modo Puente (Bridged) porque conectaría directamente la máquina virtual a la red física, exponiéndola a otros dispositivos de esa red y aumentando los riesgos de seguridad. Para este laboratorio, prioricé el aislamiento y la seguridad del entorno de pruebas.


Se creó la primera SnapShot de la máquina virtual con el nombre Instalación Base Limpia.
<img width="1502" height="856" alt="Captura de pantalla 2026-11-30 a la(s) 7 19 22 p  m" src="https://github.com/user-attachments/assets/3d5215a1-e6ab-4e82-8f0a-2e60a64d6973" />

Esta SnapShot permite conservar el estado inicial de la máquina virtual y volver a él en caso de que alguna modificación o prueba genere problemas en el sistema.



// Algunas Imagenes de como quedo el sistema //

<img width="1502" height="856" alt="Captura de pantalla 2026-11-30 a la(s) 7 19 08 p  m" src="https://github.com/user-attachments/assets/2030e22e-316d-41f1-8c47-b1efddd501ca" />
<img width="1502" height="1137" alt="Captura de pantalla 2026-11-30 a la(s) 7 21 48 p  m" src="https://github.com/user-attachments/assets/553702b2-c84f-48d1-9eb2-d8e922563b98" />

