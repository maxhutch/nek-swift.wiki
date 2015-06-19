### start a tunnel
```
cetus$ ssh -L 52000:127.0.0.1:52000 tukey.alcf.anl.gov -N
```
### start the coaster
```
~/swift-k/dist/swift-svn/bin/coaster-service -p 52000 -nosec
```