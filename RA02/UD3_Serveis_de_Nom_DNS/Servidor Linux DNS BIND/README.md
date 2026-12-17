## El nom del servidor (hostname i hostname -f) i la seva configuració de xarxa.

Aquesta captura mostra el nom d'amfitrió actual del servidor.

![Hostname.png](<IMG/Hostname.png>)

```bash
sudo hostnamectl set-hostname nsl
```
Aquí es modifica el fitxer /etc/hosts per cambiar el nom complet del servidor.

![Nano hosts.png](<IMG/Nano hosts.png>)

```bash
127.0.0.1 localhost
127.0.1.1 nls.serveis11.test nsl


::1 ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

S'obre el fitxer de configuració de Netplan per definir les ip's de xarxa del servidor.

![sudo netplan.png](<IMG/sudo netplan.png>)

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Es veu la configuració de xarxa: adreça IP estàtica per a la interfície principal, passarel·la predeterminada i servidors DNS.

![netplan.png](<IMG/netplan.png>)

```bash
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
    enp0s8:
      dhcp4: true
```


Aquestes ordres comproven el nom de l'equip, les adreces IP de les interfícies i les rutes de xarxa configurades.

![Comandos prueba nom,interficie i ruta.png](<IMG/Comandos prueba nom,interficie i ruta.png>)

```bash
hostname
hostname -f
ip -br address
ip routes
ip route
```




S'executen netplan generate i netplan try per validar la configuració i provar-la abans de confirmar-la.

![Generate i try.png](<IMG/Generate i try.png>)

```bash
sudo netplan generate
sudo netplan try
```





## Les opcions de named.conf.options i una consulta externa resolta mitjançant el reenviador.

S'actualitza la llista de paquets del sistema abans d'instal·lar el servei DNS.

![update.png](<IMG/update.png>)

```bash
sudo apt update
```

S'instal·len BIND9, les seves utilitats i dnsutils, que inclou eines per fer consultes DNS.

![installar bind9.png](<IMG/installar bind9.png>)

```bash
sudo apt install bind9 bind9-utils dnsutils
```

Es crea el directori /etc/bind/zones, que servirà per desar-hi fitxers relacionats amb les zones DNS.

![crear carpeta.png](<IMG/crear carpeta.png>)

```bash
sudo mkdir -p /etc/bind/zones
```

Es valida la configuració de BIND i es reinicia el servei perquè apliqui els canvis.

![reiniciar.png](<IMG/reiniciar.png>)

```bash
sudo named-checkconf
sudo systemctl restart bind9
```

La captura mostra la comprovació de la configuració i una consulta DNS externa per verificar el funcionament del servei i del reenviament.

![comprabacion despues de tocar bind.png](<IMG/comprabacion despues de tocar bind.png>)

```bash
sudo named-checkconf
sudo systemctl restart bind9
sudo systemctl start bind9
dig @127.0.0.1 google.com A
```


## Els registres de les zones directa i inversa, les validacions i les consultes de comprovació.

S'obre el fitxer de zona que es farà servir com a base per definir els registres DNS de la zona directa.

![alt text](IMG/db.local.png)

```bash
sudo nano /etc/bind/db.local
```

Es mostra el contingut de la zona directa, amb el registre SOA, el servidor NS i els registres A i CNAME dels equips.

![bind soa.png](<IMG/bind soa.png>)

```bash
$TTL 604800
@ IN SOA nsl.serveis11.test. admin.serveis1.test. (
    2026113001
    3600
    900
    2419200
    86400 )
@ IN NS nsl.serveis11.test.
nsl IN A 192.168.2.11
gw IN A 192.168.2.254
client IN A 192.168.2.11
server IN CNAME nsl.serveis11.test.
```
S'obre el fitxer de zona inversa on es configuraran els registres PTR per relacionar adreces IP amb noms de domini.

![alt text](IMG/192.168.2%20nano.png)
```bash
sudo nano /etc/bind/db.192.168.2
```
Es veu la configuració de la zona inversa, que inclou el registre SOA, el servidor NS i les associacions PTR.

![192.168.2.png](<IMG/192.168.2.png>)

```bash
$TTL 604800
@ IN SOA nsl.serveis11.test. admin.serveis11.test. (
    2026113001
    3600
    900
    2419200
    86400 )
@ IN NS nsl.serveis11.test.
11 IN PTR nsl.serveis11.test.
254 IN PTR gw.serveis11.test.
216 IN PTR client.serveis11.test.
```

Aquesta pantalla confirma el nom i la ubicació del fitxer en desar la configuració de la zona inversa.

![cambiar nom.png](<IMG/cambiar nom.png>)



S'executen les comprovacions de sintaxi i de validesa de les zones, i es consulta l'estat del servei BIND9 i els seus registres.

![comandos validacion.png](<IMG/comandos validacion.png>)

```bash
sudo named-checkconf
sudo named-checkzone serveis11.test /etc/bind/db.serveis11.test
sudo named-checkzone 2.168.192.in-addr.arpa /etc/bind/db.192.168.2
sudo systemctl status bind9
sudo journalctl -u bind9 -n 50 --no-pager
```

La consulta dig comprova la resolució del registre A del nom del servidor a través del servidor DNS configurat.

![dig 1.png](<IMG/dig 1.png>)

```bash
dig @192.168.2.11 nsl.serveisll.test A
```

Es verifica que el nom alternatiu server es resolgui correctament mitjançant el registre CNAME i la seva adreça associada.

![dig 2.png](<IMG/dig 2.png>)

```bash
dig @192.168.2.11 server.serveisll.test A
```

Aquesta consulta comprova la resolució del nom de la passarel·la i permet verificar el registre A corresponent.

![dig 3.png](<IMG/dig 3.png>)

```bash
dig @192.168.2.11 gw.serveisil.test A
```

Es fa una consulta DNS inversa de l'adreça del servidor per comprovar que retorna el seu nom de domini.

![dig 4.png](<IMG/dig 4.png>)

```bash
dig @192.168.2.11 -x 192.168.2.11
```


## Les zones declarades a named.conf.local, inclosa waytoit.test com a secundària.

S'obre el fitxer de configuració de la zona waytoit.test, que es definirà com a zona secundària.

![alt text](IMG/waytoit.png)
```bash
sudo nano /etc/bind/name.conf.waytoit.test
```
Es mostra la declaració de la zona secundària i la seva configuració, incloent-hi el servidor primari i la ubicació del fitxer de zona transferit.

![local.png](<IMG/local.png>)

```bash
zone "waytoit.test" {
    type secondary;
    file "/var/cache/bind/db.waytoit.test";
    primaries { 192.168.2.254; };
};

include "/etc/bind/named.conf.serveis11.test"
```

S'executa una actualització de la zona secundària per demanar al servidor primari la versió més recent de les dades.

![waytoit.test.png](<IMG/waytoit.test.png>)

```bash
sudo rndc refresh waytoit.test
```

Es revisen els missatges del servei i es consulta el registre SOA de waytoit.test`per comprovar que la zona secundària està disponible.

![sudo journalctl and dig.png](<IMG/sudo journalctl and dig.png>)

```bash
dig @127.0.0.1 waytoit.test SOA
```


## La transferència de la zona pròpia cap al secundari autoritzat i la disponibilitat de la zona secundària.

S'obre el fitxer de configuració de la zona pròpia serveis11.test per declarar-la al servidor DNS primari.

![alt text](IMG/serveis11.png)
```bash
sudo nano /etc/bind/name.conf.serveis11.test
```
Es mostra la configuració de les zones directa i inversa com a primàries, amb les transferències autoritzades cap al servidor secundari i les notificacions activades.

![servei.png](<IMG/servei.png>)

```bash
zone "serveis11.test" {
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

La consulta SOA al servidor secundari permet comprovar que aquest disposa de les dades d'autoritat de la zona indicada.

![Dig SOA.png](<IMG/Dig SOA.png>)

```bash
dig @192.168.2.14 serveis14.test SOA
```

La consulta NS al servidor secundari mostra els servidors de noms publicats per a la zona i ajuda a verificar-ne la disponibilitat.

![Dig NS.png](<IMG/Dig NS.png>)

```bash
dig @192.168.2.14 serveis14.test NS
```


## El reenviador condicional per a escolapia.cat i la seva comprovació amb nslookup o dig.

S'obre el fitxer on es configurarà el reenviament condicional per al domini escolapia.cat.

![alt text](IMG/pia%20nano.png)
```bash
sudo nano /etc/bind/name.conf.pia
```
Es mostra la regla de reenviament condicional: les consultes de escolapia.cat s'envien al servidor DNS indicat.

![pia.png](<IMG/pia.png>)

```bash
zone "escolapia.cat" {
    type forward;
    forwarders { 81.88.57.102; };
    forward only;
};
```

Aquesta consulta comprova els registres NS del domini escolapia.cat a través del servidor DNS local.

![dig 7.png](<IMG/dig 7.png>)

```bash
dig @192.168.2.11 escolapia.cat NS
```


## La configuració DNS del client i la resolució des del client.

Es configura la connexió de xarxa del client amb una adreça IPv4 manual i les opcions de rutes i configuració automàtica.

![nmtui.png](<IMG/nmtui.png>)

```bash
Edit Connection
IPv4 CONFIGURATION: Manual
(No custom routes)
Never use this network for default route
Ignore automatically obtained routes
```

Aquestes ordres permeten revisar les adreces IP, la ruta de xarxa i l'estat de la configuració DNS del client Zorin.

![ips comandes zorin.png](<IMG/ips comandes zorin.png>)

```bash
ip address
ip route
resolvectl status
```

Des del client Zorin es consulta el registre A del servidor per comprovar que el client pot resoldre noms a través del DNS configurat.

![dig zorin1.png](<IMG/dig zorin1.png>)

```bash
dig @192.168.2.11 nsl.serveisll.test A
```

Es comprova la resolució inversa de l'adreça IP del servidor des del client Zorin.

![dig zorin 2.png](<IMG/dig zorin 2.png>)

```bash
dig @192.168.2.11 -x 192.168.2.11
```

Es fa una consulta externa de google.com des del client per verificar que el servidor DNS també resol noms d'Internet.

![dig zorin 3.png](<IMG/dig zorin 3.png>)

```bash
dig @192.168.2.11 google.com A
```

Es consulta el registre NS de escolapia.cat des del client per comprovar el reenviament condicional.

![dig zorin 4.png](<IMG/dig zorin 4.png>)

```bash
dig @192.168.2.11 escolapia.cat NS
```


## Les fonts consultades i una declaració clara sobre si has utilitzat IA i per a quines parts de la feina.

Aqui esta el chat amb el chatgpt amb els errors que he tingut en aquesta practica:
https://chatgpt.com/share/6b242e9c-2438-83eb-a66d-bac5650c1aeb
https://chatgpt.com/share/6b242ea9-c97c-83eb-b2d4-bca1260dc872

Y aqui le he demantat al chatgpt que hem posi els texts a les imatges, y despres l'he modificat per que termini de quedar bé
https://chatgpt.com/share/6b24307c-cd68-83eb-bdf4-2546edb159c4