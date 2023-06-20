# General Overview

## Bot creation

The first step is to register the bot by making a post request to `/bot/new/`. The argument BotRequestDTO must contain the name and the force_overwrite condition of the bot

The second step is to initialize the bot with a post request to `/bot/{name}/initialize`. The argument BotDTO


## Bot training

/bot/{name}/train/


## Predictions

/bot/{name}/predict/