## Self compile
* If you would like to compile yourself the below is required.
  * [AutoExecConfig](https://github.com/Impact123/AutoExecConfig/archive/development.zip)
  * [SMLib](https://github.com/bcserv/smlib/archive/transitional_syntax.zip)
  * [ColorLib](https://github.com/c0rp3n/colorlib-sm/archive/master.zip) (Only the colorlib.inc file is needed)

# Installing Self-compile
* If you are going to self-compile the below installations are required.
  * [Install AutoExecConfig](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Self-compile#autoexecconfig)
  * [Install SMLib](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Self-compile#smlib)
  * [Install ColorLib](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Self-compile#colorlib)
  * You have completed Installing Self compile.
* **Proceed to [Testing Self compile](https://github.com/surftimer/Surftimer-Official/wiki/1.1.6-Testing-Self-compile#testing-self-compile)**

# How to Self-compile
* If you are unsure as to how you compile a plugin, you can follow the steps outlined [here](https://github.com/surftimer/Surftimer-Official/wiki/Installing-Self-compile#how-to-self-compile-1).

***

### AutoExecConfig 
<details>
  <summary>Installation</summary> 
<ol>
<li> Locate the file you downloaded.
<li> Open the downloaded file and copy <code>autoexecconfig.inc</code> to <code>csgo/addons/sourcemod/scripting/include/</code>
</ol>
</details>

### SMLib
<details>
  <summary>Installation</summary> 
<ol>
<li> Locate the file you downloaded.
<li> Open the downloaded file and copy <code>gamedata</code> and <code>scripting</code> to <code>csgo/addons/sourcemod/</code>
</ol>
</details> 

### ColorLib
<details>
  <summary>Installation</summary> 
<ul>
<li> Only the colorlib.inc file is needed. 
<ol> 
<li> Locate the file you downloaded.
<li> Open the downloaded file and locate <code>addons/sourcemod/scripting/include/colorlib.inc</code>. Copy this file to <code>csgo/addons/sourcemod/scripting/include/</code>
</ol>
</ul>
</details>

### How to self-compile
<details>
  <summary>How to</summary>
<ul>
<li> Windows </li>
<ul>
<li> Firstly make sure you have installed <a href="https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#installing-requirements">Sourcemod and Metamod</a>
<li> Secondly make sure you have installed <a href="https://github.com/surftimer/Surftimer-Official/wiki/Installing-Self-compile#installing-self-compile">Self compile</a>
</ul>
</ul>
<ol>
<li> Locate <code>csgo/addons/sourcemod/scripting/</code> and you will see a file named <code>spcomp.exe</code>. To compile a plugin simply drag and drop the <code>.sp</code> file of the plugin onto the compiler. If the compile was a success you should now have the <code>myplugin.smx</code> file.
<li> Now simply move the <code>.smx</code> (not <code>.sp</code>) file from <code>csgo/addons/sourcemod/scripting/</code> to the <code>csgo/addons/sourcemod/plugins/</code> folder.
</ol>
</ul>
<ul>
<li> <b>Note:</b> If you are configuring your server via FTP you will not be able to drag and drop the file. You will need to copy you server contents to your local machine to do this.
</ul>

<ul>
<li> Linux
<ul>
<li> Firstly make sure you have installed <a href="https://github.com/surftimer/Surftimer-Official/wiki/Installing-Requirements#installing-requirements">Sourcemod and Metamod</a>
<li> Secondly make sure you have installed <a href="https://github.com/surftimer/Surftimer-Official/wiki/Installing-Self-compile#installing-self-compile">Self compile</a>
</ul>
</ul>
<ol>
<li> Depending on your Linux version you need to install the <code>libc6</code> and <code>libstdc++6</code> 32bit libraries before you start to compile. Example for Ubuntu: <code>apt-get install libc6:i386 lib32stdc++6</code>
<li> Then use: <code>./compile.sh myplugin.sp</code>. If the compile was a success you should now have <code>myplugin.smx</code> located in a new folder called compile.
<li> Now simply move the <code>.smx</code> (not <code>.sp</code>) file from <code>csgo/addons/sourcemod/scripting/compiled/</code> to the <code>csgo/addons/sourcemod/plugins/</code> folder.
</ol>
</ul>
</details> 