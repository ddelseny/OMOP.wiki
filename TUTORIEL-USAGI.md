1.	Téléchargement du vocabulaire 

•	Créer un compte sur le site Athena :
https://athena.ohdsi.org/auth/register
•	Dans la section Download du site Athena : Se loguer et sélectionner les vocabulaires de destination à télécharger en fonction de vos besoins. Ex. : Loinc, Specimen Type, etc.



 

•	Cliquer sur Download vocabularies 
 
Nommer le fichier et s’assurer que la version du CDM est bien 5.x 
Sélectionner ou non la case de notification pour être informé par email de mises à jour des vocabulaires sélectionnés puis cliquer sur Download.

 

Un lien pour télécharger le fichier *.zip contenant le vocabulaire est envoyé par email 

Copier et dé-zipper ce fichier sous le chemin de votre choix.
Exemple de chemin :
C:\Athena

  

2.	Installation de USAGI

•	Pré requis : java 1.8 ou plus 
Pour vérifier la version de java aller sous C://Programmes (x86)
a.	Sous https://www.java.com/fr/download/manual.jsp 
Choisir la version en ligne
b.	 

•	Dans la section Assets de la page https://github.com/OHDSI/Usagi/releases

 

Télécharger Usagi_v*.jar et copier ce fichier sous le chemin de votre choix dans un répertoire que vous devez créer, nommé Usagi. Exemple de chemin : C:\Usagi

•	Pour lancer USAGI vous pouvez directement cliquer sur le fichier Usagi_v*.jar

 

Entrez votre nom et cliquez sur remember me.
Import du vocabulaire sous USAGI

Cliquez sur Help >> Rebuild index
 
Cliquez sur Pick folder et sélectionnez le chemin vers les vocabulaires importés :

 

Utilisez le bouton  pour remonter dans l’arborescence : 
 

Cliquez sur Select folder et cliquez sur Build index

 

La construction de l’index prend plusieurs minutes…
 
Une fois l’index construit vous devez relancer Usagi

 
Préparation des données à mapper

Dans un fichier Excel, organisez les données de la façon suivante :
-	Une colonne pour les libellés en français que l’on cherche à mapper
-	Une colonne pour la traduction de ces libellés (utiliser deepl ou google translate)
-	Une colonne pour les fréquences

Exemple de fichier Excel pour l’import :
 

Import du fichier sous USAGI

