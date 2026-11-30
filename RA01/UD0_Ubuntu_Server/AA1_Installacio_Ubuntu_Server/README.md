# **Activitat inicial Instal·lació i documentació d’un servidor Ubuntu**

# ![](Imatges/image35.png)

Aleix Bueno Brugat

CFGM2SMXA

Serveis de Xarxa

18/9/2026

## **2. Objectiu**

Redacta un paràgraf que respongui a aquestes preguntes:

- **Què has instal·lat?** S'ha instal·lat una màquina virtual amb la distribució Linux **Ubuntu Server 24.04 LTS**.

- **Per a què servirà?** Servirà com a servidor base de treball per a les pràctiques i laboratoris del curs.

- **Coneixements recuperats:** Ús del programa de virtualització (VirtualBox), comandes bàsiques de Linux/Bash, direccionament IP i edició de fitxers de configuració.

- **Importància de la màquina base:** Disposar d'un servidor ben configurat evita haver de reinstal·lar el sistema des de zero davant d'un error futur i garanteix un entorn de treball estable.

- **Utilitat de l'OVA:** El fitxer OVA permet exportar la màquina completa (sistema operatiu, programari i configuracions de xarxa) per importar-la en qualsevol altre equip o recuperar-la fàcilment.

![](Imatges/image38.png)

Aqui he posat la ram correspondent

![](Imatges/image46.png)

Aqui pots veure com e creat el nom de la maquina virtual, e posat la iso de la imagen

![](Imatges/image43.png)

Aqui e obert ja la maquina virtual i li e donat a executar.

![](Imatges/image39.png)

Aqui he selecionat el idioma al español

![](Imatges/image41.png)

Aqui seleccionem l’idioma del teclat

![](Imatges/image47.png)

Aqui configurem l’instalacio que ens permeten canviar el mirror d’on es baixen els paquets d’instalacio

Aqui acabem de configurar el sistema

![](Imatges/image52.png)

![](Imatges/image45.png)

Aqui configurem el nom i el usuari i el creamos

![](Imatges/image54.png)

Aqui ens diuen que podem upgradear a ubuntu pro que es millor

![](Imatges/image42.png)

Ara marcem l’opcio d’instalar i continuem

![](Imatges/image44.png)

Ara instalem els serveis inicials

![](Imatges/image53.png)

Guardem

![](Imatges/image49.png)

Reiniciem

![](Imatges/image51.png)

Finalització del procés d'instal·lació i primer inici de sessió a Ubuntu Server.

![](Imatges/image57.png)

![](Imatges/image50.png)

Ara canviem el nom a aleixserver

![](Imatges/image55.png)

![](Imatges/image59.png)

![](Imatges/image56.png)

![](Imatges/image10.png)

Verifiquem que esta tot be

![](Imatges/image21.png)

![](Imatges/image31.png)

![](Imatges/image30.png)

![](Imatges/image29.png)

![](Imatges/image28.png)

![](Imatges/image37.png)

![](Imatges/image33.png)

![](Imatges/image8.png)

S'ha executat l'ordre sudo cp -a /etc/netplan /etc/netplan.backup per fer una còpia de seguretat de seguretat abans de qualsevol modificació.

![](Imatges/image7.png)

Es mostra l'estat inicial del fitxer amb l'editor nano, on únicament estava definida la interfície configurada per obtenir adreça IP via DHCP

![](Imatges/image11.png)

![](Imatges/image58.png)

Validació i confirmació de la nova configuració de xarxa mitjançant l'ordre sudo netplan try. Es comprova la sintaxi del fitxer YAML i s'apliquen els canvis de forma segura confirmant amb la tecla ENTER.

![](Imatges/image4.png)

Comprovació de l'estat de la xarxa amb l'ordre sudo netplan status --all. Se certifica la IP per DHCP a enp0s3 i la IP estàtica 192.168.50.10/24 a enp0s8.

![](Imatges/image19.png)

Aplicació definitiva de la configuració de xarxa mitjançant l'ordre sudo netplan apply. Els canvis s'apliquen al sistema de forma permanent sense retornar cap error.

![](Imatges/image18.png)

Comprobación de las direcciones IP asignadas mediante el comando ip -br a. Se confirma la IP dinámica en enp0s3 y la IP estática 192.168.50.10/24 en enp0s8

![](Imatges/image2.png)

Comprovació de la taula de rutes amb l'ordre ip route. Es confirma que la ruta per defecte s'envia per enp0s3 i la subxarxa interna per enp0s8.

![](Imatges/image14.png)

Comprobación de la ruta de salida hacia Internet mediante ip route get 1.1.1.1. Se valida que el tráfico hacia el exterior se envía a través de la interfaz NAT enp0s3.

![](Imatges/image27.png)

Comprovació de la configuració DNS mitjançant l'ordre resolvectl status. Es confirma que només la interfície enp0s3 té assignats servidors DNS per a la resolució de noms.

![](Imatges/image1.png)

Verificació de la ruta cap a Internet mitjançant l'ordre ip route get 1.1.1.1. Es confirma que el sistema Utilitza la interfície NAT enp0s3 com a sortida per defecte.

![](Imatges/image13.png)  
Comprovació de la resolució de noms amb getent hosts ubuntu.com. Es valida que el servidor resol correctament els dominis externs mitjançant DNS.

![](Imatges/image32.png)

Verificació de la ruta de sortida cap a la IP 1.1.1.1 mitjançant ip route get 1.1.1.1. Es confirma que el tràfic cap a Internet s'encamina correctament a través de la interfície NAT enp0s3.

![](Imatges/image6.png)

Prova de connectivitat IP cap a Internet mitjançant l'ordre ping -c 4 1.1.1.1 amb un 0% de pèrdua de paquets.

![](Imatges/image24.png)

Prova de connectivitat i resolució de noms amb ping -c 4 ubuntu.com confirmant la resposta del servidor extern.

![](Imatges/image40.png)

**Figura X:** Verificació de la ruta interna cap a la IP 192.168.50.20 per la interfície enp0s8 i prova de connectivitat fallida per no haver cap equip actiu en aquesta adreça.

![](Imatges/image12.png)

Consulta de la taula ARP mitjançant ip neigh on es mostra la resolució de MACs i l'estat fallit de la IP inacaccessible.

![](Imatges/image36.png)

![](Imatges/image16.png)

Verificació de l'usuari actual amb whoami, dels privilegis de superusuari amb sudo whoami i del nom de l'host amb hostname.

![](Imatges/image22.png)

Verificació final de l'estat global de la xarxa mitjançant l'ordre netplan status --all on es mostren totes les interfícies actives i les seves adreces

![](Imatges/image15.png)

Verificació final de la configuració DNS mitjançant resolvectl status confirmant els servidors de noms actius a la interfície enp0s3

![](Imatges/image5.png)

Verificació final de la resolució de noms DNS externa amb l'ordre getent hosts ubuntu.com.

![](Imatges/image34.png)

Verificació de l'estat del servei SSH mitjançant systemctl status ssh.socket on s'observa un error tipogràfic en escriure ssh-servoce i es confirma que el *socket* està actiu.

![](Imatges/image25.png)

Comprovació de l'espai en disc amb df -h i de la sincronització horària amb timedatectl, corregint un error tipogràfic inicial (timedatectil).

![](Imatges/image20.png)

Verificació del nom d'host amb hostname i llistat de les interfícies de xarxa en format breu amb ip -br link.

![](Imatges/image23.png)

Llistat breu d'adreces IP amb ip -br a i verificació de la taula de rutes del sistema amb ip route.

![](Imatges/image48.png)

Verificación del estado del servicio de resolución DNS mediante resolvectl status, mostrando los servidores DNS activos y el dominio asignado en la interfaz enp0s3

![](Imatges/image26.png)

Verificación de los puertos TCP en escucha mediante sudo ss -ltnp, confirmando el servicio SSH activo en el puerto 22 junto con el resto de sockets del sistema.

![](Imatges/image3.png)

Verificación del estado de actualización del sistema mediante sudo apt upgrade, confirmando que todos los paquetes se encuentran en su última versión.

![](Imatges/image9.png)

Visualización del identificador único del sistema mediante cat /etc/machine-id y apagado controlado del servidor con sudo poweroff

![](Imatges/image17.png)

**Figura X:** Configuración del proceso de exportación de la máquina virtual en formato OVA (*Open Virtualization Format 2.0*) incluyendo el fichero de manifiesto
