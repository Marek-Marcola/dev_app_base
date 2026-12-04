hostapd
=======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-hostapd
    : ${V:=x}

    [[ "$V" == "2" ]] && V=2.y.z

    PROCS=(hostapd)
    INFO="Hostapd (2)"
