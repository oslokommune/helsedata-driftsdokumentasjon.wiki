![export-team-legevaktmottak-diagram-2](https://github.com/user-attachments/assets/aadbbf42-8f49-4645-ae63-4a0b2bb7935d)

# Selvregistrering
Brukes av pasienter som enten har ringt LVS og fått avtale eller som er dropin. Pasienten kan registrere og identifisere seg med bank-id via id-porten.
# Pasientoversikt
Snakker med PasInfo og Layn og sørger for at avtaler og kølapper matcher. Det vil si at hvis en avtale blir flyttet fra en avtalebok til en annen vil pasientoversikt flytte kølappen til tilsvarende kø i layn. Pasientoversikt kjører i sikker sone.
# Innsjekk
Dette er en begrenset proxy for pasientoversikt slik at vi kan ta imot inkommende trafikk fra layn. Dette gjelder avtaler som pasienter har fått og møter opp på legevakten for.