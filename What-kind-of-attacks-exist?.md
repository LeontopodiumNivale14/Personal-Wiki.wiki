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
**Use case:** In fights where you need to make adds that are targetable/visible either shown on the mini-map, or part of the list of selectable ads in a boss module.  

* Single Target code:  
```c#
class Adds(BossModule module) : Components.Adds(module, (uint)OID.AdNameHere);
```

Example 
```c#
public enum OID : uint
{
    Boss = 0xE68, // R6.000, x1
    CohortEques = 0xE70, // R0.500, x0 (spawn during fight)
}

class Test(BossModule module) : Components.Adds(module, (uint)OID.CohortEques);
```

* Multi-Target code:    
```c#
class MultiAddModule(BossModule module) : Components.AddsMulti(module, [(uint)OID.AdName1, (uint)OID.AdName2]);
```

Multi-Target Example: 
```c#
// pulled from D18TheKeeperoftheLake.D182MagitekGunship

public enum OID : uint
{
    Boss = 0xE68, // R6.000, x1
    CohortSignifer = 0xE72, // R0.500, x0 (spawn during fight)
    CohortSecutor = 0xE71, // R0.500, x0 (spawn during fight)
    CohortLaquearius = 0xE6F, // R0.500, x0 (spawn during fight)
    CohortEques = 0xE70, // R0.500, x0 (spawn during fight)
    CohortVanguard = 0xE69, // R2.800, x0 (spawn during fight)
}

class MagitekGunshipAdds(BossModule module) : Components.AddsMulti(module, [(uint)OID.CohortSignifer, (uint)OID.CohortSecutor, (uint)OID.CohortLaquearius, (uint)OID.CohortEques, (uint)OID.CohortVanguard]);
```



