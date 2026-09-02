The space system configuration file is located at `config/exolith/systems.json`. 
It allows you to customize existing star systems, adjust stellar colors, change loot tables, modify hazards, and add custom planets.

_**Important**: The config is created after joining the world. If the config is missing, use the `/exolith config reload` command._

## System & Star Parameters
* `id` _(Integer)_: Unique numeric identifier of the star system (0 = Home System, 1 = Helios, etc.).
* `x, y` _(Float)_: Coordinates of the star on the 2D Telescope Map.
* `isBinary` _(Boolean)_: Set to true if the system features binary revolving stars (e.g. System 5).
* `sunRadius` _(Integer)_: Visual radius/size of the central star in the telescope GUI.
* `sunColor` _(String)_: HEX color.
* `starThreats` _(Array of Strings)_: Environmental hazards applied to probes entering the planet's atmospheric:
   * `"HEAT"`: Requires Thermal Shield.
   * `"RADIATION"`: Requires Radiation Shield.
   * `"PRESSURE"`: Requires Reinforsed Hull.
   * `"NO_SUNLIGHT"`: Disables solar panels (WIP).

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
          "orbitSpeed": 0.0003000000142492354,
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
          "moons": []
        }
      ],
      "asteroidBelts": []
    }
```


