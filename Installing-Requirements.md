## Requirements
* The below is required to successfully setup your CS:GO surf server. 
  * [SourceMod 1.10](https://www.sourcemod.net/downloads.php?branch=stable)
  * [Metamod 1.10](https://www.sourcemm.net/downloads.php/?branch=stable)
  * [DHooks](https://github.com/peace-maker/DHooks2/releases)
  * [SMJansson](https://github.com/JoinedSenses/SMJansson/archive/master.zip)
  * SteamWorks ([Windows](http://users.alliedmods.net/~kyles/builds/SteamWorks/SteamWorks-git132-windows.zip) or [Linux](https://github.com/KyleSanderson/SteamWorks/releases/download/1.2.3c/package-lin.tgz))
  * Sourcemod-Discord API ([Pre-compiled](https://github.com/surftimer/Surftimer-Official/releases/download/285/discord_api.smx) or [Self-compile](https://github.com/Deathknife/sourcemod-discord/archive/master.zip))
  * Surftimer plugin latest stable release ([Pre-compiled](https://github.com/surftimer/Surftimer-Official/releases/download/285/SurfTimer.smx) or [Self-compile](https://github.com/surftimer/Surftimer-Official/archive/master.zip))
    * If you are going to self-compile the latest [Development version](https://github.com/surftimer/Surftimer-Official/archive/dev.zip) please keep in mind that we **do not recommend** this as it will probably contain more bugs than the latest stable version  
  * **Note: MySQL User must use/have `mysql_native_password` authentifcation/method.**
  * A [MySQL Database](https://github.com/surftimer/Surftimer-Official/wiki/1.1.1-%7C-Installing-Requirements#install-and-configure-mysql-database) (MySQL 5.7 / 8+ / MariaDB supported) 
  * Stripper ([Windows](http://www.bailopan.net/stripper/snapshots/1.2/stripper-1.2.2-git129-windows.zip) or [Linux](http://www.bailopan.net/stripper/snapshots/1.2/stripper-1.2.2-git129-linux.tar.gz)) (The recommended filters are included in the surftimer-Official package)
  * Movement unlocker ([Plugin](http://www.sourcemod.net/vbcompiler.php?file_id=141520) and [Config](https://forums.alliedmods.net/attachment.php?attachmentid=141521&d=1495261818)) (This is required to allow pre-strafing)

# Installing Requirements
* Stop server
* Download [Requirements](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#requirements). If you would like to compile yourself, download [Self Compile](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Self-compile#self-compile) also.
  * [Install Metamod](https://wiki.alliedmods.net/Installing_Metamod:Source) (If using game server host the install method may vary)
  * [Install Sourcemod](https://wiki.alliedmods.net/Installing_SourceMod) (If using game server host the install method may vary)
  * [Install DHooks](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#dhooks) 
  * [Install SMJansson](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#smjansson)
  * [Install Steamworks](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#steamworks) 
  * [Install Sourcemod-Discord API](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#sourcemod-discord-api)
  * [Install Stripper](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#stripper)
  * [Install Movement unlocker](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#movement-unlocker)
  * [Install Surftimer](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#surftimer) 
  * [Install and configure MySQL Database](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#install-and-configure-mysql-database) (If using game server host the install method may vary)  
  * You have completed Installing Requirements. 
* **Proceed to [Testing Requirements](https://github.com/surftimer/Surftimer-Official/wiki/Testing-Requirements#testing-requirements)**

***

### DHooks
<details>
  <summary>Installation</summary>
<ol>
<li>Open the downloaded file and copy the contents to <code>csgo/</code> 
<li>Once copied, locate <code>csgo/addons/sourcemod/extensions</code>, you will only need 1 of the 2 files <code>.dll</code> for Windows and <code>.so</code> for Linux so remove the one that is not needed.
<ol/>
</details>

### SMJansson
<details>
  <summary>Installation</summary>
<ol>
<li> Open the downloaded file and locate <code>bin/smjansson.ext</code>(.dll for Windows .so for Linux). Copy this file to your <code>csgo/addons/sourcemod/extensions</code>
<li> Open the downloaded file and locate <code>pawn/scripting/include/smjansson.inc</code>. Copy this file to <code>csgo/addons/sourcemod/scripting/include/</code>
</ol>
</details>

### SteamWorks
<details>
  <summary>Installation</summary>
<ol>
<li>[Windows] Open the downloaded file and copy the contents to <code>csgo/</code>
<li>[Linux] Open the downloaded file, open <code>package</code>. Copy the <code>addons</code> folder to <code>csgo/</code>
<ol/>
</details>

### Sourcemod-Discord API
<details>
  <summary>Installation</summary>
<li> There are two ways this can be done.
<ol>
<li> Using the <a href="https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#requirements">pre-compiled</a> Discord-API. 
<ul>
<li> Copy the downloaded <code>discord_api.smx</code> file to <code>csgo/addons/sourcemod/plugins/</code> 
</ul>
</ol>
<ol start="2"> 
<li> Using the <a href="https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#requirements">self-compile</a>. 
<ul>
<li> Open downloaded file, Copy <code>discord</code>,<code>include</code> and <code>discord_api.sp</code> to <code>csgo/addons/sourcemod/scripting/</code> 
<li> Take <code>discord_api.sp</code> and <a href="https://github.com/surftimer/Surftimer-Official/wiki/Installing-Self-compile#how-to-self-compile">compile</a>. Once compiled you should have the <code>discord_api.smx</code> file. 
<li> Move this file to <code>csgo/addons/sourcemod/plugins/</code>
</ul>
</ol>
</details>

### Stripper
<details>
  <summary>Installation</summary>
<li> <a href="https://github.com/surftimer/Surftimer-Official/wiki/General-Information#stripper">What does Stripper do?</a>
<ol>
<li> Open the downloaded file and copy the contents to <code>csgo/</code>
</ol>
</details>

### Movement unlocker
<details>
  <summary>Installation</summary>
<li> <a href="https://github.com/surftimer/Surftimer-Official/wiki/General-Information#movement-unlocker">What does Movement unlocker do?</a>
<ol>
<li> Move the downloaded plugin <code>csgo_movement_unlocker.smx</code> to the <code>csgo/addons/sourcemod/plugins/</code>
<li> Move the downloaded config <code>csgo_movement_unlocker.games.txt</code> to <code>csgo/addons/sourcemod/gamedata/</code>
</ol>
</details>

### Surftimer
<details>
  <summary>Installation</summary>
<li> There are two ways this can be done.
<ol>
<li> Using the <a href="https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#requirements">pre-compiled</a> <code>SurfTimer.smx</code> 
<ul>
<li> Copy the <code>SurfTimer.smx</code> file to <code>csgo/addons/sourcemod/plugins/</code>
</ul>
</ol>

<ol start="2.">
<li> Using the <a href="https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#requirements">self-compile</a>. 
<ul>
<li> Copy <code>addons</code>,<code>cfg</code>,<code>maps</code>,<code>scripts</code>,<code>sound</code> and <code>tools</code> to <code>csgo/</code> (if you have had the plugin installed and are simply upgrading to a newer version, this will overwrite your config files! ensure you have backups!) If you are prompted to replace <code>global_filters.cfg</code> select replace (this will replace the default Stripper config with the recommended one used by Surftimer). 
<li> Locate <code>csgo/addons/sourcemod/scripting/SurfTimer.sp</code> and <a href="https://github.com/surftimer/Surftimer-Official/wiki/Installing-Self-compile#how-to-self-compile">compile</a>. Once compiled you should have <code>SurfTimer.smx</code> file.
<li> Move this file to <code>csgo/addons/sourcemod/plugins/</code>
</ul>
</ol>
</details>

### Install and configure MySQL Database
<details>
  <summary>Installation</summary>
<li> <b>Note:</b> MySQL Lite is <b>not</b> supported.
<li> If you are using a game server host, please check with them as your package may already include a database for you to use.
 

<p>
<ol>
<li> Installing database
<ul>
<li> As there are various ways this can be done we cant advise on the exact steps to follow but this should be a good starting point for <a href="https://www.mysqltutorial.org/install-mysql/">Windows</a> and for <a href="https://www.mysqltutorial.org/install-mysql/">Linux</a>. If you need more information additional MySQL documentation can be found <a href="https://dev.mysql.com/doc/">here</a>.
</ul>
<li> Create a MySQL user
<ul>
<li> Create a new MySQL Database user and make note of the username and password, you will need this in the next step.
</ul>
<li> Create a database entry for surftimer
<ul>
<li> Locate <code>csgo/addons/sourcemod/configs/databases.cfg</code>, edit the file and create a new entry called <code>surftimer</code> using your username and password from the above step.
</ul>
</ol>
</p>

Example below:<br/>
``` 
"surftimer"
{
    "driver"			"default"
    "host"			"localhost(if using the same server to host DB) ELSE DB server IP address"
    "database"			"DATABASE NAME HERE"
    "user"			"USER NAME HERE"
    "pass"			"PASSWORD HERE"
    "port"			"YOUR PORT HERE (Default 3306)"
}
```
</details> 