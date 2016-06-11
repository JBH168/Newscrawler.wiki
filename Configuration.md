# Configuring the newscrawler

The newscrawler has extensive configuration possibilites.
The newscrawler needs two configuration files:

An ([ConfigParser-parsable](https://docs.python.org/2/library/configparser.html))
cfg file and a JSON-Input-File.

The default location of the files is in the root-folder of the project, the cfg-file is by default named `newscrawler.cfg` and the input-JSON-file is called `input_data.json`.
Executing the crawler with another cfg-file is possible by passing the cfg-file-location as first argument:

```
$ python2.7 ../../another_newscrawler.cfg
```

The location of the `input_data.json` file can be changed in the cfg-file.
The section `[Files]` provides an option called `URLInput` for doing so.
So if the JSON-filepath needs to be changed, the config-file needs to contain something like this:

```
[Files]
URLInput = ../../another_input_data.json
```
