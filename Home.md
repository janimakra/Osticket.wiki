# OSTicket-sovellus

_OSTicket on palvelupyyntöjen hallintaa tarkoitettu avoimen lähdekoodin sovellus. Se asennetaan Linux-virtuaalikoneeseen._

# Hyper-V virtuaalikone
Palvelupyyntöjen hallintajärjestelmä asennetaan **Debian 12**-virtuaalikoneeseen. Hyper-V-koneen asetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
RAM | 4 GB
CPU / ydin | 3 kpl
Levytila | 20 GB
Verkkoliitäntä | NatSwitch
Secure Boot | Microsoft UEFI Certificate Authority
Kiintolevy | Helpdesk.vhdx
DVD-asema | `M:\lnx\Debian\debian-12.7.0-amd64-netinst.iso`

## Vaihe 1

![image](https://github.com/user-attachments/assets/c2ecfcf6-8244-46de-a475-6a2653fb84f7)

Nimetään virtuaalikone (1) valitaan tallennus hakemisto tai kopioidaan virtuaalikoneen nimi tähän (2) ja painetaan Next-painiketta (3). 

## Vaihe 2

![image](https://github.com/user-attachments/assets/f207d237-1a27-40b8-970b-a45ef77dd1ad)

Nykyaikaiset käyttöjärjestelmät kannattaa määritellä 2. sukupolven virtuaalikoneiksi (**Generation 2**)

## Vaihe 3

![image](https://github.com/user-attachments/assets/e129d44f-4316-4ad1-bd03-846067ec90fb)

Määritellään tarvittavan keskusmuistin minimimäärä ja mahdollistetaan dynaaminen muistin kasvatus. Tarkista aina asennettavan järjestelmän dokumentaatiosta minimivaatimukset tai suositukset.

## Vaihe 4

![image](https://github.com/user-attachments/assets/925a15cc-9b31-4ecb-b837-759caabc6799)

Valitaan tarkoitukseen soveltuva virtuaalikytkin. `Bridged`-verkko mahdollistaa virtuaalikoneen kytkemisen suoraan todelliseen lähiverkkoon. Virtuaalikonelle on silloin annettava oikeassa verkossa toimivat IP-asetukset. `NatSwitch`-asetus mahdollistaa sen, että virtuaalikoneella on jokin muu kuin oikean verkon IP-osoite. Kun kone liikennöi Internettiin, sen IP-osoitteen tilalle annetaan oikean koneen IP-osoite. `Default Switch`-asetusta voi kokeilla, mikäli `NatSwitch`-asetuksella ei saa yhteyttä Internettiin.

## Vaihe 5

![image](https://github.com/user-attachments/assets/426fd2c0-e092-463a-a4e4-ced963b2ea3b)

Virtuaalikoneelle määritellään kiintolevy, joka voidaan luoda samalla kuin virtuaalikone (1) tai virtuaalikone voi käyttää aiemmin luotua levyä (2) tai se voidaan luoda myöhemmin (3).

> :warning: Oletuksena kiintolevyn koko on 127 GB, levyn koko OSTicketille voi olla esim 20 GB.

## Vaihe 6

![image](https://github.com/user-attachments/assets/79f74d8b-f5f5-4964-8fa8-69184c4ac360)

Lopuksi määritellään, mistä virtuaalikoneen käyttöjärjestelmän asennusmedia löytyy. Usein on järkevää valita myöhemmin tapahtuva asennus (1). Asennuksen voi tehdä myös oikealta DVD-asemalta tai ISO-tiedostosta (2), levykkeeltä (3) tai verkon asennuspalvelimelta (4).

## Vaihe 7

Dokumentaatio

```

Name: HelpDesk2
Generation: Generation 2
Memory: 4096 MB
Network: NatSwitch
Hard Disk: D:\Hyper-V\HelpDesk2.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed from M:\lnx\Debian\debian-12.7.0-amd64-netinst.iso

```
# Asetusten korjaaminen

![image](https://github.com/user-attachments/assets/3fd3b4cc-0741-4964-b60c-1b3766fb4351)

![image](https://github.com/user-attachments/assets/b234e044-bc7a-49cb-b6f5-7276421a2d05)

![image](https://github.com/user-attachments/assets/fd662b09-2dee-4d7e-ac52-db8dc2fa5792)

> :warning: DVD-asema ei toimi, jos asennusmedia lisätään jälkikäteen. Valitse siis asennusmedian sijainti luontivaiheessa.








