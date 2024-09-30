# Welcome to the malin-wiki-test wiki!

## Arkitekturskiss


````mermaid
flowchart TB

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