Modèle Conceptuel de Données
===
![Personnel](https://user-images.githubusercontent.com/91618272/205619648-42ec11d4-dfa6-440c-8e9f-3a6f1efa5df9.svg)

Modèle Logique de Données Relationnel 
====
**EMPLOYÉ** (<ins>Id_E</ins>, Nom_Employé, Prenom, Password, mail, _#Id_L_)<br>
**GESTION_PERSONNEL** (<ins>Id_GP</ins>, Existe, _#Id_GP.1_, _#Id_E_)<br>
**LIGUE** (<ins>Id_L</ins>, Nom_Ligue, _#Id_GP_, _#Id_E_)
