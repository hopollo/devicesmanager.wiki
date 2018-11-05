## Scripts API
Avec Devices Manager, il est possible de créer son propre script d'instructions de mouvements de données à appliquer aux autres appareils du meme type.

**Remarque : L'ajout/suppression de dossiers multiples est uniquement possible par écriture de script.**

### References **(Important : Attention aux majuscules et espaces)**

Mise en place d'une destination : \
  `= Destination\dans\vos\appareils`

Ajouts fichier(s) ou dossier(s) : \
  `+ C:\Chemin\des\fichiers\fichier.txt` ou `+ C:\Chemin\des\dossiers\a\ajouter`

Suppressions fichier(s) ou dossier(s) : \
  `- Source\des\fichiers\ciblés\aSupprimer.img` ou `- \Source\des\dossiers\a\supprimer\`

Suppressions fichier(s) ou dossier(s) : \
  `* C:\Chemin\de\destination\de\la\collecte\multiple`

### Exemple complet :

  `= \Destination\dans\mes\liseuses`\
  `- fichier_1_Deja_Present.txt`\
  `- \Destination\dans\mes\liseuses\fichier_2_Deja_Present.txt`\
  `+ C:\Chemin\des\fichiers\fichier_3.txt`\
  `+ C:\Chemin\des\fichiers\fichier_4.txt`\
  `+ C:\Chemin\du\dossier_1`\
  `= \Autre\Destination\dans\mes\liseuses`\
  `+ C:\Chemin\des\fichiers\photo_1.img`
  `= \Destination\dans\mes\liseuses`\
  `* C:\Chemin\du\dossier\collecté\depuis\liseuses\vers\PC\