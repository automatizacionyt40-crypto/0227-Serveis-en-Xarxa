# AA2 - Desplegament, Configuració i Anàlisi de Kea DHCP

> Mòdul M0227 - RA1

Alumne/a: **Aleix Bueno**

#### Data de lliurament: 22 d'octubre de 2026

> Bloc 1: Fonaments del protocol i anàlisi de tràfic

1\. Procés DORA

El DHCP serveix per assignar automàticament una IP als dispositius. Funciona amb quatre missatges:

- Discover: el client busca un servidor DHCP.

- Offer: el servidor ofereix una IP al client.

- Request: el client demana l'IP que vol utilitzar.

- ACK: el servidor confirma que li assigna aquella IP.

Normalment, el Discover i el Request s'envien en broadcast. L'Offer i l'ACK poden enviar-se en broadcast o en unicast, segons la situació.

2\. Captura i capçaleres dels paquets

Ports UDP:

- Client → servidor: port 68 al 67.

- Servidor → client: port 67 al 68.

Identificació del client:

El camp chaddr conté l'adreça MAC de la targeta de xarxa del client.

Opcions DHCP:

- Opció 3: indica la porta d'enllaç.

- Opció 6: indica els servidors DNS.

- Opció 15: indica el nom del domini.

![](Imatges/image6.png)

En aquesta captura es veu la configuració de xarxa del servidor i les interfícies que té disponibles. Hem comprovat les adreces IP i la configuració de la xarxa per assegurar-nos que el servidor Kea està connectat a la interfície correcta per assignar IP als clients.

Bloc 2: Configuració del servidor Kea DHCP

El fitxer kea-dhcp4.conf serveix per configurar el servidor DHCP. En el nostre cas, hem utilitzat la interfície enp0s3 i hem activat l'emmagatzematge de les concessions perquè quedin guardades al fitxer kea-leases4.csv.

La configuració té un temps de cessió de 7200 segons i un temps de renovació de 3600 segons. La xarxa utilitzada és 192.168.3.0/24, amb un rang d'IPs dinàmiques des de 192.168.3.50 fins a 192.168.3.200.

També hem configurat la porta d'enllaç 192.168.3.1, els DNS 1.1.1.1 i 8.8.8.8, i el domini local oficina.local. Finalment, hem afegit una reserva per a la impressora amb la IP 192.168.3.20.

![](Imatges/image1.png)

En aquesta captura es veu com hem actualitzat els paquets del sistema i comprovat la instal·lació de Kea DHCP. El paquet kea-dhcp4-server ja estava instal·lat i actualitzat, així que no ha calgut instal·lar-lo de nou.

![](Imatges/image8.png)

En aquesta captura es veu el fitxer kea-dhcp4.conf, on hem configurat el servidor DHCP. Hem definit la xarxa 192.168.3.0/24, el rang d'adreces IP que poden rebre els clients, la passarel·la, els DNS i el domini oficina.local. També hi hem afegit una reserva d'IP per a la impressora.

Bloc 3: Assignació estàtica (reserves per adreça MAC)

1\. Reserva de la impressora

Hem configurat una reserva DHCP per a la impressora de l'oficina. Hem associat la MAC aa:bb:cc:11:22:33 amb la IP 192.168.3.20 i el nom impresora-dir. Així, quan aquest dispositiu demani una IP al servidor, podrà rebre l'adreça que té reservada.

2\. Validació de sintaxi

Abans d'iniciar el servei, hem comprovat que la configuració no tingui errors. Per fer-ho, hem utilitzat aquestes comandes:

- sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf: comprova la configuració de Kea.

- python3 -m json.tool /etc/kea/kea-dhcp4.conf: comprova que el fitxer tingui un format JSON correcte.

Les dues comprovacions ens ajuden a detectar errors abans de posar en funcionament el servidor.

![](Imatges/image9.png)

En aquesta captura hem comprovat la configuració del servidor Kea amb la comanda sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf. El resultat mostra la informació de la configuració i no apareixen errors que impedeixin validar-la.

![](Imatges/image7.png)

En aquesta captura hem utilitzat la comanda python3 -m json.tool per comprovar que el fitxer de configuració està ben escrit en format JSON. Com que apareix el missatge «JSON correcte», la validació s'ha fet correctament.

# Bloc 4: Comprovació, diagnòstic i resolució d'incidències

1\. Comprovacions al servidor

Per comprovar l'estat del servei Kea, podem utilitzar aquestes comandes:

- sudo systemctl status kea-dhcp4-server: comprova si el servei està actiu.

- sudo systemctl restart kea-dhcp4-server: reinicia el servei.

- sudo systemctl stop kea-dhcp4-server: atura el servei.

Per consultar els registres i veure les peticions DHCP, utilitzem:

sudo journalctl -u kea-dhcp4-server -f

Aquesta comanda mostra els missatges del servei en temps real i ajuda a detectar possibles problemes.

Les concessions DHCP es guarden al fitxer /var/lib/kea/kea-leases4.csv, perquè hem configurat el sistema amb el motor memfile i la persistència activada.

2\. Proves des del client

Linux

Per alliberar i demanar una IP nova amb dhclient:

sudo dhclient -r enp0s3

sudo dhclient -v enp0s3

Amb nmcli, podem desconnectar i tornar a connectar la interfície:

sudo nmcli device disconnect enp0s3

sudo nmcli device connect enp0s3

Per comprovar la IP obtinguda:

ip -4 addr show enp0s3

Windows

Per alliberar la IP, demanar-ne una de nova i comprovar la configuració, utilitzem aquestes comandes al CMD:

ipconfig /release

ipconfig /renew

ipconfig /all

Aquestes proves serveixen per comprovar si el client obté una adreça IP i les dades de xarxa correctes.

1.Comprovacions al servidor

![](Imatges/image5.png)

En aquesta captura es veu que el servei Kea DHCP està actiu i en funcionament. També es poden veure els registres del servidor, on apareixen missatges relacionats amb les peticions i les ofertes DHCP. Això ens ajuda a comprovar que el servidor està funcionant i gestionant el tràfic DHCP.

![](Imatges/image10.png)

![](Imatges/image2.png)

En aquesta captura es poden veure els logs del servidor Kea, on apareixen diferents missatges de les peticions DHCP i les respostes del servidor. A sota també es veu el fitxer de concessions, on surt la IP 192.168.3.58 assignada al client Zorin i la seva adreça MAC. Això ens permet comprovar que el servidor ha registrat correctament la concessió DHCP.

### Proves des del client

![](Imatges/image4.png)

En aquesta captura es veu com hem desconnectat i tornat a connectar la interfície de xarxa del Zorin. Després de reconnectar-la, el client ha tornat a obtenir la IP 192.168.3.50/24 automàticament mitjançant DHCP.

![](Imatges/image3.png)

En aquesta part hem configurat una reserva DHCP per a la impressora. Hem associat la MAC aa:bb:cc:11:22:33 amb la IP fixa 192.168.3.20 i el nom impresora-dir. D'aquesta manera, quan un dispositiu amb aquesta MAC demani una IP al servidor Kea, se li podrà assignar l'adreça reservada.

## Bloc 5: Mapa conceptual del servei DHCP

![](Imatges/image11.png)
