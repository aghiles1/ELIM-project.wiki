

Ceci est le wiki du projet ELIM réalisé par Pierre BONNY, Aghiles DZIRI et Ken ROULAMELLAH
# ShroomGo
## Aide pour cueilleurs de champignons 
<p align="center"> 
<img src="https://github.com/aghiles1/ELIM-project/blob/master/shroomGo.png" width="300">
</p>

## Equipe 
* Aghiles DZIRI SI5 [IAM] aghiles.dziri@etu.unice.fr
* Ken ROULAMELLAH SI5 [IHM] ken.roulamellah@etu.univ-cotedazur.fr
* Pierre BONNY SI5 [IHM] pierre.bonny@etu.univ-cotedazur.fr

## Liens vers les autres pages
[**architecture fonctionnelle**](https://github.com/aghiles1/ELIM-project/wiki/architecture-fonctionnelle)

[**Description des outils**](https://github.com/aghiles1/ELIM-project/wiki/Description-des-outils)

[**Description du modèle de déploiement**](https://github.com/aghiles1/ELIM-project/wiki/Description-du-mod%C3%A8le-de-d%C3%A9ploiement)

[**Description du projet**](https://github.com/aghiles1/ELIM-project/wiki/Description-du-projet)


### Description de l'application :

L'application **ShroomGo** permet à ses utilisateurs de s'orienter vers les zones où ils auront le plus de chances de trouver des champignons. 

**ShroomGo** repose sur l'échange des connaissances sur différents coins à champignons. Le principe est le suivant : un cueilleur se rend dans l'un d'eux et il y trouve un champignon. Il l'indique via l'application et l'information est alors disponible pour tous les utilisateurs qui sont reliés avec lui de près ou de loin. Tous les amis de l'utilisateur peuvent dès lors accéder à une localisation très précise du champignon. Ensuite les amis des amis peuvent à leur tour y accéder mais l'information est alors dégradée en élargissant la zone où le champignon a été trouvé. Ainsi les cueilleurs à la recherche de nouveaux coins peuvent orienter leurs recherches et ceux qui partagent l'information ne risquent pas de voir le leur envahi par d'autres. 

<p align="center"> 
<img src="https://github.com/aghiles1/ELIM-project/blob/master/k-means.png" height="550">
</p>

### Approche agile
* Premier Sprint : Avoir les fonctionnalités de base de l'application, visionner la carte, création de compte et visionnage de zone sur la carte.
* Deuxième Sprint : Pouvoir partager une localisation de champignons non dégradée par K-MEANS à tous les amis directs ou indirects de l'utilisateur.
* Troisième Sprint : Pouvoir dégrader l'information par un K-Means en fonction du degré d'amitié de l'utilisateur
* Quatrième sprint (optionnel) : Pouvoir détecter le type de champignon pris en photo et la partager via l'application pour attester de la véracité de la découverte.
 
Nous n'assurons pas la réalisation du quatrième sprint. Cela dépendra de notre avancée dans le projet.