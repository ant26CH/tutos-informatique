# 🔄 Windows Update bloqué

Une mise à jour qui reste coincée à 0 %, qui tourne en boucle, ou qui affiche
« Annulation des modifications » ? Voici comment la débloquer.

---

## 1. Patiente un peu (sérieusement)

Certaines mises à jour semblent figées mais travaillent en arrière-plan.
Laisse **au moins 2-3 heures** si la barre ne bouge pas, surtout sur un vieux PC.

> ⚠️ N'éteins **jamais** le PC pendant l'installation si tu peux l'éviter.

---

## 2. Lance le dépanneur Windows Update

1. **Paramètres** (`Windows` + `I`)
2. **Système** → **Résolution des problèmes** → **Autres utilitaires de résolution**
3. Trouve **Windows Update** → clique **Exécuter**

---

## 3. Vide le cache de Windows Update

C'est la méthode qui marche le mieux quand une mise à jour est corrompue.

1. Recherche **« cmd »**, clic droit → **Exécuter en tant qu'administrateur**
2. Tape ces lignes **une par une** (Entrée après chacune) :
   ```
   net stop wuauserv
   net stop bits
   ```
3. Touche `Windows` + `R`, tape :
   ```
   C:\Windows\SoftwareDistribution\Download
   ```
4. **Supprime tout** ce qui est dans ce dossier
5. Reviens à l'invite de commande et tape :
   ```
   net start wuauserv
   net start bits
   ```
6. Retourne dans **Paramètres → Windows Update** et relance la recherche.

---

## 4. Vérifie l'espace disque

Une mise à jour a besoin de **plusieurs Go libres**. Si ton disque est plein,
elle échouera. → Voir le tuto [PC lent](pc-lent.md), étape 3.

---

## 5. Installer la mise à jour manuellement

Si une mise à jour précise échoue toujours :

1. Note son numéro **KB** (ex : `KB5089549`) visible dans l'historique des mises à jour
2. Va sur le **Catalogue Microsoft Update** (cherche-le sur Google)
3. Tape le numéro KB, télécharge la version qui correspond à ton système
   (**64 bits / x64** pour la majorité des PC)
4. Double-clique le fichier `.msu` pour l'installer

> Pour connaître ton type de système : **Paramètres → Système → Informations système**.

---

## ✅ En résumé

| Situation | Solution |
|-----------|----------|
| Coincé mais récent | Patiente (étape 1) |
| Boucle / corrompu | Vide le cache (étape 3) |
| Une KB précise échoue | Installation manuelle (étape 5) |

---

[← Retour à l'accueil](../README.md)
