# Activitat inicial Instal·lació i documentació d'un servidor Ubuntu

![Activitat inicial: Instal·lació i documentació d'un servidor Ubuntu](img/00-portada.png)

Nom i cognoms: **Aitor Flamarich Palacios**  
Curs i Grup: **2smx, grup A**  
Modul: **Servei de xarxa (0227)**  
Data de lliurement: **21/9/2026**

---

## Objectiu

- Què heu instal·lat?
  - He instal·lat una iso de ubuntu que es diu ubuntu server 24.04 lts noble numbat
- Per a què servirà aquest servidor?
  - Aquest servidor servirà per oferir serveis a altres ordinadors de la xarxa, pot servir per compartir fitxers, per gestionar usuaris y crear pàgines web.
- Quins coneixements del curs anteriors heu recuperat?
  - A crear i configurar màquines virtuals de forma correcta.

## Creació de la màquina virtual

- Programa de virtualització utilitzat?
  - **Oracle VirtualBox**

    ![Oracle VirtualBox Gestor](img/01-vbox-extension-pack.png)

    ![Nova màquina virtual](img/02-vbox-nova-maquina.png)

- Memòria RAM assignada?
  - **4000 MB**

    ![Memòria RAM](img/03-ram.png)

- Capacitat del disc virtual?
  - **10GB**

    ![Disc virtual](img/04-disc.png)

- ISO utilitzada?
  - **Ubuntu servers 24.04 lts noble numbat**

    ![ISO d'Ubuntu Server](img/05-iso.png)

- Configuració inicial de xarxa.

  ![Configuració inicial de xarxa](img/06-xarxa-inicial.png)

## Instal·lació i configuració

![Menú d'arrencada GRUB](img/07-grub.png)

![Arrencada de l'instal·lador](img/08-arrencada.png)

- Idioma i distribució del teclat.

  ![Selecció d'idioma](img/09-idioma.png)

  ![Distribució del teclat](img/10-teclat.png)

  **Aquí el que hem fet es posar el idioma que volem que estigui el server, en aquest cas es en español**

- Configuració de xarxa.

  ![Configuració de xarxa](img/11-xarxa-config.png)

  ![Configuració del proxy](img/12-proxy.png)

  **El que hem fet aquí és seleccionar la xarxa que volem**

- Particionament del disc.

  ![Guided storage configuration](img/13-particionat-1.png)

  ![Storage configuration](img/14-particionat-2.png)

  **Hem em posat el disc que volem que estigui associat al server**

- Usuari creat.

  ![Profile configuration](img/15-usuari.png)

  **Aqui estem crean el usuari per despres poder iniciar sesio**

- Nom assignat al servidor.

  ![Nom del servidor](img/16-nom-servidor.png)

  **Aqui ponem el nom que volem que surti com a server una vegada creat**

- Instal·lació d'OpenSSH.

  ![Configuració SSH](img/17-openssh.png)

  ![Featured server snaps](img/18-snaps.png)

  ![Featured server snaps (continuació)](img/19-snaps-fi.png)

  ![Instal·lant el sistema](img/20-instalant.png)

- Actualització del sistema.

  ![Inici de sessió](img/21-apt-update-1.png)

  ![sudo apt update && sudo apt upgrade -y](img/22-apt-update-2.png)

  **Aqui el que fem es actualitzar tot el sistema amb la comanda sudo apt update && sudo upgrade -y, porque tot estigui correctament instal·lat**

- Configuració de la data i l'hora.

  ![timedatectl](img/23-timedatectl-set.png)

  **El que hem fet en aquesta captura es treure la sinconitzacio automatica de l'hora amb la comanda sudo timedatectl set-ntp false, despres he configurat l'hora amb sudo timedatectl set-time i entre les "" poses el any/mes/dia y l'hora amb els minuts i segons**

- Altres configuracions realitzades.
  - Cambiar nom del servidor

    ![hostnamectl set-hostname](img/24-hostnamectl.png)

    ![/etc/hosts](img/25-etc-hosts.png)

    ![hostname -f](img/26-hostname-f.png)

    **Hem cambiat el nom del servidor amb la comanda sudo hostnamectl set hostname i el nom que vols, tambe ho he cambiat amb sudo nano /etc/hosts i en la segona linea he posat el nom que volia**

## Comprovacions finals

```bash
whoami
```

![whoami](img/27-whoami.png)

Amb la comanda whoami podem veure qui ha iniciat sesio

```bash
sudo whoami
```

![sudo whoami](img/28-sudo-whoami.png)

Es per veure si tens permisos de administrador

```bash
hostname
```

![hostname](img/29-hostname.png)

Per veure el nom del servidor

```bash
hostname -f
```

![hostname -f](img/30-hostname-f-2.png)

```bash
ip -br a
```

![ip -br a](img/31-ip-br-a.png)

Per veure la ip del que está en el servidor

```bash
ip route
```

![ip route](img/32-ip-route.png)

Per veure la ruta ip del servidor

```bash
resolvectl status
```

![resolvectl status](img/33-resolvectl.png)

```bash
timedatectl
```

![timedatectl](img/34-timedatectl.png)

```bash
sudo ss -ltnp
```

![sudo ss -ltnp](img/35-ss.png)

## Incidències

- Quin problema heu observat.
  - **Que a l'hora de crear la maquina virtual no hem sortia l'apartat de la configuració.**
- Quina creieu que era la causa.
  - **Creia que havia instal·lat la iso incorrecte.**
- Què heu comprovat.
  - **He comprovat si la iso era la correcta i si la configuració estaba bé feta**
- Com l'heu resolt.
  - **He desactivat una opció que escollia la version de ubuntu automàticament i he seleccionat manualment la versió noble numbat**
- Com heu verificat la solució.
  - **Ho he buscat en google i he preguntat a la ia**

## Conclusions

Feu una breu reflexió final:

- Quina part us ha resultat més fàcil?
  - La part de la instal·lació
- Quina part us ha costat més?
  - La part de posar la iso bé perquè em surti la part de la instal·lació
- Què heu necessitat recuperar del curs anterior?
  - Res
- Què considereu que hauríeu de repassar?
  - Com crear les màquines virtuals bé
- Podríeu repetir el procés amb més autonomia?
  - Sí

## 5. Configuració de la xarxa amb Netplan

Configureu dos adaptadors de xarxa a VirtualBox:

- Adaptador 1: NAT amb DHCP, per disposar de connexió a Internet.
- Adaptador 2: xarxa interna SMX-LAB, per comunicar el servidor amb altres màquines del laboratori.

Expliqueu:

- Com heu configurat els dos adaptadors a VirtualBox.

  ![Adaptador 2 a VirtualBox](img/36-vbox-adaptador2.png)

  L'adaptador 2 queda connectat a la xarxa interna SMX-LAB per comunicar-se amb les màquines del laboratori.

  Aquí es veu la configuració de l'adaptador 2 a VirtualBox. Està connectat a xarxa interna

  ![Adaptador 1 a VirtualBox](img/37-vbox-adaptador1.png)

  L'adaptador 1 utilitza NAT i queda habilitat per donar accés a Internet al servidor.

  I en l'adaptador 1 posem la NAT

- Quina funció té cadascun.
  - **Adaptador 1 (NAT): proporciona accés a Internet al servidor Ubuntu. Obté automàticament l'adreça IP mitjançant DHCP i és l'adaptador que utilitza la ruta per defecte.**
  - **Adaptador 2 (Xarxa interna SMX-LAB): permet la comunicació entre el servidor i les altres màquines del laboratori dins de la xarxa interna SMX-LAB. Utilitza la IP estàtica 192.168.50.10/24 i no té passarel·la ni DNS propi.**
- Quines adreces MAC tenen.
  - **Nat: 08:00:27:03:97:30**
  - **Xarxa interna: 08:00:27:4b:28:f8**
- Quines interfícies ha detectat Ubuntu.

  ![ip -br link](img/38-ip-br-link.png)

  La comanda ip -br link mostra les interfícies lo, enp0s3 i enp0s8 i les seves adreces MAC.

  Aquí veiem les interfícies que ha detectat Ubuntu: lo, enp0s3 (la NAT, MAC 08:00:27:03:97:30) i enp0s8 (la xarxa interna, MAC 08:00:27:4b:28:f8). enp0s8 surt en DOWN perquè encara no està configurada.

- Com heu relacionat cada interfície amb el seu adaptador mitjançant la MAC.
  - **He comprobat les adreces MAC en el virtualBox**
- Quin fitxer de configuració existeix realment dins de `/etc/netplan`.

  ![ls -lah /etc/netplan](img/39-ls-netplan-1.png)

  La llista de /etc/netplan confirma quin fitxer de configuració hi ha al sistema.

  Amb aquesta comanda veiem que dins de /etc/netplan només hi ha el fitxer 50-cloud-init.yaml, que és el que s'ha de modificar.

- Quina configuració heu aplicat.
  - **Al adaptador 1 nat i la 2 xarxa interna**

La configuració final ha de mantenir:

- La interfície NAT configurada per DHCP.
- La interfície interna amb l'adreça 192.168.50.10/24.
- Una única ruta per defecte a través de l'adaptador NAT.
- La xarxa interna sense passarel·la ni DNS propis.

Abans de modificar la configuració, localitzeu el fitxer real:

```bash
ls -lah /etc/netplan
```

![ls -lah /etc/netplan](img/40-ls-netplan-2.png)

La consulta de Netplan mostra la configuració de xarxa existent abans d'aplicar els canvis.

```bash
sudo netplan get
```

![sudo netplan get](img/41-netplan-get.png)

La sortida de netplan get confirma que enp0s3, l'adaptador NAT, obté la configuració per DHCP.

- La configuració dels dos adaptadors a VirtualBox.
- Les adreces MAC.

  ![Adaptador 2 a VirtualBox](img/42-vbox-adaptador2-b.png)

  La captura mostra l'adaptador 1 configurat com a NAT i la seva adreça MAC a VirtualBox.

  ![Adaptador 1 a VirtualBox](img/43-vbox-adaptador1-b.png)

  La captura mostra l'adaptador 2 connectat a la xarxa interna SMX-LAB i la seva adreça MAC.

- Les interfícies detectades amb `ip -br link`.

  ![ip -br link](img/44-ip-br-link-2.png)

  La sortida de la comanda mostra les interfícies detectades i les adreces MAC del servidor.

- El fitxer real de Netplan.

  ![ls -l /etc/netplan](img/45-ls-netplan-3.png)

  La consulta identifica el fitxer real de configuració que hi ha dins de /etc/netplan.

- La configuració YAML final.

  ![Fitxer YAML de Netplan](img/46-yaml.png)

  El fitxer YAML defineix enp0s3 per DHCP i assigna 192.168.50.10/24 a enp0s8.

Valideu la configuració abans d'aplicar-la:

```bash
sudo netplan generate
```

![sudo netplan generate](img/47-netplan-generate.png)

netplan generate valida la sintaxi de la configuració abans d'aplicar-la.

```bash
sudo netplan try
```

![sudo netplan try](img/48-netplan-try.png)

netplan try prova els canvis i permet confirmar-los si la connexió continua funcionant.

```bash
sudo netplan apply
```

![sudo netplan apply](img/49-netplan-apply.png)

netplan apply aplica al sistema la configuració de xarxa preparada.

## 6. Comprovacions finals

Mostreu i expliqueu el resultat de les ordres principals treballades:

```bash
whoami
```

```bash
sudo whoami
```

![whoami i sudo whoami](img/50-whoami-sudo.png)

whoami identifica l'usuari actual i sudo whoami confirma que els permisos d'administrador funcionen.

```bash
hostname
```

```bash
hostname -f
```

![hostname i hostname -f](img/51-hostname-hostname-f.png)

hostname i hostname -f mostren el nom curt i el nom complet assignats al servidor.

```bash
ip -br link
```

```bash
ip -br a
```

![ip -br link i ip -br a](img/52-comprovacions-xarxa.png)

Les ordres ip -br link i ip -br a permeten revisar les interfícies, l'estat i les adreces IP.

```bash
resolvectl status
```

![resolvectl status](img/53-comprovacions-xarxa-2.png)

La sortida de les comprovacions de xarxa permet revisar l'estat de Netplan i la resolució DNS.

```bash
timedatectl
```

![timedatectl](img/54-timedatectl-2.png)

timedatectl mostra la data, l'hora i l'estat de la sincronització del servidor.

```bash
sudo ss -ltnp
```

![sudo ss -ltnp](img/55-ss-2.png)

ss -ltnp llista els ports TCP en escolta i els processos associats, inclòs OpenSSH.

No cal dedicar un apartat complet a cada ordre, però sí explicar què s'ha comprovat i si el resultat és correcte.

En relació amb la xarxa, cal demostrar que:

- La interfície NAT ha obtingut una adreça automàticament.
- La interfície interna té l'adreça 192.168.50.10/24.
- La ruta per defecte utilitza l'adaptador NAT.
- La resolució DNS funciona.
- OpenSSH està actiu i escolta al port corresponent.

Podeu completar les comprovacions amb:

```bash
ip route get 1.1.1.1
```

```bash
ping -c 4 1.1.1.1
```

![ip route get 1.1.1.1 i ping -c 4 1.1.1.1](img/56-ip-route-get-ping.png)

Les respostes de ping a 1.1.1.1 comproven la connectivitat IP a Internet.

```bash
getent hosts ubuntu.com
```

![getent hosts ubuntu.com](img/57-getent.png)

getent hosts ubuntu.com comprova que el servidor pot resoldre un nom de domini amb DNS.

```bash
ping -c 4 ubuntu.com
```

![ping -c 4 ubuntu.com](img/58-ping-ubuntu.png)

Les respostes de ping a ubuntu.com confirmen alhora la resolució DNS i la connectivitat.

Les comprovacions s'han de repetir després de reiniciar el servidor per demostrar que la configuració és persistent.

Incloeu una captura posterior al reinici on es puguin observar les adreces IP, les rutes i el nom del servidor.

## 7. Instantània i creació de l'OVA

Quan la màquina estigui instal·lada, actualitzada i validada, creeu una instantània amb un nom identificable, per exemple:

`00_BASE_UBUNTU_SERVER_24_04`

Expliqueu breument:

- Què és una instantània.
  - Una instantània és una còpia de l'estat d'una màquina virtual en un moment determinat. Permet guardar com estava la màquina en aquell moment.
- Per a què pot servir.
  - Per si has tingut algun error, pots tornar a aquest punt on la maquina funciona
- Per què no substitueix una còpia exportada de la màquina.
  - Perquè una instantània depèn de la màquina virtual original, mentre que una OVA es pot exportar i importar en un altre sistema.

Abans d'exportar l'OVA:

1. Comproveu que el sistema estigui actualitzat.
2. Reinicieu si existeix alguna actualització pendent del nucli.
3. Repetiu les comprovacions finals.
4. Apagueu correctament el servidor.
5. Comproveu que la ISO d'instal·lació no estigui muntada.
6. Confirmeu que la màquina estigui apagada i no en estat desat.

Exporteu la màquina en format OVA i indiqueu:

- Nom assignat al fitxer.
  - Ubuntu server
- Format d'exportació utilitzat.
  - OVA
- Ubicació on s'ha desat.
  - Documents
- Mida aproximada del fitxer.
  - 2.269.562kb
- Data de creació.
  - 28/9/2026 16:11

Incloeu una captura del procés d'exportació i una altra on es vegi el fitxer OVA creat.

![Finestra d'exportació](img/59-export-fitxer.png)

La finestra de selecció indica el nom i la ubicació triats per desar l'OVA exportada.

![Assistent d'exportació](img/60-export-assistent.png)

L'assistent d'exportació mostra la màquina virtual Ubuntu Server seleccionada.

![Progrés de l'exportació](img/61-export-progres.png)

La barra de progrés indica que VirtualBox està escrivint el fitxer de l'aparell virtual.

## 8. Importació i validació de l'OVA

Per comprovar que l'OVA és correcte, importeu-lo a VirtualBox com una màquina nova.

Durant la importació:

- Assigneu un nom diferent a la còpia.

  ![Assistent d'importació](img/62-import-assistent.png)

  L'assistent mostra les opcions triades per importar la màquina virtual com una còpia nova.

- Genereu adreces MAC noves per a tots els adaptadors.

  ![Política d'adreces MAC](img/63-import-mac.png)

  La política d'adreces MAC permet generar MAC noves per als adaptadors de la còpia importada.

- Mantingueu apagada la màquina original.

  ![Màquina original i còpia importada](img/64-import-maquines.png)

  VirtualBox mostra la màquina original i la còpia importada amb noms diferents.

- Reviseu que l'Adaptador 1 continuï en NAT.

  ![Adaptador 1 de la còpia](img/65-import-adaptador1.png)

  La còpia importada manté l'adaptador 1 connectat a NAT.

- Reviseu que l'Adaptador 2 continuï connectat a SMX-LAB.

  ![Adaptador 2 de la còpia](img/66-import-adaptador2.png)

  La còpia importada manté l'adaptador 2 connectat a la xarxa interna SMX-LAB.

Després d'importar-la, inicieu la còpia i comproveu:

```bash
hostname
```

![hostname](img/67-import-hostname.png)

La comanda hostname confirma el nom del servidor a la màquina importada.

```bash
ip -br link
```

![ip -br link](img/68-import-ip-br-link.png)

ip -br link mostra les interfícies i permet comprovar les noves adreces MAC.

```bash
ip -br a
```

![ip -br a](img/69-import-ip-br-a.png)

ip -br a mostra les adreces IP assignades a les interfícies de la màquina importada.

```bash
ip route
```

![ip route](img/70-import-ip-route.png)

ip route mostra les rutes configurades i permet comprovar la ruta per defecte.

```bash
resolvectl status
```

![resolvectl status](img/71-import-resolvectl.png)

resolvectl status permet revisar la configuració DNS activa després de la importació.

```bash
timedatectl
```

![timedatectl](img/72-import-timedatectl.png)

timedatectl comprova que la data, l'hora i la sincronització continuen correctes.

```bash
sudo ss -ltnp
```

![sudo ss -ltnp](img/73-import-ss.png)

ss -ltnp comprova els ports TCP en escolta i que els serveis esperats estan actius.

Expliqueu:

- Si la màquina importada arrenca correctament.
- Si l'usuari pot iniciar sessió.
- Si les MAC noves coincideixen amb les mostrades per VirtualBox.
- Si la interfície NAT obté una adreça per DHCP.
- Si la interfície interna manté la configuració prevista.
- Si funcionen Internet, DNS, data i hora i OpenSSH.

Incloeu captures de:

- La configuració d'importació amb MAC noves.
- La màquina original i la còpia importada amb noms diferents.
- La validació final de la màquina importada.

No inicieu simultàniament la màquina original i la còpia si totes dues mantenen el mateix hostname i la mateixa IP interna. Això podria provocar conflictes a la xarxa.

## 9. Incidències

Descriviu almenys una dificultat, error o dubte que hagi aparegut durant la pràctica.

Indiqueu:

- Quin problema heu observat.
  - Cap
- Quina creieu que era la causa.
- Què heu comprovat.
- Com l'heu resolt.
- Com heu verificat la solució.

Podeu explicar, per exemple:

- Un error d'indentació al fitxer YAML.
- L'obertura d'un fitxer inexistent a Nano.
- Una interfície que no apareixia.
- Una IP que no s'aplicava correctament.
- La pèrdua de connexió després d'aplicar Netplan.
- Un problema durant l'exportació o importació de l'OVA.
- La generació incorrecta de les MAC de la còpia importada.

Si no heu tingut cap error important, podeu explicar una comprovació o decisió que us hagi semblat especialment rellevant. No inventeu incidències.

## 10. Conclusions

Feu una breu reflexió final:

- Quina part us ha resultat més fàcil?
  - Les comprobacions
- Quina part us ha costat més?
  - Ninguna
- Què heu necessitat recuperar del curs anterior?
  - Res
- Què heu après sobre les interfícies, les MAC i Netplan?
  - He après a identificar les interfícies mitjançant les seves adreces MAC i a configurar la xarxa d'Ubuntu amb Netplan.
- Per què és important validar la configuració després de reiniciar?
  - Per comprovar que la configuració es manté correctament i que la xarxa continua funcionant després del reinici.
- Quina diferència hi ha entre una instantània i una OVA?
  - Una instantània permet tornar a un estat anterior de la màquina, mentre que una OVA permet exportar i importar la màquina virtual.
- Què considereu que hauríeu de repassar?
  - Res
- Podríeu repetir el procés amb més autonomia?
  - Si
