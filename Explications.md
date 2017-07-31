# Under Attack
La page d'attente quand un site est en mode "Under Attack" permet d'interdire un utilisateur de faire plusieurs requêtes HTTP à la suite sur le serveur sans avoir eu au préalable l'autorisation.
Le principe est simple. Quand vous allez pour la première fois sur la page d'attente un cookie est créé (__cfduid). Il permet de vous identifier comme personne unique.

Au bout de 4 secondes la page d'attente créer un token (jschl_answer) et vous redirige sur une page ("/cdn-cgi/l/chk_jschl?jschl_vc=xxxxx&pass=xxxxx&jschl_answer=xxxxx") qui utilise 3 paramètres en GET. "jschl_vc" et "pass" sont généré en même temps que la page d'attente, "jschl_answer" lui est généré par le javascript.

La page "chk_jschl" où vous êtes redirigé permet de vous créer 1 nouveau cookie : "cf_clearance". Ce cookie est très important, c'est lui qui permet de dire à CloudFlare que vous êtes une personne saine et donc que vous n'avez plus besoin de passer par la page d'attente pour accéder directement au site !

Le but du Bypass est donc de générer le lien qui permet de créer le cookie de clearance pour ne plus être bloqué pour toutes les requêtes HTTP que vous voudriez faire.