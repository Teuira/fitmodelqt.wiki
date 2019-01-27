Introduction

Ce programme a pour but de permettre la visualisation des résultats obtenus grâce à FitModel (développé par M. Guindon Stéphane) et d’avoir accès à un système de requêtes pour mettre en évidence les changements de régime de sélection d’intérêt sur les arbres.

Cette interface graphique s’inscrit dans le cadre d’un projet du Master 2 Bio-informatique de l’Université de Lyon 1. 

Ce programme est disponible sur Windows, Mac et LINUX.

Prérequis

A ce jour, FitModelQt ne permet pas de lancer directement FitModel depuis l’interface. Cela pourra être implémenté ultérieurement. Il est donc impératif d’avoir au préalable généré les résultats de FitModel pour les visualiser dans l’interface graphique. 

La documentation pour l’installation de FitModel est disponible ici.

L’interface graphique prend en entrée un arbre au format Newick et génère les arbres directement dans son interface. A partir de ces données ainsi générées, il est possible de faire des requêtes sur ces arbres. Le lancement de l’interface graphique est disponible via un fichier exécutable (dossier "binary"). Une fenêtre s’ouvre, semblable à celle-ci

![](https://github.com/Teuira/fitmodelqt/blob/dev/doc/img/indexIG.png)

Spécificité MAC OS
A l'execution du fichier exécutable sur MAC OS, il vous sera peut être demandé, si vous le souhaitez, d'ouvrir cette application (car l'interface graphique n'est pas développée par MacOS). Cliquez sur ouvrir puis rendez vous dans les "préférences systèmes", cliquez sur "sécurité et confidentialité"". En bas de l'onglet général vous pouvez autoriser l'application FitModelGui a s'ouvrir. Une fois cela fait l'application s'ouvrira. 

De plus, il existe une spécifité si vous possédez la version Mojav de OSX. L'application ne fonctionnera correctement qu'avec le thème clair (onglet général dans les "préférence systèmes").

Processus

Lancer une visualisation :


Pour lancer une visualisation des arbres phylogénétiques, il faut cliquer sur « Viewer » lorsque vous vous trouvez sur la page principale. Le logiciel prend en entrée un fichier au format Newick, fournit par le logiciel FitModel. 

Optionnel : un fichier de statistiques peut aussi lui être fourni. 

![](https://github.com/Teuira/fitmodelqt/blob/dev/doc/img/tuto.png)

Note : 

Il y a autant d’arbres que de codons dans la séquence analysée.
Les couleurs correspondent au régime de sélection suivant : 
* Vert (w1) : sélection neutre
* Bleu (w2) : sélection purificatrice
* Rouge (w3) : sélection positive

ATTENTION ! Les données au format Newick générées par l’ancienne version de FitModel ne sont pas compatibles avec les nouvelles versions de FitModel sur laquelle nous avons basé notre interface graphique.

La sélection sur les arbres :
Il vous est possible de sélectionner une partie de l'arbre ou la totalité de celui-ci (grâce à l'onglet "Whole tree"). Notez que les queries qui vous allez exécuter par la suite se feront sur votre sélection. 

Lorsque vous avez sélectionné une zone avec votre curseur, la sélection apparaît alors en jaune.

![](https://github.com/Teuira/fitmodelqt/blob/dev/doc/img/capture_sur_arbre.png)

La recherche sur les arbres (les queries) :


Il est possible désormais de faire une recherche de changement de régime de sélection ou de conservation de celui-ci sur les arbres. En premier lieu, il vous est possible de sélectionner seulement une région d’intérêt de l’arbre ou l’arbre tout entier, comme ci-dessous. 

Neuf recherches sont possibles sur votre arbre (bouton « Snippets » dans l’interface de visualisation):

![](https://github.com/Teuira/fitmodelqt/blob/dev/doc/img/snippets.png)

Remarques : Les trois queries à droite sur l'écran des "Snippets" peuvent être modifées à votre guise dans le formulaire à gauche du bouton "Snippets". Il vous est tout à fait possible de rentrer par exemple la querie "from w3 to w2" ou encore "from w1 to w3", par exemple. Toutefois, cette version ne permet pas encore de combiner les queries. Une version ultérieure en donnera la possibilité. Cette liste de propositions à l'écran des "Snippets" n'est donc pas exhaustive. 

Exemple de résultats avec une querie sur tout l'arbre:

![](https://github.com/Teuira/fitmodelqt/blob/dev/doc/img/requete.png)

Investigateurs

* Raquel Tavares 
* Juliette Geoffray 
* Davide Callegarin 
* Marianne Taupin 

![](https://github.com/Teuira/fitmodelqt/blob/dev/doc/img/bioinfo.png)