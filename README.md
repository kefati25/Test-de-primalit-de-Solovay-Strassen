# Test de primalité de Solovay–Strassen

J’ai implanté le **test probabiliste de primalité de Solovay–Strassen**.  
Il s’agit d’un algorithme qui permet de déterminer si un nombre est probablement premier ou composé, basé sur le symbole de Jacobi et l’arithmétique modulaire.

---

## 📌 Description
Ce projet implémente l’algorithme de **Solovay–Strassen**, un test de primalité probabiliste plus rapide que les méthodes déterministes classiques.  
L’algorithme repose sur :
- Le calcul du symbole de Jacobi `(a/n)`
- Les puissances modulaires rapides
- La comparaison entre `(a/n)` et `a^((n-1)/2) mod n`

---
