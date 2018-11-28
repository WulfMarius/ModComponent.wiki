Configures items that can be worn.

Uses all properties of [[Basic Items|Basic Item Configuration]]

## Region
Where the item can be worn, e.h. Head, Feet.

## Layer

Most regions offer multiple "slots" on the clothing screen.  
Each of these slots represents a `Layer`. The layers are `Base`, `Mid`, `Top`, `Top2`.

Examples:

* Boots are `Feet`, `Top`
* Gloves are `Hands`, `Base`
* Jackets are `Chest`, `Top` and `Top2`
* Hats are `Head`, `Base` and `Mid`

## Textures

The representation on the clothing screen is done with additional textures (images) and not derived from their 3D models!

There are different textures for the female and male clothing model and for damaged and undamage items.  
This means there must be 4 additional textures for each clothing item.  
The 4 textures must share a basename and be organized in a specific folder structure:

* ClothingPaperDoll/Male/[basename].png *(male + undamaged)*
* ClothingPaperDoll/Male/[basename]_dmg.png *(male + damaged)*
* ClothingPaperDoll/Female/[basename]_F.png *(female + undamaged)*
* ClothingPaperDoll/Female/[basename]_dmg_F.png *(female + damaged)*

The field `Main Texture` is to be set to "[basename]".

Two additional **grayscale** textures (one for female, one for male) determine how to blend between the undamaged and damaged textures.  
White areas will always render the undamaged texture, black areas will always render the damaged area.  
Areas in between will render the undamaged texture if the damage of the item is less than the gray value and the damaged texture if the damage if the item larger than the gray value.

Example:
A blend area with 50% black will render as undamaged if the item's condition is above 50% and as damaged otherwise.

* ClothingPaperDoll/Male_blend/[basename]\_M\_.png *(male)*
* ClothingPaperDoll/Female_blend/[basename]\_F\_.png *(female)*

The field `Blend Texture` is to be set to "[basename]\_M\_"