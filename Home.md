Welcome to the data2services-ecosystem wiki! You will find documentation related to the Data2Services ecosystem.

## Git issues

Fix newlines issues for Windows 

```shell
# WARNING: fix newlines bug on Windows 
git config --global core.autocrlf false
```

## Docker issues

[Docker](https://docs.docker.com/install/) is required to run the pipeline.

If Docker can't access internet when building you might want to change the DNS. 
E.g.: Getting error `wget: unable to resolve host address` when building an image.

- On Linux: `vim /etc/resolv.conf` > `nameserver 8.8.8.8`
- On Windows: `Docker Settings > Network > DNS Server > Fixed: 8.8.8.8`
