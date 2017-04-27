#Le Template Mode D'Emploi

un template, kesako?
Le concept du template, c'est la séparation du code (pour nous le php ou SQL) et de l'affichage (la page HTML). Par exemple, zordania est divisé en tout un tas de modules, et chaque module est composé d'une page PHP -dans le rep /modules/[nom du module] - et de son (ou ses) template(s) -dans /templates/fr-FR/modules/[nom du module]. Jusqu'ici tout va bien.

Le template est donc un concept, ce que je dirais ici (en particulier pour la syntaxe du template) est bien souvent spécifique au template utilisé pour zordania. Le template est tout entier défini par la librairie /lib/tpl.class.php, c'est ce fichier qui fait l'analyse des fichiers tpl.

La partie PHP :
Facile, c'est le php classique que vous connaissez sans doute.
Comme on travaille par modules, toute la partie commune (identification, gestion des droits globaux, les menus du haut et du coté...) sont gérés par ailleurs, avec leur propre template.
Seul truc: ne jamais "écrire" directement ici (echo ou print_r) car ça écrira du texte en tout début de page (avant même le 1er tag <html>). Tout se joue dans la variable $_tpl qu'il s'agit donc de renseigner : on va en quelque sorte transmettre une variable ou un texte au template:
Code
$_tpl->set('module_tpl','modules/a_propos/dev.tpl');

un exemple simple pour débuter c'est la page "à propos"...
dans cet exemple j'ai simplement créé une variable $module_tpl dans le template.

La partie TPL :
Ici c'est du HTML de base, auquel on ajoute quelques "balises" supplémentaires.
par exemple pour écrire la valeur de la variable que j'ai définie précédemment il suffirait de l'écrire entre crochets { }, par exemple pour le mettre en titre :
Code
<h3>{module_tpl}</h3>

bien sur, pas de "echo" ni rien puisque ici ce n'est pas du code php.

Attention ! on serait tenté de croire que super, on peut ne modifier que le code ça n'aura aucune incidence sur le template, l'expérience nous a montré que pas du tout! on ajoute une variable $egale_init pour l'initiative dans la page.php du module war, elle n'est pas du tout connu dans le template, et bug...

Un autre exemple, un peu plus détaillé : je voudrais afficher à la fin du rapport de combat la fatigue accumulée par les 2 légions. la fatigue est calculée en fin du fichier /modules/war/page.php, où j'ajoute ces 2 lignes:
Code
$bilan['leg1']['fatigue'] = $fat1;
$bilan['leg2']['fatigue'] = $fat2;

le tableau $bilan contient toutes les infos concernant l'attaque, c'est donc utile et cohérent de la réutiliser ici. La variable $bilan est déjà transmise au template en plus (vers la fin du fichier):
Code
$_tpl->set("bilan", $bilan);

Il nous reste plus qu'à l'ajouter dans le template (/templates/fr_FR/modules/war/war.tpl) après le nom et l'xp de la légion concernée :
Code
Votre légion : {bilan[leg1][leg_name]} (xp {bilan[leg1][leg_xp]}) 
(fatigue +{bilan[leg1][fatigue]}%)

qui affichera un truc du genre:
Votre légion : Toto le destructor (xp 25) (fatigue +1%)


Jusqu'ici c'était simple. Là où ça se complique c'est lorsqu'il y a des balises qui ne sont pas HTML dans le template, c'est en fait du code déguisé (des balises if then else, des boucles for / each, des include, même des affectations de variables...) Il y a donc bien du code dans le template. Je vais essayer de les lister toutes ici.
  Supprimer  Editer le 22-02-09 à 17:40:45 par  Joueur  Shàndâr - 

... Battre et Combattre, Honneur, Force et Puissance ...
[Tutorial] Le Template, mode d'emploi
Les balises du template sont comme pour le HTML des tags entourés des < .. > et ont toujours le même tag fermant. C'est donc une syntaxe de type XML. Cela permet d'imbriquer à l'infini autant de balises qu'on veut. Il faut donc bien penser à fermer chaque balise ouverte.

La balise de test :
Code
<if cond="isset({bilan[{i}]})">
...
</if>

La condition est du vrai code php (ici la fonction isset) mis à part que les variables ne sont pas appelées avec leur signe $ mais avec la syntaxe propre au template, donc entre { }. Comme on s'y attend, le texte HTML ou les balises template entre le <if></if> seront affichées / analysées si la condition est vérifiée.
Plusieurs tests, avec elseif et/ou else:
Code
<if cond="isset({bilan[{i}]})">
...
</if>
<elseif cond="isset({atq_cant})">
...
</elseif>
<else>
...
</else>


La balise de boucle :
Code
<foreach cond="{bilan[butin][1]} as {res_type} => {res_nb}">
...
</foreach>

Pour cela il faut avoir défini la variable $bilan['butin']['1'] comme étant elle même un tableau (en fait c'est la même variable que dans l'exemple précédent). Cette boucle fonctionne exactement comme en php: foreach($bilan['butin'][1] as $res_type => $res_nb) ces 2 variables existent dans le template et peuvent être utilisées dans la boucle, et {res_nb} peut aussi bien être un tableau.
La balise for existe aussi, elle se définit ainsi : pour i allant de 0 à 10 par pas de 1:
Code
<for cond="{i} = 0; {i} <= 10; ++{i}">
...
</for>

Il existe probablement la boucle while classique, si je le trouve je l'ajouterais...

La balise d'inclusion :
Code
<include file="modules/war/round.tpl" cache="1" />

Comme le veut la syntaxe XML, c'est une balise auto fermante (pas de </include> nulle part). Cette balise permet d'inclure, et donc analyser, un autre template. Celui ci n'a aucun fichier php associé, à moins que vous n'ayez défini dans le code php un include correspondant. Je ne parle pas de l'option 'cache="1"' pour l'instant.

La balise math (pour les opérations entre autre) :
Code
<math oper="{i}+1" />

cette balise écrit simplement le résultat de l'opération, comme : echo ($i+1). Je soupçonne qu'on peut utiliser ici toute fonction arithmétique, trigonométrique, etc, mais j'ai pas d'autre exemple sous la main.

La balise d'affectation d'une variable :
Code
<set name="result" value="{bilan[{i}]}" />

Comme précédemment une balise auto fermante (pas de </set>). C'est l'équivalent de, dans le code php: $_tpl->set('result', $bilan[$i]); ... alors pourquoi le mettre ici plutôt que dans le code php?

...

Pour y répondre, voici un exemple instructif que je vous laisse méditer ;) :
Code
<for cond="{i} = 0; {i} <= {bilan[rounds]}; ++{i}">
<div id="atq_<math oper="{i}+1" />">
<if cond="isset({bilan[{i}]})">
<set name="result" value="{bilan[{i}]}" />
<include file="modules/war/round.tpl" cache="1" />
</if>
</div>
</for>

c'est du condensé: c'est l'affichage des X rounds lors du combat. le <div> est bien le code HTML (c'est le seul dans cet exemple), on utilise la balise math pour générer son id dynamiquement.
On définit ici la variable result à chaque round, et c'est elle qui sera utilisée ensuite dans le include, le template /modules/war/round.tpl 
remarque : sémantiquement, c'est une horreur cette ligne: 
<div id="atq_<math oper="{i}+1" />">
ce n'est plus du tout du XML valide. mais on s'en fout, ça n'apparait pas dans le rendu final.
A part cette exception mineure, il faut bien faire gaffe à l'imbrication des balises, toujours les fermer dans le même sens qu'on l'a ouverte.
Exemple à éviter : on ne devrait JAMAIS voir ceci:
Code
<div> blablabla
<if cond='isset({i}'>
blabla
</div>
</if>
<else>
autre blabla
</div>
</else>

Parce que le <div> ouvert est fermé 2 fois. En fait non, il sera fermé 1 seule fois, ce code marcherait, mais ça devient vite illisible, donc prohibé. (ça fait partie des bonnes pratiques du template).
Code
<div> blablabla
<if cond='isset({i}'>
blabla
</if>
<else>
autre blabla
</else>
</div>


... peut être d'autres balises suivront. Mais on a déjà une liste relativement complète de ce qui existe ;)

# [Tutorial] Le Template, mode d'emploi
Je pense que j'ai pas mal fait le tour du template...

Pour aller plus loin, il faudrait approfondir le système de cache. Le cache c'est le fonctionnement par lequel le moteur de template copie dans le rep /tmp le résultat "partiellement compilé" du template. C'est un truc illisible, plus proche du php que du HTML d'ailleurs, qui est donc généré à la volée et peut être réutilisé ou pas selon la bonne idée du moteur de template.
Problème : il peut arriver qu'on aie une erreur (souvent notice) dans ces fichiers temporaires! 2 cas possibles:
- on vide complètement le répertoire (ou au minimum on supprime le fichier temporaire incriminé) et ça marche: dans ce cas ça veut dire qu'on avait modifié le fichier template correspondant et que la modif n'avait pas été prise en compte.
- ça ne marche toujours pas, même après avoir vidé ce cache: je ne sais pas pour l'instant retrouver la source du template à partir de ces fichier temporaires, problème à creuser...

  Supprimer  Editer le 22-02-09 à 17:41:17 par  Joueur  Shàndâr - 

... Battre et Combattre, Honneur, Force et Puissance ...
[Tutorial] Le Template, mode d'emploi
Pour ajouter un "module" à priori c'est très simple:
Ajouter la page PHP -dans le rep /modules/[nom du module]/page.php
Ajouter LE template dans /templates/fr_FR/modules/[nom du module]/[nom du module].tpl
ajouter le titre de la page dans /templates/fr_FR/config/config.config en tant que: {page[nom du module]} = ##titre du module##


Ainsi vous faites un lien sur la page www.zordania.com/[nom du module].html et ça marche.
Ensuite rien ne vous empêche d'ajouter d'autres page (php ou tpl) mais c'est vous qui gérez de l'inclure dans le code.

Le "minimum syndical" pour la page.php :
Code
<?php
if(!defined("_INDEX_")){ exit; }

$_tpl->set("module_tpl","modules/[nom du module]/[nom du module].tpl");
?>

il n'y a pas de minimum syndical pour le template, vide ça marche aussi.

# [Tutorial] Le Template, mode d'emploi

Ha si, une balise spécifique à zordania et pourtant absolument indispensable : afficher une unité / ressource / terrain / batiment / terrains / recherches simplement? le tag <img /> avec src correspondant, selon la race bien sur, et la description (title alt)

Les balises image de zordania : par exemple pour les unités, suffixe = unt
Code
<zimgunt type="{value[unt_type]}" race="{_user[race]}" />

Après "transformation" ce code devient:
Code
<img src="img/{_user[race]}/unt/{unt_type}.png" alt="{unt[{_user[race]}][alt][{unt_type}]}" title="{unt[{_user[race]}][alt][{unt_type}]}" />

... ce qui est évidemment plus clair !!
il s'agit de trouver l'image dans img/{_user[race]}/unt/{unt_type}.png
et utiliser la description {unt[{_user[race]}][alt][{unt_type}]} (j'ai mis en évidence les 3 variables: type, race, et le suffixe 'unt').
Notez que le tableau $unt[race][alt] est défini dans les fichiers template de config de race template/fr_FR/race/1.config - pour les humains.

Le résultat ressemblera par exemple à (race 4, unité n°15) :
Code
<img src="img/4/unt/15.png" alt="Géant des Roches" title="Géant des Roches" />


Vous avez à votre disposition les tags zimgunt (unité), zimgres (ressource), zimgbtc (bâtiment), zimgtrn (terrain) et zimgsrc (recherche), simplement avec la race et le numéro de l'unité / ressource / ...

Allez pour le fun, celle ci je ne l'ai trouvée que dans debug
La balise eval :
Code
<eval oper='round({sv_total_sql_time} / (mtime()-{sv_diff}) * 100,2)' />

C'est la porte ouverte à toutes les fenêtres, dans le sens où on peut vraiment mettre ce qu'on veut comme code php à faire évaluer...

# [Tutorial] Le Template, mode d'emploi
pour le fun (et puis aussi parce que c'est bien pratique) j'ai ajouté une nouvelle balise au template 

Code

<zimgbar per="{_user[hro_vie]}" max="{_user[hro_vie_conf]}" />


sur le même principe que les 'zimgunt' le principe est d'afficher la petite barre de progression qu'on voit pour les bâtiments, recherches, ... en cours. Et maintenant aussi pour le héros, sa vie / vie maxi.
(il y a une grande barre de progression par exemple ici: http://www.zordania.com/btc-use.html?sub=list )

maintenant rien ne nous empêche d'ajouter une image pour chaque compétence de chaque race, je ferais une balise 'zimgcpt' et on pourra la mettre dans le template... faudrait juste créer toutes les images des compétences par races !! :D c'est juste une idée en l'air ;)

# [Tutorial] Le Template, mode d'emploi
petite info, j'avais fait le mois dernier la balise pour les compétences :
Code
<zimgcomp type="{value[comp_type]}" race="{_user[race]}" />

  Supprimer  Editer le 10-01-10 à 15:30:17 par  Admin  Pifou - 

pas glop ! pas glop !
[Tutorial] Le Template, mode d'emploi
note utile à savoir : il ne faut pas ajouter du texte, même un simple commentaire HTML, entre une balise fermante </if> et une ouvrante <else> ou <elseif>. C'est une erreur fatale...

autre note : ce tuto est devenu un vrai bordel je devrais le reprendre, avec un sommaire et une mise en forme digne de ce nom sinon personne n'y comprendra rien...

