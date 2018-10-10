
# **Description architecture (fonctionnelle):**
* Collecte d’infos : Capteur GPS du téléphone pour avoir la position exacte du champignon
* Stockage et traitements: Alglib pour les K-MEANS, stockage sur un serveur (docker ou physique)
* Modification de la carte après calcule des K-MEANS et synchronisation avec la carte du client en utilisant une API REST

## **Diagramme de flux de données**
## **Les collectes d'informations**
#### Capteurs utilisés 
<ul>
    <li>GPS</li>
    <ul>
        <li>Le gps va être utilisé pour récupérer les positions où les champignons sont trouvé </li>
    </ul>
    <li>Eventuellement la camera</li>
    <ul>
        <li>La caméra peut être utilisée par la suite pour permettre la reconnaissance de l’espèce des champignons</li>
    </ul>
</ul>

#### Les traitements associés pour rendre l'information utilisable
* Pour le gps il faut faire un traitement avec l'algorithme K-means pour mettre en place des zones selon le degré d'amitié
* Pour la caméra des images seront utilisées pour les reconnaitres avec un algorithme de reconnaissance d'image. Donc des filtres peuvent être utilisés.

## **Le stockage des données**
Pour le stockage de données deux solutions s'offraient à nous :
* Stockage des données sur un service dédié à cela qui sera différent du service du traitement de données (K-means)
* Stockage des données sur le service dédié au traitement (K-means).

Nous avons donc opté pour la deuxième solution pour le gain de temps que cela va induire sur l'exécution et pour la facilité de la mise en place

## **Les traitements des données**
<p align="center"> 
<img src="https://github.com/aghiles1/ELIM-project/blob/master/k-means.png" height="550">
</p>

Nous utilisant l'algorithme **K-means** pour la propagation de données

## **Interface utilisateur**