This is mostly just to keep track of it for myself, because I can forget, and have.


`round.phase` =
| VARIABLE | DESCRIPTION |
| -- | -- |
| `pregame` | Players are in the lobby, waiting for the host to click start game |
| `choose rules` | The sysadmin hasn't hit "OnBoard Employees" yet. Could be either choosing challenge, setting up rules, or defining bugs |
| `add bugs` | The sysadmin has finished with rules and is now adding bugs. Only SysAdmins see this phase.  |
| `create password` | The guessing has begun! |
| `crashed` | Someone crashed the server. Waiting for SysAdmin to click next round. |
| `FINAL ROUND` | This is the FINAL ROUND. You may be cracking passwords or reading instructions. |
| `GAME OVER` | The game has ended. We're just gonna show you the scores and a summmary of what happened. |

`attempt.result` =
| VARIABLE | DESCRIPTION |
| -- | -- |
| `failed` | Your password attempt failed. It could be that it violated a rule, or it wasn't a match with the list, or someone else got to it first. |
| `success` | Your password worked and you got points |
| `crash` | This password crashed the server |
