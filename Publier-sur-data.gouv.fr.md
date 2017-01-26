# Sommaire
- [Pré-requis applicables aux données](https://github.com/sgmap/inspire-next/wiki/Publier-sur-data.gouv.fr/_edit#pr%C3%A9-requis-applicables-aux-donn%C3%A9es)
- [Utilisation pas à pas](https://github.com/sgmap/inspire-next/wiki/Publier-sur-data.gouv.fr/_edit#utilisation-pas-%C3%A0-pas)
- [Compte et organisation sur data.gouv.fr](https://github.com/sgmap/inspire-next/wiki/Publier-sur-data.gouv.fr/_edit#compte-et-organisation-sur-datagouvfr)
- [Référencement et moissonnage du flux CSW](https://github.com/sgmap/inspire-next/wiki/Publier-sur-data.gouv.fr/_edit#r%C3%A9f%C3%A9rencement-et-moissonnage-du-flux-csw)
- [Gestion de vos organisations](https://github.com/sgmap/inspire-next/wiki/Publier-sur-data.gouv.fr/_edit#gestion-de-vos-organisations)
- [Ajouter des catalogues source à l'organisation](https://github.com/sgmap/inspire-next/wiki/Publier-sur-data.gouv.fr/_edit#ajouter-des-catalogues-source-%C3%A0-lorganisation)
- [Associer des producteurs au catalogue](https://github.com/sgmap/inspire-next/wiki/Publier-sur-data.gouv.fr/_edit#associer-des-producteurs-au-catalogue)
- [Publier sur data.gouv.fr](https://github.com/sgmap/inspire-next/wiki/Publier-sur-data.gouv.fr/_edit#publier-sur-datagouvfr)


## Pré-requis applicables aux données

Afin que vos données puissent être intégrées à data.gouv.fr via la passerelle, il faut qu'elles disposent de métadonnées et que celles-ci remplissent tous les critères suivants :

* avoir le mot-clé `données ouvertes` ;
* avoir une licence ouverte et indiquer qu'il n'y a aucune limitation au sens INSPIRE ;
* être présentes dans un catalogue librement accessible via CSW ;
* contenir au moins un lien de téléchargement opérationnel.

Remarque : le premier critère n'est pas toujours requis. En effet, si les métadonnées pointent vers une licence reconnue comme ouverte la passerelle passera outre ce critère.

Les liens de téléchargement reconnus par la passerelle sont :

* lien vers un service WFS ;
* lien vers des fichiers de données vecteur aux formats GeoJSON, Shapefile, MapInfo MIF/MID, MapInfo TAB et GML ;
* lien vers des fichiers de données raster aux formats ECW, JPEG2000 et GeoTIFF.

Les liens vers des fichiers PDF ne sont pas reconnus comme des liens vers des données.

## Utilisation pas à pas

Pour publier des métadonnées via la passerelle Inspire vous devez suivre les étapes suivantes :

1. Vérifiez que vous disposez d'un compte sur data.gouv.fr et qu'il est associé à une organisation référencée ;
2. Référencez votre flux CSW et vérifiez que le moissonnage est opérationnel ;
3. Associez des producteurs référencés dans les métadonnées de votre flux CSW à votre organisation ;
4. Publier les métadonnées pertinentes sur data.gouv.fr

Ces étapes sont détaillées dans les chapitres suivants.

________

### Compte et organisation sur data.gouv.fr

Pour publier des données via la passerelle, vous devez disposer d'un compte compte individuel sur data.gouv.fr et de l'associer à une organisation.

1. Créer un compte sur data.gouv.fr.fr

    Pour créer un compte ou se connecter : https://www.data.gouv.fr/login. Il est recommandé de créer un compte directement sans l'interface d'un réseau social.



    ![data.gouv.fr - Inscription/connexion](https://github.com/sgmap/inspire-next/blob/master/public/img/annex_bridge_INSPIRE_DataGouv_00a.png "Se connecter ou créer un compte sur data.gouv.fr")

2. Créer / rejoindre une organisation sur data.gouv.fr.fr

    Pour cela, il faut passer par l'administration de son profil : https://www.data.gouv.fr/fr/admin/organization/new/. Si elle existe déjà, faites une demande pour la rejoindre.

    ![data.gouv.fr - Organisation](https://github.com/sgmap/inspire-next/blob/master/public/img/annex_bridge_INSPIRE_DataGouv_00b_NewOrganization.png "Créer son organisation sur data.gouv.fr")

_______

### Référencement et moissonnage du flux CSW

1. Demander à ce que votre flux CSW soit référencé

    Pour référencer le flux CSW de votre catalogue, écrivez à [inspire@data.gouv.fr](mailto:inspire@data.gouv.fr?subject=Ajout d'un service CSW pour diffusion synchronisée sur data.gouv.fr&cc=projets@isogeo.fr) en indiquant votre compte data.gouv.fr, votre / vos organisation(s) et bien sûr le(s) flux concerné(s).

2. Lancer le moissonnage de son catalogue

    Une fois votre flux CSW référencé par l'équipe de data.gouv.fr, il faut lancer le moissonnage. Pour cela :
    * [se rendre sur liste des catalogues](https://inspire.data.gouv.fr/catalogs/)
    * cliquez sur votre catalogue ;
    * puis dans la section `Moissonnage du catalogue` cliquez sur `Synchroniser`.

    ![Passerelle INSPIRE - Open Data (1)](https://github.com/sgmap/inspire-next/blob/master/public/img/Inspire_v2_moissonage_catalogue.png "Moissonnages du catalogue")

3. Vérifier le moissonnage

    Une fois la synchronisation terminée (actualiser la page au bout de quelques minutes selon le nombre de métadonnées à moissonner), il est possible d'effectuer une recherche.

    Plusieurs filtres facilitent la consultation des métadonnées moissonnées :
    * `Disponibilité = Oui` : limite l'affichage aux métadonnées dont les données sont accessibles (cf. [prérequis](#pré-requis-applicables-aux-données))
    * `Type de résultat = Jeu de données ou Jeu de données (non géographiques)` : en choisissant 'Jeu de données', seules les métadonnées publiées à l'origine en ISO 19139 sont affichées ; en choisissant 'Jeu de données (non géographiques)', seules les métadonnées publiées à l'origine en Dublin Core sont affichées
    * `Donnée ouverte = Oui` : limite l'affichage aux données ouvertes dont la licence est reconnue par data.gouv.fr. Exemples de licences non reconnues par data.gouv.fr : la licence engagée et la licence associée du Grand-Lyon
    * `Publié sur data.gouv.fr = Oui` : identifie les métadonnées moissonnées par la passerelle et déjà publiées sur data.gouv.fr

    ![Passerelle INSPIRE - Open Data (1)](https://github.com/sgmap/inspire-next/blob/master/public/img/Inspire_v2_recherche_jeux_de_donn%C3%A9es.png "Recherche jeux de données")

    Si une donnée semble ne pas être disponible, revérifier les [prérequis](#pré-requis-applicables-aux-données) puis [contacter l'équipe data.gouv.fr](mailto:inspire@data.gouv.fr?subject=Problème de moissonnage d'un CSW (Isogeo)&cc=projets@isogeo.fr).

______

### <a name="gestion_organisations"></a>Gestion de vos organisations

1. Aller sur https://inspire.data.gouv.fr/ et cliquer sur `Publier des données`

    ![Passerelle INSPIRE - Open Data (1)](https://github.com/sgmap/inspire-next/blob/master/public/img/Inspire_v2_home.png "Page d'accueil de la passerelle")

2. Autoriser la passerelle à utiliser le compte data.gouv.fr

    ![Passerelle INSPIRE - Open Data (2)](https://github.com/sgmap/inspire-next/blob/master/public/img/annex_bridge_INSPIRE_DataGouv_2_oauth.png "Lier son compte data.gouv.fr")

3. Choisir l'organisation à configurer

    ![Passerelle INSPIRE - Open Data (3)](https://github.com/sgmap/inspire-next/blob/master/public/img/Inspire_v2_vos_organisations.png "Choisir parmi ses organisations")

______

### Ajouter des catalogues source à l'organisation

1. Accéder à la [page de votre organisation](#gestion_organisations)
    - cliquer sur le bouton "Ajouter des catalogues" puis, dans la liste, ajouter le ou les catalogues correspondant aux flux que vous avez référencé précédemment.

![Passerelle INSPIRE - Open Data (4)](https://github.com/sgmap/inspire-next/blob/master/public/img/Inspire_v2_ajouter_catalogues_sources.png "Choisir parmi les catalogues sources référencés")

______

### Associer des producteurs au catalogue

Il s'agit de faire correspondre les contacts renseignés dans la métadonnée et le producteur identifié de la donnée. Par exemple, l'administrateur d'une IDG pourra indiquer à quels ayant-droits correspondent quelles données :

![Passerelle INSPIRE - Open Data (4)](https://github.com/sgmap/inspire-next/blob/master/public/img/Inspire_v2_producteurs.png "Aperçu des producteurs associés")

1. Accéder à la [page de votre organisation](#gestion_organisations)

    * cliquez sur "Associer des producteurs"
    * ajouter les producteurs pour lesquels vous assumerez la publication des métadonnées.

![Passerelle INSPIRE - Open Data (4)](https://github.com/sgmap/inspire-next/blob/master/public/img/Inspire_v2_associer_producteurs.png "Choisir parmi les producteurs à associer")

Lors de cette dernière étape, vous ne devez pas sélectionner des producteurs dont vous n'avez pas la responsabilité. En effet, une fois que vous aurez associé un producteur à votre organisation aucune autre organisation ne pourra l'associer à son propre compte. Vous ne devez donc pas associer à votre organisation des producteurs dont la politique de publication doit être assurer indépendamment de la vôtre.

Typiquement, n'associez pas l'IGN, le BRGM, l'INSEE ou d'autres producteurs de données de ce type si vous ne faites pas partie de ces organismes. Par contre, il peut être très pertinent qu'un EPCI prenne en charge la publication des données pour le compte de ses communes.

______

### Publier sur data.gouv.fr

1. Accéder à la [page de votre organisation](#gestion_organisations)

![Passerelle INSPIRE - Open Data (4)](https://github.com/sgmap/inspire-next/blob/master/public/img/Inspire_v2_jeux_de_donn%C3%A9es.png "Jeux de données d'une organisation")

* cliquez sur "Publier des données"

Le premier cadre au haut de la page dresse un état des lieux des données publiables au sens de data.gouv.fr: 
    - les données déjà publiées et accessibles sur data.gouv.fr ;
    - les données en attente de publication : les données vérifiant les [prérequis](#pré-requis-applicables-aux-données), issues de producteurs associés à votre organisme et qui n'ont pas encore été publiées (elles sont en attente d'une action de votre part).

Les données qui ne vérifient pas les prérequis et qui ne sont pas issues de producteurs associés à votre organisme n'apparaissent pas dans cette page.

![Passerelle INSPIRE - Open Data (4)](https://github.com/sgmap/inspire-next/blob/master/public/img/Inspire_v2_donn%C3%A9es_en_attente_de_publication.png "Données en attente de publication")

2. Publier des données

    * sélectionner les données que vous souhaitez publié en cochant la case ;
    * ou sélectionner toutes les données en attente en cliquant sur le bouton "Tout sélectionner" ;
    * une fois la sélection effectuée, cliquer sur "Publier les données sélectionnées" ;
    * le bouton "Actualiser les données" permettra de rafraichir les données et de s'assure que la publication s'est bien passée

![Passerelle INSPIRE - Open Data (7)](https://github.com/sgmap/inspire-next/blob/master/public/img/Inspire_v2_publication_en_cours.png "Publication des données sur le portail data.gouv.fr")
