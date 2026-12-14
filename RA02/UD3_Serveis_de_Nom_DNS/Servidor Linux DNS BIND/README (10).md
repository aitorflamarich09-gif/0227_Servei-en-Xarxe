# Memoria de la pràctica: servidor DNS amb BIND9



## 1. Preparació del servidor i xarxa

### 1. Preparación del servidor: nombre del equipo

La captura muestra el intento de establecer el hostname del servidor. Se copia la orden tal como aparece en la terminal, aunque la imagen tiene caracteres poco nítidos.

![Hostname.png](<IMG/Hostname.png>)

```text
sudo hostnamectl set-hostname nsl
```

### 2. Preparación del servidor: archivo hosts

Se muestra el contenido visible de `/etc/hosts`, con la entrada local del servidor. No aparece una orden de terminal en esta captura.

![Nano hosts.png](<IMG/Nano hosts.png>)

```text
127.0.0.1 localhost
127.0.1.1 nls.serveisi1.test nsl
```

### 3. Comprobación inicial del nombre, interfaces y rutas

La terminal recoge las comprobaciones del hostname, el nombre FQDN, las interfaces y las rutas. También se ve un intento fallido con `ip routes` y, a continuación, `ip route`.

![Comandos prueba nom,interficie i ruta.png](<IMG/Comandos prueba nom,interficie i ruta.png>)

```text
hostname
hostname -f
ip -br address
ip routes
ip route
```

### 4. Edición de Netplan

La captura muestra la orden usada para abrir el archivo de configuración de Netplan.

![sudo netplan.png](<IMG/sudo netplan.png>)

```text
sudo nano /etc/netplan/50-cloud-init.yaml
```

### 5. Generar y probar Netplan

Se ven las dos órdenes ejecutadas para generar y probar la configuración de red.

![comandos netplan.png](<IMG/comandos netplan.png>)

```text
sudo netplan generate
sudo netplan try
```


## 2. Actualització del sistema i instal·lació de BIND9

### 6. Resultado de netplan try

La terminal muestra la pregunta de confirmación de Netplan y el tiempo disponible para aceptar los cambios.

![Generate i try.png](<IMG/Generate i try.png>)

```text
Do you want to keep these settings?
Press ENTER before the timeout to accept the new configuration
Changes will revert in 114 seconds
```

### 7. Actualizar los repositorios

La captura muestra la orden de actualización y el resultado que aparece en pantalla: los repositorios están intentando conectar.

![update.png](<IMG/update.png>)

```text
sudo apt update
Ign:1 http://archive.ubuntu.com/ubuntu noble InRelease
Ign:2 http://security.ubuntu.com/ubuntu noble-security InRelease
0% [Conectando a archive.ubuntu.com] [Conectando a security.ubuntu.com]
```

### 8. Instalación de BIND9

Se muestra la instalación de BIND9, sus utilidades y las herramientas DNS. La terminal queda esperando la confirmación de la instalación.

![installar bind9.png](<IMG/installar bind9.png>)

```text
sudo apt install bind9 bind9-utils dnsutils
```

### 9. Comprobar el servicio y la resolución externa

La captura muestra la validación de la configuración, el reinicio/arranque del servicio y una consulta a Google desde localhost. El resultado de `dig` aparece con estado `NOERROR`.

![comprabacion despues de tocar bind.png](<IMG/comprabacion despues de tocar bind.png>)

```text
sudo named-checkconf
sudo systemctl restart bind9
sudo systemctl start bind9
dig @127.0.0.1 google.com A
```


## 3. Creació i configuració de les zones DNS

### 10. Crear el directorio para los archivos de zona

Se crea el directorio `/etc/bind/zones` para guardar los archivos de las zonas DNS.

![crear carpeta.png](<IMG/crear carpeta.png>)

```text
sudo mkdir -p /etc/bind/zones
```

### 11. Declarar la zona directa y la inversa

Se muestra una versión del contenido de `named.conf.local`, con la zona primaria y la zona inversa. Se transcribe lo visible en el editor.

![nano bind.png](<IMG/nano bind.png>)

```text
zone "serveisXX.test" {
    type primary;
    file "/etc/bind/zones/db.serveisXX.test";
    allow-transfer { 192.168.2.14; };
    notify yes;
};

zone "C.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.2";
    allow-transfer { 192.168.2.14; };
    notify yes;
```

### 12. Crear el archivo de zona directa

La imagen muestra el contenido del archivo de zona directa: SOA, NS, registros A y un alias CNAME. Se conserva el texto visible.

![bind soa.png](<IMG/bind soa.png>)

```text
$TTL 604800
@ IN SOA nsl.serveisil.test. admin.serveisl.test. (
    2026113001 ; serial
    3600 ; refresh
    900 ; retry
    2419200 ; expire
    86400 ) ; Negative cache TTL
@ IN NS nsl.serveisil.test.
nsl IN A 192.168.2.11
gw IN A 192.168.2.254
client IN A 192.168.2.11
server IN CNAME nsl.serveisll.test.
```

### 13. Archivo de zona inversa: primera captura

Se muestra el contenido de una versión del archivo de zona inversa. Se transcriben los registros PTR que aparecen en la imagen.

![2026-12-02 19_35_53-Oracle VirtualBox Gestor.png](<IMG/2026-12-02 19_35_53-Oracle VirtualBox Gestor.png>)

```text
$TTL 604800
@ IN SOA nsl.serveisll.test. admin.serveisll.test. (
    2026113001
    3600
    900
    2419200
    86400 )
@ IN NS nsl.serveis11.test.
11 IN PTR nsl.serveisll.test.
254 IN PTR gw.serveisll.test.
11 IN PTR client.serveis11.test.
```

### 14. Archivo de zona inversa: segunda captura

Se ve otra captura del archivo inverso, con los registros PTR que aparecen en esa versión.

![2026-12-02 19_36_02-Greenshot.png](<IMG/2026-12-02 19_36_02-Greenshot.png>)

```text
$TTL 604800
@ IN SOA nsl.serveisll.test. admin.serveisll.test. (
    2026113001
    3600
    900
    2419200
    86400 )
@ IN NS nsl.serveis11.test.
1 IN PTR nsl.serveisll.test.
254 IN PTR gw.serveisll.test.
1 IN PTR client.serveis11.test.
```

### 15. Archivo de zona inversa

Se muestra otra versión del archivo de zona inversa, con los registros PTR visibles.

![invers.png](<IMG/invers.png>)

```text
$TTL 604800
@ IN SOA nsl.serveisll.test. admin.serveisll.test. (
    2026113001
    3600
    900
    2419200
    86400 )
@ IN NS nsl.serveis11.test.
1 IN PTR nsl.serveisll.test.
254 IN PTR gw.serveisll.test.
1 IN PTR client.serveis11.test.
```

### 16. Guardar el archivo de zona inversa

La captura muestra el nombre de archivo que aparece en la ventana de guardado de Nano. No aparece un comando de terminal.

![cambiar nom.png](<IMG/cambiar nom.png>)

```text
File Name to Write: /etc/bind/db.192.168.2
```

### 17. Declaración de zonas en named.conf.local

Se muestra la declaración de la zona primaria y de la zona inversa en `named.conf.local`. La transcripción conserva los valores que se alcanzan a leer en la captura.

![bind named.png](<IMG/bind named.png>)

```text
zone "serveisll.test" {
    type primary;
    file "/etc/bind/zones/db.serveisXX.test";
    allow-transfer { 192.168.56.101; };
    notify yes;
};

zone "2.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.2";
    allow-transfer { 192.168.56.101; };
    notify yes;
```

### 18. Editar el archivo de zona y validar las zonas

La terminal muestra la edición del archivo de zona y las dos comprobaciones con `named-checkzone`. Se copia el comando tal como aparece.

![sudo nano name-checkzone.png](<IMG/sudo nano name-checkzone.png>)

```text
sudo nano /etc/bind/db.serveisi11.test
sudo named-checkzone serveisll.test /etc/bind/db.serveis11.test
sudo named-checkzone 2.168.192.in-addr.arpa /etc/bind/db.192.168.2
```


## 4. Validació i proves de resolució al servidor

### 19. Consulta A del servidor DNS

La captura muestra una consulta A para el nombre del servidor. El resultado que aparece es `NXDOMAIN`; por tanto, esta imagen documenta una prueba fallida, no una resolución correcta.

![dig 1.png](<IMG/dig 1.png>)

```text
dig @192.168.2.11 nsl.serveisll.test A
```

### 20. Consulta A del alias server

Se consulta el nombre `server` de la zona. La respuesta visible es `NXDOMAIN`.

![dig 2.png](<IMG/dig 2.png>)

```text
dig @192.168.2.11 server.serveisll.test A
```

### 21. Consulta A del gateway

Se consulta el registro A del gateway. La respuesta visible es `NXDOMAIN`.

![dig 3.png](<IMG/dig 3.png>)

```text
dig @192.168.2.11 gw.serveisll.test A
```

### 22. Consulta inversa PTR

Se realiza una consulta inversa de la IP del servidor. En la captura aparece primero un timeout y después `SERVFAIL`.

![dig 4.png](<IMG/dig 4.png>)

```text
dig @192.168.2.11 -x 192.168.2.11
```

### 23. Declarar la zona secundaria waytoit.test

Se muestra la declaración de `waytoit.test` como zona secundaria en `named.conf.local`. Se transcribe la configuración visible.

![bind named 2.png](<IMG/bind named 2.png>)

```text
zone "waytoit.test" {
    type secondary;
    file "/var/cache/bind/db.waytoit.test";
    primaries { 192.168.2.254; };
};
```


## 5. Zona secundària i diagnosi

### 24. Actualizar la zona secundaria

La terminal muestra la orden para solicitar la actualización de la zona secundaria y el mensaje de resultado.

![waytoit.test.png](<IMG/waytoit.test.png>)

```text
sudo rndc refresh waytoit.test
zone refresh queued
```

### 25. Configurar la zona secundaria en su archivo

Se ve el contenido de la declaración secundaria para `waytoit.test` en el editor.

![nano waytoit.test.png](<IMG/nano waytoit.test.png>)

```text
zone "waytoit.test" {
    type secondary;
    file "/var/cache/bind/db.waytoit.test";
    primaries { 192.168.2.254; };
};
```

### 26. Revisar registros y consultar la zona secundaria

La captura muestra la consulta de registros de BIND y una consulta SOA a `waytoit.test`. La respuesta visible es `SERVFAIL`, por lo que la captura no demuestra que la zona secundaria se esté resolviendo correctamente.

![sudo journalctl and dig.png](<IMG/sudo journalctl and dig.png>)

```text
sudo journalctl -u bind9 -n 50 --no-pager
dig @127.0.0.1 waytoit.test SOA
```


## 6. Configuració del client Zorin

### 27. Configurar la conexión de red del cliente Zorin

Se muestra la pantalla de NetworkManager para editar la conexión del cliente. No hay un comando de terminal visible; se transcriben las opciones legibles.

![nmtui.png](<IMG/nmtui.png>)

```text
Edit Connection
Manual
(No custom routes)
Never use this network for default route
Ignore automatically obtained routes
```

### 28. Comprobar la dirección IP del cliente Zorin

La captura muestra la salida de la interfaz de red del cliente y su dirección IPv4. No se ve el comando que produjo esta salida.

![ip zorin.png](<IMG/ip zorin.png>)

```text
inet 192.168.2.216/24 brd 192.168.2.255 scope global noprefixroute enp0s3
```

### 29. Declaración de zonas y configuración DNS

Se muestra una parte de la configuración de BIND donde aparece la zona secundaria y una línea de inclusión. Se conserva el texto que se distingue en la captura.

![local.png](<IMG/local.png>)

```text
"waytoit.test" {
    type secondary;
    file "/var/cache/bind/db.waytoit.test";
    primaries { 192.168.2.254; };
}
include "/etc/bind/named.conf.serveis11.test";
```

### 30. Configuración de las zonas en BIND

La imagen muestra las declaraciones de las zonas directa e inversa y sus parámetros de transferencia. Se transcribe lo legible en pantalla.

![servei.png](<IMG/servei.png>)

```text
zone "serveisit.test" {
    type primary;
    file "/etc/bind/db.serveis11.test";
    allow-transfer { 192.168.2.14; };
    notify yes;
};

zone "2.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/db.192.168.2";
    allow-transfer { 192.168.2.14; };
    notify yes;
};
```

### 31. Archivo de zona inversa con IP del laboratorio

La captura muestra una versión del archivo inverso con los PTR para el servidor, el gateway y el cliente. Se conserva el contenido que aparece en pantalla.

![192.168.2.png](<IMG/192.168.2.png>)

```text
$TTL 604800
@ IN SOA nsl.serveisll.test. admin.serveisll.test. (
    2026113001
    3600
    900
    2419200
    86400 )
@ IN NS nsl.serveisll.test.
11 IN PTR nsl.serveisll.test.
254 IN PTR gw.serveisll.test.
216 IN PTR client.serveisll.test.
```

### 32. Configurar el reenviador condicional

Se muestra la configuración del reenviador condicional para el dominio de Escola Pia. Se copia el texto legible de la captura.

![pia.png](<IMG/pia.png>)

```text
zone "escolapia.cat" {
    type forward;
    forwarders { 81.88.57.102; };
};
```


## 7. Reenviador condicional i comprovacions finals

### 33. Reiniciar el servicio BIND9

La terminal muestra las órdenes para validar la configuración y reiniciar el servicio.

![reiniciar.png](<IMG/reiniciar.png>)

```text
sudo named-checkconf
sudo systemctl restart bind9
```

### 34. Comprobar el reenviador condicional desde el servidor

Se consulta el dominio `escolapia.cat` mediante el DNS local. La respuesta visible es `NOERROR` y aparecen los servidores NS de Nominalia.

![dig 7.png](<IMG/dig 7.png>)

```text
dig @192.168.2.11 escolapia.cat NS
```

### 35. Comprobar la red y el DNS desde Zorin

La captura muestra las órdenes de consulta de dirección, ruta y estado del resolvedor DNS en el cliente.

![ips comandes zorin.png](<IMG/ips comandes zorin.png>)

```text
ip address
ip route
resolvectl status
```

### 36. Consulta DNS desde Zorin: primera prueba

Se muestra una consulta DNS desde el cliente Zorin. Se conserva el comando que aparece en la línea de terminal.

![dig zorin1.png](<IMG/dig zorin1.png>)

> En aquesta captura la línia del comando no es pot llegir amb prou fiabilitat. No s’hi ha escrit cap ordre deduïda. La imatge conserva la prova original.

### 37. Consulta DNS desde Zorin: segunda prueba

Se muestra otra consulta DNS desde el cliente Zorin. Se conserva el comando que aparece en la línea de terminal.

![dig zorin 2.png](<IMG/dig zorin 2.png>)

> En aquesta captura la línia del comando no es pot llegir amb prou fiabilitat. No s’hi ha escrit cap ordre deduïda. La imatge conserva la prova original.

### 38. Consulta DNS desde Zorin: tercera prueba

Se muestra otra consulta DNS desde el cliente Zorin. Se conserva el comando que aparece en la línea de terminal.

![dig zorin 3.png](<IMG/dig zorin 3.png>)

> En aquesta captura la línia del comando no es pot llegir amb prou fiabilitat. No s’hi ha escrit cap ordre deduïda. La imatge conserva la prova original.

### 39. Consulta DNS desde Zorin: cuarta prueba

Se muestra otra consulta DNS desde el cliente Zorin. Se conserva el comando que aparece en la línea de terminal.

![dig zorin 4.png](<IMG/dig zorin 4.png>)

> En aquesta captura la línia del comando no es pot llegir amb prou fiabilitat. No s’hi ha escrit cap ordre deduïda. La imatge conserva la prova original.


## 8. Validacions addicionals

### 40. Validar configuración, zonas y estado de BIND9

La captura reúne la validación de la configuración general, las zonas directa e inversa y el estado del servicio. Se transcriben las órdenes y resultados legibles.

![comandos validacion.png](<IMG/comandos validacion.png>)

```text
sudo named-checkconf
sudo named-checkzone serveisll.test /etc/bind/db.serveis11.test
sudo named-checkzone 2.168.192.in-addr.arpa /etc/bind/db.192.168.2
sudo systemctl status bind9
sudo journalctl -u bind9 -n 50 --no-pager
```

### 41. Consulta SOA de la zona desde otro equipo

La captura muestra una consulta SOA dirigida a `192.168.2.14`. El resultado es `NXDOMAIN`, así que no confirma que la zona consultada exista en ese servidor.

![Dig SOA.png](<IMG/Dig SOA.png>)

```text
dig @192.168.2.14 serveis14.test SOA
```

### 42. Consulta NS de la zona desde otro equipo

Se consulta el registro NS de `serveis14.test` en `192.168.2.14`. La respuesta visible es `NXDOMAIN`.

![Dig NS.png](<IMG/Dig NS.png>)

```text
dig @192.168.2.14 serveis14.test NS
```

### 43. Configuración actual de Netplan

La captura muestra el contenido de Netplan: interfaz con IP estática, puerta de enlace, DNS y una segunda interfaz con DHCP. No aparece una orden de terminal.

![netplan.png](<IMG/netplan.png>)

```text
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.2.11/24
      routes:
        - to: default
          via: 192.168.2.254
      nameservers:
        addresses:
          - 8.8.8.8
    enp0s6:
      dhcp4: true
```
