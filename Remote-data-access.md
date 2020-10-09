# Remote data access

## Users

The key documentation is in the [Remote Data Access](https://sot.github.io/eng_archive/fetch_tutorial.html#remote-data-access) section of the fetch tutorial.

## Remote data server(s)

Scripts related to starting and maintaining a remote data server can be found in `/home/mbaski/python`. The files there are named obviously.

As an example:
```
/proj/sot/ska3/shiny/bin/skare /proj/sot/ska3/shiny/bin/ipcontroller --profile=test_remote \
 --reuse \
 >& remote_ipython_server.log &

/proj/sot/ska3/shiny/bin/skare /proj/sot/ska3/shiny/bin/ipengine \
  --file /home/taldcroft/.ipython/profile_test_remote/security/ipcontroller-engine.json \
  >& remote_ipython_engine.log &
```

The first time you run the `ipcontroller` command this will create the `ipcontroller-client.json` and `ipcontroller-engine.json` files in `$HOME/.ipython/profile_test_remote/security/`.

The `ipcontroller-client.json` then needs to be placed into the Ska3 installation root directory (`python -c 'import sys; print(sys.prefix)'`) as `ska_remote_access.json`.