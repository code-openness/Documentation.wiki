## To completely delete the data from your Wikibase instance follow the instructions:

1. in the console, in the folder where your docker-compose.yml is located, run 
```console
docker-compose down --volumes
``` 
to delete all data from the database and other data related to Wikibase

2. in the console, in the folder data-mapping run
```console
rm -rf apicache-py3 && rm -rf import_env && rm -rf pywikibot.lwp && rm -rf user-config.py&& rm -rf import.py && rm -rf data && rm -rf password && rm -rf throttle.ctrl && rm -rf 
```
to delete the temporary data 

### _**Now you have an empty Wikibase instance again.**_

> If you want to kill all Docker Containers you can do Clean Up under this [link](https://github.com/code-openness/pik-wikibase/blob/master/README.md).