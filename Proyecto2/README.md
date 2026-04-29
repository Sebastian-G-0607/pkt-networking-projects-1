# DOCUMENTO README - PROYECTO DE RED BANTECH GT

**Autor:** Sebastian Gutierrez

A continuación se presenta la documentación técnica detallada del proyecto de integración de red para BanTech GT, cumpliendo con todos los requerimientos de arquitectura, enrutamiento y alta disponibilidad.

---

## CAPTURAS DE LA TOPOLOGIA FINAL

### Topología Global en Packet Tracer
![Topología Global](./img/topologia-global.png)

### Sede Occidente
![Sede Occidente](./img/sede-occidente.png)

### Sede Norte
![Sede Norte](./img/sede-norte.png)

### Sede Oriente
![Sede Oriente](./img/sede-oriente.png)

### Data Center / Sede Central
![Data Center](./img/data-center.png)

---

## TABLAS DE SUBNETTING Y ASIGNACION DE IPs

### SEDE OCCIDENTE (Protocolo: EIGRP AS 100)

**Red Base:** 192.168.94.0/24 (VLSM)

| Departamento | Rango de IPs | Máscara |
|---|---|---|
| Cajas | 192.168.94.X | /X |
| Asesores | 192.168.94.X | /X |
| Gerencia | 192.168.94.X | /X |
| Seguridad | 192.168.94.X | /X |

> **Nota:** Completar con el rango asignado en tu VLSM

### SEDE NORTE (Protocolo: OSPF Area 0)

**Red Base:** 192.168.95.0/24

> **Nota:** Subredes asignadas según requerimientos (Completar con tu VLSM local).

### SEDE ORIENTE (Protocolo: RIPv2 y HSRP)

**Red Base:** 192.168.96.0/24

#### VLAN 94 - Plataforma (60 hosts)

| Dispositivo | IP | Descripción |
|---|---|---|
| Red | 192.168.96.0 | /26 |
| Gateway (IP Virtual HSRP) | 192.168.96.1 | - |
| MS1 (Activo) | 192.168.96.2 | Router activo |
| MS2 (Respaldo) | 192.168.96.3 | Router respaldo |
| Rango útil | 192.168.96.4 - 192.168.96.62 | Para hosts |

#### VLAN 84 - Bóveda (40 hosts)

| Dispositivo | IP | Descripción |
|---|---|---|
| Red | 192.168.96.64 | /26 |
| Gateway (IP Virtual HSRP) | 192.168.96.65 | - |
| MS1 (Activo) | 192.168.96.66 | Router activo |
| MS2 (Respaldo) | 192.168.96.67 | Router respaldo |
| Rango útil | 192.168.96.68 - 192.168.96.126 | Para hosts |

### SEDE CENTRAL / DATA CENTER (Enrutamiento Estático)

**Red Base:** 192.168.97.0/24

#### VLAN 24 - Web_Apps (28 hosts)

| Concepto | IP | Máscara |
|---|---|---|
| Red | 192.168.97.0 | /27 |
| Gateway | 192.168.97.1 | - |
| Rango útil | 192.168.97.2 - 192.168.97.30 | - |

#### VLAN 14 - Core_BD (14 hosts)

| Concepto | IP | Máscara |
|---|---|---|
| Red | 192.168.97.32 | /28 |
| Gateway | 192.168.97.33 | - |
| Rango útil | 192.168.97.34 - 192.168.97.46 | - |

#### VLAN 34 - NOC (10 hosts)

| Concepto | IP | Máscara |
|---|---|---|
| Red | 192.168.97.48 | /28 |
| Gateway | 192.168.97.49 | - |
| Rango útil | 192.168.97.50 - 192.168.97.62 | - |

---

## ENLACES PUNTO A PUNTO (Subredes /30)

| Enlace | Red | Máscara |
|---|---|---|
| CORE-1 a R-Occidente | 10.94.0.12 | /30 |
| CORE-3 a R-Wan | 10.94.0.16 | /30 |
| R-Wan a R-Norte | 10.94.0.24 | /30 |
| CORE-2 a R-Central2 | 10.94.0.16 | /30 |
| MS1 a Backbone | 10.0.0.0 | /30 |

---

## JUSTIFICACIONES TECNICAS DE DISENO POR SEDE

### BACKBONE CORE (OSPF Area 0)

Se seleccionó OSPF como protocolo de enrutamiento principal debido a su rápida convergencia y su naturaleza de estado de enlace, ideal para el núcleo de la empresa. Los equipos CORE-1, CORE-2 y CORE-3 (Multilayer Switches) manejan el tráfico pesado intercambiando mapas completos de red sin generar cuellos de botella.

### SEDE OCCIDENTE (EIGRP AS 100)

Para cumplir con los planes de expansión regional, se implementó EIGRP. Para lograr la conectividad global sin comprometer el diseño del backbone, se configuró el CORE-1 como un router traductor (ASBR), ejecutando una redistribución mutua. Esto inyecta las rutas EIGRP dentro de OSPF como rutas externas (O E2) y viceversa.

### SEDE NORTE (OSPF y Rapid PVST+)

La sede se enruta nativamente en OSPF a través de R-Wan. Para la capa 2, se activó Rapid PVST+ en los switches de acceso, lo cual garantiza una resolución de bucles físicos en fracciones de segundo, vital para la redundancia exigida en el requerimiento.

### SEDE ORIENTE (RIPv2 y HSRP)

Al ser una institución financiera legada adquirida recientemente, se mantuvo RIPv2 como protocolo de enrutamiento, redistribuyéndolo hacia OSPF en la frontera. La característica crítica de esta sede es la redundancia de Gateway. Se implementó HSRP entre los switches multicapa MS1 y MS2. MS1 funciona como el enrutador activo (Prioridad 110) y MS2 como respaldo. Ante cualquier fallo de hardware en MS1, MS2 asume la IP Virtual (.1 y .65) sin que las PCs de Plataforma y Bóveda pierdan conexión.

### SEDE CENTRAL / DATA CENTER (Rutas Estáticas y EtherChannel)

Por políticas de estricta seguridad de la información, el Data Center no participa en los protocolos de enrutamiento dinámico interno. Se aisló utilizando enrutamiento estático, creando una ruta por defecto desde SW-Central-Distribución hacia R-Central1/R-Central2, y rutas estáticas de retorno en los routers que luego fueron redistribuidas hacia el OSPF del backbone.

A nivel de capa de acceso, para soportar las ráfagas masivas de tráfico hacia los servidores, se implementó EtherChannel con protocolo LACP entre el switch de distribución y el de acceso, sumando dos enlaces físicos Gigabit en un solo canal lógico para balanceo de carga y tolerancia a fallos.

---

## EXTRACTOS DE LAS CONFIGURACIONES MAS IMPORTANTES

### Redistribución OSPF-EIGRP (En CORE-1)

```
router eigrp 100
network 10.94.0.12 0.0.0.3
redistribute ospf 1 metric 10000 100 255 1 1500

router ospf 1
network 10.94.0.0 0.0.0.3 area 0
redistribute eigrp 100 subnets
```

### Alta Disponibilidad HSRP (En Sede Oriente - MS1)

```
ip routing

interface vlan 94
ip address 192.168.96.2 255.255.255.192
standby 1 ip 192.168.96.1
standby 1 priority 110
standby 1 preempt

interface vlan 84
ip address 192.168.96.66 255.255.255.192
standby 2 ip 192.168.96.65
standby 2 priority 110
standby 2 preempt
```

### Enrutamiento Legado y Redistribución (En Sede Oriente / Backbone)

```
router rip
version 2
no auto-summary
network 192.168.96.0
network 10.0.0.0

router ospf 1
redistribute rip subnets
```

### EtherChannel LACP (En Sede Central - SW-Distribución)

```
interface range GigabitEthernet1/0/1 - 2
channel-group 1 mode active

interface port-channel 1
switchport mode trunk
```

### Enrutamiento Estático y Puertos Enrutados (En Sede Central)

**En SW-Central-Distribución:**

```
interface GigabitEthernet1/0/24
no switchport
ip address 10.97.0.2 255.255.255.252
ip route 0.0.0.0 0.0.0.0 10.97.0.1
```

**En R-Central1 (o R-Central2):**

```
interface GigabitEthernet0/1
ip address 10.97.0.1 255.255.255.252
ip route 192.168.97.0 255.255.255.0 10.97.0.2

router ospf 1
redistribute static subnets
```

---

## PRUEBAS Y VALIDACIONES (ANEXOS REQUERIDOS)

### A. PRUEBA DE CONVERGENCIA HSRP

Captura de `show standby` en MS1 mostrando State: Active

![HSRP State - MS1 Activo](./img/hsrp-state-ms1.png)

Captura de la terminal de la PC de Bóveda ejecutando un ping continuo hacia Occidente (ping -t 192.168.94.X), mostrando la pérdida mínima de paquetes al desconectar el cable de MS1 y su recuperación exitosa por MS2

![HSRP Convergencia - Ping Continuo](./img/hsrp-convergencia-ping.png)

### B. PRUEBA DE CAPACIDAD EN DATA CENTER

Captura de `show etherchannel summary` en el SW-Central-Distribución, mostrando el Port-channel 1 en estado (SU) - In Use y los puertos físicos asociados

![EtherChannel Summary](./img/etherchannel-summary.png)

### C. PRUEBA DE CONECTIVIDAD GLOBAL

Capturas de `show ip route` en R-Norte evidenciando rutas O E2 (EIGRP de Occidente)

![Rutas OSPF Externas](./img/show-ip-route-norte.png)

Captura de ping exitoso desde la VLAN de Cajas (Occidente) hacia la VLAN Core_BD (Central)

![Ping Occidente a Data Center](./img/ping-occidente-datacenter.png)

Captura de ping exitoso desde la VLAN Plataforma (Oriente) hacia la VLAN de Administración (Norte)

![Ping Oriente a Norte](./img/ping-oriente-norte.png)

---

*Documento generado como parte del Proyecto 2 - Red BanTech GT*
