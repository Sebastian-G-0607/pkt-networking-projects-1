# Manual Técnico - Proyecto 1: NetCore Academy

## 1. Capturas de Topología

### 1.1 Topología Completa y Áreas
![Topología General del Campus](img/1.png)
![Área de Edificio A - Recursos Digitales](img/2.png)
![Área de Edificio B - Biblioteca y Administración](img/3.png)
![Área de Edificio C - Docencia](img/4.png)
![Área de Edificio D - Mixto y Visitantes](img/5.png)

### 1.2 Etiquetado de Interfaces y Medios
![Etiquetado Edificio A: Fibra OM3 y UTP Cat6](img/6.png)
![Etiquetado Edificio B: Segmento Legacy L1 y Port-Channels](img/7.png)
![Etiquetado Edificio C: Hub Central y FastEthernet](img/8.png)
![Etiquetado Edificio D: Extensión por Repetidor y Fibra OM3](img/9.png)

---

## 2. Análisis de Dominios

### 2.1 Tabla de Dominios de Colisión por Área
| Área | Cantidad | Descripción de Dominios |
| :--- | :---: | :--- |
| **Edificio A** | 10 | Un dominio por cada puerto físico activo en los switches. El Access Point actúa como bridge, compartiendo el dominio con sus clientes inalámbricos. |
| **Edificio B** | 8 | Posee un dominio compartido en el **Hub-B1** donde todos los dispositivos conectados compiten por el medio. Los puertos de switches se mantienen como dominios independientes. |
| **Edificio C** | 1 | Presenta un único dominio de colisión masivo en el segmento central debido al **Hub-C1**, que interconecta los switches de acceso. |
| **Edificio D** | 12 | Dominios individuales por puerto de switch. El **Repetidor-D1** funciona como una extensión física del medio en un tramo distante, por lo que no divide el dominio de colisión. |

### 2.2 Tabla de Dominios de Broadcast (Una por VLAN)
| VLAN | ID | Nombre | Descripción |
| :--- | :---: | :--- | :--- |
| **ADMIN** | 14 | ADMIN | Tráfico de difusión para personal administrativo y visitantes en los cuatro edificios. |
| **DOCENTES** | 24 | DOCENTES | Abarca las aulas de clase, incluyendo clientes Wi-Fi y dispositivos finales en el Edificio A. |
| **BIBLIOTECA** | 34 | BIBLIOTECA | Segmento lógico para los centros de recursos digitales distribuidos en el campus. |
| **LABORATORIO** | 44 | LABORATORIO | Dominio de broadcast para las prácticas de redes y conectividad. |
| **VISITANTE** | 54 | VISITANTE | Dominio aislado para visitantes, gestionado localmente por el switch transparente SW-E1. |

---

## 3. Configuración Técnica

### 3.1 Tabla de VLANs
| VLAN ID | Nombre | Red Asignada |
| :--- | :---: | :--- |
| 14 | ADMIN | 192.168.14.0/24 |
| 24 | DOCENTES | 192.168.24.0/24 |
| 34 | BIBLIOTECA | 192.168.34.0/24 |
| 44 | LABORATORIO | 192.168.44.0/24 |
| 54 | VISITANTE | 192.168.54.0/24 |

### 3.2 Lista de Comandos Utilizados

**Configuración VTP:**

    ! Configuración en SW-A1 (Server)
    vtp mode server
    vtp domain C9_NetCore
    vtp password proyecto 12026

    ! Configuración en Switches de Edificio (Client)
    vtp mode client
    vtp domain C9_NetCore
    vtp password proyecto 12026

    ! Configuración en SW-E1 (Transparent)
    vtp mode transparent
    vtp domain C9_NetCore
    vtp password proyecto12026

**Configuración STP (PVST):**

    spanning-tree mode pvst
    ! Prioridad para asegurar que SW-A1 sea Root Bridge
    spanning-tree vlan 14,24,34,44,54 priority 4096

**Configuración EtherChannel (LACP y PAgP):**

    ! EtherChannel inter-edificios y B1-B2 (Fibra OM3) - LACP
    interface range fa0/1 - 2
     channel-group 1 mode active

    ! EtherChannel intra-edificio (UTP Cat6) - PAgP
    interface range gi0/1 - 2
     channel-group 2 mode desirable

**Configuración de Trunks y Banner:**

    ! Configuración de Troncales
    interface port-channel 1
     switchport mode trunk

    ! Configuración de Identificación
    banner motd #
    Bienvenido a [Nombre del Edificio]
    NETCORE_[Carné]
    #

---

## 4. Direccionamiento e Integridad

### 4.1 Tabla de IPs Asignadas por Dispositivo
| Dispositivo | VLAN | Dirección IP | Máscara |
| :--- | :---: | :--- | :--- |
| PC-Admin2 | ADMIN | 192.168.14.10 | 255.255.255.0 |
| Laptop-Docencia2 | DOCENTES | 192.168.24.20 | 255.255.255.0 |
| PC-Biblioteca1 | BIBLIOTECA | 192.168.34.30 | 255.255.255.0 |
| PC-Laboratorio2 | LABORATORIO | 192.168.44.40 | 255.255.255.0 |
| PC-Visitante1 | VISITANTE | 192.168.54.50 | 255.255.255.0 |

### 4.2 Pruebas de Ping (10 en Total)
| Origen | Destino | VLAN Origen | VLAN Destino | Resultado | Evidencia |
| :--- | :--- | :---: | :---: | :--- | :---: |
| Admin2 | Admin1 | 14 | 14 | **Exitoso** | ![Ping 1](img/13.png) |
| Admin2 | Docencia2 | 14 | 24 | **Fallido** (No routing) | ![Ping 2](img/14.png) |
| Docencia2 | Docencia6 | 24 | 24 | **Exitoso** | ![Ping 3](img/15.png) |
| Docencia2 | Admin2 | 24 | 14 | **Fallido** (No routing) | ![Ping 4](img/16.png) |
| Biblioteca1 | Biblioteca6 | 34 | 34 | **Exitoso** | ![Ping 5](img/17.png) |
| Biblioteca1 | Laboratorio2 | 34 | 44 | **Fallido** (No routing) | ![Ping 6](img/18.png) |
| Laboratorio2 | Laboratorio4 | 44 | 44 | **Exitoso** | ![Ping 7](img/19.png) |
| Laboratorio2 | Biblioteca1 | 44 | 34 | **Fallido** (No routing) | ![Ping 8](img/20.png) |
| Visitante1 | Visitante2 | 54 | 54 | **Exitoso** | ![Ping 9](img/21.png) |
| Visitante1 | Docencia2 | 54 | 24 | **Fallido** (No routing) | ![Ping 10](img/22.png) |

---

## 5. Verificación de Protocolos

### 5.1 Estado de Spanning-Tree (STP)
![Captura show spanning-tree](img/23.png)

### 5.2 Resumen de EtherChannel
![Captura show etherchannel summary](img/24.png)

### 5.3 Interfaces Troncales (Trunk)
![Captura show interfaces trunk](img/25.png)

---

## 6. Presupuesto Estimado (Quetzales)


| Cantidad | Equipo | Descripción | Costo Unitario Estimado | Subtotal |
| :---: | :--- | :--- | :---: | :---: |
| 12 | Cisco 2960-24TT | Switch de acceso de 24 puertos | Q19,110.00 | Q229,320.00 |
| 5 | Switch-PT | Switch modular equivalente | Q24,180.00 | Q120,900.00 |
| 10 | PT-SWITCH-NM-1FFE | Módulo de fibra óptica FastEthernet | Q2,223.00 | Q22,230.00 |
| 4 | Bobina UTP Cat6 | Cableado estructurado horizontal | Q1,482.00 | Q5,928.00 |
| 2 | Bobina Fibra OM3 | Enlaces de interconexión entre edificios | Q3,510.00 | Q7,020.00 |
| 500 | Conectores RJ-45 | Conectores para terminales de red | Q1.17 | Q585.00 |
| **TOTAL** | | | | **Q385,983.00** |