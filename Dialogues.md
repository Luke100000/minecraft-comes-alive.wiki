Dialogues consist of questions, answers, results, and actions.

# Question
Asked by the villager
* Has a unique id and contains a list of answers.
* can have a group, relevant later.
* can be flagged as auto, which currently automatically selects the first answers. Necessary to reuse an answer.
* can be marked as silent, which prevents the villager from saying this phrase out loud.

# Answer
Possible answers for the player
* Has a name, unique across the question.0.
* Has a list of constraints required to make this answer available
* Has a list of results

# Result
Possible outcomes caused by an answer
* Has a base chance
* A list of conditions where each has an additive `chance` modifier, and one or more predicates (see gift type).
* Has a flag on whether to apply fatigue
* Has a map of actions

# Action
Actions performed for a result
* `next` define the next question
* `positive` grant hearts and mood
* `negative` does the opposite
* `command` passed to the CommandHandler. This is more dev-related.

## Examples
Take a look at the [MCA dialogues](https://github.com/Luke100000/minecraft-comes-alive/tree/1.18/common/src/main/resources/data/mca/dialogues).