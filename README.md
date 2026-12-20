# Kevin Capponi

**Ingénieur systèmes · SysOps & Cloud · Fondateur de [Kapinfo](https://kapinfo.fr/)**

Depuis plus de dix ans, je travaille sur les infrastructures d’entreprise, de la virtualisation à la reprise d’activité. Mes outils du quotidien incluent Windows Server, Active Directory, PowerShell, VMware et Hyper-V.

Chez [Kapinfo Studio](https://studio.kapinfo.fr/), je développe aussi des applications web et des jeux. Pour réunir mes projets au même endroit, j’ai construit un loft 3D que tu peux visiter dans ton navigateur.

[Mon parcours](https://www.capponi.fr/) · [LinkedIn](https://www.linkedin.com/in/kevin-capponi-558254239/) · [Entrer dans le loft](https://www.capponuts.fr/hub)

[![Le loft de nuit avec le bureau, la borne D-Ops et le tapis Werewolf. Cliquer pour le visiter.](loft.jpg)](https://www.capponuts.fr/hub)

Essaie la borne d’arcade pour découvrir [D-Ops](https://studio.kapinfo.fr/dops) et [Albert Overload](https://studio.kapinfo.fr/albert-overload), ou clique sur le tapis pour rejoindre [Werewolf](https://www.joinwerewolf.com/).

## Dans le code

### Comment contourner le canapé du loft ?

Un clic au sol donne une destination au personnage. Si un meuble bloque le passage, mon module TypeScript relie les coins visibles et utilise l’algorithme de Dijkstra pour trouver un chemin. Les quatre tests reproduisent les déplacements sans charger la scène Three.js.

[Lire le calcul du trajet](https://github.com/capponuts/three-loft-navigation/blob/main/navigation.ts) · [Voir les tests](https://github.com/capponuts/three-loft-navigation/blob/main/navigation.test.ts)

### Comment garder le rôle du loup secret ?

Dans Werewolf, 4 à 12 joueurs partagent le même village. Un témoin peut découvrir une victime sans apprendre qui l’a mordue. Le moteur JavaScript calcule une vue différente pour chaque joueur. Les 30 scénarios de test tournent avec Bun.

[Explorer le moteur](https://github.com/capponuts/werewolf-engine) · [Lire les scénarios](https://github.com/capponuts/werewolf-engine/blob/main/game.test.js) · [Jouer](https://www.joinwerewolf.com/)

### Comment générer un CV depuis un site Next.js ?

Sur capponi.fr, une route serveur transforme un composant React en PDF à la demande. La version publique du portfolio inclut aussi les animations au défilement avec GSAP et la gestion du thème.

[Explorer le portfolio](https://github.com/capponuts/portfolio-web) · [Lire la route PDF](https://github.com/capponuts/portfolio-web/blob/main/app/api/cv/route.ts) · [Voir le site](https://www.capponi.fr/)
