# Une même donnée, plusieurs interprétations : les émissions de CO₂ par pays

**Données** : [Our World in Data – CO₂ emissions](https://github.com/owid/co2-data) · **Outil** : R (ggplot2) · **Référentiel** : [GoldenViz](https://goldenviz.org/fr/)

> **Problématique** : quels pays contribuent le plus aux émissions de CO₂, et comment notre interprétation change-t-elle selon les indicateurs et les représentations utilisés ?

**Données utilisées** : émissions annuelles de CO₂ (`co2`), émissions par habitant (`co2_per_capita`) et part du cumul mondial depuis 1750 (`share_global_cumulative_co2`), pour l'année 2025. Les agrégats (« World », « Europe »…) ont été retirés pour ne garder que les pays.

---

## 1. Deux visualisations, deux conclusions opposées

Ces deux graphiques sont **volontairement mal construits**. Ils utilisent le même fichier et la même année.

### A. Émissions totales

![Visualisation naïve A](figures/image1.png)

→ Conclusion suggérée : **« la Chine est le problème »**.

### B. Émissions par habitant

![Visualisation naïve B](figures/image2.png)

→ Conclusion suggérée : **« les vrais pollueurs sont les pays du Golfe »**. La Chine n'apparaît même pas.

**Pourquoi ces graphiques trompent :**
- **Un seul indicateur** : le total favorise les pays très peuplés, le « par habitant » favorise les petits pays pétroliers (le Qatar compte environ 3 millions d'habitants).
- **Axe tronqué** : en B, le Qatar paraît environ 6 fois plus émetteur qu'Oman, alors que le rapport réel est inférieur à 2.
- **Titres orientés**, **aucune unité**, **couleurs arc-en-ciel** sans signification, **ordre alphabétique** et **aucune source**.

---

## 2. L'effet de la période et de l'échelle

![Pièges d'échelle et de période](figures/image3.png)

- **Période (a vs b)** : sur 10 ans avec un axe tronqué, les émissions françaises semblent « s'effondrer ». Sur 175 ans avec un axe qui part de zéro, on voit une baisse réelle (−53 % depuis 1973), mais lente et ancienne.
- **Échelle (c vs d)** : l'échelle linéaire montre des **volumes** (la Chine domine). L'échelle logarithmique montre des **taux de croissance** (l'Inde progresse vite, la Chine ralentit). Les deux sont justes, mais ne répondent pas à la même question.

---

## 3. Limites et risques d'interprétation

- **Territoire ou consommation** : les données comptent le CO₂ émis sur le territoire. Si l'on compte ce qu'un pays importe, la France passe à +53 % et la Chine à −12 %.
- **Annuel ou cumulé** : la Chine émet le plus aujourd'hui, mais les États-Unis restent premiers en cumul historique (23 % contre 16 %).
- **Découpage en pays** : prise comme un bloc, l'Union européenne pèse autant que la Chine dans le cumul historique, mais elle disparaît des classements quand on la découpe en 27 pays.
- **Périmètre** : la déforestation et les autres gaz à effet de serre (méthane…) ne sont pas inclus.
- **Incertitude** : les valeurs 2025 sont des estimations provisoires, et les données ne donnent pas de marge d'erreur.

---

## 4. Version améliorée

### Trois indicateurs, les mêmes pays

![Version améliorée : trois indicateurs](figures/image4.png)

La Chine est le 1er émetteur annuel, mais seulement 4ᵉ par habitant. Les États-Unis sont 1ers en cumul historique. L'Inde, 3ᵉ émetteur mondial, reste sous la moyenne mondiale par habitant (2,2 t contre 4,7 t).

### Évolution par habitant depuis 1950

![Version améliorée : trajectoires](figures/image5.png)

Les pays industrialisés baissent depuis les années 1970-2000. La Chine a dépassé la moyenne mondiale vers 2005 et dépasse aujourd'hui l'Allemagne et le Japon.

### Les règles GoldenViz appliquées

| Règle | Ce que j'ai fait | Pourquoi |
|---|---|---|
| **1. Titre clair** | Titre neutre sous forme de question, avec un sous-titre explicatif | Un titre orienté impose une conclusion avant que le lecteur regarde les données |
| **3. Unités et échelle** | Unité indiquée sur chaque panneau, année et source en note | Sans unité, un chiffre ne peut ni être compris ni être comparé |
| **5. Annotations** | Moyenne mondiale en pointillés et phrases qui guident la lecture | Elles montrent tout de suite le message principal |
| **8. Couleurs accessibles** | Palette lisible par les personnes daltoniennes, nom du pays toujours écrit | La couleur n'est jamais le seul moyen d'identifier un pays |
| **9. Étiquetage direct** | Valeurs écrites au bout des barres et des courbes, sans légende | On lit l'information sans faire d'aller-retour avec une légende |
| **12. Barres triées** | Barres classées de la plus grande à la plus petite | On voit le classement d'un coup d'œil, et c'est lui qui change selon l'indicateur |
| **17. Échelle appropriée** | Tous les axes partent de zéro, même échelle pour les 8 petits graphiques | Cela corrige l'axe tronqué, le défaut le plus trompeur des versions naïves |
| **24. Couleurs cohérentes** | Chaque pays garde la même couleur dans toutes les figures | On suit un pays d'un graphique à l'autre sans effort |

---

## 5. Conclusion

Il n'y a pas **un** plus gros émetteur de CO₂ : la réponse dépend de l'indicateur choisi.
- En **total**, c'est la Chine.
- **Par habitant**, ce sont les pays du Golfe et les États-Unis.
- En **cumul historique**, ce sont les États-Unis.

Les graphiques naïfs ne mentent pas sur les chiffres : ils trompent par leurs **choix de présentation**. Une bonne visualisation doit annoncer son indicateur, garder des échelles honnêtes et, quand la question est ouverte, montrer plusieurs points de vue.

*Source : Our World in Data, d'après le Global Carbon Project.*
