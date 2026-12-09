nagios-nrpe
===========

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-nagios-nrpe
    : ${V:=x.y}

    [[ "$V" == "4.2" ]] && V=4.2.z
    [[ "$V" == "4.1" ]] && V=4.1.z

    PROCS=(nagios-nrpe)
    INFO="Nagios NRPE (4.2 4.1)"
