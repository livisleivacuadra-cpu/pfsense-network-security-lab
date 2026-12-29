# Operación Centinela III — Network Security Lab con pfSense

## Descripción del proyecto

Proyecto académico colaborativo desarrollado en el módulo de Administración y Manejo del Riesgo del Técnico en Ciberseguridad de la Universidad Latina de Costa Rica.

El laboratorio consistió en implementar una infraestructura de red segmentada mediante pfSense para proteger los servicios de NovaRetail, una empresa ficticia representada por la aplicación OWASP Juice Shop.

Se configuraron redes LAN y DMZ, reglas de firewall, direccionamiento IP y rutas de comunicación. También se realizaron pruebas de conectividad, análisis de tráfico y resolución de problemas.

**Fecha de finalización:** diciembre de 2026.

## Objetivos

- Implementar un firewall mediante pfSense.
- Segmentar la infraestructura en redes LAN y DMZ.
- Configurar direccionamiento IPv4 y enrutamiento.
- Controlar el tráfico entre segmentos de red.
- Verificar conexiones permitidas y bloqueadas.
- Diagnosticar y solucionar problemas de conectividad.
- Analizar tráfico mediante herramientas de seguridad.
- Documentar resultados y recomendaciones.

## Herramientas y tecnologías

| Herramienta | Función |
|---|---|
| VirtualBox | Virtualización de infraestructura |
| pfSense CE | Firewall y enrutamiento |
| Parrot Security OS | Cliente de pruebas |
| Ubuntu Server 24.04.3 | Servidor NovaRetail |
| Docker | Despliegue de aplicaciones |
| OWASP Juice Shop | Aplicación web de laboratorio |
| Nmap | Verificación de puertos y servicios |
| Burp Suite Community | Análisis de solicitudes HTTP |
| Wireshark | Captura y análisis de paquetes |

## Arquitectura de red

```text
        Parrot Security OS
          192.168.77.10
                 |
          CYBERLAB-LAN
         192.168.77.0/24
                 |
        LAN: 192.168.77.1
          +-----------+
          |  pfSense  |
          +-----------+
        DMZ: 192.168.78.1
                 |
          CYBERLAB-DMZ
         192.168.78.0/24
                 |
          Ubuntu Server
          192.168.78.20
                 |
              Docker
          OWASP Juice Shop
              TCP/3000
```

## Inventario técnico

| Componente | Dirección IP | Función |
|---|---|---|
| Parrot Security OS | 192.168.77.10/24 | Cliente de pruebas |
| pfSense LAN | 192.168.77.1/24 | Gateway LAN |
| pfSense OPT1 | 192.168.78.1/24 | Gateway DMZ |
| NovaRetail | 192.168.78.20/24 | Servidor de aplicaciones |
| Juice Shop | TCP/3000 | Servicio web |

La interfaz WAN de pfSense utilizó un adaptador NAT durante la instalación.

## Implementación del laboratorio

### Fase 1 — Configuración de infraestructura

- Configuración de máquinas virtuales.
- Creación de redes internas en VirtualBox.
- Configuración de interfaces LAN y OPT1 en pfSense.
- Asignación de direcciones IPv4.
- Configuración de rutas entre subredes.

### Fase 2 — Administración del firewall

- Configuración de reglas de acceso entre LAN y DMZ.
- Habilitación del acceso previsto a Juice Shop mediante TCP/3000.
- Verificación de bloqueos de conexiones iniciadas desde la DMZ.
- Revisión de registros del firewall.

### Fase 3 — Verificación de servicios

- Comprobación de disponibilidad mediante Nmap.
- Acceso a la aplicación desde Parrot Security OS.
- Análisis de solicitudes HTTP mediante Burp Suite.
- Captura de paquetes mediante Wireshark.
- Identificación del establecimiento de conexiones TCP.

### Fase 4 — Troubleshooting

Durante las pruebas iniciales se presentó un problema de conectividad entre Parrot y NovaRetail.

**Problema identificado:** la regla de firewall LAN apuntaba a una dirección IP anterior del servidor.

**Proceso de diagnóstico:**

- Verificamos el direccionamiento IP de los equipos.
- Comprobamos la configuración de rutas.
- Revisamos la disponibilidad del servicio.
- Inspeccionamos las reglas y registros de pfSense.
- Identificamos el destino incorrecto en la regla LAN.

**Solución aplicada:**

Actualizamos la dirección IP de destino en la regla del firewall, pasando de 192.168.77.20 a 192.168.78.20.

**Resultado:**

Se restableció el acceso a OWASP Juice Shop y se verificó el tráfico permitido mediante los registros de pfSense.

## Resultados obtenidos

| Prueba | Resultado |
|---|---|
| Acceso LAN hacia Juice Shop | Permitido |
| Disponibilidad del puerto TCP/3000 | Verificada |
| Solicitud HTTP a Juice Shop | 200 OK |
| Conexión de prueba DMZ hacia Parrot | Bloqueada |
| Conexión de prueba DMZ hacia 192.0.2.1 | Bloqueada |
| Corrección de regla LAN | Exitosa |
| Captura de tráfico HTTP | Exitosa |
| Establecimiento de conexión TCP | Verificado |

## Hallazgos de seguridad

### Hallazgo 1 — Comunicaciones HTTP sin cifrado

Se identificó tráfico HTTP legible mediante Wireshark y Burp Suite.

La prueba permitió observar el contenido y los metadatos de una consulta pública de laboratorio, sin incluir credenciales ni información de clientes.

**Recomendación:** implementar HTTPS mediante TLS y verificar posteriormente el cifrado de las comunicaciones.

### Hallazgo 2 — Destino incorrecto en regla de firewall

Se identificó una configuración desactualizada que impedía el acceso legítimo al servicio.

**Estado:** corregido y verificado durante el laboratorio.

**Recomendación:** mantener actualizado el
