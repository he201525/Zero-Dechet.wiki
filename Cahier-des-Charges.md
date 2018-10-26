# # Projet Java : Zéro Déchet
# # Cahier des Charges 
					
Zita Almásy de Zsadány - Aymeric Ponjee - Sébastien Raemdonck
 26 Octobre 2018
			
					
**1 Cahier des Charges**
					
**1.1 Contexte**
					
Notre projet consisterait à créer un programme qui serait destiné à toute personne souhaitant vivre une vie plus respectueuse de notre planète. Ce serait une application utilitaire permettant de donner des objectifs pour atteindre le “zéro déchet”. Celle-ci prendrait la forme d’un jeu pour que cela est un aspect plus ludique et stimulant. 


					
**1.2 Échéance et délivrables**
	
- 26 octobre 2018, 18h00 : Composition du groupe, Cahier des Charges et URL repository Github avec page wiki à jour. 
- 9 novembre 2018, 18h00 : Rendre le diagramme UML
- 16 novembre 2018, 18h00 : Remise d’une classe par étudiant 
- TP du 30 novembre 2018, 18h00 : Démo de l’interface console 
- 21 décembre 2018, 16h00 : Echéance finale

- Cahier des Charges : format pdf, nom ProjetJavaZeroDechet.pdf.
- Rapport : format pdf, réalisé en Latex, nom ProjetJavaZeroDechet.pdf.
- Code : Format zip, nom ProjetJavaZeroDechet.zip, répertoire contenant les fichiers nécessaires pour le projet.
					
**1.3 Fonctionnement**
					
Ce programme permet d’adopter un mode de vie plus respectueux de notre planète sous forme d’un jeu composé de level. Les levels se composeront de plusieurs missions à effectuer. Chaque mission vaut un certain nombre d’XP. Pour passer au level supérieur le joueur devra atteindre le nombre d’XP demandé celui-ci étant différent à chaque level. Nous allons créer une DB pour créer le profil de l’utilisateur , pour enregistrer toutes les missions ainsi que pour stocker le nombre d’XP gagner par l’utilisateur.

_Level 1 : _
_Mission 1 : Prendre tes propres sac réutilisable quand tu vas faire tes courses._
_Mission 2 : Prendre le vélos pour tes petits trajets du quotidien (pas de voiture)._
_Mission 3 : Ramasser 5 canettes._

Message de conscientisation sur le bienfait de la mission accomplie avec succès.
ex: “_Bravo ces 5 canettes seraient encore resté par terre pendant 200 ans si tu n’avais pas été là._“ 

Message de félicitation ainsi qu’une récompense après chaque level accomplis avec briot !
ex: “_Félicitation, te voilà au niveau suivant ! Tu as débloqué la médaille du respect de la nature _“ 

En console : 					
La réponse du client devra être donnée en appuyant sur la touche (1, 2 ou 3) pour determiner quelle(s) mission(s) l’utilistateur à réussi. Il peut également choisir de faire une autre mission (0).
Les levels apparaitront un à un. Pour chaque level il y aura 3 missions différentes à accomplir.

				
**1.4 Amélioration**
					
Le programme fonctionne de manière strictement identique à sa description dans le cahier des charges.
Il peut néanmoins être amélioré grâce à ľinsertion d’un joker tout les levels qui permettra d’échanger une des missions qui lui semble irréalisable.			
Ce programme pourrait mettre en compétition deux personnes et le premier ayant terminé tous les levels gagnerait. Cela pourrait être partagé sur les réseaux sociaux et inciter plus de personne à se lancer dans le zéro déchet.
