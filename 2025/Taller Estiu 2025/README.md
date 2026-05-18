## Autor

Aquesta documentació ha estat creada per:
- Oriol Torres

# Configuració de Punts d'Accés

> Documentació tècnica per a la configuració de routers Xiaomi en projectes de cooperació al desenvolupament.
> Cobreix la configuració estàndard, xarxes tipus mesh i la instal·lació d'OpenWRT.

---

## Taula de continguts

1. [Configuració estàndard del router](#1-configuració-estàndard-del-router)
2. [Ordres CLI útils](#2-ordres-cli-útils)
3. [Visió general de la xarxa tipus mesh](#3-visió-general-de-la-xarxa-tipus-mesh)
4. [Modes de funcionament disponibles](#4-modes-de-funcionament-disponibles)
5. [Mode AP (cablejat)](#5-mode-ap-cablejat)
6. [Mode repetidor (sense fil)](#6-mode-repetidor-sense-fil)
7. [OpenWRT](#7-openwrt)
8. [Instal·lació d'OpenWRT](#8-installació-dopenwrt)

---

## 1. Configuració estàndard del router

Els routers Xiaomi s'utilitzen en projectes de cooperació pel seu baix cost, bon rendiment en tasques bàsiques, baix consum energètic i compatibilitat amb OpenWRT. Per defecte, els routers Xiaomi amb firmware oficial no permeten accés directe per SSH ni Telnet — la configuració només és possible mitjançant la interfície web o l'aplicació mòbil.

Aquesta guia al complet es centra en el model [Xiaomi Mi Router 4A](https://www.mi.com/es/product/mi-router-4a-gigabit-edition/), i és el que habitualment fem servir a l'AUCOOP.

### Passos

1. Restableix el router als valors de fàbrica amb el botó físic **Reset**.
2. Connecta el router a l'alimentació i al mòdem de l'ISP pel port WAN.
3. Connecta el teu ordinador al router per Wi-Fi o cable Ethernet.
4. Obre la interfície web a **http://192.168.31.1/**
5. Selecciona el teu país/regió i accepta l'acord d'usuari i la política de privacitat.
6. Configura la connexió a Internet. La interfície normalment detecta el tipus de connexió automàticament. Les principals opcions són:

   | Tipus | Descripció |
   |-------|------------|
   | **DHCP** | Per a la majoria de connexions. Assigna adreces IP dinàmicament a cada dispositiu. L'opció més habitual. |
   | **PPPoE** | Si el teu ISP t'ha proporcionat un nom d'usuari i contrasenya específics per accedir a Internet. |
   | **IP estàtica** | Configura manualment una adreça IP fixa, passarel·la, DNS, etc. sense assignació dinàmica. |

7. Desa els canvis i reinicia el router.
8. Configura el Wi-Fi. Introdueix el SSID (nom de la xarxa) i una contrasenya segura. Et pot preguntar si vols usar una xarxa de doble banda combinada o bandes separades:

   | Opció | Descripció |
   |-------|------------|
   | **Combinada** | 2,4 + 5 GHz amb el mateix SSID. El router selecciona la millor banda automàticament. |
   | **Separada** | Un SSID per banda. Et permet controlar manualment a quina banda es connecta cada dispositiu. |

9. Crea una contrasenya d'administrador per accedir al router en el futur.
10. Desa, reinicia i verifica que tens accés a Internet.

---

## 2. Ordres CLI útils

Si fas servir un router o punt d'accés amb accés SSH, pots configurar-lo i monitoritzar-lo des de la línia d'ordres. Les ordres més útils s'agrupen a continuació per funció.

### Interfícies de xarxa

| Ordre | Descripció |
|-------|------------|
| `ifconfig` | Mostra o configura les interfícies de xarxa |
| `ip link` | Mostra les interfícies i el seu estat |
| `ip addr` | Substitut modern d'`ifconfig`; mostra les adreces IP assignades |
| `ip link set [iface] [up o down]` | Activa o desactiva una interfície |
| `ifconfig [iface] [IP/màscara]` | Assigna una adreça IP estàtica a una interfície |

### Enrutament i xarxa

| Ordre | Descripció |
|-------|------------|
| `ip route` | Mostra o configura la taula d'enrutament |
| `netstat -rn` | Mostra la taula d'enrutament IP |
| `route -n` | Alternativa per mostrar la taula de rutes |
| `arp -a` | Mostra la taula ARP (adreces IP i MAC dels dispositius coneguts) |
| `brctl show` | Mostra els ponts de xarxa configurats |

### Wi-Fi

| Ordre | Descripció |
|-------|------------|
| `iwconfig` | Mostra o configura les interfícies Wi-Fi |
| `iwlist [iface] scan` | Escaneja les xarxes Wi-Fi disponibles |
| `iwconfig [iface] essid [ssid]` | Connecta una interfície Wi-Fi a una xarxa específica |
| `dhclient [iface]` | Sol·licita una adreça IP per DHCP a la interfície |

### Diagnòstic i mètriques

| Ordre | Descripció |
|-------|------------|
| `ping [IP]` | Comprova la connectivitat amb una adreça IP |
| `traceroute [destí]` | Mostra la ruta de xarxa fins a una destinació |
| `ping -s [mida] -f [IP]` | Flood ping per mesurar el rendiment de la xarxa |
| `tcpdump -i [iface]` | Captura paquets en una interfície de xarxa |
| `nslookup [destí]` | Consulta DNS per a un nom de domini |
| `iperf -u -s` | Inicia un servidor iperf per a proves d'amplada de banda |
| `iperf -u -i [interval] -c [IP] -b [vel] -l [mida]` | Inicia un client iperf i envia paquets de prova |

---

## 3. Visió general de la xarxa tipus mesh

Una xarxa mesh permet que diversos routers funcionin com una única xarxa Wi-Fi, compartint el mateix SSID i contrasenya, i commutant automàticament entre nodes a mesura que els dispositius es mouen per la zona coberta. És més eficient que els repetidors o amplificadors convencionals.

> **Nota:** Amb aquests routers es pot simular una xarxa mesh de manera senzilla i econòmica. Una xarxa mesh real amb roaming automàtic i comportament intel·ligent requereix firmware específic (p.e., OpenWRT amb suport 802.11r/k/v).

### Requisits

- 2 o més routers compatibles amb mode AP o mesh
- Els routers han d'estar dins del rang Wi-Fi entre ells
- Un dels routers ha d'actuar com a **router principal** (connectat al mòdem de l'ISP)

---

## 4. Modes de funcionament disponibles

Depenent del fabricant i model, els routers secundaris es poden configurar en diferents modes. Els més rellevants per crear una xarxa tipus mesh:

### Modes recomanats

| Mode | Connexió | Descripció |
|------|----------|------------|
| **Mode AP** | Cablejat ✓ | Converteix el router en un punt d'accés Wi-Fi cablejat. Sense pèrdua de velocitat, comparteix LAN i DHCP amb el router principal. La millor opció quan hi ha cablejat disponible. |
| **Mode repetidor** | Sense fil ✓ | Repeteix el senyal Wi-Fi del router principal per ampliar el rang. No requereix cable, però redueix la velocitat i augmenta la latència. |

### Altres modes (disponibles en alguns fabricants)

| Mode | Descripció |
|------|------------|
| **Mode WDS** | Connecta diversos routers sense fil compartint tant el Wi-Fi com la xarxa local, però pot degradar el rendiment. |
| **Mode bridge** | Uneix dues xarxes com si fossin una, normalment per cable o Wi-Fi. |
| **Mode WISP** | Rep Internet per Wi-Fi com a client i crea una xarxa separada i privada (doble NAT). |
| **Mode Multi-SSID** | Crea diverses xarxes Wi-Fi diferents en el mateix router (p.e., una xarxa per a convidats). |

---

## 5. Mode AP (cablejat)

El mode AP és la millor opció quan un cable Ethernet connecta els routers. El router secundari actua com un punt d'accés addicional a la mateixa xarxa, sense capa DHCP ni d'enrutament pròpia.

### Passos

1. Configura el router principal tal com es descriu a la [Secció 1](#1-configuració-estàndard-del-router).
2. Restableix el router secundari als valors de fàbrica.
3. Connecta el router secundari a l'alimentació, a l'ordinador i a la LAN. Accedeix a **http://192.168.31.1/** i completa la configuració inicial.
4. Ves a **Configuració → Configuració Wi-Fi** i estableix el mateix SSID i contrasenya que el router principal.
5. Ves a **Configuració → Configuració LAN** i **desactiva el servidor DHCP** per evitar conflictes amb el router principal.
6. Per prevenir conflictes d'IP, canvia el tipus de connexió de DHCP a **IP estàtica** i estableix una adreça dins de la mateixa subxarxa però fora del rang DHCP del router principal:

   | Paràmetre | Valor |
   |-----------|-------|
   | Adreça IP | `192.168.31.X` (p.e., `192.168.31.2`, fora del rang DHCP) |
   | Màscara de subxarxa | `255.255.255.0` |
   | Passarel·la | `192.168.31.1` (router principal) |

7. Desa, reinicia i verifica l'accés a Internet des dels dos extrems de la xarxa.

---

## 6. Mode repetidor (sense fil)

El mode repetidor amplia la cobertura sense necessitat de cable entre routers, a costa d'una mica més de latència i menor rendiment.

### Passos

1. Des de la configuració del router secundari, ves a **Configuració → Configuració de xarxa → Canviar mode** i selecciona **Mode repetidor**. Tria entre sense fil o cablejat segons la teva instal·lació.
2. El router es reiniciarà automàticament un cop completat el canvi de mode.
3. Després del reinici, ves a **Configuració del repetidor → Configuració Wi-Fi** i assigna el mateix SSID i contrasenya que el router principal perquè els dispositius en roaming entre nodes no notin cap interrupció.
4. Des de **Configuració del repetidor → Configuració de xarxa** pots canviar a un router principal diferent per repetir, o tornar al mode router predeterminat.
5. Desa els canvis, reinicia i verifica la cobertura a tota la zona.

### Consells de desplegament

- Usa el mateix SSID i contrasenya a tots els nodes per permetre transicions fluides dels dispositius entre zones.
- Usa cable Ethernet entre nodes sempre que sigui possible per millorar el rendiment.
- Col·loca els nodes estratègicament per maximitzar la cobertura i evitar zones mortes.
- Es poden afegir nodes addicionals repetint aquest mateix procés.

---

## 7. OpenWRT

**[OpenWRT](https://openwrt.org/)** és un sistema operatiu basat en Linux dissenyat específicament per a dispositius de xarxa com routers domèstics, punts d'accés sense fil i altres maquinari encastat. Substitueix el firmware de fàbrica del router per un sistema més complet, flexible i controlable.

### Característiques principals

- Millor rendiment i estabilitat respecte a molts firmwares originals
- Xarxa avançada: control de tallafocs, VPN, QoS, VLAN, xarxes mesh
- Actualitzacions de seguretat i pedaços periòdics
- Opcions de personalització àmplies
- Monitorització i estadístiques: CPU, memòria, tràfic de xarxa, dispositius connectats
- Suport per a servidors DNS, DHCP, proxy, nodes de xarxa comunitària i més

### LuCI

**LuCI** (Lua Configuration Interface) és el panell d'administració web d'OpenWRT. Permet configurar, monitoritzar i gestionar el router des d'un navegador sense necessitat de la línia d'ordres. S'instal·la com a paquet opcional però aporta un valor considerable.

---

## 8. Instal·lació d'OpenWRT

> ⚠️ **Atenció:** Flashejar OpenWRT incorrectament pot deixar el router **brickejat** (inutilitzable de manera permanent). Verifica que el teu model específic és compatible abans de continuar. Cal una distribució Linux o WSL.

Aquestes instruccions són específiques per al **Xiaomi Mi Router 4A**, el qual s'ha verificat que és compatible. Consulta la [wiki d'OpenWRT](https://openwrt.org/about) per a altres models.

Podràs trobar la referència d'OpenWRT al següent [enllaç](https://openwrt.org/inbox/toh/xiaomi/r4ac), i una revisió en aquest altre [enllaç](https://forum.openwrt.org/t/xiaomi-mi-router-4a-r4ac-new-revision/83365/20).

Si el router ha quedat brickejat, si us plau revisa el següent [manual](https://hoddysguides.com/xiaomi-debrick-tools-all/).

Altres manuals que pots revisar referents a la instal·lació i configuració d'OpenWRT en routers Xiaomi són els següents: [1](https://www.youtube.com/watch?v=SLbkce-M2nE) [2](https://www.youtube.com/watch?v=uhJF0XmVhME) [3](https://hoddysguides.com/installing-openwrt-on-the-xiaomi-4a-4c-3gv2-4q-miwifi-3c-and-debrick-method-new-2022/) [4](https://medium.com/@harriebird/install-openwrt-on-xiaomi-mi-router-4a-100m-edition-54a370f7332a) [5](https://tombatossals.github.io/instalar-openwrt/).

### Pas 1 — Prepara el router

Restableix el router als valors de fàbrica fent servir el botó físic, i accedeix a **http://192.168.31.1/** per completar la configuració inicial. Assegura't que fa servir l'adreça IP per defecte. Per fer-ho podeu seguir els passos esmenats a la [Secció 1](#1-configuració-estàndard-del-router), o del següent [manual](https://manuals.plus/xiaomi/router-4a-gigabit-edition-manual).

### Pas 2 — Clona el repositori de l'exploit

Fes servir l'exploit [OpenWRTInvasion](https://github.com/acecilia/OpenWRTInvasion) i clona el repositori al teu ordinador.

```bash
git clone https://github.com/acecilia/OpenWRTInvasion.git
```

### Pas 3 — Connecta per Ethernet

Connecta el router a l'ordinador mitjançant un **cable Ethernet**. OpenWRT desactiva el Wi-Fi per defecte durant la instal·lació.

### Pas 4 — Configura l'entorn Python

```bash
cd OpenWRTInvasion/
sudo apt install virtualenv -y
virtualenv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Si tens problemes de connectivitat durant la instal·lació, utilitza:

```bash
pip3 install -r requirements.txt --default-timeout=100
```

### Pas 5 — Executa l'exploit

```bash
python3 remote_command_execution_vulnerability.py
```

Prem _Enter_ per usar la IP per defecte (`192.168.31.1`), o escriu-la manualment. Introdueix la contrasenya d'administrador del router quan se't demani. L'exploit descarregarà els fitxers necessaris des d'un servidor TCP local.

### Pas 6 — Accedeix per Telnet

```bash
telnet 192.168.31.1
# usuari: root / contrasenya: root
```

### Pas 7 — Descarrega la imatge del firmware

> **Important:** Assegura't de descarregar la imatge de tipus **sysupgrade**, no la imatge `initramfs`.

Descarrega la [imatge](https://downloads.openwrt.org/releases/22.03.3/targets/ramips/mt76x8/openwrt-22.03.3-ramips-mt76x8-xiaomi_mi-router-4c-squashfs-sysupgrade.bin) corresponent per aquest dispositiu.

**Mètode directe** (des de la sessió Telnet):

```bash
curl --insecure [URL_del_snapshot] > /tmp/sysupgrade.bin
```

**Mètode alternatiu** — serveix el fitxer des del teu ordinador (més fiable):

```bash
# Al teu ordinador (en un terminal separat, al directori que conté la imatge):
python3 -m http.server 8080
```

```bash
# A la sessió Telnet del router:
cd /tmp
wget http://[LA_TEVA_IP_LOCAL]:8080/sysupgrade.bin
ls -lh sysupgrade.bin   # verifica que el fitxer s'ha copiat correctament
```

### Pas 8 — Escriu el firmware

```bash
# A la sessió Telnet:
mtd -r write /tmp/sysupgrade.bin OS1
```

El router es reiniciarà amb OpenWRT. Connecta't per SSH quan torni a estar en marxa:

```bash
ssh root@192.168.1.1
```

### Pas 9 — Instal·la LuCI

```bash
opkg update
opkg install luci
```

### Pas 10 — Activa HTTPS per a LuCI

```bash
opkg update
opkg install luci-ssl
/etc/init.d/uhttpd restart
```

Torna a carregar la interfície LuCI al navegador i verifica que hi accedeixes per **HTTPS**.

### Pas 11 — Actualitza el firmware (si cal)

Si hi ha una actualització disponible, aplica-la des de LuCI amb la imatge sysupgrade. Quan aparegui el diàleg de confirmació, **força l'actualització** i **no conservis la configuració anterior**. El procés triga uns minuts — tingues paciència.

---

> ✅ **Instal·lació completada.** OpenWRT està instal·lat i en funcionament. Tens control total sobre el router: tallafocs, VPN, VLAN, monitorització del tràfic i molt més — tot accessible des de LuCI o la línia de comandaments.
