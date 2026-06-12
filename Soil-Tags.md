Soils are controlled by item tags. Using tags in your recipe `soils` array means you never need to update recipes when new soil blocks are added to a tag.

### AgritechEvolved Tags
| Tag | Description |
|-----|-------------|
| `#agritechevolved:farmland_soils` | Standard farmland variants. Use for most crops. |
| `#agritechevolved:dirt_soils` | Dirt, grass, and similar blocks. |
| `#agritechevolved:tree_soils` | Valid soils for tree saplings. |
| `#agritechevolved:sand_soils` | Sand and similar blocks. |
| `#agritechevolved:soul_sand_soils` | Soul sand variants. |
| `#agritechevolved:moss_soils` | Moss blocks. |
| `#agritechevolved:water_soils` | Water-based soils (eg: `minecraft:water bucket`). |
| `#agritechevolved:mushroom_soils` | Soils valid for mushroom growth. |
| `#agritechevolved:nether_soils` | Nether-specific soils (nyliums). |
| `#agritechevolved:jungle_soils` | Jungle-specific soils (logs and woods). |
| `#agritechevolved:stone_soils` | Stone and cobblestone variants. |
| `#agritechevolved:end_soils` | End-dimension soils (end stones). |
| `#agritechevolved:ma_tier1_soils` through `#agritechevolved:ma_tier5_soils` | Mystical Agriculture farmland tiers. |

Setting `"replace": false` merges your entries with the existing tag rather than overriding it.