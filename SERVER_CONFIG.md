# Server config settings

Add these to your server's `exe/linux/localOptions.cfg` (or wherever you keep your overrides).
Use your own addresses, database login and secret keys; none are included here.

## Required for Hoth

```
[CentralServer]
startPlanet=hoth
```

Add `startPlanet=hoth` next to the other `startPlanet=` lines so a game server is started for Hoth.
If memory is tight you can comment out zones you don't use (for example the unused
`space_npe_falcon*` and `space_ord_mantell` zones).

## Atmospheric flight

```
[GameServer]
atmosphericFlight=true              ; true = everyone, false = no one, not set = admin accounts only
atmosphericFlightSpaceHeight=2000   ; metres; climbing past this over a planet enters space (default 2000)
;atmosphericFlightDebugLog=/home/swg/atmo_flight_debug.txt   ; optional debug log, off when not set
```

## Hoth developer tool (optional)

```
[GameServer]
;hothTerrainSurvey=true   ; writes a terrain height survey to /home/swg/hoth_survey.txt on start
```

## Network and performance (what the SWG 2.0 server ran with)

```
[ConnectionServer]
clientMaxDataHoldTime=2

[SharedNetwork]
maxDataHoldTime=5

[SharedFoundation]
frameRateLimit=30

[GameServer]
groundFrameRateLimit=30
spaceFrameRateLimit=20
buildingUpdateRadiusMultiplier=4
updateRange1Packets=150
updateRange2Packets=140
updateRange3Packets=130
updateRange4Packets=120
updateRange5Packets=110
updateRange6Packets=100
updateRange7Packets=80
```

## Public access for a server behind NAT (optional)

```
[LoginServer]
externalClientAddress=<your public IP or host name>
```

Players outside the server's private network are given this address (and the public connection
port); players on the same network keep the local address. Leave it unset and nothing changes.

## Logs written by the modules

- `/home/swg/hoth_planet.log`: Hoth sector build on each start
- `/home/swg/mensix_space_terminal.log`: Mustafar starship terminal placement
- `/home/swg/space_terminals.log`: which launch point each starship terminal picked
