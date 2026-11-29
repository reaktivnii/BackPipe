# BackPipe (Backend Pipeline)

This project exists as a personal tool for batch resizing of photos with a template.

It wants an input file or directory, an output path, path to a config and optionally a custom amount of threads (default is 6).

It creates a directory with a config's name at output path, renames every photo to add config's name at the end.

*Please note that currently the main CLI is linux exclusive, since it requires inotify.*
*Currently service mode won't function outside linux even in a container*

---

This branch is made to separate the tool from clutter of DevOps tools   
Currently I cannot guarantee correct funcitoning of CI/CD, since docker-buildx didn't work without proxy in my environment   

---

#### How to use it:

Use bootstrap.sh at least for the first launch, since BackPipe requires input and output directories owned by user, 
loki and grafana save their settings on disk and they need directories with specific owners (loki-data with owner 10001 for loki and
grafana-data with owner 472 for grafana).
If you only use the docker image or otherwise don't want to use bootstrap, you have to make directories and give them mentioned rights,
otherwise they will be created from root by docker and you'll still have to change their ownership.   

If required dirs exist, you can just use ```docker-compose up -d``` to boot the whole complex of backpipe in service mode and monitoring tools.      

If you want to use BackPipe only you can do 
```
docker pull reaktivnii/backpipe:latest
docker run reaktivnii/backpipe:latest -c path/to/config -i path/to/input -o path/to/output
```
Or build locally
```
docker build -t reaktivnii/backpipe:latest .
docker run reaktivnii/backpipe:latest -c path/to/config -i path/to/input -o path/to/output

```
You can use any other tag (after build -t), but you'll have to use it instead of what's written here.   
You can also use buildx plugin, but you have to configure it's worker and this is out of the README's scope.
  
---

##### Full description of flags:

-c / --config - path to a config file (example how to make it below);  
-i / --input - input file or directory;  
-o / --output - output directory;  
-t / --threads - custom amount of threads to use (give your amount of physical threads, giving more will not make it go faster);  
-s / --service - launch BackPipe as a service.  
  
---
  
##### Config uses a simple logic:

[config_name]:  
[should aspect ratio be kept from the original]  
[result's width]  
[result's height, if aspect ratio is false]  
[what format the result should be, supports png and jpg]  
[if it's a jpg, quality from 0 to 100]  

for example
```
example:  
save_aspect=false  
width=2000  
height=1335  
format=jpg  
quality=95  
```

The amount of these config bits in a single txt file isn't limited.  
It should be a plain text file.

---

*Image manipulation done with nothings/stb libraries (image, resize2, write)*
