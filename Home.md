

Ceci est le wiki du projet ELIM réalisé par Pierre BONNY, Aghiles DZIRI et Ken ROULAMELLAH

<p align="center"> 
<img src="https://github.com/aghiles1/ELIM-project/blob/master/shroomGo.png" width="300">
</p>

### Description de l'application :

L'application **MushroomGo** permet à ses utilisateurs de s'orienter vers les zones où ils auront le plus de chances de trouver des champignons. 

**MushroomGo** repose sur l'échange des connaissances sur différents coins à champignons. Le principe est le suivant : un cueilleur se rend dans l'un d'eux et il y trouve un champignon. Il l'indique via l'application et l'information est alors disponible pour tous les utilisateurs qui sont reliés avec lui de près ou de loin. Tous les amis de l'utilisateur peuvent dès lors accéder à la localisation exacte du champignon. Ensuite les amis des amis peuvent à leur tour y accéder mais l'information est alors dégradée en élargissant la zone où le champignon a été trouvé. Ainsi les cueilleurs à la recherche de nouveaux coins peuvent orienter leurs recherches et ceux qui partagent l'information ne risquent pas de voir le leur envahi par d'autres. 
### Description architecture (fonctionnelle)
* Collecte d’infos : Capteur GPS du téléphone pour avoir la position exacte du champignon
* Stockage et traitements (Alglib, Services in the cloud)
* Retour d’info vers l’usager (texte ok, pas à travailler outre mesure)
