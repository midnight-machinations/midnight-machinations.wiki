## Backend
#### Formatting
* The name of the message should be written in UpperCamelCase
* The fields of the message should be written in snake_case

#### In `server/src/game/chat/chat_message_variant.rs`:
* Add the message and its info as an enum variant.
* If your chat message contains fields with underscores, i.e. `player_ref`, you need to put `#[serde(rename_all = "camelCase")]` above its enum variant so the frontend receives the data in camelCase.

#### Misc:
* If the message is a message players should receive at the end of night, it should be sent to the player via `player_ref.push_night_message(game, ChatMessageVariant::<YourMessage>{<fields>})`.
* If the message is being sent to a <a href="https://mafia.jackpapel.com/wiki/standard/chatGroup">chat group</a>, it should be sent via `game.add_message_to_chat_group(<group>, ChatMessageVariant::<YourMessage>{<fields>})`. (Note All is a chat group).
* If the message is sent to individual players and is not an end of night message, it should be sent to the player via `player_ref.add_private_chat_message(game, ChatMessageVariant::<YourMessage>{<fields>})`.

## Frontend
#### Formatting
* The name of the message should be written in lowerCamelCase
* The fields of the message should be written in lowerCamelCase

#### In `client/src/resources/lang/en_us.json`:
* Add a key in the format `"chatMessage.\<yourChatMessage\>": "\<Your message text.\>"`.

#### In `client/src/components/ChatMessage.tsx`:
* Add the type and its corresponding fields to the `export type ChatMessageVariant` type.
* Add a case in the `export function translateChatMessage` function that translates the message.

#### In `client/src/resources/roles.json`
* If your message is related to specific role(s), add the message to the role's `.chatMessages` field.
* This will add the messages to its wiki page.

#### In `client/src/resources/styling/chatMessage.json`
* Add what style the message should be.
* **Styles**
  * `result`: The style used for messages containing things like TI, attacks and block information.
  * `special`: The style used typically used messages that update you on the current state of your abilities, e.g. the message at the beginning of each night that tells a engineer about the state of their trap.
  * `important`: The style of the messages that say when a player died and when a phase is fast forwarded.
  * `center`: Can be combined with other styles, will center the message
  * `discreet`: The style used for whispers. Not recommended.
  * `warning`: The style of the message that tells you that you died. Not recommended.
  * `target`: The style that is used for telling players and insiders what the player selected for their ability. Not recommended.
  * `trial`: The style of the player voted xyz messages use and the style of messages sent when game ends, listing whether a player won or lost
  * `phase-change`: The style that phase change messages use. Don't use this.
