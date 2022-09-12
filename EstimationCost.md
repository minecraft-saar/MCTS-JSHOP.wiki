``EstimationCost`` contains an implementation for a ``CostFunction`` that uses Neural Networks in order to estimate costs instead of calculating them through the NLG system.
As such, it needs a pre-trained NN.
By default it takes ``trained_model.zip`` from the models folder, but alternatively the path to any other model can be passed to the program.
EstimationCost contains a copy of parts of the NLG system for direct comparison purposes, so if the NLG system receives any changes they should also be applied to the NLG system here.

# Fitting the program to new scenarios
A few things should be added or changed in case you wish to work with a new scenario.

First, the enum ``ScenarioType`` should receive a name for the new scenario.
This will be used during initialization of EstimationCost in order to determine the dimensions of the world.
Thus, in the initialization below ``// prepare NN and dimensions for this scenario`` the correct new model instance and dimensions need to be added in a new if-statement.

The other (possibly) needed change are the values of min and max, so the scaling parameters, above the initialization of EstimationCost.
These values describe the smallest and largest costs that can be found in the training data of the pre-trained NN.
They are needed because the NN only receives scaled data in order to keep the values in a fixed interval.
Min and max are thus used after predicting the costs in order to reverse the scaling and receive costs that are comparable to the costs of the NLG system.

These values can either be found after the training of a model when using the code of the [CostEstimation repo](https://github.com/minecraft-saar/cost-estimation).
They will be printed out after training, and alternatively can be acquired from the file that is generated there as well, scaler.json.
Either take the values from there and edit the default scaler parameters file in this repo, or copy the file scaler.json over as a whole.