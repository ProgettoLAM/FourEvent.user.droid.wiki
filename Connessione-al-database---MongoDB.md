##Connettersi a MongoDB

Digitare su terminale da **annina.cs.unibo.it**:

    export LC_ALL=C //Per impostare la lingua della macchina

Poi si esegue il **demone di mongodb** esplicitando la porta predefinita e la cartella dove è presente il database:

    /public/mongodb/bin/mongod --port 25678 --dbpath /public/mongodb-data/

Per avviare mongo dal proprio terminale:

    mongo annina.cs.unibo.it:25678/fourEvent
