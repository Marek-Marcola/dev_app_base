mariadb
=======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-mariadb
    : ${V:=x.y}

    [[ "$V" == "12.3" ]] && V=12.3.z
    [[ "$V" == "11.8" ]] && V=11.8.z
    [[ "$V" == "11.4" ]] && V=11.4.z

    PROCS=(mariadb)
    INFO="MariaDB (12.3 11.8 11.4)"
