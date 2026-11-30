# AA1 – Teoria del servei de noms (DNS)

**Alumne:** Aleix Bueno  
**Cicle formatiu:** CFGM2SMXA  
**Mòdul:** SERVEIS EN XARXA  
**Sistema operatiu:** Zorin OS (VirtualBox)  
**Data:** 05/11/2026

---

# 1. Introducció

En aquesta activitat s'estudia el funcionament del sistema DNS (Domain Name System), que permet traduir noms de domini en adreces IP.

L'objectiu és entendre com funciona la resolució de noms, conèixer els diferents tipus de servidors DNS i registres, i realitzar proves pràctiques amb eines com `dig`, `nslookup` i Avahi.

Les pràctiques s'han realitzat en una màquina virtual amb Zorin OS utilitzant VirtualBox. També es farà una comprovació des d'un segon dispositiu amb Windows.

# 2. Què és el DNS?

El DNS (Domain Name System) és un sistema distribuït i jeràrquic que s'encarrega de relacionar els noms de domini amb les adreces IP corresponents.

Per exemple, quan escrivim `www.google.com` al navegador, el sistema DNS busca quina adreça IP correspon a aquest nom perquè l'ordinador pugui connectar-se al servidor correcte.

Sense DNS hauríem de recordar les adreces IP de totes les pàgines web que volem visitar.

## 2.1. Funcions principals del DNS

- Traduir noms de domini a adreces IP.
- Permetre la localització de servidors i serveis.
- Facilitar l'ús d'Internet sense haver de recordar adreces IP.
- Gestionar la informació dels dominis mitjançant registres DNS.
- Permetre la resolució inversa, és a dir, obtenir un nom a partir d'una adreça IP.

# 3. Jerarquia del DNS

El sistema DNS està organitzat de manera jeràrquica, com un arbre invertit.

Els nivells principals són:

1. **Arrel (`.`):** és el nivell superior del sistema DNS.
2. **Dominis de primer nivell (TLD):** com `.com`, `.org`, `.cat` o `.es`.
3. **Dominis de segon nivell:** com `tecnocampus` dins de `tecnocampus.cat`.
4. **Subdominis:** com `www` dins de `www.tecnocampus.cat`.

Per exemple, en el domini `www.tecnocampus.cat`, es llegeix la jerarquia de dreta a esquerra: primer `.cat`, després `tecnocampus` i finalment `www`.

# 4. Tipus de servidors DNS

Els principals tipus de servidors DNS són:

- **Servidor DNS recursiu:** rep les peticions dels clients i busca la resposta necessària.
- **Servidor arrel:** indica a quin servidor s'ha de consultar per continuar la resolució.
- **Servidor TLD:** gestiona informació dels dominis de primer nivell, com `.com` o `.cat`.
- **Servidor autoritatiu:** conté la informació oficial d'un domini i les seves zones DNS.

## 4.1. Resolució recursiva i iterativa

**Resolució recursiva:** el servidor DNS consultat s'encarrega de buscar la resposta completa i retornar-la al client.

**Resolució iterativa:** el servidor consultat pot indicar quin altre servidor s'ha de consultar per continuar la cerca.

# 5. Registres DNS

Els registres DNS contenen informació sobre els dominis.

| Registre | Funció |
|---|---|
| A | Relaciona un nom amb una adreça IPv4. |
| AAAA | Relaciona un nom amb una adreça IPv6. |
| NS | Indica els servidors DNS autoritatius d'un domini. |
| SOA | Conté informació administrativa de la zona DNS. |
| MX | Indica els servidors de correu electrònic. |
| CNAME | Crea un àlies d'un altre nom de domini. |
| PTR | Permet la resolució inversa d'una IP a un nom. |
| TXT | Emmagatzema informació textual, sovint utilitzada per verificacions i seguretat. |

# 6. mDNS i Avahi

mDNS (Multicast DNS) és un sistema que permet resoldre noms dins d'una xarxa local sense necessitar un servidor DNS centralitzat.

Utilitza habitualment el domini `.local` i el port UDP 5353.

Les adreces multicast utilitzades són:

- IPv4: `224.0.0.251`
- IPv6: `FF02::FB`

A Linux es pot utilitzar Avahi per gestionar la resolució de noms mDNS i descobrir dispositius de la xarxa local.

Per exemple, un ordinador amb el nom `aleix-VirtualBox` pot ser accessible mitjançant `aleix-VirtualBox.local`.

# 7. Mapa conceptual

El mapa conceptual resumeix els conceptes principals del sistema DNS:

- **Funcions:** traducció de noms, resolució directa i inversa.
- **Jerarquia:** arrel, TLD, domini i subdomini.
- **Arquitectura:** servidors recursius, arrel, TLD i autoritatius.
- **Resolució:** procés de consulta recursiva i iterativa.
- **Registres:** A, AAAA, NS, SOA, MX, CNAME, PTR i TXT.
- **mDNS:** resolució de noms locals mitjançant `.local` i Avahi.

![Mapa conceptual del DNS](Imatges/mapa_conceptual.png)

# 8. Vídeo explicatiu individual

En aquesta part s'ha de presentar un vídeo explicant el funcionament del DNS i els conceptes principals treballats en l'activitat.

**Enllaç al vídeo:** (https://drive.google.com/file/d/1MC7_VVnhnUOjdoWqPoxG93j9xEMumu1b/view?usp=sharing)

