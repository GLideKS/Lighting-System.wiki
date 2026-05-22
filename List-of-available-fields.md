These fields are intended to be used with `LightObjects` table. example:

```lua
LightObjects[MT_BLUECRAWLA] = {
    color = SKINCOLOR_BLUE,
    flicker = true,
    floorlight = true
}
```

| field | type | description | default value |
| ------------ | ------------ | ------------ | ------------ |
| color | `int skincolor` or `string translation` | sets a desired color for the corona via [translation](https://wiki.srb2.org/wiki/Translations) or [skincolor](https://wiki.srb2.org/wiki/list_of_skin_colors) | object's color or `SKINCOLOR_SILVER`
| scale | `fixed_t` | gives a desired scale for the corona. this field is equivalent of `mobj_t.scale` | `FRACUNIT`
| alpha | `fixed_t` | gives a desired level of translucency for the corona. this field is the equivalent of `mobj_t.alpha` | `FRACUNIT`
| floorlight | `boolean` | spawns an additional corona but this time in the floor and as a splat. Take in mind it doesn't adjust according to the floor's slope. | false
| flicker | `boolean` | makes the corona always flicker | false
| states | `boolean` or `table` | Allows the corona to only show on specific states of the object.<br><br>Example: `states[S_POSS_RUN1] = true`<br><br> You can also use it as a table and give `color`, `scale` or `alpha` to use one of these visual properties on the matching state instead.<br><br>Example = `states[S_POSS_RUN1] = {color = SKINCOLOR_RED, scale = FU/3, alpha = FU/2}`<br><br>`sprite` subfield allows the corona also check for the sprite as well to show.<br><br>Example: `states[S_POSS_RUN1] = {sprite = SPR_POSS}` | `N/A`
| postthink | `boolean` | Makes the corona's movement be handled in a [PostThinkFrame](wiki.srb2.org/wiki/Lua/Hooks#PostThinkFrame) movement instead. Only turn this on if your corona has a delay to catch up the object. Used by `MT_METALJETFUME` in Lighting System. | false