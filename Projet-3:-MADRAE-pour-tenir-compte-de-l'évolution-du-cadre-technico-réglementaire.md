Pour tenir compte de l’évolution du cadre technico-réglementaire (et notamment l'utilisation du DMP), nous proposons donc les ajustements suivants de l’écologie d’artéfact alignée utilisant TeleconsOpt (projet 2) : 

## Composants de TeleconsOpt :
* DPI_TeleconsOpt est remplacé par le DMP (composant de Mon Espace Santé) :
la Doctrine technique du numérique en santé pose que la e-santé doit reposer sur les plateformes numériques nationales existantes comme Mon Espace Santé. Lancé le 31 janvier 2022, il propose une nouvelle version du Dossier Médical Partagé (DMP) « pour le partage des données de santé entre professionnels d’une part, et entre le patient et les professionnels qui le prennent en charge d’autre part » (Ministère des Solidarités et de la Santé, 2021). Il contient notamment les informations relatives aux traitements pris ou reçus par un patient, ses résultats d’examens, ses antécédents médicaux, etc.
La Doctrine pose également le Cadre d’Interopérabilité des Systèmes d’Information de Santé (CI-SIS). Depuis le premier trimestre 2022, tous les logiciels doivent pouvoir verser leurs informations de manière automatisée dans le DMP . C’est à cette condition que l’État espère pouvoir répondre à l’échec de la première version du DMP, qui nécessitait qu’un professionnel de santé enregistre deux fois les informations relatives à un patient : dans son DPI et dans le DMP. Avec cette nouvelle version, en renseignant les informations dans son DPI elles viennent automatiquement alimenter le DMP.
Pour répondre aux exigences du cadre technico-réglementaire français, nous utilisons donc Mon Espace Santé et le DMP comme espace médical partagé pour la réalisation d’une téléconsultation. 

## Cabinet du médecin traitant :
* la mise à jour du DMP permet une mise à jour automatique du dossier patient informatisé du médecin traitant (DPI_MT) ; 
* nous maintenons l’envoi d’un mail ou d’une notification pour maintenir son niveau d’awareness  (Messagerie_Secu).

## Composants et rôles de l’EHPAD requérant :
* les infirmières alimentent dans leur pratique courante le dossier patient informatisé de l’EHPAD (DPI_EHPAD). C’est une étape de data work ;
* DPI_EHPAD fourni automatiquement au DMP, les données de santé nécessaires au déroulement de la consultation.

## Composants et rôles du CH-T :
* le médecin alimente dans sa pratique courante le dossier patient informatisé de l’hôpital (DPI_SIH). C’est une étape de data work ;
* le DMP est automatiquement alimenté avec les données provenant de DPI_SIH.

![image](https://user-images.githubusercontent.com/113722213/193259008-e6d398a1-1b41-4f94-872c-72d0472da454.png)

