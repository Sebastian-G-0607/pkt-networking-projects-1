# Manual Técnico - Proyecto 1: NetCore Academy 🚀

## 1. Capturas de Topología 🗺️

### 1.1 Topología Completa y Áreas 📷
![Topología General del Campus](img/1.png)
![Área de Edificio A - Recursos Digitales](img/2.png)
![Área de Edificio B - Biblioteca y Administración](img/3.png)
![Área de Edificio C - Docencia](img/4.png)
![Área de Edificio D - Mixto y Visitantes](img/5.png)

### 1.2 Etiquetado de Interfaces y Medios 🏷️
![Etiquetado Edificio A: Fibra OM3 y UTP Cat6](img/6.png)
![Etiquetado Edificio B: Segmento Legacy L1 y Port-Channels](img/7.png)
![Etiquetado Edificio C: Hub Central y FastEthernet](img/8.png)
![Etiquetado Edificio D: Extensión por Repetidor y Fibra OM3](img/9.png)

---

## 2. Análisis de Dominios 🔍

### 2.1 Tabla de Dominios de Colisión por Área 📊
| Área | Cantidad | Descripción de Dominios |
| :--- | :---: | :--- |
| **Edificio A** | 13 | Un dominio por cada puerto físico activo en los switches. El Access Point actúa como bridge, compartiendo el dominio con sus clientes inalámbricos. |
| **Edificio B** | 14 | Posee un dominio compartido en el **Hub-B1** donde todos los dispositivos conectados compiten por el medio. Los puertos de switches se mantienen como dominios independientes. |
| **Edificio C** | 10 | Presenta un único dominio de colisión masivo en el segmento central debido al **Hub-C1**, que interconecta los switches de acceso. |
| **Edificio D** | 17 | Dominios individuales por puerto de switch. El **Repetidor-D1** funciona como una extensión física del medio en un tramo distante, por lo que no divide el dominio de colisión. |

### 2.2 Tabla de Dominios de Broadcast (Una por VLAN) 📡
| VLAN | ID | Nombre | Descripción |
| :--- | :---: | :--- | :--- |
| **ADMIN** | 14 | ADMIN | Tráfico de difusión para personal administrativo y visitantes en los cuatro edificios. |
| **DOCENTES** | 24 | DOCENTES | Abarca las aulas de clase, incluyendo clientes Wi-Fi y dispositivos finales en el Edificio A. |
| **BIBLIOTECA** | 34 | BIBLIOTECA | Segmento lógico para los centros de recursos digitales distribuidos en el campus. |
| **LABORATORIO** | 44 | LABORATORIO | Dominio de broadcast para las prácticas de redes y conectividad. |
| **VISITANTE** | 54 | VISITANTE | Dominio aislado para visitantes, gestionado localmente por el switch transparente SW-E1. |

---

## 3. Configuración Técnica ⚙️

### 3.1 Tabla de VLANs 🧭
| VLAN ID | Nombre | Red Asignada |
| :--- | :---: | :--- |
| 14 | ADMIN | 192.168.14.0/24 |
| 24 | DOCENTES | 192.168.24.0/24 |
| 34 | BIBLIOTECA | 192.168.34.0/24 |
| 44 | LABORATORIO | 192.168.44.0/24 |
| 54 | VISITANTE | 192.168.54.0/24 |

### 3.2 Lista de Comandos Utilizados 📝

**Configuración VTP:** 🔐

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

**Configuración STP (PVST):** 🛡️

    spanning-tree mode pvst
    ! Prioridad para asegurar que SW-A1 sea Root Bridge
    spanning-tree vlan 14,24,34,44,54 priority 4096

**Configuración EtherChannel (LACP y PAgP):** 🔗

    ! EtherChannel inter-edificios y B1-B2 (Fibra OM3) - LACP
    interface range fa0/1 - 2
     channel-group 1 mode active

    ! EtherChannel intra-edificio (UTP Cat6) - PAgP
    interface range gi0/1 - 2
     channel-group 2 mode desirable

**Configuración de Trunks y Banner:** 🚦

    ! Configuración de Troncales
    interface port-channel 1
     switchport mode trunk

    ! Configuración de Identificación
    banner motd #
    Bienvenido a [Nombre del Edificio]
    NETCORE_[Carné]
    #

---

## 4. Direccionamiento e Integridad 📡

### 4.1 Tabla de IPs Asignadas por Dispositivo 🖧
| Dispositivo | VLAN | Dirección IP | Máscara |
| :--- | :---: | :--- | :--- |
| Admin1 | ADMIN | 192.168.14.1 | 255.255.255.0 |
| Admin2 | ADMIN | 192.168.14.2 | 255.255.255.0 |
| Admin3 | ADMIN | 192.168.14.3 | 255.255.255.0 |
| Admin4 | ADMIN | 192.168.14.4 | 255.255.255.0 |
| Admin5 | ADMIN | 192.168.14.5 | 255.255.255.0 |
| Docencia1 | DOCENTES | 192.168.24.1 | 255.255.255.0 |
| Docencia2 | DOCENTES | 192.168.24.2 | 255.255.255.0 |
| Docencia3 | DOCENTES | 192.168.24.3 | 255.255.255.0 |
| Docencia4 | DOCENTES | 192.168.24.4 | 255.255.255.0 |
| Docencia5 | DOCENTES | 192.168.24.5 | 255.255.255.0 |
| Docencia6 | DOCENTES | 192.168.24.6 | 255.255.255.0 |
| Docencia7 | DOCENTES | 192.168.24.7 | 255.255.255.0 |
| Docencia8 | DOCENTES | 192.168.24.8 | 255.255.255.0 |
| Docencia9 | DOCENTES | 192.168.24.9 | 255.255.255.0 |
| Docencia10 | DOCENTES | 192.168.24.10 | 255.255.255.0 |
| Biblioteca1 | BIBLIOTECA | 192.168.34.1 | 255.255.255.0 |
| Biblioteca2 | BIBLIOTECA | 192.168.34.2 | 255.255.255.0 |
| Biblioteca3 | BIBLIOTECA | 192.168.34.3 | 255.255.255.0 |
| Biblioteca4 | BIBLIOTECA | 192.168.34.4 | 255.255.255.0 |
| Biblioteca5 | BIBLIOTECA | 192.168.34.5 | 255.255.255.0 |
| Biblioteca6 | BIBLIOTECA | 192.168.34.6 | 255.255.255.0 |
| Biblioteca7 | BIBLIOTECA | 192.168.34.7 | 255.255.255.0 |
| Laboratorio1 | LABORATORIO | 192.168.44.1 | 255.255.255.0 |
| Laboratorio2 | LABORATORIO | 192.168.44.2 | 255.255.255.0 |
| Laboratorio3 | LABORATORIO | 192.168.44.3 | 255.255.255.0 |
| Laboratorio4 | LABORATORIO | 192.168.44.4 | 255.255.255.0 |
| Visitante1 | VISITANTE | 192.168.54.1 | 255.255.255.0 |
| Visitante2 | VISITANTE | 192.168.54.2 | 255.255.255.0 |
| Visitante3 | VISITANTE | 192.168.54.3 | 255.255.255.0 |

### 4.2 Pruebas de Ping (10 en Total) 🧪
| Origen | Destino | VLAN Origen | VLAN Destino | Resultado | Evidencia |
| :--- | :--- | :---: | :---: | :--- | :---: |
| Admin4 | Admin5 | 14 | 14 | **Exitoso** | ![Ping 1](img/13.png) |
| Admin1 | Docencia6 | 14 | 24 | **Fallido** (No routing) | ![Ping 2](img/14.png) |
| Docencia7 | Docencia8 | 24 | 24 | **Exitoso** | ![Ping 3](img/15.png) |
| Docencia3 | Admin2 | 24 | 14 | **Fallido** (No routing) | ![Ping 4](img/16.png) |
| Biblioteca5 | Biblioteca3 | 34 | 34 | **Exitoso** | ![Ping 5](img/17.png) |
| Biblioteca7 | Laboratorio3 | 34 | 44 | **Fallido** (No routing) | ![Ping 6](img/18.png) |
| Laboratorio2 | Laboratorio4 | 44 | 44 | **Exitoso** | ![Ping 7](img/19.png) |
| Laboratorio2 | Docencia3 | 44 | 24 | **Fallido** (No routing) | ![Ping 8](img/20.png) |
| Visitante3 | Visitante2 | 54 | 54 | **Exitoso** | ![Ping 9](img/21.png) |
| Visitante1 | Admin4 | 54 | 14 | **Fallido** (No routing) | ![Ping 10](img/22.png) |

---

## 5. Verificación de Protocolos ✅

### 5.1 Estado de Spanning-Tree (STP) 🌳
![Captura show spanning-tree](img/23.png)

### 5.2 Resumen de EtherChannel 🔗
![Captura show etherchannel summary](img/24.png)

### 5.3 Interfaces Troncales (Trunk) 🛣️
![Captura show interfaces trunk](img/25.png)

---

## 6. Presupuesto Estimado (Quetzales) 💰


| Cantidad | Equipo | Descripción | Costo Unitario Estimado | Subtotal |
| :---: | :--- | :--- | :---: | :---: |
| 9 | Cisco 2960-24TT | Switch de acceso de 24 puertos | Q1,450.00 | Q13,050.00 |
| 8 | Switch-PT | Switch modular equivalente | Q1,350.00 | Q10,800.00 |
| 10 | PT-SWITCH-NM-1FFE | Módulo de fibra óptica FastEthernet | Q425.00 | Q4,250.00 |
| 4 | Bobina UTP Cat6 | Cableado estructurado horizontal | Q460.00 | Q1,840.00 |
| 2 | Bobina Fibra OM3 | Enlaces de interconexión entre edificios | Q7,500.00 | Q15,000.00 |
| 5 | Conectores RJ-45 | Bolsas de 100 unidades Cat6 | Q125.00 | Q625.00 |
| **TOTAL** | | | | **Q45,565.00** |

### 6.1 Justificación del Presupuesto 📋

*   **Cisco 2960-24TT (9 unidades):** Se eligieron como switches de acceso para proporcionar conectividad directa a los dispositivos finales en las diferentes áreas. Sus 24 puertos permiten el manejo individual de los dominios de colisión por puerto para cada VLAN (ADMIN, DOCENTES, BIBLIOTECA, LABORATORIO, VISITANTE).
*   **Switch-PT (8 unidades):** Estos switches modulares actúan como equipos de distribución. Permiten agregar interfaces especializadas como módulos de fibra para establecer las troncales principales e implementar configuraciones VTP y árboles de expansión (STP).
*   **PT-SWITCH-NM-1FFE (10 módulos):** Módulos FastEthernet de fibra óptica, los cuales se instalan en los Switch-PT para interconectar los diversos edificios. Son críticos para los EtherChannels (LACP) troncales donde la distancia supera los límites del cobre convencional.
*   **Bobina UTP Cat6 (4 bobinas):** Se emplea para el cableado horizontal que llega directo a los dispositivos terminales en todos los edificios. También es idóneo para enlaces intra-edificio (como los port-channels utilizando PAgP) a distancias cortas.
*   **Bobina Fibra OM3 (2 bobinas):** Fibra multimodo fundamental para constituir los enlaces principales (backbone) entre edificios distantes del campus. Esta tecnología evita interferencias electromagnéticas externas y permite un alto rendimiento en la transmisión de datos.
*   **Conectores RJ-45 (5 bolsas):** Indispensables para armar los diferentes patch cords y finalizar el cableado horizontal de Cat6 en rosetas y paneles de interconexión.