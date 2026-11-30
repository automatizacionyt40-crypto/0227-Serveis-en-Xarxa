# AA2 – Avaluació del servidor DHCP amb Kea

**Alumne:** Aleix Bueno Brugat  
**Data:** 05/10/2026

---

## 1. Introducció

L’objectiu d’aquesta pràctica és instal·lar i configurar un servidor DHCP utilitzant el programari **Kea** sobre **Ubuntu Server** i verificar-ne el correcte funcionament amb un client **Zorin OS**.

En aquest document es recullen les passes realitzades, les configuracions aplicades i les proves de funcionament del servidor.

---

## 2. Preparació de l’entorn

### 2.1. Configuració inicial d’Ubuntu Server

En aquesta primera captura es mostra la configuració de la màquina Ubuntu preparada per realitzar l’exercici.

<div align="center">

![Configuració inicial d'Ubuntu Server](Imatges/image1.png)

<sub><i>Figura 1. Configuració inicial de la màquina Ubuntu Server.</i></sub>

</div>

### 2.2. Creació de l’usuari i configuració inicial

En aquest pas es crea l’usuari i es configura el servidor amb les credencials corresponents.

<div align="center">

![Creació de l’usuari i configuració del servidor](Imatges/image2.png)

<sub><i>Figura 2. Creació de l’usuari i configuració inicial del servidor.</i></sub>

</div>

### 2.3. Sistema preparat per començar les proves

Un cop finalitzada la instal·lació inicial, la màquina queda preparada per començar la configuració i les proves del servidor DHCP.

<div align="center">

![Sistema preparat](Imatges/image3.png)

<sub><i>Figura 3. Ubuntu Server preparat per iniciar la pràctica.</i></sub>

</div>

---

## 3. Instal·lació de Kea

### 3.1. Instal·lació del servidor DHCP Kea

En aquesta fase s’instal·la **Kea**, el programari que s’utilitzarà com a servidor DHCP.

<div align="center">

![Instal·lació de Kea](Imatges/image4.png)

<sub><i>Figura 4. Instal·lació del programari Kea.</i></sub>

</div>

### 3.2. Verificació de la instal·lació

Després de la instal·lació, es comprova que Kea ha quedat instal·lat correctament i que els components necessaris estan disponibles.

<div align="center">

![Verificació de Kea](Imatges/image5.png)

<sub><i>Figura 5. Verificació de la instal·lació i del funcionament de Kea.</i></sub>

</div>

---

## 4. Comprovacions de connectivitat i funcionament

### 4.1. Comunicació entre Ubuntu Server i Zorin OS

Aquesta captura mostra el servidor amb la seva IP **192.168.1.1** i el client realitzant un `ping`. La resposta es rep correctament i sense pèrdua de paquets, demostrant que la comunicació entre **Zorin OS** i **Ubuntu Server** funciona correctament.

<div align="center">

![Prova de connectivitat entre el servidor i el client](Imatges/image6.png)

<sub><i>Figura 6. Prova de connectivitat entre Ubuntu Server (192.168.1.1) i el client Zorin OS mitjançant ping.</i></sub>

</div>

### 4.2. Fitxer de concessions DHCP

En aquesta captura es mostra la lectura del fitxer:

`/var/lib/kea/kea-leases4.csv`

Aquest fitxer és on Kea registra les concessions (*leases*) d’adreces IP. En aquest moment només hi apareixen les capçaleres de les columnes, fet que confirma que el fitxer s’ha creat correctament, tot i que encara no hi ha cap assignació DHCP registrada.

<div align="center">

![Fitxer de concessions de Kea](Imatges/image7.png)

<sub><i>Figura 7. Fitxer de concessions IPv4 de Kea (kea-leases4.csv).</i></sub>

</div>

### 4.3. Estat de la interfície de xarxa i del servei Kea

Finalment, es comprova que la interfície **enp0s3** del servidor té configurada la IP fixa **192.168.1.1/24** i que el servei DHCP de Kea està iniciat i en estat **active (running)**.

Aquesta comprovació confirma que el servidor està preparat per oferir adreces IP a la xarxa configurada.

<div align="center">

![Estat de la interfície i del servei Kea](Imatges/image8.png)

<sub><i>Figura 8. IP fixa del servidor i estat actiu del servei DHCP de Kea.</i></sub>

</div>

---

## 5. Conclusions

La pràctica permet comprovar la preparació d’un servidor **Ubuntu Server** amb **Kea DHCP**, així com la comunicació amb un client **Zorin OS**.

Les proves documentades mostren:

- La màquina Ubuntu està correctament preparada.
- El programari **Kea** està instal·lat.
- El servidor disposa de la IP **192.168.1.1/24**.
- El servei Kea es troba en estat **active (running)**.
- Existeix el fitxer de concessions `kea-leases4.csv`.
- La comunicació entre el servidor i el client es verifica mitjançant `ping`.

---

## 6. Resum de les proves

| Prova | Resultat |
|---|---|
| Preparació d’Ubuntu Server | Correcta |
| Instal·lació de Kea | Correcta |
| IP del servidor | `192.168.1.1/24` |
| Estat del servei Kea | `active (running)` |
| Fitxer de concessions | Creat correctament |
| Connectivitat amb Zorin OS | Correcta |

---

**Fi de la pràctica**
