The current reward syntax is as follows:

```yml
- <origin>:<item>{<option1>=<value1>;<option2>=<value2>;...} <amount> <chance> <damage> -<special options>
```

A reward is created by an ``origin`` and an ``item``, the origin determines from where the item is, say if you item is a Diamond, your origin would be ``minecraft``, if the item is from MythicMobs then the origin would be ``mythicmobs``, if it is from oraxen then it would be ``oraxen`` and so on, you can check the full compatibility list [here](https://github.com/Seyarada/PandeLoot/wiki/Compatibility).
```yml
- minecraft:diamond
```

After the item what follows are the options, these must be inside curly brackets and are separated by the ``;`` symbol. This is the field where you can adjust the effects or conditions that the drop will execute.
```yml
- minecraft:diamond{message=Hello!;color=BLUE}
```

Now you are able to specify the amount, chance and/or damage required for the drop, these values don't need to be in any particular order
* For chance: It will take any value that starts with ``0.`` ( 1 means 100% so there's no need to add a chance if it is going to be 1 )
* For damage: It will take any value that starts with ``<``, ``>`` or ``=``
* For amount: It will take any value that doesn't fills the above requirements
```yml
- minecraft:diamond{message=Hello!;color=BLUE} 5 0.2 >10
```

For the special options, these are a niche case that are only currently being used by the ``migenerator`` origin, they are similar the values above but they must start with a ``-``
```yml
- minecraft:diamond{message=Hello!;color=BLUE} 5 0.2 >10 -matchlevel -tier:LEGENDARY
```