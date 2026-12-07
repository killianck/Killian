# Cahier des charges — Refonte du site Menuiserie des Pennes

> Document de référence du projet. Il regroupe le cadre de travail et **toutes les décisions validées** par le client.
> Une décision inscrite ici ne se modifie pas sans le signaler et obtenir une nouvelle validation.
>
> - Site actuel : https://www.menuiseriedespennes.fr/
> - Étude de référence : [`BENCHMARK-COMPLET.md`](./BENCHMARK-COMPLET.md) (benchmark concurrentiel, SEO, SEO local, UX, conversion — septembre 2026). Distinguer ses constats **[FAIT]** de ses recommandations **[RECO]**.
>
> Dernière mise à jour : 24/09/2026

---

## 0. Où on en est (suivi d'avancement — mis à jour le 01/10/2026)

| Étape | État |
|---|---|
| Stratégie et architecture | ✅ Validées |
| Parcours de visite | ✅ Validés |
| Structure des pages | ✅ Validée |
| Direction artistique et prototype | ✅ Validés (réglages possibles à tout moment) |
| Contenu : textes définitifs | À faire |
| Formulaires (devis, contact) | **Terminés et testés** (01/10/2026 : test réel avec PDF + JPG reçu dans la boîte de réception Hotmail, confirmation client reçue ; branchés, thème `inc/forms.php`) : envoi à mdp13@hotmail.fr, fichiers **PDF uniquement** (depuis le 06/10/2026 ; JPG retiré) en pièces jointes (contrôle du contenu réel, 5 fichiers, 10 Mo chacun, 15 Mo au total), accusé de réception au client, copie de chaque demande dans l'admin (« Demandes reçues »), anti-spam invisible (champ piège, délai, limite par IP, Akismet). Expéditeur : contact@menuiseriedespennes.fr (boîte Hostinger, SPF / DKIM / DMARC en place). Transfert contact@ → mdp13@hotmail.fr en place. Au lancement : supprimer la demande de test (ID 200). |
| SEO (titres Google, adresses des pages, mots-clés, fiche Google) | **Préparation terminée** (01/10/2026). Restent liés aux textes : FAQ, guide secteur protégé, communes des 4 chantiers. Restent liés au lancement : redirections 301 / 410, indexation, Search Console. Fiche Google : plus tard. — plan dans [`PLAN-SEO.md`](./PLAN-SEO.md). Option B validée : 22 vraies pages WordPress **privées** (IDs 177 à 198) avec titre, description et mot-clé saisis dans All in One SEO, modifiables par le client. Réglages globaux AIOSEO faits (organisation, logo, téléphone, e-mail, date de création, séparateur « · », fil d'Ariane en français, image de partage par défaut, plan du site limité aux pages et sans les 14 anciennes pages Hostinger). Données structurées faites (thème, `inc/schema.php`) : entreprise du bâtiment locale avec adresse, zone desservie et lien vers la fiche Google (`kgmid=/g/1tjbbcnd`), « Service » sur les 7 pages produit, « Réalisation » avec photos et lieu sur les 8 chantiers, sans avis balisés. Horaires : lundi–vendredi 7 h 30 – 18 h (balisage + page Contact). Reste : coordonnées GPS, autres profils (réseaux), optimisation de la fiche Google, Search Console au lancement |
| Développement sur WordPress | **En cours** — thème sur mesure « Menuiserie des Pennes » installé en **brouillon** (non publié, visible uniquement via le lien d'aperçu), reprenant le prototype validé. Formulaires et SEO faits. Reste : textes définitifs, pages légales, redirections de l'ancien site |
| Mise en ligne | À faire (réactiver l'indexation, Search Console, fiche Google) |
| Incident aperçu (01/10/2026) | Le cache LiteSpeed servait d'anciennes versions au lien d'aperçu exact (mes vérifications ajoutaient un paramètre et contournaient le cache). Cache purgé ; les pages d'aperçu ne sont plus jamais mises en cache (`inc/router.php`). **Au lancement : purger le cache LiteSpeed après publication.** |
| Renouvellements à surveiller | Boîte **contact@menuiseriedespennes.fr** : offerte 1 an (créée en octobre 2026) → à renouveler avant **octobre 2027**, sinon les e-mails du site risquent de finir en indésirables. Noter la date exacte affichée dans hPanel → E-mails. |

**Côté client, en parallèle** : collecte d'avis Google · e-mail à l'Atelier du Patrimoine · photos (atelier, équipe, galandages terminés, pergola, avant/pendant/après) · liste des chantiers avec communes.

**Site de travail** : le thème est en brouillon WPVibe ; les visiteurs voient toujours l'ancien thème Hostinger, et l'indexation reste désactivée. **Ne pas publier le brouillon sans accord explicite et sauvegarde préalable.**

**Préférence de collaboration** : ne plus envoyer de PDF ni de ZIP sauf demande explicite.

---

## 1. Cadre de travail

- **Méthode** : une problématique → une décision → une validation → étape suivante. Jamais tout le site d'un coup.
- **Ordre des phases** : stratégie → architecture → UX → direction artistique → contenu → SEO → développement.
- **Pas de code, de maquette ni de texte définitif** sans demande explicite.
- **Avant chaque page** : demander au client ce qu'il souhaite y voir, puis proposer la structure.
- **Nouvelle page** : jamais ajoutée d'office. Justifier : objectif, intention de recherche, intérêt SEO, intérêt commercial, place dans l'architecture, risque de cannibalisation, priorité.
- **Rôle** : conseiller critique (SEO, SEO local, UX/UI, CRO, copywriting, DA). Contredire si un choix dégrade SEO, UX, conversion ou crédibilité. Décision finale au client.
- **Réponses** : structurées, concises, orientées décision ; questions groupées et limitées à celles qui changent le résultat.

### Direction artistique (principes du cadre)
- Référence visuelle : le site actuel. ADN à conserver : premium, sobre, moderne, élégant, architectural, professionnel.
- Priorité aux **vraies photos de chantier** ; pas de banque d'images.
- À éviter : couleurs criardes, accumulation de blocs, badges, « DEVIS GRATUIT » partout, esthétique catalogue ou low-cost, surcharge.

### SEO (principes du cadre)
- SEO dès la conception, sans keyword stuffing, textes gonflés ni pages quasi identiques.
- **Pas de création massive de pages villes** : une page locale n'existe que si elle a une vraie intention, une vraie valeur et un contenu spécifique.
- Conversion élégante et rassurante, sans technique agressive.

---

## 2. Données entreprise (fournies par le client)

| Sujet | Donnée |
|---|---|
| Activité | Fourniture et pose de menuiseries extérieures, neuf et rénovation |
| Produits principaux | Fenêtres, portes-fenêtres, baies vitrées, portes d'entrée, volets roulants et bois, portes de garage |
| Produits complémentaires | Pergolas, stores, portails |
| Matériaux | PVC, bois, aluminium |
| Clientèle | **80 % professionnels** (constructeurs, promoteurs, maçons, chefs de chantier, architectes, syndics, agences immobilières, sociétés de construction) · 20 % particuliers |
| Type de chantier | **70 % neuf** · 30 % rénovation |
| Zone | PACA, **80 % dans les Bouches-du-Rhône** |
| Implantation | **Bureaux et atelier : 105 chemin de la Chênaie, 13080 Aix-en-Provence** (SIREN 480 377 308). « Menuiserie des Pennes » = nom de la société, pas le lieu. Pas de showroom ; clients reçus sur rendez-vous, ou déplacement sur place |
| SAV | Uniquement sur nos propres poses |
| Secteurs protégés | Oui, des chantiers réalisés en secteur protégé |
| Photos | En général 4 à 5 photos par chantier |
| Suivi client | Pas d'interlocuteur nommé publiquement, mais **une seule personne suit le dossier du devis jusqu'à la pose** |
| Délai de réponse | **72 h** (devis et contact, décision client du 06/10/2026 ; auparavant 48 h) |
| Visite technique | **Quasi systématique** : prise des cotes exactes et vérification des contraintes de pose |
| Création | **5 janvier 2005** |
| Volume | Environ **85 à 100 chantiers par an** (chiffre exact non disponible) |
| Équipe | Nombre de poseurs : **ne pas communiquer** |
| Plus grande menuiserie posée | **Coulissant de 12 m** de large, assemblé sur place (rectification client du 05/10/2026). Aussi : 2 galandages **7,80 × 2,55 m** SP10 (villa aux 31 menuiseries) |
| Volets roulants | **4,50 m de large maximum** (05/10/2026) |
| Assureur décennal | **Generali** |
| Références clients citables | **Aucune** pour l'instant |
| Principaux fabricants | Novelis, Noralis, Laloi Menuiseries, Menuiseries Combes (bois), Futurol, Sothoferm (volets), Technicdoor, Porte Gervais, Tordjman Métal (portes blindées), La Toulousaine (portails) — liste non exhaustive ; statut de partenariat à préciser |
| Arguments du client | 20 ans d'expérience, connaissance fine des produits, adaptation au besoin ; petite structure = flexibilité et moins de paperasse ; produits premium ; suivi de chantier ; pose soignée : délais respectés, propreté absolue, finitions parfaites, y compris en **résidences ou locaux commerciaux en activité** |
| Avis Google | **4,2/5 sur 9 avis** (septembre 2026) |
| Labels / certifications | Aucun label. **Entreprise référencée auprès du patrimoine de la Ville d'Aix-en-Provence pour la menuiserie extérieure bois** : en rénovation, la mairie peut orienter vers l'entreprise. **Aucun justificatif à ce jour** : ne pas l'afficher tant que la formulation exacte n'est pas confirmée par écrit par l'Atelier du Patrimoine (04 42 91 99 40, atelier_patrimoine@mairie-aixenprovence.fr) |
| Chiffres 2025 (confirmés par le client, formulation modifiable) | 82 chantiers · 1 027 fenêtres posées · 28 rénovations |
| Contact | 06 20 71 13 36 · **mdp13@hotmail.fr** (adresse à afficher sur le site, choix du client du 01/10/2026) |
| Produits complémentaires (ajout) | **Garde-corps** (confirmé le 30/09/2026) — page « Portails, portillons et garde-corps » (option A validée) |
| Référence citable | **Mairie de Fos-sur-Mer** (12 logements) — citable selon le client, à confirmer par écrit si possible |
| Photos retouchées | Les fichiers « chatgpt-image » sont de **vraies photos de chantier retouchées** (ciel, lumière, nettoyage). Règle : retouche d'ambiance autorisée, **aucune modification des menuiseries ni du bâti**, originaux conservés |
| Photos transmises | 1 villa contemporaine (vue de nuit éclairée, intérieur avec angle vitré vue mer, vues de rue) |

---

## 3. Décisions validées

### 3.1 Pages obligatoires (validé)
Accueil · Nos réalisations · Demande de devis · Contact.

### 3.2 Arborescence de lancement (validé le 24/09/2026)

```
/                                     Accueil
├── /menuiseries/                     Nos menuiseries (hub)
│   ├── /fenetres/                    Fenêtres et portes-fenêtres
│   ├── /baies-vitrees/
│   ├── /portes-d-entree/
│   ├── /volets/                      Volets roulants et volets bois
│   ├── /portes-de-garage/
│   ├── /portails-portillons-et-garde-corps/
│   └── /pergolas-et-stores/
├── /realisations/                    Nos réalisations (hub filtrable)
│   │                                 filtres : produit · matériau · neuf/rénovation ·
│   │                                 type de projet (maison, programme neuf, copropriété…)
│   └── /realisations/[projet]/       projets détaillés uniquement
├── /professionnels/                  sections : promoteurs & constructeurs · maçons & chefs de chantier ·
│                                     architectes · syndics & agences · locaux commerciaux (ajout validé)
├── /l-entreprise/                    histoire, équipe, méthode, garanties & SAV
├── /demande-de-devis/                aiguillage particulier / professionnel (+ page merci en noindex)
├── /contact/                         adresse, accueil sur rendez-vous, déplacement
└── Mentions légales · Confidentialité · Cookies
```

15 pages fixes + les projets détaillés. URLs indicatives, à confirmer à l'étape SEO.

### 3.3 Menu principal (validé)
Menuiseries · Réalisations · **Professionnels** · L'entreprise · Contact + bouton **« Demande de devis »**.

### 3.4 Règles d'architecture (validé)
- **Regroupements de produits** : « Portails, portillons et garde-corps » (métallerie extérieure alu) et « Pergolas et stores » (extérieur, protection solaire) ; « Portes de garage » a sa propre page. *Révisé le 30/09/2026 (option A validée) : remplace le regroupement « Portes de garage et portails » suite à l'ajout des garde-corps.* Séparation possible plus tard si le volume le justifie.
- **Porte-fenêtre** : section de la page Fenêtres, pas de page dédiée.
- **Neuf / rénovation et matériaux (PVC, bois, alu)** : traités en sections dans chaque page produit, jamais en pages séparées.
- **Une seule page Professionnels** au lancement, avec une section par profil. Ajout validé : section **locaux commerciaux** (commerces, bureaux, intervention en site occupé).
- **Réalisations à deux niveaux** : galerie filtrable pour tous les chantiers ; page individuelle seulement pour les projets qui ont une vraie histoire (secteur protégé, grandes dimensions, programme de logements, rénovation délicate…).
- **SAV** : section de « L'entreprise », présenté comme un engagement, pas comme un service de dépannage.

### 3.5 Pages écartées (validé)
- Page Particuliers (le reste du site leur parle).
- FAQ générale (FAQ courtes intégrées aux pages produits et devis).
- Page « Avis clients » (avis affichés dans les pages, lien vers Google).
- Page « Zone d'intervention » listant des communes.
- Page Les Pennes-Mirabeau (sans objet : l'entreprise est à Aix-en-Provence).
- Pages par matériau, pages « Neuf » / « Rénovation ».
- **Guide « PVC, bois ou alu : que choisir ? »** — refusé par le client (inutile pour une clientèle à 80 % professionnelle).

### 3.6 Extensions possibles après lancement (sous condition)
| Extension | Condition |
|---|---|
| Guide « Menuiseries en secteur protégé (ABF) » — prioritaire | Chantiers réels en secteur protégé ; règles sourcées et datées |
| Page Architectes séparée | Si ce public prend du poids |
| Pages locales (Aix, Marseille…) | ≥ 2 chantiers documentés dans la zone (≥ 4 pour Aix) — après inventaire |
| Séparation des pages regroupées | Si le volume du produit le justifie |
| Guides budget, aides & TVA (page unique datée) | Données fiables ; MaPrimeRénov' : fenêtre seule à 0 € depuis le 01/09/2026 |

### 3.7 Parcours de visite (validé)

**Profils** : professionnel (80 % — promoteurs/constructeurs/maçons, architectes, syndics/agences ; arrive surtout par recommandation ou par le nom, vient **vérifier**) · particulier (20 % — arrive surtout par Google sur une page produit, **compare**).

| # | Parcours |
|---|---|
| 1 | **Pro, principal** : Accueil → Réalisations → Professionnels → Devis avec plans (téléphone accessible à chaque étape) |
| 2 | **Pro, court** : Accueil → Professionnels → Devis, ou appel direct |
| 3 | **Particulier, principal** : Page produit (Google) → Réalisations → Devis |
| 4 | **Particulier, prudent** : Page produit → L'entreprise → Devis |

**Règle devis / contact** : Devis = projet identifié (plans pour les pros, besoin décrit pour les particuliers). Contact = tout le reste (question, rendez-vous, SAV). « Fournisseur / partenariat » et « Candidature » retirés du formulaire (client, 06/10/2026).

**CTA** :
- CTA principal unique **« Demande de devis »**, libellé contextualisé : « Envoyer un projet à chiffrer » (Professionnels), « Demander un devis pour vos fenêtres » (produits), « Un projet similaire ? » (réalisations).
- Page devis : aiguillage **particulier / professionnel** dès le départ ; envoi de plans et fichiers lourds pour les pros.
- **Téléphone** : CTA secondaire, visible en permanence dans l'en-tête ; sur mobile, barre fixe « Appeler » + « E-mail » + « Devis ».
- **Règle (client, 02/10/2026)** : partout où le téléphone est proposé, l'e-mail l'est aussi (en-tête, menu mobile, barre mobile, appels finaux, en-têtes Produits et Professionnels, page Devis, pied de page, Contact).
- **Pas de prise de rendez-vous en ligne** comme CTA principal.

**Trois engagements** placés au plus près des CTA (sous le formulaire, bas des pages Professionnels et produits, méthode dans L'entreprise) :
1. un seul interlocuteur du devis jusqu'à la pose (sans le nommer) ;
2. réponse sous 48 h (afficher uniquement un délai toujours tenu) ;
3. visite technique et prise de cotes sur place.

**Conséquences retenues pour les étapes suivantes** :
- Accueil = porte d'entrée des pros : preuves de capacité très tôt, aiguillage pro / particulier rapide, réalisations mêlant programmes et maisons.
- Réassurance pros : chiffres de capacité, références, délais, assureur décennal, zone, marques posées, suivi unique.
- Réassurance particuliers : avis Google (note + nombre + lien), photos réelles, garanties, visite technique, poseurs de l'entreprise, SAV.

### 3.8 Structure de la page d'accueil (validé le 30/09/2026)

Principe : porte d'entrée des professionnels (preuve de capacité très tôt), envie pour le particulier ; **7 sections**, épurées, 600 à 900 mots, un seul H1 (« menuiseries extérieures » + Aix-en-Provence).

| # | Section | Rôle | Visuel |
|---|---|---|---|
| — | En-tête | Logo, menu validé, **téléphone visible**, bouton « Demande de devis » ; mobile : barre fixe Appeler + Devis | — |
| 1 | Ouverture | H1 : menuiseries extérieures, fourniture et pose, Aix-en-Provence / Bouches-du-Rhône ; neuf et rénovation, particuliers et professionnels. CTA « Demande de devis » + lien « Voir nos réalisations » | Villa de nuit (escabeau à retirer) |
| 2 | Chiffres clés | Depuis 2005 · 82 chantiers en 2025 · 1 027 fenêtres posées · baies jusqu'à 7,80 m (SP10) · atelier à Aix — sobres, sans animation | — |
| 3 | Orientation | « Vous êtes un professionnel » (→ Professionnels, « Envoyer un projet à chiffrer ») / « Vous êtes un particulier » (→ Nos menuiseries) | Résidence Saint-Donat / villa de Puyricard |
| 4 | Réalisations à la une | Villa vue mer (nuit) · villa dans la roche · Résidence Saint-Donat · villa de Puyricard ; type, commune, un fait. CTA « Toutes nos réalisations » | Photos de chantier |
| 5 | Nos menuiseries | 7 familles, une photo réelle chacune, liens vers les pages produits | Photos de chantier |
| 6 | Atelier et savoir-faire | Fabrication sur mesure à l'atelier (portes, coffres), pose soignée (délais, propreté, finitions, site occupé), fabricants en texte ; patrimoine d'Aix une fois confirmé. CTA « Découvrir l'entreprise » | Photo d'atelier (à produire) ; à défaut porte biométrique ou photo de pose |
| 7 | Démarrer un projet | Étapes : demande → visite technique → devis sous 48 h → fabrication → pose → SAV ; un seul interlocuteur ; zone en une ligne. CTA « Demande de devis » + téléphone | Sobre |
| — | Pied de page | Adresse d'Aix, téléphone, e-mail, décennale Generali, liens, lien discret fiche Google, mentions | — |

**Exclus** : bloc d'avis (à activer au-delà d'environ 20 avis ≥ 4,5), mur de logos, carrousel, compteurs animés, « devis gratuit » répété, promotions, MaPrimeRénov', FAQ.

### 3.9 Direction artistique et prototype (validé le 30/09/2026, réglages à venir)

Le prototype complet (« menuiserie-des-pennes-prototype.html ») est validé comme base du site, avec des réglages à préciser.

- **Couleurs** : pierre claire #EDECE8 (fond), noir #0B0C0D, anthracite **RAL 7016** #383E42, accent unique sable #C9AE84.
- **Typographie** : serif fine (accroches, chiffres) · sans-serif moderne (titres, texte) · mono technique en capitales (menu, repères, boutons).
- **Ergonomie de référence** : usdc.com. **Motif signature** : colonne gauche fixe (grand numéro, barre de progression cliquable, photo) pendant que les éléments défilent à droite — utilisé pour les familles de produits, la méthode, les délais, les solutions produits.
- **Composants** : cartes 01-04 dépliables (réalisations à la une ; cartes fermées avec photo assombrie au lieu d'un fond noir, demande client du 01/10/2026), lignes dépliables (métiers), avant / après à glisser, filtres de réalisations, devis en 2 étapes avec aiguillage particulier / professionnel.
- **Photo d'ouverture** : villa de nuit (escabeau à retirer en retouche).
- **Phrase de la section chiffres (accueil)** : « Un atelier à Aix, une équipe spécialisée dans la pose, et une seule personne qui suit votre projet du devis à la pose. » (réglage client du 01/10/2026)
- **Pages du prototype** : Accueil · Menuiseries + 7 produits · Réalisations + pages projets · Professionnels · L'entreprise · Demande de devis · Contact.
- Structure d'accueil adaptée par rapport à 3.8 : ouverture · chiffres · orientation pro / particulier · réalisations à la une (cartes) · 7 familles (défilement) · atelier et savoir-faire · méthode en 6 étapes (défilement) · appel final.

### 3.10 Textes de la page d'accueil (validés le 01/10/2026, intégrés au site)

- **Ouverture** : « Fenêtres, baies vitrées, portes, volets : nous fournissons et posons vos menuiseries en aluminium, PVC et bois, en construction neuve comme en rénovation. Que vous soyez un particulier ou un professionnel du bâtiment, nous vous répondons sous 48 heures. »
- **Carte Particulier** : « Construction neuve ou rénovation de votre logement » (« logement » couvre les appartements).
- **Chiffres 2025 confirmés** : 82 chantiers, 1 027 fenêtres posées.
- **Poseurs salariés, aucune sous-traitance** (confirmé) → « Une pose soignée, sans sous-traitance » + étape Pose « par nos propres équipes, sans sous-traitance ».
- **Fabricants cités sur l'accueil** (accord) : Noralis, Novelis, Laloi, Menuiseries Combes, Porte Gervais, Futurol.
- **Villa contemporaine (photo de nuit) : Céreste (04)** — hors 13, illustre l'intervention en région PACA.
- Méthode : le délai de 48 h porte sur la **première réponse** (étape 1), le devis détaillé vient après la visite.
- Pergolas et stores : **photo d'illustration provisoire** (Unsplash, Cesar Cid, média ID 201), légendée « Photo d'illustration » — accord client du 01/10/2026 ; à remplacer par une pergola posée par l'entreprise dès réception.
- Reste en jaune : mention patrimoine d'Aix (après confirmation écrite ; e-mail à l'Atelier du Patrimoine rédigé, envoi par le client).

### 3.11 Textes de la page Professionnels (01/10/2026, intégrés au site)

- « Sans sous-traitance » dès l'ouverture, pastille à l'étape Pose, point « Nos propres poseurs ».
- Bandeau capacité : phrase validée « Assez structurés pour un programme de logements, assez souples pour une villa sur mesure. » · 82 chantiers en 2025 · 1 027 fenêtres · 22 logements (Marseille) · baie 7,80 m SP10.
- **Immeuble cours Lieutaud, Marseille** : **22 logements** (confirmé), levage à la mini-grue ; **pas de photo** → cité dans le texte uniquement (pas de page réalisation).
- Section « Avec qui nous travaillons » refaite en pleine largeur (retour client : trop vide / trop petite) : titre + phrase d'intro, 4 métiers en grandes lignes numérotées 01-04, grande photo à l'ouverture.
- Appels d'offres : « Nous répondons aussi à des appels d'offres, publics comme privés » (non systématique).
- Documents sur demande : fiches techniques, PV d'essais, attestation décennale.
- **Clients cités** (décision client du 01/10/2026, sans accord préalable ; retrait sur simple demande d'un client) : EPC Travaux, Villas Bois Provence, Altea, Mairie d’Aix-en-Provence. Ligne texte « Ils nous ont confié des chantiers », sans logo, sous les projets de la page Professionnels.

### 3.12 Page Fenêtres et portes-fenêtres (02/10/2026, intégrée au site)

- **Fabricants par matériau (confirmés)** : Aluminium = Laloi, Noralis, Novelis, **K-Line** · PVC = Noralis, Novelis · Bois = **Molenat**, Menuiseries Combes. Bandeau des fabricants du site mis à jour (ajout K-Line, Molenat).
- Les trois matériaux sont posés **chez les particuliers comme en collectif** ; le PVC est posé **en blanc**.
- Le tableau de performances vide est **remplacé par un comparatif PVC / Aluminium / Bois** (ton premium : « Trois matériaux, une même exigence de pose »), sans dévaloriser le PVC, sans promesse technique non validée. Ne **pas** écrire « seul matériau autorisé en secteur sauvegardé ».
- Mention : « Sur demande, nous vous fournissons la fiche technique du produit lors du devis » (pas d'envoi automatique).
- FAQ secteur sauvegardé : « Oui, régulièrement. Nous sommes habitués à travailler dans le centre historique d'Aix-en-Provence… » (sans préciser le matériau).
- Les autres pages produit gardent provisoirement l'ancien tableau, à traiter page par page.

### 3.13 Chiffres : une seule page par type d'information (02/10/2026)

- **Accueil uniquement** : chiffres d'activité (2005 · 82 chantiers en 2025 · 1 027 fenêtres en 2025 · plus grand coulissant posé 12 m — remplace « baie 7,80 m SP10 » le 05/10/2026).
- **Professionnels** : engagements (48 h première réponse · 5 à 8 sem. de fabrication · 0 sous-traitance · 1 seul interlocuteur). Version « références de capacité » refusée par le client.
- **L'entreprise** : date de création 2005 · région d'intervention Provence-Alpes-Côte d'Azur · capital social 100 000 € (SAS) · atelier à Aix-en-Provence. « 28 rénovations en 2025 » retiré du site.

### 3.14 Page Baies vitrées et coulissants (02/10/2026, intégrée au site)

- Baies **en aluminium** (Laloi · Noralis · Novelis · K-Line) ; gamme bois possible **sur demande, rare**.
- **Pas de motorisation** des baies (ne pas la mentionner). **Seuil encastré** possible.
- Tableau de performances remplacé par « Les grandes ouvertures, notre spécialité » : 7,80 m (villa aux 31 menuiseries) · 6 m (Résidence Saint-Donat) · sans poteau (villa contemporaine, Céreste) ; chaque colonne renvoie au chantier.
- FAQ ajoutée : levage des vitrages lourds (mini-grue, nos propres équipes).
- Pied de page : lien « Nos avis Google » branché sur la fiche (kgmid=/g/1tjbbcnd).

### 3.15 Page Portes d'entrée (02/10/2026, intégrée au site)

- Matériaux : aluminium, bois, acier. **Jamais de porte d'entrée en PVC** ; portes de service PVC possibles (FAQ uniquement).
- Fabricants : Porte Gervais · Portes-EO · Zilten · Tordjman Métal · Technicdoor (orthographes confirmées) + fabrication atelier.
- Délais : 5 à 12 semaines. **Aucune mention de certification** (A2P, etc.).
- Section « chiffres » refusée par le client (pas pertinente) → remplacée par **« La porte qui signe votre façade »** : 3 photos d'exemples (Aluminium et frêne · **Sur pivot** · Acier vitrée) + carte « Et bien d'autres modèles » qui précise qu'il s'agit d'exemples parmi un large catalogue → lien devis.
- **Haut de page (demande client)** : pas de bandeau photo (le bandeau deux photos a été jugé « très moche ») ; la galerie de portes est placée directement sous le titre, **porte acier vitrée en premier**. Section « Nos réalisations / Posées par nos équipes » **supprimée sur cette page** (doublon avec la galerie, qui renvoie déjà aux chantiers). Photo de la famille Portes (accueil / Menuiseries) : porte acier vitrée, cadrée sur la porte.
- Photos à améliorer quand possible : porte sur pivot finie (actuelle prise en chantier), gros plan porte frêne, portes Gervais de Fos.
- Lien d'aperçu renouvelé le 02/10/2026 (l'ancien a expiré).

### 3.16 Page Volets (02/10/2026, intégrée au site)

- **Pas de volets en PVC.** Roulants motorisés **ou solaires** ; battants et persiennes bois ou alu ; coffres sur mesure faits à l'atelier.
- **Ne pas écrire « coffres jusqu'à 6 m »**, seulement « coffres sur mesure » (05/10/2026, retiré partout : Volets, accueil, entreprise). Le 6 m reste uniquement pour le **coulissant** de Saint-Donat (fait réel). **Volets roulants : 4,50 m de large maximum** → les mentions « volet roulant de 6 m / de même largeur » ont été retirées (Saint-Donat, Baies).
- Fabricants : volets roulants **Futurol · Sothoferm · David Fermeture** ; volets bois **France Volet** (ajoutés au bandeau du site).
- Délais 5 à 8 semaines (confirmé).
- Photo fournie par le client (persiennes bois, façade provençale, média ID 202, copie dans `photos/`) : grand visuel + 1er exemple.
- Tableau vide remplacé par la galerie « Des volets assortis à votre façade » (voir mise à jour du 05/10 ci-dessous).
- FAQ ajoutée : volets roulants solaires, volets assortis aux fenêtres.
- Photo persiennes **retouchée** (lumière, couleurs, netteté, rien d'ajouté ; média ID 204).
- 05/10/2026 : **galerie limitée à 2 catégories** : **Volet battant** (photo persiennes) et **Volet roulant** + carte « Et bien d'autres modèles » (3 colonnes). « Battants bois laqués » (Fos) retiré.
- Volet roulant : la photo envoyée (375 px, média ID 203) était trop floue → remplacée (voir ligne suivante).
- Réalisations de la page : « Maison provençale » retirée (aucun volet visible) et villa contemporaine de Céreste non plus (pas de volet visible) ni la villa dans la roche → **règle : sur la page Volets, n'afficher que des photos où un volet roulant ou battant est visible**. Réalisations limitées à 2 (Fos 12 logements, photo des battants verts ; Résidence Saint-Donat), affichées sur 2 colonnes ; « volets » retiré des produits des trois maisons. Carte « Volet roulant » : Saint-Donat jugée floue et mal cadrée → **photo d'illustration Unsplash** (Dominik Puskas, volet roulant anthracite, média ID 205, copie `photos/volet-roulant-illustration.jpg`), légendée « Photo d'illustration · D. Puskas / Unsplash ». À remplacer par une photo nette d'un chantier dès que le client en fournit une. Texte d'intro : « Deux grandes familles de volets. » Baies : la mention « volets roulants assortis » de Céreste est retirée.

### 3.17 Page Portes de garage (05/10/2026, intégrée au site)

- **Uniquement de l'aluminium** (pas d'acier). Enroulables (lames 77 mm), sectionnelles, battantes. Basculantes / latérales : ne pas les mentionner.
- Motorisation très fréquente, à la demande ; les sectionnelles peuvent rester manuelles.
- Fabricants : **France Volet · Futurol · Hörmann**, et d'autres selon le projet (Technicdoor / La Toulousaine retirés de cette page).
- Délais 5 à 8 semaines. Grandes largeurs, remplacement, portes de parking collectif.
- Tableau « Les données, pas des adjectifs » (client « pas fan ») remplacé par la galerie « Trois façons d'ouvrir votre garage » : Enroulable · Sectionnelle · Battante, visuels dessinés avec badge **« En chantier »** (« Nos chantiers sont en cours : les photos arrivent bientôt. ») + carte « Et bien d'autres modèles » (grandes largeurs, parking collectif, remplacement). À remplacer par les photos des chantiers en cours.
- FAQ : assortie aux fenêtres, motorisation, remplacement, parking collectif, délais.
- Grand visuel (en-tête) : porte de garage de la Maison provençale, conservé.
- **Section « Nos réalisations » retirée** de la page (05/10/2026) : aucune photo de réalisation hormis l'en-tête, à ajouter plus tard avec de plus belles photos.
- **Section « Les solutions possibles » retirée** aussi (05/10/2026) : la galerie « Trois façons d'ouvrir votre garage » présente déjà les types.

### 3.18 Page Portails, portillons et garde-corps (05/10/2026, intégrée au site)

- Portails coulissants et battants, portillons, **clôtures** et garde-corps ; **pas de claustras**.
- **Aluminium et acier** ; garde-corps possibles **en verre**.
- Fabricants : **La Toulousaine · Diaz · Jeld-Wen**.
- Portails **motorisés** ; interphone / visiophone possibles, **raccordements faits par l'électricien du client** (pas par l'entreprise).
- Délais 5 à 8 semaines. Portails de copropriété ; garde-corps aux normes, fiches techniques sur demande.
- Photos validées par le client : en-tête Résidence Saint-Donat (portail + portillon + clôture) ; tableau remplacé par la galerie « Vos extérieurs, dessinés avec la façade » : Portail et portillon (Saint-Donat) · Garde-corps barreaudé (villa contemporaine, Céreste, de nuit) · Garde-corps vitré (villa dans la roche, Marseille) + carte « Et bien d'autres modèles ».
- Réalisations : Résidence Saint-Donat · Villa dans la roche.
- FAQ : motorisation + interphone, garde-corps de balcon, normes, copropriétés, délais.

### 3.19 Page Pergolas et stores (05/10/2026, intégrée au site)

- Page **simple** : pergolas bioclimatiques, stores bannes, stores verticaux, brise-soleil et autres. **Alu et bois.** Le brise-soleil red cedar de la villa dans la roche est bien une réalisation de l'entreprise.
- **Ne pas citer de fabricants.** Délais 5 à 8 semaines.
- Comme Portes de garage : galerie « Vivre dehors, à l'ombre » (Pergola bioclimatique · Store banne · Store vertical) avec visuels dessinés **« En chantier »** + carte « Et bien d'autres modèles » (brise-soleil…) ; bas : « Matériaux : Aluminium · Bois ».
- Sections « Nos réalisations » et « Les solutions possibles » retirées ; en-tête : photo d'illustration pergola (Unsplash) conservée.
- FAQ : autorisation (déclaration préalable, à confirmer : l'entreprise monte-t-elle le dossier ?), délais.

### 3.20 Page L'entreprise (05/10/2026, intégrée au site)

- Fondateur et dirigeant actuel : **Régis Ombrouck** (création le 5 janvier 2005). Origine du nom : sans importance, non mentionnée.
- **Équipe de 3 poseurs** salariés ; « une équipe à taille humaine » (remplace « petite structure »).
- Atelier : modifications des menuiseries si nécessaire, fabrication de volets battants et de coffres de volets roulants, peinture et soudage. **Pas de photo** d'atelier ni d'équipe → illustration dessinée (4 savoir-faire) à la place de la photo.
- Zone : 80 % des chantiers dans les Bouches-du-Rhône (confirmé), « les autres dans les départements voisins ». Bureaux et atelier : accueil sur rendez-vous.
- Garanties : décennale Generali, « attestation fournie sur demande » (pas de n° de contrat) ; garanties fabricants « selon les produits et les composants » (pas de durées).
- Bandeau photo d'en-tête (villa contemporaine) **supprimé** à la demande du client → remplacé par le **logo mdp en blanc sur bandeau noir** (05/10/2026).

### 3.21 Réalisation « Appartement Joliette » · Marseille (05/10/2026, intégrée)

- Appartement au **6e étage**, quartier de la Joliette (Marseille) : **coulissant aluminium de 12 m assemblé sur place**. Chantier terminé, **pas de photo du produit fini** → photos **prises pendant la pose**, retouchées (lumière, couleurs, netteté, recadrage) **sans ajout ni suppression d'éléments** (médias 206 à 209, copies `photos/joliette-*`).
- Fiche `/realisations/appartement-joliette/`, titre **« Appartement Joliette »** · Marseille (le client n'aimait pas « Coulissant de 12 m ») ; en tête des réalisations de la page Baies ; 1re colonne « 12 m » de « Les grandes ouvertures, notre spécialité » (la colonne Saint-Donat 6 m est retirée : 12 m · 7,80 m · sans poteau).
- Filtre des réalisations renommé « Maisons, villas et appartements ».
- Client : **professionnel**, chantier de **rénovation**, **2024** (confirmé 05/10/2026). À remplacer par des photos du produit fini si le client en obtient.

### 3.22 Page Réalisations (05/10/2026)

- **Villa dans la roche en tête** (grande carte), puis l'ordre habituel.
- Note de travail « Filtres prévus… » retirée ; mention « photographe à créditer » masquée sur les fiches.
- **Filtres Neuf / Rénovation** ajoutés. Classés : Appartement Joliette = rénovation ; Villa dans la roche = **neuf** (correction client) ; Résidence Saint-Donat et Maison provençale = neuf. **Neuf aussi** (confirmé par le client sur photos) : Villa contemporaine, Villa des galandages, 12 logements Fos, Villa minimaliste, Maison à la porte de frêne.
- Champs inconnus (**commune, année**) **masqués** au lieu d'afficher « à fournir ».
- Noms jugés « moches » par le client, renommés : « Porte fabriquée à l'atelier » → **« Maison à la porte de frêne »** ; « Villa aux 31 menuiseries » → **« Villa des galandages »** (partout : fiches, pages Baies et Portes, pages privées SEO 194 et 197). Adresses `/realisations/porte-atelier/` et `/realisations/villa-31-menuiseries/` inchangées pour l'instant.

### 3.23 Portes d'entrée et atelier (05/10/2026, corrigé deux fois)

- Le client a d'abord indiqué ne pas fabriquer de portes, puis rectifié : **une porte d'entrée a bien été fabriquée à l'atelier** (porte aluminium RAL 7016 et frêne, « Maison à la porte de frêne »).
- Présentation retenue : **pièce unique**, pas une production courante. Page Portes : « sur catalogue ou sur mesure, jusqu'à la pièce unique fabriquée dans notre atelier » ; FAQ sur mesure : fabricants partenaires + « notre atelier peut aussi réaliser une pièce unique » ; galerie et fiche : « Fabriquée à l'atelier » ; accueil : photo de la porte rétablie ; descriptions Google 186 et 197 alignées.
- « fabrication atelier » n'apparaît plus dans la liste des fabricants ; délais : « 5 à 12 semaines selon le modèle et le fabricant ».

### 3.24 Devis : tableau « Vos menuiseries » (06/10/2026, intégré au site)

- Étape 1 : les pastilles « Menuiseries concernées » sont remplacées par un tableau **facultatif**, une ligne par menuiserie : **Produit · Matériau · Qté**, puis **Hauteur × Largeur en mm** (ordre du métier : hauteur d'abord, validé client) **· Couleur**. Bouton « + Ajouter une menuiserie » (30 lignes au plus), croix pour supprimer.
- Phrase : « Des cotes approximatives suffisent : nous prenons les mesures exactes lors de la visite technique. »
- Produits : fenêtre, porte-fenêtre, baie vitrée / coulissant, porte d'entrée, porte de service, volet battant, volet roulant, porte de garage, portail / portillon, garde-corps, pergola, store.
- Matériaux proposés selon le produit (validé client) :

| Produit | Matériaux |
|---|---|
| Fenêtre, porte-fenêtre, porte de service | PVC · Alu · Bois |
| Baie vitrée / coulissant | Alu · Bois (pas de PVC) |
| Porte d'entrée | Alu · Bois |
| Volet battant | Alu · Bois |
| Garde-corps | Alu · Verre |
| Pergola | Alu · Bois |
| Volet roulant, porte de garage, portail / portillon, store | pas de choix affiché |

- Venant d'une page produit, la 1re ligne est préremplie (ex. Baies vitrées → « Baie vitrée / coulissant »).
- E-mail reçu : tableau Qté · Produit · Matériau · Hauteur × Largeur · Couleur ; même récapitulatif dans « Demandes reçues ». Contrôle côté serveur : produits et matériaux limités à la liste.
- **Ordre validé (06/10/2026)** : « Vos menuiseries » → d'abord **« Déposer vos PDF »** (plans avec les cotes des menuiseries, ou liste détaillée des menuiseries souhaitées), puis un séparateur **« ou »**, puis **« Renseignez-les manuellement »** (le tableau). Plus aucune mention « Facultatif ». **PDF uniquement** (contrôle navigateur + serveur, JPG refusés), 5 fichiers, 15 Mo au total. La zone « Plans, photos, dossier » de l'étape 2 est supprimée.
- Champ « Votre projet » (étape 2) : exemple : « Ex. : maison de village, appartement au 2e étage, rez-de-chaussée sur rue, accès difficile… » (client, 06/10/2026).

### 3.25 Portes-fenêtres mises en avant (06/10/2026)

- Demande client : « on vend beaucoup de portes-fenêtres ». La catégorie s'appelle partout **« Fenêtres et portes-fenêtres »** : menu, pied de page, page Menuiseries, fil d'Ariane, FAQ, appel final, filtre Réalisations, produits des fiches réalisations.
- Ajouts : accroche de la famille, FAQ « remplacer des fenêtres et portes-fenêtres sans casser », accueil (« Fenêtres, portes-fenêtres, baies vitrées… »), carte matériau Aluminium, données structurées (`knowsAbout`), descriptions Google de l'accueil (page 179) et de Menuiseries (177).
- Devis : « Porte-fenêtre » est un produit à part entière dans le tableau (PVC · Alu · Bois).
- Chiffre d'accueil « 1 027 fenêtres posées en 2025 » : **fenêtres seules** (confirmé client), libellé inchangé.

### 3.26 Page Contact et e-mails (06/10/2026, intégré au site)

- **Carte supprimée** (pas de Google Maps, pas de question de cookies) → bouton **« Itinéraire »** (Google Maps, nouvel onglet) sous l'adresse.
- Bureaux : « **Uniquement sur rendez-vous.** Le plus souvent, c'est nous qui venons chez vous ou sur votre chantier. » (client : les clients peuvent venir sur rendez-vous, mais rien à montrer ; l'équipe préfère se déplacer). Intro : « Une question, un rendez-vous, un SAV ? » (plus de « rendez-vous à l'atelier »).
- **E-mail principal : contact@menuiseriedespennes.fr** (en-tête, menu et barre mobiles, appels finaux, données Google). **Les deux adresses** (contact@ + mdp13@hotmail.fr) sur la page Contact, l'encadré de la page Devis et le pied de page.
- Les formulaires continuent d'arriver sur **mdp13@hotmail.fr** (réglage `mail_to`, envoi testé le 01/10).
- All in One SEO : e-mail de l'entreprise → contact@ ; description de l'entreprise et description par défaut de l'accueil avec « portes-fenêtres ».

---

## 4. Points d'attention notés

- **Préférence DA du client (à confirmer à l'étape DA)** : garder du site actuel le côté très épuré, simple, facile à comprendre ; couleurs sobres, **fond blanc**, formes esthétiques.
- **Avis** : 9 avis à 4,2 = sous la barre locale (> 21 avis à ≥ 4,8 selon l'étude). Lancer la collecte d'avis dès maintenant.

- **Positionnement** : avec 80 % de pros et 70 % de neuf, le premium doit s'exprimer autant par la fiabilité, les délais et la capacité à tenir un chantier que par l'esthétique (à traiter à l'étape Accueil / DA).
- **Deux rôles du site** : les pros viennent surtout vérifier le sérieux (références, capacité) ; le trafic SEO viendra surtout des particuliers.
- **Photos** : prévoir désormais des photos « avant » et « pendant » sur chaque chantier (4-5 photos actuellement ; l'étude recommande 8-12 pour une page projet).
- **Secteur sauvegardé d'Aix** : le PVC y est proscrit (PSMV).

---

## 5. En attente

- [ ] **Plateforme** : nouveau site WordPress 7.1 sur Hostinger (https://menuiseriedespennes-fr-888371.hostingersite.com), quasi vide au 30/09/2026, thème « Hostinger AI theme ». Choix du thème / constructeur à trancher à l'étape développement. **Indexation du site de travail désactivée le 30/09/2026** (blog_public = 0, accord du client).
- [ ] **⚠ AU LANCEMENT : RÉACTIVER L'INDEXATION** (Réglages → Lecture, ou blog_public = 1) — demande explicite du client de ne pas l'oublier.

- [ ] Confirmation écrite du référencement patrimoine (Atelier du Patrimoine, Ville d'Aix).
- [ ] Harmoniser nom / adresse / téléphone / activité sur Google et les annuaires (PagesJaunes décrit du mobilier et de l'agencement intérieur).
- [ ] À rediscuter : l'extension « page locale Aix » (l'adresse étant à Aix, l'accueil et la fiche Google couvrent déjà Aix — risque de doublon).

- [ ] **Inventaire des chantiers** (version provisoire : [`INVENTAIRE-REALISATIONS.md`](./INVENTAIRE-REALISATIONS.md), 9 chantiers) des 2-3 dernières années (commune, produit, type de client) — à redemander au client ; conditionne pages locales et projets détaillés.
- [ ] Marques et gammes posées, statut de partenariat.
- [ ] Contenu du site actuel (non consultable depuis l'environnement de travail) — à fournir par copier-coller si besoin.

## 6. Prochaine étape proposée
Recueillir les réglages du client sur le prototype, puis textes définitifs page par page.

### 3.27 Relecture orthographique (06/10/2026)

- Tout le texte du site relu (24 pages, titres et descriptions Google, textes des e-mails envoyés aux clients), avec le correcteur LanguageTool puis une relecture manuelle.
- Corrigé : « Un, deux ou trois vantaux » ; porte Puyricard « Acier vitré », « … vitrage retardateur d'effraction, face au jardin » ; vitrage « Antelio » (nom du produit, sans accent ; fiche et description Google 197) ; « trois poseurs salariés et une conviction » ; liste des menuiseries des fiches réalisations en minuscules après le premier mot ; page Professionnels : liens renommés « Voir la maison à la porte de frêne », « Voir la Villa des galandages », légende « Pose en cours · Villa des galandages ».
- « cotes » (dimensions) s'écrit sans accent : conservé (validé client, « côte » = coteau, côte de bœuf).
- Reste en anglais : la page 404 (à refaire, prévu).

### 3.28 Boutons des formulaires invisibles : corrigé (06/10/2026)

- Signalé par le client : pas de bouton pour passer à l'étape 2 du devis. Cause : une règle de style générale (`.mdp button{background:none}`) effaçait le fond noir des boutons « pill » ; le texte blanc devenait invisible sur fond blanc. Touchait **« Continuer »** et **« Envoyer ma demande »** (Devis) et **« Envoyer »** (Contact).
- Corrigé dans `site.css` (fond rétabli pour tous les boutons pill) ; vérifié sur ordinateur et mobile : étape 1 → « Continuer » → étape 2 → « Envoyer ma demande ».
- À chaque modification des formulaires : vérifier visuellement leurs boutons.
- Contact (06/10/2026) : **réponse sous 72 heures** affichée dans l'introduction, dans le message de remerciement et dans l'e-mail de confirmation.
- **Devis aussi à 72 heures, partout** (06/10/2026, client) : accueil, pied de page, appels finaux de toutes les pages, page Devis (intro, encadré, remerciement), e-mail de confirmation, page Professionnels (chiffre « 72 h », étapes, encadré), étapes « Comment ça se passe », descriptions Google (179, 180, 182 et description par défaut). Les mentions « 48 h » plus haut dans ce cahier sont **remplacées par 72 h**.

### 3.29 Mentions légales, confidentialité, page 404 (validées et intégrées le 07/10/2026)

- Même mise en page que le site : grand titre, sommaire à gauche, sections à droite. Page 404 en français : « Cette page n'existe pas », boutons Accueil / Réalisations / Devis, liens vers les 7 familles.
- **Mentions légales** : éditeur (SAS, 100 000 €, siège, SIREN 480 377 308), directeur de la publication Régis Ombrouck, hébergeur Hostinger International Ltd (Larnaca, Chypre), assurance décennale Generali, médiation de la consommation, propriété intellectuelle, renvoi vers la confidentialité.
- **Confirmé par l'extrait Kbis (à jour au 23/12/2025) et le client** : 480 377 308 R.C.S. Aix-en-Provence ; SAS à associé unique, capital 100 000 € ; immatriculation 27/01/2005, début d'activité 05/01/2005 ; président : Régis Ombrouck ; TVA intracommunautaire **FR26480377308** (client).
- Nom du dirigeant : **Ombrouck** (avec c), confirmé par le client le 07/10/2026. Le Kbis écrit « OMBROUK » : erreur du registre, à faire rectifier par le client auprès du greffe d'Aix-en-Provence si besoin. Le site garde « Ombrouck ».
- Assurance décennale Generali : **contrat n° AL839752** (client, 06/10/2026).
- SIRET (en-tête des devis) : 480 377 308 00026, ajouté aux mentions légales.
- **Médiateur de la consommation : section retirée des mentions légales pour l'instant (client, 07/10/2026).** L'obligation d'adhérer à un médiateur (art. L.612-1 et L.616-1 du Code de la consommation) reste à régler par le client avec son comptable ; l'ajouter au site et aux devis dès qu'il est choisi. Ancienne mention : médiateur de la consommation (obligatoire pour les clients particuliers).
- Le Kbis n'est pas conservé dans le dépôt (données personnelles du dirigeant).
- **Confidentialité** : données des formulaires uniquement, finalités (devis, visite, suivi), accès (équipe, Hostinger, messagerie, Akismet), conservation (3 ans sans suite ; 10 ans clients), fichiers PDF supprimés du serveur après envoi, droits RGPD et CNIL.
- **Cookies** : « aucun cookie publicitaire ni de mesure d'audience, pas de bandeau ». Vrai seulement si, avant le lancement, on **désactive Hostinger Reach** et on **héberge les polices sur le site** (aujourd'hui chargées depuis Google). Sinon, adapter le texte.
- Intégration prévue : liens « Mentions légales · Confidentialité · Cookies » du pied de page (aujourd'hui non cliquables), puis retrait du script Tailwind.

- **Intégration (07/10/2026)** : thème `inc/legal.php` ; adresses `/mentions-legales/` (page WP 165, renommée « Mentions légales ») et `/confidentialite/` (nouvelle page privée 226) ; `404.php` refait (renvoie bien le code 404). Liens du pied de page actifs (« Cookies » → section cookies de la confidentialité). Titres et descriptions Google renseignés (165, 226).
- **Script Tailwind retiré** de toutes les pages (`functions.php`, `mdp_drop_tailwind`) ; vérifié : aucune page ne le charge, rendu identique.
- Pied de page mobile corrigé : la colonne de droite débordait de l'écran (longue adresse e-mail) ; le bloc coordonnées passe sur toute la largeur.
- **Fait le 07/10/2026 (accord client)** : extension **Hostinger Reach désactivée** ; **polices hébergées sur le site** (Inter Tight, Instrument Serif, JetBrains Mono, réduites aux caractères français : 90 Ko au total, dossier `fonts/` du dépôt, copiées une fois par le thème dans `wp-content/uploads/mdp-fonts/`, retour automatique à Google Fonts si la copie échoue). Plus aucun appel à Google Fonts, Google Tag Manager, Hostinger Reach ni Tailwind (vérifié sur 6 pages). La mention « aucun cookie publicitaire ni de mesure d'audience » de la page Confidentialité est exacte.
- À surveiller : si Site Kit (Google) est un jour configuré pour Analytics, il faudra un bandeau cookies et mettre à jour la page Confidentialité.

### 3.30 Objectif notes AIOSEO 90 à 100 (proposition validée le 07/10/2026, intégrée)

Détail et maquettes : `PROPOSITION-SEO-100.md`. Validé par le client avec trois précisions : « Nos chantiers avec fenêtres et portes-fenêtres. » (et équivalent par famille) ; **le devis est gratuit** (mention limitée à la FAQ du devis) ; nouvelle adresse et noindex acceptés.

- **Nouvelles adresses** (redirection 301 des anciennes, dans le thème) : `/entreprise/` → `/menuisier-aix-en-provence/` (le menu garde « L'entreprise ») ; `/realisations/villa-des-galandages/`, `/maison-a-la-porte-de-frene/`, `/maison-provencale/`, `/villa-minimaliste-puyricard/`. Pages privées renommées en conséquence (181, 194, 196, 197, 198).
- **Noindex** : Mentions légales (165) et Confidentialité (226).
- **Textes ajoutés** (uniquement à partir de faits déjà publiés) : phrase d'introduction sous le titre de chaque réalisation ; sous-titres « [Nom] en images » et « [Nom] : les menuiseries posées » (avec la présentation de chaque famille et un lien) ; phrase de contexte sur les cartes de la liste Réalisations, plus un court paragraphe sous « Toutes nos réalisations, par type de chantier » ; Devis : photo de chantier, « Votre devis en six étapes », FAQ (documents, zone, délais, gratuité) ; Contact : photo, « Contact et rendez-vous », « Où nous intervenons », « Un contact pour le service après-vente », six étapes ; L'entreprise : logo du bandeau en image avec texte alternatif.
- **Expressions-clés** : accueil « menuiseries extérieures », Menuiseries « menuiseries », produits = nom de la famille (fenêtres, baies vitrées, portes d'entrée, volets, portes de garage, portails, pergolas), réalisations = nom du chantier, Réalisations « réalisations », Professionnels « professionnels », L'entreprise « menuisier », Devis « devis », Contact « contact ».
- **Copie d'analyse AIOSEO** (outil `/wp-json/mdp/v1/seo-sync`, admin) : le texte de chaque page du thème est recopié dans sa page privée ; pied de page inclus (lien externe « Nos avis Google ») ; H1 du thème retiré (AIOSEO compte déjà le titre WordPress) ; titres de cartes (H3/H4) recopiés en gras ; premier vrai paragraphe placé en tête. **À relancer après toute modification de texte.** Toutes les pages indexables font au moins 300 mots.
- Limite connue : le critère orthographe d'AIOSEO compte les noms propres (Saint-Donat, Noralis, Generali…) comme fautes ; 100/100 exact n'est possible que sur les pages qui n'en contiennent pas.

- **Résultat du premier recalcul (07/10/2026)** : 89 à 97 sur les 19 pages recalculées (accueil 89, devis 97). Points restants : répartition de l'expression-clé dans le texte (longues suites de phrases sans l'expression, surtout en fin de page : appel final + pied de page), orthographe (noms propres et pied de page : environ −5 points sur toutes les pages, inévitable). Corrigés ensuite sans changement visible : titre Google de l'accueil raccourci (« Menuiseries extérieures à Aix-en-Provence »), descriptions Fenêtres et Pergolas allongées, texte alternatif « Nos réalisations : … » sur 5 des 10 cartes de la page Réalisations.
- **2e passe (maquette `maquette-seo-2e-passe.html` validée et intégrée le 07/10/2026)** : expression-clé répartie dans la page. Réalisations : étiquette « [Nom] · le projet », titre « D'autres chantiers comparables à la / aux / à l' [Nom]. » ; produits : phrase sous « Les solutions possibles » et sous « Deux chantiers, deux méthodes » ; Fenêtres, Baies vitrées, Portes d'entrée : nom de la famille dans une phrase existante ; accueil : « menuiseries extérieures » dans 3 phrases ; L'entreprise : « Un travail de menuisier : … », phrase sous les six étapes, « Un menuisier engagé après la pose. » ; Contact : phrase sous les six étapes ; étape 1 « Un premier contact par téléphone ou en ligne… » (partout) ; Professionnels : « Professionnels, envoyez-nous vos plans… » ; pied de page : « Menuisier à Aix-en-Provence : fourniture et pose… ».
- Copie d'analyse AIOSEO : les questions des FAQ sont désormais incluses ; sur les fiches de réalisations, le pied de page et les engagements de l'appel final (identiques sur tout le site) sont remplacés par le seul lien « Nos avis Google ». Le critère « 300 mots » ne compte pas dans la note SEO d'AIOSEO (seulement dans la partie lisibilité, déjà au maximum).
- **À surveiller (07/10/2026)** : extensions actives non prévues par le cahier des charges : MonsterInsights (non configuré, aucun suivi pour l'instant ; s'il est branché à Google Analytics, il faudra un bandeau cookies et modifier la page Confidentialité), OptinMonster, Broken Link Checker. Universally Language Translation (sélecteur de langue) désactivée le 07/10/2026 à la demande du client : le site est uniquement en français.
- **Densité (07/10/2026, accord client)** : AIOSEO plafonne l'expression-clé à environ 3 % du texte. Corrigé sur 3 pages : Volets (phrases ajoutées en 2e passe retirées pour cette famille, « Deux grandes familles. », « ceux qui conviennent ») ; 12 logements et Appartement Joliette (titre « D'autres chantiers du même type. » conservé, le nom figurant déjà dans le titre « Le projet »).

### 3.31 Mise en ligne (07/10/2026, demandée par le client)

- Domaine **menuiseriedespennes.fr** branché par le client sur le WordPress Hostinger (HTTPS actif, messagerie inchangée : MX Hostinger). WPVibe reconnecté sur le vrai domaine.
- **Sauvegarde complète faite par le client dans hPanel** avant publication.
- Thème `menuiserie-des-pennes` publié (remplace « Hostinger AI theme », qui reste installé).
- 24 pages du nouveau site publiées ; page d'accueil = page 179 (renommée « Accueil ») ; anciennes pages 163 à 176 (sauf 165) passées en brouillon, rien de supprimé.
- **Redirections 301** actives (thème, `mdp_legacy_map`) : 13 anciennes adresses (`/fenetres-haut-de-gamme`, `/nos-realisations`, `/contact-menuiserie-des-pennes`…) + `/entreprise/` et les 4 anciennes adresses de réalisations.
- **Indexation ouverte** (robots.txt sans blocage, pas de noindex) ; Mentions légales et Confidentialité en noindex ; plan du site AIOSEO = 23 pages du nouveau site.
- Vérifié : 25 adresses en 200, page inexistante en 404, 16 redirections en 301, aucune erreur JavaScript, rendu ordinateur et mobile.
- **Reste à faire** : test réel du formulaire de devis (réception de l'e-mail), déclaration du plan du site dans Google Search Console, suivi des notes AIOSEO après recalcul, choix du médiateur de la consommation, pages de démonstration de l'ancien constructeur (répondent 404, à vérifier dans Search Console).
- **Adresse officielle avec www (07/10/2026, demande client)** : le www pointait encore vers l'ancien site du constructeur Hostinger (supprimé ensuite par le client). WordPress basculé sur `https://www.menuiseriedespennes.fr` (remplacement des adresses dans toute la base, approuvé par le client) ; `menuiseriedespennes.fr` redirige en 301 vers le www (règle ajoutée dans `inc/router.php`, car le routeur du thème répond avant la redirection native de WordPress). Vérifié : adresses canoniques, plan du site et robots.txt en www ; anciennes adresses → nouvelles pages en www.
- **Cache CDN Hostinger (07/10/2026)** : l'accueil en www servait encore une copie de l'ancien site (Website Builder) gardée par le CDN Hostinger depuis environ 6 jours. Cache CDN vidé par le client dans hPanel ; vérifié : 45 essais sur 45 affichent le nouveau site.

### 3.32 Corrections demandées le 07/10/2026 (en attente : limite WPVibe atteinte, reprise le 08/10 vers 9 h 20)

- **Nom de la résidence : « Résidence Saint-Donat »** (et non « Sindona », erreur reprise de l'ancien site, corrigée dans tous les documents). À faire sur le site : textes du thème (fiche, cartes, textes alternatifs, pages Portails et Professionnels, données structurées), page WordPress 191 (titre), titre / description / expression-clé AIOSEO, adresse `/realisations/residence-saint-donat/` avec redirection 301 depuis `/realisations/residence-sindona/`, puis copie d'analyse AIOSEO et vérification.
- **Photo de la porte en frêne** (client, `photos/porte-entree-sur-mesure-alu-bois.jpg`, confirmée : porte de la « Maison à la porte de frêne ») : remplace la photo de la section « Atelier et savoir-faire » de l'accueil ; ajoutée aussi en tête de la fiche Maison à la porte de frêne et sur la carte « Fabriquée à l'atelier » de la page Portes d'entrée. Via brouillon + lien d'aperçu avant publication.
- **08/10/2026, brouillon prêt (en attente de validation)** : « Résidence Saint-Donat » dans tous les textes visibles (noms internes et noms de fichiers photo inchangés), adresse `/realisations/residence-saint-donat/` (301 depuis `residence-sindona`) ; photo client de la porte en frêne (média 382) à l'accueil (section Atelier), en 1re photo de la fiche Maison à la porte de frêne et sur la carte « Aluminium et frêne » de la page Portes d'entrée (ancienne photo gardée ailleurs) ; **notes internes de travail (`.todo`) masquées sur le site public** : la note « reconnaissance patrimoine d'Aix, après confirmation écrite » était visible sur l'accueil en ligne. Après publication : page WordPress 191 (titre + adresse) et AIOSEO à mettre à jour.
- **Publié le 08/10/2026 (validé par le client)** : thème publié, page 191 renommée « Résidence Saint-Donat » (adresse `residence-saint-donat`), titre et description AIOSEO mis à jour. Vérifié en ligne : aucun « Sindona » visible, ancienne adresse en 301, plan du site à jour, photo de la porte en frêne aux 3 emplacements, notes internes masquées. **Reste (quota WPVibe épuisé)** : expression-clé AIOSEO de la page 191 (« Résidence Saint-Donat ») et nouvelle copie d'analyse (seo-sync) ; retirer à terme les notes internes du code plutôt que les masquer.
- **09/10/2026** : le CDN Hostinger resservait d'anciennes copies (accueil vieux d'environ 45 h). Cache CDN vidé par le client ; vérifié : 10 pages × 6 essais, 60/60 à jour. **Règle : après chaque publication, vider le cache CDN dans hPanel (Performance › CDN)** ; le cache LiteSpeed est vidé automatiquement, pas celui du CDN (aucune commande disponible depuis WordPress).
- **09/10/2026, durée de cache CDN des pages limitée à 10 minutes (accord client)** : en-tête `Cache-Control: public, max-age=0, s-maxage=600` envoyé sur les pages publiques (pas pour les administrateurs connectés ni l'aperçu ; photos, polices et styles inchangés, cache 7 jours). Règle dans `inc/router.php`. **Résultat : le CDN Hostinger ignore cette consigne** (copies servies jusqu'à 20 min, en-tête retiré des réponses en cache). Réglage retiré le jour même ; on garde la règle « vider le cache CDN dans hPanel après chaque publication ».
- **12/10/2026, Search Console « Métadonnées d'image » (5 problèmes non critiques, page Villa dans la roche)** : les photos des fiches de réalisations (données structurées `CreativeWork`, `inc/schema.php`) avaient un `creator` sans type et pas de licence ni de crédit. Corrigé et publié (accord client) : `contentUrl`, `creator` (Organization, Menuiserie des Pennes), `creditText`, `copyrightNotice` « © Menuiserie des Pennes », `license` → mentions légales #propriete, `acquireLicensePage` → contact. Vérifié sur les 9 fiches. À faire par le client : vider le cache CDN, puis « Valider la correction » dans la Search Console.
- **12/10/2026** : expression-clé AIOSEO de la page 191 corrigée en « Résidence Saint-Donat » (route AIOSEO `POST /aioseo/v1/truseo/posts/191`, sans SQL) ; copie d'analyse resynchronisée (plus aucun « Sindona »). **Connexion WPVibe** : enregistrée sur `menuiseriedespennes.fr` (sans www) alors que WordPress répond en www → les opérations à approbation (SQL, search-replace) sont refusées (« signed approval does not match »). Lecture et édition du thème fonctionnent. Correctif à faire au besoin : retirer le site dans WPVibe et le reconnecter sur `https://www.menuiseriedespennes.fr`.
- **12/10/2026, connexion WPVibe refaite sur `https://www.menuiseriedespennes.fr`** (ancienne connexion sans www supprimée, nouvelle approuvée par le client). Test d'une opération à approbation réussi (remise à zéro de la note AIOSEO de la page 191, 1 ligne modifiée).
- **15/10/2026, accessibilité (accord client, image `accessibilite-avant-apres.png`)** : gris des petits libellés `--ink-3` #8A8F94 → #666B70 (contraste conforme) ; titres de colonnes du pied de page en `<p class="fh">` (même rendu, ordre des titres correct) ; menu mobile fermé rendu inerte (`inert`). Doré de marque (#C9AE84) volontairement conservé dans les titres et les libellés de la page Devis, bien que sous le seuil de contraste. Scores Lighthouse avant : SEO 100, bonnes pratiques 100, accessibilité 90.
- **19/10/2026** : notes internes supprimées du code (elles étaient seulement masquées et restaient lisibles par Google et les outils de lecture) : « reconnaissance patrimoine d'Aix, après confirmation écrite » (accueil), « Filtres prévus… » (Réalisations), « photographe à créditer · objectif 8 à 12 photos » (9 fiches). Vérifié sur les 25 pages : plus aucune note. Le référencement patrimoine reste désactivé dans le code jusqu'à confirmation écrite.

### 3.33 Nouvelle réalisation : Villa de plain-pied, Montagnac-Montpezat (30/10/2026, validée et publiée)
- Fiche `realisations/villa-montagnac-montpezat/`, maison neuve, particulier, 2026. Informations tirées du devis du client, qui n'est **ni publié ni conservé dans le dépôt** (aucun nom, prix ni lieu-dit sur le site).
- Posé : galandage et coulissants aluminium, fenêtres et portes-fenêtres PVC Noralis, volets roulants Futurol motorisés (aluminium), volets battants bois provençaux, porte d'entrée Gervais Electro, porte de garage enroulable, le tout en RAL 7016 (volets bois ton paille). 18 menuiseries.
- 5 photos recadrées et retouchées (plaques d'immatriculation retirées, données GPS supprimées), médias 398 à 402. Ajoutée aussi aux références de la page Portes de garage.
- Publiée le 30/10/2026 après sauvegarde du client. Page WordPress 403 (enfant de Réalisations, image à la une 398), seo-sync relancé, AIOSEO : titre « Villa de plain-pied à Montagnac-Montpezat : menuiseries », description, expression clé « Villa de plain-pied ». Vérifié en ligne : 5 photos, présente dans Réalisations et dans le plan du site. Reste au client : vider le cache CDN.

### 3.34 Check-up et netteté des images (30/10/2026)
- **Cause principale du flou** : l'optimisation d'images du CDN Hostinger réduisait toutes les photos à 1600 px de large (et les recompressait), même quand l'original faisait 2560 px. **Désactivée par le client dans hPanel le 30/10/2026** : les originaux sont désormais servis en taille réelle (vérifié). Mesurer l'impact sur le score de vitesse.
- **18 photos améliorées par IA** (Real-ESRGAN, sur nos machines, mélange 65 % IA / 35 % original pour garder les textures, aucun élément ajouté ni retiré) : les plus petites (terrasse Villa dans la roche 567 px, Céreste tour et angle 1152 px, plan porte de frêne, 2 photos Montagnac), les plus molles (bardage et « avant » Villa dans la roche, porte biométrique, chantier porte de frêne, porte acier Puyricard, volets Fos) et les bandeaux (Saint-Donat, Villa dans la roche, Maison provençale, porte de frêne atelier, Céreste nuit et façade). Médias 421 à 438, fichiers dans `photos/hd/`, comparatif `images-nettete-avant-apres.jpg`. Originaux conservés dans la médiathèque (retour arrière possible en remettant les anciens chemins dans `mdp_images()`).
- Brouillon vérifié sur les 24 pages : 18 photos HD en place, aucune image cassée, toutes avec tailles responsives.
- **Suite (30/10/2026, « encore des photos pixélisées »)** : vraie cause trouvée. WordPress annonce aux navigateurs une largeur d'affichage (`sizes`) qui ignore le recadrage `object-fit: cover` ; dans un cadre plus haut que la photo (galerie 604×805, cartes de l'accueil, bandeau mobile), le navigateur chargeait une version bien trop petite (jusqu'à 300 px pour un cadre de 1000 px, agrandissement ×4,6). Correctif dans `assets/js/site.js` (« netteté des photos ») : chaque image annonce la largeur réellement nécessaire (cadre × proportions, cartes de l'accueil = largeur ouverte), mise à jour par `ResizeObserver`. 7 photos de plus passées en HD (portail et duplex Saint-Donat, garage Maison provençale, façade porte de frêne, Fos, Joliette, Montagnac ; médias 439 à 445). Mesure sur 24 pages : plus aucun agrandissement sur écran d'ordinateur standard ; au plus ×1,8 sur téléphone (photos panoramiques de Céreste et Puyricard recadrées en hauteur). Comparatif : `images-pixelisation-avant-apres.jpg`.
- **Check-up complet (30/10/2026, publié après sauvegarde du client)** sur le brouillon, 26 pages × 5 écrans (grand écran 1920, ordinateur 1440, Retina, tablette, téléphone) : 0 image cassée, 0 erreur, tous les textes alternatifs présents. Ajustements : densité plafonnée à 2× sur téléphone (`site.js`) ; grandes photos du haut de page avec taille annoncée dès le HTML (`mdp_img`, `sizes="(max-width: 760px) 250vw, 130vw"`) pour éviter un double téléchargement. Résultat : plus aucune photo affichée avec moins d'un pixel source par pixel d'écran (seule exception : la façade de Céreste sur tablette, ×1,04, invisible). Lighthouse sur le brouillon : mobile 94, ordinateur 98. Pistes : réactiver une conversion WebP sans limite de taille (LiteSpeed/QUIC.cloud) pour alléger le poids ; ne plus recadrer les photos panoramiques en cadre vertical dans les galeries.
- **Incident** : le premier passage du check-up (environ 130 chargements de pages en quelques minutes, images en pleine taille) a saturé l'hébergement : site en erreur 504 pendant environ 1 minute (10 h 24), rétabli seul. Passages suivants espacés.

### 3.35 Nouvelle réalisation : Centre historique d’Aix (25/11/2026, publiée après sauvegarde du client)
- Fiche `realisations/centre-historique-aix/` regroupant les chantiers du centre historique (choix du client) : rénovation, client professionnel, sans année affichée. Posé : fenêtres bois, persiennes bois, portes de garage battantes (réponses du client).
- 5 photos : panneaux de vente d'une agence (numéros de téléphone), plaques de rue et numéros d'immeuble masqués ; véhicules et panneau d’affichage recadrés ; photo rue du Griffon recadrée au-dessus du panneau et agrandie par IA. Médias 465 à 469, fichiers dans `photos/aix/`. Aucune adresse ni nom de rue sur la fiche.
- Ajoutée en tête des références de la page Volets. Pas de mention « patrimoine de la Ville d'Aix » (règle inchangée).
- Après publication : page WordPress enfant de Réalisations, seo-sync, titre/description/expression clé AIOSEO, purge CDN.
- Centre historique d'Aix, suite : photos remplacées par des versions HD (lumière équilibrée, verticales redressées sur 2 façades, agrandissement IA ×4, car les fichiers reçus étaient compressés par une messagerie et le client n'a pas les originaux). Médias 470 à 474, fichiers `photos/aix/hd/`. Conseil donné : envoyer les prochaines photos en « Taille réelle ».
- Centre historique d'Aix publié le 25/11/2026 : page WordPress 475 (enfant de Réalisations, image à la une 470), seo-sync relancé, AIOSEO : titre « Menuiserie centre historique d’Aix : fenêtres et persiennes bois », description, expression clé « centre historique d’Aix ». Vérifié en ligne : 5 photos HD, carte dans Réalisations et page Volets, présente dans le plan du site. Reste au client : vider le cache CDN.
- **Correction client (25/11/2026)** : le grand bâtiment aux persiennes vertes n'est pas un hôtel particulier mais un **centre médical**. Corrigé dans la fiche (« Des immeubles anciens et un centre médical… rénovés pour des clients professionnels »), dans les textes alternatifs (médias 465 et 470), et photo remise en ligne sous un nom de fichier correct (média 498, aussi image à la une de la page 475). Publié le 25/11/2026 après sauvegarde du client, seo-sync relancé.

### 3.36 Maquette 3D « coupe de fenêtre bois » sur la page Fenêtres (26/11/2026, publiée après sauvegarde du client)
- Fichier fourni par le client, adapté : palette et polices du site, aucune marque citée (choix du client : mentions « Natura », « Menuiseries Combes » et « Groupe Lorillard » retirées), « garantie 12 ans » précisée en « garantie fabricant jusqu’à 12 ans », cadrage adapté aux écrans en hauteur, `noindex` sur le fichier seul.
- Thème : `assets/3d/fenetre-bois-3d.html` (copie dans `maquettes/`), section « La fenêtre bois, pièce par pièce. » dans `mdp_page_product()` pour `fenetres` uniquement, cadre `iframe` chargé à l'approche (`loading="lazy"`, aucun effet sur la vitesse du haut de page) ; hauteur ajustée par message (`site.js`) pour l'affichage empilé sur téléphone. Bibliothèque three.js r128 (cdnjs + jsdelivr).
- **26/11/2026, 2e maquette « Battement à mouton et gueule de loup »** (fournie par le client, artefact claude.ai) ajoutée dans le même cadre, avec deux onglets (« Coupe de fenêtre » / « Battement à mouton ») et un bouton « Peint ». Toutes les marques et gammes retirées (Lorillard, Combes, Terra, Haussmannia), ainsi que les performances qui leur étaient attribuées ; note : « Schéma de principe : proportions indicatives, non contractuel. ». Texte de la section mis à jour. Publié le 26/11/2026 après sauvegarde du client, vérifié en ligne.

### 3.37 Nouvelle réalisation : Appartement au 5e étage, Aix-en-Provence (07/12/2026, publiée après sauvegarde et validation du client)
- Particulier, périphérie d'Aix, 5e étage, rénovation. Posé (infos du client) : coulissant aluminium RAL 7016 (4 vantaux) à la place de portes-fenêtres bois ; porte d'entrée bicolore (noire côté palier, blanche côté intérieur, judas optique) ; volet roulant neuf dans le coffre existant. La cause du remplacement de la porte (intervention des pompiers) n'est volontairement pas citée sur le site.
- Photos : 3 « avant » et 5 « après » fournies ; reflet de deux personnes dans un miroir flouté ; 8 photos agrandies par IA. Médias 512 à 519, fichiers `photos/appartement-aix/`, comparatif `renovation-aix-avant-apres.jpg`.
- Nouveau dans le thème : paires « avant / après » côte à côte sur les fiches (`'pairs'` dans `mdp_projects()`, rendu dans `mdp_page_project()`, styles `.avap`), car les prises de vue avant et après ne sont pas cadrées pareil (le curseur avant/après existant suppose deux photos superposables).
- Fiche `realisations/appartement-aix-5e-etage/`. Après publication : page WordPress, seo-sync, AIOSEO, purge CDN.
- 07/12/2026, demande du client : miroir de l'entrée flouté aussi sur la photo « après » (et entièrement sur la photo « avant »). Nouvelles photos médias 520 (après) et 521 (avant) ; anciennes versions (médias 516 et 517) supprimées de la médiathèque, plus accessibles en ligne (404). Copies conservées dans `photos/appartement-aix/`.
- **07/12/2026, photos « après » retouchées avant envoi** : la première photo « après » de la porte côté intérieur (PNG 1086×1448) ne correspondait pas au chantier réel (interphone, clés, diffuseur différents de la réalité), signe d'une retouche automatique par une application avant réception. Le client a fourni la photo réelle : utilisée telle quelle (média 522), seul le miroir est flouté (accord du client), sans agrandissement IA. Les 5 autres photos « après » (même format PNG) sont peut-être retouchées elles aussi : originaux demandés au client ; **fiche à ne pas publier** avant des photos fidèles. Règle confirmée par le client : toujours demander avant de retoucher, recadrer ou supprimer une photo.
- Publiée le 07/12/2026 : le client a validé la fiche avec les photos « après » restantes. Première tentative interrompue par une panne passagère de la base de données de l'hébergeur (environ 20 s, 14 h 00), rien n'avait été modifié ; seconde tentative réussie. Page WordPress 523 (enfant de Réalisations, image à la une 512), seo-sync relancé, AIOSEO : titre « Rénovation appartement Aix : coulissant alu RAL 7016 », description, expression clé « rénovation appartement Aix ». Vérifié en ligne : fiche, carte dans Réalisations, plan du site. Reste au client : vider le cache CDN.
