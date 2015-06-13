## Basic Setup
Add the Tickrate Changer jar to your libraries (and libs folder) to start using the API.

If you want Tickrate Changer to be an optional feature, you just need to check if Tickrate Changer is installed before executing any method from Tickrate Changer.

`Loader.isModLoaded("tickratechanger")`

Now you just need to import `me.guichaguri.tickratechanger.api.TickrateAPI` whenever you want to use the API.

## Tickrate Changer API Methods

`TickrateAPI.changeTickrate(float ticksPerSecond)`

Let you change the client & server tickrate

Can only be called from server-side. Can also be called from client-side if is singleplayer.
***
`TickrateAPI.changeServerTickrate(float ticksPerSecond)`

Let you change the server tickrate

Can only be called from server-side. Can also be called from client-side if is singleplayer.
***
`TickrateAPI.changeClientTickrate(float ticksPerSecond)`

Let you change the client tickrate (if is multiplayer in client-side) or all connected clients tickrate (if is server-side or singleplayer client-side)

Can be called either from server-side or client-side
***
`TickrateAPI.changeClientTickrate(EntityPlayer player, float ticksPerSecond)`

Let you change a player tickrate.
Will only take effect in the client-side if the player is `Minecraft.thePlayer`.

Can be called either from server-side or client-side.
***
`TickrateAPI.changeDefaultTickrate(float ticksPerSecond, boolean save)`

Let you change the default tickrate.
This will not update the tickrate from the server/clients.

Can only be called from server-side. Can also be called from client-side if is singleplayer.
***
`TickrateAPI.changeMapTickrate(float ticksPerSecond)`

Let you change the map tickrate.
This will not update the tickrate from the server/clients

Can only be called from server-side. Can also be called from client-side if is singleplayer.
***
`TickrateAPI.isValidTickrate(float ticksPerSecond)`

Let you check if the tickrate is valid.

This is not checked by the other methods.

## Examples

    @SubscribeEvent
    public void hardcoreMode(PlayerEvent.ItemCraftedEvent event) {
        // Check if the item is null, if it is, stop.
        if(event.crafting == null) return;
        // Check if the item is a ItemBlock
        if(event.crafting.getItem() instanceof ItemBlock) {
            // Cast to ItemBlock
            ItemBlock ib = (ItemBlock)event.crafting.getItem();
            // Check if the item is a beacon block
            if(ib.getBlock() == Blocks.beacon) {
                // Change the map tickrate to 26.5
                TickrateAPI.changeMapTickrate(26.5F);
            }
        }
    }
Hardcore mode by crafting a Beacon Block
***
    @Subscribe
    public void postInit(FMLPostInitializationEvent event) {
        // Check if we have Tickrate Changer installed
        if(Loader.isModLoaded("tickratechanger")) {
            // Change the default tickrate to 18 without saving
            TickrateAPI.changeDefaultTickrate(18, false);
        }
    }
Changes the default tickrate to 15 when starting the game. Optional feature by using Tickrate Changer

## Questions?

Just message me in [Curse Forge](http://minecraft.curseforge.com/members/Guichaguri) or [Minecraft Forums](http://www.minecraftforum.net/members/Guichaguri).