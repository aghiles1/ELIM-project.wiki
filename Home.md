

Ceci est le wiki du projet ELIM réalisé par Pierre BONNY, Aghiles DZIRI et Ken ROULAMELLAH

<p align="center"> 
<img src="https://github.com/aghiles1/ELIM-project/blob/master/shroomGo.png" width="300">
</p>

### Description de l'application :

L'application **ShroomGo** permet à ses utilisateurs de s'orienter vers les zones où ils auront le plus de chances de trouver des champignons. 

**ShroomGo** repose sur l'échange des connaissances sur différents coins à champignons. Le principe est le suivant : un cueilleur se rend dans l'un d'eux et il y trouve un champignon. Il l'indique via l'application et l'information est alors disponible pour tous les utilisateurs qui sont reliés avec lui de près ou de loin. Tous les amis de l'utilisateur peuvent dès lors accéder à la localisation exacte du champignon. Ensuite les amis des amis peuvent à leur tour y accéder mais l'information est alors dégradée en élargissant la zone où le champignon a été trouvé. Ainsi les cueilleurs à la recherche de nouveaux coins peuvent orienter leurs recherches et ceux qui partagent l'information ne risquent pas de voir le leur envahi par d'autres. 

### Description scénario usager : 
* Usager : Les cueilleurs de champignons (ou les mycophiles).
* Scénario : Bob cueille des champignons et indique sur l’application qu’il a trouvé des champignons sur sa position actuelle. Bob indique le type de champignon qu’il a trouvé. L’application peut donc indiquer à Camille qui ne connaît pas Bob que des champignons se trouve dans une zone plus grande qui englobe la zone où Bob a trouver les champignons. Bob décide de partager l’information avec son ami Fred la position où il a trouvé des champignons, Fred va recevoir la position exacte des champignons de Bob. Fred partage cette position avec une amie “Marie”, dans ce cas marie va avoir une zone qui  englobe la position donné par Fred. La position se dégrade de plus en plus à fur et à mesure que la position est partagé jusqu’a à ce qu’elle atteigne la zone que Camille a reçue. 


### Description architecture (fonctionnelle)
* Collecte d’infos : Capteur GPS du téléphone pour avoir la position exacte du champignon
* Stockage et traitements (Alglib, Services in the cloud)
* Retour d’info vers l’usager (texte ok, pas à travailler outre mesure)

### Choix techniques, justifications, faisabilité

Nous avons choisi de développer notre application sous androïd natif, afin d'avoir les meilleures performances possibles et éventuellement donner une certaine charge de calcul à l'appareil de l'utilisateur.
En ce qui concerne le traitement des données, dans notre cas des données GPS, nous allons les classifier en utilisant l'algorithme K-means. C'est un algorithme très efficace et qui se prête bien à notre cas.
Nous allons stocker les informations sur un serveur (Docker ou physique). La communication se fera à l'aide d'une API REST, c'est une architecture simple qui remplira amplement nos besoins.