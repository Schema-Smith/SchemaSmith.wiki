### What can be configured

In addition to what is documented in [[appSettings.json]] there are a few additional options for the [[Enterprise edition]].

| Setting | Value |
| :--- | :--- |
| Target:SecondaryServers | The secondary server(s) to quench.  The login information must be identical to the primary.  Secondary servers are for supporting the other, non-primary servers in a clustered setup. Can be a list if there are multiple servers setup in the cluster. |
| MaxThreads | Defaults to 10 (max of 20 allowed).  The number of threaded updates that happen simultaneously for each template being quenched. |
