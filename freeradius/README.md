freeradius
==========

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-freeradius
    : ${V:=x.y}

    [[ "$V" == "3.2" ]] && V=3.2.z
    [[ "$V" == "3.0" ]] && V=3.0.z

    PROCS=(freeradius)
    INFO="FreeRADIUS (3.2 3.0)"
