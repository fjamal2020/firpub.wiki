Sincronizzare un repo su server SVN con GitHub
----------------------------------------------------
*** **BUONA PRATICA TENERE SEMPRE COPIE DI BACKUP** ***

Topic per Repo SVN non strutturato (cioè senza le struttura tipica id SVN: trunc, branch, tag) su Windows

1. Scaricare  svn-migration-scripts da
> https://bitbucket.org/atlassian/svn-migration-scripts/downloads/

2. Verificare SVN e GIT:
> java -jar svn-migration-scripts.jar verify

3. Creare una nuova directory REPOGIT

4. Copiare gli autori delle modifiche da SVN a un file authors.txt (user e password se esistono)
> java -jar svn-migration-scripts.jar authors https://server-svn/svn/repo user pass > authors.txt

il file authors.txt è modificabile 

5. Creare una nuova directory temporanea TEMP dove clonare il repo di gitHub o altro
> cd TEMP

> git clone https://percorso-repo

viene clonato il repo nella cartella TEMP 

6. Clonare il repo da SVN : esistono 2 metodi :
  - Scaricare **TortoiseGit **(modo piu veloce e sicuro)
  oppure 
  - da cmd :
  > cd REPOGIT

  > git svn clone --authors-file=C:\percorso\al\file\authors.txt https://server-svn/svn/repo
  
7. Ora REPOGIT contiene una directory (**.git**) e potrebbe essere nascosta ==> quindi visualizzare file e cartelle nascoste di windows
aprire la cartella **.git** :
* serve il file config 
* prendere lo stesso file dalla cartella TEMP e copiare il contenuto dentro a questo file 
 (attenzione: rimuovere valore duplicati)
* in fine salvare

In qusto modo la cartella REPOGIT è sincronizzata con il gitHub

8. Ora non resta che committare su gitHub il contenti della cartella REPOGIT già clonata da SVN :
sempre da cmd :
> cd REPOGIT

> git push origin master

9. Verificare su gitHub 

Ad ogni cambiamnento al repo SVN bisogna fare :
> git svn fetch 

> git svn rebase

> git push origin master


oppure usare **TortoiseGit **






