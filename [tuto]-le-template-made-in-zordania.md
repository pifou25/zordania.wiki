# Le Template Mode D'Emploi

**un template, kesako?**
Le concept du template, c'est la séparation du code (pour nous le php ou SQL) et de l'affichage (la page HTML). Par exemple, zordania est divisé en tout un tas de modules, et chaque module est composé d'une page PHP -dans le rep /modules/[nom du module] - et de son (ou ses) template(s) -dans /templates/fr-FR/modules/[nom du module]. Jusqu'ici tout va bien.

Le template est donc un concept, il existe tout un tas de frameworks permettant de l’appliquer ; ce que je dirais ici (en particulier pour la syntaxe du template) est spécifique au template utilisé pour zordania. Le « framework » est tout entier défini par la librairie /lib/tpl.class.php, c'est ce fichier qui fait l'analyse des fichiers tpl et les compile en des fichiers php dans le rep /tmp.

Le nom du module est le 1er mot-clé dans l'URL (après le nom de dommaine bien sûr). Le 2e mot-clé est l'action, et on peut éventuellement ajouter des parmètres dans l'URL. 'sous-action' ... ex:

> www.zordania.com/btc-use.html?sub=list

module=btc (la gestion des bâtiments) action=use et 'sub' qui est un paramètre souvent utilisé pour 'sous-action'

## La partie PHP :
_Facile, c'est le php classique que vous connaissez sans doute._
Comme on travaille par modules, toute la partie commune (identification, gestion des droits globaux, les menus du haut et du coté...) sont gérés par ailleurs, avec leur propre template.
Seul truc: ne jamais "écrire" directement ici (echo ou print_r) car ça écrira du texte en tout début de page ( avant même le 1er tag &lt;html&gt; ). Tout se joue dans la variable $_tpl qu'il s'agit donc de remplir : on va en quelque sorte transmettre une variable ou un texte au template:

    $_tpl->set('module_tpl','modules/a_propos/dev.tpl');

un exemple simple pour débuter c'est la page "à propos"...
dans cet exemple j'ai simplement créé une variable $module_tpl dans le template.

## La partie TPL :

Ici c'est du HTML de base, auquel on ajoute quelques "balises" supplémentaires.
Pour écrire la valeur de la variable que j'ai définie précédemment il suffirait de l'écrire entre crochets { }, par exemple pour le mettre en titre :

    <h3>{module_tpl}</h3>

**bien sur, pas de "echo" ni rien puisque ici ce n'est pas du code php.**

Attention ! on serait tenté de croire que super, on peut ne modifier que le code ça n'aura aucune incidence sur le template, l'expérience nous a montré que pas du tout! on ajoute une variable $egale_init pour l'initiative dans la page.php du module war, elle n'est pas du tout connu dans le template, et bug...

Un autre exemple, un peu plus détaillé : je voudrais afficher à la fin du rapport de combat la fatigue accumulée par les 2 légions. la fatigue est calculée en fin du fichier /modules/war/page.php, où j'ajoute ces 2 lignes:

    $bilan['leg1']['fatigue'] = $fat1;
    $bilan['leg2']['fatigue'] = $fat2;

le tableau $bilan contient toutes les infos concernant l'attaque, c'est donc utile et cohérent de la réutiliser ici. La variable $bilan est déjà transmise au template  (vers la fin du fichier):

    $_tpl->set("bilan", $bilan);

Il nous reste plus qu'à l'ajouter dans le template /templates/fr_FR/modules/war/war.tpl après le nom et l'xp de la légion concernée :

    Votre légion : {bilan[leg1][leg_name]} (xp {bilan[leg1][leg_xp]}) 
    (fatigue +{bilan[leg1][fatigue]}%)

qui affichera un truc du genre:

> Votre légion : Toto le destructor (xp 25) (fatigue +1%)


Jusqu'ici c'était simple. Là où ça se complique c'est lorsqu'il y a des balises qui ne sont pas HTML dans le template, c'est en fait du code déguisé (des balises if then else, des boucles for / each, des include, même des affectations de variables...) Il y a donc bien du pseudo-code dans le template. Je vais essayer de les lister toutes ici.


# Les Balises Pseudo-HTML

Les balises du template sont comme pour le HTML des tags entourés des &lt; .. &gt; et ont toujours le même tag fermant. C'est donc une syntaxe de type XML. Cela permet d'imbriquer à l'infini autant de balises qu'on veut. Il faut donc bien penser à fermer chaque balise ouverte.

### La balise de test 'IF'

    <if cond="isset({bilan[{i}]})">
    ...
    </if>

La condition est du vrai code php (ici la fonction isset) mis à part que les variables ne sont pas appelées avec leur signe $ mais avec la syntaxe propre au template, donc entre crochets { }. Comme on s'y attend, le texte HTML ou les balises template entre le &lt;if&gt;&lt;/if&gt; seront affichées / analysées si la condition est vérifiée.

Plusieurs tests, avec elseif et/ou else:

	<if cond="isset({bilan[{i}]})">
	...
	</if>
	<elseif cond="isset({atq_cant})">
	...
	</elseif>
	<else>
	...
	</else>

### La balise de boucle 'FOREACH'

	<foreach cond="{bilan[butin][1]} as {res_type} => {res_nb}">
	...
	</foreach>

Pour cela il faut avoir défini la variable $bilan['butin']['1'] comme étant elle même un tableau (en fait c'est la même variable que dans l'exemple précédent). Cette boucle fonctionne exactement comme en php: foreach($bilan['butin'][1] as $res_type =&gt; $res_nb) ces 2 variables existent donc dans le template à l'intérieur des balises _foreach_ et peuvent être utilisées dans la boucle, et {res_nb} peut aussi bien être un tableau.

### La balise 'FOR' 
La balise for existe aussi, elle se définit ainsi : pour i allant de 0 à 10 par pas de 1:

	<for cond="{i} = 0; {i} <= 10; ++{i}">
	...
	</for>

Il existe probablement la boucle while classique, si je le trouve je l'ajouterais...

### La balise d'inclusion 'INCLUDE'

	<include file="modules/war/round.tpl" cache="1" />

Comme le veut la syntaxe XML, c'est une balise auto fermante (pas de &lt;/include&gt; nulle part). Cette balise permet d'inclure, et donc analyser, un autre template. Celui ci n'a aucun fichier php associé, c'est à nous de le gérer au besoin. Je ne parle pas de l'option 'cache="1"' pour l'instant.

Attention de ne pas confondre avec la balise suivante ...

### La balise LOAD

	<load file="config/config.config" />

Cette balise permet de charger un fichier de configuration, contenant une liste de variables / valeurs, en fait un tableau.

### La balise 'ZIMG*' image de zordania

Une balise spécifique à zordania et absolument indispensable : afficher une unité / ressource / terrain / batiment / terrains / recherches simplement? le tag &lt;img /&gt; avec src correspondant, selon la race bien sur, et la description (title alt)

Les balises image de zordania : par exemple pour les unités, suffixe = unt, on donne la race ciblée et le numéro (id) de l'unité:

	<zimgunt type="{value[unt_type]}" race="{_user[race]}" />

Après "transformation" ce code devient:

	<img src="img/{_user[race]}/unt/{unt_type}.png" alt="{unt[{_user[race]}][alt][{unt_type}]}" title="{unt[{_user[race]}][alt][{unt_type}]}" />

... ce qui est évidemment plus clair !!
il s'agit de trouver l'image dans img/{_user[race]}/unt/{unt_type}.png
et utiliser la description {unt[{_user[race]}][alt][{unt_type}]} (j'ai mis en évidence les 3 variables: type, race, et le suffixe 'unt').
Notez que le tableau $unt[race][alt] est défini dans les fichiers template de config de race template/fr_FR/race/1.config - pour les humains.

Le résultat ressemblera par exemple à (race 4, unité n°15) :

	<img src="img/4/unt/15.png" alt="Géant des Roches" title="Géant des Roches" />


Vous avez à votre disposition les tags **zimgunt** (unité), **zimgres** (ressource), **zimgbtc** (bâtiment), **zimgtrn** (terrain) et **zimgsrc** (recherche), et aussi (new!) pour les compétences **zimgcomp** simplement avec la race et le numéro de l'unité / ressource / ...

### La balise ZURLMBR

Sur le même modèle que la précédente, avec le pseudo, l'id du membre et le groupe:

    <zurlmbr gid="{topic[auth_gid]}" mid="{topic[auth_mid]}" pseudo="{topic[poster]}"/>

qui donne ce résultat:

    <img src="img/groupes/10.png" alt="Admin" title="Admin"/>&nbsp;<a href="member-Pifou.html?mid=9" title="Infos sur Pifou">Pifou</a>

### La balise 'MATH'
pour les matheux - pour les opérations entre autre :

	<math oper="{i}+1" />

cette balise écrit simplement le résultat de l'opération, comme : echo ($i+1). Je soupçonne qu'on peut utiliser ici toute fonction arithmétique, trigonométrique, etc, mais j'ai pas d'autre exemple sous la main.

### La balise d'affectation d'une variable 'SET'

	<set name="result" value="{bilan[{i}]}" />

Comme précédemment une balise auto fermante. C'est l'équivalent de, dans le code php: $_tpl-&gt;set('result', $bilan[$i]); ... alors pourquoi le mettre ici plutôt que dans le code php?

...

Pour y répondre, voici un exemple instructif que je vous laisse méditer ;) :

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
***remarque :*** sémantiquement, c'est une horreur cette ligne: 

	<div id="atq_<math oper="{i}+1" />">

ce n'est plus du tout du XML valide. mais on s'en fout (!), ça n'apparait pas dans le rendu final.
A part cette exception mineure, il faut bien être vigilant à l'imbrication des balises, toujours les fermer dans le même sens qu'on l'a ouverte.
Exemple à éviter : on ne devrait JAMAIS voir ceci:

	<div> blablabla
	<if cond='isset({i}'>
	blabla
	</div>
	</if>
	<else>
	autre blabla
	</div>
	</else>

Parce que le div ouvert est fermé 2 fois. En fait non, il sera fermé 1 seule fois, ce code marcherait, mais ça devient vite illisible, donc prohibé. (ça fait partie des bonnes pratiques du template).

	<div> blablabla
	<if cond='isset({i}'>
	blabla
	</if>
	<else>
	autre blabla
	</else>
	</div>

... peut être d'autres balises suivront. Mais on a déjà une liste relativement complète de ce qui existe ;)


### La balise 'ZIMGBAR'

pour le fun (et puis aussi parce que c'est bien pratique) j'ai ajouté une nouvelle balise au template 

	<zimgbar per="{_user[hro_vie]}" max="{_user[hro_vie_conf]}" />

sur le même principe que les 'zimgunt' le principe est d'afficher la petite barre de progression qu'on voit pour les bâtiments, recherches, ... en cours. Et maintenant aussi pour le héros, sa vie / vie maxi.
(il y a une grande barre de progression par exemple ici: (http://www.zordania.com)/btc-use.html?sub=list )

_maintenant rien ne nous empêche d'ajouter une image pour chaque compétence de chaque race, je ferais une balise 'zimgcpt' et on pourra la mettre dans le template... faudrait juste créer toutes les images des compétences par races !! :D c'est juste une idée en l'air_





### La balise 'EVAL'

Allez pour le fun, celle ci je ne l'ai trouvée que dans debug; 
La balise eval :

	<eval oper='round({sv_total_sql_time} / (mtime()-{sv_diff}) * 100,2)' />

C'est la porte ouverte à toutes les fenêtres, dans le sens où on peut vraiment mettre ce qu'on veut comme code php à faire évaluer...


# Nouveau module

Pour ajouter un "module" à priori c'est très simple:
Ajouter la page PHP -dans le rep /modules/[nom du module]/page.php
Ajouter LE template dans /templates/fr_FR/modules/[nom du module]/[nom du module].tpl
ajouter le titre de la page dans /templates/fr_FR/config/config.config en tant que: {page[nom du module]} = ##titre du module##


Ainsi vous faites un lien sur la page (www.zordania.com)/[nom du module].html et ça marche.
Ensuite rien ne vous empêche d'ajouter d'autres page (php ou tpl) mais c'est vous qui gérez de l'inclure dans le code.

Le "minimum syndical" pour la page.php :

	<?php
	if(!defined("_INDEX_")){ exit; }

	$_tpl->set("module_tpl","modules/[nom du module]/[nom du module].tpl");
	?>

Il n'y a pas de minimum syndical pour le template, vide ça marche aussi.




# Le Cache

Pour aller plus loin, il faudrait approfondir le système de cache. Le cache c'est le fonctionnement par lequel le moteur de template copie dans le rep /tmp le résultat "partiellement compilé" du template. C'est un truc illisible, plus proche du php que du HTML d'ailleurs (en fait c'est un fichier php), qui est donc généré à la volée et peut être réutilisé ou pas selon la bonne idée du moteur de template.
**Problème :** il peut arriver qu'on aie une erreur (souvent notice) dans ces fichiers temporaires! 2 cas possibles:
- on vide complètement le répertoire (ou au minimum on supprime le fichier temporaire incriminé) et ça marche: dans ce cas ça veut dire qu'on avait modifié le fichier template correspondant et que la modif n'avait pas été prise en compte.
- ça ne marche toujours pas, même après avoir vidé ce cache: il faut rechercher le fichier template source. Le nommage des fichiers compilés respecte une syntaxe (fr_fr est la langue, ensuite le nom du module, puis le nom du fichier tpl concerné)



# TroubleShooting

- note utile à savoir : il ne faut pas ajouter du texte, même un simple commentaire HTML, entre une balise fermante &lt;/if&gt; et une ouvrante &lt;else&gt; ou &lt;elseif&gt;. C'est une erreur fatale...

- todo : comment débugger les notices des templates.
