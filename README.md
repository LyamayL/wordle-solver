# ⬛🟧🟩 Wordle Solver 🟩🟧⬛
### I - Présentations & motivations
### II - Comment ça marche & quelles sont les limites
### III - Comment l'utiliser


# I - Présentation & motivations
### Qu'est ce que Wordle ?
Wordle est un jeu de lettres créé par Josh Wardle et initialement publié indépendamment, avant d'être racheté par le _New York Times_ en 2022. Le concept se rapproche fortement du jeu télévisé *Motus* : il faut trouver chaque jour un mot de 5 lettres, en 6 essais maximum. À chaque tentative, un "feedback" nous est renvoyé pour chaque lettre, si celle-ci est verte, c'est qu'elle est bien placée, si elle est orange c'est qu'elle est bien présente dans le mot mais mal placée, et si elle est grise c'est que la lettre n'est pas présente dans le mot.

### Motivations
Le jeu, bien que très simple, a connu un très grand engouement à sa sortie. Étant personnellement très nul à celui-ci, je me suis demandé s'il était possible de faire un algo pour y jouer à ma place. L'idée était donc de développer un solver qui, à partir des retours obtenus après chaque tentative, puisse réduire progressivement le nombre de mots possibles et choisir les prochains essais de manière pertinente.

### Inspirations
Je me suis aidé de la vidéo du grand David Louapre de la chaîne Science Étonante qui avait traité le sujet il y a quelques années : https://www.youtube.com/watch?v=iw4_7ioHWF4

### Pourquoi Ocaml ?
D'abord parce que c'est très probablement le meilleur langage de programmation, mais aussi parce que j'avais un examen d'Ocaml juste au moment où j'ai eu l'idée du solver, ce qui m'a permis de réviser.

# II - Comment ça marche et quelles sont les limites ?
### Jeu de données
Pour mener à bien ce projet j'avais besoin d'un certain nombre de mots en 5 lettres. J'ai donc utilisé une liste fournie par lexique.org, que j'ai parsée à l'aide du fichier python ```scripts/prepare.py```.

Le fichier initial récupéré est un ```tsv``` présent dans le dossier ```data```. La liste finale de mots est dans le ```txt``` du même dossier.

### Matching, théorie de l'information & entropie de Shannon
Les mathématiques m'ont été d'une grande aide, plus particulièrement la théorie de l'information et l'entropie de Shannon. Ce dernier élément nous permet de calculer la quantité moyenne d'informations qu'un mot nous apporte. Voilà les étapes de l'algorithme :

##### Étape 1 - Premier mot
D'abord le joueur entre son premier mot 

##### Étape 2 - Feedback
Le joueur entre le feedback associé (2 pour vert, 1 pour orange et 0 pour gris). Attention, aucune gestion d'erreur n'est faite

##### Étape 3 - Filtrage
On compare tous les mots restants dans notre liste de candidats. Si le mot tenté produit un feedback $F$, on simule ce même feedback en considérant successivement chaque candidat comme étant le mot recherché. On conserve alors uniquement les mots qui produisent exactement le même feedback $F$. 

##### Étape 4 - Sélection
On passe ensuite à l'étape la plus dure : la sélection.

Pour chaque mot candidat $M$, on simule son utilisation comme proposition face à l'ensemble des réponses encore possibles. On regroupe ensuite les réponses selon le feedback qu'elles produiraient.

On regroupe les mêmes feedbacks par ensembles. On appelle $E_{k}$ l'ensemble des mots candidats associés au même feedback $k$ sur une simulation, pour $1\leq k \leq n$ (dans $\mathbb{N}$).

On appelle $\omega_{k}$ le nombre d'éléments de $E_{k}$. 
On appelle $\Omega$ le nombre :
$$
\Omega = \sum_{k=1}^n \omega_{k} = \lvert C \rvert
$$
Où $C$ désigne l'ensemble des candidats restants.

Chaque $E_{k}$ possède une probabilité $p_{k} = \frac{\omega_{k}}{\Omega}$ d'apparaître, en supposant que chaque mot peut être le mot recherché de manière équiprobable.

On calcule ensuite la quantité d'information moyenne que nous rapporte un mot, c'est à dire son entropie, grâce à la formule de Shannon
$$
H(X) = -\sum_{k=1}^{n}p_{k} \cdot \log_{2}(p_{k})
$$
Où $X$ représente la variable aléatoire correspondant au feedback obtenu après une proposition, et $H(X)$ son entropie.

On répète cette opération pour chacun des mots candidats, et on prend enfin celui qui possède l'entropie la plus élevée, car c'est celui qui nous rapporte le plus d'informations en moyenne.

On retourne ensuite à l'étape 2, jusqu'à ce que victoire s'en suive.

### Peut-on réellement gagner à chaque fois ?
##### Limites de Wordle
Le problème de ma liste de mots est qu'il y en a 6716, et que le jeu "Le Mot" (Wordle mais en français) ne possède pas une liste aussi longue. Ainsi, il est très courant que lorsque l'on tente de jouer avec mon algorithme, celui-ci propose un mot non-accepté par Le Mot. J'ai donc décidé de recoder leur site, en choisissant à chaque refresh un mot aléatoire de ma liste

##### Limites de mon approche
Le mot « LAINE » constitue un cas particulier. Plusieurs mots partageant la terminaison « -AINE » peuvent produire des retours identiques, ce qui empêche parfois l'algorithme de les départager. Dans ces situations, l'information obtenue ne suffit plus à identifier le mot recherché, la résolution peut donc dépendre du hasard et de l'ordre dans lequel l'algorithme traite les candidats.

Laine est le seul mot que je connaisse de ce type pour le moment, ne vous inquiétez pas ça marche quand même bien :)

# III - Comment utiliser ?
### Lancer
Le site se trouve dans ```wordle/```, je vous invite à l'ouvrir sous ```LiveServer``` sous ```VSCode``` car le JS a besoin de lire dans un fichier local.

L'algorithme principal nécessite OCaml, il ne peut se lancer que depuis le répertoire ```scripts```.
```Bash
cd scripts # D'abord
./main # Ensuite
```

### Entrées (premier mot et feedback)
Pour entrer votre premier mot, veillez à le mettre en majuscules, j'ai eu la flemme de faire une fonction d'ignorage de casse. 

Pour le feedback :
🟩 devient 2
🟧 devient 1
⬛ devient 0

Pas d'espace entre les chiffres. Attention, aucun contrôle d'erreur n'est fait, si vous vous plantez, le programme fait de même....

Amusez-vous bien :)
