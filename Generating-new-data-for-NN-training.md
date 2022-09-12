(This page revolves around Neural Networks specifically from [the CostEstimation repo](https://github.com/minecraft-saar/cost-estimation))

When adapting Neural Network cost estimation usage for new scenarios, it will be necessary to train new NN models.
Of course, those models need new data as well.
We can generate some data using the NLG system.

For that, the NLG system simply needs to be run as normally for that scenario.
You only need to make sure that the variable ``writeNNData`` is set to true in the ``NLGCost`` class.
The data will then be saved into the file that is specified in the lower half of the constructor of ``NLGCost``, inside of the if-statement that triggers if ``writeNNData`` is true.
A possible run configuration for the NLG system is:

```java -jar $PATH_TO_JAR $PATH_TO_DOMAIN $PATH_TO_PROBLEM -m 1000000 -t 18000000 -exp 10 -c NLG --level MEDIUM -e deadEnd -wf $PATH_TO_WEIGHT_FILE```

However, simply generating the data is not quite enough.
The json format of our newly generated file is slightly wrong, so the easiest way is to fix it by hand.
The first opening and the last closing curly bracket ``{}``, so the one surrounding the entire file, need to be changed into square brackets ``[]``.
Secondly, the last json object in the file has a comma at the end which needs to be removed.