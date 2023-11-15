# TL;DR: résumé

Si vous utilisez la ligne de commande, vous gagneriez à utiliser un bon système d'invite de commande (« prompt ») au lieu de la configuration par défaut. Parmi les sept prompts les plus connus, certains sont mieux conçus et d'autres prennent mieux en charge certaines fonctionnalités.

Mes principales conclusions sont les suivantes :

- Si vous recherchez le système qui offre la meilleure expérience globale à l'utilisateur, vous devriez probablement utiliser Liquid Prompt.
- Si la faible latence est plus importante pour vous que les fonctionnalités, vous devriez miser sur PowerLevel10k.
- Si vous êtes un développeur qui jongle en permanence avec plusieurs jeux d'outils, Starship semble être la meilleure option pour vous.

Cet article est divisé en deux parties principales : la première introduit le sujet et présente les principales évaluations ; la deuxième partie entre dans les détails des designs et des fonctionnalités. Enfin, la conclusion donne des conseils sur le choix d'un prompt et propose quelques idées sur l'avenir des systèmes de prompts.


# Introduction

Avertissement : je suis l'auteur original de Liquid Prompt. Au début, j'ai fait cette étude approfondie pour savoir si je devais continuer à m'intéresser à Liquid Prompt ou passer à un autre système. Je vais essayer d'expliquer ici pourquoi je pense toujours que c'est l'un des meilleurs système de prompt du marché.

Tous les systèmes de prompt comparés ici sont de bons logiciels libres, je me concentrerai donc ici sur l'utilité de leurs fonctionnalités, plutôt que de m'attarder sur la qualité du code ou la facilité d'installation.


## Qu'est-ce qu'un prompt ?

Il existe deux types d'informaticien·ne·s : celleux qui utilisent la ligne de commande et celleux qui sont à la retraite. Même les développeurs qui adoptent des interfaces de développement très intégrées disposent d'une sorte de terminal dans certains panneaux de leur IDE. Qu'on le veuille ou non, l'interpréteur de commandes fait partie intégrante de la vie quotidienne de la plupart des personnes qui attendent de leur ordinateur qu'il travaille pour elles.

L'interpréteur de commandes (le « shell ») a accès à de nombreuses informations sur l'ordinateur. Et la plupart de ces informations concernent l'état actuel de l'environnement de travail, ce qui est du plus haut intérêt pour l'utilisateur. Cependant, par défaut, le shell n'affiche que très peu d'informations, à moins que vous ne les demandiez expressément. En outre, le seul endroit de l'écran disponible pour l'affichage permanent de quoi que ce soit est le prompt.

Le prompt est cette chaine de caractères affichée juste devant la ligne où vous tapez vos commandes. Dans la configuration par défaut la plus courante, elle n'affiche que trois informations : l'utilisateur, le nom d'hôte et le chemin d'accès `user@hostname:path $ `.

Mais il peut en afficher davantage ! C'est l'objectif des systèmes de prompt. Ces prompts (pour faire court) ajoutent en fait beaucoup d'informations à cette partie de la ligne de commande. Par exemple, la fonctionnalité la plus courante est d'afficher l'état du dépôt Git dans lequel se trouve l'utilisateur.


## Les concurrents

Comme c'est souvent le cas avec les logiciels destinés aux utilisateurs chevronnés, le marché est très fragmenté : il existe une tonne de prompts disponibles. Beaucoup de gens semblent aimer programmer leur prompt à partir de zéro et le déposer sur GitHub.

Dans le cadre de cet article, je n'ai pris en compte que 7 prompts. Parmi les plus populaires, d'après le nombre d'articles de fans trouvés par Google et d'après les étoiles sur GitHub :

- [PowerLevel10k](https://github.com/romkatv/powerlevel10k), le plus populaire,
- [Starship](https://github.com/starship/starship), celui programmé en Rust, et [Spaceship](https://github.com/spaceship-prompt/spaceship-prompt), son origine (dans ce qui suit, les deux sont considérés comme un seul système, étant donné leur similarité, mais vous voudrez probablement utiliser Starship de toute façon),
- [Powerline](https://github.com/powerline/powerline), qui fait des lignes de statut,
- [Pure](https://github.com/sindresorhus/pure), le système minimal au succès surprenant,
- [Oh-My-Posh](https://ohmyposh.dev), le système portable,
- [Liquid Prompt](https://github.com/nojhan/liquidprompt), le plus ancien (historiquement parlant).

Il convient de noter que le nombre d'étoiles n'est pas nécessairement lié à l'âge du logiciel. Par exemple, Liquid Prompt a été lancé en 2010, tandis que Powerlevel* a été lancé en 2015 et Starship en 2019.


## Ce dont vous avez besoin, c'est de design de l'information

La raison d'être d'un prompt c'est qu'il est utile d'avoir un accès immédiat à l'état actuel du système. Le fait de voir un changement d'état à l'endroit même où l'utilisateur regarde habituellement est un très bon retour d'information sur ses actions. Mais, bien entendu, ce retour d'information ne doit pas entraver le travail de l'utilisateur.

Les états doivent être choisis et affichés en fonction de leur importance pour le travail de l'utilisateur. Plus précisément, un bon prompt est un prompt qui est :

- **focus** : il vise les états qui sont réellement utiles à l'utilisateur au cours d'une session de travail,
- **transparent** : il n'entraine pas de friction avec le processus de travail de l'utilisateur,
- **ciblé** : il vise des états qui peuvent changer d'eux-mêmes ou être changés par l'utilisateur,
- **mesuré** : il tient compte du fait que certains états changent moins souvent que d'autres (et évite ainsi d'être une simple collection d'états qui ne changent que rarement),
- **accentué** : il rend plus visible le retour d'information concernant les changements d'état les plus importants, tout en ne polluant pas la visibilité des états stables/anecdotiques,
- **configurable** : il est facile d'adapter immédiatement l'affichage des informations, si nécessaire.

En d'autres termes, un bon système d'alerte doit être bien conçu.

Mon évaluation de la conception générale des candidats est résumée dans le tableau suivant :

| Prompt        | Focus | Transparent | Ciblé | Mesuré | Accentué | Configurable |
| ------------- | ------- | -------- | ------ | -------- | ----------- | ------------ |
| Liquid Prompt | 🌟🌟🌟  |  ⭐⭐    |  ⭐⭐  |  🌟🌟🌟  |  🌟🌟🌟     |  🌟🌟🌟      |
| PowerLevel10k | ⭐⭐    |  🌟🌟🌟  |  ⭐⭐  |  ⭐⭐    |  ⭐⭐       |  ⭐⭐        |
| Oh-My-Posh    | ⭐⭐    |  ⭐⭐    |  ⭐⭐  |  ⭐⭐    |  ⭐         |  ⭐⭐        |
| Pure          | ⭐⭐    |  ⭐⭐    |  ⭐⭐  |  ⭐⭐    |  ⭐         |  ⭐⭐        |
| *ship         | ⭐      |  ⭐⭐    |  ⭐    |  ⭐      |  ⭐         |  ⭐⭐        |
| Powerline     | ⭐      |  ⭐⭐    |  ⭐    |  ⭐      |  ⭐         |  ⭐          |

La section « design » de l'article (voir ci-dessous) explique plus en détail pourquoi.


## Toutes les fonctionnalités ne naissent pas égales

Quels types de fonctionnalités nos six candidats proposent-ils ? On peut considérer six catégories (de la plus importante à la moins importante) :

- **l'essentiel du shell** : les fonctionnalités que l'on trouve habituellement dans un prompt classique (chemin, utilisateur, codes de sortie…), qui sont utiles au quotidien (tâches, capteurs, intégration de multiplexeurs…), ou qui sont généralement considérées comme importantes (thèmes…).
- le **gestion de version** : Git, Mercurial, etc.
- **environnements** : détection de configuration dynamique (virtual env, variables shell, conteneurs…).
- **versions des outils** : version actuelle d'outils spécifiques (langages de programmation, chaines de construction, outils…).
- **fonctions diverses** : fonctions liées au shell considérées comme moins importantes (réseau, titre du terminal, liens hypertextes…).
- **services** : services fonctionnant en permanence, en ligne ou sur la machine (musique, météo...).


Ces catégories sont délimitées en fonction de l'utilisation principale du terminal :
- Les fonctionnalités de la catégorie « l'essentiel du shell » sont celles dont vous aurez le plus souvent besoin, quoi que vous fassiez dans votre terminal.
- Si vous êtes programmeur, vous porterez une attention particulière aux catégories *gestion de version* et *environnements*.
- Si vous êtes développeur, la catégorie *version des outils* vous intéressera également.
- Si vous faites de l'administration système, la catégorie *divers* peut contenir des fonctionnalités marginalement intéressantes.
- Si vous avez besoin de fonctionnalités dans la catégorie des services, vous avez probablement mal compris ce qu'est une interface de ligne de commande, ou vous recherchez une barre d'état (ce qu'un système de prompt peut être).

Mon évaluation de la prise en charge globale de chaque ensemble de fonctionnalités est résumée dans le tableau suivant :

| Prompt        | Essentiels | Gestion de version | Environnements | Versions d'outils | Divers  | Services |
| ------------- | ---------- | --------------- | ------------ | -------- | ------ | -------- |
| Liquid Prompt | 🌟🌟🌟     | 🌟🌟🌟          | 🌟🌟🌟       | ⭐       | ⭐⭐   | _        |
| *ship         | ⭐⭐       | ⭐⭐            | 🌟🌟🌟       | 🌟🌟🌟   | ⭐     | _        |
| PowerLevel10k | ⭐⭐       | ⭐              | 🌟🌟🌟       | ⭐⭐     | ⭐⭐   | ⭐       |
| Oh-My-Posh    | ⭐         | ⭐⭐            | ⭐           | ⭐⭐     | ⭐     | ⭐⭐     |
| Powerline     | ⭐         | ⭐              | ⭐           | _        | ⭐⭐   | 🌟🌟🌟   |
| Pure          | ⭐         | ⭐              | _            | _        | _      | _        |


La section « fonctionnalités » ci-dessous explique en détail comment certains prompts prennent en charge certaines de ces catégories.

