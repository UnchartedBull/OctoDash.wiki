If you ever need to install a specific version of OctoDash, whether for testing or to mitigate a bug in the latest version, you can roll back to an earlier version by running the following commands:

```sh
version="2.4.0"
wget -O octodash.deb https://github.com/UnchartedBull/OctoDash/releases/download/v$version/octodash_$version_$(dpkg --print-architecture).deb
sudo dpkg -i octodash.deb
```

Replace the `version` variable with the desired OctoDash version you wish to install.  Then, restart OctoDash (or reboot the system)!