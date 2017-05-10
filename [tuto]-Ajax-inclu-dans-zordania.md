### edit: à actualiser!
c'est périmé, désormais on fait plus simple avec moins de code grâce à jQuery.
d'ailleurs il faudra voir si jQuery doit être mis à jour aussi...

# Ajax

l'ajax c'est facile en fait :p et ça ajoute beaucoup à la navigation sur les sites. Le principe est simple, et pour zordania en fait la mise en oeuvre est assez simple aussi.

## Principe :

Du point de vue de l'utilisateur: sur ma page, je fais une action qui ne recharche pas toute la page. on a même l'impression que ça n'a rien chargé du tout (ça pourrait être purement javascript, exécuté uniquement sur le navigateur, mais en fait pas du tout)

Du point de vue technique: le clic déclenche une action javascript... qui envoie une requête mais SANS recharger la page. à la réception de la réponse requête, c'est encore javascript qui traite le résultat.

### mise en place :
j'ai choisi d'utiliser un bouton (mais ça marche aussi avec des liens, suffit d'utiliser onclick à la place de href)
Code
    <input type="button" value="Prévisualiser" onclick="showMsgPreview();" />

J'appelle donc cette fonction showMsgPreview() qui est à ajouter dans le template (on pourrait mutualiser ensuite, mais faisons simple)
Code
    <script type="text/javascript">
    <!-- // prévisualisation du message ...
    function showMsgPreview(frm) {
    var xmlhttp = getHTTPObject();
    var url = "{cfg_url}ajax--forum-post.html?tid={tid}";
    var method = "POST";
    var data = 'pst_msg='+document.getElementById('message').value;
    var callback = function() { showMsgInfoCallback(xmlhttp); }
    
    ajaxRequest(xmlhttp, method, url, data, callback);
    return false;
    }
    -->
    </script>

Cette fonction va appeler une page (à faire donc) :
www.zordania.com/ajax--forum-post.html?tid={tid}
j'ai choisis la méthode POST parce que j'envoie les données d'un formulaire; le data, c'est justement ce formulaire (message c'est l'id du textarea) et pst_msg sera le nom de variable en php.
Et la fonction de callback, c'est la fonction qui sera exécutée à réception du message... je dois donc aussi la créer, ici dans le template, dans le même block JS :
Code
    	<script type="text/javascript">
    	<!-- // prévisualisation du message ...
    	function showMsgInfoCallback(xmlhttp) {
    		if (xmlhttp.readyState == 4) {
    			if (xmlhttp.status == 200)
    				text = xmlhttp.responseText;
    			else
    				text = statusText;
    			document.getElementById("preview").innerHTML = text;
    		}
    	}
    	-->
    	</script>

Cette fonction nous dit tout simplement: à réception de la requête ajax, je dépose le résultat (text) dans l'élément qui a l'id "preview". Que j'ai créé dans mon formulaire, un div vide ! <div id="preview"></div>

maintenant, occupons nous de traiter cette requête coté php: pour zordania la tache est facilitée, une requête avec ajax dans l'URL prépare le terrain: via l'url-rewritting, et dans index.php, on a: $_display == "ajax"
je vais donc dans le module du forum (/modules/forum/page.php) , dans le cas 'post' du switch...
Code
    	<?php
    	// prévisualisation ajax
    	if($_display == "ajax"){
    		$pst_msg = request('pst_msg','string','post');
    		//on vérifie que le message n'est pas vide
    		if (!$pst_msg)
    			$_tpl->set('tpc_vide', true);
    		else{
    			$post['poster_id'] = $_user['mid'];
    			$post['username'] = $_user['pseudo'];
    			$post['message'] = parse($pst_msg);
    			$post['posted'] = date('j-n-Y');
    		}
    		$_tpl->set('post', $post);
    		$_tpl->set("module_tpl","modules/forum/post.tpl");
    		break;
    	}
    	?>

j'ai laissé l'essentiel, pour illustrer:
récupérer la variable $pst_msg ... la vérifier, puis la 'parser' (on y applique le bbcode), ajouter d'autres informations éventuellement, envoyer tout ça au template. Pour le coup, j'ai créé un nouveau template ( ... modules/forum/post.tpl dans le rep template), il est très simple. Il est exactement ce qui va être affiché dans le div "preview" cité au début. (aucun autre template, ni menu ni rien, uniquement celui la).

Voila, c'est plus un pense bête qu'un vrai tuto construit. j'écris ça sur le pouce avant d'aller dormir.
Mais vos questions m'aideront à mieux détailler et étoffer!