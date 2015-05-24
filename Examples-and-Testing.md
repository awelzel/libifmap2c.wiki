# Examples
libifmap2c provides a set of example MAPCs, which represent simple *Hello World* programs. They provide some insight on how to use `libifmap2c`.

If you have checked out the source as [described](Building-and-Installing), you'll find a `libifmap2c-examples` folder next to the `libifmap2c` folder. Alternatively, you may download the archive `libifmap2c-examples-<version>.tar.gz`.

# Building
The building process is the same as for the library:
 * `cd libifmap2c-examples/build`
 * `cmake ../`
 * `make`

*Note:* Some of the programs located `tests/` use `pthreads`.

# Utilities
At this point, a number of executable files can be found in the `build` folder as well as in its subfolders.

A small selection of these are:
  * `utils/ip-mac` utility originally written by Roger Chickering, to publish and delete `ip-mac` metadata, was adapted to use libifmap2c
  * `utils/*` a number of small programs to publish standard metadata and purge them again
  * `tests/*` a number of small programs representing test-cases to be used against a MAPS
  * `example-mapc1` and `example-mapc2`, two bigger MAPC examples

All programs use basic authentication to authenticate with the MAPS. While libifmap2c provides support for certificate based authentication, basic authentication is easier to set up. The username and password for these examples are provided on the command line. For real deployments, this is discouraged.

# Open source IF-MAP 2.0 Server
To do testing one can use the following open source IF-MAP 2.0 servers:
  * [irond](https://github.com/trustathsh/irond)
  * [omapd](http://code.google.com/p/omapd/ omapd)
  * If you know of more, let me know ;)

# Infoblox IBOS Server

*It is not clear if this is still available*

You may also try out the IF-MAP Starter Kit offered by Infoblox which includes the IBOS 2.1
server.
  * [Infoblox IF-MAP Starter Kit](http://ww2.infoblox.com/solutions/starterkit.cfm)

# The capath parameter
All test programs listed above require a directory containing the servers certificate in PEM format. This directory needs to be prepared using OpenSSL's `c_rehash` command.

For example, in the build directory execute the following commands:
 * `mkdir capath`
 * `cp /path/to/servercert.pem capath`
 * `c_rehash capath`

# Running the ip-mac utility
The following command will publish `ip-mac` metadata on the link between 192.168.0.1 and the MAC 11:bb:cc:dd:ee:ff:

    ./ip-mac update 192.168.0.1 11:bb:cc:dd:ee:ff https://localhost:8443 test test capath/

To delete the metadata again, use `delete` instead of `update`. Or, to delete all metadata of the publisher associated with the username test:

    ./purge myself https://127.0.0.1:8443 test test capath/

This assumes that you run an IF-MAP server on you local machine on port 8443 to be used for basic authentication and that the `capath` directory was created as described before. A further assumption is that the username and password are `test` and can be used for basic authentication.

Alternatively, you may use environment variables to set the url, user, password and capath parameter. See the `usage` message provided by the commands.

To run the other examples, similar parameters are expected. However, there might
be some surprises. It's probably a good idea to read the source code if you are not sure ;-)