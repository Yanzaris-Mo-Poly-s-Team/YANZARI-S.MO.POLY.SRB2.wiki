Here is the YMKP (Yanzari's Modding Kit Poly)\
A Modding Development Kit for Yanzari's Mo Poly, ready for you to use!

You can mess with it a lot.

You can change some things about certain characters...\
this depends on which version of Yanzari's Mo Poly you're playing.

---

# Functions
Here are all the functions of Yanzari's Modding Kit Poly.
> Or... at least only the ones I was able to document.

## `YMKP:AddSpace(string name)` -> `class YMKP:Space`|`Null`
Adds a modding space,\
or `Null` if it already exists.

### `Mod:Init(function func)` -> `Null`
When Yanzari's Mo Poly Starts, It Runs.

The function has only 1 argument:
  * [API](https://github.com/Yanzaris-Mo-Poly-s-Team/YANZARI-S.MO.POLY.SRB2/wiki/_Yanzari's-Modding-Kit-Poly's-API): an API to modify Yanzari's Mo Poly

The function can use `self`,\
however `self` has a special behavior.

`self` is a table (persistent per session) that can store data.\
`self` saves any data that is placed in it, and you can retrieve this data in other hooks (in `Mod:Hook`) or in `Mod:Exit`.
> `Mod`: `YMKP:Space` class.

### `Mod:Hook(string hookname, function func, any extra)` -> `Null`
Adds a Hook, works with all SRB2 hooks.

The function has only 1 argument:
  * [API](https://github.com/Yanzaris-Mo-Poly-s-Team/YANZARI-S.MO.POLY.SRB2/wiki/_Yanzari's-Modding-Kit-Poly's-API): an API to modify Yanzari's Mo Poly

The function can use `self`,\
however `self` has a special behavior.

`self` is a table (persistent per session) that can store data.\
`self` saves any data that is placed in it, and you can retrieve this data in other hooks (in `Mod:Init`) or in `Mod:Exit`.
> `Mod`: `YMKP:Space` class.

### `Mod:Exit(function func)` -> `Null`
This runs when SRB2 is about to shut down.

The function has only 1 argument:
  * [API](https://github.com/Yanzaris-Mo-Poly-s-Team/YANZARI-S.MO.POLY.SRB2/wiki/_Yanzari's-Modding-Kit-Poly's-API): an API to modify Yanzari's Mo Poly

The function can use `self`,\
however `self` has a special behavior.

`self` is a table (persistent per session) that can store data.\
`self` saves any data that is placed in it, and you can retrieve this data in other hooks (in `Mod:Hook`) or in `Mod:Init`.
> `Mod`: `YMKP:Space` class.

## `YMKP:GetSpace(string name)` -> `class YMKP:Space`|`Null`
Retrieves an existing Modding Space (if it's not private);
if it's private or doesn't exist,
returns `Null`.

## `YMKP:SetPrivateSpace(string name)` -> `Boolean`
Set a space as Private.
  * true: if it worked.
  * false: If it didn't work.

---

> —Yanzari