/*
Exercice 1:
    JVM est la machine virtuelle qui lis le bytecode, JDK est les outils de compilation, debug et lance les applications java et JRE fournis les libraries et le runtime
    mvn compile compile, mvn test compile et lance les cas de test et mvn clean test recompile tout et lance les cas de test
    src/main/java contient les fichiers a executer
    src/main/test contient les elements de test
    target ne doit jamais etre versionne car il contient les options maven
  */

/*
Exercice 2:
    clean va faire en sorte de tout recompiler, pas seulement les fichiers qui ont ete modifie depuis la derniere compilation
    test viens executer les cas de test en utilisant un framework
    compile compile
    pom.xml impose la version de java du projet
    <groupId> identifie de maniere unique un projet parmis tout les autres
    <artifactId> donne le nom de l'artifact
    <version> impose la version de l'outils a utiliser
    <dependency> fournis les dependances du programe
    il est important que target soit dans le gitignore car il contient tout les fichiers maven et ne sont pas fait pour etre commit. un peu comme son .env sur python
*/

/*
Exercice 3:
    done a l'ancien 'origin' remote un nouvel upstream et on ajoute un nouveau remote apele origin
    Car c'est un projet universitaire

    
*/

/*
Exercice 4:
    Variable/zone           Espace Meoire       Contient
    x                       stack
    d                       stack
    f1                      heap
    Objet Fraction {1,2}    
    f2                      heap
    Objet Fraction {3,4}    
    f1==f2 est false car 
*/

/*
Exercice 5:
*/