clamav
======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-clamav
    : ${V:=x.y}

    [[ "$V" == "1.5" ]] && V=1.5.z
    [[ "$V" == "1.4" ]] && V=1.4.z

    PROCS=(clamav)
    INFO="ClamAV (5)"
