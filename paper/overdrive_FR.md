# Les experts comme preuves : ce que révèle la stabilisation d'un Mixture-of-Experts surchargé (Overdrive)

**Auteur :** Vincent Mathieu Malet (Cocofraise) · ORCID [0009-0003-9945-7296](https://orcid.org/0009-0003-9945-7296) · Chercheur indépendant · cocofraise974@gmail.com
**Statut :** v1 — papier autonome. Résultats internes (petit-n, panels appariés même-lot),
cadrés comme tels. Six blocs, en trois temps. La stabilisation, résultat empirique : le problème et son mécanisme (§1),
la méthode (§2), la stabilité et les bancs (§3). La thèse : la combinaison native est celle de vecteurs
qui se compensent, sous-optimaux lus comme des preuves, avec sa démonstration et ses mesures (§4). Les
champs ouverts : le routeur réentraîné, la fusion de plusieurs modèles, et pourquoi c'est possible (§5).
Puis la discussion et les limites (§6). Les ablations complètes et les variantes écartées sont en annexe B. Deux sortes d'énoncés sont tenues à part. Les **affirmations** sont la stabilisation : la casse sans correction, son mécanisme, la loi qui tient, et sa portée, une garantie de stabilité et non de qualité. Les **designs précurseurs**, en exploration, sont le comptage des votes, la compensation le long de la trajectoire, la preuve lue dans l'expert, la composition des preuves et les champs ouverts : leurs chiffres sont donnés tels qu'obtenus, sur de petits échantillons, et ne sont pas revendiqués.
**Implémentation :** retrofit sans entraînement sur un modèle MoE gelé — variables
d'environnement, zéro gradient. Elle vit dans une version de recherche de llama.cpp qui n'a pas
été publiée.

---

## Résumé

Augmenter à l'inférence le nombre d'experts actifs $k$ d'un Mixture-of-Experts au-delà de sa
valeur d'entraînement (le *top-k* natif) est une manière évidente de dépenser plus de calcul par
token sans toucher aux poids — mais la combinaison pondérée des sorties d'experts n'a jamais été
calibrée pour un $k$ plus grand : la masse se dilue (plate) ou se re-concentre trop brutalement
(falaise). Nous proposons une loi de concentration à un seul paramètre, $\gamma =
\log_{k_{\text{base}}}(k)$, appliquée aux poids de combinaison, qui **vaut exactement 1 au $k$
natif** et croît sous-linéairement au-delà. Le résultat d'origine, sur quatre questions longues : à
charge extrême ($k{=}128$ contre un natif $k_{\text{base}}{=}8$, $16\times$), une concentration
**plate** ($\gamma{=}1$, aucune reconcentration) casse la sortie (dégénérescence), une
concentration en **racine carrée** boucle, la concentration **logarithmique tient** — seule des
trois lois testées dont la sortie reste exploitable à cette charge. Une réplication sur un modèle
35B courant, raisonnement actif (§3.1), confirme la garantie de stabilité : à $k{=}128$ la loi garde
20 items exacts sur 20 et huit réponses longues sur huit cohérentes, là où la surcharge sans
correction tombe à 11 sur 20 et entre en boucle dure.

Mesuré sur les vrais poids du routeur et les vraies sorties d'experts (§1.2), le dégât est une
dilution : les sorties des experts sélectionnés sont quasi orthogonales, l'amplitude de la sortie ne
dépend que du nombre **effectif** d'experts, et le multiple du nombre effectif natif qui préserve le
mieux la sortie propre du modèle suit lui-même $\log_{k_{\text{base}}}(k)$. Le réglage de référence de
ce papier, la **loi mesurée** (§2), en découle : un exposant résolu **par token** pour cette cible,
complété par un gain — la racine carrée du même logarithme — qui ramène la sortie à l'amplitude
native ; sous l'exposant par token la cohérence est gardée à $k{=}128$, plus régulièrement (le gain
est mesuré à 64 experts), et comme les poids sont alors connus avant qu'aucun expert ne soit calculé,
seuls les experts qui portent du poids ont besoin de l'être. Le nombre d'experts est décidé d'abord,
à partir du routeur, et la loi s'applique à ce nombre : au nombre natif elle redonne le modèle natif,
et en dessous ou au-dessus l'exposant et le gain suivent. L'étape de déflation de redondance d'abord associée à la loi d'origine est écartée par les mêmes
mesures (§2.3, annexe B). La loi complète lit les sorties des experts comme des déplacements, norme et cosinus ensemble ; sa forme
scalaire, lue sur les seuls poids du routeur, en est l'approximation qui se calcule avant les experts,
et c'est avec elle que la plupart des mesures ont tourné. Enfin, nous
comptons les sorties des experts comme des preuves à part due, selon leur indépendance et leur
dépendance mesurées sur la direction et la norme ensemble, avec le même comptage appliqué à la
référence native (§4.1) ; hors ligne, il déplace la sortie là où est la dépendance, et sur un banc que
le natif ne résout pas entièrement il n'a jusqu'ici fait bouger le score que dans le bruit. Les affirmations de ce papier s'arrêtent avant ce comptage : à partir de lui, ce qui est rapporté relève de designs précurseurs en exploration, dont les chiffres sont donnés tels qu'obtenus et ne sont pas revendiqués. Lu à
modèle égal sur un texte écrit par le natif, le modèle surchargé est un peu plus sûr de ses choix,
d'environ 0,01 en probabilité, et aucune température ne reproduit sa distribution (§3.2). La combinaison native est celle de vecteurs
qui se compensent : le long de la trajectoire d'un token, une fois retiré son propre pas, un expert
natif ne va dans le sens du reste du chemin que dans 33 à 41 % des cas aux couches du milieu. Et le
poids du routeur n'est pas la meilleure preuve de la pertinence d'un expert : la position de l'entrée
par rapport aux clés de l'expert, lue sans aucun entraînement, la prédit mieux que lui pour les
experts ajoutés (corrélation de rang de 0,12 contre 0,08, écart de +0,04 [+0,03 ; +0,06], hors
échantillon, sur un seul texte) ; pour les experts natifs l'écart n'est pas établi (0,18 contre 0,15,
+0,04 [−0,01 ; +0,07]). Réunies, les deux preuves font mieux que le poids du routeur seul dans les deux cas (0,14 et 0,20). Prédire n'est pas employer : aucune règle qui se sert de cette preuve pour choisir ou repeser les experts n'a montré de gain à ce jour. Nous cadrons honnêtement ce que tout cela apporte : une **garantie de stabilité**, pas une loi de
qualité universelle. Sur un banc de raisonnement que le natif sature, lu en entier, le modèle
corrigé converge vers le natif sans casse, à un ou deux problèmes près. Savoir s'il peut répondre
mieux que le natif revient à un banc que le natif ne sature pas (§3.3). Sur un tel banc, à 16 experts et un passage par bras, la loi seule résout 68 problèmes sur 90 contre 74 pour le natif, et la loi avec le comptage en forme canonique par paire en résout 78 ; aucun des deux écarts n'est établi. Presque toutes les erreurs de tous les bras sont des raisonnements coupés au budget : ces scores mesurent la réussite sous ce budget (§3.3).

**Le papier en un coup d'œil.**

| | Quoi | Où |
|---|---|---|
| **Affirmations** | | |
| Établi | Sous la loi logarithmique, un modèle surchargé à seize fois son nombre natif d'experts reste cohérent là où l'absence de correction le casse. Le dégât est une dilution, et l'amplitude de la sortie découle du nombre effectif d'experts. | §1, §3.1 |
| La méthode | **Loi mesurée** : l'exposant est résolu par token et complété par un gain qui corrige l'effet du nombre d'experts sans regarder leurs directions. Le nombre est décidé d'abord et la loi s'y applique. Seuls les experts qui portent du poids sont calculés. La loi complète lit les sorties des experts au point de chute, norme et cosinus ensemble ; sa forme scalaire en est l'approximation sur le routeur. La déflation de redondance de la recette d'origine est écartée. | §2, annexe B |
| **Designs précurseurs, en exploration** | Chiffres donnés tels qu'obtenus, sur de petits échantillons ; non revendiqués. | |
| Ajouté | Les votes des experts sont comptés à part due, selon leur indépendance et leur dépendance, de la même façon pour la référence native. Hors ligne, la sortie se déplace là où est la dépendance. Sur AIME au nombre natif : 75 et 72 sur 90 contre 74, dans le bruit que donne un second tirage du natif (75, sept problèmes changés). À 16 experts, un passage par bras : 68 pour la loi seule, 78 avec le comptage en forme canonique par paire ; aucun des deux écarts n'est établi. | §4, §3.3 |
| Mesuré à modèle égal | Sur un texte écrit par le natif, le modèle surchargé est un peu plus sûr de ses choix (environ +0,01 en probabilité à 64 experts) et aucune température ne reproduit sa distribution. Sur des textes écrits par des humains, le sens n'est pas gardé.  | §3.2 |
| Mesuré hors ligne, sur un texte | Le long de la trajectoire d'un token, les experts natifs se compensent. La position de l'entrée par rapport aux clés d'un expert ajouté prédit sa pertinence mieux que le poids du routeur (0,12 contre 0,08). Dix-sept preuves en valent quatre indépendantes, et leur combinaison donne le même résultat sur quatre étages qu'à plat. | §4.4, §5.3 |
| Pas encore montré | Un gain de capacité. Sur MATH-500, que le natif sature : convergence au natif, pas de casse, à un ou deux problèmes près. Sur AIME : dans le bruit au nombre natif, aucun écart établi à 16 experts. Au-delà : réentraîner le routeur en surcouche, pour que chaque preuve soit évaluée seule. | §3.3, §5.1 |

---

**Place dans la série.** Ce travail, celui qui le précède et celui qui le suit partent d'un même constat : un modèle gelé contient plus que ce que sa lecture d'origine en tire. Aucun ne modifie les poids ; chacun change la façon de les lire. *Thinking in Place* (DOI [10.5281/zenodo.24507287](https://doi.org/10.5281/zenodo.24507287)) en est la mise en évidence la plus simple : relire sur place, à poids inchangés. Celui-ci le montre sur les experts d'un mélange d'experts, lus comme des preuves plutôt qu'additionnés comme des réponses. *Un modèle statistique de la réalité pour l'apprentissage automatique : modélisation du monde en marche avant, régression et prédiction* donne la méthode commune, la pesée par la preuve, et l'éprouve sur des mesures physiques avant de la poser sur un modèle de langage.

**Ce que ce papier emprunte à la toile, et ce qu'il n'en est pas**. Le comptage des votes à part due (§4.1) est l'opérateur de déflation dans sa forme de départ, lien ÷ (1 + recoupes), qui est l'approximation au premier ordre de l'estimateur des moindres carrés généralisés (§4.2). Ce papier n'est ni une implémentation de la toile du modèle de réalité, ni de sa résolution exacte par blocs de trois (k3), exacte à convergence (L'opérateur de déflation, §11). Il en mesure lui-même la raison sur ses données : l'inversion exacte y atteint la même précision que la forme canonique mais prend au bruit deux à quatre fois plus, et n'a pas de solution unique quand dix-sept preuves en valent quatre (§4.4) ; rétrécie vers une table de dépendance moyenne, elle redevient la meilleure (§4.2). Exacte sur un système bien posé, la résolution n'est utile que si la dépendance qu'on lui donne l'est aussi : c'est le rôle du seuil de bruit dans la toile, et du rétrécissement ici.

## 1. Le problème et son mécanisme

### 1.1 Le problème du top-k gonflé

Un routeur MoE sélectionne $k$ experts par token et combine leurs sorties par des poids issus
d'un softmax sur les logits de routage — $k$ est un hyperparamètre d'entraînement, gravé dans
les poids du modèle. Rien n'empêche, à l'inférence, de sélectionner plus d'experts ($k >
k_{\text{base}}$) : plus de calcul par token, à poids constants, aucun re-entraînement. Mais la
distribution de poids que le modèle a appris à combiner correctement est celle de $k_{\text{base}}$
experts — l'élargir répartit le même poids total sur plus d'experts, et chaque expert compte à
peine : le signal combiné est dilué. Sans correction, le signal s'aplatit ; corrigé naïvement, il
est écrasé au-delà d'un certain $k$ — une falaise, pas une dégradation graduelle.

![**Figure 1** — Où tombe la sortie quand on multiplie le nombre d'experts actifs. Mesuré sur Ornith-1.5-35B, sur le relevé du §1.2 : déplacement de la sortie de la couche par rapport à celle du natif, $P = |y - y_{\text{nat}}| / |y_{\text{nat}}|$, norme et direction ensemble, token par token (à gauche : médiane ; à droite : 90e centile). À huit fois le nombre natif : sans correction, 0,69 ; loi pure, exposant et gain fixes (log et √log), 0,44 ;  loi mesurée (exposant résolu par token, §2.1), 0,28 ; loi mesurée avec les angles, 0,28 (0,276) ; votes à part due avec la loi mesurée et les angles (§4.1), 0,31. Ligne horizontale : ajouter un neuvième expert aux huit natifs, 0,12.](fig/figO2_signal.svg)

### 1.2 Le mécanisme : une dilution, et une cible

Pour mesurer ce que fait la surcharge, nous avons relevé, sur le
modèle du §3.1 lancé avec 64 experts et sans correction, les poids du routeur et la sortie brute de
chaque expert sélectionné, à dix couches réparties sur la profondeur, pour 436 positions d'un
texte (un prompt et 256 tokens du raisonnement du modèle lui-même). Toute correction peut alors
être recalculée hors ligne sur les vraies grandeurs, pour tout nombre d'experts jusqu'à 64 (les
$k$ premiers des 64 triés).

**Le dommage est une dilution, et elle a une forme fermée.** Les sorties des experts sélectionnés
sont quasi orthogonales : le cosinus moyen entre deux d'entre elles vaut +0,003, et 0,02 en valeur
absolue (un peu plus entre les huit premiers, +0,015). Pour des sorties orthogonales, l'amplitude
d'une somme pondérée ne dépend que de la concentration des poids. Avec le nombre effectif
d'experts $N_{\text{eff}} = 1 / \sum_i w_i^2$ (poids de somme un), l'amplitude de la sortie de la
couche rapportée à celle du natif vaut $\sqrt{N_{\text{eff}}^{\text{nat}} / N_{\text{eff}}}$. La
prédiction colle à la mesure à chaque couche (0,45 prédit pour 0,44 mesuré, 0,40 pour 0,39). C'est
le mécanisme. Sans aucune hypothèse, l'identité est exacte : la sortie est la somme des déplacements
pondérés, $y = \sum_i w_i e_i$, donc le carré de sa longueur vaut $w^\top G w$, où
$G_{ij} = e_i \cdot e_j$ porte la norme et le cosinus de chaque paire ensemble ; pour des sorties
orthogonales et de même norme, on retrouve la forme ci-dessus. Le relevé départage les lectures : à 64
experts sans correction, l'amplitude de la sortie vaut 0,378 de celle du natif en médiane ; les poids
seuls en prédisent 0,399, les poids et les cosinus 0,422, les poids et les normes sans les cosinus
0,361, et seuls norme et cosinus ensemble la donnent exactement. Les sorties des experts ajoutés sont
en effet plus courtes que celles des huit premiers : rapportée à leur norme moyenne, la norme médiane
vaut 0,75 pour les rangs 9 à 16 et 0,63 pour les rangs 33 à 64. Lire l'angle sans la norme, ou la norme
sans l'angle, éloigne de la mesure. Cette identité explique la dilution ; elle ne rend que la longueur
de la sortie, et ce n'est pas sur elle que la loi fixe son exposant (§2.1). Son effet se lit au point où tombe la sortie de la couche, norme et direction
ensemble : $P = |y - y_{\text{nat}}| / |y_{\text{nat}}|$ se déplace de 0,37, 0,56 et 0,69 sans
correction à 16, 32 et 64 experts, là où ajouter un neuvième expert aux huit natifs le déplace de
0,12 (figure 1). $P$ est le pas d'une couche : il se compose sur les quarante couches et sur chaque
token généré, et seules les mesures du §3.2 et les bancs du §3.3 lisent la trajectoire entière.

**La cible : le multiple qui préserve le mieux la sortie propre du modèle suit un logarithme.** Pour chaque nombre
d'experts actifs, nous avons cherché le multiple du nombre effectif natif pour lequel le point de
chute se déplace le moins, $P$ en médiane sur les tokens et les couches, avec le gain du §2.1
appliqué pour que l'amplitude ne décide pas à elle seule. La meilleure cible suit le logarithme :

| Experts actifs | 12 | 16 | 24 | 32 | 48 | 64 |
|---|---|---|---|---|---|---|
| Meilleure cible (multiple du nombre effectif natif) | 1,2 | 1,4 | 1,7 | 1,9 | 2,2 | 2,4 |
| $\log_8$ du nombre d'experts actifs | 1,20 | 1,33 | 1,53 | 1,67 | 1,86 | 2,00 |
| $P$ à la meilleure cible | 0,186 | 0,218 | 0,244 | 0,256 | 0,267 | 0,273 |
| $P$ à la cible du logarithme | 0,187 | 0,220 | 0,247 | 0,259 | 0,272 | 0,279 |

L'optimum est plat — à 64 experts, les cibles de 2,0 à 3,0 restent à 0,007 de lui — si bien que
ceci identifie une zone, dans laquelle passe le logarithme, plutôt qu'une courbe unique ; l'optimum
monte au-dessus du logarithme quand le nombre croît, d'un cinquième à 64 experts. Sans le gain, la
meilleure cible reste entre 1,2 et 1,4 quel que soit le nombre, avec $P$ à 0,31 à 64 experts :
l'amplitude perdue par dilution domine alors le déplacement, et la cible ne peut pas être lue.

## 2. La méthode

### 2.1 La loi, brique par brique

La méthode se construit brique par brique ; chaque brique ajoute à la modélisation ce que la
précédente laisse de côté. La première fixe l'exposant : un logarithme. La deuxième rend l'amplitude :
la racine du même logarithme. La troisième résout l'exposant pour chaque token : c'est la **loi
mesurée**, le réglage de référence de ce papier. La quatrième lit les sorties des experts au point de
chute, norme et cosinus ensemble. Le §4 en ajoute une cinquième, la dépendance entre experts lue sur la norme et la
direction ensemble, puis pose la question que cette lecture ouvre sur la nature de la combinaison. La
figure 2 place les briques sur un même schéma.

![**Figure 2** — La loi en un schéma. À gauche : ses deux termes selon le nombre d'experts actifs, le logarithme en base du nombre natif (l'exposant, et la cible en nombre effectif d'experts) et sa racine (le gain) — 1 tous deux au nombre natif, 2 et 1,41 à 64 experts, 2,33 et 1,53 à 128 —, composés avec l'écrasement par moyennage : sans correction, moyenner sur plus d'experts écrase l'amplitude de la sortie (0,75, 0,55 et 0,41 de l'amplitude native à 16, 32 et 64 experts, d'après les nombres effectifs du §1.2) ; sous l'exposant elle est tenue à l'inverse de la racine du logarithme (0,71 à 64 experts, 0,65 à 128), et le gain la rend : elle vaut 1 à toute charge. À droite : où tombe la sortie de la couche, déplacement par rapport au natif, norme et direction ensemble, en médiane sur le relevé du §1.2. Sans correction, 0,689 à 64 experts ; le logarithme seul (exposant fixe, sans gain), 0,388 ; le logarithme et sa racine, les mêmes pour tous les tokens (loi pure), 0,441 ; la loi lue au point de chute, norme et cosinus ensemble (ressemblance par paire d'experts ; hors ligne), 0,277 ; avec les seuls cosinus, 0,276 ; sa forme scalaire, lue sur les seuls poids du routeur, 0,279 ; les votes à part due, qui comptent la dépendance entre experts sur la norme et la direction ensemble (§4.1), 0,306. Ligne horizontale : ajouter un neuvième expert aux huit natifs, 0,12.](fig/figO10_loi.svg)

**Première brique : l'exposant, un logarithme.** Les poids du routeur sont repondérés en puissance :
$$w'_i = \frac{w_i^{\gamma}}{\sum_j w_j^{\gamma}} \cdot \Big(\sum_j w_j\Big)$$
renormée pour préserver la somme des poids d'avant la puissance (l'échelle du modèle n'est pas
touchée, seule la forme de la distribution l'est). Cette opération est connue sous un autre nom :
les poids du routeur étant un softmax de ses logits, les élever à la puissance $\gamma$ puis les
renormer revient à appliquer une température $T = 1/\gamma$ aux logits des $k$ experts retenus —
une température sur le routeur, pas sur la sortie du modèle. L'opération n'est donc pas ce que ce
papier apporte ; ce qu'il apporte est la loi qui fixe l'exposant, la cible en nombre effectif
d'experts et le gain qui l'accompagne. Le seul paramètre est l'exposant $\gamma$,
fixé par une loi plutôt que réglé à la main :
$$\gamma = \log_{k_{\text{base}}}(k)$$
où $k_{\text{base}}$ est le $k$ natif du modèle. Deux propriétés découlent directement de la forme : à $k = k_{\text{base}}$, $\gamma = 1$ exactement — l'étape de puissance est un no-op
bit-exact. Pour $k > k_{\text{base}}$, $\gamma$ croît, mais **sous-linéairement** — $\log_8(205)
\approx 2{,}56$, très loin d'un facteur linéaire $205/8 \approx 25{,}6$ qu'une correction naïve
appliquerait. C'est cette croissance douce qui évite la falaise que les lois plus agressives
rencontrent. 

**La base du logarithme.** La base du logarithme n'est pas une constante : c'est le nombre d'experts que le modèle active
nativement. Elle vaut 8 sur les modèles utilisés ici parce qu'ils activent 8 experts, et vaudrait
4 sur un modèle qui en active 4. Chaque multiplication de $k$ par $k_{\text{base}}$ ajoute un à
l'exposant ($8 \to 1$, $64 \to 2$, $512 \to 3$). Les mesures antérieures qui ont localisé la
loi lui sont conformes : un balayage de l'exposant à $k{=}128$ sur 20 items à réponse exacte a
donné 15/20 sans correction, 11/20 avec $\gamma{=}1$, 20/20 pour $\gamma = 1{,}5$, $2$ et $3$,
et 10/20 à $\gamma{=}4$ — une fenêtre stable bordée d'une falaise, la loi logarithmique
($2{,}33$) tombant dedans et la loi racine ($4$) sur la falaise.

![**Figure 3** — À gauche : trois règles pour l'exposant. La règle linéaire et la règle racine sortent de la fenêtre stable quand k augmente ; le logarithme en base k natif y reste. À droite : le balayage de l'exposant à k = 128 sur le modèle antérieur, items à réponse exacte sur 20 ; la fenêtre va d'environ 1,5 à 3, avec une falaise à 4.](fig/figO1_law.svg)

**La loi est un multiplicateur constant du nombre effectif d'experts.** Le nombre effectif natif
vaut 6,9 (sur 8 sélectionnés). Sans correction, il croît presque comme le nombre nominal : 12,3,
22,6 et 41,8 à 16, 32 et 64 experts, soit environ la puissance 0,93 de $k$. Sous le seul exposant
de la loi, il devient 1,48, 1,76 et 1,66 fois la valeur native : la loi laisse le modèle utiliser
un peu moins de deux fois ses experts effectifs natifs, quelle que soit la surcharge. C'est
pourquoi le logarithme en base du nombre natif tombe juste sans aucune mesure — il prend presque
la même valeur que l'on compte les experts de façon nominale ($\ln 64 / \ln 8 = 2{,}00$) ou
effective (1,96 en médiane sur les poids mesurés).

**Deuxième brique : le gain, la racine du même logarithme.** L'exposant concentre la forme des poids ; il laisse
l'amplitude de la sortie de la couche sous celle du natif. Le gain la rétablit :
$$g = \sqrt{\log_{k_{\text{base}}}(k)}$$
appliqué à la sortie pondérée. Exposant et gain ne dépendent que de $k$ et de $k_{\text{base}}$, et
valent 1 tous les deux au $k$ natif : $\gamma = 2$ et $g = 1{,}41$ à 64 experts, $\gamma = 2{,}33$ et
$g = 1{,}53$ à 128.

Appliqués tels quels, les mêmes pour tous les tokens, ces deux termes sont la *loi pure*. Elle repose
sur deux simplifications : que l'exposant amène chaque token au même multiple d'experts effectifs, et
que les sorties des experts sont orthogonales. Les mesures des §1.2 et §2.1 montrent que la première ne
tient pas — sous l'exposant fixe, à 64 experts, ce multiple vaut 0,87 pour le tiers des tokens dont le
routeur est le plus concentré et 3,75 pour le tiers où il est le plus étalé — et que la seconde tient
presque. La *loi mesurée*, la brique suivante, garde les deux termes et lève la première simplification : l'exposant
est résolu pour chaque token, et le gain en racine du logarithme rend alors ce que l'exposant a
retiré. La loi pure reste proche de la loi mesurée jusqu'à 16 experts (point de chute $P$ du §1.2 :
0,238 contre 0,220) ; au-delà son gain fixe surcorrige et elle tombe plus loin que l'exposant seul
(0,441 contre 0,388). La loi d'origine ne portait que l'exposant ; le gain est venu de la mesure.

**Troisième brique : la loi mesurée.** Un seul exposant donne la bonne quantité en moyenne et la
répartit inégalement entre les tokens. La troisième brique garde la quantité et la résout pour chaque
token ; avec le gain de la deuxième, elle tient en trois règles.

> **La loi mesurée.**
>
> 1. **Un exposant par token.** Les poids du routeur sont repondérés en puissance et renormés à somme inchangée. L'exposant $\gamma_t \geq 1$ est résolu, pour chaque token et chaque couche, pour que le nombre effectif d'experts vaille $\rho = \log_{k_{\text{base}}}(k)$ fois le nombre effectif natif du même token. Les sorties des experts sont lues comme des déplacements, norme et cosinus ensemble ; lue sur les seuls poids du routeur, la même règle donne la forme scalaire, son approximation.
> 2. **Un gain.** La sortie pondérée est multipliée par la racine carrée de $\rho$, qui rend l'amplitude native.
> 3. **Le nombre d'abord.** Le nombre $k$ d'experts est décidé à partir du routeur, avant tout calcul d'expert ; la loi s'applique à ce nombre, et les experts sans poids sont sautés (§2.2).
>
> Rien n'est réglé : l'exposant et le gain ne dépendent que de $k$, de $k_{\text{base}}$ et des poids du routeur. Au $k$ natif, $\rho = 1$, l'exposant et le gain valent 1 et la correction est exactement inactive.

Dans tout le papier, **loi mesurée** désigne ce réglage. Elle a trois lectures, de la plus complète à la
plus simple : au point de chute, norme et cosinus ensemble (la quatrième brique, ci-dessous) ; avec les
seuls cosinus ; et scalaire, sur les seuls poids du routeur, qui sert à décider quels experts calculer. Sauf mention, les chiffres de ce
papier sont ceux de la lecture scalaire. « Forme par token » désigne son exposant seul, sans le gain ;
« loi pure » désigne les deux premières briques appliquées telles quelles, exposant et gain fixes, les
mêmes pour tous les tokens.

**La forme par token.** Nous résolvons la cible du §1.2 pour chaque
token et chaque couche : l'exposant $\gamma_t \geq 1$ est celui pour lequel le nombre effectif
d'experts de la distribution repondérée vaut le nombre natif de ce même token multiplié par le
logarithme de la loi,
$$N_{\text{eff}}(w^{\gamma_t}) = \log_{k_{\text{base}}}(k) \cdot N_{\text{eff}}^{\text{nat}}.$$
La solution existe et elle est unique (le nombre effectif décroît strictement avec l'exposant) ;
des approximations en forme fermée ont été essayées et rejetées, la meilleure manquant la cible
d'un facteur 1,8. Rien n'est appliqué à la sortie. Au $k$ natif, la forme est exactement
inactive. Dans le moteur, à 64 experts, les exposants réellement choisis ont une médiane de
2,05 — la loi donne 2,00 — et vont de 1,50 à 3,32 entre le premier et le dernier décile ; avec
une cible fixe de 2, ils vont de 1,64 dans la première couche à 3,08 dans la couche 35, où le
routeur est le plus étalé. La loi est la valeur centrale de la forme par token.

| À 64 experts | Experts effectifs, multiple du natif | $P$, médiane [P90] | Avec le gain du paragraphe suivant |
|---|---|---|---|
| sans correction | 6,3 | 0,689 [0,798] | — |
| exposant de la loi seul | 1,7 | 0,388 [0,632] | 0,441 [0,774] (gain fixé à √2) |
| loi avec déflation | 2,1 | 0,541 [0,758] | — |
| par token, cible du logarithme ($\log_8 64 = 2$) | 2,0 | 0,355 [0,469] | 0,279 [0,454] |
| par token, cible de 3, pour comparaison | 3,0 | 0,464 [0,534] | 0,280 [0,443] |
| par token, cible de 6, pour comparaison | 6,0 | 0,663 [0,710] | 0,394 [0,598] |

(Experts effectifs : médiane, token par token, du rapport au nombre natif. $P$ : déplacement du
point de chute par rapport au natif, token par token sur les dix couches.
Ajout d'un neuvième expert aux huit natifs : 0,123 [0,218].)

**Le gain.** Engager plus d'experts effectifs abaisse l'amplitude de la sortie de la couche de la
racine carrée du multiple : deux fois plus donne 0,71 de l'amplitude native. Sous la forme par
token ce multiple est le même pour tous les tokens et toutes les couches,
$\rho = \log_{k_{\text{base}}}(k)$, donc la réduction est un seul facteur connu, et la loi se
complète du gain qui l'annule :
$$w'_i = \rho^{1/2} \cdot \Big(\sum_j w_j\Big) \cdot \frac{w_i^{\gamma_t}}{\sum_j w_j^{\gamma_t}}$$
Les deux termes, l'exposant et le gain, ne dépendent que du nombre d'experts actifs et du nombre
natif, sans rien à régler ; au $k$ natif ils valent 1 tous les deux et la correction est exactement
inactive. Recalculé sur le relevé du §1.2, à 16, 32 et 64 experts actifs, le point de chute se déplace
de 0,220, 0,259 et 0,279 avec le gain, contre 0,235, 0,303 et 0,355 sans lui. La même loi dans sa version pure — exposant fixé à
$\log_{k_{\text{base}}}(k)$ et gain fixé à sa racine, les mêmes pour tous les tokens — déplace le
point de chute de 0,191, 0,238, 0,331 et 0,441 à 12, 16, 32 et 64 experts, avec un 90e centile de
0,77 à 64 : jusqu'à 16 experts elle tombe près de la forme par token, au-delà plus loin que
l'exposant sans aucun gain (0,388). Le gain fixe multiplie tous les tokens par le même facteur,
alors que le nombre effectif qu'atteint l'exposant fixe diffère d'un token à l'autre ; c'est la
résolution de l'exposant par token qui fait de la racine de $\log_{k_{\text{base}}}(k)$ le bon gain pour
chaque token. Le gain ne remplace pas la forme : sur des poids non corrigés il laisse
0,43. Sous le nombre natif le logarithme passe sous 1 et la même expression baisse le gain au lieu
de le monter ; à six experts le point de chute se déplace de 0,256 avec lui, 0,275 sans lui et 0,263
sous la simple renormalisation, côté que nous n'avons pas fait tourner dans le moteur.

**Pourquoi cette correction et pas une autre.** Rien ne dit d'avance, pour un token donné, quelle
part de ce qu'apportent les experts ajoutés est du bruit. La correction doit donc dépendre du
nombre d'experts pesés et non de leurs directions : calculé sur les seuls poids du routeur, avant
qu'aucun expert ne tourne, le gain retire l'effet du nombre et laisse le reste. La sortie de chaque
expert est un déplacement de la réponse : sa norme est la distance dont il la déplace, sa direction
dit vers où. Le gain ne fixe ni l'une ni l'autre. La distance finale vient de la façon dont les
déplacements des experts se composent : plus loin quand leurs directions se rejoignent, moins loin
quand elles s'écartent. Cette variation fait partie de l'endroit où tombe la réponse, et elle est laissée telle
quelle. Une normalisation par la masse du routeur des experts natifs, qui garde leurs poids
intacts et pose les autres par-dessus, n'a pas cette propriété : elle allonge la sortie de tous les tokens, quelles que soient les directions. Elle traite tout ce qui est ajouté comme du signal nouveau. La simple renormalisation à
somme fixe fait l'hypothèse inverse, que tout ce qui est ajouté est redondant, et laisse le signal
s'écraser. Le gain par le nombre effectif est le point neutre entre les deux.

**Quatrième brique : le point de chute, norme et cosinus ensemble.** La sortie d'un expert est un
déplacement de la réponse : sa norme et sa direction ne se lisent pas l'une sans l'autre, et ôter l'une
ou l'autre, ce n'est plus lire une trajectoire. Le nombre effectif $1 / \sum_i w_i^2$ ne lit que les
poids du routeur. Avec les cosinus $C_{ij}$ entre les sorties il devient
$N_{\text{geo}} = (\sum_i w_i)^2 / (w^\top C w)$, qui lit l'angle et ignore la norme. La lecture
complète prend, pour chaque paire d'experts, la ressemblance au point de chute : le cosinus multiplié
par le rapport de la plus petite norme à la plus grande, qui vaut 1 si et seulement si les deux sorties
tombent au même point. C'est le $s_{ij}$ des votes à part due (§4.1). Le nombre effectif s'écrit alors
$N_s = (\sum_i w_i)^2 / (w^\top S w)$, où $S$ est la matrice des $s_{ij}$, de diagonale 1. Il redonne
le nombre scalaire quand les sorties sont orthogonales, quelles que soient leurs normes, et
$N_{\text{geo}}$ quand elles ont la même norme ; $S$ est semi-définie positive (§4.2). La loi et le
comptage des votes lisent ainsi les experts sur la même grandeur. La loi s'écrit comme sous les autres
lectures : l'exposant est résolu par token pour que $N_s$ vaille $\log_{k_{\text{base}}}(k)$ fois sa
valeur native, et le gain est la racine du rapport des nombres effectifs, de nouveau la racine du
logarithme quand la cible est atteinte. 

**Ce que la mesure donne.** Mesurée hors ligne sur le relevé du §1.2, cette lecture est stable : à 64 experts la cible est atteinte pour 99,8 % des tokens, et $N_s$ décroît avec l'exposant sur
chaque token mesuré. Le point de chute se déplace de 0,2766 en médiane à 64 experts, contre 0,2785 sous
la forme scalaire : un écart de −0,0019 [−0,0029 ; −0,0010], et de −0,016 [−0,022 ; −0,006] au 99e
centile (intervalles à 95 %, rééchantillonnage par blocs de vingt positions). Elle ne se distingue pas
de la lecture par les seuls cosinus (0,2760 ; écart +0,0005 [−0,0003 ; +0,0011]) : les sorties sont
presque orthogonales sur ce texte, et la norme ne change la ressemblance d'une paire que là où les deux
sorties se recouvrent. Ces intervalles disent que l'écart est réel sur ce texte, un seul, de 436
positions ; ils ne disent rien d'un autre texte ni d'un autre modèle. 

**La lecture écartée : la longueur seule.** Une autre façon de lire les deux grandeurs a été essayée et écartée : remplacer $S$ par les produits complets $e_i \cdot e_j$. Le
nombre effectif vaut alors l'inverse du carré de la longueur de la sortie : il lit les déplacements des
experts et n'en rend que la longueur de leur somme, une norme seule. Sa médiane est plus basse (0,266 à
64 experts) et sa queue plus large (0,660 au 99e centile contre 0,609), parce que la cible n'est pas
atteinte pour 0,8 % des tokens. Le diagnostic est net : dans chacun de ces tokens, le premier expert du
routeur a une sortie plus courte que les sept suivants (0,35 de leur norme en médiane, contre 1,22
ailleurs), de sorte que concentrer les poids sur lui raccourcit la sortie au lieu de l'allonger ; aucun
n'a de cosinus inférieur à −0,2 entre ses premiers experts. Peser lourd et déplacer loin sont deux
choses, et une lecture par la longueur les confond. Un déplacement court n'est pas un défaut : c'est la
pondération qui n'en tient pas compte, parce que le routeur a été entraîné à peser des vecteurs qui se
compensent et non des preuves. La brique qui manque ici manque par construction ; c'est l'entraînement
du routeur à ce format (§5.1). S'éloigner du natif est par ailleurs attendu d'un
modèle qui engage plus d'experts que lui : le natif est le zéro de l'échelle, pas une cible. C'est cette
lecture, norme et cosinus ensemble, qui ouvre la suite : le routeur réentraîné du §5.1 évaluerait chaque
preuve seule. 

**Quand chaque lecture sert.** Les lectures qui ont besoin des sorties des experts se calculent après elles et ne peuvent
pas piloter la garde de calcul du §2.2. La forme scalaire n'a qu'une raison d'être : elle se calcule sur
le routeur seul, avant qu'aucun expert ne tourne, ce qu'il faut pour décider quels experts calculer. Une
fois les experts calculés, rien n'oblige à approximer. Sauf mention, les mesures de ce papier ont tourné
avec la forme scalaire ; la lecture avec les cosinus a tourné dans le moteur à 64 experts, et la lecture
au point de chute n'a été mesurée que hors ligne. Hors ligne, sur le relevé du §1.2, deux choses varient d'une
ligne à l'autre : l'exposant, fixe ou résolu par token, et la façon dont le gain compte les experts —
fixe, lue par token sur les poids, ou lue avec les angles :

| Experts | 12 | 16 | 32 | 64 |
|---|---|---|---|---|
| pure : exposant et gain fixes (log, √log) | 0,191 | 0,238 | 0,331 | 0,441 |
| exposant fixe (log), gain lu par token sur les poids (« nominal », annexe B) | — | 0,221 | — | 0,313 |
| pure avec les angles : exposant fixe (log), gain $\sqrt{N_{\text{geo}} / N_{\text{geo}}^{\text{nat}}}$ | 0,187 | 0,220 | 0,268 | 0,314 |
| mesurée, nombre effectif scalaire (la forme scalaire ci-dessus) | 0,187 | 0,220 | 0,259 | 0,279 |
| mesurée, lecture avec les cosinus | 0,186 | 0,219 | 0,257 | 0,276 |
| mesurée, lue au point de chute par paire, norme et cosinus ensemble (la loi complète) | 0,186 | 0,219 | 0,257 | 0,277 |
| pour comparaison : produits complets, la longueur seule | 0,187 | 0,216 | 0,250 | 0,266 |
| votes à part due (§4.1) + mesurée, géométrique | 0,201 | 0,236 | 0,280 | 0,306 |
| 99e centile : scalaire / cosinus / point de chute par paire / longueur seule | 0,444 / 0,440 / 0,441 / 0,714 | 0,509 / 0,505 / 0,505 / 0,658 | 0,588 / 0,576 / 0,577 / 0,676 | 0,626 / 0,607 / 0,609 / 0,660 |

($P$ en médiane sauf mention. La bissection converge toujours ; le nombre effectif géométrique décroît
avec l'exposant sur chaque token mesuré.)

Lire les angles dans le seul gain, l'exposant restant fixe, ramène la loi pure près de la loi mesurée
jusqu'à 16 experts ; au-delà, elle reste au niveau de l'exposant fixe avec un gain
scalaire lu par token (0,314 contre 0,313 à 64, 0,800 contre 0,844 au 99e centile). C'est l'exposant
résolu par token qui porte la loi au-delà de 16 experts. Des deux simplifications de la loi pure (ci-dessus),
c'est donc l'exposant unique qui pèse ; supposer les sorties orthogonales ne coûte presque rien sur ce
texte (0,279 contre 0,276 à 64 experts). Le comptage géométrique choisit presque le
même exposant, 1,85 contre 1,86 en médiane à 64 experts sur le relevé (2,05 dans le moteur, sur un
autre texte),
puisque les sorties sont presque orthogonales sur ce texte ; là où elles ne le sont pas, il tombe plus
près, de 0,019 au 99e centile à 64 experts. Avec les produits
complets $e_i \cdot e_j$, le gain ramènerait chaque token à la distance native : c'est la lecture par la
longueur seule, écartée plus haut. Le moteur a une option pour le comptage
géométrique ; à 64 experts il garde 96,5 % de premiers choix en commun avec le natif, divergence
0,045, le niveau du comptage scalaire avec le gain (§3.2). Combiné aux votes du §4.1, le
comptage géométrique tombe là où tombent les votes avec le comptage scalaire (0,306 à 64 experts dans
les deux cas, 0,789 contre 0,778 au 99e centile) : les votes retirent déjà de chaque poids la part qui
dépend des autres, et recompter les angles dans l'exposant n'ajoute rien en médiane et éloigne la
queue de 0,011.

![**Figure 4** — À gauche : la cible pour laquelle le point de chute se déplace le moins, en multiple du nombre effectif natif d'experts, selon le nombre d'experts actifs ; elle suit le logarithme en base du nombre natif, et passe au-dessus quand le nombre croît. À droite : déplacement du point de chute selon la profondeur à 64 experts, médiane par couche ; l'exposant unique de la loi le déplace de 0,28 à 0,55 selon la couche, l'exposant résolu par token de 0,32 à 0,39, et avec le gain de 0,19 à 0,37, avec ou sans les angles dans le comptage. En gris : ajouter un neuvième expert aux huit natifs.](fig/figO5_forme.svg)

### 2.2 Ne calculer que ce qui sert

**Le coût est proportionnel aux experts calculés.** Sur une carte de 12 Go, avec les experts de 20
des 40 couches en mémoire centrale, le modèle du §3.1 génère 46 tokens par seconde au natif et 9,5
avec 64 experts : environ 10 ms par token plus 1,5 ms par expert calculé. Avec 128 experts, et
quatre couches de plus en mémoire centrale pour faire de la place, il en génère 4,5. Le moteur
d'inférence calcule tous les experts sélectionnés, quel que soit leur poids. (Les débits du
premier draft avaient été relevés avec la mémoire de la carte saturée, régime dans lequel le
pilote déborde en mémoire partagée, ralentit tout de plusieurs fois et fait différer de 20 % deux
passages identiques ; ils sont retirés.)

**Sauter un expert.** Nous marquons d'un identifiant négatif un expert qui ne doit pas servir, et
les produits matriciels le laissent de côté : ses poids ne sont pas lus, sa sortie est nulle.
Face à la même sélection calculée en entier puis masquée, le texte généré est identique au
caractère près, et la génération est 75 à 85 % plus rapide quand environ la moitié des 64 experts
est sautée.

**Un garde de calcul.** Sauter exige de connaître les poids avant de calculer les experts. La
déflation l'interdisait, puisqu'elle a besoin de leurs sorties ; la forme par token ne dépend que
du routeur. Nous gardons alors les experts, par poids décroissant, jusqu'à couvrir une part
donnée de l'énergie $\sum_i w_i^2$ — la grandeur qui fixe l'amplitude de la sortie quand les
experts sont orthogonaux — et nous sautons les autres. Le paramètre ne règle pas la qualité : il
fixe combien de calcul on accepte pour chaque fraction restante de la sortie.

Le détail des paliers de cette garde est en annexe B. Jusqu'à 95 % de l'énergie, dix experts calculés
sur 64 laissent la divergence au natif à 0,070, contre 0,083 en les calculant tous, pour 37,5 tokens
par seconde contre 50,5 au natif dans la même série ; à garde égal, sauter et masquer donnent le même
texte. Le nombre d'experts calculés devient une sortie de la forme : peu pour un token dont le routeur
est concentré, beaucoup pour un token étalé.

**Le nombre d'abord.** Résoudre l'exposant sur toute la fenêtre et couper ensuite a un défaut à
budget égal. À la garde de 94 %, les huit experts calculés portent des poids affûtés pour une
fenêtre de 64, et leur nombre effectif vaut 0,72 fois celui du natif : un natif affûté, pas une
surcharge. La fenêtre joue le rôle d'une référence cachée. La loi n'en a pas besoin, puisqu'elle
est une fonction du nombre d'experts utilisés. Nous décidons donc le nombre d'abord et appliquons
la loi à ce nombre. En partant de la fenêtre, la forme est résolue pour $k$ experts (cible
$\log_{k_{\text{base}}}(k)$), la garde en retient une partie, la forme est résolue à nouveau sur
ceux-là, et ainsi de suite jusqu'à ce que la garde les retienne tous. À huit experts l'exposant et
le gain valent 1 et les poids sont ceux du natif. Dans le moteur, sur la mesure continue du §3.2 :
avec le nombre imposé à huit, 98,6 % de premiers choix en commun avec le natif et une divergence de
0,005 ; au point fixe avec une garde de 97 % (8,9 experts calculés par token en génération, 7 à
10), 98,0 % et 0,013 ; avec une garde de 99 % (13,5 experts, 11 à 16), 97,4 % et 0,015. Treize
experts sous ce réglage restent plus proches du natif que huit sous le précédent (96,5 % et 0,031
avec le gain). L'itération converge en 7 à 11 tours. C'est le concept auquel aboutit le réexamen :
le nombre d'experts est décidé à partir du routeur, la loi donne l'exposant et le gain pour ce
nombre, et rien n'est réglé sur une fenêtre de référence.

### 2.3 Ce qui a été écarté : la déflation de redondance

Un élément de la recette d'origine ne figure plus dans la loi. La première recette réduisait, avant
la puissance, le poids des experts corrélés entre eux, en proportion de leur recouvrement net mesuré
par cosinus signé : un expert qui en double un autre ne devait pas compter deux fois. Les sorties sont
quasi orthogonales (§1.2) : la pénalité est surtout du bruit, elle pèse plus sur les huit premiers
experts, qui portent la réponse, que sur les autres pour 91 % des tokens, et elle n'est pas nécessaire
à la cohérence (§3.2). Elle exige en outre les sorties de tous les experts avant que leurs poids soient
connus, ce qui interdit de sauter un expert (§2.2), et elle n'était pas strictement inactive au $k$
natif. Le détail est en annexe B. Une déflation faible, mesurée sur les directions et les normes
ensemble, revient au §4 sous la forme des votes à part due.

## 3. Stabilité et bancs

### 3.1 La charge extrême

**Le résultat d'origine.** Trois lois de concentration ont été comparées à charge extrême ($k{=}128$, seizuple du natif
$k_{\text{base}}{=}8$) sur le même modèle, sur les quatre mêmes questions, 300 tokens chacune (assez long pour que la
dégénérescence composée apparaisse, ce qu'un aperçu court masque) : concentration **plate**
($\gamma{=}1$, aucune reconcentration), **racine carrée** ($\gamma \propto \sqrt{k}$), et
**logarithmique** ($\gamma = \log_8(k) \approx 2{,}33$ à $k{=}128$). Le résultat départage les trois
lois : la loi plate **casse** (les quatre réponses dégradées), la loi racine **boucle**
(répétition dure sur deux des quatre), la loi **logarithmique tient** (trois des quatre
cohérentes ; la quatrième se répète, dans un essai mené sans pénalité de répétition — une
répétition qui n'est pas réapparue dans la réplication ci-dessous, avec ou sans pénalité). C'est un résultat
binaire (tient/casse), pas un score continu — exactement le genre de signal qu'un petit
échantillon peut trancher proprement, contrairement à un delta de qualité fin qui exigerait un
grand $n$.

Ce résultat et la réplication ci-dessous ont été obtenus avec la recette d'origine — l'exposant fixe
de la loi, précédé de la déflation de redondance (§2.3) — et non avec la loi mesurée, dont la forme
par token est mesurée à la même charge au §3.2.

**La réplication sur un modèle courant (novembre 2026).** Le résultat d'origine a été obtenu sur un modèle antérieur de la même famille, élagué, sans
raisonnement et sans pénalité de répétition. Nous avons rejoué la loi sur un modèle courant, non
élagué, raisonnement actif.

**Dispositif.** Ornith-1.5-35B-A3B, un MoE hybride Qwen à 256 experts par couche et
$k_{\text{base}}{=}8$, quantification 4 bits (fichier GGUF « APEX-I-Compact », type Q4_K_M avec matrice
d'importance, tenseurs en q3_K, q4_K et q6_K, 3,81 bits par poids, 15,4 Gio), température 0. Quatre bras : le modèle natif
($k{=}8$), le modèle corrigé à $k{=}64$ et $k{=}128$ avec l'exposant donné par la loi
($\gamma = 2$ et $2{,}33$), et la surcharge sans correction à $k{=}128$. Chaque bras répond à 20
items d'arithmétique courts, avec un contexte distracteur et un nombre exact attendu, et à quatre
questions longues (une fonction Python, une fonction Rust, une question d'histoire, une question
de physique). Toutes les sorties ont été lues en entier.

| Bras | Items exacts | Réponses longues | Séquence de six mots la plus répétée (raisonnement / réponse) |
|---|---|---|---|
| natif, $k{=}8$ | 20/20 | 4/4 propres | 2 / 2 |
| loi, $k{=}64$ | 20/20 | 4/4 cohérentes | 4 / 2 |
| loi, $k{=}128$ | 20/20 | 8/8 cohérentes | 4 / 2 |
| sans correction, $k{=}128$ | 11/20 | 3/4 cassées | 24 / 14 |

Le bras $k{=}128$ sous la loi a tourné deux fois, avec et sans pénalité de répétition ; aucun des
deux ne boucle.

**Contrôle.** Les bras corrigés utilisent la recette de service des mesures antérieures, qui
contient aussi un réglage côté attention. Deux bras supplémentaires à $k{=}128$ séparent les deux
sur les items exacts : la loi sans ce réglage obtient 20/20 ; le réglage sans la loi obtient
11/20, avec les mêmes réponses fausses que l'absence de toute correction. L'effet appartient à la
correction des poids d'experts.

![**Figure 5** — Réplication sur Ornith-1.5-35B, raisonnement actif. À gauche : items à réponse exacte sur 20 ; la loi tient le score natif à huit et seize fois la charge native, avec ou sans le réglage côté attention de la recette de service, alors que ce réglage seul ne fait pas mieux que l'absence de correction. À droite : nombre d'occurrences de la séquence de six mots la plus répétée dans une réponse longue.](fig/figO4_replication.svg)

**Ce que donne la surcharge sans correction.** La fonction Python n'inverse plus la chaîne et
perd son indentation. La fonction Rust se réduit à trois lignes qui ne passent pas le typage. La
réponse d'histoire répète la même liste de cinq points, suivie de « Let me think about the causes
more », jusqu'à la limite de tokens. Sur les items exacts, c'est le calcul lui-même qui lâche :
« 6 × 7 = 37 », « 4 − 3 = 2 », « 8 × 9 = 89 ». La phrase autour du nombre reste propre et le
raisonnement est posé correctement ; c'est le fait récité qui sort faux.

**Ce que donne la loi à la même charge.** Des réponses structurées et complètes, de la même
facture que celles du modèle natif : une fonction documentée avec deux variantes et des exemples
d'usage, une réponse d'histoire organisée par cause, un tableau comparatif pour la question de
physique. Des glissements subsistent (un commentaire d'exemple affiche « oellh » pour
l'inverse de « hello », une variante Rust ne compilerait pas) ; le modèle natif en commet un du
même ordre. La loi tient le modèle à son niveau natif ; elle ne l'élève pas.

![**Figure 6** — Même modèle, même question, k = 128. À gauche, sans correction : la réponse boucle jusqu'à la limite de tokens et le calcul lâche. À droite, sous la loi : une réponse structurée et un calcul juste. Extraits des sorties réelles.](fig/figO3_sidebyside.svg)

**Ce que cette réplication ajoute, et ce qu'elle n'ajoute pas.** Elle confirme, sur un modèle que
chacun peut télécharger, que la loi garde cohérente une surcharge de seize fois là où l'absence
de correction ne le fait pas. Elle n'a pas rejoué les lois alternatives du résultat d'origine, dont la
comparaison repose sur le modèle antérieur. Sur ce même modèle, une mesure antérieure à $k{=}64$
isole l'exposant : la déflation de redondance avec $\gamma{=}1$ obtient 11/20 sur les items
exacts, et 20/20 dès que l'exposant suit la loi.

### 3.2 La cohérence, mesurée plutôt que notée

**Un test que tout le monde réussit ne départage rien.** Sur les 20 items exacts du §3.1, à
$k{=}128$, le modèle sans correction obtient 10 (11 dans le passage du §3.1), et ses échecs sont tous des faits récités, dans
une phrase par ailleurs propre (« 6 × 7 = 47 », « 12 × 6 = 66 », « 8 × 6 = 6 »). Toutes les
configurations corrigées obtiennent 19 ou 20 : l'exposant de la loi seul, la loi avec déflation,
la forme par token sans déflation pour des cibles de 1,5 à 8. Cela dit que stabiliser la forme
des poids suffit à éviter la casse, et que la déflation n'y est pas nécessaire. Cela ne permet
pas de classer les configurations qui réussissent : vingt items détectent une casse, pas une
érosion.

**Passer le test n'est pas avoir la même cohérence.** Nous mesurons donc le modèle à chaque token plutôt qu'à la réponse finale : le modèle
natif écrit un texte (les 20 items et trois réponses en prose, 1 660 tokens), chaque
configuration lit exactement ce texte, et à chaque position nous relevons sa distribution du
token suivant — de combien elle s'est déplacée par rapport à celle du natif, et à quel point elle
reste sûre de son propre premier choix.

| Configuration à $k{=}128$ | Même premier choix que le natif | Divergence au natif | Assurance (probabilité de son propre premier choix) | Probabilité donnée au token du natif, sur les tokens portant un chiffre |
|---|---|---|---|---|
| natif, rejoué (contrôle) | 100 % | 0,000 | 0,920 | 0,985 |
| par token, cible du logarithme ($\log_8 128 = 2{,}33$) | 93,0 % | 0,101 | 0,924 | 0,992 |
| exposant de la loi seul ($2{,}33$), sans déflation | 93,0 % | 0,110 | 0,913 | 0,968 |
| loi avec déflation | 92,4 % | 0,147 | 0,912 | 0,953 |
| par token, cible de 6, pour comparaison | 89,3 % | 0,268 | 0,898 | 0,982 |
| sans correction | 81,5 % | 0,469 | 0,859 | 0,886 |

(Divergence : Kullback–Leibler, du natif vers la configuration, sur les dix tokens les plus
probables.)

Toutes les configurations corrigées de ce tableau réussissent le test des 20 items, et elles ne
sont pas équivalentes. Avec une cible de 6, la distribution s'est écartée presque trois fois plus
de celle du natif qu'à la cible du logarithme, et le modèle est moins sûr de lui. La loi avec
déflation se place entre les deux et perd le plus sur les tokens portant un chiffre (0,953 contre
0,992). L'exposant de la loi seul, sans déflation, fait mieux qu'avec elle (0,110 et 0,968) et reste en
dessous de la forme par token. À la cible donnée par le logarithme, l'assurance est celle du modèle
natif, et sur les tokens portant un chiffre — là où la surcharge casse en premier — la probabilité
donnée au token du natif dépasse celle que lui donne le natif lui-même (0,992 contre 0,985). Cette mesure quantifie la fidélité au modèle natif et l'assurance ; elle ne
dit pas si un écart au modèle natif est une amélioration.

**Avec le gain.** La même mesure à 64 experts actifs, avec et sans le gain du §2.1 :

| Configuration à $k{=}64$ | Même premier choix que le natif | Divergence au natif | Même premier choix, prose seule |
|---|---|---|---|
| par token, tout calculé | 93,9 % | 0,083 | 89,4 % |
| la même, avec le gain | 96,5 % | 0,042 | 92,5 % |
| par token, garde à 94 % de l'énergie (§2.2) | 93,6 % | 0,071 | 88,8 % |
| la même, avec le gain | 96,5 % | 0,031 | 92,3 % |

Le gain divise par deux la divergence au modèle natif et porte l'accord des premiers choix à
96,5 % ; aucune configuration sans lui ne dépasse 94,2 %, valeur
de la garde à 94 % avec un plafond d'emplacements (annexe A), qui n'est pas dans ce tableau. Sur les tokens portant un chiffre rien ne
bouge (la probabilité donnée au token du natif reste entre 0,984 et 0,992).

![**Figure 7** — Cohérence à k = 128, mesurée à chaque token d'un texte écrit par le modèle natif. À gauche : divergence de la distribution du token suivant par rapport à celle du natif. À droite : probabilité que la configuration donne à son propre premier choix, tous tokens confondus et tokens portant un chiffre. La forme par token à la cible donnée par le logarithme reste au niveau natif ; une cible plus grande passe le test des 20 items et est déjà érodée.](fig/figO6_coherence.svg)

![**Figure 8** — La même mesure à 64 experts, pour les versions de la loi venues après la figure 7 : l'exposant de la loi seul, la loi avec déflation, la forme par token sans et avec le gain du §2.1, le nombre décidé d'abord (§2.2) et les votes à part due (§4.1). À gauche : divergence à la distribution native. À droite : part des premiers choix en commun avec le natif, tous tokens (plein) et prose seule (clair). Le gain divise par deux la divergence de la forme par token (0,083 à 0,042) ; les votes s'écartent du natif par construction (0,064), ce que cette mesure ne peut pas juger. La loi avec les angles (§2.1), non tracée, est au niveau du nombre décidé d'abord : 96,5 % de premiers choix en commun, divergence 0,045.](fig/figO7_coherence64.svg)

**La certitude à modèle égal.** La fidélité au natif ne sait pas juger un écart ; la certitude du
modèle dans ses propres choix se lit sans référence, et à modèle égal — mêmes poids, même tokenizer,
même texte, seul le routage change — elle se compare directement d'un bras à l'autre. Sur le même
rejeu, sur l'ensemble des 1 660 positions :

| Bras | Probabilité de son propre premier choix, contre le natif | Entropie propre, contre le natif | $T^*$ | Part de la divergence expliquée par $T^*$ |
|---|---|---|---|---|
| natif, autre placement | +0,000 [−0,000 ; +0,001] | −0,001 [−0,001 ; +0,000] | 0,999 | 0,0 % |
| 8, votes à part due | +0,002 [−0,000 ; +0,004] | −0,002 [−0,006 ; +0,002] | 1,014 | 0,3 % |
| 8, les mêmes, avec $c_l$ | +0,003 [+0,001 ; +0,005] | −0,005 [−0,009 ; −0,001] | 1,004 | 0,0 % |
| 64, la loi | +0,010 [+0,007 ; +0,013] | −0,027 [−0,034 ; −0,021] | 1,013 | 0,1 % |
| 64, la loi avec les angles | +0,011 [+0,008 ; +0,014] | −0,033 [−0,040 ; −0,026] | 1,001 | 0,0 % |
| 64, votes à part due | +0,012 [+0,008 ; +0,016] | −0,035 [−0,042 ; −0,027] | 1,042 | 0,4 % |
| 64, votes et les angles | +0,011 [+0,007 ; +0,015] | −0,033 [−0,041 ; −0,025] | 1,060 | 0,8 % |

(Intervalles à 95 %, par rééchantillonnage de blocs de vingt positions voisines. Entropie sur les dix
tokens les plus probables, en nats ; natif : 0,920 et 0,222. $T^*$ : la température qui, appliquée à
la distribution native, la rapproche le plus de celle du bras, en Kullback–Leibler sur les dix tokens
les plus probables.)

Le modèle surchargé est un peu plus sûr de ses choix : environ +0,01 en probabilité à 64 experts,
+0,002 à +0,003 à huit, avec le même signe pour tous les bras. Aucune température ne le reproduit : la
meilleure vaut 1,00 à 1,06 et explique au plus 0,8 % de la divergence au natif. Le décalage n'est pas
situé aux positions où le natif hésite : trié selon la certitude du natif il y apparaît, trié selon
celle du bras il s'inverse, et trié selon la moyenne des deux il est absent, ce que le tri produit à
lui seul. Le texte est celui du natif. Sur des textes écrits par des humains, lus de la même façon sur
les cent tokens les plus probables, le sens n'est pas gardé : à 64 experts l'entropie propre monte sur
du code (0,075 à 0,088–0,091) et ne bouge pas sur des solutions de mathématiques (0,389 à
0,371–0,389).

### 3.3 Sur les bancs de raisonnement : la stabilité n'est pas la qualité

La stabilité n'est pas la qualité. Des comparaisons appariées même-lot (même juge, mêmes
questions, réponses de plusieurs configurations vues côte à côte — la seule méthode qui isole un
effet de niveau du bruit de contraste entre juges) donnent un tableau nuancé, pas un triomphe :
sur du code et du factuel — tâches à réponse quasi-binaire, déjà proches du plafond au $k$
natif — le nombre d'experts supplémentaire ne paie pas, et un exposant mal réglé peut activement
nuire (un $\gamma$ trop agressif produit une correction instructionnelle rigide qui sort du
registre demandé). Sur la génération ouverte/créative, un premier panel sur le modèle antérieur
suggérait que le surcroît d'experts ajoute un signal — environ $15\%$ d'erreur résiduelle en moins
par rapport à un budget plus modeste, à même loi, sur cinq questions. Il n'a pas été répliqué et
nous ne nous appuyons pas dessus. Un exposant qui *stabilise* la distribution n'a aucune raison
d'*ajouter de l'information* là où il n'y en a pas à ajouter.

**Sur un banc que le natif sature : convergence, pas de casse.** Soixante-quinze problèmes
MATH-500 de niveau 5 à réponse numérique, raisonnement actif avec un budget de 6 000 tokens de
raisonnement, température 0, un passage par bras, sans le garde-boucle de raisonnement du moteur,
qui coupait des raisonnements sains et pénalisait tous les bras : les 31 problèmes où il s'était
déclenché dans au moins un bras ont été rejoués garde désactivé, et sur les 44 autres il ne s'est
jamais déclenché. Chaque sortie a été lue en entier et notée à l'aveugle solide, fragile ou fausse.
Le natif répond juste aux 75 problèmes (72 / 3 / 0), donc ce banc ne peut pas montrer de gain : il
montre si une correction casse le modèle. Sous la forme par token avec le gain du §2.1 — le logarithme
et la racine du logarithme — et une garde à 94 % de l'énergie qui calcule à peu près autant
d'experts que le natif : 71 / 1 / 3 ; sans le gain, 70 / 2 / 3. Le gain rapproche la sortie de celle
du natif (§3.2), et les réponses restent au niveau natif à un ou deux problèmes près ; un test de
McNemar exact donne p = 0,25, ce qui ne les sépare pas du bruit. Rien ne casse — là où la surcharge
sans correction tombe à environ la moitié (11 et 10 items exacts sur 20 à $k{=}128$, §3.1 et §3.2). Ce
qui reste, ce sont des glissements — une figure mal lue, une dérivée fausse, une division mal posée
— le genre de fait récité sur lequel la surcharge casse en premier (§3.1). Les variantes où la cible suit la concentration du routeur ne font pas mieux (annexe B). Ces bras sont aussi antérieurs à la correction du §2.2 :
au budget du natif ils engagent moins d'experts effectifs que lui, donc ils n'ont pas testé une
vraie surcharge. L'exposant résolu pour la cible en nombre effectif avec le nombre décidé d'abord
(§2.2), qui tombe plus près hors ligne (§4.3), n'a pas tourné sur ce banc ; sur AIME il a tourné au nombre natif et à 16 experts (ci-dessous).

Nous n'y lisons pas un plafond fixé par le nombre natif : le routeur désigne bien plus d'experts
pertinents qu'il n'en active (§1.2), et nous n'avons pas encore trouvé comment les exploiter. Savoir si
le modèle corrigé peut répondre mieux que le natif, c'est à un banc que le natif ne sature pas d'en
décider.

**Sur un banc que le natif ne résout pas entièrement.** Quatre-vingt-dix problèmes AIME (2022 à
2024, réponses entières), sur le fichier de modèle du §3.1, raisonnement actif avec un budget de 12 000 tokens de raisonnement,
température 0, sans le garde-boucle de raisonnement, un passage par bras. Le natif en résout 74.
Les premiers bras ci-dessous font tourner le réglage « le nombre d'abord » du §2.2 avec le nombre imposé à huit, où l'exposant et le gain valent 1 : ils diffèrent du natif par le comptage du §4.1 et par le chemin de calcul. Les quatre derniers font tourner seize experts, sélectionnés directement par le routeur : la loi mesurée seule, la loi comptée avec les angles (§2.1), puis la loi avec le comptage du §4.1 sous deux de ses formes.

| Bras, 90 problèmes AIME | Justes | Gagnés / perdus | McNemar | Tokens/s |
|---|---|---|---|---|
| natif | 74 | — | — | 45,5 |
| votes, $c_l$ | 75 | 5 / 4 | p = 1,0 | 23,3 |
| votes, sans $c_l$ | 72 | 4 / 6 | p = 0,75 | 23,2 |
| natif, autre placement | 75 | 4 / 3 | p = 1,0 | 38,8 |
| 16 experts, la loi seule | 68 | 2 / 8 | p = 0,11 | 25,9 |
| 16 experts, la loi comptée avec les angles | 71 | 2 / 5 | p = 0,45 | 25,8 |
| 16 experts, loi et votes, parties positives | 71 | 5 / 8 | p = 0,58 | 26,1 |
| 16 experts, loi et votes, forme canonique par paire | 78 | 4 / 0 | p = 0,12 | 24,8 |

(Votes : comptés à part due. Gagnés / perdus : problèmes que le bras résout et pas le natif, et
l'inverse. McNemar : test exact bilatéral sur ces problèmes. Le bras à l'autre placement est le modèle natif avec
les experts de 21 couches en mémoire système au lieu de 20 : le même calcul dans un autre ordre
d'additions, un second tirage du natif. Dans les deux bras à votes à 16 experts, la redondance d'un expert est la somme des parties positives de ses ressemblances avec les autres, ou la somme de leurs valeurs absolues, paire par paire, ce qui est la forme canonique par paire. Le bras à la loi seule passe par le chemin direct du §2.2, avec le gain de la loi ; les deux bras à votes font le comptage après les experts, avec le gain mesuré au token : entre eux et la loi seule, il n'y a pas que le comptage qui change. Le bras à angles passe par cette même opération, avec le même gain, sans le comptage.)

Un problème de plus ou deux de moins sont dans le bruit. Sept des neuf problèmes qui changent sous
les votes avec $c_l$ sont des réponses d'environ 13 000 tokens dont le raisonnement a atteint le
budget ; là, à température 0, un bit changé dans les logits envoie une longue trajectoire ailleurs,
et un seul passage du natif n'est lui-même qu'un tirage. Le second tirage le mesure : passer les
experts d'une couche en mémoire système change sept problèmes et donne 75. Les votes en changent neuf
et dix. Au nombre natif, ils sont au plancher de bruit du natif lui-même. Tenir la qualité sous cette
perturbation est un test sérieux : le modèle encaisse, à chaque couche et après composition, un
changement de lecture d'un quart à un tiers d'expert (§4.3), et la qualité mesurée reste au niveau du natif. 

**Ce que ce banc mesure.** Il faut d'abord le dire : la réussite sous un budget de 12 000 tokens de raisonnement. Sur les huit bras du tableau, 319 des 720 raisonnements atteignent ce budget, 36 à 43 par bras, et ils portent 130 des 136 erreurs. Quand le raisonnement se termine, chaque bras a raison à un problème près (395 sur 401 en tout). Les écarts entre bras se jouent donc sur des réponses données à la coupure, à partir d'un raisonnement inachevé, et un budget plus large les déplacerait. Il n'aiderait pas les raisonnements qui tournent en rond. En comptant comme tels ceux dont un dixième du texte au moins est fait de blocs de vingt mots répétés trois fois ou plus, ils sont 42 des 319 raisonnements coupés : 4 et 8 pour les deux tirages du natif, 6 et 7 pour les votes au nombre natif, 4 pour la loi seule, 5 avec les angles, 6 avec les parties positives et 2 avec la forme canonique ; 8 d'entre eux finissent quand même sur la bonne réponse. Les autres raisonnements coupés sont longs, pas circulaires. 

**À 16 experts.** Rien n'est tranché. La loi seule en résout 68, deux problèmes gagnés et huit perdus ; comptée avec les angles, 71, deux gagnés et cinq perdus ; avec le comptage par parties positives, 71 ; avec la forme canonique par paire, 78, quatre gagnés et aucun perdu. Aucun de ces écarts au natif n'est établi (p de 0,11 à 0,58). Chaque bras est un seul passage, noté automatiquement, et ses sorties n'ont pas été relues en entier. Le 78 est aussi le plus haut de plusieurs bras. Problème par problème, trois de ses quatre gains sont des problèmes que le second tirage du natif résout aussi, et il ne perd aucun des 71 problèmes que les deux tirages du natif résolvent, là où la loi seule en perd sept. D'un bras à l'autre plutôt que contre le natif, la forme canonique résout dix problèmes que la loi seule ne résout pas et n'en perd aucun (test exact de McNemar, p = 0,002), sept et aucun contre la loi comptée avec les angles (p = 0,02), neuf et deux contre les parties positives (p = 0,065). Ce sont les seuls écarts de ce tableau au-dessus du bruit. Ils ont été cherchés après les résultats. Le premier mêle le comptage au chemin de calcul et au gain (voir la note sous le tableau), et le bras qui lève ce doute n'a pas tourné ; le deuxième non, puisque ces deux bras passent par la même opération avec le même gain. Il montre un bras qui ne perd rien, pas un gain de capacité ; un second tirage de ce bras, et les mêmes bras à d'autres nombres d'experts, en décideraient. Ces bras séparent aussi la stabilité de la qualité : à 16 experts, la loi seule garde 97,5 % de premiers choix communs avec le natif sur la mesure de rejeu du §3.2, et résout pourtant six problèmes de moins.

À 64 experts, les bras génèrent 6,4 tokens par seconde, la plupart des experts ajoutés en mémoire
système, contre 45 pour le natif, et moins que les 9,5 du §2.2, relevés sans ces étapes de correction ; un
passage AIME prend alors une trentaine d'heures. Un passage,
sous la loi avec les angles, a été arrêté à 19 des 90 problèmes : 15 justes, contre 16 pour le natif
sur les mêmes 19 (un gagné, deux perdus). Cela ne le sépare pas du natif.

Le réexamen de la loi (§1 et §2) n'y change rien. Il montre comment engager plus d'experts sans distordre
la sortie du modèle, et comment ne payer que ceux qui comptent ; savoir si les experts ainsi
engagés améliorent les réponses est une autre question, à laquelle les mesures du §3.2 ne sont pas
faites pour répondre.

## 4. La thèse : des vecteurs qui se compensent, et les preuves

*Statut de cette partie : une thèse et des designs précurseurs, en exploration. La démonstration repose sur des pièces établies ailleurs ; les mesures sont de premiers chiffres, donnés tels qu'obtenus et non revendiqués.*

### 4.1 Le comptage

Cinquième brique : la dépendance entre experts, lue sur la norme et la direction ensemble. Le
comptage vient d'abord, puis sa démonstration et ses mesures ; la question qu'il ouvre sur la nature
de la combinaison — une somme de vecteurs qui se compensent, ou une estimation à partir de preuves —
ferme ce bloc (§4.4).

**Ce que suppose le gain.** Le gain du §2.1 compte les experts pesés comme des preuves
indépendantes : il ne lit que les poids du routeur, ce qui est exact quand les sorties sont
orthogonales. Elles sont presque orthogonales, pas orthogonales. Les premiers experts déplacent la
réponse en partie dans la même direction (cosinus moyen +0,015, §1.2), et la combinaison native la
déplace 5 % plus loin que ne le feraient des experts indépendants (11 % sur la distance au carré,
46 % à la première couche). Les experts ont
été entraînés ensemble, huit à la fois, à composer la réponse avec les poids du routeur ; la
compensation qu'ils ont apprise est figée dans les poids, c'est donc une moyenne sur les entrées. Si
la sortie de la couche est une estimation statistique, chaque expert est une preuve, et doit compter
selon sa part d'indépendance et de dépendance envers les autres. Nous appelons cela compter les
votes à part due. La justification statistique de ce comptage est dérivée au §4.2.

**Le comptage.** La ressemblance se mesure sur les vecteurs de sortie, direction et norme ensemble :
$$s_{ij} = \frac{e_i \cdot e_j}{\max(|e_i|^2, |e_j|^2)}$$
c'est-à-dire le cosinus multiplié par le rapport de la petite norme à la grande, pour qu'un court
déplacement dans la direction d'un long ne soit pas compté comme un doublon. La dépendance nette de
l'expert $i$ envers les experts recrutés vaut $R_i = |\sum_{j \neq i} s_{ij}|$, et son poids devient
$w_i / (1 + R_i)$. Un vote orthogonal ($R_i = 0$) garde son poids ; un vote redondant garde la part
qui n'est pas redondante. Le comptage s'applique partout de la même façon : le nombre effectif de
référence $N_{\text{ref}}$ est celui des experts natifs recomptés avec la même règle, l'exposant est
résolu pour que le nombre effectif vaille $\log_{k_{\text{base}}}(k) \cdot N_{\text{ref}}$, et le
gain vaut $\sqrt{N_{\text{eff}} / N_{\text{ref}}}$. Au nombre natif, l'exposant et le gain valent 1,
et seul le comptage change. Le comptage a besoin des sorties des experts : il passe donc après leur
calcul, et le nombre d'experts reste décidé avant, à partir du routeur (§2.2).

**Ce qu'il change au nombre natif.** Recomptée, la sortie native déplace la réponse 1,2 % moins
loin en médiane. Ce que la composition des directions ajoute à la distance parcourue est conservé :
rapporté à celui du natif, il vaut 1,000 ± 0,004 à tous les nombres d'experts, avec le comptage comme
sans lui. Une variante calibrée garde la compensation moyenne apprise par le modèle et ne corrige que
sa variation d'un token à l'autre : une constante par couche, $c_l$, le rapport médian de la
distance native à la distance recomptée, mesuré une fois à huit experts (1,051 à la première
couche, 1,006 à 1,013 ailleurs). Apprise sur une moitié des positions et jugée sur l'autre au point
de chute, norme et direction ensemble, elle laisse la sortie à 0,0405 du point natif en médiane à huit
experts, contre 0,0416 sans elle, et resserre la queue : 0,074 contre 0,078 au 90e centile, 0,117
contre 0,126 au 99e (400 partages au hasard des positions, jugés dans les deux sens ; la médiane et le
99e centile baissent dans tous). Apprise et jugée sur la même moitié, elle donne les mêmes chiffres à
0,0001 près.

### 4.2 La démonstration

**La démonstration.** Le problème est celui d'estimer un point à partir de plusieurs estimations
séparées qui ne sont pas parfaitement indépendantes, en tenant compte de la confiance de chacune.
Aucune pièce de ce qui suit n'est neuve : l'estimateur est celui des moindres carrés généralisés [10],
la positivité de la perte est l'inégalité de Cauchy–Schwarz, le rétrécissement est le meilleur
prédicteur linéaire d'une grandeur mesurée avec bruit, et la validité de la matrice de dépendance est
le théorème du produit de Schur. Nous les écrivons pour l'objet de ce papier ; ce que le papier y
ajoute est leur chiffrage sur un MoE.
Posons qu'à une couche, pour un token, la bonne sortie est un vecteur $t$, et
que chaque expert en apporte une preuve,
$$e_i = a_i\,t + n_i$$
où $a_i$ est la part de signal qu'il porte et $n_i$ son erreur. Chaque expert donne ainsi une
estimation du point, $x_i = e_i / a_i$, d'erreur $n_i / a_i$. Les erreurs des experts dépendent les
unes des autres ; notons $S_t$ la matrice de cette dépendance pour ce token, de diagonale 1. La
covariance $V$ des erreurs d'estimation est celle de $S_t$, chaque terme divisé par $a_i a_j$ : sa
diagonale porte la confiance de chaque estimation, $a_i^2$, qui est l'inverse de sa variance, et le
reste leur dépendance. L'estimateur linéaire sans biais de variance minimale du point est
$$\hat t = \sum_i u_i\,x_i, \qquad u = \frac{V^{-1}\mathbf{1}}{\mathbf{1}^\top V^{-1} \mathbf{1}}, \qquad \operatorname{var}(\hat t) = \frac{1}{\mathbf{1}^\top V^{-1} \mathbf{1}}$$
dont le dénominateur est la confiance totale : la somme des confiances quand les estimations sont
indépendantes, celle d'une seule quand elles sont identiques. Écrite sur les sorties $e_i$, avec
$v_i = u_i / a_i$, c'est la combinaison de poids $v$ dont le rapport du signal au bruit est le plus
grand,
$$Q(v) = \frac{(v \cdot a)^2}{v^\top S_t\, v}$$
Elle est maximale pour
$$v^* \propto S_t^{-1} a, \qquad Q^* = a^\top S_t^{-1} a$$
qui est l'estimateur des moindres carrés généralisés, et $Q^*$ est la confiance totale ci-dessus. Combiner au mieux des estimateurs dont les
erreurs sont corrélées est un résultat classique des méthodes d'ensemble : la méthode d'ensemble
généralisée de Perrone et Cooper [10] en donne les poids optimaux en forme fermée. Au premier ordre en la
dépendance, cet optimum s'écrit
$$v^*_i \approx \frac{a_i}{1 + R_i}, \qquad R_i = \sum_{j \neq i} s_{ij}\,\frac{a_j}{a_i}$$
le poids que l'expert aurait s'il était seul, divisé par un plus sa recoupe avec les autres. Chaque
recoupe y est rapportée aux parts de signal, $a_j / a_i$, la racine du rapport des confiances : redire
une estimation plus sûre que soi compte plus que redire une estimation moins sûre. La forme est
exacte, et non plus seulement au premier ordre, quand la recoupe $R_i$ est la même pour tous les
experts, $a$ étant alors un vecteur propre de $S_t$. Elle ne rend jamais de poids négatif tant que
$R_i$ reste au-dessus de −1, ce que l'inversion exacte ne garantit pas : sur le relevé, l'optimum
exact donne un poids négatif à un expert dans 0,5 % des positions. Prise avec la recoupe signée, elle
y perd 0,02 % de l'optimum en médiane et 1,2 % au 99e centile. Quand les parts de signal sont
comparables, le rapport vaut 1 et $R_i$ est la somme des $s_{ij}$ : c'est la forme des votes à part
due du §4.1, où le poids du routeur tient lieu de part de signal.

Le routeur natif n'a appris qu'une compensation, celle de la dépendance moyenne $S_m$ : ses poids $w$
sont au mieux optimaux pour elle, soit $a = S_m w$. Pour un token dont la dépendance est
$S_t = S_m + D$, la perte de ces poids figés par rapport à l'optimum vaut, au second ordre en $D$,
$$1 - \frac{Q(w)}{Q^*} \approx \frac{(w^\top D\, S_m^{-1} D\, w)\,(w^\top S_m w) - (w^\top D\, w)^2}{(w^\top S_m w)^2} \;\geq\; 0, \qquad D = S_t - S_m$$
La positivité est l'inégalité de Cauchy–Schwarz. Dans ce modèle, la lecture par preuves fait donc, token
par token, au moins aussi bien que la compensation moyenne, et strictement mieux dès que la dépendance
du token s'écarte de la moyenne autrement que par un facteur d'échelle. **Le gain est proportionnel au
carré de l'écart entre la dépendance du token et la dépendance moyenne.**

**Chiffrée sur le relevé.** Nous prenons pour $S_t$ la ressemblance $s_{ij}$ du §4.1 entre les huit
experts natifs, et pour $S_m$ sa moyenne sur la couche, sur le relevé du §1.2 (dix couches, 4 360
positions). La perte des poids figés vaut 0,35 % de l'optimum en médiane, 0,57 % en moyenne, 1,2 % au
90e centile et 4 % au 99e ; 1,6 % en médiane à la première couche, 0,2 à 0,5 % ailleurs. Le rapport de la perte
exacte à sa valeur au second ordre vaut 0,99 en médiane, de 0,90 à 1,06 du premier au dernier décile,
et la pente en échelles logarithmiques 1,91 pour 2 prédit (figure 9). Cet accord vérifie que le
développement au second ordre tient sur ces données ; il ne teste pas le modèle de preuves, puisque la
perte exacte et son développement sont calculés sur les mêmes $S_t$ et $S_m$. Ce que le relevé
apporte, c'est la taille des écarts $D$ et le fait que les tokens réels restent dans le régime où le
développement vaut. Les votes du §4.1 en rattrapent une partie : la qualité
monte pour 87 % des positions, de 0,16 % de l'optimum en médiane, jugée dans l'échantillon (voir plus bas). Le gain prédit est donc d'une
fraction de pour cent par couche : c'est la taille d'un effet qu'un banc ne sépare pas du bruit (§3.3).

![**Figure 9** — La démonstration du §4.2, chiffrée sur le relevé du §1.2 (huit experts natifs, dix couches, 4 360 positions). À gauche : perte de qualité des poids figés par rapport à l'optimum, un point par token et par couche, selon l'écart entre la dépendance du token et la dépendance moyenne (échelles logarithmiques) ; la droite est la prédiction au second ordre, perte = écart au carré, et les gros points sont les médianes de dix groupes égaux de positions. À droite : par couche, en médiane, ce qu'il y a à gagner (la perte des poids figés, en pour cent de l'optimum) et ce que les votes à part due en rattrapent.](fig/figO9_preuve.svg)

**Ce qu'elle établit, et ce qu'elle n'établit pas.** Dans le modèle de preuves, l'estimation que rend
chaque couche est meilleure sous cette lecture, et le calcul en donne la taille. Elle n'établit pas que
le modèle gelé rend une meilleure réponse : elle porte sur une couche, et que les couches suivantes,
entraînées sur la combinaison native, tirent parti d'une meilleure estimation est l'hypothèse du
routeur réentraîné. Elle repose sur des hypothèses, dont plusieurs se testent.

*La confusion entre signal et erreur.* La dérivation veut la dépendance des erreurs $n_i$ ; nous
mesurons la ressemblance des sorties $e_i$, signal et erreur ensemble. Si deux experts se ressemblent
parce qu'ils portent tous deux le bon signal $t$, les compter comme un seul retire du signal. Rien, à
poids figés, ne sépare les deux : c'est la raison la plus directe de réentraîner le routeur pour qu'il
évalue chaque preuve seule.

*Une réalisation n'est pas une covariance.* La dérivation veut la covariance des erreurs, qui est une
espérance ; sur un token on n'observe qu'une réalisation des sorties. La ressemblance mesurée sur une
moitié des coordonnées de sortie, tirées au hasard, ne s'accorde qu'à 0,45 de corrélation avec celle de
l'autre moitié. Ramenée au vecteur entier, deux fois plus long, cette corrélation donne une fiabilité de
0,62 (correction de Spearman–Brown) : sur un token, près de 40 % de $s_{ij}$ est du bruit de mesure. Les chiffres
ci-dessus jugent chaque comptage contre la ressemblance même qui a fixé ses poids, et ne pénalisent donc
pas ce bruit. Jugés hors échantillon — les poids fixés sur une moitié des coordonnées, la qualité lue
sur l'autre — les comptages se rangent autrement :

| Comptage de la dépendance | Dans l'échantillon : positions améliorées, gain moyen | Hors échantillon : positions améliorées, gain moyen |
|---|---|---|
| somme signée (l'optimum au premier ordre à parts de signal égales) | 90,9 %, +0,39 % | 43,9 %, +0,01 % |
| valeur absolue de la somme (le comptage du §4.1) | 83,8 %, +0,29 % | 48,0 %, +0,06 % |
| somme des parties positives | 92,2 %, +0,35 % | 55,6 %, +0,10 % |
| somme des valeurs absolues par paire (forme canonique) | 74,1 %, +0,22 % | 53,9 %, +0,10 % |
| forme de l'estimateur, recoupe rapportée aux parts de signal : somme signée | 100,0 %, +0,64 % | 52,2 %, +0,13 % |
| forme de l'estimateur : somme des parties positives | 99,1 %, +0,55 % | 63,9 %, +0,23 % |
| forme de l'estimateur : forme canonique | 72,6 %, +0,33 % | 55,0 %, +0,18 % |

(Gains en pour cent de l'optimum, mesurés sur une moitié des coordonnées.) L'optimum théorique, qui
prend la dépendance avec son signe, perd presque tout son gain dès que le bruit de mesure compte ; les deux comptages qui
ne rendent jamais de poids à un expert, la somme des parties positives et la forme canonique, finissent
à égalité (+0,10 %) et devant les deux autres. Une dépendance comptée en positif agit comme une
régularisation : elle empêche le bruit de gonfler un poids. Entre ces deux comptages, la mesure hors échantillon ne tranche pas. Les trois dernières lignes
prennent la forme de l'estimateur : la part de signal $a_i$ au numérateur et chaque recoupe
rapportée aux parts de signal, avec $a = S_m w$ comme le suppose le modèle. Hors échantillon, le gain
passe de +0,10 % à +0,23 % de l'optimum avec les parties positives (écart sur les mêmes positions
+0,13 % [+0,11 ; +0,15], intervalle à 95 %) et de +0,10 % à +0,18 % en forme canonique (+0,08 %
[+0,06 ; +0,10]) ; l'ordre entre ces deux-là n'est pas établi. Les deux moitiés de la forme ne valent
qu'ensemble : la part de signal au numérateur sans le rapport fait moins bien que le poids du routeur
(−0,07 % et −0,05 %), et le rapport pris sur les poids du routeur donne +0,09 % et −0,03 %. Ces
chiffres viennent d'un seul texte. La covariance elle-même est une statistique de corpus : une table de dépendance moyenne
par paire d'experts, mesurée avant la génération, en est l'estimation propre (ci-dessous) ; elle filtre
ce bruit, que la mesure sur un seul token subit. 

**La forme rigoureuse.** C'est un estimateur rétréci entre les deux : la table, propre mais la même pour tous les tokens, et la mesure sur le token,
adaptative mais bruitée. La ressemblance mesurée sur un token est la dépendance vraie plus un bruit
de mesure ; le meilleur prédicteur linéaire de la dépendance vraie rétrécit donc l'écart mesuré à la
table d'un facteur λ égal à sa fiabilité, la part de la variance de cet écart qui n'est pas du bruit,
$$\tilde s_{ij} = \bar s_{ij} + \lambda\,(s_{ij} - \bar s_{ij})$$
et l'estimateur de la démonstration s'applique à cette dépendance rétrécie : l'inversion exacte, dont
la forme au premier ordre est l'approximation et la somme des parties positives une variante qui ne
rend jamais de poids à un expert. λ se mesure sans la cible, par l'accord de l'écart à la table entre
deux moitiés des coordonnées, sur des positions de calibration : 0,47 en médiane à huit experts,
0,33 à 16 et 0,17 à 64. Le bruit s'additionne sur les paires, et la part fiable baisse quand le nombre
d'experts monte. 

La mesure qui suit est hors échantillon en positions et en coordonnées : la table et
λ sont fixés sur une moitié des positions, les poids sur trois quarts des coordonnées, et la qualité
est lue sur le dernier quart, pour trois tirages des partages. En pour cent de l'optimum, à 8, 16 et
64 experts, le comptage sans rapport gagne +0,14, +0,16 et +0,05 ; la forme de l'estimateur sur la
ressemblance brute +0,28, +0,42 et −0,30 ; sur la ressemblance rétrécie, +0,26, +0,39 et +0,38 avec
les parties positives, +0,26, +0,39 et +0,40 avec la somme signée, +0,31, +0,49 et +0,59 par
inversion exacte. Rétrécie, la forme à parties positives améliore 77 % des positions à huit experts
et 87 % à 64, et fait mieux que le comptage sans rapport dans les trente couples de couche et de
tirage à chaque nombre d'experts de 8 à 64 (à 64 experts : +0,32 % [+0,27 ; +0,38], intervalle à
95 %). Elle ne concentre plus les poids : leur nombre effectif vaut 40,8 à 64 experts, contre 41,7
pour le routeur et 33,9 sur la ressemblance brute. L'inversion exacte donne un poids négatif à un
expert dans 0,3 % des positions à huit experts et 2,7 % à 64 ; sans rétrécissement, dans 38 %. Avec
la table seule, λ nul, le gain est nul. Borner le rapport des parts de signal à 1 retire près de la moitié du
gain. Entre la somme signée, les parties positives et l'inversion exacte, ces mesures ne tranchent
pas : elles sont jugées dans le modèle de preuves, sur un seul texte, avec une table par rang
d'expert et non par identité.

*Le cas d'une preuve par part.* L'inégalité est démontrée quand tous les experts estiment la même
cible. Dans le cas général d'une preuve par part, la positivité reste acquise — un estimateur linéaire
optimal domine tout estimateur à poids fixes — mais la formule au second ordre n'est pas redémontrée
ici.

*La diagonale.* Prendre $S_t$ de diagonale 1 suppose des erreurs de même variance d'un expert à
l'autre, ou une variance déjà portée par $a_i$. La dérivation vaut pour une covariance générale ; le
chiffrage fait cette simplification. De plus, $s_{ij}$ n'est pas une corrélation au sens usuel : il
vaut le cosinus des deux sorties multiplié par le rapport de la plus petite norme à la plus grande,
alors qu'une corrélation est invariante d'échelle. Deux experts de même direction et de normes
différentes ne comptent donc que pour partie comme dépendants ; c'est voulu — seul un même point de
chute vaut identité (§4.1) — mais cela écarte $S_t$ d'une matrice de corrélation. Elle reste une matrice de dépendance valide,
ce que la démonstration suppose : $S_t$ est semi-définie positive, comme produit terme à terme de la
matrice des cosinus, qui est une matrice de Gram, et du rapport de la plus petite norme au carré à la
plus grande, qui est lui-même un noyau positif ; sur le relevé, sa plus petite valeur propre ne
descend pas sous 0,51.

*La compensation moyenne.* Nous supposons les poids du routeur optimaux pour la dépendance moyenne de
la couche. Corriger seulement l'écart à cette moyenne, au lieu de la dépendance entière, rattrape
0,20 % de l'optimum en médiane, soit 64 % de la perte.

### 4.3 Ce que le comptage déplace

**Où tombe la sortie, mesuré hors ligne.** La norme et la direction d'une sortie de couche fixent
ensemble le point où elle tombe, et une petite variation de l'une ou de l'autre déplace ce point de
beaucoup : un cosinus de 0,999 est déjà un déplacement de 4,5 %. Nous mesurons donc le déplacement
du point de chute, $P = |y - y_{\text{nat}}| / |y_{\text{nat}}|$, token par token et couche par
couche, sans séparer la norme et l'angle. La sortie native est le zéro de cette échelle, pas une
cible. Comme repère d'une déformation ordinaire, ajouter le neuvième expert aux huit natifs déplace
le point de chute de 0,123 en médiane, et retirer le huitième de 0,147. Le relevé est celui du §1.2 : 64
experts calculés sans correction, dix couches, un texte. $P$ est le pas d'une couche ; il se compose
sur la profondeur et sur les tokens générés. Le tableau donne les votes au nombre natif, puis la loi mesurée avec et sans les
votes ; les quatorze lignes, exposant fixe compris, sont en annexe B.

| Réglage | Experts | $P$, médiane [P90] | P99 | Rapport au repère |
|---|---|---|---|---|
| votes | 8 | 0,042 [0,079] | 0,125 | 0,32 |
| votes, $c_l$ | 8 | 0,041 [0,074] | 0,116 | 0,31 |
| **loi mesurée** (lecture scalaire) | 16 | 0,220 [0,369] | 0,509 | 1,72 |
| votes, sur la loi mesurée | 16 | 0,235 [0,389] | 0,556 | 1,87 |
| **loi mesurée** (lecture scalaire) | 64 | 0,279 [0,454] | 0,626 | 2,19 |
| votes, sur la loi mesurée | 64 | 0,306 [0,503] | 0,778 | 2,45 |

(« Votes » : comptés à part due. Rapport au repère : médiane, token par token, de $P$ sur le
déplacement causé par le neuvième expert.)

Ces chiffres vérifient le mécanisme ; ils ne le jugent pas. À huit experts, le comptage déplace le
point de chute de 0,042 en médiane — 0,32 de ce que fait un expert ajouté, à chaque couche et
chaque token, composé sur la trajectoire — et il le déplace là où est la dépendance :
0,024 sur le dixième des tokens dont les experts natifs se recouvrent le moins, 0,087 sur le dixième
qui se recouvre le plus, une corrélation de rang de +0,70 avec le recouvrement là où les deux repères
donnent −0,21 et −0,25. La constante $c_l$ fait passer le dixième le plus recouvrant de 0,087 à
0,075 et la première couche de 0,079 à 0,070. En surcharge sans le comptage, le point de chute se
déplace moins sur les tokens dont les experts se recouvrent (corrélation de rang −0,34 à 16 experts,
−0,39 à 64), comme le veut la redondance ; avec le comptage, il s'y déplace davantage (de 0,175 à
0,240 sur le dixième le plus recouvrant, à 16 experts). Résoudre l'exposant par token fait tomber
plus près que l'exposant nominal à 64 experts, 0,279 contre 0,313 en médiane et 0,63 contre 0,84 au
99e centile, et autant à 16. Rien de tout cela ne dit si un déplacement est un gain : les experts
ajoutés en surcharge n'ont pas été entraînés à composer avec les huit natifs, et un point de chute
éloigné du natif est un écart, pas une erreur. Seul un banc juge sa direction (§3.3).

Le relevé a deux limites. Ses entrées viennent d'un modèle lancé à 64 experts sans correction, pas
du modèle natif. Et la sortie qu'il mesure est le mélange des experts routés, sans l'expert partagé
que ce modèle y ajoute, et sans le flux résiduel auquel la sortie de la couche s'ajoute : le point où
tombe la couche entière n'y est pas.

**Sur le flux.** Un second relevé fait tourner le modèle natif et calcule 64 experts à chaque couche
sans les laisser changer la trajectoire, de sorte que chaque bras se lit sur le flux natif ; il garde
le flux résiduel et l'expert partagé. À la couche 0, la sortie du moteur égale la formule hors ligne,
comptage et $c_l$ compris, à un dix-millième près. Le mélange routé pèse 0,205 de la sortie $h$ de la
couche (résiduel, expert partagé et mélange), l'expert partagé 0,129. Mesuré sur la couche entière,
$|y_{\text{bras}} - y_{\text{nat}}| / |h|$, en médiane sur les couches 0, 3, 7, …, 39 :

| Bras | Point de chute sur le mélange | Point de chute sur la couche | Rapporté à un 9e expert |
|---|---|---|---|
| 9e expert ajouté (repère) | 0,137 | 0,0268 | 1,00 |
| 8, votes à part due | 0,037 | 0,0074 | 0,26 |
| 8, les mêmes, avec $c_l$ | 0,037 | 0,0074 | 0,26 |
| 16, sans le comptage | 0,247 | 0,0482 | 1,75 |
| 16, votes à part due | 0,261 | 0,0507 | 1,88 |
| 64, sans le comptage | 0,308 | 0,0607 | 2,21 |
| 64, votes à part due | 0,336 | 0,0659 | 2,44 |

Au nombre natif, les votes déplacent la couche d'un quart de ce que fait un expert ajouté ; à 64
experts, la loi la déplace d'un peu plus du double, et les votes un peu plus loin, comme le doit une
correction hors moyenne. Ce sont des déplacements à une couche ; sur la profondeur et les tokens ils
se composent, et seul un banc les juge.

**Dans le moteur.** Le rejeu forcé du §3.2, comme garde-fou contre la casse et non comme mesure de
qualité :

| 64 experts sélectionnés, nombre imposé | Même premier choix que le natif | Divergence au natif |
|---|---|---|
| 8, sans le comptage | 98,6 % | 0,0049 |
| 8, votes à part due | 98,0 % | 0,0078 |
| 8, les mêmes, avec $c_l$ | 98,2 % | 0,0081 |
| 16, sans le comptage | 97,3 % | 0,023 |
| 16, votes à part due | 97,0 % | 0,032 |
| 64, sans le comptage | 96,5 % | 0,042 |
| 64, votes à part due | 95,8 % | 0,064 |

À huit experts sans le comptage, l'exposant et le gain valent 1 et les poids sont ceux du natif ;
les 1,4 % de premiers choix qui diffèrent encore viennent du chemin de calcul, ce que confirme un
second réglage qui retrouve les poids natifs par une autre voie (98,7 % et 0,0049). Rien ne casse.
Tel qu'il est implémenté, le comptage coûte du débit : il tourne sur le processeur, couche par
couche, après les experts. Le chemin qui sélectionne 64 experts et en garde huit génère 32 tokens
par seconde sur un essai court où le natif en génère 47,5 ; avec le comptage, 23,3 sur le passage
AIME du §3.3, contre 45,5 au natif. Le moteur n'a pas été optimisé pour cela.

### 4.4 La compensation mesurée, et la preuve lue dans l'expert

**Pourquoi compter les votes.** Le routeur a été entraîné avec les experts,
sur huit vecteurs pondérés. Sans aucune correction, le modèle donne donc une réponse juste en
moyenne : la compensation entre experts a été apprise une fois, pour toutes les entrées, et elle est
figée dans les poids. Compter les votes à part due tient que cette compensation n'est pas optimale
hors du cas moyen — là où les experts d'un token dépendent les uns des autres plus, ou moins, que
d'habitude, une compensation figée les compte mal. L'étape au-delà de ce papier est de réentraîner
le routeur en surcouche, experts gelés : passer d'un routeur qui pèse des vecteurs compensés à un
routeur qui évalue chaque preuve seule, l'indépendance entre elles étant mesurée ensuite par le
comptage du §4.1. La combinaison serait alors statistiquement juste par construction, et notre
hypothèse est que c'est elle qui porte le mieux la surcharge. Ce n'est pas testé. 

**Travaux voisins.** Des travaux voisins agissent sur la même dépendance par l'entraînement et laissent l'agrégation telle quelle : [13]
pénalise le cosinus au carré entre les activations des experts retenus pour un même token, [14]
propose d'entraîner les sorties des experts vers une base orthogonale, et la revue [12] rapporte une
pénalité de corrélation ajoutée à l'erreur du mélange d'experts. Dans ce que nous en avons lu, aucun
ne change la somme pondérée, et aucun ne lit la norme avec le cosinus. 

**La compensation, mesurée le long de la trajectoire.** Cette compensation se mesure le long de la trajectoire d'un token. La sortie d'une couche est le point d'entrée de la suivante, et la
somme des pas fait la trajectoire ; en prenant pour destination l'état du flux à la dernière couche
relevée, le pas composé d'une couche couvre une part positive du chemin restant à 90 à 99 % des
positions à partir de la couche 11. Mais une fois retiré son propre pas, un expert natif ne va dans le
sens du reste du chemin que dans 33 à 41 % des cas aux couches 7 à 23, et d'autant moins que le
routeur le pèse (corrélation de rang de −0,09 à −0,29). Les experts ajoutés, calculés sans être
écrits dans le flux, y vont dans 54 à 66 % des cas à partir de la couche 11. Ces chiffres viennent
d'un seul texte.

**Ce que les mesures en disent déjà.** Compter les votes à part due, c'est lire la sortie d'une couche
comme une estimation à partir de preuves plus ou moins dépendantes, et non comme une somme de vecteurs
pondérés. Au nombre natif, ce changement de lecture déplace le point de chute de chaque couche d'un
quart à un tiers de ce que fait un expert ajouté (§4.3), et il se compose sur les quarante couches. La
qualité mesurée reste au niveau du natif (§3.3). Le réseau tolère donc cette lecture, ce qui est la
condition pour qu'un routeur réentraîné, experts gelés, puisse en tirer parti. Le point de départ d'un
tel entraînement est au niveau natif : sur des textes écrits par des humains, la perte de prédiction du
modèle recompté (votes avec $c_l$) ne se distingue pas de celle du natif — +0,007 nat [−0,019 ; +0,034]
sur des solutions de mathématiques, +0,003 [−0,004 ; +0,011] sur du code, intervalles à 95 % — et sur
AIME il résout 75 et 72 problèmes contre 74. Le comptage peut donc être actif dès le premier pas, sans
phase de rattrapage. Qu'il y ait une capacité
à en tirer n'est pas montré ici.

**Trois lectures, de la somme de vecteurs à la preuve.** La combinaison d'une couche peut lire ses
experts de trois façons, de la moins à la plus informée :

| Lecture | Ce qu'elle connaît | Quand |
|---|---|---|
| routeur de vecteurs (le modèle natif) | un poids par expert | avant les experts |
| table par paire | la dépendance moyenne de chaque paire d'experts, mesurée sur un corpus | avant les experts |
| comptage sur les sorties (§4.1) | la dépendance réelle des experts sur ce token | après les experts |

Un routeur de vecteurs est un modèle d'ordre un : le poids d'un expert ne dépend pas de ceux qui sont
choisis avec lui. Une table de dépendance moyenne par paire ajoute l'ordre deux,
$$w_i = \frac{q_i}{1 + \sum_{j \in K,\, j \neq i} \bar{s}_{ij}}$$
où $K$ est l'ensemble des experts choisis pour ce token : le même expert pèse différemment selon ses
voisins, ce qu'un routeur seul ne peut pas exprimer. La table ne dépend que de l'identité des experts
choisis ; elle se lit donc avant leur calcul, ne coûte qu'une lecture en mémoire et peut piloter la
garde du §2.2. Elle ne saisit que la part stable de la dépendance, celle qui tient à la paire ; la part
propre au token reste au comptage sur les sorties. Dans la démonstration ci-dessus, elle remplace la
dépendance moyenne de la couche par celle de l'ensemble choisi, et l'écart $D$ dont la perte est le
carré s'en trouve réduit. Quelle part de la dépendance tient à la paire, et quelle part au token,
n'est pas mesuré ici : le relevé ne garde pas l'identité des experts.

**Une objection : le routeur ne voit pas les sorties des experts.** Il calcule ses poids avant
eux et ne peut donc pas connaître leur dépendance sur ce token, réentraîné ou non. La table par paire y
répond pour la part stable ; pour le reste, le comptage demeure une étape après les experts. 

**La preuve lue dans l'expert.** Une preuve peut aussi se lire dans l'expert lui-même, sur son entrée et avant sa sortie. Chaque unité cachée d'un expert lit l'entrée le
long d'une direction, sa clé ; un expert en a 512. Nous avons rejoué les experts hors ligne à partir du
flux relevé et des poids du modèle (sorties reproduites à 2 % près) et mesuré où tombe le point
d'entrée par rapport aux clés de chaque expert : angle à la clé la plus proche, nombre de clés
proches, part de l'entrée contenue dans l'espace des clés, regroupement des clés proches, force des
clés proches, seize mesures en tout. La pertinence d'un expert est la part du chemin restant que
couvre son pas, sans son propre pas pour les experts natifs. 

**Redondance, et pondération en deux étages.** Ces mesures sont très redondantes : avec
le poids du routeur, les dix-sept preuves en valent 3,3 indépendantes pour les huit experts natifs et
4,0 pour les experts ajoutés. Dédupliquées par la forme canonique puis pondérées avec le poids du
routeur, et jugées hors échantillon sur six couches (corrélation de rang avec la pertinence, médiane
des couches), elles donnent 0,20 pour les experts natifs et 0,14 pour les experts ajoutés, contre 0,15
et 0,08 pour le poids du routeur seul. La preuve lue dans l'expert fait à elle seule mieux que celle du
routeur pour les experts ajoutés (0,12, écart de +0,04 [+0,03 ; +0,06], intervalle à 95 % par
rééchantillonnage de blocs de positions) ; pour les experts natifs l'écart n'est pas établi (0,18,
+0,04 [−0,01 ; +0,07]). Réunies, elles font mieux que le routeur seul dans les deux cas (+0,06 [+0,05 ; +0,08] et +0,05 [+0,01 ; +0,08]). Prédire n'est pas employer : aucune règle qui se sert de cette preuve pour choisir ou repeser les experts n'a montré de gain à ce jour. Avec des poids fixés sur l'énoncé du problème et jugés sur
le raisonnement écrit par le modèle, puis l'inverse, l'ordre tient pour les experts ajoutés (0,11 et
0,10 pour la preuve de l'expert, 0,09 et 0,06 pour le routeur) et pas pour les experts natifs. 

**Pourquoi la forme native ne porte pas au-delà de son cadre.** Sur les experts natifs, ce n'est pas la preuve de l'expert qui est plus faible, c'est le routeur qui est plus fort : son lien
avec la pertinence vaut 0,15 pour les huit experts qu'il a appris à peser et 0,08 pour ceux qu'il n'a
jamais écrits, et la preuve de l'expert lui ajoute à peu près autant dans les deux cas. Le routeur fait
donc déjà une partie de ce travail pour les experts natifs, mais sous une forme qui ne vaut que dans
l'équilibre des huit : entraîné sur l'erreur de la sortie mélangée, chaque expert annule le résidu que
laissent les autres, et ce qu'on demande à l'un change dès que change un autre [11]. Cette forme ne
porte pas au-delà de son cadre : ajouter des experts bute sur un mur [2], en retirer demande de
recalibrer le gain [1], et les experts écrits vont contre le reste du chemin aux couches du milieu.
Une preuve vaut pour l'expert seul, et se compte de la même façon qu'on en ajoute ou qu'on en retire.


**Forme canonique ou inversion exacte.** La preuve de l'expert et celle du routeur se recoupent peu (0,11 à 0,15), et la pondération donne 62 à 70 % du
poids à la preuve de l'expert. Sans déduplication, la moyenne des mêmes preuves donne 0,17 et 0,10.
L'inversion exacte atteint la même précision que la forme canonique (0,20 et 0,15), mais elle prend au
bruit 2,6 à 4 fois plus, et ses poids n'ont aucun rapport d'une couche à l'autre (ressemblance de 0,00
contre 0,76 pour la forme canonique, experts ajoutés) : avec dix-sept preuves pour quatre
indépendantes, elle n'a pas de solution unique. Pour les experts ajoutés la fonction est la même à
toutes les couches ; pour les experts natifs elle ne l'est pas, le lien du poids du routeur avec la
pertinence y changeant de signe d'une couche à l'autre. Lire les clés demande le premier des trois
produits de l'expert, pas sa sortie. Ces mesures viennent d'un seul texte de 440 positions, la
pertinence y est un progrès le long de la trajectoire et non un résultat de banc, et pour les experts
natifs elle mêle la justesse de l'expert et la compensation par les autres.

## 5. Les champs ouverts

*Statut de cette partie : des champs ouverts. Rien n'y est revendiqué ; ce qui a été mesuré est dit comme tel.*

### 5.1 Réentraîner le routeur

La combinaison native ne porte pas au-delà de son cadre (§4.4). L'étape suivante est de réentraîner le routeur en surcouche, experts gelés, pour qu'il évalue chaque preuve seule. Trois objections viennent d'abord, avec l'énoncé de ce réentraînement.

**Trois objections au réentraînement.** *Demander à chaque expert d'estimer la cible entière lui retire sa spécialisation.* Un MoE compose des
morceaux complémentaires : la combinaison native ne va que 5 % plus loin que des experts indépendants
(§4.1), et le modèle de preuves ne décrit donc aujourd'hui que cette part partagée. La forme à viser
n'est pas que chaque expert vise tout, mais une preuve par part,
$$e_i = A_i\,t + n_i$$
où $A_i$ est la part de la cible que voit l'expert. Des parts disjointes se composent comme
aujourd'hui ; des parts qui se recouvrent se dédoublonnent sur leur recouvrement. La composition et la
spécialisation sont conservées, et le cas de la démonstration, où tous visent la cible entière, en est
le cas particulier.

*La cible n'est pas observée.* La dérivation a seulement besoin qu'elle existe. Un entraînement doit
dire de quoi chaque expert est la preuve ; c'est la question ouverte de cette partie. 

**L'énoncé.** Son énoncé remonte au papier d'origine des mélanges d'experts [11]. Entraîné sur l'erreur de la sortie mélangée, chaque expert doit annuler le résidu que
laissent les autres, et ce couplage les fait coopérer : c'est le format des MoE des modèles de langue.
Entraîné sur sa propre erreur pondérée par sa probabilité, ou sur la vraisemblance d'un mélange de
gaussiennes, chaque expert doit produire la sortie entière et non un résidu, et le poids du routeur
devient une probabilité. [11] fait ainsi concourir les experts jusqu'à ce qu'un seul réponde ; l'énoncé
visé ici garde plusieurs réponses et les fusionne. Le routeur compte 21 millions de paramètres
(40 couches de 2 048 par 256), contre 805 millions par couche pour les experts. Experts gelés, il s'agit d'apprendre, pour chaque
expert, la lecture qui fait de sa sortie une estimation de la cible de la couche, et pour le routeur la
confiance de chaque estimation ; la recoupe des erreurs est tenue par la table par paire et par le
comptage, et l'agrégation est l'estimateur de la démonstration. 

**De bout en bout : la forme visée, et ce qu'elle demande.** Entraîné couche par couche, cet énoncé demande une cible pour chaque couche, qui reste à définir. Entraîné de bout en bout, il n'en
demande pas : le routeur seul, experts gelés, s'ajuste sur la perte de prédiction du modèle, l'agrégation
de la démonstration étant active pendant l'entraînement, et la perte finale tient lieu de cible. C'est
la forme visée à terme. Elle demande le modèle en pleine précision, environ 70 Go, et le gradient à
travers ses quarante couches, pour 21 millions de paramètres ajustés : l'ordre d'une carte de 80 Go
pendant quelques heures. Toutes les mesures de ce papier ont été faites sur une seule carte de 12 Go
avec 64 Go de mémoire, ce qui ne le permet pas ; cet entraînement n'est donc pas fait ici. Le papier
en fournit l'énoncé, la forme de l'agrégation et la procédure de calibration de la table et de λ.
L'expérience est ouverte à qui dispose de ces moyens, et nous la mènerions volontiers avec eux.

*Le gain d'un ensemble sature.* Ajouter des preuves fait baisser la variance de l'estimation jusqu'à un
plancher, la corrélation de leurs erreurs. C'est une borne sur le gain, que le comptage optimal atteint
sans la franchir, pas une objection à la lecture.

Le protocole, les données et le résultat en qualité, avec le comptage du §4.1 appliqué au routeur réentraîné, sont une suite éventuelle.

### 5.2 Fusionner plusieurs modèles de langue

Un cran plus loin, le même format s'applique au-dessus du modèle : plusieurs modèles de langue fusionnés comme le sont ici les experts. C'est une fusion en ligne : elle se fait à l'inférence et laisse intacts les poids de chaque modèle, à la différence d'une fusion des poids. Chaque modèle y joue le rôle d'un expert, avec une preuve externe, celle d'un routeur ou d'un juge qui prédit sa pertinence, une preuve interne, ce qu'il lit de sa propre situation comme l'expert lit ses clés, et une recoupe avec les autres à dédupliquer. Des modèles frères, issus du même entraînement, sont fortement redondants : c'est le cas où compter les preuves à part due pèse le plus. Deux choses changent à ce niveau. Les sorties de deux modèles ne vivent dans le même espace que s'ils sont frères ; sinon leur recoupe se mesure sur leurs distributions de tokens. Et la preuve interne d'un modèle entier reste à définir. Rien de cela n'est mesuré ici, et nous n'avons pas recensé les travaux existants sur les ensembles et le routage de modèles de langue ; c'est une suite éventuelle, ouverte elle aussi.

### 5.3 Pourquoi c'est possible

Ce qui relie les trois objets de ce papier, la surcharge d'un MoE, le
routeur réentraîné et la fusion de plusieurs modèles, est que la preuve statistique est un référentiel
commun. Un vecteur n'a de sens que dans son espace, et deux espaces différents ne se combinent pas. Une
preuve se ramène à deux grandeurs, son lien avec la cible et sa recoupe avec les autres, quel que soit
l'objet qui la porte : une unité cachée, un expert, une couche, un modèle. Une agrégation de preuves
est elle-même une preuve, avec son lien et sa recoupe, de sorte que le même opérateur s'applique à
l'étage du dessus sans rien changer : la combinaison est fractale. Nous l'avons mesuré jusqu'à
quatre étages, sur les mêmes preuves. Combinées en grappes de trois, recommencées jusqu'à n'en avoir
qu'une (trois étages), ou par familles puis avec le poids du routeur (quatre étages), elles donnent le
même lien avec la pertinence que traitées d'un coup, à 0,008 près, sans prendre davantage au bruit
(0,001 à 0,011), et le résultat dépend peu de la partition en grappes (écart-type de 0,002 à 0,006). 

Trois conditions restent à tenir pour que cela vaille à tous les étages. La première : une cible commune, par rapport à laquelle le lien se mesure. Nous avons pris
ici le progrès le long de la trajectoire, qui en tient lieu. La deuxième : que chaque étage donne des
preuves. Les experts actuels écrivent des vecteurs qui se compensent. Ces vecteurs se combinent mal,
mais chacun est déjà une preuve, qu'on peut lire sans réentraîner le modèle : c'est ce que font le
comptage des votes et la lecture des clés. Cette preuve est imparfaite, parce qu'elle mêle ce que
l'expert apporte et ce que les autres compensent. Réentraîner le routeur donnerait des preuves
propres. La troisième : que l'erreur ajoutée à chaque étage reste petite quand les étages
s'enchaînent. Nous ne l'avons pas mesuré au-delà de quatre étages, ni sur des étages de nature
différente.

## 6. Discussion et limites

### 6.1 Portée : la combinaison, pas la sélection

Un mécanisme voisin, plus tentant, a été testé et retiré : appliquer la même logique de
déflation-par-redondance non pas aux poids de combinaison mais au **choix** des experts
lui-même (re-scorer les logits de routage avant le top-k pour favoriser la nouveauté plutôt que
la redondance). Isolé par ablation, ce mécanisme est le seul des composants testés à **casser**
systématiquement la sortie (dérive hors-sujet, boucles), alors que la combinaison seule
(déflation + concentration logarithmique) reste cohérente dans les mêmes conditions. La loi de
ce papier s'applique **exclusivement à la pondération des experts déjà sélectionnés** — elle ne
touche jamais à quels experts sont choisis.

### 6.2 Travaux voisins, trouvés après coup

Nous n'avons découvert les travaux ci-dessous qu'une fois les mesures de ce papier faites, et
sommes arrivés indépendamment à certains de leurs constats. Nous lisons cette convergence comme
une confirmation de leurs résultats : deux chemins, partis de questions différentes, qui mènent
au même diagnostic le rendent plus probable. Sur le diagnostic partagé avec Chen et Yao, l'énoncé
publié est le leur.

**La combinaison est calibrée pour le $k$ d'entraînement.** Chen et Yao [1] arrivent, par l'autre
sens, au diagnostic des §1.1 et §1.2 : la renormalisation habituelle des poids retenus lie le gain de
la branche des experts au $k$ de l'entraînement, et la dégradation observée quand on change $k$ à
l'inférence mêle deux effets, la perte d'experts et un gain mal calibré. Ils *baissent* $k$, sans
entraînement, sur un modèle de même géométrie que le nôtre (Qwen3.6-35B-A3B, 256 experts, $k$
natif 8) : ils calculent $k_1$ experts mais normalisent leurs poids par la masse du routeur des
$k_2 \geq k_1$ premiers, ce qui rétablit le gain d'entraînement et leur permet de calculer quatre
experts au lieu de huit pour une perte faible. Leur mécanisme est celui auquel la garde de calcul
du §2.2 arrive par l'autre côté : calculer peu d'experts, et tirer leur gain d'un ensemble plus large
que celui qui est calculé. Ce qui diffère est ce qui fixe ce gain. Ils normalisent par la masse du
routeur d'un ensemble de référence choisi pour chaque couple $(k_1, k_2)$, ce qui déplace la sortie
de tous les tokens dans le même sens quoi qu'apportent les experts ; la première version de notre
garde avait le même genre de référence cachée dans sa fenêtre (§2.2). La correction du §2.1 ne prend ni
ensemble ni fenêtre de référence : elle se calcule sur le nombre effectif d'experts pesés, et
laisse la norme libre de suivre les preuves. À côté de leur résultat, ce papier décrit
la géométrie qui sous-tend le diagnostic — sorties d'experts presque orthogonales, amplitude fixée par le nombre
effectif d'experts, le logarithme comme multiple qui préserve le mieux la sortie native — ainsi
que la forme par token et sa garde de calcul.

**Monter $k$ bute sur un mur.** Elastic MoE [2] nomme la panne décrite aux §1.1 et §3.1, un « mur de
mise à l'échelle à l'inférence » : les performances se dégradent dès que $k$ dépasse un peu sa
valeur d'entraînement. Il l'attribue à un manque de collaboration apprise entre experts et le
lève par un post-entraînement, après lequel les performances croissent avec $k$ jusqu'à deux ou
trois fois la valeur d'entraînement. La loi de ce papier lève ce mur pour la
stabilité sans aucun entraînement, jusqu'à seize fois le $k$ natif sur les essais du §3.1 : là où la
surcharge sans correction tombe à 11 items exacts sur 20 et boucle, le modèle corrigé en garde 20 sur
20 et des réponses longues cohérentes. Elle attribue le mur à la dilution (§1.2). Elle ne revendique pas
le gain de performance que [2] obtient par post-entraînement (§3.3).

**Un nombre d'experts par token.** Faire varier le nombre par token a été proposé avec un routeur
entraîné — seuil sur la masse du routeur [3], porte apprise [4], experts qui ne calculent rien [5]
— et, sans entraînement, pour calculer *moins* d'experts que le natif : coude dans les poids triés
du routeur [6], saut d'experts à budget global [7], nombre par couche [8], élagage combiné au
remplacement de l'expert le plus faible, réglé sur des données de calibration [9]. Au §2.2 le
nombre est une sortie de la forme par token et de la garde ; il peut tomber sous le natif ou le
dépasser. Le remplacement de [9] améliore le raisonnement en changeant les experts choisis, là où
le re-score par nouveauté du §6.1 cassait la sortie : les deux agissent sur la sélection de façons
différentes, et la portée de ce papier reste la combinaison. Les méthodes sans entraînement ci-dessus
gardent la renormalisation habituelle des poids retenus à somme fixe [6, 7], ou une masse de
référence [1] ; dans ce que nous en avons lu, aucune ne corrige l'effet du nombre d'experts
indépendamment de leurs directions.

### 6.3 Limites

Petit-n, un modèle, panels internes appariés — pas un résultat de benchmark public. Le pic
d'exposant optimal n'a été localisé précisément qu'à un seul $k$ intermédiaire ($k{=}24$,
$\gamma \approx 1{,}6$) et ne se sépare pas proprement de $\log_8$ à cette échelle — c'est le test
de charge extrême ($k{=}128$) qui départage la loi logarithmique des alternatives, pas un
ajustement fin à charge modérée. L'amélioration en génération créative (environ 15 % d'erreur
résiduelle en moins) repose sur cinq questions et n'a pas été répliquée. La stabilité en usage agentique long (milliers de tokens, boucles de raisonnement) à
$k$ élevé n'a pas été validée aussi rigoureusement que la génération courte — un $k$ modérément
gonflé s'est montré instable dans un usage agentique réel malgré une bonne tenue en test court,
ce qui nous a fait revenir au $k$ natif en production par défaut, le $k$ gonflé restant un mode
opt-in pour la génération ouverte non-agentique.

La réplication du §3.1 porte sur un modèle et de petits échantillons (20 items exacts et quatre
questions longues par bras). Les bancs de raisonnement du §3.3 sont un passage par bras sur un
modèle, et quelques raisonnements atteignent encore le budget (6 000 tokens sur MATH-500, 12 000 sur
AIME) ; sur AIME, un ou deux problèmes de plus ou de moins sont dans le bruit. Le gain du §2.1 a tourné dans le moteur avec 64 experts sélectionnés et, sur AIME, avec 16 (§3.3) ; pour 16 et 32 experts actifs dans une fenêtre de 64 il est recalculé hors ligne. Le réglage « le nombre
d'abord » du §2.2 a tourné sur AIME avec le nombre imposé à huit, et à 64 experts sur 19 problèmes ; la loi mesurée y a tourné avec seize experts sélectionnés, seule et avec le comptage, un passage par bras ;
ailleurs il n'est mesuré qu'en cohérence. Plusieurs effets rapportés ici
sont de quelques pour cent ; sur un modèle gelé c'est la plage où les réponses changent, et aucun
n'est écarté comme négligeable.

La géométrie des §1.2 et §2.1 repose sur un seul texte de 436 positions, à dix couches d'un seul
modèle, et sur les 64 premiers experts : rien n'a été relevé au-delà de 64 experts actifs, et les
cibles citées pour 128 sont celles du logarithme, pas des optimums mesurés. L'optimum du §1.2 est
plat. La forme par token a tourné à $k{=}64$ et $k{=}128$ ; avec les 256 experts actifs elle a
seulement été démarrée, pas mesurée. Les 20 items du §3.2 sont de l'arithmétique simple et
détectent une casse ; la mesure continue couvre 1 660 tokens d'un seul passage. Le garde du §2.2
est mesuré à 64 experts, sur une seule carte et une seule répartition (les experts de 20 couches
en mémoire centrale) ; ses débits changent de quelques tokens par seconde d'une série à l'autre
(45 à 50,5 au natif). Le
plafond d'emplacements suppose qu'aucun token ne garde plus d'experts que le plafond, et le
maximum n'a été relevé que sur quatre questions. En prose, à $k{=}128$, l'accord avec le modèle natif tombe à 88 % même à la cible donnée par le
logarithme, et la mesure ne sait pas distinguer une érosion d'une formulation tout aussi valable.

Le comptage du §4.1 repose sur le même relevé, un texte à dix couches, et
sa constante $c_l$ est mesurée sur ce texte. La mesure du point de chute du premier relevé porte sur le
mélange des experts routés ; le second, un texte de 440 tokens, la donne sur la couche entière. Un déplacement mesuré hors ligne est un
écart au natif, pas une qualité.

La démonstration du §4.2 est faite dans un modèle de preuves, à une couche ; ses chiffres viennent des
huit experts natifs du relevé du §1.2.

La certitude du §3.2 se lit sur un seul rejeu de 1 660 tokens écrit par le natif, et sur 884 positions
par texte pour les textes écrits par des humains.

**Ce que ce papier assemble, et ce que la mesure en profondeur doit compléter.** Les briques de la
lecture par preuves ne sont pas neuves, et nous ne les redémontrons pas. Combiner au mieux des
estimateurs dont les erreurs sont corrélées est un résultat établi des méthodes d'ensemble [10], où la
diversité d'un ensemble s'écrit comme la covariance entre ses membres [18]. La fusion linéaire optimale
de deux estimations demande leurs covariances croisées, et les fusionner comme si elles étaient
indépendantes sous-estime l'erreur ; la localisation coopérative en a tiré des fusions prudentes [15].
Le positionnement par satellites pondère ses mesures par l'inverse de leur matrice de covariance,
condition sous laquelle les moindres carrés pondérés sont l'estimateur linéaire sans biais de variance
minimale, et la géométrie des satellites y fixe la précision [17]. Des observations corrélées valent
moins d'observations indépendantes, leur nombre effectif, qui pour une même corrélation ρ entre toutes
s'écrit n / (1 + (n − 1) ρ) [16] ; la forme canonique s'y ramène quand toutes les recoupes sont égales.
Entraîner chaque expert à produire la sortie entière plutôt qu'un résidu remonte à [11]. 

Ce que ce papier apporte est l'endroit où ces briques sont posées, l'agrégation d'un MoE déjà entraîné, et de
premières mesures. La stabilité en surcharge est mesurée sur bancs (§3.1 à §3.3). Le reste l'est hors
ligne, sur un texte de 440 positions et dix couches sur quarante : la forme de l'estimateur sur la
ressemblance rétrécie gagne 0,26 à 0,40 % de l'optimum de 8 à 64 experts ; aux couches du milieu, 33 à
41 % seulement des experts natifs vont dans le sens du reste de la trajectoire ; la preuve lue sur les
clés d'un expert ajouté prédit sa pertinence à 0,12 contre 0,08 pour le poids du routeur ; dix-sept
preuves en valent quatre indépendantes ; et jusqu'à quatre étages de combinaison donnent le même résultat
qu'un seul à 0,008 près. Ces chiffres établissent que les effets existent et en donnent l'ordre de grandeur,
pas leur étendue. La mesure en profondeur vient en complément : d'autres textes et d'autres modèles,
toutes les couches, la pertinence lue sur la réponse finale plutôt que sur la trajectoire, le modèle
tournant réellement sous la pondération par preuves, des étages de nature différente, et l'entraînement de
bout en bout.

### Références

[1] X. Chen, H. Yao. *Training-Free Halving of Activated Experts in Fine-Grained
Mixture-of-Experts Models.* arXiv:2609.04575.
[2] N. Gu, Z. Zhang, Y. Feng, et al. *Elastic MoE: Unlocking the Inference-Time Scalability of
Mixture-of-Experts.* arXiv:2509.21892.
[3] Q. Huang, Z. An, N. Zhuang, et al. *Harder Task Needs More Experts: Dynamic Routing in MoE
Models.* ACL 2024.
[4] Y. Guo, Z. Cheng, X. Tang, Z. Tu, T. Lin. *Dynamic Mixture of Experts: An Auto-Tuning Approach
for Efficient Transformer Models.* arXiv:2405.14297.
[5] Z. Zeng, Y. Miao, H. Gao, H. Zhang, Z. Deng. *AdaMoE: Token-Adaptive Routing with Null Experts
for Mixture-of-Experts Language Models.* arXiv:2406.13233.
[6] R. Pan, R. Liu, D. Fang, A. Andrei, R. Wu. *Elbow-Based MoE Routing: A Training-Free Inference
Time Plugin for Expert Selection.* arXiv:2608.04401.
[7] Z. Xu, Z. Zhao, X. Hu, et al. *ACE: Adaptive Calibration-Free Expert Skipping for MoE-based
LLMs.* arXiv:2609.05228.
[8] K. T. Chitty-Venkata, S. Madireddy, M. Emani, V. Vishwanath. *LExI: Layer-Adaptive Active
Experts for Efficient MoE Model Inference.* arXiv:2509.02753.
[9] Y. Chen, P. Wang, Y. Shao, N. Zeng, C. Xu, J. Cheng. *Ban&Pick: Enhancing Performance and
Efficiency of MoE-LLMs via Smarter Routing.* arXiv:2509.06346.
[10] M. P. Perrone, L. N. Cooper. *When Networks Disagree: Ensemble Methods for Hybrid Neural
Networks.* Dans R. J. Mammone (éd.), *Neural Networks for Speech and Image Processing*,
Chapman-Hall, 1993.
[11] R. A. Jacobs, M. I. Jordan, S. J. Nowlan, G. E. Hinton. *Adaptive Mixtures of Local Experts.*
Neural Computation 3, 79–87, 1991.
[12] S. Masoudnia, R. Ebrahimpour. *Mixture of experts: a literature survey.* Artificial Intelligence
Review, 2012, doi:10.1007/s10462-012-9338-y.
[13] R. Hu, Y. Cao, B. Kong, M. Sun, K. Yuan. *Synergistic Intra- and Cross-Layer Regularization
Losses for MoE Expert Specialization.* arXiv:2602.14159.
[14] Y. Su, Y. Liu. *Variational Inference, Entropy, and Orthogonality: A Unified Theory of
Mixture-of-Experts.* arXiv:2601.03577.
[15] C. Cros, P.-O. Amblard, C. Prieur, J.-F. Da Rocha. *Optimality of Split Covariance Intersection
Fusion.* arXiv:2307.14741.
[16] S. I. Watson. *Efficient design of geographically-defined clusters with spatial
autocorrelation.* Journal of Applied Statistics 49(13), 3300–3318, 2021.
[17] P.-H. Lee, H. Leib. *A Machine Learning Framework for Weighted Least Squares GNSS Positioning
based on Activation Functions.* arXiv:2605.21461.
[18] G. Brown, J. L. Wyatt, P. Tiňo. *Managing Diversity in Regression Ensembles.* Journal of
Machine Learning Research 6, 1621–1650, 2005.

## Annexe A. Où part le temps à budget égal

Cette annexe détaille les mesures de débit résumées au §2.2. Elles ont été prises avec le réglage
antérieur, où l'exposant est résolu sur toute la fenêtre avant la garde.

**Résoudre l'exposant sur la carte.** L'exposant par token est une bissection sur quelques
centaines de nombres. Faite sur le processeur, elle impose un aller-retour par couche ; écrite
comme une seule opération sur la carte, elle ramène le nombre de passages processeur-carte par
token de 122 à 42 et le débit au garde de 95 % de 30 à 37,5 tokens par seconde. Quarante-deux est
aussi le nombre du réglage natif, qui paie un passage par couche logée en mémoire centrale : de ce
côté il ne reste rien à gagner. Les deux implémentations diffèrent en précision (double contre
simple) et le garde est un seuil, donc un expert à la limite peut tomber d'un côté ou de l'autre :
sur les 1 660 positions elles donnent le même premier choix à 99,5 % et les mêmes moyennes.

**À budget égal, le garde reste plus lent.** Pour séparer le coût des experts du reste, nous
réglons le garde jusqu'à ce qu'il calcule autant d'experts que le natif.

| Garde | Experts calculés par token et par couche | Tokens par seconde |
|---|---|---|
| natif | 8 | 45,8 |
| 90 % | 5,1 | 41,8 |
| 92 % | 6,3 | 40,0 |
| 93 % | 7,1 | 38,3 |
| 94 % | 8,3 | 36,5 |

(Une même série, distincte de celle du tableau précédent : le débit natif varie de quelques tokens
par seconde d'une série à l'autre, et les débits ne se comparent qu'au sein d'une série.)

À 94 % le garde calcule ce que calcule le natif — 8,0 experts par couche en mémoire centrale, 8,7
sur la carte — et génère pourtant un cinquième de tokens en moins. Ce coût n'est donc pas celui
des experts.

**Où part le temps.** Nous avons chronométré chaque passage, puis chaque opération, au natif et
au garde de 94 %. En mémoire centrale le calcul coûte la même chose des deux côtés (11,5 et
11,1 ms par token) : un expert n'y est pas plus cher sous le garde. Tout l'écart est sur la
carte, 3,7 ms de calcul et 1,4 ms de copies par token. Deux causes s'y lisent. Le produit des
experts est lancé sur les 64 emplacements sélectionnés même quand huit seulement sont occupés, et
il coûte le double pour presque le même nombre d'experts : un emplacement vide ne lit aucun
poids, mais il est ordonnancé. Et la couche compte quelques petites opérations de plus que le
natif, chacune lancée quarante fois par token. Deux autres explications que nous avions
avancées sont écartées par la mesure : le tri des experts, qui est le même tri complet au natif,
et les passages entre processeur et carte, en nombre égal. Garder la somme pondérée en mémoire
centrale pour ne faire traverser qu'une colonne fait perdre 7 à 9 % au lieu d'en rendre.

**Un plafond d'emplacements, placé après l'exposant.** Le garde retient les experts par rang :
ceux qu'il garde sont toujours les premiers. Il suffit donc de ne transmettre aux experts que
les $m$ premiers emplacements, l'exposant et le garde ayant été résolus sur les 64 poids. Nous
écrivons aussi la somme pondérée des sorties comme un seul produit matrice-vecteur, au lieu de
63 additions.

| Garde de 94 %, 64 experts sélectionnés | Tokens par seconde (trois passes alternées) |
|---|---|
| natif | 45,4 · 45,3 · 45,6 |
| 64 emplacements | 36,8 · 36,8 · 36,8 |
| plafond de 32 emplacements | 39,6 · 39,6 · 39,6 |
| plafond de 24 emplacements | 40,2 · 40,4 · 40,5 |

Avec le plafond, le texte généré est identique au caractère près et les 1 660 positions du §3.2
donnent exactement la même distribution : aucun token ne garde plus de 24 experts à ce réglage
(le maximum relevé est 21). Le plafond rend un dixième du débit sans rien changer à la sortie. Il
reste un dixième sous le natif, à budget égal.

## Annexe B. Ablations complètes et variantes écartées

Cette annexe garde le carnet de recherche : les variantes écartées au §2.3 et les tableaux complets
que le corps du papier résume.

### B.1 L'algèbre de la loi

**Ce que l'algèbre isole, et ce qu'elle n'isole pas.** La règle de composition qu'on voudrait
voir tenir, $\gamma(a \to c) = \gamma(a \to b)\,\gamma(b \to c)$, est satisfaite par toute forme
$f(k)/f(k_{\text{base}})$, une racine de logarithme comprise ; elle n'isole pas le logarithme. Ce
qui l'isole, c'est d'exiger qu'élever le nombre à une puissance multiplie l'exposant par cette
puissance, ce qui n'est pas un axiome naturel ici. La racine de logarithme que suggère le maximum
de $k$ tirages indépendants ne s'applique pas non plus : les $k$ plus grands de $N$ logits
s'étalent comme $\ln k$, pas comme sa racine. La loi ne conserve pas exactement le nombre effectif
d'experts, et sous des profils de poids idéalisés elle sur-concentrerait à très grand $k$ ; sur
les poids mesurés, aux charges testées, elle ne le fait pas. La justification qui subsiste est empirique (§1.2 et §3.1).

### B.2 Un seul exposant, lu par couche

**Un seul exposant pour tous les tokens les traite inégalement.** À 64 experts, sous la loi, le
nombre effectif d'experts vaut 3,75 fois le natif pour le tiers des tokens dont le routeur est le
plus étalé, 1,66 fois pour le tiers médian, 0,87 fois pour le tiers le plus concentré ; le point de
chute se déplace de 0,56, 0,35 et 0,32 (sous la forme par token avec son gain : 0,39, 0,28 et 0,19).
Il en va de même selon la profondeur, $P$ en médiane :

| Couche | 0 | 7 | 15 | 23 | 27 | 35 |
|---|---|---|---|---|---|---|
| sans correction | 0,61 | 0,69 | 0,67 | 0,67 | 0,72 | 0,78 |
| exposant de la loi seul | 0,28 | 0,36 | 0,38 | 0,37 | 0,41 | 0,55 |
| exposant et gain fixes (log, √log) | 0,38 | 0,44 | 0,43 | 0,43 | 0,41 | 0,44 |
| loi avec déflation | 0,66 | 0,47 | 0,51 | 0,53 | 0,56 | 0,62 |
| exposant résolu par token | 0,32 | 0,35 | 0,37 | 0,36 | 0,36 | 0,38 |
| par token, avec le gain | 0,19 | 0,27 | 0,28 | 0,28 | 0,30 | 0,37 |
| ajout d'un neuvième expert (repère) | 0,10 | 0,12 | 0,13 | 0,12 | 0,13 | 0,13 |

(Plus étalé et plus concentré : tiers des tokens selon le nombre effectif des 64 poids du
routeur.)

### B.3 La déflation de redondance

**L'étape de déflation travaille contre la loi.** Avec des cosinus de 0,02, la somme de 63
d'entre eux que la déflation pénalise est surtout du bruit. Là où elle ne l'est pas, elle frappe
les mauvais experts : les premiers, plus corrélés entre eux (+0,015 contre +0,003), sont ceux qui
portent la réponse. Sur le relevé, la pénalité de recouvrement est plus forte pour les huit premiers experts
que pour les autres sur 91 % des tokens (0,012 contre 0,004 en moyenne), et les vrais doublons
n'existent pas : une paire d'experts de cosinus supérieur à 0,5 apparaît pour un token sur quatre
cents. Le recouvrement des premiers experts n'est pas nul. La déflation que nous avons retirée
était forte, et sur les cosinus seuls ; une déflation faible, mesurée sur les directions et les
normes ensemble, est le comptage du §4.1. Dans la première couche, la déflation forte fait tomber le poids des huit premiers experts de 0,38 à
0,26 et annule ce que l'exposant avait restauré : le point de chute se déplace de 0,66 au lieu de
0,28. Appliquée avant la puissance, elle est en outre
amplifiée par elle : au premier ordre en la force de déflation $\kappa$, les deux ordres des
étapes diffèrent de $-\kappa\,(\gamma - 1)\,p_i\,(c_i - \bar{c})$, où $p_i$ est le poids après la
puissance, $c_i$ la pénalité de l'expert $i$ et $\bar{c}$ sa moyenne pondérée — à $k{=}64$, la
force nominale de 2 agit comme 4. La déflation n'est pas nécessaire à la cohérence (§3.2), et elle
exige les sorties de tous les experts avant que leurs poids soient connus (§2.2). Nous la retirons.

### B.4 Les votes : le tableau complet hors ligne

Le tableau complet du §4.3. Chaque réglage est calculé deux fois, avec l'exposant nominal de la loi
$\log_{k_{\text{base}}}(k)$ et avec l'exposant résolu par token pour la cible en nombre effectif,
comme le fait le moteur.

| Réglage | Experts | $P$, médiane [P90] | P99 | Rapport au repère | Exposant |
|---|---|---|---|---|---|
| votes | 8 | 0,042 [0,079] | 0,125 | 0,32 | 1 |
| votes, $c_l$ | 8 | 0,041 [0,074] | 0,116 | 0,31 | 1 |
| loi, pure | 16 | 0,238 [0,411] | 0,592 | — | 1,33 |
| loi, nominal | 16 | 0,221 [0,412] | 0,633 | 1,81 | 1,33 |
| loi, résolu | 16 | 0,220 [0,369] | 0,509 | 1,72 | 1,48 |
| votes, pure | 16 | 0,261 [0,426] | 0,603 | — | 1,33 |
| votes, nominal | 16 | 0,243 [0,423] | 0,647 | 1,95 | 1,33 |
| votes, résolu | 16 | 0,235 [0,389] | 0,556 | 1,87 | 1,56 |
| loi, pure | 64 | 0,441 [0,774] | 1,107 | — | 2,00 |
| loi, nominal | 64 | 0,313 [0,479] | 0,844 | 2,58 | 2,00 |
| loi, résolu | 64 | 0,279 [0,454] | 0,626 | 2,19 | 1,86 |
| votes, pure | 64 | 0,440 [0,778] | 1,191 | — | 2,00 |
| votes, nominal | 64 | 0,334 [0,520] | 0,857 | 2,70 | 2,00 |
| votes, résolu | 64 | 0,306 [0,503] | 0,778 | 2,45 | 1,93 |

(« Votes » : comptés à part due. « Pure » : exposant fixé à $\log_{k_{\text{base}}}(k)$ et gain fixé
à sa racine, les mêmes pour tous les tokens. « Nominal » : le même exposant fixe, avec le gain lu
par token, $\sqrt{N_{\text{eff}} / N_{\text{ref}}}$. « Résolu » : l'exposant résolu par token pour la
cible, avec le gain lu par token, qui vaut alors la racine du logarithme. Rapport au repère :
médiane, token par token, de $P$ sur le déplacement causé par le neuvième expert, non calculé pour
les lignes pures. Exposant : médiane ; résolu par token, il va de 1,17 à 2,48 entre le premier et le dernier
décile à 16 experts, et de 1,36 à 3,11 à 64. Les lignes à exposant nominal prennent le gain par
rapport au nombre effectif natif compté sans les votes ; les lignes à exposant résolu le prennent
par rapport au natif recompté, comme dans le moteur. Avec $c_l$, les lignes résolues donnent 0,237 à
16 experts et 0,308 à 64.)

### B.5 La garde sur fenêtre

Les paliers de la garde de calcul du §2.2, dans le réglage antérieur où l'exposant est résolu sur
toute la fenêtre avant la garde.

| À 64 experts actifs | Experts calculés par token (du premier au dernier décile) | Tokens par seconde | Même premier choix que le natif | Divergence au natif |
|---|---|---|---|---|
| natif, 8 experts | 8 | 50,5 | 100 % | 0,000 |
| par token, tout calculé | 64 | — | 93,9 % | 0,083 |
| garde à 99 % de l'énergie | 35 (26 à 43) | 17 | 93,9 % | 0,073 |
| garde à 95 % | 10 (7 à 14) | 37,5 | 93,7 % | 0,070 |
| garde à 90 % | 5 (3 à 7) | 45 | 93,4 % | 0,092 |

(Débits d'une même série, exposant résolu sur la carte ; cohérence comme au §3.2, à 64 experts. Tout
calculé, une série antérieure donnait 9 tokens par seconde là où le natif en donnait 46.)

À garde égal, sauter et masquer donnent le même texte. Le nombre d'experts calculés est devenu
une sortie de la forme : peu pour un token dont le routeur est concentré, beaucoup pour un token
étalé. Le garde lui-même est une approximation, contrairement au saut, et la mesure continue du
§3.2 dit ce qu'il coûte : jusqu'à 95 % de l'énergie, dix experts calculés sur 64 laissent la
divergence au natif à 0,070, contre 0,083 en les calculant tous ; à 90 %, où le modèle calcule cinq
experts par token — moins que les huit du réglage natif — la divergence est de 0,092. Moins d'experts que le natif ne veut pas encore dire plus vite que le natif : à 90 % le
débit vaut les neuf dixièmes du débit natif. L'annexe A cherche où part ce temps.

**Le gain vient de la fenêtre, pas des experts calculés.** Les experts que la garde conserve
gardent le poids que la loi leur a donné sur toute la fenêtre des experts actifs ; ils ne sont pas
renormalisés entre eux, et le gain est celui que la loi fixe pour cette fenêtre, quel que soit le
nombre d'experts réellement calculés. Recalculé hors ligne sur le relevé du §1.2, à 64 experts
actifs, $P$ en médiane [P90] :

| Garde | Experts calculés par token (médiane) | Somme des poids gardés, avant le gain | $P$, forme seule | Avec le gain |
|---|---|---|---|---|
| 90 % | 5 | 0,50 | 0,407 [0,515] | 0,330 [0,474] |
| 94 % | 8 | 0,59 | 0,360 [0,460] | 0,254 [0,414] |
| 96 % | 11 | 0,65 | 0,351 [0,460] | 0,247 [0,426] |
| 99 % | 32 | 0,85 | 0,353 [0,466] | 0,271 [0,446] |
| tout calculé | 64 | 1,00 | 0,355 [0,469] | 0,279 [0,454] |

Avec le gain, les gardes à 94 et 96 % tombent plus près du point natif que le tout-calculé.

### B.6 Variantes antérieures sur MATH-500

Laisser la cible varier
avec la concentration du routeur ne fait pas mieux : plus haute là où le routeur est étalé,
66 / 6 / 3 ; plus haute là où il est concentré, 68 / 5 / 2 ; variantes antérieures du nombre
adaptatif, 64 à 68 solides et 3 à 5 fausses.

---

*Comment ce travail a été fait : la recherche, le code et la rédaction ont été menés avec
assistance IA. L'auteur a conçu le mécanisme et dirigé les expériences ; il a lu les résultats,
les sorties générées et les conclusions, dont il assume la responsabilité. Les énoncés
mathématiques proposés par des systèmes d'IA pendant le réexamen ont été vérifiés numériquement
avant d'être gardés ; plusieurs se sont révélés faux et ont été écartés. La prose a été rédigée
avec assistance IA, sous la direction de l'auteur.*

*Licence : ce texte est partagé sous CC BY-NC 4.0. Tout usage commercial de l'implémentation de
la méthode requiert une licence de l'auteur.*

