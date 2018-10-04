# TODO
do this

## Oversikt
For å bestemme om det er et objekt innen kameraets syn, og om det beveger seg, er en prosess i flere steg. Aller først vil vi finne ut om det er et objekt i bildet. Dette gjøres ved bruk av filtre på bildedataen for å fjerne mye unødvendig informasjon - vi bryr oss ikke om teksturen, fargen etc. på objektet så lenge vi lett kan se at det er et distinkt objekt. Dette hindrer sjansen for at resten av programmet anser objektet som flere små deler, istedet for en helhet.

### TODO
forklar hva som skjer etter at vi har funnet objekter

## Bildebehandling
### TODO
Forklar openCV, hvilke filtre som brukes og hvordan de virker.
Trekk inn at de er egnet til å kjøres på FPGA?

## Vurdering av objekter
### TODO
forklar hvordan vi bestemmer oss for hvilket objekt vi ser på (heuristikker), pros & cons ved hvert valg. Når vi har et objekt, hvordan bestemmer vi oss for at det beveger seg? (Areal, sammenlikne med forrige bilde)