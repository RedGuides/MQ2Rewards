---
tags:
  - datatype
---
# `RewardItem`

<!--dt-desc-start-->
Gives information about the specified reward, including number of options, items, and availability. (must specify reward, e.g. `Rewards.Reward[1].Text`)
<!--dt-desc-end-->

## Members
<!--dt-members-start-->
/// member | string Text
Returns name of the indicated reward if available; else NULL
///

/// member | bool Selected
Returns TRUE if indicated reward is available and selected; else FALSE
///

/// member | bool Select
Selects the specified reward. TRUE if available and able to select; otherwise FALSE.
///

/// member | bool Claim
Claims the specified reward if available and option (if any) selected. TRUE if able to claim; otherwise FALSE
///

/// member | int Options
Returns number of options for the specified reward if available. Otherwise NULL.
///

/// member | RewardOption Option[#|name]
Returns the appropriate option by index or name; else returns NULL
///

/// member | int Items
Returns number of items (right-side list) for the specified reward and selected option if available. Otherwise NULL.
///

/// member | RewardOptionItem Item[#|name]
Returns the appropriate item by index or name; else returns NULL
///

<!--dt-members-end-->

## Examples
<!--dt-examples-start-->
`${Rewards.Reward[1].Text}`  
`${Rewards.Reward[3].Item[2]}`
<!--dt-examples-end-->

<!--dt-linkrefs-start-->
[bool]: ../macroquest/reference/data-types/datatype-bool.md
[int]: ../macroquest/reference/data-types/datatype-int.md
[rewardoption]: datatype-rewardoption.md
[rewardoptionitem]: datatype-rewardoptionitem.md
[string]: ../macroquest/reference/data-types/datatype-string.md
<!--dt-linkrefs-end-->
