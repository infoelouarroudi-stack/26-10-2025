# Séance complète : Chaîne d'énergie et chaîne d'informations

## 🎯 Objectif de la séance

À la fin de cette séance, l'élève doit être capable de :

- Identifier les deux parties d'un système automatisé : **chaîne d'énergie** et **chaîne d'information**
- Citer les **éléments** qui composent chaque chaîne
- Relier chaque élément à sa **fonction** dans le système

---

## 🕒 1ʳᵉ partie — Structure d'un système (20 min)

Un **système automatisé** peut être vu comme une « boîte noire » qui reçoit :

- des **événements extérieurs** (entrée)
- consomme une **énergie**
- et fournit une **énergie utile ou une information** (sortie)

### 🧠 Exemple

Le détecteur de mouvement capte une présence (entrée), le système allume la lampe (sortie).

---

## ⚡ 2ᵉ partie — La chaîne d'énergie (40 min)

### 🔹 Définition

> La chaîne d'énergie est la **partie du système qui transforme l'énergie** pour obtenir l'action souhaitée.

Elle comporte en général 4 **fonctions principales** :

| Fonction | Rôle | Exemple dans la lampe automatique |
|----------|------|-----------------------------------|
| **Alimenter** | Fournir l'énergie nécessaire | Circuit électrique de la maison |
| **Distribuer** | Permettre ou couper le passage de l'énergie | Interrupteur ou relais |
| **Convertir** | Transformer l'énergie reçue en une autre forme utile | Lampe (énergie électrique → lumineuse) |
| **Transmettre** | Transférer l'énergie vers l'organe utile | Réflecteur qui dirige la lumière |

### 💡 Schéma complet corrigé de la chaîne d'énergie

```
Énergie électrique consommée
       ↓
Circuit électrique de la maison  →  Interrupteur  →  Lampe  →  Réflecteur
      (Alimenter)                     (Distribuer)     (Convertir)     (Transmettre)

→ Fonction d'usage : Éclairer
```

---

## 🧠 3ᵉ partie — La chaîne d'information (40 min)

### 🔹 Définition

> La chaîne d'information est la **partie du système qui décide** des ordres à donner à la chaîne d'énergie.

Elle comporte 3 **fonctions principales** :

| Fonction | Rôle | Exemple dans la lampe automatique |
|----------|------|-----------------------------------|
| **Acquérir** | Capte les événements extérieurs | Détecteur de présence |
| **Traiter** | Analyse l'information et prend une décision | Interface programmable |
| **Communiquer** | Transmet l'ordre à la chaîne d'énergie | Voyant / fil électrique |

### 🔹 Schéma complet corrigé de la chaîne d'information

```
Événements extérieurs (grandeur physique)
       ↓
Détecteur de présence → Interface programmable → Voyant / Fil électrique
      (Acquérir)              (Traiter)                 (Communiquer)

→ Ordre envoyé à la chaîne d'énergie
```

---

## 🧩 4ᵉ partie — Représentation fonctionnelle du système (synthèse globale)

Le système complet (ex. lampe automatique) se compose de deux chaînes :

### 🧠 Chaîne d'information

- Détecteur de présence
- Interface programmable
- Voyant ou fil électrique

### ⚡ Chaîne d'énergie

- Circuit électrique de la maison
- Interface de puissance (relais)
- Lampe
- Réflecteur

### 🔹 Schéma global corrigé

```
Chaîne d'information :
Événement extérieur → Détecteur de présence → Interface programmable → Voyant / Fil électrique
   ↓
   (Ordres pour la chaîne d'énergie)

Chaîne d'énergie :
Circuit électrique de la maison → Interface de puissance → Lampe → Réflecteur

→ Fonction d'usage : Éclairer
```

---

## 🧮 5ᵉ partie — Exercices + Corrigés

### 🔸 Exercice 1 : Complète le tableau

| Élément | Chaîne | Fonction |
|---------|--------|----------|
| Détecteur de présence | ... | ... |
| Interface programmable | ... | ... |
| Lampe | ... | ... |
| Interrupteur | ... | ... |
| Réflecteur | ... | ... |

#### ✅ Correction

| Élément | Chaîne | Fonction |
|---------|--------|----------|
| Détecteur de présence | Information | Acquérir |
| Interface programmable | Information | Traiter |
| Lampe | Énergie | Convertir |
| Interrupteur | Énergie | Distribuer |
| Réflecteur | Énergie | Transmettre |

---

### 🔸 Exercice 2 : Complète les chaînes suivantes

#### 1️⃣ Chaîne d'énergie

Énergie électrique consommée → ... → ... → ... → Fonction : **Éclairer**

#### ✅ Correction

Énergie électrique consommée → Circuit électrique → Interrupteur → Lampe → Réflecteur

#### 2️⃣ Chaîne d'information

Événement extérieur → ... → ... → ... → Ordre à la chaîne d'énergie

#### ✅ Correction

Événement extérieur → Détecteur de présence → Interface programmable → Voyant / Fil électrique

---

### 🔸 Exercice 3 : Autre exemple — Le portail automatique

Complète les deux chaînes :

#### ✅ Correction

- **Chaîne d'information :** Capteur de proximité → Carte électronique → Fil électrique
- **Chaîne d'énergie :** Réseau électrique → Moteur → Bras mécanique → Portail

→ Fonction d'usage : Ouvrir ou fermer le portail

---

## 🧾 6ᵉ partie — Synthèse à copier

> 🔹 La **chaîne d'énergie** transforme l'énergie pour réaliser une action (alimenter, distribuer, convertir, transmettre).
>
> 🔹 La **chaîne d'information** détecte, traite et envoie les ordres à la chaîne d'énergie.
>
> 🔹 Exemple : dans une lampe automatique, le détecteur capte la présence, le programme décide, et la lampe s'allume pour éclairer.
