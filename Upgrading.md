## Upgrade from pre v.285 checkpoints 
<details>
  <summary>Upgrade</summary>
<li> If you are upgrading from any version that is 285 or below you will need to follow the below steps.
<ol>
<li> Follow <a href="https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#installing-requirements">Installation</a>
<li> In your server console run <code>sm_surftimer_upgrade</code>
<li> Run <code>csgo/scripts/mysql-files/checkpoints-upgrade.sql</code> in your surftimer database.
<li> In your server console run <code>sm_surftimer_upgrade</code> again.
</ol>
</details>

## Upgrade from SurfTimer ([fluffys](https://github.com/fluffyst/Surftimer))
<details>
  <summary>Upgrade</summary>
<li> If you are upgrading from a fluffys version of surftimer you will need to follow the below steps.
<ol>
<li> Run the upgrade script <code>csgo/scripts/upgrade_scripts/upgrade-fluffy.sh</code> (edit the defined path)
<li> Follow <a href="https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#installing-requirements">Installation</a>
<li> Edit configs (maybe c/p some rank names from old configs)
<li> Run <code>csgo/scripts/mysql-files/upgrade-fluffy.sql</code> in your surftimer database.
<li> In your server console run <code>sm_surftimer_upgrade</code>
<li> Run <code>csgo/scripts/mysql-files/checkpoints-upgrade.sql</code> in your surftimer database.
<li> In your server console run <code>sm_surftimer_upgrade</code> again.
</ol>
</details>

## Upgrade from ckSurf ([nikooo777](https://github.com/nikooo777/ckSurf))
<details>
  <summary>Upgrade</summary>
<li> If you are upgrading from a ckSurf version of surftimer you will need to follow the below steps.
<ol>
<li> Run the upgrade script <code>csgo/scripts/upgrade_scripts/upgrade-nikooo.sh</code> (edit the defined path)
<li> Follow <a href="https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#installing-requirements">Installation</a>
<li> Edit configs (maybe c/p some rank names from old configs)
<li> Run <code>csgo/scripts/mysql-files/upgrade-niko.sql</code> in your surftimer database.
<li> In your server console run <code>sm_surftimer_upgrade</code>
<li> Run <code>csgo/scripts/mysql-files/checkpoints-upgrade.sql</code> in your surftimer database.
<li> In your server console run <code>sm_surftimer_upgrade</code> again.
</ol>
</details>