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
* **color**:

    `alegerea culorilor intr-un mod randomizat dar dintr-un range de culori`

* **setCircles**:

    `pe baza unor puncte alese se calculeaza centrul pe axa OX, axa OY, raza maxima si raza minima si faza`

* **draw**: 

    `functie care se ocupa de desenarea efectiva`

* **export**

    `metoda care exporta canvasul in format imagine`

* **startGenerate**

    `metoda care incepe generarea random a punctelor`

* **setLinePoints**

    `metoda care seteaza punctul de inceput si de sfarsit al unei linii drepte asupra careia se vor aplica transformarile`

##Architecture Diagrams##
* [Class Diagram]
* [Flow Diagram]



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

