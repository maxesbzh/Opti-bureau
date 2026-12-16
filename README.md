# Plan 3D — Optimisation du bureau

Plan 3D interactif pour une pièce de **4,00 m (long) × 2,40 m (large) × 2,60 m (haut)**, avec une
fenêtre de **1,20 m** à **rebords en biais** (`\______/`) : l'ouverture intérieure fait 1,50 m et se
raccorde au vitrage dans l'épaisseur du mur, et une **porte se trouve sur un des murs de 4 m**.

## Comment l'utiliser

Ouvrir `index.html` dans un navigateur (connexion internet requise pour charger Three.js depuis un CDN),
ou la version en ligne : https://maxesbzh.github.io/Opti-bureau/

- **Glisser** : pivoter la vue
- **Molette** : zoom
- **Clic droit** : déplacer
- **Glisser un meuble** (bureau, chaise, canapé, Billy) : le déplacer
- **Glisser la fenêtre** : la poser sur n'importe quel mur et la faire coulisser
  (15 cm de mur minimum de chaque côté, jamais sur la porte ; son dégagement suit)
- **Clic sur un meuble** : le sélectionner (empreinte surlignée)
- **R ou bouton ⟳ Pivoter** : pivoter le meuble sélectionné (ou en cours de glissement) de 90°
- **Suppr ou bouton 🗑 Supprimer** : retirer le meuble sélectionné de la pièce
  (« Réinitialiser le plan » remet tout, y compris les meubles supprimés)
- Boutons en bas : vue 3D / vue de dessus / vue fenêtre, réinitialiser le plan, rotation automatique, cotes

Le déplacement est contraint : les meubles restent dans la pièce et ne se chevauchent pas. La zone
jaune devant la fenêtre est **purement indicative** : ni elle ni la fenêtre ne bloquent les
meubles, et la fenêtre peut être posée librement sur n'importe quel mur (15 cm de mur minimum de
chaque côté, jamais sur la porte).

## Le mobilier

| Élément | Dimensions | Implentation |
|---|---|---|
| Bureau | 1,80 × 0,80 m | Contre le mur du fond (opposé à la fenêtre), face à la fenêtre |
| Canapé | 2,00 × 1,00 m | Le long du grand mur sans porte |
| Bibliothèque Billy (×1) | 0,80 × 0,28 m, H 2,02 m | Mur de 4 m, à côté de la porte |
| Porte coulissante | 0,83 m, battant glissant vers l'intérieur | Mur de 4 m ; 1 m dégagé bloqué à sa gauche |

## Pourquoi cet agencement

- **Bureau sur le mur du fond, face à la fenêtre** : la fenêtre et ses rebords restent totalement
  dégagés et ouvrables. Un couloir d'environ 1,60 m sépare le bureau de la fenêtre.
- **Canapé le long du grand mur sans porte**, face au mur de la porte : il ne bloque ni la porte,
  ni la fenêtre, ni le bureau. Son accoudoir s'arrête à 0,20 m de la zone du bureau.
- **Billy unique à côté de la porte** : accessible dès l'entrée, hors des axes de circulation,
  et son faible profondeur (0,28 m) ne grignote pas le passage (1,20 m restant devant elle).
- **Circulation** : couloir central d'environ 1,10 m entre le devant du canapé et la Billy/porte ;
  le battant coulissant impose 1 m dégagé à gauche de la porte (zone orange, bloquée).

## Hypothèse à valider

La porte coulissante est supposée **près du coin fenêtre** sur le mur de 4 m, son battant glissant
vers l'intérieur le long du mur : les 1 m à gauche de l'ouverture (zone orange) doivent rester libres.
Si elle est plus près du coin bureau ou s'ouvre vers l'extérieur, la Billy se décale simplement
le long du même mur — le reste du plan est inchangé.
