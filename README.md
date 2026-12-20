# Kevin Capponi

**Expert IT SysOps & Cloud · Fondateur de [Kapinfo](https://kapinfo.fr/)**

Je travaille sur les infrastructures, la virtualisation et les services cloud. Je développe aussi des applications web et des jeux chez [Kapinfo Studio](https://studio.kapinfo.fr/). Voici trois problèmes que j’ai résolus dans mes projets, avec le code pour les reproduire.

[Mon parcours](https://www.capponi.fr/) · [Mes jeux et applications](https://studio.kapinfo.fr/) · [LinkedIn](https://www.linkedin.com/in/kevin-capponi-558254239/)

## Comment garder le rôle du loup secret ?

[![Werewolf, jeu de déduction multijoueur à Brumelune](https://www.joinwerewolf.com/og-image.jpg)](https://www.joinwerewolf.com/)

Dans **Werewolf**, 4 à 12 joueurs partagent le même village. Un témoin peut découvrir une victime sans apprendre qui l’a mordue. Le moteur JavaScript calcule ce que chacun peut voir à chaque instant. Les 30 scénarios de test tournent avec Bun.

[Explorer le moteur](https://github.com/capponuts/werewolf-engine) · [Lire les tests](https://github.com/capponuts/werewolf-engine/blob/main/game.test.js) · [Jouer](https://www.joinwerewolf.com/)

## Comment contourner les meubles dans une scène 3D ?

Dans mon loft **Three.js**, il suffit de cliquer au sol pour déplacer le personnage. Le module TypeScript construit un graphe à partir des coins visibles des meubles et calcule le trajet. Quatre tests permettent de reproduire les déplacements sans charger la scène.

[Explorer la navigation](https://github.com/capponuts/three-loft-navigation) · [Voir les quatre cas](https://github.com/capponuts/three-loft-navigation/blob/main/navigation.test.ts)

## Comment générer un CV depuis un site Next.js ?

Sur **capponi.fr**, une route serveur transforme un composant React en PDF à la demande. La version publique du portfolio inclut aussi les animations au défilement et la gestion du thème.

[Explorer le portfolio](https://github.com/capponuts/portfolio-web) · [Lire la route PDF](https://github.com/capponuts/portfolio-web/blob/main/app/api/cv/route.ts) · [Voir le site](https://www.capponi.fr/)
