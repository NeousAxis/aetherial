# La grille de valorisation de la donnée : proposition de base

> **Statut : PROPOSITION.** Cette grille est un point de départ inventé pour amorcer la discussion. Elle est soumise à la DAO, qui la débat, la vote et l'ajuste. Rien n'est figé : c'est précisément l'objet de la gouvernance collective.

> **Note :** cette grille valorise la **donnée qui est vendue**. Elle est distincte de la **grille de burn** (le nombre de tokens brûlables selon la taille de la communauté), qui est à créer avec la communauté. Voir [tokenomics.md](tokenomics.md).

---

## Le principe

La valeur d'une contribution de donnée reflète la **résonance** qu'elle porte : combien elle « met en vie » la matière commune. Une œuvre porte plus de résonance qu'un clic. Une contribution scientifique porte plus qu'une donnée sociale.

La grille propose donc :

```
valeur = valeur_de_base  ×  multiplicateur_qualité  ×  multiplicateur_rareté
         ×  multiplicateur_consentement  ×  facteur_demande
```

Chaque composant est **voté par la DAO**. Les valeurs ci-dessous sont des propositions de départ.

---

## 1. Les catégories de contribution et leur valeur de base

| Catégorie | Exemples | Valeur de base (PR) | Logique |
|---|---|---:|---|
| **Données d'usage passif** | clics, navigation, comportement | **1** | Faible valeur unitaire, grand volume |
| **Données sociales / relationnelles** | connexions, interactions | **5** | Valeur moyenne |
| **Données contextuelles** | localisation, environnement | **10** | Valeur moyenne, sensible à la vie privée |
| **Créations techniques** | code, logiciels, outils | **50** | Valeur élevée |
| **Créations scientifiques / philosophiques** | recherches, théories, savoirs | **100** | Valeur élevée |
| **Créations artistiques** | art, musique, écriture, image | **100** | Valeur élevée |

*PR = « point de résonance », unité neutre que la DAO utilise pour valoriser les contributions.*

**Note importante : données d'identité vs données de contribution :** la donnée utilisée pour l'**enregistrement** (l'identité) **n'est pas une contribution vendue**. Elle sert uniquement à prouver « un humain unique, non déjà enrôlé » et à accorder le token de vote. Seules les données de **contribution** (celles du tableau) sont valorisées et vendues. Cette distinction est un garde-fou éthique majeur.

---

## 2. Les multiplicateurs

### Multiplicateur de qualité (×1 à ×5)
Reflette la qualité et l'unicité de la contribution.
- ×1 : contribution standard.
- ×2 : contribution soignée, vérifiée.
- ×3 : contribution originale de bonne qualité.
- ×4 : contribution remarquable.
- ×5 : contribution exceptionnelle.

### Multiplicateur de rareté (×1 à ×3)
Reflette la rareté / l'unicité.
- ×1 : commune, abondante.
- ×2 : peu commune.
- ×3 : rare ou unique.

### Multiplicateur de consentement (×1 à ×2)
Reflette l'étendue du consentement explicite.
- ×1 : consentement standard (usage pour l'entraînement IA).
- ×2 : consentement étendu (usage large, revente multiple).

### Facteur de demande (×0.5 à ×3)
Reflette la demande du marché (pilote par la DAO, pas par le marché seul).
- ×0.5 : faible demande.
- ×1 : demande standard.
- ×3 : forte demande.

---

## 3. Exemple de calcul

> Une illustration originale, de qualité élevée, rare, avec consentement étendu, en forte demande :

```
valeur = 100 (base artistique)
       × 4  (qualité remarquable)
       × 3  (rareté unique)
       × 2  (consentement étendu)
       × 3  (forte demande)
       = 7 200 PR
```

> Un clic standard, qualité standard, commune, consentement standard, demande standard :

```
valeur = 1 × 1 × 1 × 1 × 1 = 1 PR
```

---

## 4. Le mécanisme de décision DAO

La DAO détient le pouvoir sur la grille :

1. **Vote des valeurs de base** : les catégories et leurs valeurs initiales.
2. **Vote des multiplicateurs** : les plages et les règles.
3. **Ajustement par retour du marché** : la DAO observe les ventes réelles et ajuste la grille.
4. **Proposition de nouvelles catégories** : de nouveaux types de contribution peuvent être ajoutés.
5. **Transparence totale** : chaque décision est publique et on-chain.

**Garde-fou :** la grille ne peut pas être capturée par un acteur unique. Tout changement passe par un vote DAO, avec un quorum et un délai de réflexion (pour éviter les décisions impulsionnelles).

---

## 5. Ce qui reste à trancher (honnêtement)

Cette grille est une **esquisse**. Plusieurs questions ouvertes :

1. **Comment la donnée valorisée se traduit-elle dans la valeur créée par le burn ?** (Le lien entre la vente de la donnée et le burn.)
2. **Comment vérifier la « qualité » et la « rareté »** sans centralisation ni surveillance ? (Piste : preuve à divulgation nulle + évaluation par les pairs.)
3. **Le facteur de demande est-il piloté par la DAO ou par le marché ?** (Tension entre transparence et réalité du marché.)
4. **La grille doit-elle être mondiale** (mêmes valeurs partout) ou **locale** (ajustée par région) ?
5. **Comment empêcher la pollution de la grille** (fausses contributions pour multiplier les PR) ? (Piste : preuve d'unicité + réputation.)

---

*Cette grille est une proposition. Sa valeur finale est celle que la DAO lui donnera.*