# 🔬 LAB 5 : Reverse Engineering de UnCrackable Level 2

> **Cours : Sécurité des applications mobiles**
> Plateforme : MLIAEdu | Auteur : zakaria aouinati

---

## 📋 Aperçu

Dans ce laboratoire, l'objectif est d'apprendre à analyser une application Android qui cache sa logique importante dans une **bibliothèque native**.

L'application semble simple : un champ de texte permet de saisir une valeur, puis un bouton déclenche une vérification. Pourtant, cette vérification n'est pas entièrement visible dans le code Java. La chaîne saisie dans l'interface est transmise depuis `MainActivity` à un objet `CodeCheck`, qui charge une bibliothèque native via `System.loadLibrary("foo")` puis appelle une méthode JNI nommée `bar`. Cette fonction native effectue ensuite une comparaison de chaînes avec `strncmp`, ce qui mène à la récupération du secret.

---

## 🎯 Objectifs pédagogiques

À la fin du lab, il est possible de :

- Comprendre le rôle d'un APK dans Android
- Observer le comportement d'une application avant de lire son code
- Identifier le point de départ d'une vérification dans `MainActivity`
- Reconnaître le chargement d'une bibliothèque native avec `System.loadLibrary`
- Comprendre le principe d'une méthode `native` en Java
- Localiser un fichier `.so` dans un APK Android
- Ouvrir une bibliothèque native dans Ghidra
- Retrouver une fonction JNI exportée
- Repérer une comparaison de chaînes avec `strncmp`
- Décoder une valeur hexadécimale ASCII
- Retrouver le secret final et le valider dans l'application

---

## 🔧 Prérequis

Ce lab demande seulement des bases simples :

- Connaître l'idée générale d'une application Android
- Savoir lancer une commande dans un terminal
- Savoir installer une application sur un émulateur avec `adb`
- Avoir déjà vu un peu de Java ou au moins savoir reconnaître une classe et une méthode

---

## 🛠️ Outils nécessaires

| Outil | Usage |
|-------|-------|
| **ADB** | Installer et interagir avec l'émulateur |
| **JADX / JADX-GUI** | Décompiler le code Java de l'APK |
| **Ghidra** | Analyser la bibliothèque native `.so` |
| **Python 3** | Décoder la chaîne hexadécimale en ASCII |
| **Emulateur Android** | Tester l'application |

---

## 🏆 Résultat attendu

À la fin du lab, l'analyse doit permettre de retrouver le secret correct, puis de le saisir dans l'application pour valider le challenge.

```
Thanks for all the fish
```

---

## 📚 Étapes du Lab

### Partie 1 — Découverte de l'application

---

#### ✅ Étape 1 — Installer et lancer l'APK

La première étape consiste à installer l'application et à observer son interface. Une bonne analyse commence toujours par le comportement visible.

**Action :**
```bash
adb install UnCrackable-Level2.apk
```

Lancer ensuite l'application sur l'émulateur ou l'appareil.

**Ce qu'il faut observer :**
L'application affiche une interface simple avec un champ de saisie et un bouton **VERIFY**. Le challenge repose sur l'idée de saisir la bonne chaîne dans le champ texte.

**Explication :**
À ce stade, il ne faut pas encore chercher le secret. L'objectif est uniquement de comprendre ce que l'utilisateur normal voit. Cette observation sert de point de départ à toute l'analyse.

> ✔️ **Checkpoint :** L'application est installée et l'interface est visible.

---

#### ✅ Étape 2 — Tester quelques valeurs incorrectes

Avant d'ouvrir le code, il faut confirmer que l'application compare bien l'entrée utilisateur à une valeur attendue.

**Action — Saisir quelques chaînes de test :**
```
test
1234
hello
android
```
Puis valider à chaque fois.

**Ce qu'il faut observer :**
Une mauvaise valeur provoque l'affichage d'un message d'erreur : **"Nope... That's not it. Try again."**

**Explication :**
Cette étape montre que l'application contient une logique de comparaison. Il existe donc quelque part une donnée de référence ou un secret.

> ✔️ **Checkpoint :** Il est clair que l'application attend une chaîne précise.

---

### Partie 2 — Trouver où commence la vérification

---

#### ✅ Étape 3 — Décompiler l'APK avec JADX

Pour comprendre la logique Java, il faut ouvrir l'APK dans un décompilateur comme JADX.

**Action :**
```bash
jadx-gui UnCrackable-Level2.apk
```

Puis rechercher la classe `MainActivity`.

**Ce qu'il faut observer :**
`MainActivity` est le point de départ de la logique côté interface. C'est là que l'entrée utilisateur est récupérée puis envoyée à la logique de vérification.

**Explication :**
L'interface ne contient pas toujours toute la logique. Souvent, elle récupère la valeur saisie et l'envoie vers une autre classe. Il faut donc suivre cette valeur.

> ✔️ **Checkpoint :** `MainActivity` est identifiée.

---

#### ✅ Étape 4 — Repérer l'appel de validation dans `MainActivity`

Une fois dans `MainActivity`, il faut chercher la méthode qui traite la valeur saisie.

**Ce qu'il faut observer :**
La chaîne est envoyée à une méthode de type `m.a(...)`. Cela indique qu'un autre objet prend en charge la vérification.

**Exemple conceptuel du code décompilé :**
```java
String userInput = editText.getText().toString();
if (m.a(userInput)) {
    // succès
} else {
    // erreur
}

public void verify(View view) {
    String str;
    String string = ((EditText) findViewById(R.id.edit_text)).getText().toString();
    AlertDialog alertDialogCreate = new AlertDialog.Builder(this).create();
    if (this.m.a(string)) {
        alertDialogCreate.setTitle("Success!");
        str = "This is the correct secret.";
    } else {
        alertDialogCreate.setTitle("Nope...");
        str = "That's not it. Try again.";
    }
    alertDialogCreate.setMessage(str);
    alertDialogCreate.show();
}
```

> ✔️ **Checkpoint :** On sait que la vérification n'est pas faite directement dans `MainActivity`.

---

### Partie 3 — Comprendre le rôle de CodeCheck

---

#### ✅ Étape 5 — Analyser la classe CodeCheck

**Ce qu'il faut observer :**
`CodeCheck` charge une bibliothèque native avec `System.loadLibrary("foo")` et déclare une méthode `native` nommée `bar`.

**Exemple conceptuel :**
```java
public class CodeCheck {
    static {
        System.loadLibrary("foo");
    }
    public native boolean bar(String input);

    public boolean a(String str) {
        return bar(str);
    }
}
```

**Explication :**
Une méthode `native` en Java signifie que son implémentation est écrite en C/C++ et compilée dans une bibliothèque `.so`. Le vrai secret se trouve donc dans `libfoo.so`.

> ✔️ **Checkpoint :** Le fichier `libfoo.so` est identifié comme la cible à analyser.

---

### Partie 4 — Retrouver la bibliothèque native

---

#### ✅ Étape 6 — Extraire le contenu de l'APK

L'appel `System.loadLibrary("foo")` indique qu'un fichier nommé `libfoo.so` doit exister dans l'APK.

**Action :**
```bash
# Extraire le contenu de l'APK
unzip UnCrackable-Level2.apk -d uncrackable_l2

# Afficher le dossier lib
ls -R uncrackable_l2/lib
```

**Ce qu'il faut observer :**
L'APK contient plusieurs variantes de la bibliothèque selon l'architecture, par exemple `x86` ou `ARM`.

**Explication :**
Android peut embarquer plusieurs versions d'une même bibliothèque pour fonctionner sur différents types de processeurs. Une seule version suffit pour l'analyse statique.

> ✔️ **Checkpoint :** Le fichier `libfoo.so` est localisé dans le dossier `lib/`.

---

### Partie 5 — Analyser le code natif avec Ghidra

---

#### ✅ Étape 7 — Importer `libfoo.so` dans Ghidra

> Ghidra est un logiciel libre d'ingénierie inverse développé par la NSA. Son interface graphique intègre un désassembleur et un décompilateur afin de réaliser l'analyse de fichiers binaires.

**Action :**
```bash
# Lancer Ghidra
ghidraRun
```

Puis dans Ghidra :
1. Créer un nouveau projet
2. Importer le fichier `libfoo.so`
3. Lancer l'analyse automatique

> ✔️ **Checkpoint :** `libfoo.so` est importé et analysé dans Ghidra.

---

#### ✅ Étape 8 — Retrouver la fonction JNI exportée

**Action :**
Dans Ghidra, chercher dans le **Symbol Tree** la fonction exportée correspondant à la méthode JNI `bar`.

Le nom complet de la fonction JNI suit le format :
```
Java_sg_vantagepoint_uncrackable2_CodeCheck_bar
```

**Ce qu'il faut observer :**
La fonction est exportée et visible dans la liste des symboles. C'est le point d'entrée de la logique de vérification native.

> ✔️ **Checkpoint :** La fonction JNI `bar` est localisée dans Ghidra.

---

### Partie 6 — Comprendre la comparaison avec strncmp

---

#### ✅ Étape 9 — Lire le pseudo-code de la fonction native

Une fois la fonction JNI ouverte, il faut chercher ce qu'elle fait avec l'entrée utilisateur.

**Action :**
Afficher le pseudo-code dans Ghidra et chercher les appels à `strncmp`.

**Ce qu'il faut observer :**
La fonction `bar` compare l'entrée utilisateur à une autre chaîne en utilisant `strncmp`.

**Ligne contenant `strncmp` dans Ghidra :**
```c
iVar1 = (*(code **)(*param_1 + 0x2ac))(param_1, param_3);
if ((iVar1 == 0x17) && (iVar1 = strncmp(__s1, local_34, 0x17), iVar1 == 0)) {
    uVar2 = 1;
    goto LAB_00010c36;
}
```

**Explication :**
`strncmp` compare deux chaînes sur une longueur donnée (`0x17` = 23 caractères). Si elles correspondent, la vérification réussit. Cela signifie qu'une chaîne secrète est stockée quelque part dans la bibliothèque.

> ✔️ **Checkpoint :** La comparaison `strncmp` est identifiée avec la longueur `0x17`.

---

### Partie 7 — Décoder le secret

---

#### ✅ Étape 10 — Localiser la chaîne secrète dans la mémoire

**Ce qu'il faut observer dans Ghidra :**
La variable comparée à l'entrée utilisateur est une séquence d'octets hexadécimaux stockée dans la section data de la bibliothèque.

**Valeur hexadécimale trouvée :**
```
6873696620656874206c6c6120726f6620736b6e616854
```

---

#### ✅ Étape 11 — Convertir l'hexadécimal en ASCII

La chaîne doit maintenant être décodée.

**Action — Utiliser Python :**
```python
hex_data = "6873696620656874206c6c6120726f6620736b6e616854"
print(bytes.fromhex(hex_data).decode("ascii"))
```

**Résultat obtenu :**
```
hsif eht lla rof sknahT
```

**Explication :**
Chaque paire hexadécimale correspond à un caractère ASCII. La chaîne obtenue ressemble à une phrase, mais elle est à l'envers.

---

#### ✅ Étape 12 — Inverser la chaîne

**Action :**
```python
hex_data = "6873696620656874206c6c6120726f6620736b6e616854"
result = bytes.fromhex(hex_data).decode("ascii")
print(result[::-1])
```

**Résultat final :**
```
Thanks for all the fish
```

> ✔️ **Checkpoint :** Le secret est trouvé : **"Thanks for all the fish"**

---

### Partie 8 — Valider la solution

---

#### ✅ Étape 13 — Tester le secret dans l'application

Il faut maintenant revenir à l'application et saisir la chaîne trouvée.

**Action — Entrer la valeur suivante dans le champ texte :**
```
Thanks for all the fish
```

**Ce qu'il faut observer :**
L'application affiche **"Success! This is the correct secret."**

**Explication :**
Cette validation finale confirme que l'analyse statique a bien permis de retrouver le secret attendu.

> ✔️ **Checkpoint final : Le challenge est résolu. ✅**

---

## 🔄 Résumé du flux de l'application

```
[Utilisateur saisit une chaîne]
          ↓
[MainActivity.verify()]
          ↓
[CodeCheck.a(string)]
          ↓
[CodeCheck.bar(string)]  ← méthode native
          ↓
[libfoo.so → fonction JNI bar()]
          ↓
[strncmp(input, secret, 0x17)]
          ↓
[secret = "Thanks for all the fish"]
```

---

## 🧠 Ce qu'il faut retenir

| Concept | Explication |
|---------|-------------|
| **Bibliothèque native `.so`** | Contient du code C/C++ compilé, non visible directement dans JADX |
| **JNI (Java Native Interface)** | Pont entre Java et le code natif C/C++ |
| **`System.loadLibrary("foo")`** | Charge `libfoo.so` au démarrage de la classe |
| **`strncmp`** | Fonction C qui compare deux chaînes sur N caractères |
| **Ghidra** | Outil d'ingénierie inverse pour analyser les binaires `.so` |
| **Décodage hexadécimal** | Les chaînes peuvent être stockées en hex pour masquer leur contenu |

---

## 🏁 Conclusion

Ce lab est excellent pour débuter en reverse engineering Android, car il montre une transition très pédagogique entre le code Java et le code natif. L'application paraît simple, mais la logique utile se trouve dans une bibliothèque `.so`, chargée via JNI. En suivant le write-up, on remonte depuis l'interface utilisateur jusqu'à `CodeCheck`, puis jusqu'à la fonction `bar`, ensuite à `strncmp`, et enfin à la chaîne secrète **"Thanks for all the fish"**.

---

## ⚠️ Avertissement

Ce lab est réalisé dans un **environnement contrôlé** à des fins **éducatives uniquement**.
Ne jamais appliquer ces techniques sur des applications sans autorisation explicite du propriétaire.

---

## 📖 Références

- [OWASP UnCrackable Apps](https://mas.owasp.org/crackmes/)
- [OWASP MASTG](https://mas.owasp.org/MASTG/)
- [JADX](https://github.com/skylot/jadx)
- [Ghidra](https://ghidra-sre.org/)
- [Android JNI Tips](https://developer.android.com/training/articles/perf-jni)
