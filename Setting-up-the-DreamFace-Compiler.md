This page will guide you through the steps to set up the DreamFace compiler

This procedure implies you already followed the steps to setup the DreamFace environment described in [Setting up the DreamFace Environment](https://github.com/InteractiveClouds/dfx/wiki/Setting-up-the-DreamFace-Environment) page.

To setup the DreamFace compiler, follow these steps<br>
1. Create "/work/src/compiler" folder
<pre>
cd /work/src/
mkdir compiler
</pre>
2. Clone the dfc project into the newly creater **compiler** folder
<pre>
cd /work/src/compiler
git clone git@github.com:InteractiveClouds/dfc.git .
</pre>
3. npm install dependencies and checkout the _dev_ branch
<pre>
cd /work/src/compiler
git checkout dev
npm install
</pre>
4. Create 2 folders inside "/work/tmp" folder - "compilerTmp" and "compilerTasks"
<pre>
cd /work/tmp
mkdir compilerTmp
mkdir compilerTasks
</pre>
5. Create file "run_cmp.js" into "/work/run_scripts" folder
<pre>
cd /work/run_scripts
touch run_cmp.js
</pre>
**with the following content:**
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
6. Run DreamFace compiler:
<pre>
node /work/run_scripts/run_cmp.js
</pre>

_Note: DreamFace compiler must be executed after DreamFace DFX development/deployment servers are up and running._



