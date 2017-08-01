# Under Attack
La page d'attente quand un site est en mode "Under Attack" permet d'interdire un utilisateur de faire plusieurs requêtes HTTP à la suite sur le serveur sans avoir eu au préalable l'autorisation.
Le principe est simple. Quand vous allez pour la première fois sur la page d'attente un cookie est créé (`__cfduid`). Il permet de vous identifier comme personne unique.

Au bout de 4 secondes la page d'attente créer un token (`jschl_answer`) et vous redirige sur une page ("`/cdn-cgi/l/chk_jschl?jschl_vc=xxxxx&pass=xxxxx&jschl_answer=xxxxx`") qui utilise 3 paramètres en GET. `jschl_vc` et `pass` sont généré en même temps que la page d'attente, `jschl_answer` lui est généré par le javascript.

La page `chk_jschl` où vous êtes redirigé permet de vous créer 1 nouveau cookie : `cf_clearance`. Ce cookie est très important, c'est lui qui permet de dire à Cloudflare que vous êtes une personne saine et donc que vous n'avez plus besoin de passer par la page d'attente pour accéder directement au site !

Le but du Bypass est donc de générer le lien qui permet de créer le cookie de clearance pour ne plus être bloqué pour toutes les requêtes HTTP que vous voudriez faire.

# Comment générer le lien
Comme je l'ai dit précédemment pour générer le lien il vous faut 3 tokens dont 2 sont en brut dans le HTML et le 3eme généré par le javascript. Nous devons donc faire une première requête HTTP sur le site pour récupérer la page d'attente. (À savoir que la page d'attente vous renvois un status `503 Service unavailable`).

<details><summary>Code source de la réponse</summary>

```html
<!DOCTYPE HTML>
<html lang="en-US">
<head>
  <meta charset="UTF-8" />
  <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
  <meta http-equiv="X-UA-Compatible" content="IE=Edge,chrome=1" />
  <meta name="robots" content="noindex, nofollow" />
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1" />
  <title>Just a moment...</title>
  <style type="text/css">
    html, body {width: 100%; height: 100%; margin: 0; padding: 0;}
    body {background-color: #ffffff; font-family: Helvetica, Arial, sans-serif; font-size: 100%;}
    h1 {font-size: 1.5em; color: #404040; text-align: center;}
    p {font-size: 1em; color: #404040; text-align: center; margin: 10px 0 0 0;}
    #spinner {margin: 0 auto 30px auto; display: block;}
    .attribution {margin-top: 20px;}
    @-webkit-keyframes bubbles { 33%: { -webkit-transform: translateY(10px); transform: translateY(10px
); } 66% { -webkit-transform: translateY(-10px); transform: translateY(-10px); } 100% { -webkit-transform
: translateY(0); transform: translateY(0); } }
    @keyframes bubbles { 33%: { -webkit-transform: translateY(10px); transform: translateY(10px); } 66
% { -webkit-transform: translateY(-10px); transform: translateY(-10px); } 100% { -webkit-transform: translateY
(0); transform: translateY(0); } }
    .bubbles { background-color: #404040; width:15px; height: 15px; margin:2px; border-radius:100%; -webkit-animation
:bubbles 0.6s 0.07s infinite ease-in-out; animation:bubbles 0.6s 0.07s infinite ease-in-out; -webkit-animation-fill-mode
:both; animation-fill-mode:both; display:inline-block; }
  </style>

    <script type="text/javascript">
  //<![CDATA[
  (function(){
    var a = function() {try{return !!window.addEventListener} catch(e) {return !1} },
    b = function(b, c) {a() ? document.addEventListener("DOMContentLoaded", b, c) : document.attachEvent
("onreadystatechange", b)};
    b(function(){
      var a = document.getElementById('cf-content');a.style.display = 'block';
      setTimeout(function(){
        var s,t,o,p,b,r,e,a,k,i,n,g,f, uALIsmG={"mPms":+((!+[]+!![]+[])+(!+[]+!![]+!![]+!![]))};
        t = document.createElement('div');
        t.innerHTML="<a href='/'>x</a>";
        t = t.firstChild.href;r = t.match(/https?:\/\//)[0];
        t = t.substr(r.length); t = t.substr(0,t.length-1);
        a = document.getElementById('jschl-answer');
        f = document.getElementById('challenge-form');
        ;uALIsmG.mPms*=+((!+[]+!![]+!![]+!![]+[])+(!+[]+!![]+!![]+!![]));uALIsmG.mPms-=+((!+[]+!![]+
!![]+[])+(!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]));a.value = parseInt(uALIsmG.mPms, 10) + t.length;
'; 121'
        f.submit();
      }, 4000);
    }, false);
  })();
  //]]>
</script>


</head>
<body>
  <table width="100%" height="100%" cellpadding="20">
    <tr>
      <td align="center" valign="middle">
          <div class="cf-browser-verification cf-im-under-attack">
  <noscript><h1 data-translate="turn_on_js" style="color:#bd2426;">Please turn JavaScript on and reload
the page.</h1></noscript>
  <div id="cf-content" style="display:none">
    <div>
      <div class="bubbles"></div>
      <div class="bubbles"></div>
      <div class="bubbles"></div>
    </div>
    <h1><span data-translate="checking_browser">Checking your browser before accessing</span>     = No Pub =
.fr.</h1>
    <p data-translate="process_is_automatic">This process is automatic. Your browser will redirect to
your requested content shortly.</p>
    <p data-translate="allow_5_secs">Please allow up to 5 seconds&hellip;</p>
  </div>
  <form id="challenge-form" action="/cdn-cgi/l/chk_jschl" method="get">
    <input type="hidden" name="jschl_vc" value="59e71457060c3f767dc633b8b9dc7a8e"/>
    <input type="hidden" name="pass" value="1469761234.804-rOqWo8Y9V5"/>
    <input type="hidden" id="jschl-answer" name="jschl_answer"/>
  </form>
</div>


          <div class="attribution">
            <a href="https://www.cloudflare.com/5xx-error-landing?utm_source=iuam" target="_blank" style
="font-size: 12px;">DDoS protection by CloudFlare</a>
            <br>
            Ray ID: 2c9d522c868a14f7
          </div>
      </td>
    </tr>
  </table>
</body>
</html>
```
</details>

## Comprendre le code
Pour vous simplifier la vie je vous montre les deux choses à garder. Premièrement le formulaire qui fera la redirection et qui contient les 2 premiers tokens :
```html
<form id="challenge-form" action="/cdn-cgi/l/chk_jschl" method="get">
    <input type="hidden" name="jschl_vc" value="59e71457060c3f767dc633b8b9dc7a8e"/>
    <input type="hidden" name="pass" value="1469761234.804-rOqWo8Y9V5"/>
    <input type="hidden" id="jschl-answer" name="jschl_answer"/>
</form>
```

Deuxièmement le javascript qui génère le 3eme token (Je l'ai remis en forme pour qu'il sois plus claire) :
```javascript
(function()
    {
        var a = function() {
            try
            {
                return !!window.addEventListener
            }
            catch(e)
            {
                return !1
            }
        },
        
        b = function(b, c)
        {
            a() ? document.addEventListener("DOMContentLoaded", b, c) : document.attachEvent("onreadystatechange", b)
        };
        
        b(function()
            {
                var a = document.getElementById('cf-content');
                a.style.display = 'block';
                setTimeout(function()
                    {
                        var s,t,o,p,b,r,e,a,k,i,n,g,f, uALIsmG={"mPms":+((!+[]+!![]+[])+(!+[]+!![]+!![]+!![]))};
                        t = document.createElement('div');
                        t.innerHTML="<a href='/'>x</a>";
                        t = t.firstChild.href;
                        r = t.match(/https?:\/\//)[0];
                        t = t.substr(r.length);
                        t = t.substr(0,t.length-1);
                        a = document.getElementById('jschl-answer');
                        f = document.getElementById('challenge-form');
                        ;
                        uALIsmG.mPms*=+((!+[]+!![]+!![]+!![]+[])+(!+[]+!![]+!![]+!![]));
                        uALIsmG.mPms-=+((!+[]+!![]+!![]+[])+(!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]));
                        a.value = parseInt(uALIsmG.mPms, 10) + t.length;
                        '; 121'
                        f.submit();
                    }, 4000
                );
            }, false
        );
    }
)();
```

Nous pouvons voir dans le formulaire que nous avons déjà les deux premiers tokens :
> jschl_vc = 59e71457060c3f767dc633b8b9dc7a8e

> pass = 1469761234.804-rOqWo8Y9V5


Le javascript lui appel une fonction (anonyme) qui va remplacer l'input jschl-answer par le token générer.

Décortiquons le javascript :
```javascript
var s,t,o,p,b,r,e,a,k,i,n,g,f, uALIsmG={"mPms":+((!+[]+!![]+[])+(!+[]+!![]+!![]+!![]))};
t = document.createElement('div');
t.innerHTML="<a href='/'>x</a>";
t = t.firstChild.href;
r = t.match(/https?:\/\//)[0];
t = t.substr(r.length);
t = t.substr(0,t.length-1);
a = document.getElementById('jschl-answer');
f = document.getElementById('challenge-form');
;
uALIsmG.mPms*=+((!+[]+!![]+!![]+!![]+[])+(!+[]+!![]+!![]+!![]));
uALIsmG.mPms-=+((!+[]+!![]+!![]+[])+(!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]));
a.value = parseInt(uALIsmG.mPms, 10) + t.length;
'; 121'
f.submit();
```

1ere ligne
```javascript
var s,t,o,p,b,r,e,a,k,i,n,g,f, uALIsmG={"mPms":+((!+[]+!![]+[])+(!+[]+!![]+!![]+!![]))};
```
Il créer des variables inutile sauf `uALIsmG`. `uALIsmG` est un tableau associatif avec comme seul key `mPms` qui a comme valeur `+((!+[]+!![]+[])+(!+[]+!![]+!![]+!![]))`

2eme ligne :
```javascript
t = document.createElement('div');
```
Il créer une balise `div`. 

3eme ligne :
```javascript
t.innerHTML="<a href='/'>x</a>";
```
Il rajoute dans la `div` créé une balise `a` avec un `href` qui pointe sur la page où on ce situe

4eme ligne :
```javascript
t = t.firstChild.href;
```
Il récupère l'adresse de la page où on ce situe. On peux comprendre qu'il fait ça pour récupérer l'adresse de la page sans les paramètres.

5eme ligne :
```javascript
r = t.match(/https?:\/\//)[0];
```
Il récupère la taille du protocole, `7` si c'est `http://`, `8` si c'est `https://`.

6eme ligne :
```javascript
t = t.substr(r.length);
```
Il supprime le `http://` ou `https://` au début de notre adresse

7eme ligne :
```javascript
t = t.substr(0,t.length-1);
```
Il supprime le dernier caractère de l'adresse (pour enlever le `/` à la fin)

8eme et 9eme ligne :
```javascript
a = document.getElementById('jschl-answer');
f = document.getElementById('challenge-form');
```
Il récupère l'input qui permet de stocker le token et il récupère le formulaire (pour un future envoie)

11eme et 12eme ligne :
```javascript
uALIsmG.mPms*=+((!+[]+!![]+!![]+!![]+[])+(!+[]+!![]+!![]+!![]));
uALIsmG.mPms-=+((!+[]+!![]+!![]+[])+(!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]));
```
Il multiplie la valeur du tableau par un code native puis il le soustrais par un autre code native.

13eme et 15eme ligne :
```javascript
a.value = parseInt(uALIsmG.mPms, 10) + t.length;
f.submit();
```
Il remplit l'input par la valeur du tableau (convertie en decimale base 10) et lui ajoute la taille de notre url (sans le http et le slash a la fin). Et enfin il envoie le formulaire.

## Interpréter le code native
Maintenant qu'on à compris la logique il nous reste plus qu'à comprendre comment il génère la valeur dans le tableau.

Tout d'abord il faut savoir qu'en javascript les `+` on 2 significations, `+` peux signifier une addition ou une concaténation, tout dépend du type de la variable qui est à droite et à gauche.
Si c'est 2 chiffres ils seront additionner, Si il y a au moins 1 string ils seront concaténé.

`!` signifie l'inverse (en binaire). L'inverse de `0` c'est `1`, l'inverse de `1` c'est `0`. Et comme par magie `1 = true` et `0 = false`.

Les crochets (`[]`) représente un tableau vide. Mais vu que le javascript est très intelligent si on récupère la valeur d'un tableau vide c'est comme si on récupérais une chaine de caractère vide.

Passons à l'explication du premier code native : `+((!+[]+!![]+[])+(!+[]+!![]+!![]+!![]))`
Mise en forme : 
```javascript
+(
   (!+[]+!![]+[])
   +
   (!+[]+!![]+!![]+!![])
)
```
Le premier bloc interne est : `(!+[]+!![]+[])`

Sachant que `[]` est comme une chaine vide, si on l’additionne avec `0` c'est comme si nous avions `0` donc `+[] = 0` 

Si on inverse `0` c'est égale à `1` donc `!+[] = 1` 

Si on prend une chaine vide et qu'on l'inverse c'est égale toujours à `0` donc `![] = 0` 

Mais si on inverse l'inverse d'une chaine vide on obtiens `1` donc `!![] = 1` 

Pour résumé :
> !+[] = 1

> !![] = 1

> [] = chaine vide

Nous avons juste à additionner tout cela pour avoir le premier bloc : `(!+[]+!![]+[]) = "2"`

Le second bloc reste sur la même logique donc `(!+[]+!![]+!![]+!![]) = 4`

Le `+` qui sépare les deux blocs est un `+` de concaténation car dans le premier bloc le fait d'addition un chiffre à une chaine vide transforme ce chiffre en chaine de caractère.

Donc `(!+[]+!![]+[]) + (!+[]+!![]+!![]+!![]) = "24"`


Le `+(...)` qui entoure ces deux bloques permet de convertir la chaine de caractère en decimale donc `+((!+[]+!![]+[]) + (!+[]+!![]+!![]+!![])) = 24`

`uALIsmG.mPms` est donc égale = `24` sur la 1ere ligne !

Il nous reste à faire les deux prochains calcule :
```javascript
uALIsmG.mPms*=+((!+[]+!![]+!![]+!![]+[])+(!+[]+!![]+!![]+!![]));
```
`+((!+[]+!![]+!![]+!![]+[])+(!+[]+!![]+!![]+!![])) = 44`
donc `uALIsmG.mPms = 24 * 44 = 1056`

```javascript
uALIsmG.mPms-=+((!+[]+!![]+!![]+[])+(!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]));
```
`+((!+[]+!![]+!![]+[])+(!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![])) = 38`
donc `uALIsmG.mPms = 1056 - 38 = 1018`

Au finale `uALIsmG.mPms = 1018`

Avant de remplir l'input ce chiffre est additionné par la taille de l'url, donc mon cas l'url faisais `17` caractères (je ne donne pas l'url sur lequel j'ai tester)
Donc le dernier token jschl-answer est égale à `1035` !

Avec ces 3 tokens il suffit de faire une requête HTTP sur `http://monsite.com/cdn-cgi/l/chk_jschl?jschl_vc=59e71457060c3f767dc633b8b9dc7a8e&pass=1469761234.804-rOqWo8Y9V5&jschl_answer=1035` et de récupérer le cookie de clearence pour le réutiliser dans tout mes autres paquet HTTP.

**A savoir le nombre de calcule et le nom du tableau dans le javascript change tout le temps, pour automatiser ce bypass il vous faut créer un parser (pour récupérer les calcules) et créer un interpreter (pour calculer les valeurs)**

## En résumé
La protection "Under attack" de CloudFlare est toujours utile pendant un DDOS mais il peux être facilement bypass pour un script DDOS adapter. Bien sur le DDOS risque d'être quand même bloqué par le firewall si il est trop important, cependant il est quand même possible d'en faire passer une partie.