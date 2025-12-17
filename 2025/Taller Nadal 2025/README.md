## Autors

Aquest taller ha estat creat i documentat per:

*   Sergio Giménez
*   Jaume Motjé
*   Maria Jover
*   Leandro Navarro
*   Oriol Torres

## Vista General

<img width="825" height="399" alt="image" src="https://github.com/user-attachments/assets/a007f338-9b5d-4544-bbdb-12dc15302c27" />


## Part 1 - Configurar Wifi

L'objectiu és configurar una xarxa WiFI que permeti als usuaris connectats veure els serveis del servidor.

Per fer-ho, primer hem d'entrar a http://192.168.1.1 (no té contrasenya). Un cop dins, anem a `Network` > `Wireless`.

Allà hem d'activar la ràdio i crear una interfície en mode "Access Point".

![2025-12-16_19-33.png](images/2025-12-16_19-33.png)

A continuació, canviem el nom de la xarxa wifi.

![2025-12-16_19-34.png](images/2025-12-16_19-34.png)

Fem clic a "Save" i després a "Save & Apply".

![2025-12-16_19-36.png](images/2025-12-16_19-36.png)

Finalment, configurem la seguretat (WPA2/WPA3).

---

## Part 2 - Desplegaments de Servei dins la xarxa LAN

Ara que tenim una xarxa local (LAN), podem accedir-hi tant per cable com per WiFi. El següent pas és desplegar un servei en el mini PC dins d'aquesta xarxa.

### Accés a la Shell de Proxmox

Els MiniPCs funcionen amb Proxmox, un software que permet gestionar de manera molt senzilla diversos serveis i màquines virtuals. A més, Proxmox compta amb una col·lecció d'scripts comunitaris (Proxmox VE Helper-Scripts) que faciliten molt la instal·lació de serveis.

### Execució de l'Script (LibreSpeed)

Anem a la web de helper scripts per instal·lar un servei d'exemple: https://community-scripts.github.io/ProxmoxVE/scripts?id=librespeed-rust

![2025-12-16_19-44.png](images/2025-12-16_19-44.png)

La pàgina ens proporciona informació sobre el servei, incloent l'script d'instal·lació (que copiarem per utilitzar després) i el port per accedir-hi.

Ara tornem a la interfície de Proxmox (https://192.168.1.102:8006/) per instal·lar l'script que acabem de copiar.

![2025-12-16_19-55.png](images/2025-12-16_19-55.png)

Per instal·lar el servei, seguim aquests passos:
1. Accedim al node (per exemple, `proxmox02`).
2. Accedim a la shell.
3. Enganxem el contingut de l'script.
4. Premem Intro.

Veurem la següent pantalla, on seleccionarem `Default Install`.

![2025-12-16_19-56.png](images/2025-12-16_19-56.png)

La instal·lació començarà automàticament.

![2025-12-16_19-57_1.png](images/2025-12-16_19-57_1.png)

Un cop finalitzat l'script, la consola ens indicarà la IP i el port del servei (en l'exemple de la imatge és http://192.168.1.177:8080).

![2025-12-16_20-02.png](images/2025-12-16_20-02.png)

Ara aquest servei està disponible a la xarxa LAN. Podeu accedir-hi des de qualsevol equip, ja sigui un PC per cable o un mòbil per WiFi.

**Atenció:** La vostra IP pot ser diferent. Heu de mirar el missatge final de la consola per saber quina és la correcta.

![2025-12-16_20-04.png](images/2025-12-16_20-04.png)

Hem instal·lat un servei de "Speedtest" que mesura la velocitat de la nostra xarxa LAN (des del PC/Mòbil fins al MiniPC). Si feu clic a "Start", podreu veure la velocitat. Si esteu connectats per cable, us hauria de donar uns 100 Mbps.

Ara que heu vist com desplegar un servei de demostració, creieu que això us pot servir d'alguna manera per als vostres projectes? De quina manera?
