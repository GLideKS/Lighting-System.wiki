Before starting, you'll require **at least basic lua knowledge** do follow these steps, please reffer to [Lua (SRB2 Wiki)](https://wiki.srb2.org/wiki/Lua) in order to learn about this programming language and SRB2's functions and features.

_However, feel free to copy any code shown here and give it some trial and error._

On this guide, we're using a lot the term ["Corona"](https://wiki.srb2.org/wiki/Corona) which is generally used to refer these lights back in [SRB2 Final Demo](https://www.wiki.srb2.org/wiki/Version_1.09.4)

# First steps

Make a blank lua script file, it could be inside your addon or just standalone.

To define and register an object to make it have a corona, we're using a table named `LightObjects` which tells Lighting System which objects will gonna have a corona.

We must make sure this table exists globally first, so in your first line of your script must have the following code:

```lua
if not LightObjects then rawset(_G, "LightObjects", {}) end
```
# Defining the object

Your object must exists first. In case to apply it to a custom object and want to create one, please refer to [Custom Object Tutorial](https://wiki.srb2.org/wiki/Custom_Object_tutorial/Basic_knowledge) in order on how to make your custom object.

For this example, we're giving a corona for `MT_BLUECRAWLA` (Blue Crawla). This is a basic usage of how the definition looks like:

```lua
if not LightObjects then rawset(_G, "LightObjects", {}) end

LightObjects[MT_BLUECRAWLA] = {
    color = SKINCOLOR_BLUE,
    scale = FU,
    alpha = FU
}
```

`color`, `scale`, and `alpha` are fields available to use for Lighting System, and lets you specify visual properties for the corona. However, writing some of these values are not mandatory since Lighting System fields has default values.

For example, `scale` and `alpha` has by default FRACUNIT or `FU` in short, so I don't need to write it up in the table.

[See usage and more in List of available fields](https://github.com/GLideKS/Lighting-System/wiki/List-of-available-fields)

Now open SRB2 and load Lighting System and your script. With this example, this is how it looks in game:

<img width="320" height="200" alt="crawla1" src="https://github.com/user-attachments/assets/2b63b887-4a3a-4cd8-9277-aed7e51d6b0b" />

Nice! we made our first light for our object. But wait! we could make it more interesting. let's modify it a bit.

```lua
if not LightObjects then rawset(_G, "LightObjects", {}) end

LightObjects[MT_BLUECRAWLA] = {
    color = SKINCOLOR_BLUE,
    flicker = true,
    floorlight = true
}
```

`flicker` will make the corona always flicker (duh!), and `floorlight` will make the object spawn another corona but on the ground and as a splat instead.

In-game:

<img width="320" height="200" alt="srb20025" src="https://github.com/user-attachments/assets/abee159b-21e1-402e-b9fd-dff379fc77e2" />

And that's it! congratulations you've made your first corona for your object. You can always take a look in [Vanilla.lua](https://github.com/GLideKS/Lighting-System/blob/main/src/Lua/Definitions/Vanilla.lua) for better references to see how definitions are made.