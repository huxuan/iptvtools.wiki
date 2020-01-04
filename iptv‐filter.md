## Usage

```shell
$ iptv-filter -h
usage: iptv-filter [-h] [--min-height MIN_HEIGHT] [-c CONFIG] [-i INPUT]
                   [-o OUTPUT] [-r] [-t TEMPLATE] [-T TIMEOUT] [-u UDPXY] [-v]

optional arguments:
  -h, --help            show this help message and exit
  --min-height MIN_HEIGHT
                        Minimal acceptable height/resolution, defaults to
                        1080which means 1080P. Set 0 to disable the filtering.
  -c CONFIG, --config CONFIG
                        Configuration file to unify title and id information,
                        defaults to `config.json`
  -i INPUT, --input INPUT
                        Input playlist file/url, defaults to `[https://iptv-
                        org.github.io/iptv/index.m3u]`. Note that multiple
                        input files/urls are supported.
  -o OUTPUT, --output OUTPUT
                        Output playlist file name, defaults to
                        `iptvtools.m3u`.
  -r, --replace-group-by-source
                        Flag to indicate whether to replace the group title
                        with source name, where source name is the basename of
                        input files/urls without extension.
  -t TEMPLATE, --template TEMPLATE
                        Template playlist file/url which have well-maintained
                        channel information to cooperate with EPG and will
                        replace the corresponding entry (except url) if
                        matched , defaults to `[]`. Note that multiple
                        template files/urls are supported.
  -T TIMEOUT, --timeout TIMEOUT
                        Acceptable timeout when retrieving stream information,
                        defaults to 10.
  -u UDPXY, --udpxy UDPXY
                        UDP Proxy which will convert the url automatically,
                        defaults to `None`.
  -v, --version         show program's version number and exit
```