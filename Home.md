

Ceci est le wiki du projet ELIM réalisé par Pierre BONNY, Aghiles DZIRI et Ken ROULAMELLAH

<p align="center"> 
<img src="https://github.com/aghiles1/ELIM-project/blob/master/shroomGo.png" width="300">
</p>

### Description de l'application :

L'application **ShroomGo** permet à ses utilisateurs de s'orienter vers les zones où ils auront le plus de chances de trouver des champignons. 

**ShroomGo** repose sur l'échange des connaissances sur différents coins à champignons. Le principe est le suivant : un cueilleur se rend dans l'un d'eux et il y trouve un champignon. Il l'indique via l'application et l'information est alors disponible pour tous les utilisateurs qui sont reliés avec lui de près ou de loin. Tous les amis de l'utilisateur peuvent dès lors accéder à une localisation très précise du champignon. Ensuite les amis des amis peuvent à leur tour y accéder mais l'information est alors dégradée en élargissant la zone où le champignon a été trouvé. Ainsi les cueilleurs à la recherche de nouveaux coins peuvent orienter leurs recherches et ceux qui partagent l'information ne risquent pas de voir le leur envahi par d'autres. 

### Description scénario usager : 
* Usager : Les cueilleurs de champignons (ou les mycophiles).
* Scénario : Bob cueille des champignons et indique sur l’application qu’il a trouvé des champignons sur sa position actuelle. Bob indique le type de champignon qu’il a trouvé. L’application peut donc indiquer à Camille qui ne connaît pas Bob que des champignons se trouvent dans une zone plus grande qui englobe la zone où Bob a trouvé les champignons. Bob décide de partager l’information avec son ami Fred. Fred va recevoir la position exacte des champignons de Bob. Fred partage cette position avec une amie Marie, dans ce cas marie va avoir une zone qui englobe la position donnée par Fred. La position se dégrade de plus en plus au fur et à mesure que la position est partagée jusqu’à à ce qu’elle atteigne la zone que Camille a reçue. 


### Description architecture (fonctionnelle)
* Collecte d’infos : Capteur GPS du téléphone pour avoir la position exacte du champignon
* Stockage et traitements: Alglib pour les K-MEANS, stockage sur un serveur (docker ou physique)
* Modification de la carte après calcule des K-MEANS et synchronisation avec la carte du client en utilisant une API REST

### Choix techniques, justifications, faisabilité

Nous avons choisi de développer notre application sous React Native, afin d'avoir les meilleures performances possibles et éventuellement donner une certaine charge de calcul à l'appareil de l'utilisateur. En effet ce framework permet d'utiliser les composants natifs du téléphone et donc de mieux profiter de leur performance.
En ce qui concerne le traitement des données, dans notre cas des données GPS, nous allons les classifier en utilisant l'algorithme K-means. C'est un algorithme très efficace et qui se prête bien à notre cas.
Nous allons stocker les informations sur un serveur (Docker ou physique). La communication se fera à l'aide d'une API REST, c'est une architecture simple qui remplira amplement nos besoins.



<p align="center"> 
<img src="https://github.com/aghiles1/ELIM-project/blob/master/k-means.png" height="550">
</p>

### Approche agile
* Premier Sprint : Avoir les fonctionnalités de base de l'application, visionner la carte, création de compte et visionnage de zone sur la carte.
* Deuxième Sprint : Pouvoir partager une localisation de champignons non dégradée par K-MEANS à tous les amis directs ou indirects de l'utilisateur.
* Troisième Sprint : Pouvoir dégrader l'information par un K-Means en fonction du degré d'amitié de l'utilisateur
* Quatrième sprint (optionnel) : Pouvoir détecter le type de champignon pris en photo et la partager via l'application pour attester de la véracité de la découverte.
 
Nous n'assurons pas la réalisation du quatrième sprint. Cela dépendra de notre avancée dans le projet.