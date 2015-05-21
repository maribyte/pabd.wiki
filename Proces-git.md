### La initierea proiectului (local) se va face (o singura data):
**1) Clona proiectului de pe repository personal **
`git clone url-repo-personal`

Proiectul trebui completat / configurat in functie de mesajele obtinute lansand in terminal (in folderul proiectului) comanda
`php app/check.php`
(urmariti indicatiile date de acest proces)

**2) Setare conexiuni remote (repositories remote)**
Sunt necesare conexiuni la repo principal si la repo personal

`git remote add nume url`


### Pentru fiecare functionalitate noua

1) Update cod local din repository principal (master)
`git pull numeremote`

2) Creare branch nou local
`git branch nume-branch`

3) Schimbare branch
`git checkout nume-branch`

…. modficare cod pentru functionalitate noua ….

4) Adaugam in git codul nou
`git add -A`

5) Salvare modificari cod
`git commit -am 'mesaj-modif'`

6) Schimbare spre branch local principal (master)
`git checkout master`

7) Fuzionare cod nou in branch principal
`git merge nume-branch`

8) Actualizare de pe repo principal!
`git pull master master`

...rezolvare conflicte daca e cazul - vezi [pagina corespunzatoare](https://github.com/UAB2015/pabd/wiki/Rezolvarea-conflictelor)...

9) Update cod pe repo online personal 
`git push origin master`

10) pull request din interfata web github



