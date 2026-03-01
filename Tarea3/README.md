# Configuración de VTP con 1 Switch Servidor y 3 Switches Cliente

## Topología

* 1 Switch Central → VTP Server
* 3 Switches → VTP Client

Distribución:

* Cliente 1 → VLAN 10 ADMIN → 1 PC
* Cliente 2 → VLAN 20 MERCA → 2 PCs
* Cliente 3 → VLAN 30 VENTAS → 3 PCs

---

## 1. Configuración del Switch Central (Servidor)

```
enable
configure terminal

vtp mode server
vtp domain TAREA3

vlan 10
name ADMIN
exit

vlan 20
name MERCA
exit

vlan 30
name VENTAS
exit
```

---

## 2. Configurar enlaces hacia los clientes como TRUNK

```
interface range fa0/1 - 3
switchport mode trunk
exit
```

---

## 3. Configuración de Switch Cliente 1

```
enable
configure terminal

vtp mode client
vtp domain TAREA3

interface fa0/2
switchport mode trunk
exit

interface fa0/1
switchport mode access
switchport access vlan 10
exit
```

---

## 4. Configuración de Switch Cliente 2

```
enable
configure terminal

vtp mode client
vtp domain TAREA3

interface fa0/2
switchport mode trunk
exit

interface range fa0/1 - 2
switchport mode access
switchport access vlan 20
exit
```

---

## 5. Configuración de Switch Cliente 3

```
enable
configure terminal

vtp mode client
vtp domain TAREA3

interface fa0/2
switchport mode trunk
exit

interface range fa0/1 - 3
switchport mode access
switchport access vlan 30
exit
```

---

## Espacio para Evidencias

### Imagen 1 - Topología de la Red en Packet Tracer
![IMG 1](img/1.png)

### Imagen 2 - Configuración del Switch Central (Servidor)
![IMG 2](img/2.png)

### Imagen 3 - Configuración del Switch Central (Servidor)
![IMG 3](img/3.png)

### Imagen 4 - Configuración del Switch Cliente 1
![IMG 4](img/4.png)

### Imagen 5 - Configuración del Switch Cliente 2
![IMG 5](img/5.png)

### Imagen 6 - Configuración del Switch Cliente 3
![IMG 6](img/6.png)

### Imagen 7 - Pruebas de Conectividad entre PCs de diferentes VLANs (ping)
![IMG 7](img/7.png)

### Imagen 8 - Más pruebas de conectividad entre PCs de diferentes VLANs (ping)
![IMG 8](img/8.png)

### Imagen 9 - Vlan brief
![IMG 9](img/9.png)

### Imagen 10 - vtp status
![IMG 10](img/10.png)

### Imagen 11 - show interfaces trunk
![IMG 11](img/11.png)
