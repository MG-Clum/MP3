# Gestion d'un parking

Programme Python qui gère un parking de 5 niveaux avec 80 places par niveau.
Les places sont numérotées de 1 à 480 (le chiffre des centaines est le niveau).

## Voiture

Contient l'immatriculation, la marque, le propriétaire et si il est abonné ou non.

## Parking

- `abonner` / `annuler_abonnement` : abonner une voiture ou annuler son abonnement
- `affecter_place` : garer une voiture sur une place
- `liberer_place` : libérer une place
- `occupant_place` : savoir si une place est libre ou quelle voiture l'occupe
- `places_abonnes_occupees` : places d'abonnés occupées par d'autres voitures
- `nombre_places_libres` : nombre de places libres sans les places d'abonnés
- `afficher_niveau` : afficher un niveau en texte
