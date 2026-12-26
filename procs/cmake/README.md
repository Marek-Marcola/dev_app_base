cmake
=====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-cmake
    : ${V:=x}
    : ${D:=/opt/local}

    [[ "$V" == "4" ]] && V=4.y.z
    [[ "$V" == "3" ]] && V=3.y.z

    PROCS=(cmake)
    INFO="cmake (4 3)"
