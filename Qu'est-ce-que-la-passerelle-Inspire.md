Il s'agit d'un ensemble d'outils permettant de publier des jeux de données géographiques _"Inspire"_  sur la plateforme des données publiques françaises, [data.gouv.fr](https://www.data.gouv.fr).

Elle répond à plusieurs objectifs :
- Mieux valoriser l’information géographique via l’Open Data
- S’appuyer sur les infrastructures existantes et sur Inspire
- Disposer d’un outil de suivi des données performant

Elle s'appuie sur plusieurs standards devant être mis en oeuvre dans le cadre de la directive Inspire ainsi que sur quelques formats additionnels :
- Métadonnées : CSW 2.0.2 / ISO-19139, XML / ISO-19139, XML / Dublin-Core
- Données vectorielles : WFS (toutes versions), Shapefile, MapInfo MIF/MID, MapInfo TAB, GML
- Données de type _raster_ : ECW, GeoTIFF

D'un point de vue opérationnel, la passerelle Inspire moissonne un ensemble de catalogues CSW considérés comme pertinents et _analyse_ les métadonnées collectées. L'analyse porte essentiellement sur la __détection des conditions d'utilisation__ et de réutilisation des données et sur la __détection de la disponibilité effective__ des données.

Lorsqu'un jeu de données est compatible avec les critères de la plateforme [data.gouv.fr](https://www.data.gouv.fr), il peut être publié par l'un des organismes point de contact, à l'aide d'un outil dédié qui réalise les opérations suivantes :
- Création et mise à jour de la fiche descriptive
- Création à la volée de versions GeoJSON, CSV et Shapefile du jeu de données, avec reprojection le cas échéant
- Collecte d'informations sur l'utilisation des données

La passerelle est développée en mode agile au sein de l'[Incubateur de Services Numériques](https://beta.gouv.fr) du [Secrétariat Général pour la Modernisation de l'Action Publique](http://modernisation.gouv.fr).

Elle s'appuie exclusivement sur des briques Open-Source, et notamment :
- [Node.js](https://nodejs.org/en/) : moteur d'exécution JavaScript côté serveur
- [MongoDB](https://www.mongodb.org/) : base de données _orientée document_
- [Redis](http://redis.io/) : base de données _orientée clé/valeur_
- [GDAL](http://www.gdal.org/) : couche d'accès aux données géographiques
- [uData](https://github.com/etalab/udata) : plateforme sociale de gestion de données
