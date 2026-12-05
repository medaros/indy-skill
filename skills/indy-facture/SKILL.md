---
name: indy-facture
description: Créer et remplir une facture dans Indy (app.indy.fr, logiciel de facturation et de comptabilité pour indépendants) via un navigateur piloté par Claude. À utiliser quand l'utilisateur veut saisir une facture dans Indy, ajouter des lignes (items), choisir un client ou enregistrer un brouillon. La facture est enregistrée en BROUILLON uniquement et n'est jamais validée.
---

# Indy : remplir une facture (brouillon uniquement)

Ce skill explique comment créer une facture dans **Indy** (app.indy.fr) avec un navigateur piloté par Claude : le navigateur intégré de l'app Claude (`mcp__Claude_Browser__*`) ou Claude in Chrome (`mcp__claude-in-chrome__*`).

Il couvre uniquement la **saisie**. Les règles propres à un client (format des lignes, grille de prix…) vont dans un skill séparé, qui peut s'appuyer sur celui-ci.

---

## ⛔ Règles de sécurité

1. **Ne jamais valider la facture.** Une facture validée dans Indy reçoit un numéro définitif et ne peut plus être modifiée. Claude enregistre **en brouillon** seulement ; l'utilisateur relit et valide lui-même.
   - Ne jamais cliquer sur « Valider la facture », « Finaliser », « Émettre », « Envoyer », ni sur un téléchargement en version définitive.
   - Le bouton principal en bas du formulaire devient « Valider la facture » dès qu'on quitte l'onglet Général. Ne jamais l'utiliser pour changer d'onglet : passer par les onglets en haut.
   - En cas de doute sur un bouton, s'arrêter et demander.
2. **L'utilisateur se connecte lui-même.** Claude ne tape jamais d'identifiant, de mot de passe ni de code. Si Indy affiche `/connexion`, demander à l'utilisateur de se connecter, puis reprendre.
3. **Ne rien supprimer** dans le catalogue de produits et services, ni dans la liste des clients.
4. Ne pas cocher « Enregistrer l'item pour vos prochains documents », sauf demande explicite.

---

## Déroulé

1. **Rassembler les données** : client (tel qu'il existe dans Indy), titre, et pour chaque ligne : nom, nature, description, prix unitaire HT, quantité, TVA.
2. **Présenter un tableau de contrôle** à l'utilisateur (une ligne par item, avec le total HT) et attendre sa validation. Signaler les doutes plutôt que deviner.
3. **Ouvrir Indy** et créer la facture en suivant [reference/formulaire.md](reference/formulaire.md) : client, titre, puis un item par ligne.
4. **Contrôler** par JavaScript : somme des prix, nature, quantité, TVA, mode HT, case d'enregistrement décochée, délai de paiement.
5. **Enregistrer en brouillon** : Fermer → « Enregistrer comme brouillon ». Vérifier que la facture apparaît dans les brouillons.
6. **Rendre compte** : total HT et TTC, nombre de lignes, corrections éventuelles. Rappeler que la facture n'est pas validée.

---

## Structure du formulaire Indy

Facturation → Factures de ventes → Nouveau (ou directement `https://app.indy.fr/facturation/factures/creer-une-facture`). Trois onglets :

| Onglet | Champ | Remarque |
|---|---|---|
| **Général** | Client | recherche par nom dans une liste |
| | Titre (optionnel) | texte libre |
| | Texte d'introduction | optionnel |
| **Items** | Nom de l'item | une liste de suggestions du catalogue s'ouvre pendant la frappe |
| | Nature | liste déroulante obligatoire (ex. « Prestation de service ») |
| | Description | éditeur de texte riche : Entrée = nouvelle ligne, Ctrl+B = gras |
| | Prix unitaire, mode de saisie (HT/TTC), Quantité, Unité, TVA | |
| | « Enregistrer l'item pour vos prochains documents » | case à cocher |
| **Paiement** | Délai de paiement, coordonnées bancaires | souvent préremplis depuis les paramètres du compte |

Le bouton « Ajouter un item » crée un nouveau bloc. Indy refuse d'en ajouter un tant que la **Nature** du précédent est vide, sans afficher d'erreur.

---

## Pièges

- **Entrée dans un champ simple** (nom, prix…) peut soumettre le formulaire. Ne l'utiliser que dans la Description.
- **Échap après avoir tapé un nom d'item** : sinon la liste de suggestions recouvre le champ Nature, et un clic mal placé sélectionne un item du catalogue (qui écrase les champs).
- La liste de suggestions contient une **corbeille** qui supprime l'item du catalogue. Ne jamais cliquer dessus.
- Un `.click()` JavaScript n'ouvre pas la liste Nature : il faut simuler les événements pointer (voir `__open` dans la référence).
- Les captures d'écran peuvent être en retard sur l'état réel : vérifier les valeurs par JavaScript ou avec un zoom.
- La session Indy expire assez vite : en cas de redirection vers `/connexion`, demander une reconnexion. Le brouillon en cours peut être perdu s'il n'a pas été enregistré.

---

## Avertissement

Projet indépendant, sans lien avec Indy. L'interface d'Indy peut changer : si un sélecteur ou un index ne correspond plus, le revérifier avant de continuer.
