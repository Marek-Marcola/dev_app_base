zoneminder
==========

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-zoneminder
    : ${V:="x.y"}

    [[ "$V" == "1.38" ]] && V="1.38.z"
    [[ "$V" == "1.36" ]] && V="1.36.z"

    PROCS=(zoneminder)
    INFO="zoneminder (1.38 1.36)"

    SRC_URI="https://github.com/ZoneMinder/ZoneMinder"
