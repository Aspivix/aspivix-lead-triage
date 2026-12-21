---
name: aspivix-lead-triage
description: Use when a new lead arrives in the Aspivix Odoo (crm.lead, website or manual entry) and must be qualified, checked for duplicates, enriched or converted to an opportunity, including spam, phishing, advertising, customer support requests, job applications, or commercial opportunities
---

# aspivix-lead-triage

## Vue d'ensemble

Qualifier un lead entrant dans l'Odoo d'Aspivix, l'enrichir avec des informations publiques, puis proposer ou exécuter sa conversion en opportunité. Ce skill prépare le travail des commerciaux : il ne contacte personne.

Deux règles structurent tout le skill :

1. **Rien ne part vers l'extérieur.** Aucun mail, aucune notification, aucun abonné ajouté, aucune réponse au prospect. Les modèles de mail présents sur `crm.lead` (« Cold Outreach », « #1 US… », etc.) ne sont jamais envoyés par ce skill.
2. **Lecture et proposition par défaut.** Une écriture (conversion, création de contact, note, archivage) n'est faite que sur accord explicite de l'utilisateur, pour le lead concerné.

## Prérequis

- Un connecteur vers l'Odoo Aspivix est actif dans l'application. Le skill utilise les outils qu'il expose pour lire et écrire sur les enregistrements.
- Les noms exacts des outils sont ceux exposés par le connecteur. Les opérations attendues sont listées ci-dessous ; si un outil manque, le signaler et s'arrêter.

## Opérations attendues

| Besoin | Opération Odoo |
|---|---|
| Lire un lead | lecture de `crm.lead` : `name`, `type`, `stage_id`, `partner_id`, `email_from`, `contact_name`, `partner_name`, `phone`, `country_id`, `company_id`, `team_id`, `user_id`, `description`, `medium_id`, `create_date` |
| Abonnés et messages liés | lecture de `mail.followers` et `mail.message` sur le lead |
| Doublons | recherche sur `crm.lead` (e-mail, domaine, `partner_name`) et sur `res.partner` (e-mail, nom d'entreprise, téléphone) |
| Automatisations | lecture de `base.automation` : vérifier qu'aucune action n'envoie de mail sur `crm.lead` |
| Note interne | écriture d'un message de type note (`mail.mt_note`), jamais un commentaire ni un message à un destinataire |
| Conversion | assistant `crm.lead2opportunity.partner` (sur accord uniquement) |

## Procédure

1. **Lire le lead** et ses messages, puis vérifier les abonnés et les mails liés. Un abonné externe (sans utilisateur Odoo) est signalé, jamais retiré sans accord.
2. **Chercher les doublons** : e-mail, domaine, nom d'entreprise, téléphone. Un doublon est signalé, jamais fusionné sans accord.
3. **Classer** selon le tableau ci-dessous.
4. **Enrichir**, seulement si le lead est classé opportunité :
   - identifier l'entreprise à partir du domaine e-mail ou de la signature ; un domaine générique (gmail, yahoo, etc.) impose de chercher par nom et ville ;
   - rechercher le site officiel, l'activité, la localisation, la taille, la spécialité (gynécologie, obstétrique, distribution médicale) ;
   - vérifier que le site trouvé correspond au téléphone ou à l'adresse du lead avant de l'affirmer ;
   - garder l'URL et la date de consultation de chaque source ;
   - au plus 3 recherches et 2 pages lues par lead.
5. **Vérifier les effets de bord** : aucune automatisation ne doit envoyer de mail au moment de la conversion.
6. **Proposer ou convertir** :
   - proposition : opportunité, contact à créer (personne, entreprise, e-mail, téléphone, pays), commercial et équipe à conserver ;
   - conversion (sur accord uniquement) : assistant de conversion, puis relecture du lead.
7. **Noter** dans le chatter : une note interne de 5 à 10 lignes (décisions, sources, doublons), en HTML. Ne jamais mentionner d'outil d'IA.
8. **Rendre compte** : tableau des leads traités, classement, actions faites ou proposées, sources.

## Classement

| Catégorie | Critères | Action |
|---|---|---|
| Opportunité | intention d'achat, de distribution ou de partenariat ; établissement ou professionnel identifiable | enrichir, proposer la conversion |
| Spam ou publicité | prestataire, SEO, logiciel, message sans lien avec le produit | proposer l'archivage, sur accord |
| Hameçonnage | faux e-mail de signature ou de facturation, expéditeur technique, lien de redirection vers un domaine sans rapport | proposer l'archivage, signaler à l'IT, ne jamais ouvrir le lien |
| Support utilisateur | utilisateur du produit qui signale un problème ou demande de l'aide | ne pas convertir, signaler |
| Candidature | demande d'emploi, stage, envoi de CV | ne pas convertir, signaler |
| Déjà traité | contact existant et lead déjà assigné à un commercial avec un échange en cours | ne pas convertir, noter l'état et proposer le suivi au commercial |
| Doute | informations insuffisantes | signaler, sans enrichissement lourd |

## Pièges observés

- Le formulaire web produit un texte type (« Other Information… Purpose : I want to buy ») : ce bloc ne prouve rien, c'est le message libre qui compte.
- Le domaine e-mail ne mène pas toujours au site de l'établissement : vérifier par téléphone ou adresse.
- Un contact peut exister sous un autre nom d'entreprise : chercher aussi par e-mail et par téléphone.
- Un lead « No Subject » peut être un courriel automatique : lire le corps avant de classer.
- Un lead déjà assigné à un commercial ne doit pas être réassigné sans raison.

## Limites

- Pas de mail, pas d'abonné, pas de message au prospect.
- Pas de suppression ni d'archivage sans accord.
- Pas de fusion de contacts sans accord.
- Pas d'écriture directe en base : uniquement les outils exposés par le connecteur.
- Les informations trouvées sur le web restent à vérifier par le commercial ; un doute est écrit tel quel.
- Un lead d'une autre société que celles de l'Aspivix n'est traité que sur accord.
