The Matplotlib plugin requires system resources that should be available with basic OS X  installations, and should run 
"out of the box". I can't guarantee compatibility with newer versions of the resources listed below.

The plugin intentionally ships without specific library requirements (or dependency manifest). Matplotlib, Numpy, and
Python itself are provided by the Indigo-installed Python environment rather than a plugin-managed virtual
environment. Installing alternate versions of these libraries alongside Indigo's bundled versions can cause severe
conflicts (crashes, silent incompatibilities), so the plugin deliberately relies on whatever versions ship with the
host Indigo installation.

|  Resource  | Version                                                                                              |
|:----------:|------------------------------------------------------------------------------------------------------|
|   Indigo   | The plugin currently requires Indigo 2022.1+. Legacy versions of the plugin are available on GitHub. |
|  Internet  | Not required for normal operation. Internet access is only needed for optional features such as the software update check. |
| Matplotlib | Current version shipped with Indigo is recommended.                                                  |
|   Numpy    | Current version shipped with Indigo is recommended.                                                  |
|   macOS    | High Sierra (10.13) or later. While earlier versions of macOS may work, they are not guaranteed.     |
|   Python   | The plugin requires Python v3.10.                                                                    |
