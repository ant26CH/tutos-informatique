# 📶 Le Wi-Fi ne se connecte pas sur Windows

Pas de Wi-Fi, connexion qui saute, ou « Pas d'Internet » alors que tu es connecté ?
On règle ça étape par étape.

---

## 1. Les bases (à ne pas zapper)

- Le Wi-Fi est-il **activé** ? (icône réseau en bas à droite → vérifie que c'est en bleu)
- Le **mode Avion** n'est pas allumé par erreur ?
- D'autres appareils (téléphone) captent-ils ce Wi-Fi ?
  → Si **non**, le problème vient de ta **box**, pas du PC : redémarre la box.

---

## 2. Redémarre la box ET le PC

La solution la plus efficace, et la plus oubliée :

1. Débranche ta **box Internet** 30 secondes, rebranche, attends qu'elle redémarre
2. **Redémarre** le PC

---

## 3. Oublie et reconnecte le réseau

1. **Paramètres** (`Windows` + `I`) → **Réseau et Internet** → **Wi-Fi**
2. **Gérer les réseaux connus**
3. Clique ton réseau → **Oublier**
4. Reconnecte-toi en retapant le mot de passe

---

## 4. Lance le dépanneur réseau

1. Clic droit sur l'**icône réseau** (en bas à droite)
2. **Diagnostiquer les problèmes de réseau**
3. Laisse Windows réparer

---

## 5. Réinitialise la pile réseau (méthode costaud)

Si rien ne marche, ces commandes remettent le réseau à neuf.

1. Recherche **« cmd »**, clic droit → **Exécuter en tant qu'administrateur**
2. Tape ces lignes **une par une** :
   ```
   netsh winsock reset
   netsh int ip reset
   ipconfig /release
   ipconfig /renew
   ipconfig /flushdns
   ```
3. **Redémarre** le PC

---

## 6. Mets à jour le pilote Wi-Fi

1. Clic droit sur **Démarrer** → **Gestionnaire de périphériques**
2. Déroule **Cartes réseau**
3. Clic droit sur ta carte **Wi-Fi** → **Mettre à jour le pilote**

> Astuce : si tu n'as plus de Wi-Fi du tout, télécharge le pilote sur un autre
> appareil et passe-le par clé USB.

---

## ✅ En résumé

| Symptôme | Étape clé |
|----------|-----------|
| Aucun appareil ne capte | Redémarre la box (étape 1) |
| Seul ce PC ne capte pas | Oublie le réseau (étape 3) |
| « Pas d'Internet » connecté | Réinitialise la pile réseau (étape 5) |

---

[← Retour à l'accueil](../README.md)
