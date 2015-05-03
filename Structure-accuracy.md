# Structure accuracy
I've made several changes to increase the accuracy of structures shown by AmidstExporter, this page provides information to help Amidst developers and others check these changes.

* [3967e98](https://github.com/Treer/AMIDST/commit/3967e98d9b08eefef3c587777c1ca2411aba0541), [b7f4d26](https://github.com/Treer/AMIDST/commit/b7f4d2603fbd06f2a42fa8daaf8825bcd1cc0208), and [d837828](https://github.com/Treer/AMIDST/commit/d8378281ddf3b1a8bd3cf563d8895b22c1a9f24f) together fix temples and ocean monuments. The changes are included in [pull request 79](https://github.com/skiphs/AMIDST/pull/79) to the main Amidst branch.
* [1e49faa](https://github.com/Treer/AMIDST/commit/1e49faa9d8a09fbab400f7b09d53f0aaf7dff2c4) greatly improves village accuracy but with a cost (See [Village section](#villages) below), for this reason I've not created pull requests, but anyone who wants to can merge the changes.

## Method
AmidstExporter can export location list files containing all the structures in a 20km square area. By diff'ing the location list file exported from an old version with a file produced by the latest version, we get the test data presented on this page.

The seed being used is -1364077613 (raised by BigAlanM, it was [the only confirmed false-negative of an ocean Monument](http://www.minecraftforum.net/forums/minecraft-discussion/seeds/2278847-island-seed-ocean-monument-near-the-island)).

* [[Raw original location list file]]
* [[Raw latest location list file]]

We can't export location lists with proper Amidst, but you can view what Amidst displays at locations listed on this page, and create a creative-mode Minecraft game of seed -1364077613 to teleport to any locations needing checking.

## Temples and witch huts
The original location list contains 139 temples and witch huts, so 7% have changed (depending on how you want to calculate it)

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

## Villages