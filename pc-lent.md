# 🐌 Mon PC Windows est lent — comment le rendre plus rapide

Un PC qui rame, c'est presque toujours réparable sans rien acheter. Suis les étapes
dans l'ordre, du plus simple au plus efficace.

---

## 1. Redémarre (vraiment)

Beaucoup de gens mettent juste leur PC en veille. Un **vrai redémarrage** vide la
mémoire et coupe les processus bloqués.

> Menu Démarrer → bouton Marche/Arrêt → **Redémarrer**

---

## 2. Désactive les programmes au démarrage

C'est LA cause n°1 d'un PC lent à allumer.

1. Clic droit sur la barre des tâches → **Gestionnaire des tâches**
2. Onglet **Applications de démarrage**
3. Repère ceux marqués **« Impact élevé »**
4. Clic droit → **Désactiver** sur ceux dont tu n'as pas besoin (ex : Spotify, Discord, mises à jour auto...)

> ⚠️ Ne désactive pas ton antivirus ni les pilotes audio/graphiques.

---

## 3. Libère de l'espace disque

Windows a besoin de place pour respirer. Si ton disque est presque plein, ça rame.

**Supprimer les fichiers temporaires :**
1. Touche `Windows` + `R`
2. Tape `%temp%` puis Entrée
3. Sélectionne tout (`Ctrl` + `A`) et supprime
   *(les fichiers utilisés ne se supprimeront pas, c'est normal)*

**Nettoyage de disque :**
- Recherche **« Nettoyage de disque »** dans le menu Démarrer
- Coche les cases (fichiers temporaires, corbeille, anciennes installations Windows)
- Clique **OK**

---

## 4. Vérifie les fichiers système

Si Windows lui-même est abîmé, cette commande le répare.

1. Recherche **« cmd »**, clic droit → **Exécuter en tant qu'administrateur**
2. Tape exactement :
   ```
   sfc /scannow
   ```
3. Appuie sur Entrée et **attends la fin** (ça peut prendre 10-15 min)

---

## 5. Désactive le démarrage rapide (si lenteur au boot)

1. Recherche **« Options d'alimentation »**
2. **Choisir l'action des boutons d'alimentation**
3. Clique **« Modifier des paramètres actuellement non disponibles »**
4. Décoche **« Activer le démarrage rapide »**

---

## ✅ En résumé

| Symptôme | Étape la plus efficace |
|----------|------------------------|
| Lent à démarrer | Étape 2 (programmes au démarrage) |
| Rame tout le temps | Étape 3 (espace disque) |
| Bugs / plantages | Étape 4 (sfc /scannow) |

Si après tout ça c'est toujours lent, le problème vient souvent d'un **disque dur
mécanique** (HDD) : passer sur un **SSD** transforme littéralement un vieux PC.

---

[← Retour à l'accueil](../README.md)
