

**Exercice 1 :** 

read a txt file from hdfs , create RDD "Personne"
map to PairRDD , groupByKey, and put the result on hdfs

[./spark_submit_generique_V2.sh](https://github.com/SLENGLET/sparkToolBox/blob/master/spark_submit_generique_V2.sh) [Exercice1](https://github.com/SLENGLET/SparkToolBox/blob/master/src/main/scala/fr/lenglet/sparktoolbox/exercices/Exercice1.scala)

**Exercice 2 :**

read messages from a kafka topic , print result ( datanode side )   

[./spark_submit_generique_V2.sh](https://github.com/SLENGLET/sparkToolBox/blob/master/spark_submit_generique_V2.sh) [Exercice2](https://github.com/SLENGLET/SparkToolBox/blob/master/src/main/scala/fr/lenglet/sparktoolbox/exercices/Exercice2.scala)

**Exercice 3 :**

read 2 txt files from hdfs, personne.txt and travel.txt, create RDD Personne
and RDD Travel, map the RDD to PairRDD , leftOuterJoin  and print the result on driver   

[./spark_submit_generique_V2.sh](https://github.com/SLENGLET/sparkToolBox/blob/master/spark_submit_generique_V2.sh) [Exercice3](https://github.com/SLENGLET/SparkToolBox/blob/master/src/main/scala/fr/lenglet/sparktoolbox/exercices/Exercice3.scala)

**Exercice 4 :** 

read messages from kafka topic , write messages in hbase table   

[./spark_submit_generique_V2.sh](https://github.com/SLENGLET/sparkToolBox/blob/master/spark_submit_generique_V2.sh) [Exercice4](https://github.com/SLENGLET/SparkToolBox/blob/master/src/main/scala/fr/lenglet/sparktoolbox/exercices/Exercice4.scala)

**Exercice 5 :** 

read messages from kafka topic , write messages in Orientdb ( DB Graphe)

[./spark_submit_generique_V2.sh](https://github.com/SLENGLET/sparkToolBox/blob/master/spark_submit_generique_V2.sh) [Exercice5](https://github.com/SLENGLET/SparkToolBox/blob/master/src/main/scala/fr/lenglet/sparktoolbox/exercices/Exercice5.scala)