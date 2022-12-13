# Changelogs
All the changelogs.

# 1.19.2-1.2.1
Items are not currently balanced and will be OP. If you play MC more seriously and have insight, please let me know what changes you want.
```diff
+ Added new block to convert Luxen to RF. It looks much like a capacitor, but uses red/cyan themes to match the original RF mods.
+ Added new block to convert Luxen to a Redstone signal. This currently has no texture and borrows its appearance from the RF block.
+ Added the ability to craft Forlorn decorative blocks.
+ Added the first functional Luxen block, which collects solar energy at a low rate based on apparent skylight.
+ Added a creative Luxen source which provides an infinite amount of energy.
+ Added a solid variation of the Conduit block that can be used for any scenarios where an airtight block is desired. This is a shapeless recipe with a conduit and a block of glass.
+ Conduits can now be waterlogged as one would have initially expected.
+ Added two new ingredients, Hardlight Shards and Binding Essence
+ Added the Hardlight Glass block, crafted with 9 Hardlight Shards.
+ Added Hardlight tools that can be crafted with two new ingredients coupled with diamond tools. They have 2/3rds the durability of Diamond tools but are lighter and faster.
+ Added the Luxen Reconstructor, which uses energy to repair Hardlight tools and items.
+ Added missing recipe for the Lumo Wand
+ Added hardlight armor variants.
* Conduits no longer block skylight (unless they are waterlogged).
* Fixed a mistake that could cause Light Capacitors to crash the game when attempting to rebuild the connection cache.
* All glass-based blocks no longer use the sound dedicated for hardlight glass.
* Fixed a bug causing Spirit Arc to require ammo that didn't actually exist.
* Improved the behavior of the Spirit Material system, resolving issues with things like carpets and trapdoors.
* Improved the display of Light tech tooltips in Jade.
* Fixed an error where some sounds were still stereo, resulting in them playing with infinite range without volume attenuation.
* Fixed a number of bugs causing dedicated servers to crash.
* Reduced the amount of crafted Luxen=>RF blocks from 4 to 2
* Reduced the amount of crafted Solar Luxen Generator blocks from 4 to 2.
- Temporarily removed the particles for Spirit Arc impacts. These were broken anyway.
```

# 1.19.2-1.2.0
```diff
+ New Forlorn Ruins themed decorative blocks exist! These will be craftable in the next update and are limited to Creative for now. They can be powered by Redstone to glow, or unpowered to display gray.
+ The core framework for Light technology is almost done! It works, but it is not entirely efficient. Still, it works! You can play with it in Creative mode. Expect Tech real soon.
+ Light Capacitors now have a texture.
+ Light Conduits have a new texture that matches the rest of the blocks in the same category.
* Light tech blocks and colorable Forlorn-themed blocks now have code to display in Jade.
* The Lumo Wand tool has been updated to interface with Forlorn-style blocks and can change their color scheme between blue and orange.
* The Lumo Wand can no longer manage the connection state of conduit blocks, and they are always automatic. Theoretically they should work with manual mode still, but the tech system does not recognize this fact and will cause the system to rebuild the list of connected technology, which can cause lagspikes.
* Fixed blocks that were not a full block tall to play the sound of the block beneath them (for example, placing a stone slab on top of a grass block would play a grass sound when walking on the slab).
* Fixed a bug causing Infested Deepslate to play a squishy sound when stepping on it.
* Fixed a mild oddity where normal glass would play the sound dedicated for solid Spirit Light (this block does not yet exist). Glowstone still shares this sound because it is a bit more rare.
* Fixed a bug causing Redstone Blocks to make a metallic sound. They now make a powdery sound.
* Datagen has changed and now uses a folder hierarchy for textures and models. If you made resource packs, you will need to review them.
* A new sound for connecting a conduit to a capacitor or other power source exists. Zap!
- Removed the sound on Light Capacitors.
```