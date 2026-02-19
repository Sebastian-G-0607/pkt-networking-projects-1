# Redes1_1S_2026_202300694
Cisco Packet Tracer practices

## IP UTILIZADAS
La siguiente tabla está dividida en los 10 departamentos de la empresa. Cada sección contiene el listado de IPs de las computadoras en ese departamento. Las IP siguen el formato: `192.178.94.XX`.

| Sección | IPs (ejemplo) |
|---|---|
| Recepción | 192.178.94.1<br>192.178.94.2<br>192.178.94.3<br>192.178.94.4<br>192.178.94.5<br>192.178.94.6<br>192.178.94.7<br>192.178.94.8<br>192.178.94.9<br>192.178.94.10<br>192.178.94.11 |
| Contabilidad | 192.178.94.12<br>192.178.94.13<br>192.178.94.14<br>192.178.94.15<br>192.178.94.16<br>192.178.94.17<br>192.178.94.18<br>192.178.94.19 |
| Legal | 192.178.94.20<br>192.178.94.21<br>192.178.94.22<br>192.178.94.23<br>192.178.94.24 |
| Sala de reuniones | 192.178.94.25<br>192.178.94.26<br>192.178.94.27<br>192.178.94.28<br>192.178.94.29 |
| Arquitectura | 192.178.94.30<br>192.178.94.31<br>192.178.94.32<br>192.178.94.33<br>192.178.94.34<br>192.178.94.35 |
| Planos | 192.178.94.36<br>192.178.94.37<br>192.178.94.38<br>192.178.94.39<br>192.178.94.40 |
| Urbanismo | 192.178.94.41<br>192.178.94.42<br>192.178.94.43<br>192.178.94.44<br>192.178.94.45 |
| Dirección general | 192.178.94.46<br>192.178.94.47<br>192.178.94.48<br>192.178.94.49 |
| Ingeniería civil | 192.178.94.50<br>192.178.94.51<br>192.178.94.52<br>192.178.94.53<br>192.178.94.54 |
| Servidores principales | 192.178.94.56<br>192.178.94.57<br>192.178.94.58<br>192.178.94.59<br>192.178.94.60 |

## COMANDOS DE CONFIGURACIÓN
Listado de comandos de Packet Tracer / Cisco IOS utilizados para configurar el hostname y la contraseña de acceso de los switches.

### 1. Acceso al modo privilegiado

El switch inicia en Modo Usuario (identificado por el símbolo `>`), el cual solo permite visualización básica. Para ejecutar comandos de configuración y diagnóstico avanzado, se debe ingresar al Modo Privilegiado.

```
Switch> enable
Switch#
```

### 2. Acceso al modo de configuración global

Este modo permite modificar la configuración activa del dispositivo.


```
Switch# configure terminal
Switch(config)#
```

### 3. Asignación de hostname

```
Switch(config)# hostname Ejemplo
Ejemplo(config)#
```
El prompt del sistema se actualizará y reflejará el nuevo nombre asignado.

### 4. Modo seguro

El comando enable secret asigna una contraseña y le aplica un cifrado fuerte MD5 inmediatamente.

```
Switch(config)# enable secret Admin123
```

### 5. Ver las contraseñas configuradas

```
Switch# show running-config
```

### 6. Salir del modo de configuración

Para regresar un nivel en la jerarquía de comandos se utiliza el comando `exit`.

```
NuevoNombre(config)# exit
NuevoNombre#
```

### 7. Guardar la configuración

Para asegurar que los cambios realizados se mantengan después de un reinicio, es necesario guardar la configuración activa en la memoria no volátil (NVRAM).

```
NuevoNombre# write memory
```

### 8. Verificar la configuración de inicio

```
Ejemplo# show startup-config
```

## CONFIGURACIÓN DE VPCs
Distribución de las 10 áreas de la empresa con sus respectivas IPs, mostrando la configuración de cada VPC (Virtual PC) en Packet Tracer.

![VPC 1](images/vpc1.png)
![VPC 2](images/vpc2.png)
![VPC 3](images/vpc3.png)
![VPC 4](images/vpc4.png)
![VPC 5](images/vpc5.png)
![VPC 6](images/vpc6.png)
![VPC 7](images/vpc7.png)
![VPC 8](images/vpc8.png)
![VPC 9](images/vpc9.png)
![VPC 10](images/vpc10.png)
![VPC 11](images/vpc11.png)
![VPC 12](images/vpc12.png)
![VPC 13](images/vpc13.png)
![VPC 14](images/vpc14.png)
![VPC 15](images/vpc15.png)

## PING ENTRE VPCs
Prueba de conectividad entre las VPCs utilizando el comando `ping` para verificar la comunicación entre ellas. Se muestran los resultados de los pings realizados entre diferentes VPCs.

![Pign 1](images/ping1.png)
![Pign 2](images/ping2.png)
![Pign 3](images/ping3.png)
![Pign 4](images/ping4.png)
![Pign 5](images/ping5.png)
![Pign 6](images/ping6.png)
![Pign 7](images/ping7.png)
![Pign 8](images/ping8.png)
![Pign 9](images/ping9.png)
![Pign 10](images/ping10.png)

## PAQUETES ARP E ICMP
Espacio para 2 imágenes que muestren capturas de paquetes ARP e ICMP (por ejemplo desde la herramienta de simulación o capturas de pantalla).

![ARP 1](images/arp1.png)
![ARP 2](images/arp2.png)
![ARP 3](images/arp3.png)
![ARP 4](images/arp4.png)
![ARP 5](images/arp5.png)
![ARP 6](images/arp6.png)
![ARP 7](images/arp7.png)
![ARP 8](images/arp8.png)
![ARP 9](images/arp9.png)
![ARP 10](images/arp10.png)
![ARP 11](images/arp11.png)

---

