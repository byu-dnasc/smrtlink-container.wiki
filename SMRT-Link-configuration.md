The SMRT Link installer supports a large number of configuration options.

#### Command line arguments

Running the installer starts an interactive process by default, but you can avoid this by using
`--batch` along with a myriad of other options to configure.

##### Does order matter with command line args?

Not sure if `--dnsname` option is used if it's on the end.
 
#### Config file

You can also make configuration easy by just providing a configuration file to the installer.
 
## Config options

#### `dnsname`

When not properly configured, the DNS name can cause trouble. For most installs,
simply setting it to localhost is sufficient.

