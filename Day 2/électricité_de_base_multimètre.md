# Leçon 1 – Les bases de l'électricité et l'utilisation du multimètre

## Objectifs pédagogiques

À la fin de cette leçon, vous serez capable de :

- Comprendre les grandeurs électriques fondamentales.
- Appliquer la loi d'Ohm.
- Identifier les différentes fonctions d'un multimètre.
- Mesurer la tension d'une batterie automobile.
- Mesurer une résistance électrique.
- Vérifier la continuité d'un câble et d'un fusible.

---

## 1. Théorie : Volt, Ampère et Ohm

Il existe trois grandeurs électriques fondamentales.

### 1.1 La tension – Volt (V)

La tension représente la différence de potentiel électrique entre deux points d'un circuit.

Elle permet au courant électrique de circuler.

Exemple :
- Une batterie automobile possède généralement une tension nominale de 12 V.
- Une installation domestique au Maroc utilise généralement une tension de 230 V.

### 1.2 L'intensité – Ampère (A)

L'intensité représente la quantité de courant électrique qui traverse un circuit pendant un certain temps.

Exemple :
- Un petit circuit électronique peut consommer 0,5 A.
- Un moteur électrique peut consommer plusieurs ampères.

### 1.3 La résistance – Ohm (Ω)

La résistance représente l'opposition au passage du courant électrique.

Plus la résistance augmente, plus le courant diminue, si la tension reste constante.

Exemple : une résistance de 6 Ω.

### 1.4 La loi d'Ohm

La loi d'Ohm établit la relation entre la tension, l'intensité et la résistance.

**Formule principale :**

`V = R × I`

Les trois formules à connaître :

- Tension : `V = R × I`
- Intensité : `I = V / R`
- Résistance : `R = V / I`

**Exemple pratique :**

On possède :
- Tension : 12 V
- Résistance : 6 Ω

Calcul :

`I = 12 / 6`

**Résultat : I = 2 A**

Le courant qui traverse cette résistance est de 2 ampères.

---

## 2. Le multimètre : présentation et branchement

Le multimètre est un appareil indispensable pour mesurer et diagnostiquer les circuits électriques.

Il permet notamment de mesurer :
- La tension (V).
- La résistance (Ω).
- L'intensité (A).
- La continuité électrique.

### 2.1 Les bornes du multimètre

| Borne | Fonction |
|---|---|
| COM | Entrée du fil noir |
| VΩ | Entrée du fil rouge pour mesurer tension et résistance |
| A ou 10A | Entrée du fil rouge pour certaines mesures de courant |

### 2.2 Les principaux modes

| Mode | Fonction | Application |
|---|---|---|
| DC V | Tension continue | Batterie automobile |
| AC V | Tension alternative | Réseau électrique |
| Ω | Résistance | Résistance électrique |
| Continuité (bip) | Vérification de continuité | Fil électrique et fusible |
| A | Intensité | Consommation électrique |

### 2.3 Branchement des cordons

- Fil noir : toujours sur COM.
- Fil rouge : sur VΩ pour les mesures de tension, résistance et continuité.
- Pour mesurer le courant, utiliser l'entrée A ou 10A adaptée à la valeur attendue.

**Attention :** ne jamais mesurer une tension avec le multimètre réglé sur Ω ou continuité. Pour mesurer une résistance ou vérifier la continuité, le circuit doit être hors tension.

---

## 3. Diagnostic d'une batterie automobile

La batterie automobile fournit généralement une tension nominale de 12 V.

Elle alimente les équipements électriques du véhicule et fournit l'énergie nécessaire au démarrage.

### 3.1 Matériel nécessaire

- Un multimètre numérique.
- Une batterie automobile de 12 V.

### 3.2 Procédure de mesure

1. Arrêter le moteur.
2. Couper les consommateurs électriques.
3. Régler le multimètre sur DC V.
4. Brancher le fil noir sur COM.
5. Brancher le fil rouge sur VΩ.
6. Placer la pointe rouge sur la borne positive (+).
7. Placer la pointe noire sur la borne négative (-).
8. Lire la tension affichée.

### 3.3 Interprétation des résultats

Valeurs indicatives pour une batterie plomb-acide conventionnelle après repos :

| Tension mesurée | État approximatif |
|---|---|
| 12,6 à 12,8 V | Batterie bien chargée |
| 12,4 à 12,5 V | Batterie partiellement chargée |
| 12,2 à 12,3 V | Batterie faiblement chargée |
| Moins de 12,2 V | Batterie déchargée ou très faible |

Ces valeurs ne permettent pas, à elles seules, de déterminer l'état de santé réel de la batterie. Un test de capacité ou de démarrage peut être nécessaire.

### 3.4 Précautions de sécurité

Pour mesurer la tension moteur tournant :

- Travailler uniquement à l'extérieur ou dans un espace correctement ventilé.
- Ne jamais faire tourner un moteur thermique dans un garage fermé.
- Éviter les pièces mobiles et les courroies.
- Éviter tout contact entre les bornes de la batterie.

**Danger :** les gaz d'échappement contiennent du monoxyde de carbone, un gaz toxique et potentiellement mortel.

---

## 4. Mesurer une résistance électrique

La résistance électrique s'oppose au passage du courant.

Le multimètre permet de vérifier sa valeur réelle et de la comparer à la valeur théorique.

### 4.1 Procédure de mesure

1. Couper l'alimentation du circuit.
2. Débrancher la résistance ou isoler au moins une de ses bornes.
3. Brancher le fil noir sur COM.
4. Brancher le fil rouge sur VΩ.
5. Régler le multimètre sur Ω.
6. Placer les pointes de touche sur les deux bornes de la résistance.
7. Lire la valeur affichée.

### 4.2 Exemple

Une résistance possède une valeur nominale de 1 000 Ω.

Si le multimètre affiche 995 Ω, la valeur est proche de la valeur nominale.

Il faut également tenir compte de la tolérance indiquée par le fabricant.

### 4.3 Code couleur des résistances

| Couleur | Chiffre |
|---|---:|
| Noir | 0 |
| Marron | 1 |
| Rouge | 2 |
| Orange | 3 |
| Jaune | 4 |
| Vert | 5 |
| Bleu | 6 |
| Violet | 7 |
| Gris | 8 |
| Blanc | 9 |

**Exemple : marron – noir – rouge – or**

- Marron : 1
- Noir : 0
- Rouge : multiplicateur ×100
- Or : tolérance ±5 %

Calcul :

`10 × 100 = 1 000 Ω`

Résultat : **1 kΩ ±5 %**

---

## 5. Tester la continuité d'un fil et d'un fusible

Le test de continuité permet de vérifier si une liaison électrique est interrompue ou fonctionnelle.

Le multimètre émet généralement un signal sonore lorsqu'il détecte une faible résistance entre les deux pointes.

### 5.1 Tester un fil électrique

Procédure :

1. Débrancher le fil de toute alimentation.
2. Isoler ses deux extrémités.
3. Régler le multimètre sur le mode continuité.
4. Placer une pointe de touche sur chaque extrémité.
5. Vérifier le résultat.

Interprétation :

| Résultat | Signification |
|---|---|
| Bip et faible résistance | Fil conducteur |
| Pas de bip et OL | Fil probablement coupé |

### 5.2 Tester un fusible automobile

Procédure :

1. Couper le contact du véhicule.
2. Retirer le fusible.
3. Régler le multimètre sur continuité.
4. Placer une pointe sur chaque borne du fusible.
5. Vérifier le résultat.

Interprétation :

| Résultat | Signification |
|---|---|
| Bip | Fusible passant |
| Pas de bip et OL | Fusible probablement coupé |

**Important :** retirer le fusible avant le test et ne jamais effectuer un test de continuité sur un circuit alimenté.

---

## 6. Exercices pratiques

Réaliser les manipulations suivantes avec un multimètre.

### Exercice 1 : Mesure de tension

Mesurer la tension d'une batterie automobile de 12 V.

Questions :
1. Quelle est la tension affichée ?
2. La batterie est-elle suffisamment chargée ?
3. Quelle est la fonction du mode DC V ?

### Exercice 2 : Loi d'Ohm

Un circuit possède les caractéristiques suivantes :

- Tension : 12 V
- Résistance : 6 Ω

Questions :
1. Calculer l'intensité.
2. Quelle formule utiliser ?
3. Quelle unité utiliser pour l'intensité ?

### Exercice 3 : Mesure de résistance

Une résistance possède une valeur nominale de 1 kΩ.

Questions :
1. Quel mode utiliser sur le multimètre ?
2. Quelle valeur devrait-on obtenir ?
3. Pourquoi faut-il couper l'alimentation avant la mesure ?

### Exercice 4 : Test de continuité

Tester deux éléments :
- Un câble électrique en bon état.
- Un fusible automobile.

Questions :
1. Quel résultat indique une bonne continuité ?
2. Que signifie OL ?
3. Pourquoi faut-il isoler le circuit avant le test ?

---

## 7. Évaluation des connaissances

**Question 1 :** Une tension de 12 V traverse une résistance de 6 Ω. Quelle est l'intensité ?

- A. 1 A
- B. 2 A
- C. 6 A
- D. 12 A

**Question 2 :** Où branche-t-on le fil noir du multimètre ?

- A. VΩ
- B. 10A
- C. COM
- D. DC V

**Question 3 :** Quel mode utiliser pour mesurer une batterie automobile ?

- A. AC V
- B. DC V
- C. Ω
- D. Continuité

**Question 4 :** Peut-on mesurer une résistance sur un circuit alimenté ?

- A. Oui
- B. Non

**Question 5 :** Un fusible ne produit aucun bip en mode continuité. Que signifie généralement ce résultat ?

- A. Fusible bon
- B. Fusible coupé
- C. Batterie chargée
- D. Tension élevée

### Corrigé

| Question | Réponse | Explication |
|---|---|---|
| 1 | B – 2 A | I = 12 / 6 = 2 A |
| 2 | C – COM | Borne commune du multimètre |
| 3 | B – DC V | Batterie en courant continu |
| 4 | B – Non | Mesure hors tension obligatoire |
| 5 | B – Fusible coupé | Absence de continuité |

