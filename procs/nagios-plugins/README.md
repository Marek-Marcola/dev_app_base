nagios-plugins
==============

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-nagios-plugins
    : ${V:=x.y}

    [[ "$V" == "2.5" ]] && V=2.5.z
    [[ "$V" == "2.4" ]] && V=2.4.z

    PROCS=(nagios-plugins)
    INFO="Nagios Plugins (2.5 2.4)"
