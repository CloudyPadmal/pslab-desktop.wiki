Do a system wide clean up removing old PSLab resource
```
$ find /usr/* -name "PSL*"
/usr/lib/python3/dist-packages/PSL_Apps-1.0.0.egg-info
/usr/lib/python3/dist-packages/PSL
/usr/lib/python3/dist-packages/PSL_Apps
/usr/lib/python3/dist-packages/PSL-1.0.0-py3.7.egg-info
/usr/lib/python3/dist-packages/PSL-1.0.0.egg-info
/usr/lib/python2.7/dist-packages/PSL
/usr/lib/python2.7/dist-packages/PSL-1.0.0.egg-info
/usr/share/pslab/psl_res/HTML/screenshots/PSL_DSM501A.png
/usr/share/pslab/psl_res/HTML/screenshots/PSL_sensorpendulum.png
/usr/share/pslab/psl_res/HTML/screenshots/PSL_sensorpendulum_fit.png
/usr/share/pslab/psl_res/HTML/images/PSL_DSM501A.png
```

***

```
$ find /usr/* -name "pslab"
/usr/share/doc/pslab
/usr/share/pslab
```

***

```
$ find /opt/* -name "pslab-*"
/opt/pslab-desktop
/opt/pslab-desktop-apps
/opt/pslab-python
```

***

```
$ find /usr -name "Experiments"
/usr/bin/Experiments
```
