> ARCHIVE
>
> This project is no longer maintained.
>
> Airspace data for ASSelect is now generated directly from the digital
> version of the UK AIP.
>
> If you are looking for simple airspace data to use with your own
> application you can get the latest ASSelect data in GeoJSON format
> from <https://asselect.uk/airspace.geojson>. (And similarly for
> rat.geojson and loa.geojson.)
>
> If you are interested in how the new data is generated see
> [GitHub](https://github.com/ahsparrow/aip_airspace).

## Airspace data for the United Kingdom

Airspace data in YAIXM format.

The data is split into five files:

1. airspace.yaml - Airspace data from the UK Aeronautical Information Package

2. loa.yaml - BGA Letters of Agreement (see https://members.gliding.co.uk/library/loas)

3. obstacle.yaml - Obstacle data from the data file listed in section ENR 5.4
   of the UK AIP.

4. rat.yaml - RA(T) data from mauve AICs

5. service.yaml - Radio frequencies

## YAIXM

YAIXM is a simplified version of the FAA/EUROCONTOL Aeronautical
Information Exchange Model (AIXM) using YAML.

AIXM was chosen as the underlying model because it provides a ready made
mapping of the AIP to computer readable data. The AIP itself is (or,
possibly, will be) built on AIXM data, though unfortunately this data
isn't publicly available.

YAML is a data serialisation format specifically designed to be human
readable and writable. This is important - YAIXM data is entered manually
from the AIP.

YAIXM data can be parsed directly (YAML libraries are available for all
common computer languages) or converted to JSON before parsing.

### Schema

YAML doesn't have a schema language. However YAIXM data can
be mapped directly to/from JSON, so [JSON Schema](http://json-schema.org/)
can be used instead. The JSON schema for YAIXM can be found on 
[GitHub](https://github.com/ahsparrow/airspace_utils/yaixm/data/schema.yaml).

### Contributing

I'm Alan Sparrow

YAIXM is on [GitHub](https://github.com/ahsparrow/airspace).

Please get in touch, via GitHub or otherwise. If you've got something
to contribute it would be very welcome.

### Airspace type coding

type        | localtype   | description
------------|-------------|------------
ATZ         |             | Air traffic zone
CTA         |             | Control area
CTR         |             | Control zone
D           |             | Danger area
D_OTHER     | DZ          | Drop zone
D_OTHER     | LASER       | Laser site
D_OTHER     | GLIDER      | Wave box, or LOA area (with LOA rule)
D_OTHER     | HIRTA       | HIRTA
D_OTHER     | GVS         | Gas venting station
OTHER       | GLIDER      | Gliding site
OTHER       | ILS         | Instrument landing system
OTHER       | MATZ        | Military ATZ
OTHER       | NOATZ       | Training airfield
OTHER       | RMZ         | Radio mandatory zone
OTHER       | TMZ         | Transponder mandatory zone
OTHER       | UL          | Ultralight airfield
P           |             | Prohibited area
R           |             | Restricted area
TMA         |             | Terminal manouvering area

