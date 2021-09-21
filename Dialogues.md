Dialogues consist of questions, answers and actions.

# Question
* Has a unique id and contains a list of answers.
* can have a group, relevant later.
* can be flagged as auto, which currently automatically selects the first answers. Necessary to reuse an answer.
* can be marked as silent, which prevents the villager from saying this phrase.

# Answer
* Has a name, unique across the question.
* Has a base chance and an additive random chance, as well as a base hearts impact.
* `bonusChance` interpolates between `bonusChanceMinHearts` and `bonusChanceMaxHearts` and can be used to give bonus for well known villagers. Default is 0.
* A list of conditions which each having an additive `chance` modifier, `hearts` modifier, and one or more predicates (see gift type).
* A list of actions (`next`, may get renamed) which is chosen based on the final chance. The event with the highest met threshold is chosen.

# Action
* Has a threshold, where 0.0 is always met
* Can have an id of the next question followed by the given answer. If the question does not exist, the phrase is sayed and the menu is closed. Can also be a group, where a random question from that group is chosen.
* Can be flagged as a success or fail, which determimines if hearts/mood get affected.
* Can have an command, which is passed to the CommandHandler.

# Example
This example makes no sense and is just a reference
```json
[
  {
    "id": "test",
    "group": "chat",
    "auto": true,
    "silent": true,
    "answers": [
      {
        "name": "chat",
        "chance": 0.75,
        "chanceRandom": 1.0,
        "bonusChance": 0.3,
        "bonusChanceMinHearts": 50,
        "bonusChanceMaxHearts": 150,
        "hearts": 4,
        "conditions": [
          {
            "chance": -0.25,
            "hearts": 0,
            "personality": "stubborn"
          },
        ],
        "next": [
          {
            "id": "chat.fail",
            "threshold": 0.0,
            "fail": true
          },
          {
            "id": "chat.success",
            "threshold": 1.0,
            "success": true
          }
        ]
      }
    ]
  }
]
```

# Lang
And here is the respective lang file.
```json
"dialogue.test: "Hi!",
"dialogue.test.chat: "chat",
"dialogue.chat.success": "Man, cookies and milk does sound delicious right now.",
"dialogue.chat.fail": "Did you seriously just say that?",
```