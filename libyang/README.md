libyang
=======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-libyang
    : ${V:=x}

    [[ "$V" == "3" ]] && V=3.y.z
    [[ "$V" == "2" ]] && V=2.y.z

    PROCS=(libyang)
