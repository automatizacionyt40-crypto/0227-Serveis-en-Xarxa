# AA2 – Comandes bàsiques i diagnosi DNS

**Alumne:** Aleix Bueno  
**Cicle formatiu:** CFGM2SMXA  
**Mòdul:** SERVEIS EN XARXA  
**Sistema operatiu:** Zorin OS (VirtualBox)  
**Data:** 05/11/2026

---

# 1. Part pràctica: diagnosi DNS

Les proves pràctiques s'han realitzat amb Zorin OS dins de VirtualBox.

## 1.1. Configuració de xarxa de VirtualBox

S'ha comprovat la configuració dels adaptadors de xarxa de la màquina virtual.

![Configuració de xarxa de VirtualBox](Imatges/01_virtualbox_xarxa.png)

## 1.2. Comprovació de les interfícies de xarxa

S'ha utilitzat l'ordre:

```bash
ip a
```

Resultats obtinguts:

- La interfície `enp0s3` utilitza NAT i té l'adreça IPv4 `10.0.2.15/24`.
- La interfície `enp0s8` està activa en mode pont, però no ha obtingut cap adreça IPv4. Només disposa d'una adreça IPv6 local d'enllaç.

![Resultat de ip a](Imatges/02_ip_a.png)

## 1.3. Consulta DNS de tipus A amb dig

S'ha executat:

```bash
dig tecnocampus.cat A
```

La consulta ha retornat una resposta correcta (`NOERROR`) amb les adreces IPv4 següents:

- `18.172.213.8`
- `18.172.213.22`
- `18.172.213.110`
- `18.172.213.97`

El servidor DNS utilitzat és `127.0.0.53`, que correspon al servei de resolució local del sistema.

![Consulta dig A](Imatges/03_dig_A.png)

## 1.4. Consulta dels servidors NS

S'ha executat:

```bash
dig tecnocampus.cat NS
```

Els servidors de noms trobats són:

- `ns-1071.awsdns-05.org`
- `ns-1689.awsdns-19.co.uk`
- `ns-130.awsdns-16.com`
- `ns-535.awsdns-02.net`

Aquests servidors són els responsables de gestionar les consultes DNS autoritatives del domini.

![Consulta dig NS](Imatges/04_dig_NS.png)

## 1.5. Consulta del registre SOA

S'ha executat:

```bash
dig tecnocampus.cat SOA
```

La resposta mostra la informació administrativa de la zona DNS:

- **Servidor principal:** `ns-1071.awsdns-05.org`
- **Contacte administratiu:** `awsdns-hostmaster.amazon.com`
- **Número de sèrie:** `1`
- **Refresh:** `7200`
- **Retry:** `900`
- **Expire:** `1209600`
- **Minimum:** `86400`

El registre SOA permet conèixer informació important sobre l'administració i actualització de la zona DNS.

![Consulta dig SOA](Imatges/05_dig_SOA.png)

## 1.6. Consulta inversa amb PTR

S'ha executat:

```bash
dig -x 18.172.213.8
```

La resposta obtinguda ha estat:

`server-18-172-213-8.bcn50.r.cloudfront.net`

Aquesta consulta permet obtenir el nom associat a una adreça IP mitjançant un registre PTR.

![Consulta dig PTR](Imatges/06_dig_PTR.png)

## 1.7. Consulta amb nslookup no autoritativa

S'ha utilitzat:

```bash
nslookup tecnocampus.cat
```

La consulta ha retornat diverses adreces IP:

- `108.157.113.90`
- `108.157.113.8`
- `108.157.113.83`
- `108.157.113.59`

La resposta és no autoritativa, perquè prové d'un servidor DNS que ha obtingut la informació d'un altre servidor o la té emmagatzemada a la memòria cau.

![Consulta nslookup no autoritativa](Imatges/07_nslookup_no_autoritativa.png)

## 1.8. Consulta amb nslookup a un servidor autoritatiu

S'ha consultat directament el servidor DNS:

```bash
nslookup tecnocampus.cat ns-1071.awsdns-05.org
```

El servidor consultat correspon a `ns-1071.awsdns-05.org`, amb l'adreça IP `205.251.196.47`.

La consulta ha retornat les adreces:

- `18.172.213.22`
- `18.172.213.97`
- `18.172.213.8`
- `18.172.213.110`

Aquesta prova permet consultar directament un dels servidors autoritatius del domini.

![Consulta nslookup autoritativa](Imatges/08_nslookup_autoritativa.png)

## 1.9. Comprovació del nom de l'equip

S'ha executat:

```bash
hostname
```

El nom de l'equip és:

`aleix-VirtualBox`

Aquest nom identifica la màquina virtual dins del sistema.

![Resultat de hostname](Imatges/09_hostname.png)

## 1.10. Comprovació del servei Avahi

S'ha comprovat l'estat del servei amb:

```bash
systemctl status avahi-daemon
```

El resultat indica que el servei Avahi està actiu i en execució (`active (running)`).

Avahi permet utilitzar mDNS per descobrir i resoldre noms de dispositius dins de la xarxa local.

![Estat del servei Avahi](Imatges/10_avahi_status.png)

## 1.11. Resolució del nom local amb Avahi

S'ha executat:

```bash
avahi-resolve-host-name aleix-VirtualBox.local
```

La consulta ha retornat l'adreça IPv6:

`fd17:625c:f037:2:5b3a:b319:1706:7409`

Això demostra que el nom local es pot resoldre mitjançant mDNS.

![Resolució del nom amb Avahi](Imatges/11_avahi_resolucio.png)

## 1.12. Comprovació de connectivitat amb ping

S'ha executat:

```bash
ping -c 4 aleix-VirtualBox.local
```

El nom s'ha resolt a l'adreça IPv4 `10.0.2.15`.

S'han enviat 4 paquets i s'han rebut 4, amb un 0% de pèrdua de paquets. El temps mitjà de resposta ha estat aproximadament de `0,042 ms`.

Aquesta prova confirma que el nom local es resol i que hi ha connectivitat amb l'adreça obtinguda.

![Resultat del ping local](Imatges/12_ping_local.png)

# 2. Prova de mDNS des d'un segon dispositiu (Windows)

L'objectiu d'aquesta prova és comprovar si un segon dispositiu connectat a la mateixa xarxa local pot resoldre el nom de la màquina virtual mitjançant mDNS.

En aquest cas, s'utilitzarà un ordinador amb Windows per intentar accedir a la màquina virtual Zorin OS mitjançant el nom:

`aleix-VirtualBox.local`

## 2.1. Comprovació de la xarxa de Windows

Primer, cal comprovar que l'ordinador Windows està connectat a la mateixa xarxa local que la màquina virtual.

Obrim el símbol del sistema (CMD) i executem:

```cmd
ipconfig
```

Amb aquesta ordre podem consultar l'adreça IP i la configuració de xarxa de Windows.

**Captura:** `Imatges/13_windows_ipconfig.png`

![Configuració IP de Windows](Imatges/13_windows_ipconfig.png)

## 2.2. Comprovació de la resolució mDNS des de Windows

Des de l'ordinador amb Windows, s'ha obert el símbol del sistema (CMD) i s'ha executat:

```cmd
ping aleix-VirtualBox.local
```

El resultat ha estat:

```text
Pinging aleix-VirtualBox.local [10.0.2.15] with 32 bytes of data:
Request timed out.
Request timed out.
Request timed out.
Request timed out.

Ping statistics for 10.0.2.15:
Packets: Sent = 4, Received = 0, Lost = 4 (100% loss)
```

El resultat mostra que Windows ha pogut resoldre correctament el nom `aleix-VirtualBox.local` i l'ha associat amb l'adreça IP `10.0.2.15`.

Tot i això, la comunicació mitjançant ping no ha funcionat, ja que no s'ha rebut cap resposta i s'han perdut els quatre paquets enviats.

Això indica que la resolució del nom mDNS ha funcionat, però que encara hi ha un problema de connectivitat entre Windows i la màquina virtual.

**Captura:** `Imatges/14_windows_ping.png`

![Resolució mDNS des de Windows](Imatges/14_windows_ping.png)

## 2.3. Comprovació addicional de connectivitat per IP

S'ha intentat preparar una prova de connectivitat des de Windows directament a l'adreça IP de la màquina virtual Zorin OS.

No s'ha pogut completar aquesta prova perquè la interfície de xarxa `enp0s8`, configurada en mode pont a VirtualBox, no disposa d'una adreça IPv4.

Per aquest motiu, no s'ha pogut executar el ping a través de la xarxa local.

**Resultat:** prova pendent per manca d'una adreça IPv4 a la interfície en mode pont.

## 2.4. Conclusions de la prova amb Windows

La prova realitzada des de Windows ha permès comprovar que el nom `aleix-VirtualBox.local` es resol correctament mitjançant mDNS, ja que s'ha obtingut l'adreça IP `10.0.2.15`.

No obstant això, el ping no ha rebut resposta i s'ha produït una pèrdua del 100% dels paquets.

Per tant, es pot afirmar que la resolució del nom ha funcionat, però que la comunicació entre Windows i la màquina virtual encara no s'ha pogut confirmar correctament.

Cal revisar la configuració de xarxa de VirtualBox, especialment l'adaptador en mode pont, per aconseguir que la màquina virtual tingui una adreça IP accessible des de Windows.

**Conclusió final:** la resolució mDNS ha funcionat, però la connectivitat entre els dos dispositius queda pendent de solucionar.

# 3. Conclusions generals

Amb aquesta activitat he après com funciona el sistema DNS i com permet traduir noms de domini en adreces IP.

He pogut comprovar diferents tipus de registres DNS, com A, NS, SOA i PTR, utilitzant l'eina `dig`. També he utilitzat `nslookup` per consultar informació DNS i diferenciar entre consultes no autoritatives i consultes directes a un servidor autoritatiu.

A més, he après què és mDNS i com funciona Avahi a Linux per resoldre noms dins d'una xarxa local mitjançant el domini `.local`.

Les proves realitzades dins de la màquina virtual han funcionat correctament. Des de Windows també s'ha pogut resoldre el nom `aleix-VirtualBox.local`, tot i que la comunicació mitjançant ping ha quedat pendent per un problema de connectivitat.

En general, l'activitat m'ha servit per entendre millor la resolució de noms i aprendre a utilitzar eines de diagnosi de xarxa.

# 4. Ús de la intel·ligència artificial

Per realitzar aquesta activitat he utilitzat ChatGPT com a eina de suport per entendre els conceptes del DNS, interpretar els resultats de les ordres executades i organitzar la documentació de la pràctica.

La informació i els resultats pràctics s'han revisat tenint en compte les proves realitzades a la màquina virtual.

**Enllaç a la conversa de ChatGPT:**

https://chatgpt.com/share/6aecc4c9-3f70-83eb-8ee6-447c4a4996a1

https://chatgpt.com/share/6aeccecc-4128-83eb-98d9-b40274ee6d92
---

**Fi de l'activitat AA1 – Diagnosi DNS**