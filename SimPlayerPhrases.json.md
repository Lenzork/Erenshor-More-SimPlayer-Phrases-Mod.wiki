## Phrase
This defines the text that the SimPlayer will shout. You can use variables to make it more dynamic. Here's a list of them

| **Variable Name** | **Variable Value**                                      |
|-------------------|---------------------------------------------------------|
| %item%            | The name of the last item, that the player received     |
| %questname%       | The name of the last quest, that the player completed   |
| %playername%      | The name of the local player that is currently playing  |
| %playerlevel%     | The level of the local player that is currently playing |

## Event
This defines WHEN the Phrase will be send into the chat. Here's a list of them

| **Event** | **Value**                             |
|-----------|---------------------------------------|
| 0         | When the Player is leveled up         |
| 1         | When the Player is killed             |
| 2         | When the Player is Revived            |
| 3         | When the Player has completed a quest |
| 4         | When the Player has received an item  |

## ChanceToReact
This defines the chance in % that the phrase will be sent when the event happens.

* When the value is `1` then there's a `100%` chance that this phrase will be sent when the event happens. (Always)
* When the value is `0.5` then there's a `50%` chance that this phrase will be sent when the event happens. (50% of the time)
* When the value is `0.36` then there's a `36%` chance that this phrase will be sent when the event happens. (36% of the time)
* When the value is `0` then there's a `0%` chance that this phrase will be sent when the event happens. (Never)