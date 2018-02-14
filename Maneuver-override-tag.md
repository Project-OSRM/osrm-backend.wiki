As of OSRM 5.16, OSRM supports a data-driven way to set the turn instructions returned by the routing engine.

The primary purpose here is to allow a human override when OSRM's network analysis/heuristics get the instruction type wrong, or don't yet have sufficient logic to cope with some complicated situation.

Overrides are encoded in the OSM data in the form of [relations](https://wiki.openstreetmap.org/wiki/Relation).  The relation described the maneuver, and what instructions should be emitted there.  These values will be used in preference to any internally calculated instructions.

## The `maneuver` relation

In XML form, a `maneuver` relation looks like this:

```xml

<relation>
  <tag k="type" v="maneuver"/>
  <member type="way" ref="1234" role="from"/>
  <member type="way" ref="4567" role="to"/>
  <member type="node" ref="999" role="via"/>
  <tag k="maneuver" v="uturn"/>
  <tag k="direction" v="slight_left"/>
</relation>
```

The important `tag`s on the relation are:

| tag | description |
|--|--|
| `type=maneuver` | This marks the relation as a `maneuver` relation that OSRM will use |
| `maneuver=XXX` | This tells OSRM what `maneuver` to emit instead of the internally calculated value. |
| `direction=XXX` | This tells OSRM what direction the maneuver is in. |

Both `maneuver=` and `direction=` are optional.  If neither is supplied, the relation will have no effect.

The `member` values are as follows:

| `role` | `type` | Description |
|--|--|--|
| `from` | `way` | **Required**, only one member.  The first way that describes the maneuver. |
| `to` | `way` | **Required**, only one member.  The last way that describes the maneuver. |
| `via` | `way` | **Optional**, zero or more members.  Any ways that connect the `from` and `to` ways to form a complete path. |
| `via` | `node` | **Required**, only one member.  The point at which the override will be applied. |

The `members` identify the actual maneuver itself.  If a route is calculated that traverses the `from`, `via`, and `to` members, then the override matches, and the `maneuver=` and `direction=` overrides will be applied at the `via` node.

---
### Tag details

#### `maneuver=XXX`

The `maneuver=` tag allows you to modify the type of instruction emitted by OSRM at a location.  The main use
here is to emit the instruction type that a human would expect, when OSRM's understanding of the OSM model
falls down.  Many intersections in OSM have complex "internal edges" that don't match anything you can see on the road, and it can be difficult to emit instructions that match what a human would expect.  The `maneuver=` tag can be used to override values that OSRM comes up with on its own.

The `maneuver=` tag may contain the following values:

| Value | Description |
|--|--|
| `uturn` |  OSRM should emit a `uturn` instruction at the `via` location |
| `continue` | OSRM should emit a `continue` instruction at the `via` location |
| `turn` | OSRM should emit a `turn` instruction at the `via` location |
| `fork` | OSRM should emit a `fork` instruction at the `via` location |
| `suppress` | OSRM should emit no instruction at the `via` location |

#### `direction=XXX`

OSRM makes a best-guess at turn angles based on the shape of the drawn OSM geometry.  For complex intersections, sometimes this guess is wrong, and a human on the ground will perceive a different angle than what is drawn in OSM.  Overriding the `direction=XXX` value allows you to set a "human perceived" angle for a maneuver.

The `direction=XXX` tag may contain the following values:

| Value | Description |
|--|--|
| `left` | The maneuver at the `via` location is a `left` |
| `slight_left` | The maneuver at the `via` location is a `slight_left` |
| `sharp_left` | The maneuver at the `via` location is a `sharp_left` |
| `sharp_right` | The maneuver at the `via` location is a `sharp_right` |
| `slight_right` | The maneuver at the `via` location is a `slight_right` |
| `right` | The maneuver at the `via` location is a `right` |

## Examples

TODO