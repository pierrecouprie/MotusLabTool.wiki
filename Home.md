# Contexte et objectifs du projet

Le projet de recherche a été initié par Nathanaëlle Raboisson, responsable du [laboratoire privé de recherche et d’innovation en art Motus Lab](http://motus.fr/index.php/recherche/) et Pierre Couprie, professeur des universités en musicologie et technologie à l'Université d'Évry et chercheur au [Centre d'histoire culturelle des sociétés contemporaines](http://www.chcsc.uvsq.fr) de l'Université de Paris-Saclay.

La musique acousmatique est une catégorie du genre électroacoustique composée en studio et interprétée sur un orchestre de haut-parleurs souvent nommé « acousmonium ». Ce dernier peut être constitué d'une dizaine à plus d'une centaine de haut-parleurs. Le musicien interprète la musique enregistrée sur support stéréophonique ou multipiste en répartissant le son sur les différents haut-parleurs à l'aide d'une console de diffusion. Les haut-parleurs ont bien souvent des couleurs et des qualités différentes, créant ainsi des plans sonores.

Depuis décembre 2015, l'IReMus collabore avec le Motus Lab afin de réaliser la première étude d'envergure sur l'interprétation de la musique acousmatique. Cette recherche profite des concerts donnés par la compagnie musicale Motus afin de capter une grande partie des performances. La compagnie possède trois acousmoniums — l'acousmini (de 8 à 16 haut-parleurs), l’acousmonium de concert (environ 40 haut-parleurs) et l'acousmaxi (entre 80 et 100 haut-parleurs) — et produit de nombreux concerts à Paris, en région et à l'étranger. Ce partenariat a permis d'élaborer une typologie de gestes sur la console de diffusion, d'expérimenter un dispositif de captation des concerts et de développer des représentations analytiques permettant d'étudier l'interprétation en relation avec l'analyse des œuvres. Les enjeux de cette recherche visent à la fois l'archivage des interprétations, leur analyse et l'étude de l'apprentissage de cet art. Les données collectées lors des enregistrements sont archivées sur la TGIR [Huma-Num](http://www.huma-num.fr)Huma-Num.

Les résultats de cette recherche ont donné lieu à de nombreuses présentations lors de colloques, d'ateliers ou de master classes dans les universités et les conservatoires en France et à l'étranger.

D'une manière plus détaillée, les objectifs de la recherche visent à :

* poursuivre le travail de réflexion sur la captation des performances musicales numériques déjà engagée dans les travaux menés en musicologie numérique par Pierre Couprie. Nous avons ainsi développé un logiciel de captation des concerts enregistrant les mouvements sur les consoles de diffusion en MIDI, les mouvements du corps de l'interprète à l'aide de plusieurs caméras et les fichiers audio de référence de l'œuvre interprétée ;
* élaborer une typologie détaillée des gestes sur la console de diffusion dans une visée à la fois analytique et pédagogique (Nathanaëlle Raboisson) ;
* développer des outils théoriques et technologiques pour l'analyse et la visualisation des données captées. Cet objectif vise aussi bien à étudier les données de chaque interprétation que mettre en relation des interprétations différentes de la même œuvre ou analyser le style d'interprétation d'un ou plusieurs musiciens ;
* proposer des technologies pour aider l'enseignement ;
* initier une réflexion et un projet de recherche sur les formats d'enregistrement de la musique acousmatique.

# Logiciels développés par Pierre Couprie

Les logiciels développés dans le cadre de cette recherche sont disponibles en open sources sous licence CeCILL ou GNU GPL.

Durant la première phase de la recherche (entre 2015 et 2018), trois logiciels ont été développés avec l'environnement Max 7 et 8 :

* MotusLab Recorder (enregistrement des performances) : https://github.com/pierrecouprie/MotusLabRecorder
* MotusLab Reader (lecture et visualisation des données) : https://github.com/pierrecouprie/MotusLabReader
* MotusLab Live (aide à l'apprentissage de l'interprétation) : https://github.com/pierrecouprie/MotusLabLive

La deuxième phase a commencé en 2019 avec le développement d'une nouvelle version des logiciels réunis en une seule application développée en Swift (environnement Xcode 11) :

[MotusLabTool](https://github.com/pierrecouprie/MotusLabTool) (Cette nouvelle application remplace les trois précédentes)

# Étapes de la recherche

## Étape 1 : Enregistrement des concerts, étude et analyse de l’interprétation acousmatique

**Partenaires :**

* CRR de Pantin (Pantin, France)
* Musiques & Recherches (Bruxelles, Belgique)
* INA GRM (Paris, France)
* Doshisha Women’s College of Liberal Arts (Kyoto, Japon)
* Université Seika (Kyoto, Japon)

Une première phase a consisté à enregistrer des répétitions et des concerts de la compagnie musicale Motus et, plus récemment du Groupe de Recherches Musicales et de Musiques & Recherches :

* concerts de la saison musicale de la compagnie Motus ;
* concerts des festivals Futura de la compagnie Motus ;
* expérimentation sur l'interprétation du même répertoire par plusieurs musiciens (compagnie Motus au CRR de Pantin de 2016 à 2018) ;
* répétitions des concerts de la saison Multiphonie du Groupe de Recheches Musicales de l’INA (depuis 2019) ;
* concerts de la saison de l’association Musiques & Recherches (depuis 2019).

![Acousmonium Motus](http://www.pierrecouprie.fr/wp-content/uploads/2017/10/FUTURA-Salleécran.jpg)

Nombre d'œuvres et de concerts enregistrés :

* 2015 | concerts : 2 | œuvres : 7 | Expérimentations du dispositif d'enregistrement
* 2016 | concerts : 28 | œuvres : 85 | MotusLabTool version 1
* 2017 | concerts : 31 | œuvres : 80	
* 2018 | concerts : 25 | œuvres : 83	
* 2019 | concerts : 23 | œuvres : 85 | MotusLabTool version 2
* 2020 | concerts : 18 | œuvres : 50

Conférence de Nathanaëlle Raboisson et Pierre Couprie enregistrée lors de journées d'informatique musicale le 19 mai 2017 à l'Ircam :
[https://medias.ircam.fr/x7850da](Une expérience de captation et d'analyse de l'interprétation acousmatique) (32:36)

![](data:image/jpeg;base64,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)

## Étape 2 : Aide à l’enseignement de l’interprétation acousmatique

**Partenaires :**

* [Collegium Musicæ](www.collegium.musicae.sorbonne-universite.fr/fr/index.html) de Sorbonne Université
* [Pôle Supérieur D'enseignement Artistique Paris Boulogne-Billancourt](www.pspbb.fr)
* [CRR de Paris](crr.paris.fr/CRR_de_Paris.html)
* [Tempo Reale](temporeale.it/) (Florence, Italie)
* [CRR d'Aubervillers](https://www.crr93.fr/evenement/planete-acousmonium/)

![](http://www.collegium.musicae.sorbonne-universite.fr/_resources-images/RESSOURCES/photos/acousmatique/acousmatique2_330x330.jpg)
![](http://www.pierrecouprie.fr/wp-content/uploads/2019/10/IMG_3431.jpg)
 
Depuis 2017, nous menons une étude sur l’apprentissage de l’interprétation acousmatique. L’objectif est triple :

* comparer des interprétations d’apprenants avec celles de professionnels afin d’identifier les différences et les difficultés rencontrées en situation d’apprentissage par les enseignants et les étudiants ;
* étudier d’une manière systématique l'appropriation de l’acousmonium par des musiciens peu expérimentés ;
* développer des outils permettant de faciliter l’apprentissage.

Nous avons réalisé deux principales études :

* durant trois ateliers d'apprentissage de l'interprétation au CRR de Paris avec les étudiants de la classe de Denis Dufour d’octobre 2017 à juin 2018 ;
* durant les stages de formation réalisés pendant le festival Futura d’août 2017 à 2019 à Crest dans la Drôme.

En parallèle, nous menons aussi des études lors de workshops réalisés par la compagnie Motus dans divers lieux comme le centre Tempo Reale à Florence en septembre 2019 ou le CRR d'Aubervillers en janvier 2020.

Ces études ont montré la proximité forte entre l’apprentissage de l’interprétation acousmatique et de l’apprentissage d’un instrument acoustique. Les mêmes difficultés ont été identifiées chez les apprenants comme le manque de précision des gestes y compris dans la répétition, la difficulté à anticiper certains gestes, les problèmes de mémorisation des œuvres complexes ou la difficulté à englober l’œuvre dans son ensemble.

Depuis sa dernière version, le logiciel MotusLabTool intègre des fonctions spécifiques pour l’apprentissage de l’interprétation : enregistrement et lecture sur l’acousmonium, lecture partielle permettant de travailler certains groupes de potentiomètres, visualisation des ouvertures de potentiomètres sur un plan d’implantation dynamique, etc.

Documentaire sur les workshops réalisés au CRR de Paris : [https://www.youtube.com/watch?v=OeXRbljYSgU](https://www.youtube.com/watch?v=OeXRbljYSgU)

![](https://i.vimeocdn.com/video/769207255_1280x720.jpg)

## Étape 3 : Simulation d’un acousmonium en réalité virtuelle

**Partenaires :**

* [Centre de Recherche en Informatique et Création Musicale](http://cicm.mshparisnord.org/) (laboratoire Musidanse, EA 1572)
* [Équipe "Lutheries - Acoustique - Musique"](http://www.lam.jussieu.fr/) (LAM) de l'Institut Jean le Rond d'Alembert de Sorbonne Université


![](http://www.pierrecouprie.fr/wp-content/uploads/2019/10/thumb_IMG_2375_1024.jpg)
![](http://www.pierrecouprie.fr/wp-content/uploads/2019/10/IMG_2936.jpg)

Depuis 2019, nous avons commencé une collaboration avec la chercheuse et artiste [Christine Webster](http://soundwebster.wordpress.com/) du laboratoire Musidanse de l’Université Paris 8 pour la réalisation d’un acousmonium en réalité virtuelle. Durant une semaine, nous avons expérimenté dans le logiciel Unity la création d’un orchestre de haut-parleur en interaction avec l’acousmonium de la compagnie musicale Motus. Les premiers résultats ont été très concluants et nous invitent à continuer dans cette direction. Nous avons ainsi collaboré avec le LAM de l'Institut Jean le Rond d'Alembert de Sorbonne Université afin de réaliser des mesures acoustiques précises de chaque type de haut-parleurs utilisé dans l’acousmonium de concert.

L’objectif à terme est de réunir les résultats de ces recherches dans le logiciel MotusLabTool afin d’en faire aussi un outil d’écoute binaural et de travail pour les étudiants.

## Étape 4 : Enregistrement ambisonique de concerts acousmatiques

**Partenaires :**

* Ministère de la Culture
* Doshisha Women’s College of Liberal Arts (Kyoto, Japon)
* Université Seika (Kyoto, Japon)

À partir de 2020, nous allons commencer une série d’expérimentation d’enregistrements de concerts à l’aide d’un microphone ambisonique d’ordre 1. La même étude est en cours de réalisation au Doshisha Women’s College of Liberal Arts et à l’Université Seika sur des acousmoniums différents. L’objectif est de collaborer en partageant des enregistrements et en réalisant des réunions de travail et des workshops en France et au Japon à partir d'octobre 2020.

# Publications

## Publications sur le projet

* Nathanaëlle Raboisson, Pierre Couprie, « Une expérience de captation et d’analyse de l’interprétation acousmatique », in Couprie P., Davy-Rigaux C., Genevois H., Liao L.-N., Malt M., Maniguet T., Mifune M.-F. (éd.) Journées d’informatique musicale, Paris, Collegium Musicæ, 2017, en ligne : [https://hal.archives-ouvertes.fr/hal-01525481/document](https://hal.archives-ouvertes.fr/hal-01525481/document).
* Nathanaëlle Raboisson, Christine Webster, Olivier Lamarche, Pierre Couprie, Hugues Genevois « Vers un acousmonium en immersion VR en ambisonie et binaural », in N. Hérold, C. Guichaoua, T. Mays (éd.), Journées d’informatique musicale, Université de Strasbourg/Faculté des Arts, Strasbourg, 2020, [https://jim2020.sciencesconf.org/data/pages/WEBSTER_C._RABOISSON_N._LAMARCHE_O._COUPRIE_P._GENEVOIS_H._Vers_un_acousmonium_en_immersion_VR_en_ambisonie_3D_et_binaural_1.pdf](https://jim2020.sciencesconf.org/data/pages/WEBSTER_C._RABOISSON_N._LAMARCHE_O._COUPRIE_P._GENEVOIS_H._Vers_un_acousmonium_en_immersion_VR_en_ambisonie_3D_et_binaural_1.pdf).
* Nathanaëlle Raboisson, Pierre Couprie, « Acousmatic Music: Towards an Art of Performance », 2021, en préparation.

## Publications en lien avec le projet

* Pierre Couprie, «Improvisation électroacoustique : analyse musicale, étude génétique et prospectives numériques », Revue de musicologie, 2012, 98 (1), p.149-170 [https://hal.archives-ouvertes.fr/hal-01261200](https://hal.archives-ouvertes.fr/hal-01261200).
* Pierre Couprie. Prolégomènes à la représentation analytique des musiques électroacoustiques . Circuit : musiques contemporaines, Montréal : Presses de l'Université de Montréal, 2015, Contenir le sonore : les nouveaux profils de la notation, 25 (1), p.39-54 [https://hal.archives-ouvertes.fr/hal-01264219](https://hal.archives-ouvertes.fr/hal-01264219).
* Pierre Couprie. EAnalysis: developing a sound-based music analytical tool. Leigh Landy; Simon Emmerson. Expanding the Horizon of Electroacoustic Music Analysis, Expanding the Horizon of Electroacoustic Music Analysis, Cambridge University Press, 2016, p.170-194,[https://hal.archives-ouvertes.fr/hal-01290982​](https://hal.archives-ouvertes.fr/hal-01290982​).
* Pierre Couprie. Le développement d’un outil d’aide à l’analyse musicale : bilan et perspectives musicologiques. Nicolas Marty. Musiques électroacoustiques. Analyses – Écoutes, Delatour, 2016, p.157-169, [https://hal.archives-ouvertes.fr/hal-01264216](https://hal.archives-ouvertes.fr/hal-01264216).
* Raboisson Nathanaëlle, « L’interprétation des musiques acousmatiques sur acousmonium ; pour la compréhension et la modélisation d’une esthétique de jeu », Présent Continu, 2016, [http://presentcontinu.com/linterpretation-des-musiques-acousmatiques-sur-acousmonium-pour-la-comprehension-et-la-modelisation-dune-esthetique-de-jeu/](http://presentcontinu.com/linterpretation-des-musiques-acousmatiques-sur-acousmonium-pour-la-comprehension-et-la-modelisation-dune-esthetique-de-jeu/).
* Pierre Couprie, « Methods and Tools for Transcribing Electroacoustic Music », in S. Bhagwati, J. Bresson (éd.) Proceedings of the International Conference on Technologies for Music Notation and Representation — TENOR’18, Montréal, Université Concordia, 2018, [http://tenor-conference.org/proceedings/2018/02_Couprie_tenor18.pdf](http://tenor-conference.org/proceedings/2018/02_Couprie_tenor18.pdf).
* Pierre Couprie, « Nouvelles approches audionumériques pour l’analyse musicale », Musicologies nouvelles, vol. 5, 2018, p. 120-132, [https://hal.archives-ouvertes.fr/hal-02084867](https://hal.archives-ouvertes.fr/hal-02084867).
* Pierre Couprie, « iAnalyse 5 : le développement d’un logiciel pour la musicologie numérique », in Journées d’informatique musicale, Bayonne, Université de Bordeaux/CNRS, 2019, [https://jim2019.sciencesconf.org/resource/page/id/3](https://jim2019.sciencesconf.org/resource/page/id/3).
