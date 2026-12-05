# indy-skill

Un skill [Claude Code](https://claude.com/claude-code) pour remplir des factures dans **[Indy](https://www.indy.fr)** (app.indy.fr) avec un navigateur piloté par Claude.

Claude crée la facture, choisit le client, ajoute les lignes (nom, nature, description, prix, TVA) et **l'enregistre en brouillon**. Il ne la valide jamais : la validation reste à faire par vous, parce qu'une facture validée dans Indy ne peut plus être modifiée.

## Ce que fait le skill

- Présente d'abord un tableau de contrôle des lignes et attend votre accord.
- Remplit le formulaire de création de facture d'Indy, item par item.
- Vérifie par JavaScript les montants et les champs avant d'enregistrer.
- Enregistre en brouillon (Fermer → « Enregistrer comme brouillon »).

Ce que le skill ne fait **pas** :

- valider, émettre ou envoyer une facture ;
- saisir vos identifiants : vous vous connectez vous-même à Indy ;
- supprimer quoi que ce soit dans le catalogue ou les clients.

## Prérequis

- Claude Code, par exemple dans l'onglet **Code** de l'application de bureau Claude, qui inclut un navigateur intégré. L'extension Claude in Chrome fonctionne aussi.
- Un compte Indy.

## Installation

Copier le dossier `skills/indy-facture` dans votre dossier de skills personnels :

- Windows : `%USERPROFILE%\.claude\skills\indy-facture`
- macOS / Linux : `~/.claude/skills/indy-facture`

Par exemple :

```bash
git clone https://github.com/medaros/indy-skill.git
cp -r indy-skill/skills/indy-facture ~/.claude/skills/
```

```powershell
git clone https://github.com/medaros/indy-skill.git
Copy-Item -Recurse indy-skill\skills\indy-facture "$env:USERPROFILE\.claude\skills\"
```

Le skill est chargé automatiquement dans les nouvelles sessions.

## Utilisation

Demandez simplement à Claude de créer une facture dans Indy, en donnant le client et les lignes :

> Crée une facture Indy pour le client « Exemple SARL », titre « Prestations de mars », avec 2 lignes : « Audit » 500 € HT et « Formation » 300 € HT, TVA 20 %.

Vous pouvez aussi l'appeler avec `/indy-facture`.

### Règles propres à vos clients

Ce skill ne couvre que la **saisie dans Indy**. Si vous facturez toujours de la même façon (format des lignes, grille de prix, documents source…), créez un second skill personnel qui décrit ces règles et renvoie à `indy-facture` pour le remplissage.

## Structure

```
skills/indy-facture/
├── SKILL.md                 # règles de sécurité, déroulé, structure du formulaire, pièges
└── reference/
    └── formulaire.md        # helpers JavaScript et enchaînement des actions
```

## Limites

- L'interface d'Indy peut changer : les sélecteurs et les index de champs devront peut-être être mis à jour.
- La session Indy expire assez vite : Claude vous demandera de vous reconnecter si besoin.
- Relisez toujours le brouillon avant de le valider.

## Avertissement

Projet indépendant, sans lien avec Indy ni avec Anthropic. « Indy » est une marque de son propriétaire.

## Licence

[MIT](LICENSE)
