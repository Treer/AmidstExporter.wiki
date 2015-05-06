# Structure accuracy
I've made several changes to increase the accuracy of structures shown by AmidstExporter, this page provides information to help Amidst developers and others check these changes.

* [3967e98](https://github.com/Treer/AMIDST/commit/3967e98d9b08eefef3c587777c1ca2411aba0541), [b7f4d26](https://github.com/Treer/AMIDST/commit/b7f4d2603fbd06f2a42fa8daaf8825bcd1cc0208), and [d837828](https://github.com/Treer/AMIDST/commit/d8378281ddf3b1a8bd3cf563d8895b22c1a9f24f) together fix temples and ocean monuments. I've passed these improvments up to the main Amidst branch in [pull request 79](https://github.com/skiphs/AMIDST/pull/79).
* [1e49faa](https://github.com/Treer/AMIDST/commit/1e49faa9d8a09fbab400f7b09d53f0aaf7dff2c4) greatly improves village accuracy but with a cost (See [Village section](#villages) below), for this reason I've not created pull requests, but anyone who wants to can merge the changes.

## Method
AmidstExporter can export location list files containing all the structures in a 20km square area. By diff'ing the location list file exported from an old version with a file produced by the latest version, we get the test data presented on this page.

The seed being used is -1364077613 (raised by BigAlanM, it was [the only confirmed false-negative of an ocean Monument](http://www.minecraftforum.net/forums/minecraft-discussion/seeds/2278847-island-seed-ocean-monument-near-the-island)).

* [[Raw original location list file]]
* [[Raw latest location list file]]

We can't export location lists with proper Amidst, but you can view what Amidst displays at locations listed on this page, and create a creative-mode Minecraft game of seed -1364077613 to teleport to any locations needing checking.

## Temples and witch huts
The original location list contains 139 temples and witch huts, so 7% have changed (depending on how you want to calculate it):

### Removed in new version
    DesertTemple,    -4560, -1824
    DesertTemple,    -2864,  5744
    DesertTemple,      336, -7104
    DesertTemple,     7872, -9216
    DesertTemple,     8016,  3760
    WitchHut,         6992,  -384

### Added in new version
You'll notice the two witch huts aren't really new, rather previously listed as DesertTemples.

    DesertTemple,    -1952,  4400
    DesertTemple,    -1712,  6304
    WitchHut,         7872, -9216
    WitchHut,         8016,  3760

## Ocean Monuments
The original location list contains 199 monuments. So 8.5% have changed:

### Removed in new version
    SeaMonster,      -7968, -7296
    SeaMonster,      -6912,  7904
    SeaMonster,      -6544,  5328
    SeaMonster,      -5440, -3824
    SeaMonster,      -5376, -4912
    SeaMonster,      -4768,  4784
    SeaMonster,        688,  8016
    SeaMonster,       2880, -8352
    SeaMonster,       3824,  4432
    SeaMonster,       4368,  7456
    SeaMonster,       6448,  1312
    SeaMonster,       7936,  7680

### Added in new version
    SeaMonster,      -5856, -8528
    SeaMonster,       5872, -5456
    SeaMonster,      -6032,  -800
    SeaMonster,        304,    32
    SeaMonster,       2736,  9920


## Villages
The change to villages uses a heuristic [to eliminate villages that are unlikely to spawn](https://github.com/Treer/Amidst/blob/e35b4955e393680b180396a1262524768fcff8ce/src/amidst/map/layers/VillageLayer.java), hopefully there's enough data here to judge whether you want to use it. AmidstExporter is using this heuristic as of v1.35, I'll see how it goes.

The original location list contains 233 villages, and 40 of them are removed in the new version &mdash; or about 17%. No villages are added as the heuristic only eliminates villages. At least 2 villages were removed which shouldn't have been.

### Removed in new version
    Village,         -9616,  6304
    Village,         -9472, -5392
    Village,         -9024, -9424
    DesertVillage,   -7072, -8576
    Village,         -6656,  3824
    DesertVillage,   -6624, -8960
    Village,         -6480,  8880
    SavannahVillage, -6352, -8144
    Village,         -5856, -3472
    Village,         -5584,  -160
    Village,         -5376,  9808
    SavannahVillage, -5008, -8000
    Village,         -4800,   816
    DesertVillage,   -3968, -1344
    DesertVillage,   -3056, -2400
    DesertVillage,   -2896, -8992
    Village,         -2368,  2624
    Village,         -2288,  1392
    DesertVillage,   -1008,  -944
    DesertVillage,    -832,  -192
    Village,           224, -4256
    DesertVillage,     592,  -688
    SavannahVillage,   800, -7600
    DesertVillage,    1648, -9568
    Village,          2080,  2112
    SavannahVillage,  2144,  1104
    DesertVillage,    2176,    80
    Village,          2352,  2896
    SavannahVillage,  3088,  6448
    Village,          3232,  2384
    DesertVillage,    3280, -5440
    Village,          3344,  5440
    Village,          3744,  5456
    Village,          5120,  5632
    Village,          6800,  4272
    Village,          7248, -7136
    DesertVillage,    7296, -9152
    DesertVillage,    9216, -9392
    DesertVillage,    9872, -2224
    Village,          9968, -9216

### False negatives
I have not checked every village removed by the heuristic, but I have found the following villages that exist in the game which are removed by the heuristic (see the next section for how many of the villages I have checked).

    SavannahVillage, -5008, -8000
    SavannahVillage, -6352, -8144

### Villages I have confirmed do not exist in the game
    DesertVillage,     592,  -688
    DesertVillage,    -832,  -192
    DesertVillage,    2176,    80
    DesertVillage,    3280, -5440
    DesertVillage,    9216, -9392
    DesertVillage,    9872, -2224
    DesertVillage,   -1008,  -944
    DesertVillage,   -3056, -2400
    DesertVillage,   -3968, -1344
    SavannahVillage,   800, -7600
    SavannahVillage,  2144,  1104
    SavannahVillage,  3088,  6448
    Village,           224, -4256
    Village,          2080,  2112
    Village,          2352,  2896
    Village,          3744,  5456
    Village,          6800,  4272
    Village,         -2288,  1392
    Village,         -2368,  2624
    Village,         -4800,   816
    Village,         -5584,  -160
    Village,         -5856, -3472
    Village,         -6656,  3824
    Village,         -9024, -9424
    Village,         -9616,  6304

### Villages eliminated by the heuristic which I have not checked in the game
    DesertVillage,    1648, -9568
    DesertVillage,    7296, -9152
    DesertVillage,   -2896, -8992
    DesertVillage,   -6624, -8960
    DesertVillage,   -7072, -8576
    SavannahVillage, -5008, -8000
    SavannahVillage, -6352, -8144
    Village,          3232,  2384
    Village,          3344,  5440
    Village,          5120,  5632
    Village,          7248, -7136
    Village,          9968, -9216
    Village,         -5376,  9808
    Village,         -6480,  8880
    Village,         -9472, -5392


### Other misc village info for this seed

I may as well keep all this data in one place.

Villages I have found which do not exist in the game, and which are not eliminated by the heuristic (false positives):
 
    DesertVillage,    6736, -8960
    SavannahVillage,  -272, -7872
    SavannahVillage,  2272,  6288
    SavannahVillage,  6736, -8624
    Village,          2160, -9520
    Village,          2576,  3696
    Village,          2912,  2080
    Village,          4448,  6368
    Village,         -5888,  4784
    Village,         -7952, -9424

Villages known to exist in the game (and not eliminated by the heuristic)

    DesertVillage,   -5952,  3936
    SavannahVillage,  2672,  6272
    Village,          2672, -5424
    Village,             0, -7424
    Village,          3376, -3504