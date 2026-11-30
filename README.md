# 0227 · Serveis en Xarxa

**Alumne:** Aleix Bueno Brugat  
**Cicle:** CFGM SMX · Grup 2 SMX A  
**Mòdul:** 0227 Serveis en Xarxa  
**Curs:** 2026-2027

Repositori on recullo les entregues del mòdul, organitzades per **resultat d'aprenentatge (RA)**, **unitat didàctica (UD)** i **activitat**. Cada activitat té la seva carpeta amb el document de l'entrega (`README.md`) i les evidències a la subcarpeta `Imatges/`. S'actualitza després de cada entrega.

## Progrés

| RA | Unitat | Activitat | Estat | Entrega |
|---|---|---|---|---|
| RA01 | UD0 · Ubuntu Server | Instal·lació i documentació inicial | ✅ Lliurada | [Document](RA01/UD0_Ubuntu_Server/AA1_Installacio_Ubuntu_Server/README.md) · 59 captures · [.docx](RA01/UD0_Ubuntu_Server/AA1_Installacio_Ubuntu_Server/BUENO_ALEIX_UbuntuServer.docx) |
| RA01 | UD1 · Repàs TCP/IP | Repàs de xarxes TCP/IP | ⏳ Pendent d'afegir | [Carpeta](RA01/UD1_Repas_TCP_IP/Repas_Xarxes_TCP_IP) |
| RA01 | UD2 · Serveis DHCP | AA1 · Teoria DHCP | ⏳ Pendent d'afegir | [Carpeta](RA01/UD2_Serveis_DHCP/AA1_Teoria_DHCP) |
| RA01 | UD2 · Serveis DHCP | AA2 · Desplegament, configuració i anàlisi de Kea DHCP | ✅ Lliurada | [Document](RA01/UD2_Serveis_DHCP/AA2_Desplegament_Analisi_Kea_DHCP/README.md) · 11 captures · [.docx](RA01/UD2_Serveis_DHCP/AA2_Desplegament_Analisi_Kea_DHCP/M0227_RA1_Aleix_Bueno.docx) |
| RA01 | UD2 · Serveis DHCP | AA2 · Avaluació del servidor DHCP amb Kea | ✅ Lliurada | [Document](RA01/UD2_Serveis_DHCP/AA2_Avaluacio_Server_DHCP_Kea/README.md) · 8 captures |
| RA02 | UD3 · Serveis de noms DNS | AA1 · Diagnosi DNS (teoria, `dig`, `nslookup`, Avahi/mDNS) | ✅ Lliurada | [Document](RA02/UD3_Serveis_de_Nom_DNS/AA1_Diagnosi_DNS/README.md) · 15 captures + vídeo |

## Estructura

```
0227-Serveis-en-Xarxa/
├── README.md
├── RA01/
│   ├── UD0_Ubuntu_Server/
│   │   └── AA1_Installacio_Ubuntu_Server/
│   │       ├── README.md
│   │       ├── BUENO_ALEIX_UbuntuServer.docx
│   │       └── Imatges/
│   ├── UD1_Repas_TCP_IP/
│   │   └── Repas_Xarxes_TCP_IP/
│   └── UD2_Serveis_DHCP/
│       ├── AA1_Teoria_DHCP/
│       ├── AA2_Desplegament_Analisi_Kea_DHCP/
│       │   ├── README.md
│       │   ├── M0227_RA1_Aleix_Bueno.docx
│       │   └── Imatges/
│       └── AA2_Avaluacio_Server_DHCP_Kea/
│           ├── README.md
│           └── Imatges/
└── RA02/
    └── UD3_Serveis_de_Nom_DNS/
        └── AA1_Diagnosi_DNS/
            ├── README.md
            ├── enllac_video.txt
            └── Imatges/
```

## Resum de les activitats lliurades

### RA01 · UD0 · Instal·lació i documentació d'Ubuntu Server
Instal·lació d'**Ubuntu Server 24.04 LTS** a VirtualBox, canvi de nom de l'equip, configuració de xarxa amb **netplan** (DHCP a `enp0s3` i IP estàtica `192.168.50.10/24` a `enp0s8`), comprovacions de rutes, DNS, connectivitat i SSH, i exportació de la màquina en format **OVA**.

### RA01 · UD2 · Desplegament, configuració i anàlisi de Kea DHCP
Procés DORA, ports i opcions DHCP; configuració de `kea-dhcp4.conf` (xarxa `192.168.3.0/24`, rang `.50–.200`, DNS, domini `oficina.local`), reserva per MAC per a una impressora, validació de la sintaxi, diagnosi amb `journalctl` i el fitxer de concessions, i proves des de clients Linux i Windows.

### RA01 · UD2 · Avaluació del servidor DHCP amb Kea
Instal·lació i configuració del servidor DHCP **Kea** sobre **Ubuntu Server** i comprovació amb un client **Zorin OS**: preparació de l'entorn, instal·lació de Kea, configuració i proves de funcionament.

### RA02 · UD3 · Diagnosi DNS
Teoria del DNS (jerarquia, tipus de servidors, resolució recursiva i iterativa, registres) i pràctica de diagnosi amb `dig` (A, NS, SOA, PTR), `nslookup` (autoritativa i no autoritativa), `hostname` i **Avahi/mDNS**, amb una prova des d'un segon equip Windows. Inclou mapa conceptual i vídeo explicatiu.

## Entorn de treball
- VirtualBox
- Ubuntu Server (servidor)
- Zorin OS (client)
- Windows (segon dispositiu per a proves)
