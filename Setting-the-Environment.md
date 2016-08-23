Let's say you already have file structure described in dfx "Setting the Environment". If not you should do it first. Then you should to do following:<br>
1) Create "/work/src/compiler" folder.
<br>
<pre>
cd /work/src/
mkdir compiler
</pre>
<br>
2) Clone dfc files to "compiler" folder (https://github.com/InteractiveClouds/dfc)
<br>
<pre>
cd /work/src/compiler
git clone git@github.com:InteractiveClouds/dfc.git .
</pre>
<br>
3) Install node_modules and checkout "dev" branch
<br>
<pre>
cd /work/src/compiler
git checkout dev
npm install
</pre>
<br>
4) Create 2 folders inside "/work/tmp" folder - "compilerTmp" and "compilerTasks"
<br>
<pre>
cd /work/tmp
mkdir compilerTmp
mkdir compilerTasks
</pre>
<br>
5) Create file "run_cmp.js" and put it into "/work/run_scripts" folder
<br>
<pre>
cd /work/run_scripts
touch run_cmp.js
</pre>
<br>
with folowing content:
<br>
<pre>
var dfc = require('../src/compiler');
dfc.init({
        target_dir : '/work/tmp/compilerTmp', 
        tmp_dir :'/work/tmp/compilerTasks',
        dfx_servers : [
            {
                name : 'dfx',
                cfg  : {
                    address : 'http://localhost:3000/',
                    auth_conf_path : '/work/tmp/.auth.conf'
                }
            }
        ]
    }).start();
</pre>
<br>
6) Then you can run compiler with command:
<br>
<pre>
node /work/run_scripts/run_cmp.js
</pre>
<br>



