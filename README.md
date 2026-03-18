# tp5

<img width="436" height="142" alt="image" src="https://github.com/user-attachments/assets/1e8dfdd2-3b96-4f00-bf6c-373a4ab44e8d" />

bar() est une méthode native (implémentée en C/C++ dans une bibliothèque partagée, ici libfoo.so).

La méthode a() prend une String, la convertit en tableau d'octets (byte[]), et appelle bar() avec ces octets.

Le retour de bar() est un boolean — probablement true si la chaîne est valide (mot de passe correct).

<img width="487" height="550" alt="image" src="https://github.com/user-attachments/assets/1a4fea9a-840b-412e-b28a-b1e1dec602e8" />
L'APK contient un dossier lib/ avec plusieurs architectures :

arm64-v8a

armeabi-v7a

x86

x86_64

Dans chaque dossier, on trouve libfoo.so — c'est la bibliothèque native qui contient l'implémentation de bar().

Le code natif est donc disponible pour plusieurs architectures, ce qui facilite l'analyse.

<img width="365" height="205" alt="image" src="https://github.com/user-attachments/assets/3c29cd6d-8b4a-42c5-be5a-9397afa74437" />



<img width="723" height="602" alt="image" src="https://github.com/user-attachments/assets/458d0903-7321-4118-a1e0-211959281342" />

<img width="437" height="100" alt="image" src="https://github.com/user-attachments/assets/da852524-4f42-404b-b500-5aa778128461" />

<img width="193" height="122" alt="image" src="https://github.com/user-attachments/assets/01f30b9e-3570-4caa-be8f-e56e11340a0c" />
Ces valeurs hexadécimales sont très probablement des chaînes de caractères stockées en little-endian (ordre des octets inversé pour les mots de 32 bits).
Chaque constante représente une partie de la chaîne de caractères.
<img width="1027" height="442" alt="image" src="https://github.com/user-attachments/assets/8f333b85-ddc0-437f-9467-2e8520f88833" />

Conclusion :
La chaîne "Thanks for all the fish" est probablement utilisée dans le code natif, soit comme mot de passe attendu, soit comme message de validation.

C'est une référence à Douglas Adams et à H2G2 (Le Guide du voyageur galactique), souvent utilisée dans les CTF et challenges de reverse engineering.


Ces images montrent une étape typique de reverse engineering d’une application Android avec du code natif. L'analyse du binaire (libfoo.so) avec Ghidra a permis d'extraire une chaîne cachée, probablement le mot de passe ou une clé de validation. La méthode native bar() compare l'entrée utilisateur avec cette chaîne.




