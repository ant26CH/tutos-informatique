# ⬛ Écran noir au démarrage de Windows

Pas de panique : un écran noir est presque toujours un problème d'affichage ou de
pilote, rarement une panne grave. Voici quoi tester, dans l'ordre.

---

## 1. Vérifie l'évident (30 secondes)

- L'écran est-il bien **allumé** et branché ?
- Le câble (HDMI / DisplayPort) est-il bien enfoncé des deux côtés ?
- Sur un PC fixe : le câble est-il branché sur la **carte graphique** (en bas) et non sur la carte mère ?
- Essaie un **autre câble** ou un **autre écran** si possible.

---

## 2. Réveille l'affichage

Parfois Windows est lancé mais l'écran « dort ».

> Appuie sur `Windows` + `Ctrl` + `Maj` + `B`
> *(ça redémarre le pilote graphique — l'écran clignote une fois)*

---

## 3. Démarre en Mode sans échec

Si le PC s'allume mais reste noir avec juste un curseur :

1. **Force l'arrêt** : maintiens le bouton d'alimentation **10 secondes**
2. Rallume, et **dès que le logo apparaît**, force l'arrêt à nouveau
3. Répète **3 fois** → Windows lance la **réparation automatique**
4. Clique **Options avancées** → **Dépannage** → **Options avancées** →
   **Paramètres** → **Redémarrer**
5. Au redémarrage, appuie sur **`4`** ou **`F4`** pour le **Mode sans échec**

Si ça démarre en Mode sans échec → le problème vient d'un **pilote graphique**.

---

## 4. Réinstalle le pilote graphique

Une fois en Mode sans échec :

1. Clic droit sur **Démarrer** → **Gestionnaire de périphériques**
2. Déroule **Cartes graphiques**
3. Clic droit sur ta carte → **Désinstaller le périphérique**
4. **Redémarre** → Windows réinstalle un pilote propre automatiquement

Puis va sur le site du fabricant (**Nvidia**, **AMD** ou **Intel**) télécharger
le dernier pilote.

---

## 5. Écran noir AVANT le logo Windows ?

Si tu ne vois même pas le logo, c'est plutôt **matériel** :
- Débranche tous les périphériques USB sauf clavier/souris
- Sur un fixe : vérifie que la **RAM** est bien enfoncée
- Teste avec un seul écran branché

---

## ✅ En résumé

| Quand l'écran devient noir | Cause probable |
|----------------------------|----------------|
| Après le logo Windows | Pilote graphique (étapes 3-4) |
| Avant le logo | Matériel (étape 5) |
| Pendant l'utilisation | Câble ou surchauffe |

---

[← Retour à l'accueil](../README.md)
