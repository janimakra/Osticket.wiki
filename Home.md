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

![image](https://github.com/user-attachments/assets/c2ecfcf6-8244-46de-a475-6a2653fb84f7)

(1) Nimetään virtuaalikone (2) valitaan tallennus hakemisto (3) ja painetaan Next-painiketta. 

![image](https://github.com/user-attachments/assets/f207d237-1a27-40b8-970b-a45ef77dd1ad)

Nykyaikaiset käyttöjärjestelmät kannattaa määritellä 2. sukupolven virtuaalikoneiksi (**Generation 2**)

![image](https://github.com/user-attachments/assets/e129d44f-4316-4ad1-bd03-846067ec90fb)

Määritellään tarvittavan keskusmuistin minimimäärä ja mahdollistetaan dynaaminen muistin kasvatus. Tarkista aina asennettavan järjestelmän dokumentaatiosta minimivaatimukset tai suositukset.



