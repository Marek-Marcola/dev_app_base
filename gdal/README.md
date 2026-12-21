gdal
====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-gdal
    : ${V:=x.y}
    : ${D:=/opt/local}

    [[ "$V" == "3.13" ]] && V=3.13.z

    : ${V_PROJ:=x.y.z}

    PROCS=(gdal)
    INFO="gdal (3.13)"
