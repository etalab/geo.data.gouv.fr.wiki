# Foire aux questions

#### Quelles sont les données que l'on retrouve sur [inspire.data.gouv.fr](https://inspire.data.gouv.fr) ?

Des __données géographiques__ en relation avec la directive __Inspire__, mais pas seulement.

La plateforme moissonne en fait une liste étendue de __catalogues__, dont certains comportent aussi des __données non-Inspire__, voire même des __données non-géographiques__.

#### Quelle relation y a-t-il entre [data.gouv.fr](https://www.data.gouv.fr), [inspire.data.gouv.fr](https://inspire.data.gouv.fr) et le [Géocatalogue](http://www.geocatalogue.fr/) ?

Les 3 plateformes sont __techniquement indépendantes__.

* Le [Géocatalogue](http://www.geocatalogue.fr/) référence les données géographiques Inspire servant au rapportage européen. Il s'agit du point d'accès officiel des données Inspire pour la France.
* [inspire.data.gouv.fr](https://inspire.data.gouv.fr) référence les données géographiques librement téléchargeables et propose des outils facilitant leur découverte et leur réutilisation.
* [data.gouv.fr](https://www.data.gouv.fr) référence les données ouvertes (Open Data) et leurs réutilisations.

Néanmoins les données présentes sur le [Géocatalogue](http://www.geocatalogue.fr/) sont moissonnées par [inspire.data.gouv.fr](https://inspire.data.gouv.fr) et ces dernières peuvent être publiées dans certains cas sur [data.gouv.fr](https://www.data.gouv.fr), via un outil semi-automatisé : 

![Passerelle INSPIRE - Open Data (1)](https://github.com/sgmap/inspire-next/blob/master/public/img/Inspire_v2_home.png "Page d'accueil de la passerelle")


#### Comment puis-je référencer mon catalogue sur [inspire.data.gouv.fr](https://inspire.data.gouv.fr) ?

#### Quelles sont les données qui peuvent être publiées sur [data.gouv.fr](https://www.data.gouv.fr) ?

#### Sur quel critère un donnée est-elle considérée comme _ouverte_ ?

#### Sur quel critère un donnée est-elle considérée comme _disponible_ ?
_______
### Problèmes fréquemment rencontrés

#### Impossible d'ajouter un producteur à une organisation

Un producteur ne peut être associé qu'à une seule organisation déclarée dans data.gouv.fr. Si un producteur n'apparait pas dans la liste des producteurs associable à votre organisation cela peut provenir de plusieurs causes :

* le producteur en question a déjà été associé à une organisation (peut-être de manière erronée ou abusive) ;
* le producteur n'apparaît pas dans les fiches de métadonnées publiables sur data.gouv.fr. Vérifiez alors l'orthographe du producteur dans vos fiches de métadonnées et vérifiez les prérequis applicables aux métadonnées. Le producteur peut ne pas apparaître si, par exemple, aucune de ses données n'est considérée comme ouverte et accessible en ligne.

#### Vos métadonnées sont dans votre catalogue CSW mais ne sont pas visibles dans data.gouv.fr

Plusieurs raisons peuvent expliquer qu'une fiche de métadonnées présente dans un catalogue CSW ne soit pas visible dans data.gouv.fr :

* votre catalogue CSW n'est peut-être pas référencé par inspire.data.gouv.fr
* il est possible qu'aucune organisation référencée dans data.gouv.fr ne soit associée à votre catalogue
* le producteur de vos données n'est peut-être associé à aucune organisation référencée dans data.gouv.fr
* vos métadonnées sont peut-être en attente de publication dans inspire.data.gouv.fr
* vos métadonnées sont peut-être moissonnées mais les données ne sont peut-être pas considérées comme ouverte ni disponibles par la passerelle
* le moissonnage de votre catalogue nécessite peut-être d'être relancé manuellement si vos métadonnées ont été mises à jour très récemment dans votre catalogue
* vos métadonnées ne sont peut-être pas accessibles via votre service CSW (elles nécessitent peut-être d'être publiées dans votre catalogue)

### Vos métadonnées sont moissonnées mais ne sont pas visibles dans la liste des données en attente de publication

Pour que vous puissiez les publier, vos métadonnées doivent :

* ne pas avoir déjà été publiées précédemment
* vérifier des [prérequis](#pré-requis-applicables-aux-données)
* être issues de producteurs associés à votre organisation

Vérifiez donc :

* que vos métadonnées remplissent bien les prérequis ;
* que le producteur référencé dans vos métadonnées est bien associé à votre organisation déclarée dans inspire.data.gouv.fr. Si ce n'est pas le cas :
	- s'il est légitime que toutes les métadonnées soitent publiées par vous pour le compte du producteur, ajoutez-le à la liste des producteurs associés à votre organisation,
	- sinon, ne publiez pas ses métadonnées.