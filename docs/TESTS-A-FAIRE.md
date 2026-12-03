# Tests à faire (Kévin)

Mis à jour le 3 décembre 2026. Claude a vérifié tout ce qui pouvait l'être sans toi (voir en bas). Il ne te reste que ce qui demande ton accès au serveur, ta boîte mail ou ton téléphone.

## À faire par toi

### 1. Déployer (2 minutes, indispensable)

```bash
cd ~/sites/konclav.ch
git checkout package-lock.json
git pull origin claude/modest-newton-5FRWm
git --no-pager log --oneline -1
npm install && npm run build
```

- [ ] La dernière ligne affiche `swap-dist : nouveau build en ligne`. Pas de redémarrage.
- [ ] Ouvrir konclav.ch en navigation privée : la page s'affiche normalement (coup d'œil de 10 secondes).

### 2. Une vraie ouverture d'association (5 minutes, quand tu as le temps)

C'est le seul test qui demande ta boîte mail et ton téléphone.

- [ ] Sur konclav.ch, « S'inscrire » : demande TEST avec un petit PDF.
- [ ] Cockpit → Inscriptions → la demande → « Passer en vérification » → « Ouvrir l'association », avec **une de tes adresses e-mail secondaires** comme premier admin.
- [ ] L'invitation de l'app arrive sur cette adresse. Dans l'app, « Mot de passe oublié ? », puis le code reçu : la connexion fonctionne.
- [ ] Ensuite, demander à la session de l'app de supprimer l'association TEST, et à Claude de supprimer la demande TEST.

## Décisions à prendre (pas des tests)

- [ ] **Passer Supabase en offre Pro (environ 25 USD par mois).** L'offre gratuite actuelle ne fait aucune sauvegarde automatique de la base. Pro = une sauvegarde par jour, gardée 7 jours. Ensuite, demander à Claude de remettre la mention des sauvegardes sur le site et dans le contrat de sous-traitance.
- [ ] **Activer la 2FA du cockpit** (bouton « 2FA »). Le compte contact@konclav.ch n'en a pas, alors qu'il peut ouvrir des associations et voir toute la facturation. Le bug qui bloquait la connexion avec code est corrigé depuis le 4 novembre. Téléphone perdu = supprimer le facteur dans Supabase (Authentication → Users).
- [ ] Adresse personnelle encore publiée sur les pages légales : la garder, ou prendre une adresse de domiciliation.
- [ ] PLR Sion : repasser l'abonnement à 39 CHF par mois avant le 10 février 2027.

## Déjà vérifié par Claude (3 décembre 2026)

**Base de données de production.** Chaque scénario a tourné dans une transaction annulée à la fin ; contrôle après coup : aucune trace laissée.

- **Ouverture d'une association**, avec la vraie fonction de l'app (`provision_organization`) et la même demande que le cockpit :
  - l'association est créée avec son vocabulaire (« Registre » pour la musique), sa couleur, son e-mail de contact, ses 4 dossiers et ses 3 catégories de cotisation ;
  - le rejeu avec la référence de la demande renvoie la même association et le bon premier admin, y compris le rejeu « référence seule » qu'utilise « Renvoyer l'invitation » ;
  - nom déjà pris, couleur invalide et session qui n'est pas la tienne sont refusés, avec un message clair.
- **Statuts privés** : visibles avec ta session uniquement ; invisibles pour un autre compte et pour un visiteur anonyme.
- **Demandes** : le cockpit peut modifier les colonnes prévues (statut, raison du refus, statuts supprimés, ouverture), mais pas l'e-mail du demandeur. Un autre compte ne voit ni ne modifie aucune demande.
- **Après l'ouverture** : la création de la fiche client et la programmation des e-mails d'accueil sont autorisées pour le cockpit.
- **Espace client** :
  - accès pour le comité (PLR Sion, Mystéria, Asso Démo) et pour un admin hors comité (FC Pré-Vert) ;
  - refus pour un simple membre et pour le compte de support.
- **Code des fonctions de l'app** relu (`provision_organization`, `provision-first-admin`) : conforme à ce que le cockpit envoie et lit.

**Site.** Ces contrôles ont été faits sur la copie identique à ce qui sera déployé, à 1280 px et 390 px. **83 contrôles, 0 échec.** La section « Site public » de l'ancienne liste est donc couverte. Sur les 7 pages publiques et légales :

- page servie, sans tiret cadratin, sans débordement horizontal, 0 violation de sécurité, 0 erreur ;
- titres « … | Konclav » ;
- Sécurité : « Journal d'audit », plus de sauvegardes promises, 2FA « peut être activée » ;
- /tarifs : simulateur « Valeur de départ », Sur mesure « Facturation annuelle possible », export de données, FAQ (essai compté dès l'ouverture, forfait réductible sous 10 membres) ;
- conditions et sous-traitance datées du 3 décembre 2026 ;
- page 404 ;
- image de partage.

**Formulaire.** Déjà testé en réel par toi le 29 novembre (envoi, e-mail, statuts, refus), puis contrôlé avec envoi simulé après la relecture des textes. Il n'a pas changé depuis.
