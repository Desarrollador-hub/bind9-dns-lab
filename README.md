#Servidor DNS (BIND9) + Apache con dominio propio
Laboratorio de infraestructura: Servidor DNS autoritativo sobre Debian 13,
resolviendo un dominio interno (lab.local) hacia un servidor Apache,
accesible desde otra maquina en una Red Interna en VirtualBox.

## Arquitectua
- Servidor: Debian 13, IP estatica 10.10.10.10 (Red Interna)
- Bind9 configurado con zona forward y reverse
- Apache con Virtual Host respondiendo a servidor-implementacion.lab.local,
  www.lablocal
- Cliente de prueba en la misma red, resolviendo el dominio correctamente

## Archivos
- named.conf.options / named.conf.local: configuracion de BIND9
- zones/db.lab.local: zona forward (nombre a IP)
- zones/db.10.10.10: zona reverse (IP a nombre)
- lab-local.conf: Virtual Host de Apache
