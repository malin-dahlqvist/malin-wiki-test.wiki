# Welcome to the malin-wiki-test wiki!

## Arkitekturskiss


````mermaid
flowchart TB
subgraph Vitec
VitecExpress[Vitec Express] & VitecConnect[Vitec Connect] ---> Notifieringstrigger
end

subgraph ErikOlsson[Erik Olsson]
Notifieringstjänst & PublikWebb[Publik Webb] & Databas --> RestApi[Rest API]
Rapporteringstjänsten
end

Notifieringstrigger --> Notifieringstjänst
Rapporteringstjänsten --> VitecConnect
````