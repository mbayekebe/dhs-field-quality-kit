# Kit de contrôle de terrain EDS

*[English version](README.md)*

**Repérer les problèmes de qualité d'une Enquête démographique et de santé (EDS), équipe par équipe et chaque jour, pendant qu'on peut encore les corriger.** Gratuit, pour les statisticiens officiels. Aucune connaissance en programmation n'est nécessaire.

> **L'assistant explique, le code testé calcule, une personne nommée décide.**

![Tableau de bord d'une enquête fictive : une ligne par équipe, une colonne par contrôle](images/dashboard_fr.png)

*Tableau de bord d'une enquête fictive. L'équipe 7 est en rouge sur FC-10 : elle n'a vu que 67,5 % des carnets de vaccination déclarés.*

## Télécharger

| | Français | English |
| --- | --- | --- |
| Kit complet | [Kit_EDS_Qualite_Terrain_v3.zip](Kit_EDS_Qualite_Terrain_v3.zip) | [DHS_Field_Quality_Kit_v3.zip](DHS_Field_Quality_Kit_v3.zip) |
| Guide seul | [GUIDE_ILLUSTRE.pdf](GUIDE_ILLUSTRE.pdf) | [ILLUSTRATED_GUIDE.pdf](ILLUSTRATED_GUIDE.pdf) |

Sur la page du fichier, cliquer sur le bouton de téléchargement. Le guide est déjà dans le ZIP. Les deux versions donnent les mêmes résultats.

## Commencer

1. Décompresser le kit et ouvrir `LISEZ_MOI_D_ABORD.txt`.
2. Installer [Python 3](https://www.python.org/downloads/) (3.9 ou plus récent) en cochant « Add python.exe to PATH ».
3. Double-cliquer sur `LANCER.bat`, puis taper `1` pour tester le kit et `2` pour l'essayer avec des données fictives.
4. Suivre les 24 étapes de la page 2 du guide.

Sous Mac ou Linux : `pip3 install pandas openpyxl`, puis `python3 controle_terrain.py`.

## Ce que fait le kit

- **Vérifier votre export** et dire, point par point, ce qu'il faut corriger dans les réglages.
- **Calculer 14 indicateurs** par région, équipe, enquêteur et mesureur : femmes omises, âges et naissances déplacés, carnets non vus, tailles arrondies, etc.
- **Lister les questionnaires à corriger** et les ménages à réinterroger, avec une fiche d'actions par équipe.
- **Mesurer le progrès** après une consigne donnée à une équipe.
- **Préparer un résumé sans donnée individuelle** pour un assistant IA, avec six prompts prêts à copier. L'assistant est facultatif.

Il lit les exports de CSPro et convertit ceux de Survey Solutions, de KoboToolbox, d'ODK ou d'une application maison. Le Sénégal sert d'exemple ; un modèle permet d'adapter le kit à un autre pays.

## Confidentialité

Les calculs se font sur votre ordinateur ou votre serveur, sans envoyer aucune donnée. **Ne jamais donner à un assistant IA le classeur de résultats ni les fichiers CSV :** seulement le fichier `resume_IA_….md`.

Ne jamais publier de vraies données dans ce dépôt, dans une « issue » ou dans une capture d'écran.

## Limites

- **Testé sur des données fictives seulement.** Avant de décider avec vos données, refaire un calcul à la main (étape 12 du guide).
- Six des 14 seuils viennent du manuel DHS. Les huit autres sont des propositions, à valider dans chaque pays.
- Sur 20 enquêtes simulées, le kit a signalé 20 fois sur 20 les carnets non demandés, mais seulement 12 fois sur 20 les femmes omises par un enquêteur. Il ne remplace ni l'observation directe ni la réinterview.
- Les probabilités ignorent l'effet de grappe : elles servent à trier, pas à conclure.
- Avec des barres obliques, les dates se lisent jour d'abord : 05/01/2027 est le 5 janvier.

## Lire l'article

[Qualité du terrain d'une EDS : ce que l'IA peut faire, et ce qu'elle ne doit pas faire](https://www.linkedin.com/pulse/qualit%C3%A9-du-terrain-dune-eds-ce-que-lia-peut-faire-et-quelle-kebe-r0gqc) (LinkedIn)

## Vos retours

Ouvrir une « issue » en indiquant votre application de collecte, le choix du menu utilisé et le message affiché. Les retours sur de vraies enquêtes sont les plus utiles, à condition de ne contenir aucune donnée individuelle.

## Auteur et sources

Mbaye Kebe, statisticien. Kit préparé avec l'aide d'un assistant IA. Ce n'est pas un produit officiel du programme DHS ni de l'ANSD.

- ICF Macro, 2009 : [Training Field Staff for DHS Surveys](https://dhsprogram.com/pubs/pdf/DHSM3/Training_Field_Staff_for_DHS_Surveys_Oct2009.pdf), annexe 3 (en anglais)
- ANSD et ICF, EDS-Continue 2023, rapport final, octobre 2025
- ANSD, EDS-Continue 2012-2013 : [questionnaires, manuels et rapport](https://anads.ansd.sn/index.php/catalog/55/related-materials)

## Licence

[MIT](LICENSE) : utilisation, modification et redistribution libres, en conservant la mention de l'auteur.
