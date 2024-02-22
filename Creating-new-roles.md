Before doing anything, discuss this with Sam. If he has already given approval, then do the following:

## Backend
* Create a file for the role in the roles folder named `game/role/<role>.rs`

#### In `game/role/mod.rs`:
* Add the role to the `roles!` macro
* If the role is control immune or roleblock immune, add to those functions
* If the role has suspicious or innocent aura, add to those functions

#### Elsewhere:
* Set their `EndGameCondition` in `game/end_game_condition.rs`
* Add to a role set in the `RoleSet::get_roles` function
* Add associated `game::tag::Tag`s, `game::chat::ChatMessage`s, `packet::ToClientPacket`s, and `packet::ToServerPacket`s
* game/settings.rs default exclusions

## Frontend
* Add the role to the RoleState type in `game/rolestate.d`
* Add the role to `resources/roles.json`
  - Remember to supply associated chat messages - this is for the wiki
* Handle any new chat messages in `game/ChatMessage.tsx` and `resources/styling/chatMessage.json` and add it roles in `resources/roles.json`
* Add tags
* Add any new packets to `game/packet.tsx` and `game/messageListener.tsx`
* Add language in `resources/lang/en_us.json` 
  - Wiki page
  - Priority wiki page
  - Chat messages
  - Tags
  - The role itself
* Add to `getRolesFromRoleSet` function in `game/roleListState.d.tsx`
* Add to `resources/excludedRolePresets.json`
* Create role-specific menu 
  - If only a small amount of information is required, create a small role-specific menu by editing the render function in `menu/game/gameScreenContent/RoleSpecificMenus/smallRoleSpecificMenu.tsx`.
  - If a larger menu is needed, create one in the `menu/game/gameScreenContent/RoleSpecificMenus/` folder and add it to `menu/game/gameScreenContent/RoleSpecific.tsx`
* Add the role to the Doomsayer menu in `menu/game/gameScreenContent/RoleSpecificMenus/LargeDoomsayerMenu.tsx`