There's a lot of components in VBM. The purpose of this guide is to try and at least _cover_ the basics, and where to find them as well.

There's... a lot to cover. So lets get this started!

All the beginning the attacks will start with 
```c# 
class NameofAttack(BossModule module) : 
```

just as a gentle reminder. The name `NameofAttack` can be anything you want. Just... please make it reasonable/make it make sense.

# Index
[Adds/Multi-Adds](https://github.com/LeontopodiumNivale14/Personal-Wiki/wiki/What-kind-of-attacks-exist%3F#adsmultiple-ads)

## Ads/Multiple Ads  
* Use case: In fights where you need to make adds that are targetable/visible either shown on the mini-map, or part of the list of selectable ads in a boss module. 
In the case of single target: 
```c#
class Adds(BossModule module) : Components.Adds(module, (uint)OID.AdNameHere);
```

or in the case of multiple ads in a module:
```c#
class MultiAddModule(BossModule module) : Components.AddsMulti(module, [(uint)OID.AdName1, (uint)OID.AdName2]);
```


