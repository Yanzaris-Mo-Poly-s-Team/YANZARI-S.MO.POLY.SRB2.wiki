|⚠️The page has missing content; please add the missing content or wait for someone else to add it|
|:------:|

# What is YMP?
***YMP (Yanzari's Mo Poly)*** is the mod itself;\
everything the mod does is within it.
YMP is internal and private;\
it controls the Mod and many other things!

# What happens if I access YMP?
When we say "Access YMP," we're referring to Yanzari's Mo Poly Table;\
it controls everything in the mod, internal things, etc.\

If you were to attempt to access Yanzari's Mo Poly Table (YanzMoPoly),\
you would receive an error, but... internally, YanzMoPoly is a decoy,\
and the one that truly handles Yanzari's Mo Poly is ***Yanzari's Mo Poly: File Manager***.

# Functions of Yanzari's Mo Poly Table
Yanzari's Mo Poly Table will be represented with YMP.\
This is a ****private API****; the related public API is ***YMKP (Yanzari's Modding Kit Poly)***.\
"Name | Type" means that you must use the specific type; this is only for documentation purposes.\
You should use something that returns this specific type and put it in the function.\
Arguments between [ and ] mean that it is optional.
Arguments between `*` and `*` mean that it is mandatory in certain cases.

## `YMP:Init()` -> `Null`
The Method that Starts YMP

## `YMP:VR()` -> Class `YanzMoPoly:Vr_Config`
The mod retrieves VR information and creates a class called YanzMoPolyVrConfig.\
Within that class, there are things like...\
whether VR is enabled and other VR settings, but it only works on SRB2 VR.\
There are only a few functions here because I'm going to add more!

### `YMP:VR():IsVREnabled()` -> `Boolean`
Returns whether VR is enabled in SRB2 VR.

### `YMP:VR():IsSRB2VR() -> `Boolean`
Returns whether SRB2 Vr is running.

## `YMP:AddHook(customname : string,name : string,func : function*, extra*)` -> `Nil`
Add a hook to YMP;\
the addhook from srb2 does the same thing, but the YMP one is more manageable.

## `YMP:RemoveHook(customname : string,name : string)` -> `Nil`
Remove a Hook from YMP

## `YMP:EditHook(CustomName1 : string,CustomName2 : string,Name : string)` -> `Nil`
Change Hook's name!

## `YMP:Manager(name : string)` -> class `YanzMoPoly:Manager`
This is not the File Manager; it only manages some values.\
manager is a class of type YanzMoPolyManager.

### `manager:Add(name : string,value : any)` -> `Null`
Give the manager a name and a value.

### `manager:Edit(name : string,newvalue : any)` -> `Null`
Edit a Manager Value

### `manager:Remove(name : string)` -> `Null`
removes a value from the Manager

### `manager:Exists([name : string])` -> `Boolean`
checks if the Manager exists, if name is entered, checks if name exists in the Manager.

## `YMP:AddSkin(skinname : string)` -> class `YanzMoPoly:Skin`
Adds a valid skin to the YMP so that it can manipulate it.
If the name is not a valid skin, it throws an error and returns `Null`.

## `YMP:GetSkin(skinname : string)` -> class `YanzMoPoly:Skin` or `Null`
If you pass a valid skin name, it return its class;\
otherwise, it returns `Null`.

## `YMP:IO(name : string)` -> class `YanzMoPoly:Io`
You get the io class from the mod,\
which allows you to access external files in the mod, here: ympio is an object of the Io class.

### `ympio:OpenLocal(path : string,mode : string[,storage : boolean])` -> class `YanzMoPoly:IoFile`
Returns an IO file from Yanzari's Mo Poly.\
If `storage` was `true`, it means the file is a container file (a kind of `.zip` file).\
If `storage` is set to `false`, it is not a container file.

Here,\
file is an object of the `YanzMoPoly:IoFile` class.

#### `file:Write(...)` -> `Null`
Write something in the file.

If you exceed the 1MB limit of `SRB2 Lua`, it will throw an error.

If the file is a container, it takes the overflowing file and places it in another file, like this:\
`file_[name]_x.dat`

`x` in this example is a number.

#### `file:Type()` -> `String`
It gives you a String; if the file is closed, it says "Closed";\
if the file is open, it says "Open".

#### `file:Read(mode : string)` -> `String`
It attempts to read the file;

if it fails, it throws an error;\
if it succeeds, it returns what it read.

#### `file:Close()` -> `Null`
close the file

---
> There will be new functions here soon.