The space system configuration file is located at `config/exolith/systems.json`. 
It allows you to customize existing star systems, adjust stellar colors, change loot tables, modify hazards, and add custom planets.

_**Important**: The config is created after joining the world. If the config is missing, use the `/exolith config reload` command._

## System & Star Parameters
* `id` _(Integer)_: Unique numeric identifier of the star system (0 = Home System, 1 = Helios, etc.).
* `x, y` _(Float)_: Coordinates of the star on the 2D Telescope Map.
* `isBinary` _(Boolean)_: Set to true if the system features binary revolving stars (e.g. System 5).
* `sunRadius` _(Integer)_: Visual radius/size of the central star in the telescope GUI.
* `sunColor` _(String)_: Hexadecimal color code ("RRGGBB" format).
* `starThreats` _(Array of Strings)_: Environmental hazards applied to probes entering the star's atmospheric:
   * `"HEAT"`: Requires Thermal Shield.
   * `"RADIATION"`: Requires Radiation Shield.
   * `"PRESSURE"`: Requires Reinforsed Hull.
   * `"NO_SUNLIGHT"`: Disables solar panels (WIP).
* `asteroidBelts` _(Array of Integer)_: Asteroids in orbit (Just a visual). Values ​​like the values ​​of orbitRadiusX.
```json
  [
   {
      "id": "5_a",
      "translationKey": "space.exolith.planet.22",
      "type": "ICE",
      "orbitRadiusX": 430.0  <--
   }
  ],
  "asteroidBelts": [
      430.0, <--
      244.0
  ]
```


### Star Loot
Defines resources extracted directly from the Star using a probe equipped with a Gas Scoop (tool: "SCOOP").
```json
{
  "item": "exolith:spectral_dust",
  "tool": "SCOOP",
  "min": 2,
  "max": 4
}
```
* `item` _(String)_: Registry ID of the item (e.g. exolith:spectral_dust or minecraft:magma_block).
* `tool` _(String)_: Required tool module ("SCOOP" for stars or "DRILL" for planets).
* `min, max` _(Integer)_: Minimum and maximum drop count per successful mission.

### Planet Parameters
Each entry in the `planets` array defines a celestial body orbiting the star:
```json
{
          "id": "30",
          "translationKey": "space.exolith.planet.30.a",
          "type": "TOXIC",
          "orbitRadiusX": 215,
          "orbitRadiusY": 75,
          "orbitSpeed": 0.0004,
          "size": 46,
          "threats": [
            "RADIATION"
          ],
          "loot": [
            {
              "item": "exolith:raw_anti_gravel",
              "tool": "SURFACE",
              "min": 2,
              "max": 9
            }
          ],
          "moons": [
            {
              "distance": 46.0,
              "speed": 0.025,
              "angle": 45.0,
              "size": 3,
              "color": "D8D8D8"
            }
          ]
        }
```
* `id` _(String)_: Unique sub-ID of the planet within the system.
* `translationKey` _(String)_: Localization key defined in lang/en_us.json for the planet's display name.
* `type` _(String)_: Planetary visual archetype ("TERRAN", "DESERT", "MOLTEN", "ICE", "GAS_GIANT", "TOXIC").
* `orbitRadiusX` / `orbitRadiusY` _(Integer)_: Semi-major and semi-minor axes of the elliptical orbit on the telescope screen.
* `orbitSpeed` _(Float)_: Orbital speed factor (determines real-time movement along the orbit).
* `size` _(Integer)_: Visual diameter/size of the planet sprite on the celestial map (in pixels).
* `threats` _(Array of Strings)_: Environmental hazards applied to probes entering the planet's atmospheric:
   * `"HEAT"`: Requires Thermal Shield.
   * `"RADIATION"`: Requires Radiation Shield.
   * `"PRESSURE"`: Requires Reinforsed Hull.
   * `"NO_SUNLIGHT"`: Disables solar panels (WIP).

### Planet Loot
Defines resources extracted directly from the Planet. If the probe does not have the "DRILL" tool, it will bring back less loot.
```json
  {
    "item": "minecraft:raw_iron",
    "tool": "SURFACE",
    "min": 4,
    "max": 8
  }
```
* `item` _(String)_: Registry ID of the item (e.g. exolith:spectral_dust).
* `tool (String): Required extraction module:
  * `"SURFACE"`: Loose surface debris (collected with or without a Mining Drill module).
  * `"DRILL"`: Deep-core ore vein (requires Mining Drill).
  * `"SCOOP"`: Atmospheric plasma (requires Plasma Scoop).
* `min, max` _(Integer)_: Minimum and maximum drop count per successful mission.

### Moons
Planets can have multiple orbiting natural moons rendered on the telescope map:
* `distance` _(Float)_: Orbital distance from the center of the parent planet.
* `speed` _(Float)_: Rotation speed around the parent planet.
* `angle` _(Float)_: Initial angular starting position in degrees (0.0 to 360.0).
* `size` _(Integer)_: Pixel diameter of the moon dot.
* `color` _(String)_: Hexadecimal color code ("RRGGBB" format).

***

Here is an example of a star system from the config:
```json
 {
      "id": 4,
      "x": -3500.0,
      "y": -1200.0,
      "isBinary": false,
      "sunRadius": 22,
      "sunColor": "D91AFF",
      "starThreats": [
        "HEAT",
        "RADIATION"
      ],
      "starLoot": [
        {
          "item": "exolith:spectral_dust",
          "tool": "SCOOP",
          "min": 2,
          "max": 4
        },
        {
          "item": "minecraft:magma_block",
          "tool": "SCOOP",
          "min": 3,
          "max": 5
        }
      ],
      "planets": [
        {
          "id": "20",
          "translationKey": "space.exolith.planet.20.a",
          "type": "TOXIC",
          "orbitRadiusX": 215.0,
          "orbitRadiusY": 75.25,
          "orbitSpeed": 0.0003,
          "size": 46,
          "threats": [
            "RADIATION"
          ],
          "loot": [
            {
              "item": "exolith:raw_anti_gravel",
              "tool": "SURFACE",
              "min": 2,
              "max": 9
            },
            {
              "item": "minecraft:ender_pearl",
              "tool": "SURFACE",
              "min": 3,
              "max": 6
            }
          ],
          "moons": [
            {
              "distance": 46.0,
              "speed": 0.025,
              "angle": 45.0,
              "size": 3,
              "color": "D8D8D8"
            }
          ]
        }
      ],
      "asteroidBelts": [
         340.0
      ]
    }
```


