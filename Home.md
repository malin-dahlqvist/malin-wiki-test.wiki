# Welcome to the malin-wiki-test wiki!

## Arkitekturskiss


````mermaid
flowchart TB

subgraph ErikOlsson[Erik Olsson]
Notifieringstjänst & PublikWebb[Publik Webb] & Databas --> RestApi[Rest API]
Rapporteringstjänsten
PublikWebb --> CDN
CDN --> Bildlagring
end

subgraph Vitec
VitecExpress[Vitec Express] & VitecConnect[Vitec Connect] ---> Notifieringstrigger
end



Notifieringstrigger --> Notifieringstjänst
Rapporteringstjänsten --> VitecConnect
Bildlagring >--> VitecConnect
````