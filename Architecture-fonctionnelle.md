
# **Description architecture (fonctionnelle):**
* Collecte d’infos : Capteur GPS du téléphone pour avoir la position exacte du champignon
* Stockage et traitements: Alglib pour les K-MEANS, stockage sur un serveur (docker ou physique)
* Modification de la carte après calcule des K-MEANS et synchronisation avec la carte du client en utilisant une API REST

## **Diagramme de flux de données**
<img src="https://github.com/aghiles1/ELIM-project/blob/master/ReactProject/assets/diagramme_de_flux_de_donnees.png">

* L'information sur une découverte de champignon est composée de sa coordonnée GPS, de la liste des amis à qui partager l'information et d'une chaine de caractères représentant son espèce ou d'une photo à identifier. Ensuite nous donnerons à notre algorithme de traitement une coordonnée GPS  ou des zones à champignon préalablement calculées. Une zone à champignon sera composée d'un point GPS représentant le centre de la zone, d'un rayon en kilomètres et d'une espèce de champignon (chaine de caractères ou photo traitée). A noter que l'utilisateur peut demander la localisation de tous les types de champignons, à ce moment l'algorithme de K-MEANS prendra en compte toutes les espèces pour faire les zones. L'utilisateur pourra savoir en cliquant sur une zone, quelles espèces sont présentes.

## **Les collectes d'informations**
#### Capteurs utilisés 
<ul>
    <li>GPS</li>
    <ul>
        <li>Le gps va être utilisé pour récupérer les positions où les champignons sont trouvés </li>
    </ul>
    <li>Éventuellement la camera</li>
    <ul>
        <li>La caméra peut être utilisée par la suite pour permettre la reconnaissance de l’espèce des champignons</li>
    </ul>
</ul>

#### Les traitements associés pour rendre l'information utilisable
* Les données GPS seront traitées directement car elles sont composées d'une latitude et d'une longitude dont nous allons nous servir pour le K-MEANS. 
* Pour le traitement d'image nous allons utiliser un algorithme d'apprentissage par reconnaissance, des filtres peuvent donc être utilisés. Cela dépend de notre choix futur entre de l'apprentissage supervisé ou non supervisé.

## **Le stockage des données**
Pour le stockage de données deux solutions s'offraient à nous :
* Stockage des données sur un serveur dédié à cela qui sera différent du service du traitement de données (K-means)
* Stockage des données sur le serveur dédié au traitement (K-means).

Nous avons donc opté pour la deuxième solution pour le gain de temps que cela va induire sur l'exécution et pour la facilité de la mise en place. Les données étant directement traitées, nous n'avons pas besoin d'un calcul supplémentaire donc il n'est pas vraiment utile d'alourdir l'architecture.

## **Les traitements des données**
<p align="center"> 
<img src="https://github.com/aghiles1/ELIM-project/blob/master/ReactProject/k-means.png" height="550">
</p>

Nous utilisons l'algorithme **K-means** pour la propagation de données, càd que quand un utilisateur partage avec un ami la position des champignons nous allons flouter les données. Cette dégradation de données s'accentue selon le degré d’amitié entre deux personne. Ex (voirs la figure et le scénario).

## **Interface utilisateur**
Dans l'interface utilisateur une carte sera affichée. Cette carte contiendra les zones où se trouvent les champignons avec un code couleur pour indiquer l'espèce. Bien sûr l'interface permettra aussi le partage de positions avec des amis sur l'application.