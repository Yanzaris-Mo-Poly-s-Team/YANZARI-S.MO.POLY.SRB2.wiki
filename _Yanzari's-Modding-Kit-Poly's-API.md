|⚠️The page has missing content; please add the missing content or wait for someone else to add it|
|:------:|

Here is the API for functions from Yanzari's Modding Kit Poly.
It has all the functions that Yanzari's Mo Poly allows you to access.

---
# Functions
Here are all the API functions.
Text between "[" and "]" means optional.

## `API:GetLibrary(string name)` -> `YMKP:Library`|`Null`
  Returns a library if it exists,\
  returns `Null` if it does not exist.
  
  |All Valid Libraries|Description|
  |:-----------------:|:---------:|
  |`input/output`|a file system|
  |`yanzmopoly`|The Yanzari's Mo Poly library, where you can use and modify everything that Yanzari's Mo Poly exposes.|
  |`math`|a library of complex mathematics.|
  |`string`|messing with strings in a complex way.|
  |`bytes`|A byte library where you can modify and change bytes.|
  |`bits`|A bit library where you can easily manipulate bits.|
  |`array`|Create arrays easily, in a simple and practical way.|
  |`class`|a Class library.|
  |`schedulers`|He can accomplish things within a given time.|
  |`basic`|Here is the basic YMKP library.|
  |`json`|You can read and write JSON.|
  |`hud`|You can change the HUD.|
  
## `API:Log()` -> `YMKP:Log`
  returns a Log library
  
### `API:Log():Print(string msg[, YMKP:Player player])` -> `Null`
  prints `msg` to the SRB2 console
  If `player` is provided, print only for that player.
  
### `API:Log():PrintFormated(string msg,any ...[, YMKP:Player player])` -> `Null`
  prints `msg` formatted with the arguments to the SRB2 console
  If `player` is provided, print only for that player.

---