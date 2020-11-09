## Porting records / zones
<details>
  <summary>Information</summary>
<ul>
<li> If you would ever need to port records/zones from a map to a fixed version of the map eg. from <code>surf_utopia</code> to <code>surf_utopia_fix</code> or <code>surf_utopia_njv</code> etc.
</ul>
<ol>
<li> Locate all entries in for the existing map in <code>ck_maptier</code> and change the <code>mapname</code> to the version you wish to replace with.
<li> Locate all entries in for the existing map in <code>ck_zones</code> and change the <code>mapname</code> to the version you wish to replace with.
<li> Locate all entries in for the existing map in <code>ck_announcements</code> and change the <code>mapname</code> to the version you wish to replace with.
<li> If the map has bonus's. Locate all entries in for the existing map in <code>ck_bonus</code> and change the <code>mapname</code> to the version you wish to replace with.
<li> Locate all entries in for the existing map in <code>ck_checkpoints</code> and change the <code>mapname</code> to the version you wish to replace with.
<li> Locate all entries in for the existing map in <code>ck_latestrecords</code> and change the <code>map</code> to the version you wish to replace with.
<li> Locate all entries in for the existing map in <code>ck_newmaps</code> and change the <code>mapname</code> to the version you wish to replace with.
<li> Locate all entries in for the existing map in <code>ck_playertimes</code> and change the <code>mapname</code> to the version you wish to replace with.
<li> Locate all entries in for the existing map in <code>ck_spawnlocations</code> and change the <code>mapname</code> to the version you wish to replace with.
<li> Locate all entries in for the existing map in <code>ck_wrcps</code> and change the <code>mapname</code> to the version you wish to replace with.
</ol>
<b>Note:</b> Not all above tables could be populated.

</details>

## Stripper
<details>
  <summary>Information</summary>
<ul> 
<li> <a href="https://www.bailopan.net/stripper/">Stripper</a> is a plugin which lets you filter and add entities to a map before it loads. Why is this useful to us? 
<ul>
<li> Allows you to remove things like Jails, broken soundscapes, etc.
<li> Allows you to change/fix teleports, boosts etc. 
<li> Allows you to add lasers, and a wide range of other things.
</ul>
<li> If you would like to edit the Stripper files to do custom teleports/lasers etc. please bare in mind that Stripper takes time to learn. A useful guide can be found <a href="https://gflclan.com/forums/topic/47449-stripper-cfgs-guide/">here</a>. 
<li> Something to keep in mind.
<ul>
<li> Maps/bonuses which have filters to force players to use a certain route will not work out of the box if you hooked the start zone. After a player is reset, they can pass this filter due to the targetname not being applied properly. To fix this, change the targetname of the zone to anything but "player".
<li> Map/bonus start zones which have a unique targetname applied to them will not work out of the box if you hooked the zone for the same reason as above. To fix this, change the targetname of the zone to the same targetname applied by the mapper. For the example below the targetname to use would be b4start.
<br>
<p class="big">
<i>You can run the command <code>stripper_dump</code> in your server console to see these values:</i>

<b><i>Example 1:</i></b>

```
"model" "*122"
"wait" "0"
"StartDisabled" "0"
"spawnflags" "1"
"origin" "-11440 11312 9000"
"classname" "trigger_multiple"
"hammerid" "116073"
"OnTrigger" "!activatorAddOutputtargetname cant0-1"
```

<b><i>Example 2:</i></b>

```
"model" "*75"
"wait" "1"
"targetname" "bonus4_start_zone"
"StartDisabled" "0"
"spawnflags" "4097"
"origin" "15040 9024 15136"
"classname" "trigger_multiple"
"hammerid" "46938"
"OnStartTouch" "!activatorAddOutputtargetname b4start0-1"
```
</p>
</ul>
</details>

## Movement unlocker
<details>
  <summary>Information</summary>
<ul> 
<li> <a href="https://forums.alliedmods.net/showthread.php?t=255298">Movement unlocker</a> is a plugin that allows you to move faster than the max ground speed in CS:GO. Why is this useful to us? 
<ul>
<li> This is what allows us to prestrafe. Without it we would not be able to move past 250u/s speed whilst on the ground. 
</details>

## Gravity fix
<details>
  <summary>Information</summary>
<ul>
<li> What does Gravity fix do?
<ul>
<li> In CS:GO trigger_gravity was changed to behave differently from CS:S, in CS:S trigger_gravity will be applied to the player only when inside the trigger_gravity, Valve changed it in CS:GO to apply that gravity to the player forever until they hit another trigger_gravity which resets their gravity to normal. Turning ON the gravity fix will restore CS:S functionality which is useful because many maps were made with CS:S mechanics in mind.
</ul>
</ul>
</details>

## Common errors
<details>
  <summary>Information</summary>
<ul>
<li> I'm not getting any points when I complete a map
<ul>
<li> Make sure the map has a tier, you can add one with <code>sm_amt INSERTTIERHERE</code>
<li> Example: <code>sm_amt 1</code> for tier 1 map.
</ul>

<li> [SM] Plugin surftimer.smx failed to load: Native "json_array_append_new" was not found
<ul>
<li> <a href "https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#smjansson">Install SMJansson</a>
</ul>

<li> [SM] Unable to load plugin "discord_api.smx": Native "SteamWorks_CreateHTTPRequest" was not found
<ul>
<li> <a href "https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#steamworks">Install Steamworks</a>
</ul>

<li> [SM] Unable to load plugin "surftimer.smx": Native "DiscordWebHook.Send" was not found
<ul>
<li> <a href "https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#steamworks">Install Steamworks</a>
</ul>

<li> [SM] Unable to load extension "dbi.mysql.ext": libz.so.1: cannot open shared object file:  No such file or directory
<ul>
<li> This is usually a linux error, <code>sudo apt-get install lib32z1</code>
</ul>

<li> [SurfTimer] Database tables could not be created! Error: Lost connection to MySQL server during query
<ul>
<li> Try changing the below MySQL variables to the values specified.
<details>
  <summary>Values</summary>

```
net_read_timeout=600
net_write_timeout=180
wait_timeout=86400
interactive_timeout=86400
max_allowed_packet=128M
```
</details>

<li> If that still doesn't work, you can just create the tables manually.
<details>
  <summary>Tables</summary>

```
CREATE TABLE IF NOT EXISTS `ck_announcements` (`id` int(11) NOT NULL AUTO_INCREMENT, `server` varchar(256) NOT NULL DEFAULT 'Beginner', `name` varchar(32) NOT NULL, `mapname` varchar(128) NOT NULL, `mode` int(11) NOT NULL DEFAULT '0', `time` varchar(32) NOT NULL, `group` int(12) NOT NULL DEFAULT '0', PRIMARY KEY (`id`))DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS ck_bonus (steamid VARCHAR(32), name VARCHAR(32), mapname VARCHAR(32), runtime FLOAT NOT NULL DEFAULT '-1.0', zonegroup INT(12) NOT NULL DEFAULT 1, style INT(11) NOT NULL DEFAULT 0, PRIMARY KEY(steamid, mapname, zonegroup, style)) DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS ck_checkpoints (steamid VARCHAR(32), mapname VARCHAR(32), cp1 FLOAT DEFAULT '0.0', cp2 FLOAT DEFAULT '0.0', cp3 FLOAT DEFAULT '0.0', cp4 FLOAT DEFAULT '0.0', cp5 FLOAT DEFAULT '0.0', cp6 FLOAT DEFAULT '0.0', cp7 FLOAT DEFAULT '0.0', cp8 FLOAT DEFAULT '0.0', cp9 FLOAT DEFAULT '0.0', cp10 FLOAT DEFAULT '0.0', cp11 FLOAT DEFAULT '0.0', cp12 FLOAT DEFAULT '0.0', cp13 FLOAT DEFAULT '0.0', cp14 FLOAT DEFAULT '0.0', cp15 FLOAT DEFAULT '0.0', cp16 FLOAT DEFAULT '0.0', cp17  FLOAT DEFAULT '0.0', cp18 FLOAT DEFAULT '0.0', cp19 FLOAT DEFAULT '0.0', cp20  FLOAT DEFAULT '0.0', cp21 FLOAT DEFAULT '0.0', cp22 FLOAT DEFAULT '0.0', cp23 FLOAT DEFAULT '0.0', cp24 FLOAT DEFAULT '0.0', cp25 FLOAT DEFAULT '0.0', cp26 FLOAT DEFAULT '0.0', cp27 FLOAT DEFAULT '0.0', cp28 FLOAT DEFAULT '0.0', cp29 FLOAT DEFAULT '0.0', cp30 FLOAT DEFAULT '0.0', cp31 FLOAT DEFAULT '0.0', cp32  FLOAT DEFAULT '0.0', cp33 FLOAT DEFAULT '0.0', cp34 FLOAT DEFAULT '0.0', cp35 FLOAT DEFAULT '0.0', zonegroup INT(12) NOT NULL DEFAULT 0, PRIMARY KEY(steamid, mapname, zonegroup)) DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS ck_latestrecords (steamid VARCHAR(32), name VARCHAR(32), runtime FLOAT NOT NULL DEFAULT '-1.0', map VARCHAR(32), date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP, PRIMARY KEY(steamid,map,date)) DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS ck_maptier (mapname VARCHAR(54) NOT NULL, tier INT(12), maxvelocity FLOAT NOT NULL DEFAULT '3500.0', announcerecord INT(11) NOT NULL DEFAULT '0', gravityfix INT(11) NOT NULL DEFAULT '1', ranked INT(11) NOT NULL DEFAULT '1', PRIMARY KEY(mapname)) DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS `ck_playeroptions2` (`steamid` varchar(32) NOT NULL DEFAULT '', `timer` int(11) NOT NULL DEFAULT '1', `hide` int(11) NOT NULL DEFAULT '0', `sounds` int(11) NOT NULL DEFAULT '1', `chat` int(11) NOT NULL DEFAULT '0', `viewmodel` int(11) NOT NULL DEFAULT '1', `autobhop` int(11) NOT NULL DEFAULT '1', `checkpoints` int(11) NOT NULL DEFAULT '1', `gradient` int(11) NOT NULL DEFAULT '3', `speedmode` int(11) NOT NULL DEFAULT '0', `centrespeed` int(11) NOT NULL DEFAULT '0', `centrehud` int(11) NOT NULL DEFAULT '1', teleside int(11) NOT NULL DEFAULT '0', `module1c` int(11) NOT NULL DEFAULT '1', `module2c` int(11) NOT NULL DEFAULT '2', `module3c` int(11) NOT NULL DEFAULT '3', `module4c` int(11) NOT NULL DEFAULT '4', `module5c` int(11) NOT NULL DEFAULT '5', `module6c` int(11) NOT NULL DEFAULT '6', `sidehud` int(11) NOT NULL DEFAULT '1', `module1s` int(11) NOT NULL DEFAULT '5', `module2s` int(11) NOT NULL DEFAULT '0', `module3s` int(11) NOT NULL DEFAULT '0', `module4s` int(11) NOT NULL DEFAULT '0', `module5s` int(11) NOT NULL DEFAULT '0', prestrafe int(11) NOT NULL DEFAULT '0', cpmessages int(11) NOT NULL DEFAULT '1', wrcpmessages int(11) NOT NULL DEFAULT '1', PRIMARY KEY (`steamid`)) DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS `ck_playerrank` (`steamid` varchar(32) NOT NULL DEFAULT '', `steamid64` varchar(64) DEFAULT NULL, `name` varchar(32) DEFAULT NULL, `country` varchar(32) DEFAULT NULL, `points` int(12) DEFAULT '0', `wrpoints` int(12) NOT NULL DEFAULT '0', `wrbpoints` int(12) NOT NULL DEFAULT '0', `wrcppoints` int(11) NOT NULL DEFAULT '0', `top10points` int(12) NOT NULL DEFAULT '0', `groupspoints` int(12) NOT NULL DEFAULT '0', `mappoints` int(11) NOT NULL DEFAULT '0', `bonuspoints` int(12) NOT NULL DEFAULT '0', `finishedmaps` int(12) DEFAULT '0', `finishedmapspro` int(12) DEFAULT '0', `finishedbonuses` int(12) NOT NULL DEFAULT '0', `finishedstages` int(12) NOT NULL DEFAULT '0', `wrs` int(12) NOT NULL DEFAULT '0', `wrbs` int(12) NOT NULL DEFAULT '0', `wrcps` int(12) NOT NULL DEFAULT '0', `top10s` int(12) NOT NULL DEFAULT '0', `groups` int(12) NOT NULL DEFAULT '0', `lastseen` int(64) DEFAULT NULL, `joined` int(64) NOT NULL, `timealive` int(64) NOT NULL DEFAULT '0', `timespec` int(64) NOT NULL DEFAULT '0', `connections` int(64) NOT NULL DEFAULT '1', `readchangelog` int(11) NOT NULL DEFAULT '0', `style` int(11) NOT NULL DEFAULT '0', PRIMARY KEY (`steamid`, `style`)) DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS ck_playertemp (steamid VARCHAR(32), mapname VARCHAR(32), cords1 FLOAT NOT NULL DEFAULT '-1.0', cords2 FLOAT NOT NULL DEFAULT '-1.0', cords3 FLOAT NOT NULL DEFAULT '-1.0', angle1 FLOAT NOT NULL DEFAULT '-1.0',angle2 FLOAT NOT NULL DEFAULT '-1.0',angle3 FLOAT NOT NULL DEFAULT '-1.0', EncTickrate INT(12) DEFAULT '-1.0', runtimeTmp FLOAT NOT NULL DEFAULT '-1.0', Stage INT, zonegroup INT NOT NULL DEFAULT 0, PRIMARY KEY(steamid,mapname)) DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS ck_playertimes (steamid VARCHAR(32), mapname VARCHAR(32), name VARCHAR(32), runtimepro FLOAT NOT NULL DEFAULT '-1.0', style INT(11) NOT NULL DEFAULT '0', PRIMARY KEY(steamid, mapname, style)) DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS ck_spawnlocations (mapname VARCHAR(54) NOT NULL, pos_x FLOAT NOT NULL, pos_y FLOAT NOT NULL, pos_z FLOAT NOT NULL, ang_x FLOAT NOT NULL, ang_y FLOAT NOT NULL, ang_z FLOAT NOT NULL,  `vel_x` float NOT NULL DEFAULT '0', `vel_y` float NOT NULL DEFAULT '0', `vel_z` float NOT NULL DEFAULT '0', zonegroup INT(12) DEFAULT 0, stage INT(12) DEFAULT 0, teleside INT(11) DEFAULT 0, PRIMARY KEY(mapname, zonegroup, stage, teleside)) DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS `ck_vipadmins` (`steamid` varchar(32) NOT NULL DEFAULT '', `title` varchar(128) DEFAULT '0', `namecolour` int(11) DEFAULT '0', `textcolour` int(11) NOT NULL DEFAULT '0', `joinmsg` varchar(255) DEFAULT 'none', `pbsound` varchar(256) NOT NULL DEFAULT 'none', `topsound` varchar(256) NOT NULL DEFAULT 'none', `wrsound` varchar(256) NOT NULL DEFAULT 'none', `inuse` int(11) DEFAULT '0', `vip` int(11) DEFAULT '0', `admin` int(11) NOT NULL DEFAULT '0', `zoner` int(11) NOT NULL DEFAULT '0', `active` int(11) NOT NULL DEFAULT '1', PRIMARY KEY (`steamid`), KEY `vip` (`steamid`,`vip`,`admin`,`zoner`)) DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS `ck_wrcps` (`steamid` varchar(32) NOT NULL DEFAULT '', `name` varchar(32) DEFAULT NULL, `mapname` varchar(32) NOT NULL DEFAULT '', `runtimepro` float NOT NULL DEFAULT '-1', `stage` int(11) NOT NULL, `style` int(11) NOT NULL DEFAULT '0', PRIMARY KEY (`steamid`,`mapname`,`stage`,`style`), KEY `stagerank` (`mapname`,`runtimepro`,`stage`,`style`)) DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS `ck_zones` (`mapname` varchar(54) NOT NULL, `zoneid` int(12) NOT NULL DEFAULT '-1', `zonetype` int(12) DEFAULT '-1', `zonetypeid` int(12) DEFAULT '-1', `pointa_x` float DEFAULT '-1', `pointa_y` float DEFAULT '-1', `pointa_z` float DEFAULT '-1', `pointb_x` float DEFAULT '-1', `pointb_y` float DEFAULT '-1', `pointb_z` float DEFAULT '-1', `vis` int(12) DEFAULT '0', `team` int(12) DEFAULT '0', `zonegroup` int(11) NOT NULL DEFAULT '0', `zonename` varchar(128) DEFAULT NULL, `hookname` varchar(128) DEFAULT 'None', `targetname` varchar(128) DEFAULT 'player', `onejumplimit` int(12) NOT NULL DEFAULT '1', `prespeed` int(64) NOT NULL DEFAULT '250.0', PRIMARY KEY (`mapname`,`zoneid`)) DEFAULT CHARSET=utf8mb4;
```
</details>
