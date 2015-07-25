From weapon durability, we know:
.text:005420C4 cvtsi2ss xmm0, dword ptr [eax+0Ch]      ; get max durability of weapon and convert it to float, haha got pointer to weapon!
so eax points to weapon.

Set the weapon to ak47 and compare to what is in weapons.txt. Started dissecting the data structure with help of cheat engine.

This corresponds to the Armament comment in weapons.txt
```
#define LAUNCHER 0
#define RIFLE 1
#define HANDGUN 2
#define KNIFE 3
#define NONE 4

Ammunition types
#define NONE 0
#define 357cal 1
#define 38cal 3
```
and so on

Looking at which function access the weapon id, we see:
```
00431554 - 0FB7 4E 04  - movzx ecx,word ptr [esi+04]
004240B4 - 0FB7 48 04  - movzx ecx,word ptr [eax+04]
00417258 - 0FB7 4A 04  - movzx ecx,word ptr [edx+04]
00417280 - 0FB7 49 04  - movzx ecx,word ptr [ecx+04]
```

So weapon data structure starts 4 bytes before the id.

Weapon data structure is 128 bytes long.

Once weapons are parsed from config files, their addresses don't change.
I then started pocking around with the unknown fields.

0053B572 - 8B 06  - mov eax,[esi]
This function accesses every weapon on every save game load, good candidate for a hook.

Set two weapons to have the same exact configs. Only the thing that changed was the last pointer.
Set two weapons to be the same except for one not being deliverable. Figured out which was deliverable bit.
Set two weapons to be the same except for one with DisableAttachments. Figured out which was disalbeattachments bit.

Bytes for ak47
00 00 00 00 01 00 00 00 0F 01 00 00 01 00 00 00 88 0E 00 00 CC 10 00 00 01 00 00 00 00 00 00 00

Once the pattern is known, found where the config file is parsed. Traced past all calls till pattern was in memory and narrowed down function.
For this point, I traced through the code, looking for places where the structure got filled in. 

Video, show weapons.txt, cheat engine, debug view, code, but first show addition to debugger gui.

right after weapon data structure, come attachments, then clothing, then items, then ammo, then consumables,
then collectibles
```
typdef struct Attachment {
	uint32_t	Class; // = 4 for attachments, 0 for weapons
	uint32_t	ID;
	uint32_t	ResourceID;
	bool		Deliverable;
	uint32_t	Price;
	uint32_t	Weight;
	uint32_t	unknown;
	uint32_t	ui_equipment_icons_# (Icon);
	uint16_t	icon_x_upper_left;
	uint16_t	icon_y_upper_left;
	uint16_t	icon_x_lower_right;
	uint16_t	icon_y_lower_right;
	uint32_t	ui_equipment_pictures_# (Picture);
	uint16_t	picture_x_upper_left;
	uint16_t	picture_y_upper_left;
	uint16_t	picture_x_lower_right;
	uint16_t	picture_y_lower_right;
	uint32_t	Armament;
	uint32_t	Accuracy;
	uint32_t	Silencing;
	uint32_t	Aimtime;
	... enough to fill 128 bytes
}
```

```
enum Slots {Cap=0, Attachment=1, Glasses=2, Torso=3, Vest=4, Legs=5,  Feet=6} 
enum Property {NightVision=0, GasProtection=1}
typdef struct Clothing {
	uint32_t	Class; // = 2 for cloths
	uint32_t	EquipmentId;
	uint32_t	ResourceID;
	bool		Deliverable;
	uint32_t	Price;
	uint32_t	Weight;
	uint32_t	unknown;
	uint32_t	ui_equipment_icons_# (Icon);
	uint16_t	icon_x_upper_left;
	uint16_t	icon_y_upper_left;
	uint16_t	icon_x_lower_right;
	uint16_t	icon_y_lower_right;
	uint32_t	ui_equipment_pictures_# (Picture);
	uint16_t	picture_x_upper_left;
	uint16_t	picture_y_upper_left;
	uint16_t	picture_x_lower_right;
	uint16_t	picture_y_lower_right;
	Slot		Slot
	uint32_t	Armor;
	uint32_t	CamoNight;
	uint32_t	CamoUrban;
	uint32_t	CamoWoods;
	uint32_t	CamoDesert;
	Property	Property;
	... enough to fill 128 bytes
}
```

```
enum ItemTypes = {Medikit=0, Grenade=1, Mine=2, Defuse=3, Explosive=4, Opener=5, Tool=6}

typdef struct Items {
	uint32_t	Class; // = 3 for items
	uint32_t	EquipmentId;
	uint32_t	ResourceID;
	bool		Deliverable;
	uint32_t	Price;
	uint32_t	Weight;
	uint32_t	unknown;
	uint32_t	ui_equipment_icons_# (Icon);
	uint16_t	icon_x_upper_left;
	uint16_t	icon_y_upper_left;
	uint16_t	icon_x_lower_right;
	uint16_t	icon_y_lower_right;
	uint32_t	ui_equipment_pictures_# (Picture);
	uint16_t	picture_x_upper_left;
	uint16_t	picture_y_upper_left;
	uint16_t	picture_x_lower_right;
	uint16_t	picture_y_lower_right;
	ItemTypes	ItemTypes 
	SubType 	SubType;
// SubTypes:
//			for Medikit  hp (1) bleeding (2) wounds (3)
//			for Grenade  smoke (1), stun (2), frag (3), gas (4)
//			for C4	     timer (1), remote (2), clock (3), remote control (4)
//			for Openers  key (1), crowbar (2), lockpick (3)
	uint32_t	Charges;
	uint32_t	Requirement;
	uint32_t	Efficiency;
	float		Range; // in decimeter, default 1
	... enough to fill 128 bytes
}
```

hehe, can get a list of all the keys :)

```
typdef struct Ammo {
	uint32_t	Class; // = 1 for ammo
	uint32_t	EquipmentId;
	uint32_t	ResourceID;
	bool		Deliverable;
	uint32_t	Price;
	uint32_t	Weight;
	uint32_t	unknown;
	uint32_t	ui_equipment_icons_# (Icon);
	uint16_t	icon_x_upper_left;
	uint16_t	icon_y_upper_left;
	uint16_t	icon_x_lower_right;
	uint16_t	icon_y_lower_right;
	uint32_t	ui_equipment_pictures_# (Picture);
	uint16_t	picture_x_upper_left;
	uint16_t	picture_y_upper_left;
	uint16_t	picture_x_lower_right;
	uint16_t	picture_y_lower_right;
	uint32_t	Ammunition;
	uint32_t	unknown;
	uint32_t	Projectiles;
	uint32_t	BoxSize;
	float		ArmorFactor;
	... enough to fill 128 bytes
}
```

```
enum Type {Food=0, Drink=1};
enum FoodSubType {Fruits=5, Meats=20, Cereals=5, Vegetables=5, Sweets=10};
enum DrinkSubType {Softdrink=3, Alcohol=6};

typdef struct Ammo {
	uint32_t	Class; // = 5 for consumable
	uint32_t	EquipmentId;
	uint32_t	ResourceID;
	bool		Deliverable;
	uint32_t	Price;
	uint32_t	Weight;
	uint32_t	FoodSubType;
	uint32_t	ui_equipment_icons_# (Icon);
	uint16_t	icon_x_upper_left;
	uint16_t	icon_y_upper_left;
	uint16_t	icon_x_lower_right;
	uint16_t	icon_y_lower_right;
	uint32_t	ui_equipment_pictures_# (Picture);
	uint16_t	picture_x_upper_left;
	uint16_t	picture_y_upper_left;
	uint16_t	picture_x_lower_right;
	uint16_t	picture_y_lower_right;
	uint32_t	Type;
	uint32_t	Stacksize;
	int32_t		Efficiency;
	... enough to fill 128 bytes
}
```

```
typdef struct Collectible {
	uint32_t	Class; // = 6 for collectible
	uint32_t	EquipmentId;
	uint32_t	ResourceID;
	bool		Deliverable;
	uint32_t	Price;
	uint32_t	Weight;
	uint32_t	StackSize;
	uint32_t	ui_equipment_icons_# (Icon);
	uint16_t	icon_x_upper_left;
	uint16_t	icon_y_upper_left;
	uint16_t	icon_x_lower_right;
	uint16_t	icon_y_lower_right;
	uint32_t	ui_equipment_pictures_# (Picture);
	uint16_t	picture_x_upper_left;
	uint16_t	picture_y_upper_left;
	uint16_t	picture_x_lower_right;
	uint16_t	picture_y_lower_right;
	uint32_t	StackSize;
	uint8_t		ConvertToMoney;
	... enough to fill 128 bytes
}
```

These functions access the internationalized string
```
006B2990 - 8B 44 8E F8  - mov eax,[esi+ecx*4-08]
006B2998 - 8B 44 8E FC  - mov eax,[esi+ecx*4-04]
006B29D8 - 8A 06  - mov al,[esi]
006B29DC - 8A 46 01  - mov al,[esi+01]
```

Looks like after ctx gets copied into memory, the correct language text gets copied to another location in slightly different format.

Simply find the ctx in memory and index into it using IDs.
```
DC 00 10 00 00 00 63 6F 75 72 69 65 72 5F 64 63 5F 64 6D 5F 30 30
DC 00 10 00 00 00 courier_dc_dm_00

006BFF0C  |. 66:0F6F76 60   |MOVQ MM6,QWORD PTR DS:[ESI+60]
006BFF42  \. C3             RETN //EAX has pointer to PKLE
```

At this point, i thought memory scanning was the easiest approach


For Attachments, look past the last weapon data structure, step through code till the next byte patter is in memory
silencer looks like this in memory when on main screen:
```
04 00 00 00 5A 00 AD BA 6D 11 00 00 01 00 00 00
0052E56E   . C2 0800        RETN 8                                   ;  good candiate for return hook for attachment constructor, pointer in eax
```