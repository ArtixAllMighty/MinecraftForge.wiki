# Adding a SurvivalTab to your mod :

# 1. Instantiate a new SurvivalTab
### Things your SurvivalTab needs
* a name : used to display the name when moused-over. (will be prefixed with "guiGroup." for unlockalized name)
* an ItemStack OR ResourceLocation to draw an icon for the tab
* a Class<? extends GuiContainer> to be registered too. (aka, when opening that gui, it will show your tab. probably will always be GuiInventory)
* two methods that will automaticly implemented : onTabClicked and getTabContainer

onTabClicked determines what happens when you click your tab. you almost 100% of the time want to send a packet to the server here to open your gui.

getTabContainer only determines what gui class this tab needs to be drawn in front of.

			new SurvivalTabs("crafting_gui", new ItemStack(Blocks.CRAFTING_TABLE), GuiInventory.class) {
				@Override
				public void onTabClicked(EntityPlayerSP player) {
					NETWORK.sendToServer(new OpenMyGuiClass());
				}
				@Override
				public Class<? extends GuiContainer> getTabContainer() {
					return GuiMyGuiClass.class;
				}
			};
# 2.register it

wait what ? instantiating automaticly registers it ? sweet !   
next step please !!

# 3.Create a continuity
to prevent creating near-duplicates of your tab to append one to the survival inventory, and one to yours, just call :  
`SurvivalTabs.createContinuity(GuiInventory.class, GuiCrafting.class); `

this will copy the list from the guiinventory with all registered tabs (other mods included) to your gui creating the illusion of a continues gui.

