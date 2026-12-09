python
======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-python
    : ${V:=x.y}
    : ${D:=/opt/local}

    [[ "$V" == "3.15" ]] && V=3.15.z
    [[ "$V" == "3.14" ]] && V=3.14.z
    [[ "$V" == "3.13" ]] && V=3.13.z
    [[ "$V" == "3.12" ]] && V=3.12.z
    [[ "$V" == "3.11" ]] && V=3.11.z

    PROCS=(python)
    INFO="Python (3.15 3.14 3.13 3.12 3.11)"
