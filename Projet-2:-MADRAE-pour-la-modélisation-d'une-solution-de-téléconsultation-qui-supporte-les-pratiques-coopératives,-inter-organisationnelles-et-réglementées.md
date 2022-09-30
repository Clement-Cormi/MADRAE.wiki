TeleconsOpt est un système de téléconsultation qui s’intégrerait de manière optimale dans cette écologie d’artéfacts alignée, afin de soutenir les pratiques de téléconsultation coopératives et inter-organisationnelles rencontrées sur le terrain.

## Composants de TeleconsOpt :
* Planning_TeleconsOpt permet de fournir à GAM_SIH l’ensemble des informations nécessaires à l’enregistrement de la téléconsultation, pour ensuite permettre sa facturation par EcoFact_SIH (que nous ne détaillerons pas). Cette étape fait appel à du data work de la part d’une secrétaire du CH-T ;
* DPI_TeleconsOpt qui sert d’espace médical partagé pour l’échange des comptes-rendus et des prescriptions qui seraient produits directement dans DPI_SIH;
* Audio_Vid permet la mise en relation du médecin et de l’infirmière par l’intermédiaire d’un canal audio et vidéo, afin de répondre à la définition légale de la téléconsultation.

## Cabinet du médecin traitant :
* la mise à jour de DPI_TeleconsOpt permet l’envoi d’une notification au médecin traitant par l’intermédiaire de sa messagerie sécurisée (Messag_Secu). Pierre angulaire du parcours de soins coordonné et grand oublié du projet TeleconSys, cela permettrait de maintenir son niveau d’awareness  à propos de la prise en charge de son patient.

## Composants et rôle de l’EHPAD requérant :
* DPI_EHPAD permet de fournir à DPI_TeleconsOpt les données de santé nécessaires au déroulement de la consultation. Cette étape nécessite du data work réalisé par une infirmière de l’EHPAD ;
* Mail_EHPAD permet de recevoir une confirmation après la prise d’un rendez-vous.

## Composants et rôles du CH-T :
* la secrétaire de téléconsultation renseigne les informations du rendez-vous de Planning_TeleconsOpt dans GAM_SIH ;
* cette action permet de créer automatiquement (i) un couple d’identification NIP/NDA utilisé par DPI_SIH pour la téléconsultation ; et (ii) d’organiser la facturation avec EcoFact_SIH ;
* le médecin alimente dans sa pratique courante le dossier patient informatisé de l’hôpital (DPI_SIH). C’est une étape de data work ;
* TText est un composant traitement de texte qui utilise les informations de DPI_SIH pour fournir un compte rendu, qui sera ajouté par le médecin dans DPI_TeleconsOpt.

![image](https://user-images.githubusercontent.com/113722213/193258416-081ff7b8-d335-4e6b-a8a1-5a0d27e5740e.png)

