# General Overview

## Bot creation

The first step is to register the bot by making a post request to `/bot/new/`. The argument BotRequestDTO must contain the name and the force_overwrite condition of the bot

The second step is to initialize the bot with a post request to `/bot/{name}/initialize`. The argument BotDTO contains the bot contexts/states, entities and intents.


## Bot training

Each bot context contains a set of intent references, which reference to the subset of the bot intents that can be triggered from that context. Therefore, each context stores a neural network in charge of predicting the user input's intent. We need a NN for each context so that the prediction labels (i.e. the intents) and the training data (i.e. the intent's training sentences) are specific for each context.

To train the bot (i.e. to train the contexts NNs), make a post request to `/bot/{name}/train/`. The argument ConfigurationDTO contains the NNs and training parameters.

EXPLICAR PROCESO DE ENTRENAIMENTO (REEMPLAZO DE ENTITIES...)


## Predictions

/bot/{name}/predict/

EXPLICAR PROCESO DE PREDICCION............