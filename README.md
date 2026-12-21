# aspivix-lead-triage

Plugin Aspivix : qualification des leads entrants dans l'Odoo Aspivix. Il classe chaque lead (opportunité, spam, hameçonnage, support, candidature, doublon, doute), cherche les doublons, enrichit les opportunités avec des informations publiques et propose la conversion en opportunité. Il n'envoie rien et ne contacte personne.

Version 0.1.0 : premier jet, à tester en lecture seule avant tout usage réel.

## Installation

Prérequis : un connecteur vers l'Odoo Aspivix est actif dans votre application.

1. Ouvrir Plugins, puis Ajouter, puis Ajouter une marketplace.
2. Choisir Ajouter depuis un dépôt, coller l'adresse du dépôt, puis cliquer sur Synchroniser.
3. Installer le plugin `aspivix-lead-triage`.
4. Ouvrir une nouvelle conversation et demander, par exemple : « Analyse le lead 8257 ».

Les libellés des menus peuvent varier selon les versions de l'application.

## Règles d'usage

- Lecture et proposition par défaut. Une écriture (conversion, note, archivage) n'est faite que sur accord.
- Aucun envoi de mail ni de message au prospect.
- Signaler toute donnée inattendue plutôt que de la corriger.

## Structure

```
.claude-plugin/plugin.json       métadonnées du plugin
.claude-plugin/marketplace.json  fichier de dépôt pour l'installation
skills/aspivix-lead-triage/SKILL.md  procédure et règles
```

## Évolutions prévues

- Outils de conversion et de note, après test sur un lead de test.
- Règles de dispatch par équipe, pays et type de lead.
- Critère de sortie vers un humain en cas de doute.
- Tests de comportement avant usage automatisé.
