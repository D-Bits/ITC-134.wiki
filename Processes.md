
# What is a process?

Anything that the OS allocates resources 
Resources include:
 
* Memory addresses 
* CPU cycles
* CPU Priorities (nice value) for processes

# What a process is made of

* Identity: PID (Process ID) and user

Process example (ps aux | grep term):

l-debian:~$ ps aux | grep term
dana      8786  0.7  0.6 411536 27292 ?        Sl   13:23   0:00 /usr/lib/gnome-terminal/gnome-terminal-server
dana      8911  0.0  0.0  12728  2168 pts/0    S+   13:23   0:00 grep term
dana@mysql-debian:~$

# Process Permissions

* Proces permissionsto the filesystem are locked down by the user and group permissions 

# Process Tree 

systemd─┬─ModemManager─┬─{gdbus}
        │              └─{gmain}
        ├─NetworkManager─┬─dhclient
        │                ├─{NetworkManager}
        │                ├─{gdbus}
        │                └─{gmain}
        ├─accounts-daemon─┬─{gdbus}
        │                 └─{gmain}
        ├─acpid
        ├─apache2───5*[apache2]
        ├─at-spi-bus-laun─┬─dbus-daemon
        │                 ├─{dconf worker}
        │                 ├─{gdbus}
        │                 └─{gmain}
        ├─at-spi2-registr───{gdbus}
        ├─atd
        ├─avahi-daemon───avahi-daemon
        ├─bluetoothd
        ├─colord─┬─{gdbus}
        │        └─{gmain}
        ├─cron
        ├─cups-browsed
        ├─cupsd
        ├─2*[dbus-daemon]
        ├─dbus-launch
        ├─dconf-service─┬─{gdbus}
        │               └─{gmain}
        ├─dleyna-renderer───{gdbus}
        ├─evolution-calen─┬─{dconf worker}
        │                 ├─{evolution-calen}
        │                 ├─{gdbus}
        │                 ├─{gmain}
        │                 └─2*[{pool}]
        ├─evolution-sourc─┬─{gdbus}
        │                 └─{gmain}
        ├─exim4
        ├─gconfd-2
        ├─gdm3─┬─Xorg
        │      ├─gdm-session-wor─┬─7*[gdm-session-wor─┬─{gdbus}]
        │      │                 │                    └─{gmain}]
        │      │                 ├─x-session-manag─┬─applet.py───{gmain}
        │      │                 │                 ├─evolution-alarm─┬─{cal-client-dbu+
        │      │                 │                 │                 ├─{dconf worker}
        │      │                 │                 │                 ├─{evolution-alar+
        │      │                 │                 │                 └─{gdbus}
        │      │                 │                 ├─gnome-settings-─┬─{dconf worker}
        │      │                 │                 │                 ├─{gdbus}
        │      │                 │                 │                 ├─{gmain}
        │      │                 │                 │                 └─{pool}
        │      │                 │                 ├─gnome-shell─┬─{JS GC Helper}
        │      │                 │                 │             ├─{JS Sour~ Thread}
        │      │                 │                 │             ├─{dconf worker}
        │      │                 │                 │             ├─{gdbus}
        │      │                 │                 │             ├─{gmain}
        │      │                 │                 │             ├─{pool}
        │      │                 │                 │             └─{threaded-ml}
        │      │                 │                 ├─nm-applet─┬─{dconf worker}
        │      │                 │                 │           └─{gdbus}
        │      │                 │                 ├─ssh-agent
        │      │                 │                 ├─tracker-extract─┬─{dconf worker}
        │      │                 │                 │                 ├─{gdbus}
        │      │                 │                 │                 ├─{gmain}
        │      │                 │                 │                 └─10*[{pool}]
        │      │                 │                 ├─tracker-miner-a─┬─{gdbus}
        │      │                 │                 │                 └─{gmain}
        │      │                 │                 ├─tracker-miner-f─┬─{dconf worker}
        │      │                 │                 │                 ├─{gdbus}
        │      │                 │                 │                 └─{gmain}
        │      │                 │                 ├─tracker-miner-u─┬─{gdbus}
        │      │                 │                 │                 └─{gmain}
        │      │                 │                 ├─zeitgeist-datah─┬─{gdbus}
        │      │                 │                 │                 ├─{gmain}
        │      │                 │                 │                 └─{pool}
        │      │                 │                 ├─{dconf worker}
        │      │                 │                 ├─{gdbus}
        │      │                 │                 └─{gmain}
        │      │                 ├─{gdbus}
        │      │                 ├─{gmain}
        │      │                 └─{pool}
        │      ├─{gdbus}
        │      ├─{gdm SIGUSR1 cat}
        │      └─{gmain}
        ├─gnome-keyring-d─┬─{dconf worker}
        │                 ├─{gdbus}
        │                 ├─{gmain}
        │                 └─{timer}
        ├─gnome-shell-cal─┬─{cal-client-dbus}
        │                 ├─{dconf worker}
        │                 ├─{gdbus}
        │                 └─{gnome-shell-cal}
        ├─gnome-terminal-─┬─bash───pstree
        │                 ├─gnome-pty-helpe
        │                 ├─{dconf worker}
        │                 ├─{gdbus}
        │                 └─{gmain}
        ├─goa-daemon─┬─{gdbus}
        │            ├─{gmain}
        │            └─{pool}
        ├─gsd-printer─┬─{gdbus}
        │             └─{pool}
        ├─gvfs-afc-volume─┬─{gdbus}
        │                 └─{gvfs-afc-volume}
        ├─gvfs-goa-volume───{gdbus}
        ├─gvfs-gphoto2-vo───{gdbus}
        ├─gvfs-mtp-volume───{gdbus}
        ├─gvfs-udisks2-vo─┬─{gdbus}
        │                 └─{gmain}
        ├─gvfsd───{gdbus}
        ├─gvfsd-burn─┬─{gdbus}
        │            └─14*[{pool}]
        ├─gvfsd-fuse─┬─{gdbus}
        │            ├─{gvfs-fuse-sub}
        │            └─2*[{gvfsd-fuse}]
        ├─gvfsd-metadata───{gdbus}
        ├─gvfsd-trash─┬─{gdbus}
        │             ├─{gmain}
        │             └─12*[{pool}]
        ├─login───bash
        ├─minissdpd
        ├─mission-control─┬─{dconf worker}
        │                 └─{gdbus}
        ├─mysqld_safe───mysqld───20*[{mysqld}]
        ├─ntpd
        ├─packagekitd─┬─{gdbus}
        │             └─{gmain}
        ├─polkitd─┬─{gdbus}
        │         └─{gmain}
        ├─2*[pulseaudio─┬─{alsa-sink-ES137}]
        │               └─{alsa-source-ES1}]
        ├─rpc.idmapd
        ├─rpc.statd
        ├─rpcbind
        ├─rsyslogd─┬─{in:imklog}
        │          ├─{in:imuxsock}
        │          └─{rs:main Q:Reg}
        ├─rtkit-daemon───2*[{rtkit-daemon}]
        ├─start-pulseaudi───xprop
        ├─2*[systemd───(sd-pam)]
        ├─systemd-journal
        ├─systemd-logind
        ├─systemd-udevd
        ├─tracker-store─┬─{dconf worker}
        │               ├─{gdbus}
        │               ├─{gmain}
        │               └─4*[{pool}]
        ├─udisksd─┬─{cleanup}
        │         ├─{gdbus}
        │         ├─{gmain}
        │         └─{probing-thread}
        ├─upowerd─┬─{gdbus}
        │         └─{gmain}
        ├─vmtoolsd───{gmain}
        ├─vmtoolsd
        ├─vmware-vmblock-───2*[{vmware-vmblock-}]
        ├─wpa_supplicant
        ├─zeitgeist-daemo───{gdbus}
        └─zeitgeist-fts─┬─cat
                        ├─{gdbus}
                        └─{gmain}
 

