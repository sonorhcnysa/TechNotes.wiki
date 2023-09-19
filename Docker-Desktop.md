### Port publish failure may be due to loopback interface binding

When using Docker Desktop for Windows, Linux containers execute in a Linux VM.  And the Linux VM's loopback interface, i.e. `localhost` is not connected to the Windows host's `localhost` interface.

If a service running in such a container binds to the loopback interface (I'm looking at you dotnet Kestrel), and though the container may publish the correct port (`-p 5000:5000`), the containerized service will not be accessible on the host's interface (`http://localhost:5000`) as likely intended.

Instead, the service should bind to "any" interface (`*`).  If the port is also published, then the service should be accessible on the host's interface.  There are many ways to specify the binding, even for Kestrel.  One way for Kestrel is to set the environment variable, including `*` for "any" address, to be in effect for the `dotnet` process:
```
    ASPNETCORE_URLS=`"http://*:5000`"
                             ^
```