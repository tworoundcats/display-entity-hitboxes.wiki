# Customization

## Toggling collision per display
In creative mode, right-click a display to toggle its collision on or off.

Under the hood this adds or removes the tag `deh_no_collision`. You can also set it yourself for compatibility with other mods or datapacks.

Displays with the tag have no collision but can still be targeted.

## Disabling a type entirely
Set `blockDisplayHitboxes` or `itemDisplayHitboxes` to `false` in the [config](Configuration).