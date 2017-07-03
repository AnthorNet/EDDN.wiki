# What is EDDN?

The **Elite: Dangerous Data Network** is a system for willing Commanders to share dynamic data about the galaxy with others. By pooling data in a common format, tools and analyses can be produced that add an even greater depth and vibrancy to the in-game universe.

EDDN is not run by or affiliated with [Frontier Developments](http://www.frontier.co.uk/).

# Using EDDN

How you use EDDN depends on who you are:

## Trading software users

If you use one of the following trading tools then you're already taking advantage of data supplied by the EDDN network:

| Tool                                                         | Commander  |
| ------------------------------------------------------------ | ---------- |
| [eddb](http://eddb.io/)                                      | themroc    |
| [ED-TD](http://ed-td.space/)                                 | AnthorNet  |
| [Elite Trade Net](http://etn.io/)                            | Joe113     |
| [Inara](http://inara.cz)                                     | Artie      |
| [Maddavo's Market Share](http://www.davek.com.au/td/)        | maddavo    |
| [Roguey's](http://roguey.co.uk/elite-dangerous/)             | Roguey     |
| [Thrudd's Trading Tools](http://www.elitetradingtool.co.uk/) | Thrudd     |
| [ED-Intelligent Boardcomputer Extension](https://github.com/Duke-Jones/ED-IBE)    | Duke Jones |
| [edda](https://github.com/troydm/edda/)                      | troydm |
  

## Player tools
If you're playing E:D on PC or Mac please consider running one of the following apps to contribute data to EDDN for your own and others' benefit:

| Tool                                                                              | Commander     |
| --------------------------------------------------------------------------------- | ------------- |
| [E:D Market Connector](https://github.com/Marginal/EDMarketConnector/wiki)        | Otis B.       |
| [ED-Intelligent Boardcomputer Extension](https://github.com/Duke-Jones/ED-IBE)    | Duke Jones    |
| [edce-client](https://github.com/Andargor/edce-client/)                           | Andargor      |
| [EDDI](https://github.com/cmdrmcdonald/EliteDangerousDataProvider)                | cmdrmcdonald  |
| [EDDiscovery](https://github.com/EDDiscovery/EDDiscovery)                         | Finwen        |
| [Elite G19s Companion app](https://forums.frontier.co.uk/showthread.php/226782)   | MagicMau      |
| [Elite Virtual Assistant](https://itunes.apple.com/us/app/eva/id1098763533)       |               |
| [Trade Dangerous + EDAPI](https://bitbucket.org/orphu/edapi/overview/)            | orphu         |

If your preferred trading tool or app isn't on these lists ask the developer to incorporate support for EDDN!


## App developers (data uploaders)

To upload market data to EDDN, you'll need to make a POST request to the URL:

* https://eddn.edcd.io:4430/upload/

The body of the request should be a JSON-format message corresponding to one of the supported [schemas](https://github.com/EDSM-NET/EDDN/tree/master/schemas), e.g.:

```JSON
{
  "$schemaRef": "https://eddn.edcd.io/schemas/shipyard/2",
  "header": {
    "uploaderID": "Bill",
    "softwareName": "My excellent app",
    "softwareVersion": "0.0.1"
  },
  "message": {
    "systemName": "Munfayl",
    "stationName": "Samson",
    "timestamp": "2016-10-01T16:01:18Z",
    "ships": [
      "Adder",
      "Asp_Scout",
      "CobraMkIII",
      "Python",
      "SideWinder",
      "Viper"
    ]
  }
}
```

There are two readily accessible sources for this data; the [Companion API](https://forums.frontier.co.uk/showthread.php?t=218658&p=3371472#post3371472) which supplies data that can be used for the commodity, outfitting and shipyard schemas and (from E:D 2.2) the [Journal](http://hosting.zaonce.net/community/journal/v10/Journal_Manual_v10.pdf) which supplies data that can be used for the journal and blackmarket schemas.

When using the Companion API please be aware that the server that supplies this data sometimes lags behind the game - usually by a few seconds, sometimes by minutes. You MUST check in the data from the API that the Cmdr is docked (`["commander"]["docked"]` is `True`) and that the station and system (`["lastStarport"]["name"]` and `["lastSystem"]["name"]`) match those reported from the Journal before using the data for the commodity, outfitting and shipyard schemas.

EDDN is intended to transport generic data not specific to any particular Cmdr and to reflect the data that a player would see in-game in station services or the local map. To that end, uploading apps SHOULD ensure that messages do not contain any Cmdr-specific data (other than uploaderID). In practice this means:

* commodity: Skip commodities with `"categoryname": "NonMarketable"` (i.e. limpets - not purchasable in station market).
* outfitting: Skip items whose availability depends on the Cmdr's status rather than on the station. Namely:
  - Items that aren't weapons/utilities (`Hpt_*`), standard/internal modules (`Int_*`) or armour (`*_Armour_*`) (i.e. bobbleheads, decals, paintjobs and shipkits).
  - Items that have a non-null `"sku"` property, unless its `"ELITE_HORIZONS_V_PLANETARY_LANDINGS"` (i.e. PowerPlay items).
  - The `"Int_PlanetApproachSuite"` module (not purchasable in station outfitting).
* shipyard: *Include* ships listed in the `"unavailable_list"` property (i.e. available at this station, but not to this Cmdr).
* journal/docked: Strip out the `"CockpitBreach"` property.
* journal/FDSJump: Strip out the `"BoostUsed"`, `"FuelLevel"`, `"FuelUsed"` and `"JumpDist"` properties.

Some of these requirements are also enforced by the schemas.

You MUST NOT send information from Beta versions of the game universe using these schemas. You MAY send such information using the .../test versions of these schemas.

## Trading tool developers (data consumers)

EDDN provides a continuous stream of information from uploaders. To use this data you'll need to connect to the stream using ZeroMQ (a library is probably available for your language of choice).

Currently available relays:
* tcp://eddn.edcd.io:9500

You'll need to use your ZeroMQ library to connect to that stream, then zlib-decompress (as simple as zlib.decompress(message) in Python!) the messages as they come over the stream. And that's all - you then have access to all the data being uploaded to the network, almost instantly.

Consumers of data SHOULD examine the $schemaRef property to determine what kind of message has been received, and what if any processing to carry out on the data.

Sample applications are [available](https://github.com/EDSM-NET/EDDN/tree/master/examples). These simply dump the data to the console - you'll probably want to do something more exciting with it!

# What is EDDN?

The **Elite: Dangerous Data Network** is a system for willing Commanders to share dynamic data about the galaxy with others. By pooling data in a common format, tools and analyses can be produced that add an even greater depth and vibrancy to the in-game universe.

EDDN is not run by or affiliated with [Frontier Developments](http://www.frontier.co.uk/). Hosting has been very generously provided by [Vivio Technologies](https://www.viviotech.net/).

# Using EDDN

How you use EDDN depends on who you are:

## Trading software users

If you use one of the following trading tools then you're already taking advantage of data supplied by the EDDN network:

| Tool                                                         | Commander  |
| ------------------------------------------------------------ | ---------- |
| [eddb](http://eddb.io/)                                      | themroc    |
| [ED-TD](http://ed-td.space/)                                 | AnthorNet  |
| [Elite Trade Net](http://etn.io/)                            | Joe113     |
| [Inara](http://inara.cz)                                     | Artie      |
| [Maddavo's Market Share](http://www.davek.com.au/td/)        | maddavo    |
| [Roguey's](http://roguey.co.uk/elite-dangerous/)             | Roguey     |
| [Thrudd's Trading Tools](http://www.elitetradingtool.co.uk/) | Thrudd     |
| [ED-Intelligent Boardcomputer Extension](https://github.com/Duke-Jones/ED-IBE)    | Duke Jones |
| [edda](https://github.com/troydm/edda/)                      | troydm |
  

## Player tools
If you're playing E:D on PC or Mac please consider running one of the following apps to contribute data to EDDN for your own and others' benefit:

| Tool                                                                              | Commander     |
| --------------------------------------------------------------------------------- | ------------- |
| [E:D Market Connector](https://github.com/Marginal/EDMarketConnector/wiki)        | Otis B.       |
| [ED-Intelligent Boardcomputer Extension](https://github.com/Duke-Jones/ED-IBE)    | Duke Jones    |
| [edce-client](https://github.com/Andargor/edce-client/)                           | Andargor      |
| [EDDI](https://github.com/cmdrmcdonald/EliteDangerousDataProvider)                | cmdrmcdonald  |
| [EDDiscovery](https://github.com/EDDiscovery/EDDiscovery)                         | Finwen        |
| [Elite G19s Companion app](https://forums.frontier.co.uk/showthread.php/226782)   | MagicMau      |
| [Elite Virtual Assistant](https://itunes.apple.com/us/app/eva/id1098763533)       |               |
| [Trade Dangerous + EDAPI](https://bitbucket.org/orphu/edapi/overview/)            | orphu         |

If your preferred trading tool or app isn't on these lists ask the developer to incorporate support for EDDN!


## App developers (data uploaders)

To upload market data to EDDN, you'll need to make a POST request to the URL:

* https://eddn.edcd.io:4430/upload/

The body of the request should be a JSON-format message corresponding to one of the supported [schemas](https://github.com/jamesremuscat/EDDN/tree/master/schemas), e.g.:

```JSON
{
  "$schemaRef": "http://schemas.elite-markets.net/eddn/shipyard/2",
  "header": {
    "uploaderID": "Bill",
    "softwareName": "My excellent app",
    "softwareVersion": "0.0.1"
  },
  "message": {
    "systemName": "Munfayl",
    "stationName": "Samson",
    "timestamp": "2016-10-01T16:01:18Z",
    "ships": [
      "Adder",
      "Asp_Scout",
      "CobraMkIII",
      "Python",
      "SideWinder",
      "Viper"
    ]
  }
}
```

There are two readily accessible sources for this data; the [Companion API](https://forums.frontier.co.uk/showthread.php?t=218658&p=3371472#post3371472) which supplies data that can be used for the commodity, outfitting and shipyard schemas and (from E:D 2.2) the [Journal](http://hosting.zaonce.net/community/journal/v10/Journal_Manual_v10.pdf) which supplies data that can be used for the journal and blackmarket schemas.

When using the Companion API please be aware that the server that supplies this data sometimes lags behind the game - usually by a few seconds, sometimes by minutes. You MUST check in the data from the API that the Cmdr is docked (`["commander"]["docked"]` is `True`) and that the station and system (`["lastStarport"]["name"]` and `["lastSystem"]["name"]`) match those reported from the Journal before using the data for the commodity, outfitting and shipyard schemas.

EDDN is intended to transport generic data not specific to any particular Cmdr and to reflect the data that a player would see in-game in station services or the local map. To that end, uploading apps SHOULD ensure that messages do not contain any Cmdr-specific data (other than uploaderID). In practice this means:

* commodity: Skip commodities with `"categoryname": "NonMarketable"` (i.e. limpets - not purchasable in station market).
* outfitting: Skip items whose availability depends on the Cmdr's status rather than on the station. Namely:
  - Items that aren't weapons/utilities (`Hpt_*`), standard/internal modules (`Int_*`) or armour (`*_Armour_*`) (i.e. bobbleheads, decals, paintjobs and shipkits).
  - Items that have a non-null `"sku"` property, unless its `"ELITE_HORIZONS_V_PLANETARY_LANDINGS"` (i.e. PowerPlay items).
  - The `"Int_PlanetApproachSuite"` module (not purchasable in station outfitting).
* shipyard: *Include* ships listed in the `"unavailable_list"` property (i.e. available at this station, but not to this Cmdr).
* journal/docked: Strip out the `"CockpitBreach"` property.
* journal/FDSJump: Strip out the `"BoostUsed"`, `"FuelLevel"`, `"FuelUsed"` and `"JumpDist"` properties.

Some of these requirements are also enforced by the schemas.

You MUST NOT send information from Beta versions of the game universe using these schemas. You MAY send such information using the .../test versions of these schemas.

## Trading tool developers (data consumers)

EDDN provides a continuous stream of information from uploaders. To use this data you'll need to connect to the stream using ZeroMQ (a library is probably available for your language of choice).

Currently available relays:
* tcp://eddn.edcd.io:9500

You'll need to use your ZeroMQ library to connect to that stream, then zlib-decompress (as simple as zlib.decompress(message) in Python!) the messages as they come over the stream. And that's all - you then have access to all the data being uploaded to the network, almost instantly.

Consumers of data SHOULD examine the $schemaRef property to determine what kind of message has been received, and what if any processing to carry out on the data.

Sample applications are [available](https://github.com/jamesremuscat/EDDN/blob/master/examples/). These simply dump the data to the console - you'll probably want to do something more exciting with it!

# Contact

* [EDCD Discord](https://discord.gg/XBsdCq9)
* [E:D forum thread](https://forums.frontier.co.uk/showthread.php/361819-EDDN-Elite-Dangerous-Data-Network?p=5685266#post5685266)

