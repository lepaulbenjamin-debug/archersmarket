# Dupliquer Archers Market pour un autre marché : les jeux de société d'occasion

Document de passation, rédigé le 3 décembre 2026 à partir du dépôt
`lepaulbenjamin-debug/archersmarket`, branche `main`, commit `7febcaf`.

Il s'adresse à la session qui construira la nouvelle application. Elle n'a
suivi aucune des conversations qui ont produit Archers Market : tout ce qu'il
faut savoir pour repartir est ici, ou dans les fichiers que ce document nomme.

## 0. Comment lire ce document

Trois natures d'information s'y mêlent, et elles sont toujours distinguées :

- **Fait** : vérifié dans le dépôt ou en production. Sans mention particulière,
  une affirmation est un fait.
- **Proposition** : une adaptation aux jeux de société que je suggère. Elle
  n'engage personne ; le propriétaire du projet (Benjamin) tranche.
- **Décision à prendre** : un choix qui lui revient et qui change le travail.
  Ils sont regroupés en section 8. Ne pas commencer avant qu'ils soient pris.

Ce document ne contient aucun secret. Les identifiants cités (référence de
projet Supabase, identifiants d'application) sont publics, et sont là pour
qu'on sache **ce qu'il ne faut pas réutiliser**.

Le dépôt est public : la nouvelle session peut le cloner en lecture.

Documents voisins, à lire ensuite :

| Fichier | Contenu |
| --- | --- |
| `BUILD.md` | Compiler et soumettre iOS (sur Mac) et Android, signature, empreintes natives. Sa section sur les permissions décrit un réglage abandonné (`cameraPermission: false`) : `app.json` fait foi, voir section 10 |
| `PLAY.md` | Dossier Google Play complet : textes, déclarations, sécurité des données |
| `README.md` | Présentation d'origine — **en partie périmée** (parle de 12 catégories, de la version 2.0.0) |
| `supabase/seed/README.md` | Jeu de démonstration et compte laissé à la revue Apple |

---

## 1. Ce qu'est Archers Market aujourd'hui

Une place de marché de matériel de tir à l'arc d'occasion entre particuliers,
en France : « le Vinted de l'archerie ». Un seul code produit trois choses :

- une application iPhone (`app.archersmarket.ios`), version 2.2.1 en ligne ;
- une application Android (`app.archersmarket.android`), 2.2.1 en ligne, build
  2.3.0 (22) compilé et pas encore déposé sur Google Play ;
- un site, `https://archersmarket.fr`, qui est la même application compilée
  pour le navigateur, plus des pages éditoriales et une page par annonce.

### Fonctions, toutes en production

**Marché**
- Fil d'annonces, recherche plein texte, tri, 17 catégories, filtres (état,
  marque, main d'arc, prix, puissance, envoi possible).
- Fiche d'annonce : photos, caractéristiques, vendeur, annonces similaires.
- Dépôt d'annonce en un écran. Trois façons de le remplir : à la main, depuis
  une photo (analyse par un modèle de vision), ou en important une annonce
  d'un autre site (leboncoin).
- Gestion depuis l'annonce : réserver, vendre en désignant l'acheteur, remettre
  en ligne, supprimer, **modifier**.
- Recherches (« wanted ») : un membre publie ce qu'il cherche, les vendeurs
  volontaires sur la catégorie sont prévenus. Trois recherches ouvertes au plus.
- Alertes sur recherche sauvegardée, favoris, suivi d'un vendeur.
- Partage d'une annonce ou de la boutique d'un vendeur, avec lien vers le site.

**Confiance**
- Profils (ville, club, discipline), avis après vente, signalement, blocage.
- Détecteur de contournement du paiement dans la messagerie (il signale, il ne
  bloque jamais), file de modération, suspension de compte.
- Plafond de publication : 3 annonces par jour, 30 après vérification d'identité.

**Argent**
- Paiement protégé (Stripe Connect) : l'acheteur paie, la somme reste sur le
  compte de la plateforme, le vendeur est payé à la confirmation de réception
  ou 14 jours après l'expédition.
- Frais à la charge du seul acheteur : 0,70 € + 5 % jusqu'à 300 €, puis 2,5 %
  au-delà. Le vendeur touche son prix entier.
- Remise vérifiée en main propre : forfait de 0,99 €, sans séquestre, avec un
  code que l'acheteur ne donne qu'après avoir vu l'objet.
- DAC7 : collecte fiscale des vendeurs qui approchent du seuil (30 ventes ou
  2 000 € par an), relances, blocage du virement en dernier recours.

**Transport**
- Expédition par Boxtal : devis par transporteur, point relais ou domicile,
  étiquette achetée par la plateforme, assurance à la valeur dès 100 €, suivi.
- Convoyage entre archers : un membre vérifié qui fait déjà le trajet porte le
  colis contre une participation aux frais (25 € au plus), avec deux codes de
  remise et un fonds de garantie. Rapprochement à 50 km par code postal.

**Site**
- Accueil = fil d'annonces. Une page par annonce et par catégorie, lisibles par
  les moteurs, avec données structurées. Sept guides éditoriaux. Sitemap avec
  photos, `robots.txt` ouvert aux robots d'IA, `llms.txt`, IndexNow.

---

## 2. Pile technique et architecture

| Élément | Choix |
| --- | --- |
| Application | Expo SDK 57, React Native 0.86.2, React 19.2, TypeScript 6 strict |
| Navigation | expo-router (routes = fichiers de `app/`) |
| Web | react-native-web 0.21, même code, export `web.output: "single"` |
| Données | Supabase : Postgres, sécurité au niveau ligne (RLS), Storage, Realtime, Auth |
| Serveur | 9 fonctions Edge Supabase (Deno) |
| Paiement | Stripe Connect ; SDK natif sur téléphone, Stripe.js sur le web |
| Expédition | Boxtal, API v1 (XML) |
| Vision | API Anthropic, modèle `claude-opus-5`, dans une fonction Edge |
| Notifications | Expo Push, envoyées **depuis la base** par `pg_net` |
| E-mails | Auth Supabase, SMTP Resend, gabarits posés par script |
| Builds | EAS (compte Expo `creaweb-conseil`), iOS compilé localement sur Mac |
| Mises à jour | expo-updates, `runtimeVersion: { policy: "fingerprint" }` |
| Site | GitHub Pages, publié par GitHub Actions |

### Carte du dépôt

```
app/                      écrans (expo-router)
  (tabs)/                 Rechercher · Favoris · Publier · Messages · Compte
  (tabs)/categorie/[slug] le fil filtré, à une adresse propre (référencement)
  listing/[id], listing/edit/[id], seller/[id], chat/[id]
  checkout/[id], order/[id], orders, review/[id]
  wanted/, trips/, account/, moderation, import
src/
  components/             composants ; les variantes navigateur portent .web.tsx
  screens/BrowseScreen    le fil d'annonces, partagé par l'accueil et les catégories
  services/               un fichier par domaine, seul endroit qui parle à Supabase
  store/                  4 contextes : Auth, Listings, Messages, Push
  data/catalog.ts         LA taxonomie : catégories, états, marques, motifs de signalement
  data/rubriques.json     textes des pages de catégorie (app web + construction du site)
  theme/, types/, utils/
supabase/
  migrations/             0001 → 0045, la base entière
  functions/              boxtal-{quote,points,label,tracking}, stripe-{connect,checkout,
                          webhook,release}, listing-from-photo, _shared/
  verifications/          scripts SQL de contrôle à passer après une migration
  seed/                   jeu de démonstration
scripts/site/             construire.mjs (assemble le site), signaler.mjs (IndexNow)
docs/                     pages écrites à la main du site : guides, aide, CGU, mentions
store/                    textes et visuels des fiches de magasin
.github/workflows/site.yml  construit et publie le site
```

### Principes qui tiennent l'ensemble

1. **La base est la frontière de sécurité.** Les clés du client sont publiques
   par conception. Toute règle qui compte est une politique RLS, un
   déclencheur ou un droit de colonne. « Le cacher dans l'application
   reviendrait à ne pas le faire, puisque l'API reste ouverte » — cette phrase
   figure dans les migrations et résume la méthode.
2. **L'argent ne bouge que dans les fonctions Edge.** Ni l'application ni la
   base ne portent de clé Stripe. Les montants sont des entiers, en centimes.
3. **Un écran ne sait pas sur quelle plateforme il tourne.** Ce qui dépend du
   système vit derrière une interface commune, avec une variante `.web` :
   `usePaymentSheet`, `PaymentProvider`, `photoFiles`, `oauth`, `push`,
   `RelayMap`, `AppleSignInButton`, `dialogues`, `SiteFooter`, `FeedIntro`.
4. **Les services sont la seule couche d'accès aux données.** Les écrans
   n'appellent jamais Supabase directement.
5. **Prévenir n'empêche jamais d'agir.** Les déclencheurs de notification sont
   entourés d'un filet, mais un échec laisse une trace dans `alert_failures`.

---

## 3. La base : 45 migrations, par thème

Appliquées une à une sur le projet de production, par l'éditeur SQL ou l'API
de gestion. **Elles n'ont jamais été rejouées d'un bloc sur un projet vide**
(voir section 5).

| Thème | Migrations | Ce qu'il faut en retenir |
| --- | --- | --- |
| Socle | 0001, 0002, 0013 | Tables, RLS, bucket `listing-photos`, création du profil à l'inscription (y compris Apple et Google), Realtime de la messagerie |
| Catalogue | 0012 | Passage de 12 à 17 catégories (type `listing_category`) |
| Avis, signalements, blocage | 0003, 0004, 0007 | `is_blocked_between()` : la table `blocks` n'est lisible que par celui qui bloque |
| Notifications | 0005 | `send_push()` envoie depuis la base par `pg_net` vers Expo |
| Suppression de compte | 0006 | Exigée par Apple et Google |
| Paiement | 0008, 0009, 0010, 0011 | Commandes, comptes vendeurs, droits de colonne (0010 retire l'écriture libre sur `profiles` et `listings`) |
| Expédition | 0014 → 0017, 0036 | Étiquette achetée par la plateforme, adresse vendeur privée, bucket d'étiquettes privé, assurance |
| Fraude | 0018 → 0022 | Détecteur de contournement ; quatre itérations pour cesser de bloquer des messages légitimes |
| Modération | 0023 | `is_moderator()`, suspension, `refuse_if_suspended()` |
| Garde-fous | 0024, 0025, 0029 | Cadence de publication, signalement des prix aberrants |
| Remise vérifiée | 0026 → 0028 | 0,99 €, code de remise que le vendeur ne peut pas lire |
| Alertes, favoris | 0030, 0031 | Recherches sauvegardées, compteur de favoris, `alert_failures` |
| Frais | 0032 | Grille dégressive ; la fonction SQL `protection_fee` fait foi |
| Convoyage | 0033 → 0035, 0037, 0039, 0040, 0042 | Trajets, chaîne de garde, fonds de garantie, 6 310 codes postaux géolocalisés |
| Annonce depuis photo | 0038 | Quota de 10 analyses par jour, prix suggéré par médiane (5 comparables au moins) |
| DAC7 | 0041 | Collecte fiscale au fil de l'eau |
| Recherches | 0043 | Table `wanted_requests`, volontaires par catégorie |
| Modification | 0044 | Une annonce vendue ne se réécrit pas ; un compte suspendu non plus |
| Suivi | 0045 | Table `follows`, notification des abonnés à la publication |

### Réglages qui ne sont PAS dans les migrations

À refaire à la main sur le nouveau projet Supabase :

- **Auth** : confirmation de l'adresse à l'inscription activée ; adresse du
  site et liste des redirections autorisées (le schéma de l'app et
  `https://<domaine>/**`) ; fournisseurs Google et Apple.
- **SMTP et gabarits d'e-mails** : `scripts/apply-auth-emails.py` les pose par
  l'API de gestion. La référence de projet, le domaine et les couleurs y sont
  codés en dur.
- **Secrets des fonctions Edge** : `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`,
  `BOXTAL_USER`, `BOXTAL_PASSWORD`, `BOXTAL_ENV`, `BOXTAL_PUSH_TOKEN`,
  `BOXTAL_CONTACT_EMAIL`, `ANTHROPIC_API_KEY`.
- **Planification de `stripe-release`** : la fonction qui paie les vendeurs
  attend d'être appelée périodiquement avec la clé de service. **Aucune
  planification ne figure dans le dépôt.** Regarder comment elle est déclenchée
  sur le projet existant (tableau de bord Supabase, tâches planifiées) avant de
  la reproduire. Sans elle, aucun vendeur n'est payé.
- **Webhook Stripe** vers `stripe-webhook`, et rappel de suivi Boxtal vers
  `boxtal-tracking`.
- **Modérateurs** : `profiles.is_moderator` se pose à la main, en SQL.
- **`supabase/config.toml`** : porte la référence du projet et le réglage
  `verify_jwt` de quatre fonctions.

---

## 4. Services extérieurs : ce qu'il faudra créer

| Service | Rôle | Pour la nouvelle application |
| --- | --- | --- |
| Supabase | Base, Auth, Storage, fonctions | **Nouveau projet, obligatoirement.** Ne jamais pointer sur `uhflzqexpiyvtcyctqhn` |
| Expo / EAS | Builds, mises à jour à distance, notifications | Nouveau projet EAS (nouveau `projectId`, nouveau `slug`) |
| Apple Developer | App Store, connexion Apple | Nouvel identifiant d'app, nouvelle fiche, nouvelle clé de soumission ou la même équipe |
| Google Play | Play Store | Nouvelle fiche, nouveau nom de paquet, nouveau keystore |
| Stripe | Paiement, vérification d'identité | Décision à prendre (section 8) : même compte plateforme ou compte distinct |
| Boxtal | Devis, étiquettes, assurance | Décision à prendre : même compte ou compte distinct |
| Anthropic | Analyse de photo | Une clé d'API, à poser en secret de fonction |
| Resend | Envoi des e-mails | Nouveau domaine d'envoi à valider |
| Registraire de domaine | Site et e-mails | Nouveau nom de domaine |
| GitHub | Code, site (Pages) | Nouveau dépôt |
| Google Search Console, Bing | Référencement | Nouvelle propriété, validée par DNS |
| Firebase | Notifications Android | **Jamais configuré sur Archers Market** — à faire d'emblée |
| Google Maps | Carte des points relais sur Android | **Jamais configuré** — la liste sert de repli |

Les secrets vivent à deux endroits seulement : les secrets de fonctions Edge
chez Supabase, et un fichier `.env.local` ignoré par git pour les jetons de
travail. `.env`, versionné, ne porte que les trois clés publiques.

---

## 5. Stratégie de duplication

### Copier le dépôt, pas le partager

Proposition : un **nouveau dépôt**, créé à partir de celui-ci, plutôt qu'un
code commun aux deux applications. Les deux marchés divergeront vite
(taxonomie, expédition, textes), et un code commun demanderait une couche de
configuration que rien ne justifie pour deux applications.

Le prix à connaître : une correction faite d'un côté ne passe pas de l'autre.
Garder le dépôt d'origine comme dépôt distant (`upstream`) permet de reporter
un correctif à la main. Pour que ces reports restent faciles, concentrer ce qui
est propre au marché dans peu de fichiers (section 6) et ne pas remanier le
reste sans raison.

### La base : rejouer, puis adapter

Deux voies, et je recommande la première.

**Voie recommandée — rejouer les 45 migrations telles quelles sur le projet
neuf, puis ajouter des migrations d'adaptation.** Les migrations portent des
dizaines de corrections fines (droits retirés, récursions de politique,
garde-fous). Une réécriture à la main d'un schéma « propre » en perdrait.
L'adaptation vient ensuite : sur une base vide, on peut remplacer le type
`listing_category`, retirer les colonnes d'archerie, en ajouter d'autres.

**Deux réserves à lever avant tout :**
1. Ce rejeu d'un bloc n'a jamais été fait. Il peut buter sur un ordre de
   dépendances ou sur une extension. Le premier travail est de le tenter sur un
   projet d'essai et de corriger ce qui casse.
2. Postgres ne sait pas retirer une valeur d'un type énuméré. Pour changer de
   taxonomie, créer un nouveau type et convertir les colonnes — possible sans
   douleur tant que les tables sont vides.

La migration `0040` insère 6 310 codes postaux géolocalisés (données Étalab,
Licence Ouverte). Ils ne servent qu'au convoyage : à garder ou non selon la
décision prise sur cette fonction.

**Voie alternative** — extraire le schéma final du projet existant
(`supabase db dump`), puis l'éditer. Plus court, mais on perd l'historique
commenté, qui est la documentation des règles.

---

## 6. Inventaire : tout ce qui est propre au tir à l'arc

Mesuré dans le dépôt. La colonne de droite dit quoi en faire.

### Le cœur — la taxonomie

| Fichier | Ce qu'il contient | Travail |
| --- | --- | --- |
| `src/data/catalog.ts` | 17 catégories (id, adresse, libellé, icône, champs techniques), 5 états, environ 80 marques, mains d'arc, motifs de signalement | **À réécrire.** C'est le point de départ |
| `src/types/index.ts` | `CategoryId`, `Handedness`, champs `drawWeight`, `bowLength`, `drawLength`, `spine`, `size` | À réécrire avec le catalogue |
| `0001_init.sql`, `0012_catalog.sql` | Type `listing_category`, type `handedness`, colonnes `draw_weight`, `bow_length`, `draw_length`, `spine`, `size`, `hand` | Migration d'adaptation |
| `src/services/mappers.ts`, `listings.ts` | Correspondance colonnes ↔ champs | À aligner |
| `src/components/ListingForm.tsx` | `SPEC_LABELS`, valeurs par défaut (`bow-recurve`, `Hoyt`, droitier) | À réécrire |
| `src/components/FiltersSheet.tsx`, `services/listings.ts` (`applyFilters`) | Filtres par main d'arc et puissance | À réécrire |
| `app/listing/[id].tsx` | Tableau des caractéristiques | À réécrire |
| `0030` (`listing_matches_search`), `0043` | Critères des alertes et des recherches, dont puissance et main | Migration d'adaptation |
| `src/data/rubriques.json` | Texte de chaque page de catégorie | À réécrire entièrement |

### Les fonctions qui raisonnent sur le métier

| Fichier | Particularité | Travail |
| --- | --- | --- |
| `supabase/functions/listing-from-photo/index.ts` | Schéma JSON calqué sur le catalogue, consignes d'archerie (ne pas deviner la latéralité, lire la sérigraphie), champ `is_archery_equipment` | **À réécrire** : schéma, consignes, garde-fou « ce n'est pas un jeu » |
| `src/services/importListing.ts` | Devine catégorie, marque, puissance à partir du texte d'une annonce leboncoin | Mots-clés à réécrire ; l'extraction de la page est générique |
| `src/services/shipping.ts` | 4 formats de colis jusqu'à 130 cm, format suggéré par catégorie | À recalibrer (section 7) |
| `supabase/functions/boxtal-*` | Dimensions et poids par format | À recalibrer avec `shipping.ts` |
| `0032_frais_degressifs.sql`, `src/services/payments.ts` | Grille calibrée sur des arcs à 1 000 € | Décision à prendre |
| `0033` → `0040`, `src/services/trips.ts`, `app/trips/` | Convoyage « entre archers », plafonds en valeur d'arc | Décision à prendre |
| `0018` → `0022` | Détecteur de contournement | Générique dans son principe ; relire les tournures |
| `0024` | Seuils de prix « aberrants » par catégorie | Relire : un jeu ne vaut pas un arc |

### Les textes et l'identité

| Élément | Où | Travail |
| --- | --- | --- |
| Nom, schéma d'URL, identifiants d'app, couleurs d'icône, textes de permission | `app.json` | Tout changer |
| Projet EAS, clés de soumission Apple | `app.json` (`extra.eas`, `updates.url`, `owner`), `eas.json` | Tout changer |
| Schéma `archersmarket://` | `src/services/oauth.ts` (`REDIRECT`), `usePaymentSheet.tsx` (`returnURL`), `docs/retour-paiement.html`, `AuthContext` | Rechercher toutes les occurrences |
| Adresse du site | `src/utils/partage.ts` (`SITE`), `scripts/site/construire.mjs`, `scripts/site/signaler.mjs` (`HOTE`), `docs/CNAME`, `docs/robots.txt`, `docs/sitemap.xml`, `docs/llms.txt` | Tout changer |
| Référence Supabase | `.env`, `eas.json`, `supabase/config.toml`, `scripts/apply-auth-emails.py` | Tout changer |
| Charte | `src/theme/index.ts` (orange `#F5843C`, anthracite `#1B1B1D`), `docs/style.css`, `assets/` | Nouvelle identité |
| Accueil de l'app, nouveautés | `src/components/Onboarding.tsx`, `src/data/whatsNew.ts`, `src/components/Logo.tsx` | À réécrire |
| Vocabulaire « archer », « arc », « club », « discipline » | Écrans de commande et de paiement surtout (`app/checkout/[id].tsx` : 22 mentions, `app/order/[id].tsx` : 18), profil | Relecture écran par écran |
| Libellés Stripe | `stripe-checkout` (`description: 'Archers Market — …'`), `merchantDisplayName` | À changer |
| Pages du site | `docs/*.html` : 7 guides d'archerie, aide, CGU, confidentialité, mentions légales, suppression de compte, installation | Guides à **écrire à neuf** ; pages légales à adapter avec l'éditeur réel |
| Pied de page et bandeau du site | `SiteFooter.web.tsx` (listes de guides et de catégories en dur), `SiteHeader.tsx` | À réécrire |
| Clé IndexNow | `docs/fd0a56d3….txt` | En générer une nouvelle |
| Fiches de magasin | `store/`, `PLAY.md` | À réécrire |
| Gabarits d'e-mails | `scripts/apply-auth-emails.py` | À adapter |
| Jeu de démonstration | `supabase/seed/` | À refaire |

Ordre de grandeur : 152 mentions d'archerie dans les seuls commentaires et
libellés des migrations. Elles sont sans effet sur le fonctionnement ; inutile
de les réécrire.

---

## 7. Proposition d'adaptation aux jeux de société

Tout ce qui suit est une **proposition**, à valider. Je connais le
fonctionnement d'Archers Market ; je n'ai aucune donnée sur le marché du jeu
d'occasion, et les choix de catégories en particulier doivent être relus par
quelqu'un qui le pratique.

### Ce qui change de nature

En archerie, la question décisive avant d'acheter est la **compatibilité**
(attache, puissance, allonge, main). Pour un jeu de société, c'est la
**complétude** : toutes les pièces sont-elles là ? Et la **langue** de
l'édition. Ces deux informations doivent être des champs de l'annonce, des
filtres de recherche et des données lisibles sur la fiche, comme la puissance
et la main d'arc le sont aujourd'hui.

### Champs proposés

| Remplace | Champ | Forme |
| --- | --- | --- |
| `brand` | Éditeur | Liste et saisie libre, comme les marques |
| `hand` | Langue de l'édition | Français, anglais, allemand, autre, multilingue, sans texte |
| — | Complétude | Complet vérifié / complet non recompté / incomplet (à détailler) |
| `draw_weight`… | Nombre de joueurs (min, max), durée, âge minimum | Entiers |
| — | Année ou édition | Texte court |
| — | Code-barres (EAN) | Facultatif ; ouvre la voie au remplissage automatique |
| `size` | — | À retirer |

L'échelle d'état à cinq niveaux peut rester, avec des libellés du métier : neuf
sous blister, comme neuf, très bon état, bon état, état correct.

### Catégories

Une piste, à discuter : jeux familiaux, jeux d'ambiance, jeux pour initiés,
jeux experts, jeux pour enfants, jeux à deux, jeux coopératifs, jeux de cartes,
jeux de rôle, figurines et jeux de bataille, extensions, accessoires
(protège-cartes, rangements, tapis, dés), classiques (échecs, etc.), lots.

Deux points qui méritent une décision :
- **Les cartes à collectionner à l'unité** (Magic, Pokémon) forment un marché à
  part, avec de la contrefaçon et des prix très volatils. Les inclure change la
  modération.
- **Les lots** : vendre plusieurs jeux d'un coup est courant. Rien de tel
  n'existe dans Archers Market ; ce serait une fonction nouvelle.

### Annonce depuis une photo

La reconnaissance d'une boîte de jeu est plus facile que celle d'une poignée
d'arc : le titre est imprimé en gros. Garder le principe actuel — le modèle
choisit dans nos listes ou ne choisit rien — et ses trois interdits, transposés :
il ne juge pas la complétude (invisible sur une photo de boîte), il ne devine
pas la langue si elle ne se lit pas, il ne fixe pas le prix (la médiane de nos
propres ventes s'en charge, à partir de 5 comparables).

Une base de référence de jeux permettrait de pré-remplir joueurs, durée et âge
à partir du titre ou du code-barres. BoardGameGeek en est la source la plus
connue ; **ses conditions d'usage et les modalités d'accès à son API sont à
vérifier avant de s'appuyer dessus** — je ne les ai pas contrôlées.

### Expédition

C'est la simplification majeure. Un jeu de société est un colis ordinaire, que
tous les transporteurs acceptent. Tout l'appareil construit pour les arcs de
1,78 m devient inutile :
- formats à recalibrer : petit (jeu de cartes), moyen (boîte standard), grand
  (grosse boîte), très grand (lot) — avec des poids réalistes, un gros jeu
  dépassant facilement 3 kg ;
- le message « on trouve qui accepte votre colis » n'a plus lieu d'être ;
- le point relais devient le mode par défaut évident.

### Convoyage entre membres

Sa raison d'être était le colis que personne ne veut transporter. Elle
disparaît. Il reste un usage possible — la remise lors d'un festival ou d'une
soirée jeux — mais il est déjà couvert par la remise vérifiée en main propre.

Le convoyage est aussi la partie la plus lourde du code et du droit : huit
migrations, une chaîne de garde, un fonds de garantie, un montage calqué sur le
covoiturage pour ne pas devenir transporteur. **Je recommande de ne pas le
reprendre**, et de retirer les écrans `trips/`, le service et les migrations
correspondantes de la version de départ. C'est une décision à prendre.

### Frais

La grille actuelle — 0,70 € + 5 % jusqu'à 300 €, 2,5 % au-delà — a été pensée
pour que la protection reste supportable sur un arc à 1 200 €. Sur des jeux à
20 ou 40 €, seul le premier palier joue, et il est au niveau du marché.

Le forfait de **0,99 € pour une remise en main propre** pèse en revanche bien
plus lourd sur un jeu à 10 € que sur un arc à 400 €. À reconsidérer.

### Ce qui se reprend tel quel

Comptes, messagerie et offres de prix, avis, signalement, blocage, modération,
détecteur de contournement, plafonds de publication, paiement protégé, DAC7
(l'obligation tient à la qualité de plateforme, pas au produit), recherches
(« wanted », très adapté au jeu épuisé qu'on ne trouve plus), alertes, favoris,
suivi d'un vendeur, partage, modification d'annonce, tout le site et son
référencement, les variantes web.

---

## 8. Décisions à prendre avant de commencer

À poser à Benjamin en une fois. Aucune n'a de réponse évidente.

1. **Nom, nom de domaine, identité visuelle** de la nouvelle application.
2. **Identifiants d'application** iOS et Android — ils ne se changent plus
   après publication.
3. **Éditeur légal** : la même entité qu'Archers Market ? Les mentions légales,
   les CGU et la politique de confidentialité en dépendent.
4. **Stripe** : même compte plateforme, ou compte distinct ? Un compte commun
   mélange les flux et les vendeurs des deux marchés dans une seule
   comptabilité ; un compte distinct demande une nouvelle activation.
5. **Boxtal** : même compte ou compte distinct, pour la même raison.
6. **Supabase** : l'organisation actuelle est sur l'offre gratuite. Vérifier
   qu'elle autorise un projet de plus, ou prévoir une organisation ou une offre
   différente.
7. **Compte Expo** : le même (`creaweb-conseil`) ? L'offre gratuite plafonne
   les builds iOS mensuels, et ce plafond serait partagé entre les deux
   applications.
8. **Catégories** : valider ou corriger la liste de la section 7. Inclure ou
   non les cartes à collectionner à l'unité.
9. **Convoyage** : le reprendre ou non (je recommande que non).
10. **Frais** : garder la grille ; que faire du forfait de 0,99 € en main propre.
11. **Lots** : fonction nouvelle à prévoir dès le départ, ou plus tard.
12. **Périmètre de la première version** : application et site ensemble, ou
    l'un d'abord.
13. **Base de référence de jeux** (pré-remplissage par titre ou code-barres) :
    dès le départ, ou plus tard.

---

## 9. Plan de travail proposé

Chaque étape se termine par une vérification, et n'est pas finie sans elle.

1. **Décisions** de la section 8.
2. **Nouveau dépôt** créé à partir de celui-ci. `npm ci`, `npx tsc --noEmit`,
   export web et natif : tout doit passer avant la première modification.
3. **Projet Supabase d'essai** : rejouer les 45 migrations dans l'ordre.
   Corriger ce qui casse. Vérifié quand le schéma obtenu correspond à celui de
   production.
4. **Identité** : `app.json`, `eas.json`, `.env`, schéma d'URL, constantes de
   site, thème, logo. Vérifié par une recherche : plus aucune occurrence de
   `archersmarket`, de la référence Supabase ni du `projectId` EAS d'origine.
5. **Taxonomie** : `catalog.ts`, types, migration d'adaptation, formulaire,
   filtres, fiche, alertes, recherches. Vérifié par le typage et par un essai
   de publication et de recherche sur chaque nouveau champ.
6. **Retraits** décidés (convoyage, le cas échéant), avec leurs migrations.
7. **Fonctions Edge** : analyse de photo, formats de colis. Déployer, poser les
   secrets, planifier `stripe-release`, brancher les webhooks.
8. **Textes** : relecture écran par écran, accueil, e-mails.
9. **Site** : guides écrits à neuf, `rubriques.json`, pages légales, dépôt
   GitHub Pages, domaine, Search Console.
10. **Paiement de bout en bout en mode test Stripe**, sur téléphone **et** sur
    le web, avant toute clé de production.
11. **Builds**, comptes de démonstration, fiches de magasin, soumission.

---

## 10. Pièges déjà rencontrés

Chacun a coûté une erreur réelle sur Archers Market.

### Expo, EAS, mises à jour à distance

- **L'empreinte native décide de qui reçoit une mise à jour à distance.** Elle
  couvre toute la configuration, y compris le bloc de l'autre plateforme et le
  **numéro de version**. Changer `version` dans `app.json` suffit à couper les
  installations existantes des mises à jour. Mesure :
  `npx expo-updates fingerprint:generate --platform ios`.
- Pour comparer deux commits, mesurer dans le dépôt principal en changeant de
  commit. Dans un arbre de travail où `node_modules` est un lien symbolique,
  les chemins changent et les empreintes diffèrent à tort.
- Réinstaller les dépendances avec `npm ci`, jamais `npm install` : une version
  qui dérive change l'empreinte.
- Sur l'offre gratuite, **un build expire au bout de 30 jours**. Télécharger
  le fichier ou le soumettre avant.
- Les builds iOS compilés localement sur Mac n'apparaissent pas dans EAS.
- `eas update` en mode non interactif exige `--environment`.
- `eas submit` vers Google Play exige une clé de compte de service enregistrée
  chez Expo, et un premier dépôt fait à la main dans la console.

### iOS et Android

- **Les permissions ne se traitent pas pareil.** Sur Android, bloquer une
  permission est juste (`android.blockedPermissions`). Sur iOS, la description
  d'usage documente une capacité du binaire : Apple l'exige dès que le SDK
  référence l'API, même sur un chemin jamais emprunté. Retirer
  `NSCameraUsageDescription` a valu un rejet (code 90683).
- Captures d'écran Google Play : le grand côté ne doit pas dépasser deux fois
  le petit.
- Notes de version Google Play : 500 caractères au plus.

### Supabase et Postgres

- Supabase rend exécutable par tous toute fonction créée dans `public`. Après
  chaque `create function`, retirer explicitement les droits inutiles.
- Une politique RLS qui interroge sa propre table provoque une récursion
  infinie. Passer par une fonction `security definer`.
- Un déclencheur `update of colonne` se déclenche dès que la colonne figure
  dans la requête, **même réécrite à l'identique**. C'est pourquoi
  `updateListing` n'envoie jamais `status`.
- supabase-js déduit le type des lignes de la **chaîne littérale** passée à
  `select()`. Une chaîne concaténée fait perdre le typage.
- La table `blocks` n'est lisible que par celui qui bloque : toute règle qui
  doit savoir « m'a-t-il bloqué ? » passe par `is_blocked_between()`.
- Tester les règles en se mettant dans la peau d'un membre
  (`set_config('request.jwt.claims', …)` et rôle `authenticated`), dans une
  transaction terminée par `rollback`. Modèle :
  `supabase/verifications/0045_suivre_un_vendeur.sql`.
- L'application peut être publiée avant sa migration (le site se reconstruit à
  chaque fusion). Une nouveauté doit donc **se masquer** si la base n'est pas à
  jour, pas faire échouer un écran. Exemple : `fetchFollowState` rend `null`.

### Le web

- **`Alert.alert` ne fait rien dans react-native-web**, sans le dire. Le site a
  été en ligne plusieurs jours sans aucune boîte de dialogue : les
  suppressions ne supprimaient rien. Correctif : `src/utils/dialogues.web.ts`.
  Tout essai du site doit déclencher au moins une boîte de dialogue.
- `Link asChild` d'expo-router perd un style passé sous forme de fonction, et
  transmet un tableau de styles tel quel à la balise `<a>`, ce qui fait
  planter la page. Passer un objet aplati.
- Le sélecteur de photos ignore le réglage de qualité dans un navigateur : les
  photos sont réduites à la main avant l'envoi (`src/services/photoFiles.web.ts`).
- L'application remplace au démarrage le contenu pré-rendu d'une page. Un
  moteur indexe ce qui s'affiche : titre et texte doivent donc aussi être
  rendus par l'application (`FeedIntro.web.tsx`).
- GitHub Pages sert `404.html` pour toute adresse inconnue : c'est ce qui fait
  fonctionner les écrans sans page propre. Le code 404 est voulu.
- Pages doit être réglé sur la source « GitHub Actions ».

### Référencement

- Une catégorie sans annonce est une page creuse : la générer, mais en
  `noindex` et hors du sitemap.
- Le nom d'un vendeur ne figure dans aucune page indexable.
- `robots.txt` nomme les robots d'IA un par un : certains ignorent la règle
  générale.

### Travailler dans cet environnement

- **La session tourne dans un conteneur distant, pas sur l'ordinateur du
  propriétaire.** Un fichier qu'il crée chez lui n'y arrive pas, et tout ce qui
  est ignoré par git disparaît quand le conteneur est recyclé.
- **Ne jamais demander de coller un secret dans la conversation.** Passer par
  les secrets de l'environnement cloud. Plusieurs jetons collés par le passé
  ont dû être révoqués.
- Quand la base n'est pas joignable, donner au propriétaire un script SQL à
  coller, qui s'annule à la fin et rend un verdict lisible.

---

## 11. Ce qui n'a jamais été vérifié sur Archers Market

À ne pas hériter comme un acquis.

| Point | État |
| --- | --- |
| Paiement de bout en bout sur le site | Jamais fait : la clé est celle de production |
| Notifications sur Android | Ne fonctionnent pas : Firebase n'est pas configuré |
| Carte des points relais sur Android | Absente : pas de clé Google Maps |
| Connexion Apple sur le web | Absente : pas d'identifiant de service Apple |
| Notifications sur le web | Absentes par choix |
| Suivi d'un vendeur, de l'abonnement à la notification | Règles en base à contrôler par le script ; aucun essai à deux comptes |
| Connexion Google depuis le site | Réglage fait côté Supabase, essai réel non confirmé |
| Rejeu des 45 migrations sur un projet vide | Jamais tenté |
| Garde « compte suspendu » sur la modification d'annonce | Jamais vue se déclencher |
| Planification de `stripe-release` | Hors du dépôt, à retrouver sur le projet |
| Build 2.3.0 sur un vrai téléphone | Compilé, jamais installé |

Le projet n'a ni tests automatisés ni outil de contrôle de style. La seule
vérification mécanique est `npx tsc --noEmit`. Tout le reste a été contrôlé à
la main : exports, navigateur piloté, scripts SQL.

---

## 12. Façon de travailler attendue

Ce que le propriétaire a demandé ou validé au fil du projet :

- **Tout en français** : échanges, commentaires de code, messages de commit,
  textes de l'application.
- **Des commentaires qui disent pourquoi**, pas ce que fait la ligne.
- **Des messages de commit qui racontent la décision** et se terminent par ce
  qui a été vérifié et ce qui ne l'a pas été.
- **Ouvrir une pull request sans attendre** ; **demander avant de fusionner**,
  avant de passer Stripe en production, avant toute action destructrice.
- **Vérifier avant d'affirmer.** Dire nettement ce qui n'a pas pu être
  vérifié. Reconnaître une erreur en une phrase.
- **Ne jamais inventer** un chiffre de marché, une capture d'écran ou un
  résultat. Les ordres de grandeur sont présentés comme tels.
- Des réponses courtes et concrètes : le propriétaire lit sur son téléphone,
  entre deux autres tâches.

---

## Annexe — message d'ouverture pour la nouvelle session

> Je veux créer une place de marché de jeux de société d'occasion en
> dupliquant Archers Market. Lis d'abord en entier le fichier `DUPLIQUER.md` à
> la racine du dépôt public `lepaulbenjamin-debug/archersmarket`, puis
> `BUILD.md`. Ne modifie rien dans ce dépôt. Commence par me poser, en une
> fois, les décisions de la section 8, puis propose-moi le plan de la
> section 9 adapté à mes réponses.
