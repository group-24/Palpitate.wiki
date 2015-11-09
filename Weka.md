# Weka

See the [tutorial] (https://github.com/group-24/Palpitate/blob/master/src/test/java/example/WekaTestPlayground.java) to get started.

The idea have it connect to our database from which it can train a model. We then use the model to classify the unknown samples.

# GUI
Open Weka Explorer. On the preprocess tab, click open file and open the desired ARFF file. Next, on the Filter section, click choose > filters > unsupervised > attribute > RemoveType and click apply. This removes the string attribute. You should now be able to examine the values on the ARFF file with ease. 

On the classify tab and just below the classifier label, click choose so choose our regression technique.
Work in progress.