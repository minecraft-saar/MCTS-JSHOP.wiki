``EstimationCost`` contains an implementation for a ``CostFunction`` that uses Neural Networks in order to estimate costs instead of calculating them through the NLG system.
As such, it needs a pre-trained NN.
By default it takes ``trained_model.zip`` from the models folder, but alternatively the path to any other model can be passed to the program.
EstimationCost contains a copy of parts of the NLG system for direct comparison purposes, so if the NLG system receives any changes they should also be applied to the NLG system here.

# Fitting the program to new scenarios
A few things should be added or changed in case you wish to work with a new scenario.

First, the enum ``ScenarioType`` should receive a name for the new scenario.
This will be used during initialization of EstimationCost in order to determine the dimensions of the world and the number of special structures that may appear.
Thus, in the initialization below ``// prepare NN and dimensions for this scenario`` the correct new model instance, dimensions and number of different structures need to be added in a new if-statement.

You also need to make sure to have an appropriate json scaler file (such as ``scaler.json`` in the models folder), which is needed to undo the data scaling that the model internally uses.
The min and max value of the scaler describe the smallest and largest costs that can be found in the training data of the pre-trained NN.
They are needed because the NN only receives scaled data in order to keep the values in a fixed interval, so the scaling needs to be reversed on all output produced by the model.
You can change the min and max values in the given scaler file by replacing them with the values that are output after training when using the code of the [CostEstimation repo](https://github.com/minecraft-saar/cost-estimation).
Alternatively, you can either copy the scaler file that is produced by that training over or give the program the path to it using the ``-scp PATH`` option.