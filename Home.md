# Welcome to the malin-wiki-test wiki!

## Arkitekturskiss


````mermaid
flowchart LR

subgraph ErikOlsson[Erik Olsson]
Notifieringstjänst & PublikWebb[Publik Webb] & Databas[(Databas)] --> RestApi[Rest API]
Rapporteringstjänsten
PublikWebb --> CDN
CDN --> Bildlagring[/Bildlagring/]
end

subgraph Vitec
VitecExpress[Vitec Express] & VitecConnect[Vitec Connect] ---> Notifieringstrigger[(Notifieringstrigger)]
end

Notifieringstrigger --> Notifieringstjänst
Rapporteringstjänsten --> VitecConnect
Bildlagring <--> VitecConnect
RestApi --> Rule
PublikWebb --> GTM[Google Tag Manager]
PublikWebb --> Movesta
PublikWebb --> HittaMaklare
````

## Flöde uppdaterat objekt
````mermaid
flowchart LR
subgraph VitecExpress[Vitec Express]
UppdateringObjekt(Objekt uppdateras) --> TriggaNotifiering(Notifikation triggas)
end

subgraph NotifieringsApi[Notifierings API]
TaEmotNotifiering(Ta emot och spara notifiering i en kö) --> SparaDatabas[(Databas)]
end

subgraph Notifieringsworker
HamtaNotifiering(Hämta notifiering från kö) --> Uppdatera{Uppdatera}
Mappa(Mappa till rätt format)
end

subgraph VitecConnect[Vitec Connect]
HamtaObjekt(Hämta objektet)
end

subgraph EORestApi[EO Rest API]
UppdateraObjekt(Uppdatera objekt)
TaBortObjekt(Ta bort objekt)
end

TriggaNotifiering --> TaEmotNotifiering
SparaDatabas --> HamtaNotifiering
Uppdatera -- NEJ --> TaBortObjekt
Uppdatera -- JA --> HamtaObjekt
HamtaObjekt --> Mappa
Mappa --> UppdateraObjekt
````