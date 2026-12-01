samba
=====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-samba
    : ${V:=x.y}

    [[ "$V" == "4.25" ]] && V=4.25.z
    [[ "$V" == "4.24" ]] && V=4.24.z

    PROCS=(samba)
    INFO="Samba (4.25 4.24)"
