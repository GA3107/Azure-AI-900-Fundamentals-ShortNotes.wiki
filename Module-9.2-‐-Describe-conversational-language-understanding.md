| **Concept**        | **Details**                                                                                                                                                         |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Utterances**     | Examples of user inputs that the application needs to interpret, such as commands or queries.                                                                       |
| **Entities**       | Specific items referred to in utterances, like "fan" or "light" in a home automation context. Entities can be generalized (e.g., "device") or specific (e.g., "fan").    |
| **Intents**        | The purpose or goal behind a user's utterance, categorized to define the action or response required, such as turning on a device or checking the weather.           |
| **Model Definition**| Combines intents and entities to create a model that predicts the intent and associated entities from user input, even if phrased differently from training examples. |
| **Example Application** | **Intent:** TurnOn <br> **Utterances:** "Switch the fan on", "Turn on the light" <br> **Entities:** fan (device), light (device) |
| **Fallback (None Intent)** | Handles utterances that don't match any defined intents, providing a generic response or escalating to further assistance. |

