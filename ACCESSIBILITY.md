# Accessibilité

Cet écran météo est destiné à être affiché dans les stations et les véhicules de transport en commun. Il doit être lisible par le plus grand nombre, de loin et rapidement.

## Nos engagements

- **Grandes polices** : les tailles sont exprimées en unités `vh` et s'adaptent à la hauteur de l'écran pour une lecture à distance.
- **Peu d'informations** : seules les données essentielles sont affichées pour une lecture rapide.
- **Textes alternatifs** : chaque icône porte un attribut `alt`. L'icône météo reprend la description du temps, mise à jour automatiquement.
- **Messages d'erreur clairs** : en cas de problème un message compréhensible s'affiche à l'écran plutôt qu'une page vide.
- **Information doublée** : l'état du ciel est indiqué à la fois par une icône et par un texte.
- **Contraste élevé** : texte clair sur un fond en dégradé avec un thème de jour et un thème de nuit. Ratios vérifiés avec le Contrast Checker de WebAIM, du haut au bas du dégradé :
  - texte principal : de 5,3:1 à 7,2:1 le jour, de 13,8:1 à 15,4:1 la nuit
  - messages d'erreur : de 4,6:1 à 6,3:1 le jour, de 12,1:1 à 13,5:1 la nuit
  - texte secondaire (heure de mise à jour) : de 4,1:1 à 5,6:1 le jour, de 5,6:1 à 6,3:1 la nuit. Placé dans le bas de l'écran sur la partie la plus foncée du dégradé, il dépasse 4,5:1 à sa position réelle.

  Tous les textes s'affichent en grande taille sur un écran 1920×1080 et respectent le niveau AAA des WCAG pour les grands textes (4,5:1).

## Limites connues

- L'animation de l'icône du vent peut gêner les personnes sensibles aux mouvements en cas de tempête. Elle ne tient pas encore compte du réglage « réduire les animations » du système (`prefers-reduced-motion`).
- L'écran ne propose pas de restitution sonore pour les personnes aveugles ou malvoyantes.
- L'interface a été conçue pour des écrans horizontaux. D'autres formats n'ont pas été testés.

## Signaler un problème

Si vous rencontrez un obstacle à l'utilisation de cet écran, vous pouvez ouvrir une issue sur ce dépôt GitHub en décrivant le problème rencontré.