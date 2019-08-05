Steps to regenerate images of UMLs diagrams stored in this wiki :

### clone this repostory
> git clone git@github.com:betagouv/beta.gouv.fr.wiki.git

### download [plantuml jar](https://sourceforge.net/projects/plantuml/files/latest/download)
and save it as `plantuml.jar` in directory `<root>/images/uml`

### update or create a file *.uml

See [plantuml doc](http://plantuml.com/sequence-diagram)

### build the images

cd to `<root>/images/uml`
and run
> ./build

### commit both uml and svg file
