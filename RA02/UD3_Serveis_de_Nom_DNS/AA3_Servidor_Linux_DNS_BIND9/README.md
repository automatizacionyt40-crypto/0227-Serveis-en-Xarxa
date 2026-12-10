# Tasca 09 - AA3 · Servidor Linux DNS amb BIND9

**MP 0227 · Serveis de xarxa · 2n SMX A · RA2**

| | |
|---|---|
| **Autor** | Aleix Bueno |
| **Classe / número** | 2n A · número 3 |
| **Data** | 04/12/2026 |

## Dades del laboratori

| Element | Valor |
|---|---|
| Xarxa del laboratori (C = 2) | `192.168.2.0/24` |
| Zona directa (XX = 3) | `serveis3.test` |
| Zona inversa | `2.168.192.in-addr.arpa` |
| Servidor DNS (nsl, X = 30) | `nsl.serveis3.test` · `192.168.2.30` · interfície `enp0s3` |
| Client Zorin OS (Y = 31) | `client.serveis3.test` · `192.168.2.31` |
| Gateway (gw) | `192.168.2.254` |
| Reenviador absolut | `8.8.8.8` |
| Secundari autoritzat (company) | `192.168.2.80` |
| Primari configurat per a `waytoit.test` | `192.168.2.254` |
| Reenviador condicional `escolapia.cat` | `81.88.57.102` i `81.88.61.3` |
| Programari | Ubuntu Server 25.04 · BIND 9.20.24 |

Les dues màquines virtuals (Ubuntu Server i Zorin OS) tenen l'adaptador 1 en **mode Pont** sobre l'adaptador físic de l'amfitrió. El servidor té, a més, un adaptador host-only (`enp0s8`, `192.168.56.107`) que no intervé en el servei DNS.


## 1. Preparació d'Ubuntu Server

S'ha assignat el nom `nsl`, el FQDN `nsl.serveis3.test` a `/etc/hosts` i una IP estàtica amb Netplan. Un cop BIND funciona, el servidor fa servir la seva pròpia IP com a DNS.

```bash
hostnamectl set-hostname nsl
# /etc/hosts
127.0.1.1 nsl.serveis3.test nsl
```

```yaml
# /etc/netplan/*.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.2.30/24
      routes:
        - to: default
          via: 192.168.2.254
      nameservers:
        addresses:
          - 192.168.2.30
```

```bash
netplan generate
netplan try
```

![Captura 1a - Identitat i xarxa del servidor](img/01_identitat_xarxa.png)

*Captura 1a · `hostname`, `hostname -f`, interfícies, ruta, DNS del servidor, Netplan i connectivitat.*

**Conclusió:** `hostname -f` retorna `nsl.serveis3.test`, `enp0s3` té `192.168.2.30/24`, la ruta per defecte és `192.168.2.254`, el DNS del servidor és `192.168.2.30` (ell mateix) i hi ha connectivitat a Internet (ping a `8.8.8.8` correcte).

---

## 2. Instal·lació de BIND9, reenviador absolut i seguretat

```bash
apt update
apt install bind9 bind9-utils dnsutils
```

`/etc/bind/named.conf.options`:

```conf
acl "xarxa_local" {
    127.0.0.1;
    192.168.2.0/24;
};

options {
    directory "/var/cache/bind";
    recursion yes;
    allow-query { xarxa_local; };
    allow-recursion { xarxa_local; };
    allow-transfer { none; };
    listen-on { 127.0.0.1; 192.168.2.30; };
    listen-on-v6 { none; };
    forwarders {
        8.8.8.8;
    };
    forward only;
    dnssec-validation no;
};
```

- L'ACL `xarxa_local` limita les consultes i la recursió al mateix servidor i a la xarxa del laboratori.
- `allow-transfer { none; }` tanca les transferències globalment; només s'obren a cada zona per al secundari autoritzat.
- `forward only` fa que les consultes externes s'enviïn només al reenviador `8.8.8.8`.

![Captura 1b - named.conf.options i reenviador absolut](img/02_options_reenviador.png)

*Captura 1b · `named.conf.options`, `named-checkconf`, estat del servei i `dig @127.0.0.1 google.com A`.*

**Conclusió:** `named-checkconf` no dona errors, el servei està actiu i la consulta a `google.com` feta al BIND local (`SERVER: 127.0.0.1#53`) retorna `status: NOERROR` amb una adreça a la secció ANSWER. El reenviament absolut funciona.

---

## 3. Zones directa i inversa

Les zones es declaren a `/etc/bind/named.conf.local` com a `type primary`, amb `allow-transfer` limitat al secundari `192.168.2.80` i `notify yes`. Els fitxers són a `/etc/bind/zones/`.

**Zona directa** `/etc/bind/zones/db.serveis3.test`:

```dns
$TTL 604800
@   IN  SOA nsl.serveis3.test. admin.serveis3.test. (
        2026120301 ; serial
        3600       ; refresh
        900        ; retry
        2419200    ; expire
        86400 )    ; negative cache TTL

@       IN  NS      nsl.serveis3.test.
nsl     IN  A       192.168.2.30
gw      IN  A       192.168.2.254
client  IN  A       192.168.2.31
server  IN  CNAME   nsl.serveis3.test.
```

**Zona inversa** `/etc/bind/zones/db.192.168.2`:

```dns
$TTL 604800
@   IN  SOA nsl.serveis3.test. admin.serveis3.test. (
        2026120301
        3600
        900
        2419200
        86400 )

@       IN  NS      nsl.serveis3.test.
30      IN  PTR     nsl.serveis3.test.
254     IN  PTR     gw.serveis3.test.
31      IN  PTR     client.serveis3.test.
```

![Captura 2a - Fitxers de zona i validacions](img/03_fitxers_zona.png)

*Captura 2a · fitxers `db.serveis3.test` i `db.192.168.2`, `named-checkconf` i `named-checkzone` de cada zona.*

![Captura 2b - Consultes a les zones](img/04_consultes_zones.png)

*Captura 2b · consultes `dig` a la zona directa (inclòs l'àlies) i consultes inverses.*

| Consulta | Resultat |
|---|---|
| `dig @192.168.2.30 nsl.serveis3.test A` | NOERROR · `192.168.2.30` |
| `dig @192.168.2.30 server.serveis3.test A` | CNAME `nsl.serveis3.test.` · `192.168.2.30` |
| `dig @192.168.2.30 gw.serveis3.test A` | NOERROR · `192.168.2.254` |
| `dig @192.168.2.30 client.serveis3.test A` | NOERROR · `192.168.2.31` |
| `dig @192.168.2.30 serveis3.test SOA` | serial `2026120301` |
| `dig @192.168.2.30 -x 192.168.2.30` | PTR `nsl.serveis3.test.` |
| `dig @192.168.2.30 -x 192.168.2.254` | PTR `gw.serveis3.test.` |
| `dig @192.168.2.30 -x 192.168.2.31` | PTR `client.serveis3.test.` |

**Conclusió:** `named-checkzone` carrega les dues zones amb el serial `2026120301` i retorna `OK`. Totes les consultes directes i inverses retornen `NOERROR` amb els noms i les IP assignades.

---

## 4. Zona secundària i transferències

`/etc/bind/named.conf.local`:

```conf
zone "serveis3.test" {
    type primary;
    file "/etc/bind/zones/db.serveis3.test";
    allow-transfer { 192.168.2.80; };
    also-notify { 192.168.2.80; };
    notify yes;
};

zone "2.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.2";
    allow-transfer { 192.168.2.80; };
    also-notify { 192.168.2.80; };
    notify yes;
};

zone "waytoit.test" {
    type secondary;
    file "/var/cache/bind/db.waytoit.test";
    primaries { 192.168.2.254; };
};
```

```bash
rndc refresh waytoit.test
journalctl -u named -n 50 --no-pager
dig @127.0.0.1 waytoit.test SOA
dig @192.168.2.80 serveis3.test SOA
```

![Captura 3 - Zona secundària i transferència](img/05_secundaria_transferencia.png)

*Captura 3 · `named.conf.local`, `rndc refresh waytoit.test`, registre de BIND i consulta al secundari `192.168.2.80`.*

| Cas | Primari | Secundari | Estat observat |
|---|---|---|---|
| `waytoit.test` | `192.168.2.254` (configurat) | nsl · `192.168.2.30` | No descarregada: `connection refused` al port 53 del primari |
| `serveis3.test` | nsl · `192.168.2.30` | company · `192.168.2.80` | Autoritzada, però el secundari no respon (`timed out` / `host unreachable`) |

**Conclusió:** la configuració és correcta i vàlida (`named-checkconf` OK) i la transferència de la zona pròpia està limitada només a `192.168.2.80` (sense `allow-transfer { any; }`). Tot i això, quan es va fer la pràctica cap de les dues transferències es va poder completar, per causes externes al servidor (vegeu el bloc 7): l'equip `192.168.2.254` no té cap servei DNS escoltant i el servidor del company estava apagat. **Pendent:** repetir la comprovació quan el docent confirmi la IP del primari de `waytoit.test` i el company tingui el servidor actiu.

---

## 5. Reenviador condicional (`escolapia.cat`)

```conf
zone "escolapia.cat" {
    type forward;
    forwarders { 81.88.57.102; 81.88.61.3; };
    forward only;
};
```

```bash
named-checkconf
systemctl restart named
dig @192.168.2.30 escolapia.cat NS
nslookup
> server 192.168.2.30
> set type=NS
> escolapia.cat
> exit
```

![Captura 5 - Reenviador condicional](img/06_reenviador_condicional.png)

*Captura 5 · `dig` i `nslookup` de `escolapia.cat NS` al servidor `192.168.2.30`.*

**Conclusió:** tant `dig` com `nslookup` contra `192.168.2.30` retornen els NS `dns1.nominalia.com` i `dns2.nominalia.com` (`NOERROR`). Una consulta directa a `81.88.57.102` esgota el temps d'espera, així que la resposta s'obté pel segon reenviador de la zona (`81.88.61.3`). Per això és útil tenir-ne dos.

---

## 6. Client i proves de resolució

Client Zorin OS amb IP manual `192.168.2.31/24`, gateway `192.168.2.254` i DNS `192.168.2.30` (domini de cerca `serveis3.test`).

```bash
ip -4 -br address
ip route
resolvectl dns enp0s3
ping -c1 192.168.2.30
dig @192.168.2.30 nsl.serveis3.test A
dig @192.168.2.30 server.serveis3.test A
dig @192.168.2.30 google.com A
dig @192.168.2.30 escolapia.cat NS
dig @192.168.2.30 -x 192.168.2.30
```

![Captura 4 - Client i proves de resolució](img/08_client_proves.png)

*Captura 4 · client: IP, ruta, DNS configurat, ping i consultes al servidor `192.168.2.30`.*

| Prova des del client | Resultat |
|---|---|
| DNS configurat (`resolvectl`) | `192.168.2.30` |
| `ping 192.168.2.30` | 1 enviat / 1 rebut |
| `nsl.serveis3.test A` | NOERROR · `192.168.2.30` |
| `server.serveis3.test A` (àlies) | CNAME `nsl.serveis3.test` · `192.168.2.30` |
| `-x 192.168.2.30` | PTR `nsl.serveis3.test.` |
| `google.com A` (reenviador absolut) | NOERROR · `216.239.38.120` |
| `escolapia.cat NS` (reenviador condicional) | `dns1` / `dns2.nominalia.com` |

**Conclusió:** el client fa servir el DNS del laboratori i resol correctament la zona pròpia, la resolució inversa, un domini extern i el domini del reenviador condicional.

---

## 7. Validació i diagnosi d'errors

Eines utilitzades: `named-checkconf`, `named-checkzone` (cada zona), `systemctl status named`, `journalctl -u named`, `rndc refresh` i `dig`.

![Captura 7 - Diagnosi](img/07_diagnosi.png)

*Captura 7 · estat del servei, registre de BIND i comprovació del primari de `waytoit.test`.*

| Incidència | Evidència | Hipòtesi i comprovació | Solució |
|---|---|---|---|
| La zona secundària `waytoit.test` no es descarrega | `refresh: failure trying primary 192.168.2.254#53 … connection refused`. No existeix `/var/cache/bind/db.waytoit.test`. | `connection refused` vol dir que l'equip respon però no té cap servei al port 53. `dig @192.168.2.254 waytoit.test SOA` també dona `connection refused`. S'ha comprovat tota la xarxa `192.168.2.0/24` i cap equip serveix `waytoit.test` (els DNS dels companys responen NXDOMAIN o SERVFAIL). | L'error no és del secundari sinó de la IP del primari. Cal que el docent confirmi la IP real, canviar `primaries { … }` i executar `rndc reconfig` i `rndc refresh waytoit.test`. |
| El secundari del company no rep la zona | `notify to 192.168.2.80#53 failed: host unreachable`. `dig @192.168.2.80 …` dona `timed out`. | El ping a `192.168.2.80` també falla: l'equip està apagat o fora de la xarxa. La configuració local (`allow-transfer`, `also-notify`) és correcta. | Quan el company engegui el servidor, el NOTIFY o el seu refresc descarregaran la zona. Comprovar-ho amb `dig @192.168.2.80 serveis3.test SOA` (serial `2026120301`). |
| El reenviador `81.88.57.102` no respon | `dig @81.88.57.102 escolapia.cat NS`: `timed out`. | La consulta a través de BIND sí que funciona, gràcies al segon reenviador. | Mantenir dos reenviadors a la zona forward. |
| Avís `soft lockup` a la consola | `watchdog: BUG: soft lockup …` al terminal del servidor. | La VM només té 1 vCPU. | Assignar 2 vCPU amb la VM apagada, tal com recomana la guia. |

---

## 8. Fonts i ús d'IA

### Fonts consultades

- Guia de la pràctica «AA3 · Desplegament d'un servidor Linux DNS amb BIND9» i presentació UD3.AA3 (MP 0227).
- Documentació de BIND 9 (ISC): `named.conf` i tipus de zona `primary`, `secondary` i `forward`, i `rndc`.
- Pàgines de manual d'Ubuntu: `netplan`, `dig`, `nslookup`, `named-checkconf`, `named-checkzone`.

### Declaració d'ús d'IA

He fet servir l'assistent d'IA Claude (Anthropic) per revisar la configuració de BIND i de xarxa del servidor i del client, executar les ordres de comprovació a les màquines virtuals i obtenir-ne les captures, diagnosticar per què la zona `waytoit.test` no es descarregava i redactar aquesta memòria. Totes les captures són de les meves màquines virtuals del laboratori i els resultats són els observats realment; no s'hi ha inclòs cap sortida d'exemple.
