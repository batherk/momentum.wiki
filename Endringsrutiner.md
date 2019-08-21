**Behandling av nye krav**

Alle planer og rutiner blir diskutert og fastsatt sammen med produkteier. 

Nye krav kan enten sendes inn til produkteier eller legges inn som issues i GitLab. Disse vil bli vurdert etter relevanse, tidsbruk og hvor mye de vil gagne brukerne. Dersom det kommer høyt på prioriteringslista til produkteier vil det bli tatt tak i. 

**Endringer i koden av eksterne utviklere**

Forslag til endringer i koden skal bli sendt inn til produkteier. Hvis det går igjennom kontrollen beskrevet i forrige avsnitt, kan utvikleren sende repoet sitt og en av kjerneutviklerne kan jobbe med å integrere det i den eksisterende kodebasen. Som ekstern utvikler vil du selvfølgelig bli kreditert dersom koden din blir brukt. 

**Releaseprosessen**

Releaseprosessen er satt opp slik at tester blir utført tester på gitlab når dev eller master blir oppdatert (Continuous Integration, CI). Det er derimot ikke satt opp automatisk release (Continuous Deployment, CD). Dette ser vi for oss at skal komme i nær fremtid. 


**Tredjepartskodebaser**

Vi har brukt: 

*  [Ant Design](https://ant.design)
*  [React](https://reactjs.org/)
*  [Django](https://www.djangoproject.com/)
*  [Django REST](https://www.django-rest-framework.org/)

Oppdatering av tredjepartskodebaser vil bare bli gjort ved store utgivelser. Dette er for å forhindre for mye tid på å vedlikehold, når det egentlig ikke har reell påvirkning på vårt produkt. 


