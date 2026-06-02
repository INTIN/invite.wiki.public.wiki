# Salto Space

## Oppsett av kommunikasjon mellom Invite og Salto Space

For at kommunikasjonen mellom Invite og Salto Space skal fungere, må Salto Space-serveren være tilgjengelig fra internett når oppsettet er fullført.

### Oppgaver som montør kan bistå med

#### Verifisere at SHIP-modulen er aktivert på Salto Space-serveren

* Logg inn via Salto Space-webgrensesnittet.
* Gå til **System → Systeminnstillinger → SHIP Server**.
* Dersom valget **SHIP Server** ikke finnes under Systeminnstillinger, må modulen bestilles fra Salto.

#### Aktivere HTTPS/TLS i ProAccess Space Configurator

For sikker kommunikasjon mellom Invite og Salto Space anbefales det å aktivere HTTPS/TLS.

* Åpne **ProAccess Space Configurator** på Salto Space-serveren.
* Velg fanen **Porter for service**.
* Kryss av for **Bruk HTTPS**.
* Dersom det ikke finnes et gyldig sertifikat i nedtrekkslisten:

  * Klikk på knappen **Selv-signert** for å opprette et sertifikat.
  * Velg det nye sertifikatet fra listen.
* Gå tilbake til **Egenskaper for Service**.
* Start tjenesten på nytt:

  * Klikk **Stop** og vent til tjenesten har stoppet.
  * Klikk deretter **Start**.

#### Åpne port 8100

* Åpne port **8100** i Windows-brannmuren på Salto Space-serveren.

### Oppgaver som må utføres av IT-leverandør

* Opprette et domenenavn eller en fast offentlig IP-adresse som Invite kan benytte for å nå Salto Space-serveren.
* Sørge for at Salto Space er tilgjengelig fra internett på port **8100**.
* Konfigurere eventuell NAT/portvideresending og nødvendige brannmurregler.
* Dersom IP-filtrering eller brannmurregler benyttes, må følgende IP-adresser hvitelistes:

  * 52.51.108.115 (AWS Irland)
  * 54.217.126.11 (AWS Irland)
  * 18.200.112.98 (AWS Irland)
  * 62.50.172.213 (Invite-kontoret)

### Informasjon som må sendes til Invite

Når oppsettet er fullført, trenger vi følgende informasjon:

* Domenenavn eller offentlig IP-adresse for Salto Space-serveren.
* En bruker i Salto Space med tilgang til webgrensesnittet, slik at Invite kan logge inn ved behov.

### Viktig før informasjon sendes til Invite

Før oppsettet meldes ferdig til Invite, må kunden eller IT-leverandøren verifisere at Salto Space er tilgjengelig fra internett via det oppgitte domenenavnet eller den offentlige IP-adressen. Dette bidrar til å unngå forsinkelser som følge av ufullstendige oppsett.

En enkel måte å teste dette på er å koble mobilen fra Wi-Fi og åpne domenenavnet eller den offentlige IP-adressen i nettleseren. Dersom innloggingssiden til Salto Space vises, er tjenesten tilgjengelig fra internett.

### Opprette bruker til Invite i Salto Space

Opprett en egen bruker til Invite i Salto Space med nødvendige rettigheter for support og integrasjon.

Det er viktig at brukeren konfigureres slik at passord må endres ved første innlogging.

For å legge til en ny operatør:

* Gå til **System → Operatører**.
* Klikk **Legg til** nederst i høyre hjørne.
* Fyll ut nødvendige felter.
* Kryss av for **Endre passord ved neste innlogging**.
* Send brukernavn og passord til Invite.
