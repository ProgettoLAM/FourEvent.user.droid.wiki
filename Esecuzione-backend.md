##Connettersi a MongoDB

Digitare su terminale da **annina.cs.unibo.it**:

    export LC_ALL=C //Per impostare la lingua della macchina

Poi si esegue il **demone di mongodb** esplicitando la porta predefinita e la cartella dove è presente il database:

    nohup /public/fourevent/mongo.sh &
    nohup /public/fourevent/fourevent.sh &
