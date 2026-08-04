# get\_next\_line - 42 | [FRENCH VERSION] _english below_

## 📚 Description

`get_next_line` est un projet fondamental de l'école 42 qui consiste à écrire une fonction capable de lire un fichier ligne par ligne. Ce projet permet d'approfondir la gestion de la mémoire, les appels système comme `read()`, et la manipulation de buffers dynamiques.

---

## 🔧 Fonction principale

```c
char *get_next_line(int fd);
```

Cette fonction lit le contenu d’un descripteur de fichier et renvoie une ligne complète à chaque appel, jusqu’à atteindre la fin du fichier ou une erreur.

---

## 🧪 Fonctionnalités

* Lecture par blocs grâce à un buffer défini par `BUFFER_SIZE`
* Retour d’une ligne complète avec le `\n` (sauf dernière ligne sans saut)
* Utilisation de mémoire dynamique pour reconstituer les lignes
* Utilisation d'une variable statique pour garder l'état entre les appels
* Gestion d'erreurs : descripteur invalide, `read()` défaillant, etc.

---

## 📦 Fichiers principaux

* `get_next_line.c` : logique principale de lecture et découpage
* `get_next_line_utils.c` : fonctions utilitaires (strlen, strchr, etc.)
* `get_next_line.h` : prototype de la fonction et includes

---

## 🖼️ Note du projet

<p align="center">
 <img width="199" height="169" alt="image" src="https://github.com/user-attachments/assets/5d1708a5-fc33-4d29-893c-405e83ab0581" />
</p>

---

## 🫐 Auteur

* Océane (ocviller)
* Piscine de Mars 2025
* Projet réalisé à 42 Paris, 2025

---

# get_next_line - 42 | [ENGLISH VERSION]

## 📚 Description

`get_next_line` is a fundamental project from the 42 curriculum that consists of implementing a function capable of reading a file one line at a time. This project provides a deeper understanding of memory management, system calls such as `read()`, and dynamic buffer handling.

---

## 🔧 Main Function

```c
char *get_next_line(int fd);
```

This function reads the contents of a file descriptor and returns one complete line per call until the end of the file is reached or an error occurs.

---

## 🧪 Features

* Reads data in chunks using a buffer defined by `BUFFER_SIZE`
* Returns one complete line, including the trailing `\n` (except for the last line if it does not end with a newline)
* Uses dynamic memory allocation to reconstruct lines
* Uses a static variable to preserve the reading state between function calls
* Handles errors such as invalid file descriptors or failed `read()` calls

---

## 📦 Main Files

* `get_next_line.c` : Main reading and line extraction logic
* `get_next_line_utils.c` : Utility functions (`strlen`, `strchr`, etc.)
* `get_next_line.h` : Function prototype and required includes

---

## 🖼️ Project Grade

<p align="center">
 <img width="199" height="169" alt="image" src="https://github.com/user-attachments/assets/5d1708a5-fc33-4d29-893c-405e83ab0581" />
</p>

---

## 🫐 Author

* Océane (ocviller)
* March 2025 Piscine
* Project completed at 42 Paris in 2025

