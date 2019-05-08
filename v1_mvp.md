## Step 0

### Génération du monde

Mise en place d’un monde simple: une série de noeud dont certain sont des villes.
Chaque ville possède au moins 2 fonctions de productions et pas plus de 4, et 3 fonctions de ressources et pas plus de 5. Avec au moins une fonction de production pouvant être entièrement activée avec les ressources disponible sur place. Ainsi qu’une bourse d’au moins 300 pieces, et au plus 700. Ainsi qu’un entretien d’au moins 4 pièces par cycle et au plus 20 pièces.
Chaque ville appartient à une corporation et chaque corporation possède au moins 3 villes et pas plus de 5. 
Chaque ville est au moins adjacente ( mais potentiellement avec quelques noeud entre ) avec deux autres villes, pas plus de 5. 
Il ne peut pas y avoir une distance plus grande entre deux ville adjacente que de 10 cases, avec un minimum de 3. 
La fonction de génération du monde doit permettre de définir le nombre de ville, avec un minimum de 9 villes. 

### Génération de cité

Les fonctions de productions sont definit de tel sorte que:
Une série de ressources (qui peuvent aussi être des produit manufacturé ) soient nécessaire
Une série de produit sont produit (haha) 
Une durée de transformation en cycle doit être fournis.


Les fonctions de ressources sont plus simple et ne demande: 
Un nombre de ressources produite
Un nombre de cycle pour les produire.

Dans les deux cas, les objets produit sont ajoutés au stock de la ville.
Les fonction de production ne peuvent pas être activé plus d’une fois (par exemple, j’ai 10 bois et une fonction de production 3 bois => 1 meuble (5 cycles), ne sera activé qu’une fois, puis quand terminé pourra à nouveau être activée ). 

Dès que les conditions suffisante sont remplie pour démarrer une production, celle ci démarre. 
Dès le démarrage de la production, toute les ressources nécessaire sont retiré du stock.
Une fois la production terminée, les produits sont ajouté au stock. 


### Caravane

On doit être capable de créer une “caravane”. Pour le moment elle vas être très simple. Elle part d’une ville vers une autre, vendant une marchandise unique et revient. 

À son départ, on retire les dites ressources du stock. 
Chaque cycle la fait avancer d’un noeud. 
Une fois arrivé à bon port, les ressources sont ajouter au stock de la destination. On débite le prix des marchandises.
La caravane revient, plus rapidement ( elle est vide ) chaque cycle fait avancer de deux noeud. 
Une fois la caravane revenue, la ville est crédité de la somme.

Le déclenchement d’une caravane d’une ville A vers B suit un processus en plusieurs étapes: 
A créé une caravane pour une quantité de ressource 
B répond un tarif sous 20 cycles: 
Le tarif proposé est d’au moins 1 piece / unité et le total représente moins de 20% du trésor de la ville. 
Si la ressource est déjà en stock ( avec plus de 50 unitées ), alors la limite sera de 10% du trésor de la ville. 
Si la ressource est utile pour une fonction de production inutilisé depuis plus de 10 cycles, alors la limite est 40%.
Si aucun joueur ne suit la corporation, le montant est aléatoire, mais toujours dans les limites indiqués.
A reçoit la réponse et décide si oui ou non la caravane doit partir. 
A rejete l’offre et la caravane est détruite. (aucun changement de stock ni d’argent, of course)
A accepte l’offre et la caravane part. 


### Cycle

La durée d’un cycle variera probablement … mais pour le moment on vas le fixer à 5 secondes.
Ce qui veut dire que la mise à jour complète du système (passage d’un cycle à l’autre) doit se faire en moins de 5 secondes. (Ce qui peut être relou)

Idéalement, il faudrait pouvoir repousser la mise à jour au plus tard possible … mais cela risque d'être compliqué ( à cause des dépendances du commerce, ou pas ).

### Vie et mort

Une cité meurt si elle n’a plus d’argent. 
Une corporation perd si elle n’à plus 3 cité. Si c’est le cas, les corporation adjacente recuperer les villes. En cas d'égalité, le nombre de produit disponible en stock dans les villes adjacente défera le Tie.
Une cité “morte” devient un noeud simple. 

Une cité peux transformé 100 résultat de production en soit: 

Une fonction de ressource supplémentaire ( 7 maximum ); ajoute 3 pièces à l’entretien
Une fonction de production supplémentaire ( 7 maximum ); ajoute 4 pièces à l’entretien
Une réduction de l'entretien de 2 Pièces ( minimum 1 pièce ) 
Une bourse de 50 pièces. 

Si une ville possède plus de 500 ressources, alors la corporation peut choisir:

Créer une nouvelle ville:
Dois au moins avoir 3 cases de distance avec toute autre villes
La ville doit être adjacente aux autres de cette corporation	
Racheter une ville à une autre corporation:
La ville doit être adjacente aux autres de cette corporation
Attention: une corporation peut être détruite de cette façon. 

Dans tous les cas, les produits doivent être en stock et seront retiré du stock une fois le choix effectué. 
Interaction utilisateur
Lorsqu'un utilisateur rejoint le monde, il doit choisir une corporation. Idéalement, deux utilisateur ne devrait pas être capable de choisir une même corporation ;)
Il doit être possible de générer de nouveaux mondes et de lister toute les corporations ainsi que le nombre de ville qu’elles possèdent. Éventuellement il doit être possible de détruire des mondes.

### Un utilisateur peut:

Savoir quels sont les villes de sa corporation
Savoir quels sont les fonctions de production et de ressources de ces villes
Savoir quels sont les stocks de ces villes. 
Savoir quels sont les autres villes
Savoir quels sont les fonctions de productions et de ressources des autres villes (mais n’as pas accès au stock ) 
Il peut créer une caravane si:
La ressource qu’il cherche à vendre est utile à la ville ciblé
La cité fait une proposition de tarif ( sous 20 cycles ) : 
Le total représente moins de 20% du trésor de la ville et au minimum 5%. 
Si la ressource est déjà en stock ( avec plus de 50 unitées ), alors la limite sera de 10% du trésor de la ville et au minimum 1%. 
Si la ressource est utile pour une fonction de production inutilisé depuis plus de 10 cycles, alors la limite est 40% et au moins 15%.
Le revenu est réduit de 1 pièces par 4 cases de distance. (aller retour)
Il peut contrôler l’avancement des caravanes de sa corporation.
Il peut contrôler qu’aucune demande de caravane ne soit en attente. 
Si une proposition caravane est en attente, il doit renvoyer un tarif selon les règles.
Si une ville possède plus de 100 ressources produite; il peut alors choisir de faire évoluer la ville. 
Une fonction de ressource supplémentaire ( 7 maximum ); ajoute 3 pièces à l’entretien
Une fonction de production supplémentaire ( 7 maximum ); ajoute 4 pièces à l’entretien
Une réduction de l'entretien de 2 Pièces ( minimum 1 pièce ) 
Une bourse de 50 pièces. 
Si une ville possède plus de 500 ressources, alors il peut choisir:
Créer une nouvelle ville:
Dois au moins avoir 3 cases de distance avec toute autre villes. 
La ville doit être adjacente aux autres de cette corporation	
Racheter une ville à une autre corporation:
La ville doit être adjacente aux autres de cette corporation
Attention: une corporation peut être détruite de cette façon. 

 



