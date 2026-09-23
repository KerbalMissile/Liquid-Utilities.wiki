## Basic Config

This is just around the most basic config for LU, it just sets density and drag for the whole global planet.

**Useful Information**

If no specific coordinates / location / map is present and properly wrote into the config, LU will assume your config is global. Global means that the config will be applied to the whole planet.

If you're not using a map (still good even if you are using a map), it's best to have one global default (or fallback), then set the smaller ones manually, either by a map or coordinates. A good example is having all of Kerbin be salt water, then setting the fresh water bodies separately.

The most basic config for LU looks like this:

```

LiquidUtilities
{
  Body
  {
    name = Kerbin
    Liquid
    {
      name = KerbinOceans
      type = SaltWater
      density = 1.025
      dragMultiplier = 1.07
    }
  }
}

```

Here's what everything does:

`name = Kerbin`, is the body you want to apply it to, it MUST match the name of the body in the original configs where its made, if not, it won't work.

`Liquid {}`, basically what liquid is present on the planet, you can have multiple of these modules on one `Body {}`

In Liquid's Module, here's what everything does:

`name = KerbinOceans`, is just the name for the liquid, it can be anything, just following the regular MM CFG rules.

`type = SaltWater`, can also be anything, basically the same as `name`, it's just an identifier for the mod.

`density = 1.025`, just sets the density of the water, 1.025 is the usual for salt water (1.0 for fresh, 1.2+ for brine or something like the dead sea)

`dragMultiplier = 1.07`, sets the drag multiplier for the water, basically how much more drag you'd get than usual when in the water. 1.07 is the usual for salt water (1.0 for fresh, 1.5 - 3.0 for brine or something like the dead sea)

## Map Usage

In the configs, to add a map, it is really simple. Here's an example:

```

LiquidUtilities
{
    Body
    {
        name = Mun
        Map
        {
            texture = 001_LiquidUtilities\Assets\Maps\map1.png
            Liquid
            {
                name = Ocean
                color = 0,0,255
                type = SaltWater
                density = 1.025
                dragMultiplier = 1.07
            }
            Liquid
            {
                name = FreshLake
                color = 0,255,0
                type = FreshWater
                density = 1.0
                dragMultiplier = 1.0
            }
        }
    }
}

```

The `Liquid` module just goes under a `Map` module instead of `Body`. Overall the same, just at the top, in the `Map` module. You MUST have a `texture = path\to\map.png` for it to work.

Then in each `Liquid`, the config stays the same but you add a `color = r,g,b` for the mod to figure out the color. It MUST match the same colour in the map or else it won't load. 

Like the basic config, you can have multiple `Liquid`'s in a `Map`

## Coordinate Usage

Basically, you can use coordinates instead of maps, it is harder, but an alternative incase you don't want to use maps.

```

LiquidUtilities
{
  Body
  {
    name = Kerbin
    Liquid
    {
      name = DoveLake
      type = FreshWater
      density = 1.0
      lat = -3.9252777777777776
      lon = -83.65361111111112
      radius = 5000
      dragMultiplier = 1.0
    }
  }
}

```

Here's what the different things do (as compared to the base config):

`lat = -3.9...`, just is the latitude of where you want this body to be.

`lon = -83.6...`, is just the longitude of where you want this body to be.

`radius = 5000`, just sets the radius for the body of liquid. If you're inside this radius, it will switch to the coordinate based config, rather than the global one.