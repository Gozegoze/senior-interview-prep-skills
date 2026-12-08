# Senior Interview Prep : un système de skills Claude pour préparer des entretiens seniors

[English version](README.md)

Trois skills Claude qui transforment la préparation d'un process de
recrutement senior (growth, marketing, general management) en une
méthode reproductible. Je les ai construits et utilisés pour mes propres
process. Cette version publique contient la méthode complète ; mon
contenu personnel (parcours, anecdotes, chiffres, process en cours) a
été retiré et remplacé par des gabarits et un exemple fictif.

**Voir l'output :** [`examples/demo-exemplia.html`](examples/demo-exemplia.html),
un process complet pour une entreprise imaginaire (FR/EN).

---

## Ce que contient le repo

```
fr/ et en/
├── senior-interview-prep/      la méthode : 10 étapes, de l'audit au bilan
├── star-interview/             la couche expérience : réponses STAR et simulation
│   └── references/
│       ├── profile.md          gabarit du profil (privé)
│       └── star-stories.md     gabarit du catalogue d'anecdotes + exemple fictif
└── interview-questions-to-ask/ les questions à poser, par round et par persona
examples/
└── demo-exemplia.html           exemple d'output, entreprise fictive
```

## La méthode en une phrase

Chaque étape produit un livrable : audit de l'entreprise, hypothèses
terrain, fiches interlocuteurs, positionnement, plan 90 jours, réponses
STAR calibrées par persona, questions à poser, bilan, puis
enrichissement de la base pour le process suivant.

---

## Les choix que j'ai faits, et pourquoi

### 1. Traiter le recrutement comme un process commercial
Un process senior ressemble à une vente complexe : plusieurs
décideurs, chacun avec ses critères, et une décision collective. J'ai
donc repris ce que je fais en B2B : comprendre le compte, cartographier
les interlocuteurs, adapter le message à chacun, préparer les objections.

### 2. Les STAR en dernier, jamais en premier
Le réflexe naturel est de préparer ses anecdotes d'abord. Je fais
l'inverse : sans savoir à qui on parle ni ce que l'entreprise doit
résoudre, une anecdote reste générique. Les étapes 1 à 4 donnent
l'angle ; les STAR arrivent à l'étape 6.

### 3. Séparer la méthode et les faits
C'est le choix structurant. La méthode (`senior-interview-prep`) ne
contient aucun fait sur moi. Les faits vivent dans une couche à part
(`star-interview`), documentés une fois avec leurs chiffres. La
méthode change l'angle et le registre d'une anecdote selon
l'interlocuteur, elle ne réécrit jamais le fait. Résultat : aucun
chiffre improvisé, et une méthode publiable telle quelle.

### 4. Un registre par interlocuteur
Six personas standard (TA, CEO, hiring manager, CSO, CPO, pair). Une
même anecdote existe en six versions : systèmes et diagnostic pour un
fondateur technique, preuve opérationnelle pour le hiring manager,
pipeline pour le CRO, cohérence et fiabilité pour la TA. L'exemple
fictif montre une anecdote déclinée en quatre versions.

### 5. Les données manquantes deviennent des questions
L'audit met en évidence ce qu'on n'a pas trouvé (rétention, CAC,
croissance réelle). Plutôt qu'un trou dans la préparation, c'est la
matière des meilleures questions : elles montrent qu'on a fait le
travail et créent un dialogue.

### 6. Des hypothèses faites pour être testées
« Je pense que X parce que Y, à valider en entretien. » La formulation
compte : on arrive avec des convictions, mais ouvertes. C'est ce qu'on
attend d'un leader dans ses 90 premiers jours, autant le montrer dès
l'entretien.

### 7. Le plan 90 jours : diagnostiquer avant de construire
Comprendre, tester, décider. Le premier mois ne livre rien d'autre
qu'un diagnostic. Les métriques de succès sont écrites avant chaque
test. C'est un choix de crédibilité : un plan qui promet des résultats
au mois 1 sans connaître l'entreprise n'est pas sérieux.

### 8. Des livrables interactifs, pas des notes
Chaque étape produit un outil HTML (audit à onglets, tableau STAR ×
persona, plan 90 jours). Il sert à se préparer, et il peut se montrer :
c'est une preuve de la façon de travailler, au-delà du discours.

### 9. Un système qui apprend
Après chaque entretien, l'étape 9 analyse la retranscription (ce qui a
marché, ce qui n'a pas marché, ce qu'on ne savait pas, le vrai motif
du résultat). L'étape 10 réinjecte les formulations testées en
conditions réelles et les nouvelles questions dans la couche
expérience. Chaque process prépare mieux le suivant.

### 10. Des règles de rigueur sur les chiffres
Un chiffre incertain est marqué « à confirmer » plutôt que tranché. Un
benchmark n'est cité que s'il a une source précise et applicable au
contexte (marché, stade, géographie, modèle). En entretien senior, un
chiffre faux coûte plus cher qu'un chiffre absent.

---

## Comment la méthode s'appuie sur mon expérience

La partie publique est la méthode. Ce qui la rend efficace pour moi,
c'est la couche privée qu'elle interroge. Voici ce qu'elle contient,
sans le contenu :

- **Un profil** : mon parcours poste par poste, avec taille d'équipe,
  périmètre et quelques chiffres clés par rôle.
- **Un catalogue d'une quinzaine d'anecdotes STAR**, chacune avec ses
  compétences testées, son contexte, ses chiffres « à placer » et son
  learning. Elles couvrent le scaling d'équipe, l'acquisition,
  l'international, le post-M&A, l'IA, l'échec et le rebond.
- **Des preuves tierces** : des verbatims courts de managers, pairs et
  personnes managées, tirés d'évaluations et de recommandations.
- **Mes axes de développement**, avec la preuve de progression, pour
  répondre à « votre principal défaut » sans esquiver.
- **Des règles personnelles**, issues de mes propres simulations : les
  réflexes qui reviennent sous pression et leur correctif. Les cinq
  règles d'or génériques du skill `star-interview` en viennent.
- **Un dossier de preuves brutes** (évaluations, comptes rendus de
  projets) consulté quand une question sort du catalogue.
- **Une banque de questions** reçues en entretien, chacune reliée à
  l'anecdote qui y répond le mieux.

Mon parcours mêle média, SaaS B2B en forte croissance, acquisition par
un grand groupe et ouverture de marchés européens. Cette diversité
explique deux choix de la méthode : le mapping par familles de
compétences (une question peut appeler plusieurs anecdotes possibles)
et la déclinaison par persona (la même expérience ne se raconte pas
pareil à un fondateur technique et à un directeur commercial).

Les gabarits `profile.md` et `star-stories.md` reprennent exactement
cette structure, pour que chacun puisse construire sa propre couche.

---

## Utiliser ces skills

1. Choisir la langue (`fr/` ou `en/`) et ajouter les trois dossiers
   comme skills dans Claude.
2. Remplir `star-interview/references/profile.md` et `star-stories.md`
   avec son propre parcours. C'est l'étape qui prend du temps, et celle
   qui fait toute la différence.
3. Démarrer un process : « Je passe un entretien chez X pour un poste
   de Y », avec la fiche de poste.
4. Après chaque entretien, partager la retranscription pour le bilan.

## Auteure

Göze Kaçmaz. Méthode partagée librement ; les gabarits sont faits pour
être copiés et adaptés.
