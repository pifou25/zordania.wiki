Rappel: Le jeu est composé de différents peuples (les races humain / nain / elfe / drow / gobelin / orc) chacune composée de caractéristiques spécifiques:
La population (les unités civiles et militaires), les bâtiments et les recherches pour les créer, les armes et autres ressources...

# Ajouter un Bâtiment
Comme on l'a fait pour le nain et l'homme, je fais ici un récap de la manip pour ajouter un bâtiment sur une race:

1° ajouter le bâtiment dans le fichier de conf ainsi que ses statistiques:
define("B1_NV_BAT", 22);

$this->btc[B1_NV_BAT]=array( [...] );

2° ajouter l'image dans le rep :
/www/img/{race}/btc/{id}.png (id = numéro du batiment)

3° pour l'affichage dans le village sur http://www.zordania.com/btc-use.html :
éditer /www/js/vlg.js : dans la fonction 'initCoords' dans le case {race} : ajouter ce genre de ligne:
this.VlgCoords[{id}] = new Array(pos_x,pos_y);

pos_x et pos_y sont les coordonnées du batiment sur le village!
Il faut aussi ajouter l'image (qui n'est pas forcément la même!) dans /www/img/{race}/vlg/0 (ou /1 et d'ailleurs je veux bien qu'on m'explique pourquoi il y a 2 répertoires dans /vlg avec exactement les mêmes images ?? )

4° si le batiment doit apparaitre dans le menu & permet des formations, par exemple des unités: l'ajouter dans le fichier de config dans:
$this->race_cfg = array( [...]
'vil' => array( [...],
B1_NV_BAT => array('unt'),

5° ajouter dans le template /config/{race}.config le nom et la description, mais aussi un truc si le batiment forme des gens, comme:

{btcopt[1][21][unt]} = ##Entraînement##
{btcopt[1][21][unt_todo]} = ##Unités en Formation##
{btcopt[1][21][unt_type]} = ##Unités##


Cette simple configuration devrait suffire pour avoir le menu à jour et aussi la page de formation avec toutes les unités qu'on peut former dans ce bâtiment (mettre à jour les unités évidemment).


par contre: dans le fichier de conf de la race je ne vois pas l'utilité de voir le nombre de batiments :
$this->race_cfg = array( [...]
'btc_nb' => 21;
j'ai trouvé, c'est super important pour le passage des tours, il faut absolument tenir ce nombre à jour


Un problème est que pour le village c'est le DERNIER bâtiment qui est considéré comme la forteresse (pour l'affichage des murs d'enceinte dans le village) donc lorsqu'on va en ajouter un nouveau ça va planter dans cette page. La solution qu'on a choisit c'est de faire +1 sur l'ID de la forteresse, et insérer l'autre bâtiment avant. Et donc on devra faire une régularisation des forteresses existantes lorsqu'on changera de version, ça serait bien que je l'oublie pas :p 


# Ajouter une compétence
Dans un premier temps, on modifie le fichier conf de la race (conf/id_race.php) et on définie la nouvelle compétence au début du fichier :

L'exemple concerne la race 4 (Drows) d'où le C4.

Code

define("C4_SOMBRE_PUISSANCE", 1);
define("C4_COMP_NUMBER_TWOU", 2);


Puis on ajoute la déclaration de la compétence au fond du fichier à la suite du reste :

Code
$this->comp[C4_SOMBRE_PUISSANCE]=array(
"tours"	=> 3,
"bonus"	=> 10,
"prix_xp"	=> 50 );

On a au minimum ces 3 informations : 
la durée du sort (en tours, on peut convenir que 0 = valide une seule fois)
le bonus, quel qu'il soit (pourcentage ou valeur)
le prix_xp

il faut garder ces 3 libellés. Par contre c'est pas dit qu'on aura assez d'informations... ça peut dépendre des bonus!

Ensuite direction le template et plus précisément les fichiers de conf des races (templates/fr_FR/race/). Toujours avec la race 4.
Le 4.config nous permet de nommer la compétence. Il suffit d'ajouter : 

Code
{comp[4][alt][1]} = ##Sombre Puissance##
{comp[4][alt][2]} = ##Compétence##


Et pour finir le 4.descr.conf est le fichier à modifier pour attribuer une description à la compétence. Suffit d'ajouter un truc dans le genre :

Code
{comp[4][descr][1]} = ##Puissant sortilège permettant, pendant un temps, de renforcer le potentiel destructeur de vos troupes.##
{comp[4][descr][2]} = ##Blabla.##
  Supprimer  Editer le 26-07-09 à 03:41:13 par  Joueur  Shàndâr - 

... Battre et Combattre, Honneur, Force et Puissance ...
Ajouter une compétence
hop !! je précise qu'on met la liste des héros aussi dans chaque compétence. Et peut etre qu'il y aura d'autres trucs spécifiques à ajouter on verra. En tout cas héros tours prix et bonus ça me semble le minimum.

  Supprimer  Editer le 30-07-09 à 23:45:11 par  Admin  Pifou - 

pas glop ! pas glop !
Ajouter une compétence
Correction.
Après maintes discutions et réflexions durant des heures, les autorités compétentes (représenté en vert) ont décidé de plutôt lister les compétences dans le conf des héros plutôt que de lister les héros dans le conf des comp.

Donc à chaque fois qu'une compétence est ajouté, il faut ajouté son nom (du conf) dans la liste des compétences disponibles au héros voulu :

Code
$this->unt[U4_ENVOYE_EILISTRAEE]=array( 
"def"	=>	22,
"vie"	=>	26,
"atq_unt"	=>	16,
"atq_btc"	=>	3,
"vit"	=>	12,
"need_src" =>	array(S4_DON_DEILISTRAEE),
"prix_res"	=>	array(R4_C_MITHRIL => 1,R4_MITHRIL => 1,R4_BOUCLIER => 4,R4_OR =>5,R4_NOURITURE => 100),
"need_btc"	=>	array(B4_AUTEL_MATRONNES),
"in_btc"	=>	array(B4_AUTEL_MATRONNES),
"group"	=>	25,
"prix_unt"	=>	array(U4_CONVOQUE => 1),
"role"	=>	TYPE_UNT_HEROS,
"rang" => 16,
"niv"	=>	NIV_UNT_ELITE,
"init"	=>	4,
"atq_type"	=>	ATQ_TYPE_MAGIQUE,
"def_type"	=>	DEF_TYPE_HERO,
"comp" => array(C4_SOMBRE_PUISSANCE),
);

