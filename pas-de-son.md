# 🔇 Plus de son sur Windows

Aucun son ne sort de ton PC ? 9 fois sur 10 c'est un mauvais périphérique
sélectionné ou un pilote à mettre à jour. Voici comment régler ça.

---

## 1. Vérifie le bon périphérique de sortie

Windows envoie peut-être le son au mauvais endroit (ex : un écran sans haut-parleurs).

1. Clic sur l'**icône du son** (🔊) en bas à droite
2. Clique sur la flèche **˄** à côté de la barre de volume
3. Choisis le bon périphérique (**Haut-parleurs**, ton **casque**, etc.)

---

## 2. Lance le dépanneur audio

Windows sait souvent se réparer tout seul.

1. Clic **droit** sur l'icône du son (🔊)
2. **Résoudre les problèmes de son**
3. Laisse-le détecter et corriger

---

## 3. Vérifie que ce n'est pas coupé

- Le volume général n'est pas à zéro / coupé ?
- Dans le **mélangeur de volume** (clic droit sur 🔊 → *Ouvrir le mélangeur de volume*),
  vérifie que l'**appli** que tu utilises (navigateur, jeu...) n'est pas coupée.

---

## 4. Mets à jour le pilote audio

C'est la cause la plus fréquente après une mise à jour Windows.

1. Clic droit sur **Démarrer** → **Gestionnaire de périphériques**
2. Déroule **Contrôleurs audio, vidéo et jeu**
3. Clic droit sur ta carte son (souvent **Realtek** ou **Intel**) → **Mettre à jour le pilote**
4. **Rechercher automatiquement les pilotes**

Si ça ne change rien : clic droit → **Désinstaller**, puis **redémarre**.
Windows réinstalle un pilote propre.

---

## 5. Redémarre le service audio

1. Touche `Windows` + `R`
2. Tape `services.msc` puis Entrée
3. Trouve **« Audio Windows »**
4. Clic droit → **Redémarrer**

---

## ✅ En résumé

| Vérifie d'abord | Puis |
|-----------------|------|
| Bon périphérique sélectionné (étape 1) | Dépanneur (étape 2) |
| Volume / appli coupée (étape 3) | Pilote audio (étape 4) |

Astuce : si le son marche au **casque** mais pas aux **haut-parleurs** (ou inverse),
c'est forcément un problème de **sélection de périphérique**, pas de pilote.

---

[← Retour à l'accueil](../README.md)
