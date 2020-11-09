# Map Configuration
* Stop server
* Configurations that have to do with the maps on your server.
  * [Add maps](https://github.com/surftimer/Surftimer-Official/wiki/Map-Configuration#add-maps) 
  * [Mapchooser](https://github.com/surftimer/Surftimer-Official/wiki/Map-Configuration#mapchooser)
  * [Nominations](https://github.com/surftimer/Surftimer-Official/wiki/Map-Configuration#nominations)
  * [Randomcycle](https://github.com/surftimer/Surftimer-Official/wiki/Map-Configuration#randomcycle)
  * [Rock the vote](https://github.com/surftimer/Surftimer-Official/wiki/Map-Configuration#rock-the-vote)
  * [Mapcycle](https://github.com/surftimer/Surftimer-Official/wiki/Map-Configuration#mapcycle) 
* Start server
  * You have completed Map Configuration.
* **Proceed to [Zoning](https://github.com/surftimer/Surftimer-Official/wiki/Zoning#zoning)**

***

### Add Maps
<details>
  <summary>Configure</summary>
<ul>
<li> Maps can be obtained from various locations across the internet. The most common places being.
<ul>
<li> <a href="https://surfheaven.eu/">Surfheaven</a>
<li> <a href="https://gamebanana.com/maps/games/4660">Gamebanana</a>
<li> <a href="https://yadi.sk/d/FBqRPOYA9moDsA">KlemixSurfer</a>
</ul>
</ul> 
<ol>
<li> Once you have downloaded the maps you wish to have on your server. Locate <code>csgo/maps/</code>. This is the folder you will place your maps in. Map files have a <code>.bsp</code> file extension.
</ol>
</ul>
</details>

### Mapchooser
<details>
  <summary>Configure</summary>
<li> Included in your SourceMod 1.10 installation is a plugin named "mapchooser". This will allow a map to be chosen when the map time has run out. 
<ol>
<li> This is disabled by default and is located in <code>csgo/addons/sourcemod/plugins/disabled</code>. To enable this plugin simply move the <code>mapchooser.smx</code> out of the disabled folder and into <code>csgo/addons/sourcemod/plugins/</code> 
<li> Once enabled and server has been started this will create a config file located in <code>csgo/cfg/sourcemod/</code> named <code>mapchooser.cfg</code>. There are explanations for each convar and is quite self-explanatory. 
<li> Edit as you see fit.
</ol>
</details>

### Nominations
<details>
  <summary>Configure</summary>
<li> Included in your SourceMod 1.10 installation is a plugin named "nominations". This will allow players to nominate the map they want next by using the !nominate command in chat.
<ol> 
<li> This is disabled by default and is located in <code>csgo/addons/sourcemod/plugins/disabled</code>. To enable this plugin simply move the <code>nominations.smx</code> out of the disabled folder and into <code>csgo/addons/sourcemod/plugins/</code>
</ol>
</details> 

### Randomcycle
<details>
  <summary>Configure</summary>
<li> Included in your SourceMod 1.10 installation is a plugin named "randomcycle". This will randomize the maps that "mapchooser" selects instead of following the list alphabetically.
<ol>
<li> This is disabled by default and is located in <code>csgo/addons/sourcemod/plugins/disabled</code>. To enable this plugin simply move the <code>randomcycle.smx</code> out of the disabled folder and into <code>csgo/addons/sourcemod/plugins/</code> 
<li> Once enabled and server has been started this will create a config file located in <code>csgo/cfg/sourcemod/</code> named <code>randomcycle.cfg</code>. There are explanations for each convar and is quite self-explanatory. 
<li> Edit as you see fit.
</ol>
</details>

### Rock the vote
<details>
  <summary>Configure</summary>
<li> Included in your SourceMod 1.10 installation is a plugin named "rockthevote". This will allow players to rock the vote (force change map after a certain number of players have rocked the vote) by simply typing rtv in chat.
<ol>
<li> This is disabled by default and is located in <code>csgo/addons/sourcemod/plugins/disabled</code>. To enable this plugin simply move the <code>rockthevote.smx</code> out of the disabled folder and into <code>csgo/addons/sourcemod/plugins/</code> 
<li> Once enabled and server has been started this will create a config file located in <code>csgo/cfg/sourcemod/</code> named <code>rtv.cfg</code>. There are explanations for each convar and is quite self-explanatory. 
<li> Edit as you see fit.
</ol>
</details>

### Mapcycle
<details>
  <summary>Configure</summary>
<li> By default Surftimer will load the map cycle based on the maps found in <code>ck_maptier</code> which is located in your database. Because of this it is not necessary to setup a mapgroup.<br/>
<b>Note:</b> It is important that you do not have maps in <code>ck_maptier</code> that do not exist in your <code>csgo/maps/</code> folder.  