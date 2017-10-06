## Radiation Effects

Radiation in Kerbal Health accumulates and gradually but permanently reduces maximum Health Points that a kerbal can have. Radiation is measured in banana equivalent doses (bananas, for short) per day. By default, 1e7 (10,000,000) bananas reduce max HP by 25%. Therefore, 4e7 bananas will kill any kerbal, even if his/her health is full. As of v.1.0.0, there is no way to reduce accumulated dose, so watch it carefully!

## Sources of Radiation

There are two types of radiation in Kerbal Health: cosmic radiation and artificial radiation. The former affects all assigned kerbals, but its strength depends on the location of the vessel. Artificial radiation is produced by certain craft parts such as nuclear engines and reactors.

The main radiation formula is this:

    Radiation = Exposure x (LocationCoefficient x CosmicRadiation + ArtificialRadiation)

Exposure is measured in percent and is 100% by default. Kerbals on EVA are more vulnerable to radiation and have 1000% exposure. Exposure can be lowered with Shielding (see below).

### Cosmic Radiation

Cosmic Radiation consists of Solar Radiation and Galactic Rays. Galactic radiation is uniform everywhere while solar radiation follows the square root law:

    SolarRadiation = NominalSolarRadiation x SunDistance ^ (-2),
where SunDistance is measured in Astronomic Units (distance from the Sun to the home planet). At 1 AU from the Sun, both solar and galactic radiation are 5,000 bananas/day each.

### Artificial Radiation

Artificial Radiation is created by certain parts. The stock game only contains one such part: NERV engine, which produces 250 bananas/day. RTGs are not radioactive, because they use Plutonium-238, which is much safer than Uranium. You can check a part's radioactivity by holding mouse over it in the Editor.

## Location Modifiers

The actual level of cosmic radiation that reaches the vessel depends on its altitude, presence of the atmosphere and whether it is on/near a planet or a moon. Here are the radiation levels in different locations, on a planet, at 1 AU from the Sun:
- Interplanetary space: 10,000 bananas/day (100%)
- In space high: 5,000 bananas/day (50%)
- In space low: 1,000 bananas/day (10%)
- High atmosphere: 200 bananas/day (2%)
- Low atmosphere: 10 bananas/day (0.1%)
- Altitude under 1% of body's radius (e.g. 6 km for Kerbin): 50% less radiation (e.g. 5 for Kerbin, 500 for a non-atmospheric planet)

Moons don't have a magnetosphere of their own, so they have different values:
- In space above a non-atmospheric moon: 5,000 bananas/day (50%, same as in space high for planets)
- Atmospheric moon, flying high: 1,000 bananas/day (10%)
- Atmospheric moon, flying low and on the ground: 50 bananas/day (1%)
- Altitude under 1% of body's radius (e.g. 2 km for Moon): 50% less radiation (e.g. 2,500 for an airless moon)

## Radiation Protection

The only way to reduce the amount of radiation your kerbals receive is by reducing their Exposure with Shielding. The bigger the vessel, the more Shielding you will need, but you will never achieve 0% exposure due to diminishing returns:

    Exposure = 2 ^ (- Shielding x (CrewCapacity ^ (-2/3))

*Example: A simple 1-man pod with a shielding rating of 1 will have an exposure of 50%. It means that 50% of radiation (both cosmic and artificial) will reach the kerbal inside. A shielding rating of 7 will bring this value to about 1% (because 2^-7=0.0078125). But a 2-seat vessel will require a shielding rating of 11 to achieve the same exposure. These figures are shown in the Health Report window in the Editor.*

There are three ways to increase Shielding. First, it is provided by a special resource called, ehm, Radiation Shielding. You can add this resource to most crewed parts and to some others too. 1 unit of Radiation Shielding weighs 0.1 t and provides, you guessed it, 1 level of Shielding. Just note that, by default, this resource is empty, so you'll have to add it to the parts in the Editor if you want radiation protection.

If it's not enough, Shielding is also provided by certain craft parts: heat shields (ablator is not required), panels and very large cargo bays. You can further strengthen them by adding more Radiation Shielding.

Lastly, for the most creative, some other resources can also be used as radiation protection: Lead and Water (or WasteWater) at the moment. When used with right mods, it allows you to even produce your own makeshift shielding in-situ.

## See Also

Use this [tool to calculate radiation effects](https://docs.google.com/spreadsheets/d/1uAGrzg9ACDa8Uhtq9Fa45t2zmLikVAC9YH13eZiFzHw/edit?usp=sharing). You need to copy it to your Google Drive or download it as an XLSX to be able to edit.