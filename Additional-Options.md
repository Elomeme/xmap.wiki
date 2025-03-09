Using the command `xmap --help` (or more concisely, `xmap -h` ), you can see a brief introduction to the additional options as follows:

```
Additional options:
  -T, --sender-threads=num      Threads used to send packets  (default=`1')
  -C, --config=filename         Read a configuration file, which can specify
                                  any of these options
                                  (default=`/etc/xmap/xmap.conf')
  -d, --dryrun                  Do not actually send packets, just show
      --max-sendto-failures=num Maximum NIC sendto failures before scan is
                                  aborted  (default=`-1')
      --min-hitrate=rate        Minimum hitrate that scan can hit before scan
                                  is aborted  (default=`0.0')
      --cores=STRING            Comma-separated list of cores to pin to
      --ignore-blacklist-error  Ignore invalid entries in
                                  `--whitelist-file/blacklist-file'
      --ignore-filelist-error   Ignore invalid entries in `--list-of-ips-file'
  -h, --help                    Print help and exit
  -V, --version                 Print version and exit
```
## Retrieving Basic XMap Information

- `-h, --help` – Lists all supported XMap command-line options, making it easy to quickly reference command usage.
- `-V, --version` – Prints the current XMap version and exits. This can be used to verify the installed version to ensure compatibility with other tools or scripts.

##  Runtime Configuration

- `-T num, --sender-threads=num` – Specifies the number of threads for sending packets. XMap automatically adjusts based on the number of CPU cores, but manual tuning is recommended for large-scale scans.
- `--cores` – Binds XMap to specific CPU cores to enhance performance and control.
- `-C filename, --config=filename` – Loads scan parameters from a configuration file, useful for managing complex scanning tasks in bulk.

## Scan Termination Conditions

- `--max-sendto-failures=num` – Sets the maximum number of packet send failures allowed before XMap terminates.  
- `--min-hitrate=rate` – Defines the minimum hit rate required for the scan to continue. If the hit rate falls below this threshold, XMap will terminate.  
- **Notes:**
  `--max-sendto-failures=num`: If the network is unstable, setting this value too low may cause premature scan termination, so careful adjustment is needed.
  `--min-hitrate=rate`: This helps eliminate inefficient scans, but setting it too high may cause early termination.

**Example:**

```bash
xmap -6 2409:8000::/32 --max-sendto-failures=100
```
If `sendto` fails more than **100 times**,  abort the scan.

``` bash
xmap -6 2409:8000::/32 --min-hitrate=0.05
```
If the hit rate falls below 0 for 5 seconds, abort the scan.

## Filtering and Fault Tolerance

- `--ignore-blacklist-error` – Ignores invalid, malformed, or unresolvable entries in the blacklist file.
- `--ignore-filelist-error` – Ignores invalid, malformed, or unresolvable entries in the IP list file.

## Debugging and Testing

Only prints ping request() packets without actually sending them. This is useful for checking IPv6 network connectivity and verifying whether a target host is alive. When combined with the `-v` option, it provides detailed output.

**Example:**

```bash
xmap -6 -d 2409:8000::/32
```