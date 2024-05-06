If you're a Mac user, you might have sometimes get DNS issues where you can't connect to databases and whatnot over the VPN.

An example where DNS is not working correctly while trying to start the backend:
`2024-05-06T07:05:18.4058200Z Unable to write log event to the database due to following error: Microsoft.Data.SqlClient.SqlException (0x80131904): A network-related or instance-specific error occurred while establishing a connection to SQL Server. The server was not found or was not accessible. Verify that the instance name is correct and that SQL Server is configured to allow remote connections. (provider: TCP Provider, error: 35 - An internal exception was caught)`

## How to fix this

Basically, you need to do a DNS flush. Depending on what MacOS you're on, you need to run the following command in the terminal:


MACOS VERSION | COMMAND
-- | --
macOS 12 (Monterey) | `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`
macOS 11 (Big Sur) | `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`
macOS 10.15 (Catalina) | `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`
macOS 10.14 (Mojave) | `sudo killall -HUP mDNSResponder`
macOS 10.13 (High Sierra) | `sudo killall -HUP mDNSResponder`
macOS 10.12 (Sierra) | `sudo killall -HUP mDNSResponder`
OS X 10.11 (El Capitan) | `sudo killall -HUP mDNSResponder`
OS X 10.10 (Yosemite) | `sudo discoveryutil udnsflushcaches`
OS X 10.9 (Mavericks) | `sudo killall -HUP mDNSResponder`
OS X 10.8 (Mountain Lion) | `sudo killall -HUP mDNSResponder`
Mac OS X 10.7 (Lion) | `sudo killall -HUP mDNSResponder`
Mac OS X 10.6 (Snow Leopard) | `sudo dscacheutil -flushcache`
Mac OS X 10.5 (Leopard) | `sudo lookupd -flushcache`
Mac OS X 10.4 (Tiger) | `lookupd -flushcache`

