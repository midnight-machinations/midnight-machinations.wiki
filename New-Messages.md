## Backend
#### Formatting
* The name of the message should be written in UpperCamelCase
* The fields of the message should be written in snake_case

#### In ``:
* 
*

## Frontend
#### Formatting
* The name of the message should be written in lowerCamelCase
* The fields of the message should be written in lowerCamelCase

#### In `client/src/resources/lang/en_us.json`:
* Add a key in the format "chatMessage.<yourChatMessage>": "<Your message text.>".

#### In `client/src/components/ChatMessage.tsx`:
* Add the type and its corresponding fields to export type ChatMessageVariant.
* Add a case in the export function translateChatMessage that translates the message.

#### In `client/src/resources/roles.json`
* If your message is related to specific role(s), add the message to the role's "chatMessages" field.

#### In `client/src/resources/styling/chatMessage.json`
<ul>
<li>Add what style the message should be./li>
<li>The various styles. The examples are listed are not the only messages that use the specified style.
  <ul>
    <li>"result": The style used for messages containing things like TI, attacks and block information.</li>
    <li>"special": The style used typically used messages that update you on the current state of your abilities, e.g. the message at the beginning of each night that tells a engineer about the state of their trap.</li>
    <li>"important": The style of the messages that say when a player died and when a phase is fast forwarded.</li>
    <li>"center": Can be combined with other styles, will center the message</li>
    <li>"discreet": The style used for whispers. Not recommended.</li>
    <li>"warning": The style of the message that tells you that you died. Not recommended.</li>
    <li>"target": The style that </li>
    <li>"trial": The style of the player voted xyz messages use and the style of messages sent when game ends, listing whether a player won or lost</li>
    <li>"phase-change": The style that phase change messages use. Don't use this.</li>
  </ul>
</li>
</ul>

