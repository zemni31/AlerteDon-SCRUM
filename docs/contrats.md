# Contrats partagés : AlerteDon

Ce document décrit les entités, les statuts et les routes que les membres de l'équipe utilisent en commun. Il est dérivé du TP1 (modèle du domaine, cas d'utilisation, routes) et du README du dépôt.

> **À vérifier** : les noms de champs marqués d'un astérisque (*) doivent être confirmés dans `app/domain/` avant validation. Si le code diffère, c'est le code qui fait foi et ce document est corrigé.

## 1. Responsables des entités

| Entité | Responsable | Utilisée par |
|---|---|---|
| Centre | Membre 2 | UC2, UC5 |
| Donneur | Membre 2 | UC1, UC3, UC5 |
| Besoin | Membre 2 | UC2, UC3, UC5, UC6 |
| Alerte | Membre 1 | UC3, UC4, UC6 |
| Don | Membre 3 | UC5, UC6 |

Une modification d'entité se valide avec son responsable avant d'être faite, car elle peut casser le travail des autres UC.

## 2. Entités

### Centre
- `id`
- `nom`*
- `ville`*

### Donneur
- `id`
- `groupe_sanguin` : A+, A-, B+, B-, AB+, AB-, O+ ou O-
- `zone` : coordonnées utilisées pour le calcul de distance (latitude, longitude)*
- `date_dernier_don` : date du dernier don, ou vide si aucun don ; mise à jour par UC5 (`POST /dons`)
- `canal_prefere` : e-mail, SMS ou push
- `telephone`* ou `email`* : coordonnées de contact (le contact unique sert aussi à la contrainte « contact déjà inscrit → 409 »)
- `actif`* : un donneur inactif n'est jamais ciblé

### Besoin
- `id`
- `centre_id`
- `groupe_sanguin` : groupe demandé (même format que Donneur)
- `quantite` : entier entre 1 et 50 (contrôle UC2)
- `echeance` : date limite ; une échéance passée est refusée (422)
- `statut` : `OUVERT` ou `CLOTURE`

### Alerte
- `id`
- `besoin_id`
- `donneur_id`
- `statut` : `ENVOYEE` ou `ECHEC`
- `tentatives` : entier, 3 au maximum (`ALERTEDON_MAX_TENTATIVES`)
- `envoyee_le` : date et heure de l'envoi
- `reponse`* : `ACCEPTEE`, `DECLINEE` ou vide
- `creneau`* : date et heure proposées par le donneur, requis pour une acceptation (UC4)

Contrainte d'unicité sur `(besoin_id, donneur_id)` : elle garantit l'idempotence de UC3.

### Don
- `id`
- `donneur_id`
- `besoin_id`
- `date_don`
- `quantite`*

## 3. Règles partagées

| Règle | Valeur | Configuration |
|---|---|---|
| Compatibilité ABO/Rh | Table COMPATIBILITE (ex. un besoin A+ accepte O-, O+, A-, A+) | code |
| Zone | Distance haversine entre donneur et centre ≤ rayon | `ALERTEDON_RAYON_KM` (30 par défaut) |
| Éligibilité | Délai depuis `date_dernier_don` ≥ délai minimal | `ALERTEDON_DELAI_DON_JOURS` (56 par défaut) |
| Anti-relance | Un donneur alerté pour un autre besoin depuis moins de N jours est écarté | `ALERTEDON_DELAI_RELANCE_JOURS` (7 par défaut) |
| Tentatives | Nombre maximal d'envois par alerte | `ALERTEDON_MAX_TENTATIVES` (3 par défaut) |

## 4. Routes et codes HTTP

| UC | Route | Entrée principale | Codes d'erreur |
|---|---|---|---|
| UC1 | `POST /donneurs` | groupe, zone, date du dernier don, canal | 422 (validation), 409 (contact déjà inscrit) |
| UC2 | `POST /besoins` | groupe, quantité, centre, échéance | 404 (centre inconnu), 422 (quantité hors 1..50 ou échéance passée) |
| UC3 | `POST /besoins/{id}/alertes` | identifiant du besoin | 404 (besoin inconnu), 409 (besoin clôturé) |
| UC3 | `POST /besoins/{id}/alertes/relance` | identifiant du besoin | 404 |
| UC3 | `GET /besoins/{id}/alertes` | identifiant du besoin | 404 |
| UC4 | `POST /alertes/{id}/reponse` | acceptation (avec créneau) ou refus | 422 (créneau absent ou après l'échéance), 409 (déjà répondue ou besoin couvert) |
| UC4 | `GET /donneurs/{id}/alertes` | identifiant du donneur | 404 |
| UC5 | `POST /dons` | donneur, besoin, date | 422 (délai non respecté, date future, groupe incompatible), 409 (besoin clôturé) |
| UC6 | `GET /suivi/besoins` | filtre optionnel par statut | — |
| UC6 | `GET /suivi/besoins/{id}` | identifiant du besoin | 404 |

## 5. Indicateurs de suivi (UC6)

- Nombre d'alertes envoyées pour le besoin
- Nombre de réponses positives et de refus
- Nombre de dons enregistrés
- Taux de réponse = réponses positives ÷ alertes envoyées (0 si aucune alerte)
- Progression = quantité collectée ÷ quantité demandée

## 6. Historique

| Version | Date | Auteur | Modification |
|---|---|---|---|
| 1 | 8 décembre 2026 | Équipe | Création, dérivée du TP1 et du README |
