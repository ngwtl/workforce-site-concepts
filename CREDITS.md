# Map data

The coastlines on the rotating globe are built from Natural Earth,
Admin 0 Countries, 1:110m scale, via the natural-earth-vector repository.

Natural Earth is in the public domain. No permission is needed to use it.
See https://www.naturalearthdata.com/about/terms-of-use/

The polygons are triangulated in longitude and latitude, subdivided so no
edge spans more than two degrees, then projected onto the sphere. Without the
subdivision the triangles chord through the globe and the ocean shows through
large countries. Built by `globe_tg.py`, kept with the project sources.

# Colours

Taken from tg-hr.com's own stylesheet: orange #ED942F, secondary orange
#F99E37, blue #2C9CDC, text #272727, grey #A0A0A0.
