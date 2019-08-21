**Apps**

Vanlig Django-standard går ut på at prosjektet blir delt opp i app'er som inneholder ulike deler av funksjonaliteten. 
Siden prosjektet ikke var så stort og lite av funksjonaliteten var uavhengig, valgte vi å bruke bare én app, kalt *api*.

**Mappestruktur**

All kode som tilhører tjenersiden ligger i mappen *backend*. Her ligger mappen *api*. 

Under *api* ligger det mapper som inneholder ulike typer av klasser. 
*  *models* - inneholder entitetsklassene
*  *serializers* inneholder klassene som bestemmer hva slags informasjon som skal sendes til tjenersiden
*  *views* - inneholder klassene som håndterer logikk om hva som skal gjøres på de ulike endepunktene

I tillegg ligger urls.py her som bestemmer hvilke endepunkt som hører til de forskjellige views-klassene. 

![momentum_mappestruktur](uploads/0f693cc9f95c9e344c2bdb7ce3afbc13/momentum_mappestruktur.PNG)

**Eksempel på innhold i mappe**

Her er et eksempel på hvordan de ulike filene ligger inne i en mappe. Disse filene inneholder hver sin entitetsklasse. 

![momentum_models_mappe](uploads/d5dad10216b76f6c74f5bc37d7069148/momentum_models_mappe.PNG)

**Eksempel på kode**

Her er et eksempel på hvordan koden er skrevet i Company-klassen. 

![momentum_models_kode](uploads/1bc271d42e477aa7b20bd69d51c0a1be/momentum_models_kode.PNG)

**Kodestandard**

I dette prosjektet blir det brukt PEP8-standard for Python-kode. 

Les mer om det her: https://www.python.org/dev/peps/pep-0008/
