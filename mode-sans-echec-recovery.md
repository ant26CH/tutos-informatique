# 🆘 Mode sans échec & Recovery sur Mac

Deux outils super utiles quand ton Mac bug, plante au démarrage, ou refuse de
démarrer. La manip dépend si ton Mac est **Apple Silicon** (M1/M2/M3/M4) ou **Intel**.

> **Comment savoir ?** Menu  → **À propos de ce Mac**. Si tu vois « puce Apple M... »
> c'est Apple Silicon. Si tu vois « processeur Intel », c'est un Intel.

---

## 🛡️ Le Mode sans échec

Il démarre macOS avec le strict minimum. Ça permet de savoir si un problème vient
d'une **appli installée** ou du système lui-même.

### Sur Mac Apple Silicon (M1/M2/M3/M4)
1. **Éteins** complètement le Mac
2. Maintiens le **bouton d'alimentation** jusqu'à voir « Chargement des options de démarrage »
3. Choisis ton disque, puis maintiens **Maj (⇧)** et clique **« Continuer en mode sans échec »**

### Sur Mac Intel
1. **Allume ou redémarre** le Mac
2. Maintiens tout de suite la touche **Maj (⇧)**
3. Relâche quand tu vois la fenêtre de connexion

👉 **Si le Mac marche bien en mode sans échec**, le problème vient d'une appli ou
d'un réglage récent → désinstalle ce que tu as ajouté juste avant le bug.

---

## 🔧 Le mode Recovery (récupération)

Il sert à **réparer le disque**, **réinstaller macOS**, ou **restaurer une sauvegarde**.

### Sur Mac Apple Silicon
1. **Éteins** le Mac
2. Maintiens le **bouton d'alimentation** jusqu'à « Chargement des options de démarrage »
3. Clique **Options** → **Continuer**

### Sur Mac Intel
1. **Redémarre** le Mac
2. Maintiens tout de suite **`Cmd` + `R`**
3. Relâche au logo Apple

### Ce que tu peux y faire :
- **Utilitaire de disque** → **SOS** : répare les erreurs du disque (à faire en premier)
- **Réinstaller macOS** : réinstalle le système **sans effacer tes fichiers**
- **Restaurer depuis Time Machine** : récupère une ancienne sauvegarde

---

## ⚠️ Avant toute réinstallation : sauvegarde !

Branche un disque externe et fais une sauvegarde **Time Machine** :
> Menu  → **Réglages Système** → **Général** → **Time Machine** → ajoute ton disque

---

## ✅ En résumé

| Tu veux... | Utilise |
|------------|---------|
| Savoir si une appli est en cause | Mode sans échec |
| Réparer le disque | Recovery → Utilitaire de disque |
| Réinstaller macOS | Recovery → Réinstaller |

---

[← Retour à l'accueil](../README.md)
