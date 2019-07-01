**Docker**
* Setup Docker [as shown in](https://github.com/code-openness/pik-wikibase)
* Clean Wikibase docker-compose.yml can be found [here](https://github.com/wmde/wikibase-docker)

**Bot Password**
* Open and login to Wikibase in browser (address, username and password are specified in docker-compose.yml)
* Go to Special Pages -> Bot passwords  {address}/wiki/Special:BotPasswords
* Create a bot named "bot", check all permissions and click "create"
* Copy the created Password (it should look like this: "bot@7f7fqvfd5v5mn0nb7v214pu8vtj2vif8")

**Executing the script**
* Clone the [data-mapping](https://github.com/code-openness/data-mapping) repository
```console
  git clone git@github.com:code-openness/data-mapping.git
```
* Open data-mapping/import.sh in editor
* Paste your bot password 
```console
export BOT_PASSWORD=bot@7f7fqvfd5v5mn0nb7v214pu8vtj2vif8
```
