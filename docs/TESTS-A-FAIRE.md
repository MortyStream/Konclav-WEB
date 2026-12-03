# Tests à faire (Kévin)

Liste mise à jour le 3 décembre 2026. À faire **après le déploiement**, en **navigation privée**. Cocher au fur et à mesure ; si un point coince, noter ce qui s'affiche (capture d'écran) et le transmettre à Claude.

## 0. Déployer

```bash
cd ~/sites/konclav.ch
git checkout package-lock.json
git pull origin claude/modest-newton-5FRWm
git --no-pager log --oneline -1
npm install && npm run build
```

- [ ] La dernière ligne affiche `swap-dist : nouveau build en ligne`. Pas de redémarrage nécessaire.

## 1. Site public (ordinateur, puis téléphone)

- [ ] Accueil : les textes se lisent bien, aucun tiret long « — », l'onglet du navigateur affiche « Konclav | … ».
- [ ] /tarifs :
  - le simulateur réagit aux curseurs et indique « Valeur de départ : 40 % » ;
  - la FAQ dit « 14 jours gratuits, comptés à partir de l'ouverture de votre espace » et propose de réduire le forfait pour moins de 10 membres ;
  - l'offre Sur mesure indique « Facturation annuelle possible ».
- [ ] Section Sécurité de l'accueil : 4 blocs, dont « Journal d'audit » (plus de promesse de sauvegardes).
- [ ] Une adresse inexistante (ex. konclav.ch/nimporte) affiche la page 404 du site.
- [ ] Pages légales : conditions et sous-traitance datées du 3 décembre 2026, confidentialité du 29 novembre 2026.
- [ ] Envoyer le lien konclav.ch à soi-même sur WhatsApp : l'aperçu montre la nouvelle image (sinon, réessayer plus tard, l'application garde l'ancienne en cache).

## 2. Formulaire « S'inscrire » (demande d'ouverture)

- [ ] Demande complète avec un petit PDF (nom d'asso « TEST… ») :
  - l'écran « Merci » s'affiche ;
  - l'e-mail « Demande d'ouverture — TEST… » arrive sur contact@.
- [ ] Erreurs bien expliquées :
  - fichier de plus de 10 Mo ;
  - fichier Word (.docx) ;
  - envoi sans statuts ;
  - envoi sans cocher la case des conditions.
- [ ] Sur iPhone : choisir une photo des statuts depuis la galerie (format HEIC). Elle est acceptée.

## 3. Cockpit : demandes et ouverture d'une association

- [ ] Inscriptions : la demande TEST apparaît en « Reçue ». « Voir les statuts » ouvre le fichier.
- [ ] « Passer en vérification » : elle passe en « En vérification ».
- [ ] Sur une **deuxième** demande TEST, « Refuser » :
  - la raison interne est enregistrée ;
  - les statuts sont supprimés (le bouton « Voir les statuts » disparaît).
- [ ] **Vraie ouverture** sur la première demande TEST, avec **une de tes adresses e-mail secondaires** comme premier admin. Dans le récapitulatif, vérifier le nom, le type, la fonction, la couleur, l'indemnité km et le tutoiement.
  - [ ] Le cockpit affiche que l'association est ouverte.
  - [ ] L'e-mail d'invitation de l'app arrive sur l'adresse secondaire.
  - [ ] Dans l'app, « Mot de passe oublié ? » avec cette adresse : le code arrive, le mot de passe se choisit, la connexion fonctionne.
  - [ ] Dans l'app, l'association a son type (vocabulaire), sa couleur et ses 4 dossiers (Statuts, Procès-verbaux, Comptes, Règlements).
  - [ ] Dans le cockpit, la demande est « Acceptée ». Une fiche client existe dans Facturation, et les e-mails d'accueil sont programmés (Aperçu, carte Onboarding).
- [ ] Recharger la page, puis « Renvoyer l'invitation » : l'e-mail repart à la même adresse secondaire.
- [ ] Assos → détail de l'association TEST : « Accès à l'espace client » liste le premier admin.
- [ ] Nettoyage :
  - demander à la session de l'app de supprimer l'association TEST et son compte ;
  - demander à Claude de supprimer les demandes TEST et leurs fichiers.

## 4. Espace client (/espace)

- [ ] Connexion avec le compte admin de l'association TEST (avant de la supprimer) : l'espace s'ouvre, même sans facture.
- [ ] Connexion avec un simple membre d'une association : « Accès non autorisé », avec le nouveau texte (comité et administrateurs).
- [ ] Assos → détail de PLR Sion : le compte de support n'apparaît pas dans « Accès à l'espace client ».

## 5. Cockpit : connexion avec 2FA

- [ ] Bouton « 2FA » : activer la double authentification avec une app (Google Authenticator, 1Password…).
- [ ] Se déconnecter, se reconnecter : le code à 6 chiffres est accepté. Ce bug est corrigé depuis le 4 novembre ; ce test le confirme.
- [ ] À savoir : téléphone perdu = supprimer le facteur dans le tableau de bord Supabase (Authentication → Users).

## 6. Décisions à prendre (pas des tests)

- [ ] **Passer Supabase en offre Pro (environ 25 USD par mois).** L'offre gratuite actuelle ne fait **aucune sauvegarde automatique** de la base, alors que de vrais clients y ont leurs données. Pro = sauvegarde quotidienne gardée 7 jours. Une fois fait, demander à Claude de remettre la mention des sauvegardes sur le site et dans le contrat de sous-traitance.
- [ ] Relire les 2 phrases légales changées le 3 décembre : conditions (essai compté à partir de l'ouverture de l'espace) et sous-traitance (annexe 2, ligne « sauvegardes » retirée).
- [ ] Adresse personnelle encore publiée sur les pages légales : garder, ou prendre une adresse de domiciliation.
- [ ] PLR Sion : repasser l'abonnement à 39 CHF par mois avant le 10 février 2027.
