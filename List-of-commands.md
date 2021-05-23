Note: this is the default command list. Confirm with the server operators that their version of biffBot uses this list. This also assumes your bot uses `?` as a prefix.

# General
| Command  | Description                                  | Examples                         |
|----------|----------------------------------------------|----------------------------------|
| about, a | Show info about the bot                      | `?a`                             |
| help, h  | Link to the bot's command list               | `?h`                             |
| feedback | Send feedback about the bot to the developer | `?feedback This bot is cool!`    |

# Profiles
| Command              | Description                                                                                                                                                                       | Examples                                           |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------|
| profile, p, whois    | Show the profile of a user. By default, shows the profile of the user that called the command. You can lookup a user by their display name, their Username#0000, or by @ing them. | `?p` `?whois ArmsPlayer#2021` `?profile morganite` |
| flair, f             | Set the flair on your profile. Formatting supported. Maximum 64 characters.                                                                                                       | `?flair I love ARMS!` `?f Ready, Set, **FIGHT!**`  |
| friendcode, fc       | Set the Nintendo Switch friend code on your profile. Must be in the format `SW-####-####-####`.                                                                                   | `?fc SW-1234-5678-9012`                            |
| rank, r              | Set your rank on your profile. Must be in between 0-20.                                                                                                                           | `?r 10`                                            |
| region, reg          | Set your region on your profile. Must be a 3 letter code, which is defined in `?reglist`.                                                                                         | `?reg NAE`                                         |
| regionlist, reglist  | List the available regions for `?reg`.                                                                                                                                            | `?reglist`                                         |
| input, i             | Set your input method on your profile. Must be in between 0-5, which is defined in `?ilist`.                                                                                      | `?i 3`                                             |
| inputlist, ilist     | List the available regions for `?reg`.                                                                                                                                            | `?ilist`                                           |
| color, c, colour     | Set the color used with your profile. Must be a hexadecimal.                                                                                                                      | `?color deadbe` `?c fffe3c`                        |
| main, m              | Set your main on your profile. Must be in between 0-15, which is defined in `?fighters`.                                                                                          | `?m 1`                                             |
| second, 2nd          | Set your main on your profile. Must be in between 0-15, which is defined in `?fighters`.                                                                                          | `?2nd 2`                                           |
| fighters, characters | List the available fighters for `?main` and `?2nd`.                                                                                                                               | `?fighters`                                        |
| clear, clr           | Clear your profile.                                                                                                                                                               | `?clr`                                             |