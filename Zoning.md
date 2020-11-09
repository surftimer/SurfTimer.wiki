# Zoning
* This is the part that takes the most time in maintaining a surf server as you will need to go through each map and adjust to your liking.
* There are many ways to zone maps, some good and some bad, you will need to experiment and figure this out but [here](https://youtu.be/YIpKIAqtDp4) is a video explaining the basics.
* There are two main ways of adding zones to your server.
  1. [Using the included zones and maptiers](https://github.com/surftimer/Surftimer-Official/wiki/Zoning#using-the-included-zones-and-maptiers)
  2. [Create the zones and maptiers yourself](https://github.com/surftimer/Surftimer-Official/wiki/Zoning#create-the-zones-and-maptiers-yourself)
  
* Once you have completed Zoning, **Proceed to [Plugin Management](https://github.com/surftimer/Surftimer-Official/wiki/Plugin-management#plugin-management)**

***

### Using the included zones and maptiers
<details>
  <summary>Configure</summary>
<ol>
<li> Locate <code>csgo/scripts/mysql-files/ck_maptier.sql</code> and <code>csgo/scripts/mysql-files/ck_zones.sql</code> 
<li> Run both of these in your database.<br/>
<b>Note:</b> The included zones are not perfect and may be missing checkpoints/bonuses etc.
</ol>
</details> 

### Create the zones and maptiers yourself
<details>
  <summary>Configure</summary>
<ol>
<li> The zones menu can be accessed by using !zones command in chat and is self-explanatory. 
<li> If you get to a point where you need to place a zone on a oddly shaped platform you will need to use the <code>!hookzones</code> command in chat.
<ul>
<li> If the map creator was nice enough to place zones that we can "hook" into our database. "Hooking" zones allows us to use a trigger on the map as a zone.
<ul>
<li>For example, since the end zone on surf_me isn't a square, it's not really possible to zone correctly, but since the mapper was kind enough to add a trigger that fits the platform, we can set this trigger as the end zone and then we have a perfect end zone.
<li> Some maps have two end zones for a map/bonus with the same targetname. By default only one of these will work, you will have to rename the 2nd <code>trigger_multiple's</code> targetname to something unique
<ul>
<li>For example, 2 zones named <code>bonus_end</code> you'd rename one to <code>bonus_end_1</code>
</ul>
</ul>
<li> If the map creator was not nice and has not placed any zones for us to "hook" you will need to compromise on the placement of the "cube" zone that will allow the best functionality.
</ul>
<li> To insert a maptier into your database you simply need to load the map and use the command <code>!amt</code> followed by the tier of the map. Example: <code>!amt 2</code> will add the map with a tier of 2.
</ul>
</ol>
</details> 