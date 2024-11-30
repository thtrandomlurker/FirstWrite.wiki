# Creating Modules

This will cover the creation of a module slot from scratch, detailing required files and the locations they belong

## Setting up the Workspace

Begin by making a new folder for your DLC, I like to follow the naming `PJDXDLC(CHR)(MDLID)(DLCID)`

For example, if I were making a len module, using module slot 350, and just for fun i wanted to base it at 50
I would make the folder `PJDXDLCLEN350050`

I'd recommend copying the sce_sys folder and icon0.png from an existing DLC, as it doesn't *really* check it when running the game, but it does need to be there

Next, inside your folder make a folder called "rom", and inside that folder, a folder called "data"

Now the basic structure of your DLC folder is complete.

## Porting the Models

This requires you to have some previous knowledge of porting models to F series games, Even better if you have knowledge of porting to F2nd.

I'll cover the basics for now, not including the process of preparing the model such skinwrapping or constraints.

To start, I'd recommend copying bone_data.bon from X into the root of where your DLCs are (i.e., for Vita3K it would ux0/addcont/PCSE00867 within your storage folder (for JPN it would be ux0/addcont/PCSG00683)

If you can't find it, look inside data.psarc, there's many tools available which can unpack it.

![image](https://github.com/user-attachments/assets/3cdd712e-49ba-4316-b636-fd5affbd1165)

Afterwards create a configuration in MMM using this bone_data.bon

![image](https://github.com/user-attachments/assets/4654f608-aaff-4c29-8aab-e0e502961736)

Next, copy an object farc from the game to use as a basis for the new model, and unpack it using farcpack.

Then rename the folder and the files inside to your desired object name. i.e. you used lenitm001 as your base, change it from lenitm001 to your character's name in all files. i.e.

```
lenitm001/
    lenitm001.osd
    lenitm001.osi
    lenitm001.txd
    lenitm001.txi
```

Might become

```
mychara/
    mychara.osd
    mychara.osi
    mychara.txd
    mychara.txi
```

Now you'll simply open mychara.osd inside MMM, replace it with your already prepared model, then right-click mychara.osd and select `Convert triangle strips to triangles` as triangle strips crash in both X and F2nd

Also update the object name inside mychara.osd to match, i.e. `MYCHARA__DIVSKN`

Now you can save your object and pack the farc, deleting the original farc

Note, if you're porting from another diva game, you can simply open the model, change the format to X, update the object name to be in uppercase, and export (right-click the objset -> export) to a folder with the same object name (i.e. you're porting mikitm050 from AFT, you save it to a folder mikitm050 with the name mikitm050.osd)

If your model(s) use osage (real-time physics) you'll need to port the skin parameter as well, otherwise X will get stuck when trying to load it.

At this point the model is ready to load in-game

## Adding icon sprites

Since X requires sprites for modules to be present, until you get to making sprites, borrow them from an existing module.

There are two required sprites for modules, spr_mdl_thmb(MDLID)l.farc and spr_mdl_thmb(MDLID)s.farc

To ensure the sprites work, copy sprites from an existing module, then rename them such that the thmb(MDLID) matches your module id

In this example's case, i'd copy `spr_mdl_thmb000l.farc` and `spr_mdl_thmb000s.farc` and rename them to `spr_mdl_thmb350l.farc` and spr_mdl_thmb350s.farc`

Next, open up the farc in MMM, and change the file names inside to match the new IDs, i.e. `spr_mdl_thmb000l.spr/spi` becomes `spr_mdl_thmb350l.spr/spi`

Now save and reopen the farc to ensure the changes persist

Next, open the spi, and change any names inside to reflect the new module id, including the file name

After that, for each entry, including the sprite set entry, recalculate and replace the IDs using the builtin generate murmurhash function, as MMM doesn't automatically reassign ids within spi files

Then you can save and update the other sprite(s)

## Creating a firstread

At this point, all that's left is to create the firstread so it will load in game.

To start, run FirstWrite, it should open a window like this

![image](https://github.com/user-attachments/assets/6a8df5b3-29e2-45bd-978e-f4118f2288cf)

Start by writing the name of your DLC in the text box

Next set your Package ID to something unique, i like to use the range of 1100 to 1200.

Also be sure to set the Package Type to DLC

Next you can click the add button under the Addon Content Containers window, which will make a new container

![image](https://github.com/user-attachments/assets/9214e55f-1776-4e3f-81b1-4d871c30469e)

Click the rename button and name it something unique, i like to just use the module id, like base dlcs use, i.e. `cnt_mdl350`

Next, click edit to open the ACCT editor

The first thing we want to do is create paths for each file in alphabetical order. this includes the prdb and rbdb we'll be making later (though those get stored within the firstread, they still need to be in the path list)

Usually it'll be the number of files in your rom folder (excluding firstread.bin) + 3

Since we're doing a simple module dlc, we only need to count the number of files inside data.

Also be sure to add any files inside 2d to the 2d file list (that is, any spr/aet files need to be in the path 2d/ in the main path list, and they need to be listed in the 2d file list independently)

And be sure to set the Container ID to something unique, i like to use 3(DLCID)0000, in this case it would be 30500000.

![image](https://github.com/user-attachments/assets/4ccd64da-7d6e-46fa-8d08-c0234c01ed5e)

## Creating the Rob Database

Next we're going to setup our rob db

Click Edit -> Rob Database Editor

Then in the new window, click Add, then select it, click Edit and choose Character Item Editor

Select the character you want this module to be for, and click Keep In File

![image](https://github.com/user-attachments/assets/bb6f1db5-6a90-441f-bdc8-60ab6d92aa94)

Then click Items to open the Item editor

![image](https://github.com/user-attachments/assets/ec2c7483-8791-4fc8-838d-bf9bb31b5474)

To begin, click Add to add a new item to the list

Set the number to a free item number, any should be fine so long as it doesn't exceed 65535

If you're doing a port that's only one part, and you want there to be no head, the type to 1, attribute to 2085, and the SubID to ATAM_HEAD

![image](https://github.com/user-attachments/assets/db4d0675-ee82-49b3-ab9e-e7203c3d3e62)

Next, we're going to need to reopen the ported model's farc, since we need IDs for it to load

Inside the osi file, copy the object set id from the osi, then back in FirstWrite, add a new entry to the object sets list, select it, and paste the new value

Do the same thing for the Object ID of the Object this item will use

![image](https://github.com/user-attachments/assets/06972c53-40ba-4dbf-b6b4-dce288c79b5b)

You can now close the Item editor

Next, open the costume editor, and click the add button to create a new Costume entry

Then select the new entry, and set the ID to something unique, but less than 200

![image](https://github.com/user-attachments/assets/648cdca3-3b4f-43c4-a193-779dd323cad3)

Now for each slot being used by this costume, select it from the list and set the item number

![image](https://github.com/user-attachments/assets/ba53b66e-fd5c-41fb-81e6-b49acc307910)

The Rob Database should now be ready for use, you can now close the costume editor, character item table editor, and rob db editor.

## Creating the Parameter Database

Under Edit -> Parameter Database Editor click Create PRDB

![image](https://github.com/user-attachments/assets/2cfb1658-7b3b-4c01-91b2-597aa2131098)

Note: DO NOT do this in the main firstread, it will delete everything.

Next, Open the Module Info Editor and click Add

![image](https://github.com/user-attachments/assets/a91a12ba-d2be-4710-9ed9-ab4daf7f96ef)

Here you'll set your Module ID, the costume entry it uses, the sort index (determines how high on the module list it'll appear), what effect it provides when playing requests, which aura it aligns with, which chara it belongs to, and the rarity of the module (determines if the transform effect is silver or gold)

![image](https://github.com/user-attachments/assets/0542322e-4c88-4e11-aabd-7fec14d2ef73)

After that, close that window and open the Module Unlock Override Info Editor

![image](https://github.com/user-attachments/assets/90d23aa0-ab20-4222-8441-30190993d45e)

First, click Add under the Module Unlock Overrides list

Then select it, and set the module ID to your module ID

![image](https://github.com/user-attachments/assets/6f797879-8d50-4a5a-8b95-17219855bfde)

Next, Click the Add button under the Flags list, select it, and set the Flag value to 1

![image](https://github.com/user-attachments/assets/737c32c9-ac30-4904-a76f-97f26b22db83)

Now you can close this window.

## Creating the String Array

In the ACCT Editor, click Edit -> String Array Editor

Click Add under the String Arrays List

![image](https://github.com/user-attachments/assets/bbe36678-5cd3-4c0f-be93-44db8108aeaa)

Then select the string array, and click Add under the Strings list

![image](https://github.com/user-attachments/assets/ae172e6b-7436-4963-9140-835c15740a3b)

Now select the string you just added, and set the string ID to 10010(MDLID) where MDLID is the three digit module id. i.e. module id 1 becomes 10010001, and in our case, 350 becomes 10010350.

![image](https://github.com/user-attachments/assets/62e0fb31-0563-43d0-876d-f48055aa4441)

Finally, in the text box containing our new string, write the name of your module, and close the window.

![image](https://github.com/user-attachments/assets/8002908a-610c-4674-9fe6-2b1ce8e5d549)

At this point, return to the main FirstWrite window, and save firstread.bin inside your rom folder.

## Testing in-game

Simply launch your game with the dlc in place, and hopefully it'll load with no issues.

![image](https://github.com/user-attachments/assets/57a1e4a0-71f0-4469-b00e-ccfca7fc99f6)

If it fails to load the module, or sprites start failing to load once the entry appears on screen, it's more likely an issue with your ported files or updated sprite files.
