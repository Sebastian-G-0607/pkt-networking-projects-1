# Manual Técnico - Práctica 2: Subnetting e Implementación de Red 🚀

## 1. Capturas de Pantalla de la Topología 📸

### 1.1 Topología General Completa
![Topología General Práctica 2](img/topologia_general.png)

### 1.2 Hospital 1 (VLAN Quirófano + Emergencias) - Detalles
![Hospital 1 - Detalle](img/hospital1_detalle.png)

### 1.3 Hospital 2 (VLAN Administración) - Detalles
![Hospital 2 - Detalle](img/hospital2_detalle.png)

### 1.4 Hospital 3 (VLAN Quirófano + Laboratorio) - Detalles
![Hospital 3 - Detalle](img/hospital3_detalle.png)

### 1.5 Hospital 4 (VLAN Emergencias) - Detalles
![Hospital 4 - Detalle](img/hospital4_detalle.png)

### 1.6 Hospital 5 (VLAN Laboratorio) - Detalles
![Hospital 5 - Detalle](img/hospital5_detalle.png)

### 1.7 Hospital 6 (Nodo Central) - Detalles
![Hospital 6 - Detalle](img/hospital6_detalle.png)

### 1.8 Configuración de Interfaces de Red
![Interfaces configuradas](img/interfaces_config.png)

### 1.9 Vista General de Conexiones Inter-Hospitalarias
![Conexiones troncales](img/conexiones_troncales.png)

---

## 2. Tabla de Subnetting por VLAN 🧭

### 2.1 Análisis de Requerimientos por VLAN
| VLAN | Nombre | Hospitales | Hosts Requeridos | Red Base | Máscara Calculada | Broadcast | Hosts Disponibles |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- | :---: |
| **14** | Quirófano | H1, H3 | 4 | 192.168.14.0 | 255.255.255.0 | 192.168.14.255 | 254 |
| **24** | Administración | H2 | 2 | 192.168.24.0 | 255.255.255.0 | 192.168.24.255 | 254 |
| **34** | Emergencias | H1, H4 | 4 | 192.168.34.0 | 255.255.255.0 | 192.168.34.255 | 254 |
| **44** | Laboratorio | H3, H5 | 4 | 192.168.44.0 | 255.255.255.0 | 192.168.44.255 | 254 |
| **99** | Nativa | Todos (Trunks) | - | 192.168.99.0 | 255.255.255.0 | 192.168.99.255 | 254 |

### 2.2 Tabla de Subnets Detallada
| # | VLAN | Nombre | Dirección de Red | Primer Host | Último Host | Broadcast | Máscara | CIDR |
| :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 14 | Quirófano | 192.168.14.0 | 192.168.14.1 | 192.168.14.254 | 192.168.14.255 | 255.255.255.0 | /24 |
| 2 | 24 | Administración | 192.168.24.0 | 192.168.24.1 | 192.168.24.254 | 192.168.24.255 | 255.255.255.0 | /24 |
| 3 | 34 | Emergencias | 192.168.34.0 | 192.168.34.1 | 192.168.34.254 | 192.168.34.255 | 255.255.255.0 | /24 |
| 4 | 44 | Laboratorio | 192.168.44.0 | 192.168.44.1 | 192.168.44.254 | 192.168.44.255 | 255.255.255.0 | /24 |
| 5 | 99 | Nativa (Trunks) | 192.168.99.0 | 192.168.99.1 | 192.168.99.254 | 192.168.99.255 | 255.255.255.0 | /24 |

---

## 3. Tabla de Asignación de Direcciones IP Completa 🖧

### 3.1 Asignación de IPs en Hosts - Hospital 1
| Host | VLAN | Dirección IP | Máscara de Subred | Gateway | DNS (Opcional) | Notas |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| PC1-Quirófano-H1 | 14 | 192.168.14.1 | 255.255.255.0 | 192.168.14.1 | - | Estación Quirófano |
| PC2-Quirófano-H1 | 14 | 192.168.14.2 | 255.255.255.0 | 192.168.14.1 | - | Estación Quirófano |
| PC1-Emergencias-H1 | 34 | 192.168.34.1 | 255.255.255.0 | 192.168.34.1 | - | Estación Emergencias |
| PC2-Emergencias-H1 | 34 | 192.168.34.2 | 255.255.255.0 | 192.168.34.1 | - | Estación Emergencias |

### 3.2 Asignación de IPs en Hosts - Hospital 2
| Host | VLAN | Dirección IP | Máscara de Subred | Gateway | DNS (Opcional) | Notas |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| PC1-Admin-H2 | 24 | 192.168.24.1 | 255.255.255.0 | 192.168.24.1 | - | Estación Administrativa |
| PC2-Admin-H2 | 24 | 192.168.24.2 | 255.255.255.0 | 192.168.24.1 | - | Estación Administrativa |

### 3.3 Asignación de IPs en Hosts - Hospital 3
| Host | VLAN | Dirección IP | Máscara de Subred | Gateway | DNS (Opcional) | Notas |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| PC1-Quirófano-H3 | 14 | 192.168.14.3 | 255.255.255.0 | 192.168.14.2 | - | Estación Quirófano |
| PC2-Quirófano-H3 | 14 | 192.168.14.4 | 255.255.255.0 | 192.168.14.2 | - | Estación Quirófano |
| PC1-Laboratorio-H3 | 44 | 192.168.44.1 | 255.255.255.0 | 192.168.44.1 | - | Estación Laboratorio |

### 3.4 Asignación de IPs en Hosts - Hospital 4
| Host | VLAN | Dirección IP | Máscara de Subred | Gateway | DNS (Opcional) | Notas |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| PC1-Emergencias-H4 | 34 | 192.168.34.3 | 255.255.255.0 | 192.168.34.2 | - | Estación Emergencias |
| PC2-Emergencias-H4 | 34 | 192.168.34.4 | 255.255.255.0 | 192.168.34.2 | - | Estación Emergencias |

### 3.5 Asignación de IPs en Hosts - Hospital 5
| Host | VLAN | Dirección IP | Máscara de Subred | Gateway | DNS (Opcional) | Notas |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| PC1-Laboratorio-H5 | 44 | 192.168.44.2 | 255.255.255.0 | 192.168.44.2 | - | Estación Laboratorio |
| PC2-Laboratorio-H5 | 44 | 192.168.44.3 | 255.255.255.0 | 192.168.44.2 | - | Estación Laboratorio |

---

## 4. Detalle Completo de Configuraciones en Cada Dispositivo ⚙️

### 4.1 Configuración del Switch Server (Nodo Central)
El Switch Central actúa como el núcleo de la topología estrella y es el único encargado de administrar la base de datos de VLANs a través de VTP.

**4.1.1 Creación de VLANs y Seguridad Básica**
```bash
SwitchCentral> enable
SwitchCentral# configure terminal
SwitchCentral(config)# hostname SwitchCentral
SwitchCentral(config)# enable secret 202300694  ! Asignación de contraseña de seguridad

! Configuración de VTP en modo Server para administrar las VLANs
SwitchCentral(config)# vtp mode server
SwitchCentral(config)# vtp domain 202300694
SwitchCentral(config)# vtp password area1

! Creación manual de las VLANs funcionales y de seguridad
SwitchCentral(config)# vlan 14
SwitchCentral(config-vlan)# name Quirofano
SwitchCentral(config-vlan)# vlan 24
SwitchCentral(config-vlan)# name Administracion
SwitchCentral(config-vlan)# vlan 34
SwitchCentral(config-vlan)# name Emergencias
SwitchCentral(config-vlan)# vlan 44
SwitchCentral(config-vlan)# name Laboratorio
SwitchCentral(config-vlan)# vlan 99
SwitchCentral(config-vlan)# name Nativa
SwitchCentral(config-vlan)# vlan 999
SwitchCentral(config-vlan)# name Blackhole
SwitchCentral(config-vlan)# exit
```

**4.1.2 Configuración de Spanning Tree Protocol (STP)**
```bash
! Habilitar Rapid PVST+ para convergencia rápida por VLAN
SwitchCentral(config)# spanning-tree mode rapid-pvst

! Forzar al Switch Central a ser el Root Bridge para todas las VLANs (Prioridad 0)
SwitchCentral(config)# spanning-tree vlan 14,24,34,44,99,999 priority 0
```
**4.1.3 Configuración de Enlaces Troncales y EtherChannel**

```bash
! Agrupación de puertos físicos en un Port-Channel (PAgP)
SwitchCentral(config)# interface range fa0/1 - 3
SwitchCentral(config-if-range)# channel-group 1 mode desirable
SwitchCentral(config-if-range)# exit

! Configuración de Capa 2 directamente sobre la interfaz lógica (Port-Channel)
SwitchCentral(config)# interface port-channel 1
SwitchCentral(config-if)# switchport mode trunk
SwitchCentral(config-if)# switchport trunk native vlan 99
SwitchCentral(config-if)# switchport trunk allowed vlan 14,24,34,44,99
SwitchCentral(config-if)# exit
```
**4.1.4 Protección de Puertos no Utilizados**

```bash
! Asignar puertos libres a la VLAN Blackhole y apagarlos administrativamente
SwitchCentral(config)# interface range fa0/19 - 24
SwitchCentral(config-if-range)# switchport mode access
SwitchCentral(config-if-range)# switchport access vlan 999
SwitchCentral(config-if-range)# shutdown
SwitchCentral(config-if-range)# exit
```

### 4.2 Configuración de Switches Clientes (Hospitales)

Todos los switches periféricos operan como clientes VTP. Aprenden la existencia de las VLANs, pero la asignación de puertos se realiza de manera local.

**4.2.1 Configuración Básica y Sincronización VTP**
```bash
SwitchH1> enable
SwitchH1# configure terminal
SwitchH1(config)# hostname Switch_Hosp1_202300694
SwitchH1(config)# enable secret 202300694

! Configuración VTP como Cliente para heredar las VLANs del Server
SwitchH1(config)# vtp mode client
SwitchH1(config)# vtp domain 202300694
SwitchH1(config)# vtp password area1
```

**4.2.2 Configuración de Puertos Troncales (Enlace de Subida)**
```bash
! Configuración del EtherChannel hacia el Switch Central usando PAgP
SwitchH1(config)# interface range fa0/1 - 3
SwitchH1(config-if-range)# channel-group 1 mode desirable
SwitchH1(config-if-range)# exit

! Aplicación del trunk y VLAN nativa para evitar Native VLAN Mismatch (CDP Error)
SwitchH1(config)# interface port-channel 1
SwitchH1(config-if)# switchport mode trunk
SwitchH1(config-if)# switchport trunk native vlan 99
SwitchH1(config-if)# exit
```

**4.2.3 Configuración de Puertos de Acceso (Hacia Hubs y PCs finales)**

```bash
! Configuración de los puertos locales destinados a usuarios o hubs
SwitchH1(config)# interface fa0/4
SwitchH1(config-if)# switchport mode access
SwitchH1(config-if)# switchport access vlan 14  ! Asignación a VLAN Quirófano
SwitchH1(config-if)# exit

SwitchH1(config)# interface fa0/5
SwitchH1(config-if)# switchport mode access
SwitchH1(config-if)# switchport access vlan 34  ! Asignación a VLAN Emergencias
SwitchH1(config-if)# exit
```

**4.2.4 Configuración de Seguridad en Puertos Libres**

```bash
! Aislamiento de puertos sobrantes en el hospital local (Defensa en Profundidad)
SwitchH1(config)# interface range fa0/6 - 24
SwitchH1(config-if-range)# switchport mode access
SwitchH1(config-if-range)# switchport access vlan 999
SwitchH1(config-if-range)# shutdown
SwitchH1(config-if-range)# exit
```

---


## 5. Resumen de Configuración y Observaciones 📋

### 5.1 Conceptos Clave Implementados
- **Subnetting con VLANs:** Separación lógica de servicios hospitalarios en 4 VLANs principales
- **Enrutamiento Estático Inter-VLAN:** Comunicación entre hospitales y entre VLANs del mismo hospital
- **Segmentación por Departamento:** Quirófano, Administración, Emergencias y Laboratorio aislados
- **Enlaces P2P Optimizados:** Uso de /30 para enlaces entre routers

### 5.2 Justificación de Máscaras
| VLAN | Nombre | Hosts Activos | Máscara | CIDR | Justificación |
| :--- | :--- | :---: | :--- | :--- | :--- |
| 14 | Quirófano | 4 | 255.255.255.0 | /24 | Escalabilidad hospitalaria (250+ hosts) |
| 24 | Administración | 2 | 255.255.255.0 | /24 | Escalabilidad para crecimiento |
| 34 | Emergencias | 4 | 255.255.255.0 | /24 | Escalabilidad para nuevas estaciones |
| 44 | Laboratorio | 4 | 255.255.255.0 | /24 | Escalabilidad para equipos de análisis |
| - | Enlaces P2P | 2 | 255.255.255.252 | /30 | Mínimo necesario (solo 2 hosts) |


### 6.1 Problemas Encontrados y Soluciones
| Problema | Causa | Solución |
| :--- | :--- | :--- |
| Trunks sin VLAN convergente | Topología original sin hub | Se implementó VLAN 99 nativa en todos los trunks hacia Switch Central |
| Gestión de switches distante | IPs en VLAN de datos | Se asignó IP a cada switch en VLAN 99 para OOB management |
| Escalabilidad limitada | Red punto a punto | Se agregó Switch-Central como concentrador con puertos 1-6 para todos los hospitales |
| Broadcast flood en trunks | Sin separación de tráfico de control | VLAN 99 aísla el tráfico de gestión del tráfico de datos hospitalario |

### 6.2 Mejoras Futuras
- Implementar enrutamiento dinámico (RIPv2 o OSPF) para flexibilidad
- Agregar listas de control de acceso (ACLs) para seguridad entre VLANs
- Configurar DHCP en cada VLAN para asignación automática
- Implementar redundancia con HSRP en routers principales
- Agregar Sistema de Nombrado (DNS) para resolución de hosts
- Implementar monitoreo SNMP de equipos de red
- Agregar compresión de ancho de banda en enlaces inter-hospital

---

## Notas Finales

Este manual documenta la implementación de una red hospitalaria distribuida con subnetting, VLANs y convergencia mediante Switch Central. La configuración utiliza 4 VLANs operacionales (Quirófano, Administración, Emergencias, Laboratorio) más 1 VLAN nativa (99) para transporte de trunks hacia un punto central de convergencia.

**Puntos clave de esta implementación:**
- Separación clara de servicios hospitalarios por VLAN
- VLAN nativa 99 como transporte de trunks entre switches periféricos
- Switch Central como concentrador de troncales (puerto 1-6)
- Enrutamiento estático para máximo control sobre el flujo de datos
- Topología en estrella con Switch Central en el centro
- Escalabilidad mediante uso de /24 en VLANs principales
- Gestión Out-of-Band (OOB) mediante VLAN 99 en cada switch
- Hosts limitados para mayor seguridad en áreas críticas

**Estudiante:** Eduardo Sebastián Gutiérrez Felipe
**Carné:** 202300694  
**Fecha:** 09 de abril de 2026
**Clase:** Redes 1 - Primer Semestre 2026
