# Introducing

In TIC-80 you can edit map, sprites and code. But in my game you can easily manipulate map. This is easy small tutorial how to make your own map.

## Map slot

In future my game will have dedicated map slot that you can will use in map editing. In settings you can clear your map if you will make it and set some parameters to entities. For now this feature is **unavalaible**.

# Editing
## Standart editing items

Now you can use TIC-80 tools to make a map: brush to set single tile, hand to drag map, clipping tool to copy, cut and paste a piece of map, fill tool to fill empty space or tiles of one category with another tiles, and tile choose to choose a tile that you want manipulate with. But my game isnt spawn player with simple code algorythms.

## Spawners

In bottom of sprite sheet you can see some tiles with letters. This is spawners. You can set it to spawn entities or a player:

---
* tile with P - player spawnpoint. Set atleast and maximum one. Player size is 16x16 pixels.

* tile with B - buckets dispenser spawner. **Should have an arrow to work**. Spawn two objects of water buckets dispenser Arrow using to decide wich side is be used to dispense a buckets of water.

* tile with T - trash bins dispenser. **Should have an arrow to work**. Spawn one object of trashbins dispenser. Arrow using to decide wich side is be used to dispense a trashbins.

* tile with I - incinerator. **Should have an arrow to work**. Spawn two objects (incinerators). Arrows also using to decide wich side is be used to incinerator entrance.

* tiles with arrows - addition tiles that you need place **from rigth of another spawner tile**.
---

## Force spawning

You able to turn **every** tile to object. This command is dedicated for this:

---
```
spawner_objects={{"tile under object ID","x","y","alpha","isCollision[true/false]","isPickable[true,false]"},{"second object etc etc"}}
```

---

All data entered here will be automatically executed!

## Commands

For now game uses some commands to decide how many items it should spawn. There is some:

---
* ``pset_blood=[quantity]`` Decide how many blood will be on map. By default is _400_.

* ``pset_trash=[quantity]`` Decide how many trash will be on map. By default is _100_.

* ``pset_loadingSkip=[false/true]`` Skips a loading. If its true then game will doesnt load blood, trash, entities and other objects. By default is _false_.

* ``pset_shellSpawner=[quantity]`` Set quantity of shell spawners. Every spawner spawn will spawn _7-14_ shells.
---