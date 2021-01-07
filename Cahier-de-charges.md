# Welcome to the batailleNavale wiki!

## Présentation du projet
Dans le cadre du cours de Développement informatique II (Python), il nous est demandé
de réaliser une application utilitaire ou bien un jeu qui se présente a la fois sous forme
d’interface utilisateur en console et interface utilisateur graphique.
Nous avons opté pour la réalisation d’un jeu très connu, la bataille navale. Notre jeu se base
sur les mêmes règles du jeu d’origine.
L’interface du jeu se présente également comme la bataille navale basique, c’est-à-dire
une grille qui, dans notre jeu, varie selon le niveau de difficulté choisi par le joueur (facile,
normal, difficile).
## Objectif
L’objectif a travers ce projet est de réaliser le jeu de la bataille navale afin de montrer
nos compétences en matière de programmation Python. Mais également de divertir les potentiels joueurs.

## Intervenants
Ikram Jaujate Ouldkhala et Julie Fino (2TL2 - EPHEC)

## Cible/utilisateur
Toute personne souhaitant jouer à la bataille navale.

## Besoins fonctionnels
* Une interface console sur laquelle l’utilisateur peut jouer (qui peut être adaptable à une interface graphique).
* La taille de la grille de jeu qui varie selon le niveau de difficulté choisi par le joueur.
* Le joueur ne peut placer un bateau en dehors des limites de la grille, sinon un message d’erreur s’affichera.
* Les bateaux ne peuvent être superpositionnés sinon un message d’erreur apparaitra.
* Le programme doit permettre au joueur de rejouer à la fin de la partie s'il le souhaite.
* L’utilisateur aura sa grille affichée avec ses bateaux placés ainsi que la grille de son adversaire (bateaux cachés) afin d’attaquer les bateaux.
* Les attaques de l’ordinateur seront visibles sur la grille du joueur.
* Un nombre de tours est définit au préalable afin de ne pas éterniser la partie, ce dernier dépendra du niveau choisi par l'utilisateur.
* Dès que le joueur touche un navire, il gagne un point, de même pour l'ordinateur. Le gagnant sera celui qui possède le plus de points (les égalités sont possible).
* Si un tir est raté, un message sera affiché en console, de même lorsque le joueur tire à un endroit où il a déjà tiré.

### Définition des 3 niveaux de difficulté et des bateaux pour chaque niveaux : 
* Facile (6x6) : The Dying Gull (1x2), HMS Intercepteur (1x3)
* Normal (8x8) : The Dying Gull (1x2), HMS Intercepteur (1x3), Silent Mary(1x3)
* Difficile (11x11) : The Dying Gull (1x2), HMS Intercepteur (1x3), Silent Mary(1x3), Queen Anne’s Revenge(1x4), Black Pearl (1x5)

## Contraintes techniques
* Le programme doit être écrit en Python.
* Le code doit être particulièrement conçu avec soin et une documentation adéquate.
* Le jeu doit pouvoir être joué via une interface graphique et une interface en console.

### Déroulement d’une partie :
1. Le joueur rentre son prénom afin de l’identifier.
2. Il choisit le niveau de difficulté du jeu (facile, normal, difficile)
3. Selon le niveau choisi, le joueur place le nombre de bateau qu’il a sur la grille (sans qu’ils se touchent) qu’il a a sa disposition en respectant les limites de la grille.
4. La grille de l’adversaire (l’ordinateur) est générée aléatoirement.
5. Une fois les bateaux placés, la partie peut commencer, le joueur choisit les coordonnées de la grille là où il souhaite attaquer.
6. S’il touche un bateau adversaire, il gagne un point.
7. C'est ensuite au tour de l'ordinateur.
8. La partie se termine quand les quand les tours définit par le programmeur sont écoulés. Un message est affiché indiquant qui a gagné la partie.
9. Il sera ensuite demandé au joueur s’il souhaite rejouer ou non. Selon sa réponse, une partie est relancée ou non.

![Voici l'UML du Projet](https://viewer.diagrams.net/?highlight=FFFFFF&edit=_blank&layers=1&nav=1&title=UML_final.drawio#R7V1bd6O2Fv41XqfnIV6Im8Nj7MxMT89MO9NMVztPWYqRbaaAPCCSuL%2B%2BEkgYkMBgGzu%2B5CHLbIMQ%2B9valw9JHhiT4PVDBJeLT9hF%2FkDX3NeBcT%2FQdR0A%2Bp8JVpkAjMAok8wjz%2BWyteDB%2BwdxocalieeiuHQiwdgn3rIsnOIwRFNSksEowi%2Fl02bYL991CedIEjxMoS9L%2F%2FRcssikt%2FpoLf8ZefOFuDOwneybAIqT%2BZPEC%2Bjil4LIeDcwJhHGJPsUvE6Qz5Qn9JJd977m27xjEQpJmwt8Z%2BbDj7Mvsy%2F%2B6sf4qzl596t5w1t5hn7CH%2Fi3KYIh7zFZCTXEL17gw5AejWc4JA%2F8G0CPoe%2FNQ%2Fp5SvuBIip4RhHxqAbv%2BBcEL6l0uvB89yNc4YT1NiZw%2Brc4Gi9w5P1Dm4U%2Bb5N%2BHRFuDLpdOuOBXUnFGpVGKKbnfBYqALnoI4wJP2eKfR8uY%2B8p73AAo7kXjjEhOBAN4SR0kcuPcqTSAxLhv3Ps2fWy4oUW6YOj14KIA%2FEB4QCRaEVPEd%2FqNrcKPi70ET9%2BWRsZMLhsUTQwjQshN%2Bx53nh%2Bv9%2FpQIDhnD5wfkPDLN%2FPuFXcb6S4H9V%2B6XbQpyCHkKAxU1lctDj6ofCsa1Fqhx1sUpds8oZ1CiYEJRH9NDDuWBNU%2BVUrpdpPzYkEfsU4fTQjCtMMPNdlF2dmAzMbYagvMW0%2FfWRrPLDuWUsJwXFmkWojaBxfmy1jVdb3JjvQG8ygBEhX7RtK7ft0zEjat2HARnb4FC9zjZwXGuax0TAlNCQ1%2B17qlgtqll1WW8XHSzj1wvlX5rHvb8Ba8jG98N5YS37nT2%2Bk7pNAUsDLh0%2FI%2F0wBIh5m7UfZuQoclzgiExzSHkMvhQ5Rz%2F2CmPfuDVS7Jai3PWFqKTAdZwmQ76Of%2FpsPMt%2BLz9LHjcwjjypbQuAXnKTu7Zr29Jv2GOU0xFRkIY7CEpytkh7LKt8NqG5nv42kZyQ7hYk%2BuNP4%2FxovsGHoZyZYduGm7MKZCNNrZ34K%2F4I6DBQq3HrZYYxpryba0GKuQ5%2FQY7A%2B3pdvt1tbWEP6pDKoKsJ7cy3gGrH3j6qlt0O1r4gNFKMzDdlwNvOmCxQ9TjGOXByGg4kxuHNQXIjiDySiyj%2BBON4ZFrul9%2B4tjoNbCZcx9dIwuQbyfgO5U4msumHJpmCp6Atrq0gOjBb0xRuJ5MCRjJJV0CEFq%2BoSaIdtn6QghyzVt%2BdrL3p5wT4fzTtFe5XV9RbthWersiU4nCcSXaLljEkJ80zUiPwbChLdQVIFbyVIfUUJXSa5GUiI2vvjEw8Xpxaru8MwOjoMal43XgVPOPX1GQTTBYwudqw4RwdJpn8lRV96%2BdIdVgBa4tpXAaPLVekv6Jol950l6%2BWstS3btWWSfEp0ly5TsGfNdzWYHvejWnsHlI%2Fm06HFdBWDco0rO8J6bF5Ml%2FkX%2FioLkV9xIEiwZ0xbefvpWnf9H50AM%2BTSRlAK1LrDNaPAQXmfhFNmygV6MgMnu4b2oXzZGWKmYo4Oi5nMGVTI5DmchzAkp8ghd8cjn9B0CECc%2F%2F9hLD8sP0TI%2BIa%2Fz7%2B8WJ%2BgYg5chsd3lAyjJB0r56h3%2FegDoUWtiUL3js3ipEeuBwMcul8XHsvV6BeicjDLUNBv3nu%2BSKmo2qLVX%2Bxg6DiGEHxLBZYOhOD%2BtXj%2B%2Fap49BlFHn1iVvXUZGliYiqbJNWIEs%2BCkFuadFpbQGhDoDuK1E3EnQj5kHjPqNSLhqLhM86IyPx1vOiQoB8q6V%2BMk2iK%2BFVrtOWGqtML8x6KljLVSC1RbOGqcBofDvU9zucolnu8NsOsxcrVonk8m8WIDKqGu4d6xpDzW9DBbdRW1ft0HN2naxi6VdK2bsk%2BQz%2Boy1AlnB1cBncMoNGB1Gpu47DtY4zm8VG8%2BtKcobXlMK3OOla0VTNQ9zVOTFWwvSwA9Sq70x6%2B0W3Zyxo9ednqjUSXlW52b6YhpwP3HkuJE58gyUiuVGW%2FCxJMVW17oQsSTJk9Z2%2Bu3IJ1nlqdlg%2B201mYYCoo46qiL51C7A5r2xUOfVGIZt3UOhrIHvmanwIRchqrfrrDYB17SrzZQOU%2B8tU%2FF4DD0ZcmmPLsMUnRhQT5yccs%2BSgkw4A%2B3diF8SLNHkAdN5IevXoko0YsfvSNA8A%2BrykRdlBiRAoXCTZlE5NSm6Nk2W8LEDeyK22T%2FEORK85o6GjO%2Bq%2BcX1n6EFiFb0flG7QuCsBtJXGz6IPZFXe9r8KgSgiYoKEwOCT%2FYikWMkeux%2FLC67Ke3osHq1I8qLhlXTXz4AKKB0vFcp%2FcylmrvVHU1wtKE%2Bgtklpy1SYp%2BtLrhe6wKuoFJay9LZ6tWz279OEURXxC72MEQ3c9AWEgXnOf4ThTVA4HHmequpwhQrxI4CCWRyEUcxFFhS1vvgCAFCXFgQGSS%2Byfk4D6jGtedKi86JoH3VgywSCWRZ0WdZoPpxNKhVqQChefCnWG9dipkLhXcyp0YpMwu8Nw9ATIrptARhOgYuZzsilPZ0iOnvLY%2BmaH18yi2oPqTLIijcqJ0xttqGlGkTsd2s3sKT1oPZ1sIzMqVHqUaQ1mNfeogtmawTQFOGJWdYUK7XlKit1tGuJOtjIq2QqwwQGtxWrLj%2FdhLRJDaDN1FP62nXloVtZYAQ20sp7O1LdZ4dmBYW%2FoWfUC3rNeJ9HYMukFhkMxyeuU5yJK8%2BCAXOuYB40xMhN1DlM%2BjfIbHkOxMelBp3zaMr10FmquvLVTrNU8rJrl8vxMHUe%2BB92xHMdIrtuYqs%2FAqvP1I6IOkHcFOqymW5QB8QIu2ccQE8SmTgiVgNZsZiuuMhN9gq%2BlE2sZTE3NYBZMYcru7YVpYrg3vrKSTBltV6yPekNQTs7%2FF85wFMCUE6JXB4z7gXQ4pDX1xhGUkVoT7OMoBT0ju2nmXhF1pLre1GJz2RSaR8dmAznaGrGR6iVucYFrAW37R8L20h8z0G84fuk2ugyb%2FFuxuHXCeHTXg%2FMIBgH7zHRHm0viKVqSdBiu9%2Bd6isRlLhNPFzCc05FHH5jtHTRLd3pC6RZPbP8%2FepkWoDiJ1E0Iies9t%2Br%2F9yQm3mwlP4JqqW%2FaP%2F8%2FdFj42V6EATUCMVhc1ttlhL8jMqxd85uL0%2F5J0i0XCB8kYu1q5quyNW%2By%2BqZtOnZakSqHrfTXNbwfyXUhRM%2Fv7G4rVfsNUNSZQJWa3zZYQ%2F0rvDe6aYvSLBVE2XXPFtnmGof0TustlBXhHrZsUfb4On1q%2F6CqNmxR%2BpKeMJXfAzMNpNvvXcNKn2EFaMY1rtRZpdDENbBsEVic1qb4VgKL%2BE24a2TZI6rHjiyKrdglUHd5i1qz7Gi90KhmAxflEqfm16617r74irUJtc37wPDc6iivYnWpwtn6zb1W2Y2lp1evmqNt6AewKga826tVtYXvvDKv1TyBLpa67ajY3sL1U7BwUP11gq3tG%2BjD6lYY%2Fdi4Y74FE1dsZ99k4tvtyFXOfmpN8a0s4zTENdVf6uy%2BSValJSrY0Zbke%2B2y0pIern%2BNNjt9%2FZu%2Bxrt%2FAQ%3D%3D)