#VanGogu - MPS#

A random drawer.
##Tehnologii software:##
- Javascript
- HTML5
- CANVAS
- Modernizr

##Model Arhitectural##

###Backend###
- Dictionary - componenta de dictionare care se ocupa cu verificatul cuvintelor in dicitonar
- Engine - componenta care se ocupa de generat litere aleator
- Player - componenta care se ocupa de primit input de la client, cheama DictionaryClass.isValid(cuvant) si ofera punctaj + alte validari adiacenta
- PlayerController - WebSocketController - pentru bonus partea de multiplayer asculta pe evenimentele de emit de la client cu cuvinte si se leaga la PlayerClass dand punctaje inapoi pe canal

##Roluri##
- Mihai Soare - Product Owner
- Trifan Alexandru 
    * [e-mail:trifan.alex.criss@gmail.com](mailto:trifan.alex.criss@gmail.com) 
    * [CV](ro.linkedin.com/in/trifanalexandru) 
    * Full Stack Developer + UX Designer + Technical Coordinator
- Andrei Smeada 
    * [e-mail:andreismeada@gmail.com](mailto:andreismeada@gmail.com) 
    * Technical Writter
- Dragos Visan 
    * [e-mail:v.dragos19@gmail.com](mailto:v.dragos19@gmail.com) 
    * Quality Assurance Engineer
- Mihaita Ghiorghe 
    * [e-mail:mihaita.ghiorghe@gmail.com](mailto:mihaita.giorghe@gmail.com) 
    * Team Leader + Backend Developer
- Cosmin Boaca 
    * [e-mail:cosmin.boaca1994@gmail.com](mailto:comsin.boaca1994@gmail.com) 
    * Backend Developer

##Version Control##
- github: https://github.com/atrifan/randomMorph
- wiki: wiki: https://github.com/atrifan/randomMorph/wiki

##Tehnical Class Description:##

* **rgbaToColor**:

    `converteste un cvadruplet de forma rgba intr-un obiect ce poate fi folosit pe post de culoare atribuita unei linii`

* **generateColor**:

    `genereaza o culoare random`

* **drawInfinity**: 

    `functia care deseneaza un simbolul infinitului pe baza unor parametri care controleaza pozitia, unghiul de rotatie, dimensiunea, dimensiunea liniei de desenare si transparenta. Algoritmul pentru generarea simbolului foloseste ecuatia parametrica numita “Lemniscate of Bernoulli”`

* **drawBackground**

    `deseneaza background-ul din simboluri de infinit plasate, rotite si colorate aleatoriu
generateImage: functia care genereaza imaginea efectiva`

* **generateImage**

    `functia care genereaza imaginea efectiva`

##Planning Diagram##
* [Gannt Diagram](https://drive.google.com/file/d/0BwD86z7fDRpHcTFjMG1BVTBzY0E/view)

##Usage:##
1. Chrome(latest)
2. Open public/draw.html - locally
3. Enjoy

##Test cases:##
1. Testare pe browsere multiple
2. Verificare JS pentru erori sintactice
3. Verificare ca imaginile generate sunt diferite intr-o mica parte(partea de random) dar imaginea finala sa fie la fel

