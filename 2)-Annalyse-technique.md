# Choix des technologies

Ce projet étant un projet multidisciplinaire, il sera question ici de faire un choix méticuleux et primordial en ce qui concerne les technologies qui vont être utilisé pour sa réalisation.

Pour ce qui est de la programmation du matériel technique, j'utiliserai le langage de programmation **Arduino**.

### Arduino 
  Arduino est la marque d'une plateforme de prototypage open-source qui permet aux utilisateurs de créer des objets électroniques interactifs à partir de cartes électroniques matériellement libres sur lesquelles se trouve un microcontrôleur.
  Arduino est surtout est un langage de programmation simple. A l'origine, il a été conçu pour que les étudiants puissent s'initier à la programmation et à la conception de matériel. C'est un système qui a été créé pour les personnes ayant peu ou pas de connaissances préalables en électronique.
Toutefois, j'ai eu à réaliser déjà plusieurs projets en utilisant ce langage ce qui sera pour moi un avantage utile lors de la réalisation.

En ce qui concerne la programmation mobil, je partirai sur du **Java**

### Java

 Défini à l'origine comme un langage de programmation, Java a évolué pour devenir un ensemble cohérent d'éléments techniques et non techniques.
Java est un langage de programmation populaire et est utilisé à grande échelle dans le monde entier pour le développement d'applications. Il présente des avantages tels que l'extensibilité, la gestion de la mémoire, la haute sécurité.
Il est utilisé dans le cadre de ce projet comme langage de programmation de l'application mobile .

# Choix des outils

### ESP8266

<img src= "https://www.aranacorp.com/wp-content/uploads/nodemcu-v3-esp8266.jpg" height = 100 width = 100>


Etant donné que le but de ce projet soit de pouvoir commander des éléments à de très grande distance, j'ai opté pour ce projet d'utiliser l'ESP8266.
Qu'est ce que l'ESP8266 ? C'est un circuit intégré à microcontrôleur avec connexion Wi-Fi; il contient un module ESP-12E contenant un microprocesseur 32bits. Il intègre un émetteur-récepteur WiFi ce qui lui permet de se connecter à des réseaux existants ou bien de mettre en place son propre réseau.
Schéma des circuits. En plus simple, c'est grace à ce module que la communication se fera entre l'application mobile connecté à un réseau( 4G, 5G ou WIFI) et le circuit à commander.

### PIR AM312


<img src= "https://circuit.rocks/image/cache/product/AB717/pir-micro-motion-detection-sensor-am312-1665-970x728.jpg" height = 100 width = 100>

Chaque objet en notre possession dégage des ondes infrarouges. Si ces ondes sont cachées par un individu, ou même, par autre chose, le dispositif PIR détecte immédiatement un changement. Les données qu'il reçoit ne sont plus les mêmes. L'environnement analysé en amont par le système a été modifié.

###  GL5516 LDR 5-10K
<img src= "https://m.media-amazon.com/images/I/31ce3VeouYS._SL1000_.jpg" height = 100 width = 100>

Une photorésistance est un composant électronique dont la résistivité varie en fonction de la quantité de lumière incidente; plus elle est éclairée, plus sa résistivité baisse. Dans le cadre de ce projet,  nous allons l'utilisé comme détecteur de luminosité c'est-à-dire lorsque l'obscurité sera présente ( tombé de la nuit) sa resitance augmentera et nous pourrions dans ce cas activé l'éclairage externe .

### DHT22
<img src = "https://nshopvn.com/wp-content/uploads/2019/03/module-cam-bien-do-am-nhiet-do-dht22-5cl3-4-600x600.jpg" width = 100 height= 100>

 Le DHT22 est un capteur à bas cout permettant d'acquérir une température et une humidité ambiante d'une manière numérique. Il utilise un capteur d'humidité capacitif et une thermistance pour mesurer la temérature et l'humidité de l'air et la transmet d'une manière numérique sur un bus série

### XKC-Y25
<img src=" https://m.media-amazon.com/images/I/51Oqz0wh+zL._AC_SL1001_.jpg" width= 100 height= 100>

Il permet  de detecter le niveau de liquide dans un recipient et il nous servira ici à detecter le niveau dans le reservoir à eau afin de savoir quelle quantité il reste.
### HX711

<img src="https://m.media-amazon.com/images/I/510Fp2TEHrL._SX522_.jpg" width= 100 height= 100>

La circuit intégré HX711 aussi appelé "Load Cell Amplifier" (amplificateur de charge) est utilisé pour mesurer une cellule de charge et, par conséquent, mesurer un poids.Il nous permettra de mesurer la quantité de nourriture dans les mangeoires afin de savoir quelle quantité( quel poids) est suffisant.

# Base de données
## Firebase

Firebase est un ensemble de services d'hébergement pour n'importe quel type d'application. Il propose d'héberger en NoSQL et en temps réel des bases de données, du contenu, de l'authentification sociale, et des notifications, ou encore des services, tel que par exemple un serveur de communication temps réel. Nous l'utiliserons dans le cadre de ce projet pour sa base de données en temps réel car pour ce projet, nous voulons recevoir les informations en temps réel. Nous avons choisi d'utiliser cette base de données car elle est simple, facile à comprendre et à manipuler et aussi il est plus facile d'apprendre du fait que plusieurs personnes l'ont déjà utilisé ce qui permet de mieux la comprendre et de résoudre des éventuelles dificultés.
