# Enable
One funny feature of MCA is the AI based conversation. For privacy reasons, it is disabled by default. Enable it in the config:
```json
"enableVillagerChatAI": true,
```

Then, the AI waits until the player starts a conversation by saying the name of the villager out loud. E.g.
```
Hi Carl, how are you?
```
You do not need to care about lower/upper case nor accents.

Once a conversation is started you can talk without mentioning the name.

The AI is limited in terms of memory and environment. They know their personality, the players achievement and their approximate surrounding, but that's about it. Asking about how they like your house for example will result in fancy, but completely guessed responses. Same with memory, they only remember the last ~2000 words of your conversation.

To stop a conversation, just leave.

Do not share sensitive information, and keep in mind that everything you say may be used for evaluation or training.

# Increase Conversation Limit
The AI is expensive, and therefore is limited.
You can easily extend that limit:
* Make sure to have 7.4.0 (no release canditate) installed!
* Head over to https://www.patreon.com/conczin/membership and select the `Fund the AI` pledge.
* Then, ingame, type `/mca verify your@email.com`, using the same email as you use to login to Patreon
* Enjoy a much higher limit!
* If something fails, feel free to ping me on Discord at Conczin#0464