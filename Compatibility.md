PandeLoot doesn't requires any other plugins to work but it's able to hook into multiple other plugins to provide a deep integration with other plugins.

# MythicMobs
#### Using MythicMobs Mobs
Just like PandeLoot's mob folder, you can use options and rewards inside a MythicMobs mob too
```yml
MyZombie:
  Health: 25
  Type: Zombie
  Options:
    ScoreHologram: true
    ScoreMessage: true
  Rewards:
  - stone
```

#### Using MythicMobs Items
To call a MythicMobs item from PandeLoot you have to use ``mythicmobs`` as reward origin and MM's internal item name as the reward name
```yml
# List of examples:
- mythicmobs:SkeletonKingSword
- mythicmobs:KingsCrown
- mythicmobs:BanditTunic
```

#### Using MythicMobs Skills or Drops
For users that are savy with MythicMobs and want to do complex uses of PandeLoot rewards, we also provide a way of using rewards has a skill or a drop with the syntax of ``- pandeloot{<reward line here>}``
```yml
# List of examples:
Drops:
- pandeloot{stone}
- pandeloot{diamond{color=RAINBOW;message=Hello!}}
Skills:
- pandeloot{stone} @PIR{r=15} ~onDeath
- pandeloot{diamond{color=RAINBOW;message=Hello!}} @Target ~onTimer:15
```

#### Using MythicMobs DropTables
To call a MythicMobs DropTable from PandeLoot you have to use ``droptable`` as reward origin, and internal DropTable name as reward name
```yml
- droptable:KingRewards
```

# MMOItems
#### Using MMOItems Items
To call a MMOItems Mobs item from PandeLoot you have to use ``mmoitems`` as reward origin, the MMOItem name as the reward name, and the ``type`` option to specify the type of the item.
```yml
# List of examples:
- mmoitems:PLATEMAIL_CHESTPIECE{type=ARMOR}
- mmoitems:CRACKED_SKULL{type=MATERIAL}
- mmoitems:WEATHERED_IRON_SWORD{type=SWORD}
```
#### Using MMOItems Item Generator
< Planned Feature >


# Oraxen
#### Using Oraxen Items
To call a Oraxen item from PandeLoot you have to use ``oraxen`` as reward origin, and the oraxen name as the reward name
```yml
- oraxen:big_hammer
```

# DiscordSRV
We allow to send a discord embed if you have DiscordSRV, these are the options:
* dTitle   - Embed title
* dMessage - Embed message
* dChannel - ID of the channel to send the message in
* dColor   - Color of the embed
* dAvatar  - If the embed should show the avatar of the player as the image, true by default
* dLink    - If ``dAvatar`` is false, you can especify your own custom image here
```yml
# One liner
- pandeloot{minecraft:air{dtitle=Super Intended Discord Integration;dmessage=Wow this plugin to specifically send messages to discord is super cool!;dchannel=790589838024769625;dColor=YELLOW;dLink=https://img.icons8.com/wired/452/hollow-knight.png}}
```

```yml
# The recommended way of doing it
MyLootTable:
  DChannel: 790589838024769625
  DTitle: Mythical Reward!
  DColor: YELLOW
  TotalItems: 1
  Rewards:
  - emerald{dMessage=My custom message 1}
  - diamond{dMessage=My custom message 2}
```