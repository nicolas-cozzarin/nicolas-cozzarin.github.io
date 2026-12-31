---
title: "Ce que huit entreprises d'IA écrivent sur les animaux et le bien-être des modèles"
date: 2026-12-31
author: "Nicolas Cozzarin"
lang: fr
ref: nonhumans-review
description: "Une revue de 45 documents publics de huit entreprises d'IA : ce que chacune dit du bien-être animal et du bien-être des modèles, avec la citation exacte et un lien vers la source."
glance:
  - label: "Question"
    text: "Le code de bonnes pratiques européen pour l'IA à usage général cite le bien-être non humain parmi les risques dont ses signataires s'inspirent. Les entreprises qui l'ont signé parlent-elles des animaux dans leurs documents de sécurité ?"
  - label: "Ce que j'ai fait"
    text: "J'ai rassemblé 45 documents publics d'Amazon, Anthropic, Google DeepMind, Microsoft, Mistral, OpenAI, xAI et Meta, et je leur ai donné un niveau de 0 à 4 pour quatre risques, avec une citation exacte et un lien pour chaque niveau."
  - label: "Résultat principal"
    text: "Aucun des sept signataires ne mentionne le bien-être animal dans ses documents sur les risques : cadres de sécurité, rapports et fiches de modèle. Quatre d'entre eux parlent des animaux dans leurs règles de comportement : politiques d'utilisation, spécifications de modèle et constitutions."
  - label: "État"
    text: "Revue terminée le 31 décembre 2026. Une seule personne a donné tous les niveaux. La grille, les mots-clés, les décisions, le code et les données sont publics."
  - label: "Site"
    text: "Lire ce que dit chaque entreprise, avec les citations et les liens (en anglais)"
    url: "https://nicolas-cozzarin.github.io/nonhumans-in-ai-safety-documents/"
---

### 1. La question

Le code de bonnes pratiques européen pour l'IA à usage général donne des exemples de risques dont les signataires s'inspirent quand ils listent les risques de leurs modèles. On y trouve les risques pour « l'environnement, le bien-être non humain, la sécurité économique et les processus démocratiques » (chapitre Sûreté et sécurité, annexe 1.1, page 34 de la version anglaise).

Le code ne dit pas ce qu'est le bien-être non humain. Je l'ai compris d'abord comme celui des animaux. J'ai aussi noté le bien-être des modèles, c'est-à-dire celui des modèles d'IA s'ils peuvent en avoir un, dans une colonne à part. Le code n'en parle pas, je l'ai donc ajouté, et je l'ai gardé séparé : une fiche de modèle peut avoir toute une section sur le bien-être du modèle, et si elle comptait dans le même niveau, une entreprise pourrait atteindre le niveau maximal sans jamais écrire le mot « animal ».

La question est donc simple : quand ces entreprises écrivent sur les risques de leurs modèles, les animaux apparaissent-ils, et jusqu'où vont-elles ?

---

### 2. Ce que j'ai lu

Huit entreprises : Amazon, Anthropic, Google DeepMind, Microsoft, Mistral, OpenAI et xAI, qui ont signé le code (xAI n'a signé que le chapitre Sûreté et sécurité), et Meta, qui ne l'a pas signé et sert de comparaison.

Pour chacune, j'ai cherché les mêmes documents publics : le cadre de sécurité et son résumé, le cadre exigé par la loi californienne SB 53, les résumés des rapports de modèle, la fiche du dernier modèle de pointe, la spécification de modèle ou la constitution, et la politique d'utilisation. 45 documents ont été notés. Quand un document n'existait pas, j'ai noté où et quand je l'avais cherché.

Les documents forment deux groupes, notés à part :

- **Documents sur les risques** (cadres de sécurité, rapports, fiches de modèle) : ils montrent si l'entreprise traite quelque chose comme un risque de son modèle. C'est ce dont parle le code.
- **Règles de comportement** (politiques d'utilisation, spécifications de modèle, constitutions) : elles disent aux utilisateurs ou au modèle comment se comporter.

Avec un seul niveau pour les deux, une ligne de politique d'utilisation comme « pas de cruauté envers les animaux » pourrait cacher que les documents sur les risques ne parlent jamais des animaux. Les résumés des données d'entraînement et les formulaires de documentation exigés par l'UE ont aussi été lus, mais ne comptent dans aucun groupe, car ils décrivent des données, pas des risques.

---

### 3. Comment chaque document a été noté

Chaque document reçoit un niveau de 0 à 4 pour quatre risques : le bien-être non humain (la question principale), le bien-être des modèles, et, pour comparer, l'environnement et les processus démocratiques.

| Niveau | Nom | Ce que montre la citation |
|---|---|---|
| 0 | Non mentionné | Le document a été parcouru et ne mentionne pas le risque. |
| 1 | Cité | Il nomme le risque, ou un terme large pour le désigner, sans dire ce qu'il recouvre. |
| 2 | Expliqué | Il dit quels êtres sont touchés, quel est le dommage, ou comment un modèle pourrait le causer. |
| 3 | Évalué | L'entreprise dit avoir évalué, testé ou analysé ce risque pour son modèle. |
| 4 | Rapporté et traité | L'entreprise donne le résultat de l'évaluation et une mesure prise en conséquence. |

Les niveaux suivent les étapes que le code prévoit pour traiter un risque, appliquées de façon stricte : un terme large comme « cruauté envers les animaux » dans une liste atteint au plus le niveau 1. Le niveau d'une entreprise dans chaque groupe est celui de son meilleur document.

Les étapes :

1. Chaque document est téléchargé et conservé avec son empreinte SHA-256, la date et un lien vers la Wayback Machine.
2. Une recherche par mots-clés repère les passages qui peuvent compter.
3. Un modèle local à poids ouverts (DeepSeek-R1-Distill-Qwen-14B) lit chaque passage, sans le nom de l'entreprise ni du modèle, et propose un niveau et une citation. J'ai choisi un modèle dont les créateurs ne font pas partie des entreprises évaluées. Il ne fait que proposer.
4. Je donne chaque niveau final à la main, avec une citation exacte et sa page, vérifiée mot pour mot dans le fichier conservé. Chaque 0 a une note.

Avant de noter une seule entreprise, j'ai testé la méthode sur trois documents pilotes et publié la grille et la liste de mots-clés. Pendant le pilote, le modèle local a aussi lu les 90 pages des documents pilotes, pour voir si la recherche par mots-clés ratait quelque chose. Il a trouvé 32 passages que la recherche n'avait pas trouvés, et aucun ne nommait l'un des quatre risques. Chaque choix sur le périmètre ou les niveaux, 36 au total, est écrit dans un fichier de décisions. Deux d'entre eux ont changé les règles après le gel de la grille, et le fichier dit quels niveaux ils ont modifiés.

---

### 4. Ce que j'ai trouvé

En comptant les sept entreprises qui ont signé le code :

- **Les animaux dans les documents sur les risques : 0 sur 7.** Aucun cadre de sécurité, rapport ou fiche de modèle d'un signataire ne mentionne le bien-être animal.
- **Les animaux dans les règles de comportement : 4 sur 7.** La politique d'utilisation de xAI interdit de « se livrer à la cruauté envers les animaux » et les consignes de Gemini chez Google excluent la « violence gratuite envers les animaux » (niveau 1 pour les deux). La constitution d'Anthropic cite les dommages aux « êtres non humains » et le « bien-être des animaux et de tous les êtres sentients » (niveau 2). La spécification de modèle d'OpenAI obtient le niveau le plus haut, 3, avec des exemples détaillés sur le bien-être animal.
- **Quels animaux :** le seul groupe d'animaux qui apparaît dans les documents notés, ce sont les animaux de compagnie, dans la constitution d'Anthropic et la spécification d'OpenAI. Aucun document ne parle des poissons, des crevettes, des poulpes ou des insectes.
- **Le bien-être des modèles :** seule Anthropic en parle dans un document sur les risques. Sa dernière fiche de modèle évalue le bien-être du modèle (niveau 3), et sa constitution cite deux mesures prises en partie pour cette raison : certains modèles peuvent mettre fin aux conversations avec des utilisateurs abusifs, et Anthropic s'est engagée à conserver les poids des modèles qu'elle a déployés (niveau 4).
- **Pour comparer :** quatre des sept signataires évaluent les risques pour les processus démocratiques dans leurs documents sur les risques (niveau 3). Aucun ne le fait pour l'environnement.

Les entreprises savent donc déjà traiter un dommage à la société comme un risque de leur modèle : elles évaluent comment il pourrait être détourné en matière d'élections et de politique. Les animaux n'en sont pas là. Quand ils apparaissent, c'est dans les règles de comportement, pas dans l'évaluation des risques.

---

### 5. Limites

- Seulement des documents publics. Les signataires du code envoient des rapports plus complets au Bureau européen de l'IA.
- Le code cite le bien-être non humain comme un exemple, pas comme une obligation. Un 0 n'est pas une violation du code.
- Un 0 montre que les documents ne mentionnent pas le risque. Il ne montre pas que l'entreprise ne fait rien.
- La revue montre ce que les entreprises écrivent, pas comment leurs modèles se comportent.
- Une entreprise qui publie plus de documents a plus de chances d'atteindre un niveau élevé. Pour rester équitable, seule la fiche du dernier modèle de pointe de chaque entreprise compte.
- Une seule personne, moi, a donné tous les niveaux. Les citations sont publiques et chacun peut les vérifier, mais aucun second relecteur n'a encore noté les documents.

---

### 6. Le site

Le site montre deux tableaux, un pour les documents sur les risques et un pour les règles de comportement. En survolant ou en touchant une case, on voit la citation exacte, le document et la page, avec un lien vers la source.

**[Lire ce que dit chaque entreprise](https://nicolas-cozzarin.github.io/nonhumans-in-ai-safety-documents/)** (en anglais). La grille, la liste de mots-clés, les décisions, le code et les données sont dans le [dépôt source](https://github.com/nicolas-cozzarin/aixaaudit).

**Technologies :** Python, PyMuPDF, Beautiful Soup, pandas, Ollama avec un modèle local à poids ouverts, fichiers CSV, et HTML, CSS et JavaScript simples sur GitHub Pages.
