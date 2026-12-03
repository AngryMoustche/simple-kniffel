# Cahier des charges
### Éléments visuels:
- Interface permettant a plusieurs joueurs de visualiser leur score et le déroulement de la partie en un clin d’œil
- Popups:
  - contenant des descriptions pour les différentes catégories de score
  - Annonce de la fin du jeux
  - Annonce du gagnant 
    
- Menu pour paramétrer la partie:
  - Nom des joueurs: Ordre ajustable.
  - Contenant une section règles du jeux

 - Vérifications message d’erreur (Paramétrables)
     - pour les cases déjà remplies (si une case a été remplie dans un tour précédant)
     - pour les oublis de joueurs (si un joueur n'a pas joué ce tour)
         - tout le joueurs doivent avoir le même nombre de catégories remplies a la fin d'un tour sinon il y a un msg d'érreur
      
  - Décoration:
    - il y a un petit délai entre la fin de la partie et le calcul du score
    - pareil pour entre le score haut, le score bonus t le score bas. 

### Éléments de calcul:
- Calcul des scores:
  - Score fixe: Pour le catégories qui donnent un score identique pour toutes les combinaisons de dé valides il n'est pas nécessaire d'entrer le score
  - Score variable: Pour les scores qui dépendent de la somme des faces de dés il est nécessaire d'entrer le score avec un pavé numérique. 
  (On pourra ici vérifier que le score est plausible, c'est a dire dans les limites théoriques de la catégorie et supérieur a 0)
  - Score nul: Barrer une catégorie. Si le score est 0 la catégorie doit êttre barré
- Calcul du gagnant:
  - calcul de la catégorie haute
  - Vérifier l'obtention du bonus
  - Calcul de la catégorie basse
  - Calcul du score final et du gagnant

### Stretch Goal:
- Suggestions de score: Présenter au joueur les différentes catégories dans les quelles il peur inscrire son score aprés qu'il ait indiqué les faces des dés lancée.
- Support pour plusieurs langues: Français, Allemand, Anglais.
- Enregistrer les parties pour pouvoir avoir un score sur la durée
