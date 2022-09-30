# **Diagramme de composants UML**

Le diagramme de composants est un diagramme structurel, c’est-à-dire qu’il offre une représentation fixe d’un système. Il ne rend pas directement compte de son évolution dans le temps (sauf à réaliser plusieurs versions des diagrammes au cours du temps). 

Les différents composants héritent du même concept de classe : ils partagent donc une structure et des comportements communs. Ainsi, chaque composant a besoin pour fonctionner d'une ou plusieurs interface(s) (requise(s) ou fournie(s)), et chaque interface appartient à un ou plusieurs composant(s).

Aussi, chaque composant peut être inclus dans un ou plusieurs package(s), c’est-à-dire un ou plusieurs ensembles pertinents d’éléments; ce qui permet de donner une vision globale plus claire au système d’information.

![image](https://user-images.githubusercontent.com/113722213/193248941-a3269d66-02ae-4dbe-b252-74e032f701fe.png)

Un diagramme de composants comporte deux éléments principaux : le composant et l’interface.

_Le composant :_
Il peut être assimilé à un module autonome et possède des spécifications particulières. Il est entièrement substituable par un autre composant qui présenterait les mêmes fonctionnalités, et l’ajout d’un composant permet d’ajouter de nouvelles fonctionnalités dans un système.  
Pour chaque composant, il est possible de distinguer une vue externe et une vue interne :
•	la vue externe (ou « black-box view ») renvoie aux propriétés visibles à l’extérieur du système. Il s’agit notamment des liens de dépendances qui existent entre les différents composants du système ;
•	la vue interne (ou « white-box view ») permet de préciser les liens de dépendance à l’intérieur d’un composant (sans pour autant introduire de notion temporelle qui serait le propre d’un diagramme comportemental). 

Un composant est représenté par un rectangle portant la mention « composant », c’est-à-dire le stéréotype << component >>, ou présentant le symbole composant dans l’angle supérieur droit.

_L’interface :_
Elle représente un type particulier de dépendance avec un ensemble de fonctionnalités et d’obligations qui forment un service cohérent. Une interface spécifie donc un contrat, et chaque composant relié à cette interface doit remplir le contrat associé pour fonctionner. L’interface « OrderEntry » permet par exemple au composant « Order » de créer, de valider, ou d’ajouter une ligne à une commande.

Comme dans tous les diagrammes UML, les dépendances entre composants peuvent être matérialisées par des flèches pointillées où l’élément situé à la queue d’une flèche dépend de l’élément situé à sa tête. L’interface Person est une dépendance du composant Order.

![image](https://user-images.githubusercontent.com/113722213/193249286-46c8c103-d2e1-4772-b7e1-abd5beb72e74.png)

Il existe une notation spécifique pour les interfaces, en fonction qu’elles soient requises par le composant pour fonctionner (forme de prise ou socket), ou qu’elles soient fournies pour le fonctionnement d’un autre composant. Cette relation de dépendance spécifique prend la forme de cercle ou lollipop. 
Le composant Order requiert les interfaces Person, Invoice, et OrderableItem pour fonctionner, et fourni les interfaces ItemAllocation et Tracking. 

![image](https://user-images.githubusercontent.com/113722213/193249470-5512e2d3-1ed2-44dc-9e3b-661ffb99b1f8.png)


