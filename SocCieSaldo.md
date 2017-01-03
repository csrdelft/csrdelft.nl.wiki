Deze pagina beschrijft de huidige opbouw van het SocCie saldo.

# Database

In de database kent het SocCie saldo de volgende tabellen:

* socciebestelling
* socciebestellinginhoud
* socciegrootboektype
* soccieklanten
* soccielog
* soccieprijs
* soccieproduct

## socciebestelling
Deze tabel bevat alle bestellingen met moment en prijs en of deze verwijderd is.

## socciebestellinginhoud
Deze tabel linkt meerdere producten aan een bestelling, hier wordt ook een aantal aangegeven.

## socciegrootboektype
Deze tabel bevat verschillende categorieën die een product kan hebben

## soccieklanten
Deze tabel linkt een soccie klant-id aan een stek uid, hier staat ook het huidige saldo van een persoon in en een eventuele bijnaam.

## soccielog
In deze tabel staan alle transacties die ooit gedaan zijn. Met datum, tijd en wat er gebeurt is. Op dit moment wordt er alleen maar naar deze tabel geschreven.

## soccieprijs
Deze tabel bevat de prijs van een product op basis van tijd. Op deze manier is het mogelijk om de prijs van een product aan te passen en voorgaande bestellingen nog steeds te laten kloppen.

## soccieproduct
Deze tabel bevat alle producten die verkocht kunnen worden, ze hebben een beschrijving, categorie en een status (zichtbaar/onzichtbaar)