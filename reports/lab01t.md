$ export GITHUB_USERNAME=EgorMezin
$ export GIST_TOKEN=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
$ alias edit=nano
$ mkdir -p ${GITHUB_USERNAME}/workspace
$ cd ${GITHUB_USERNAME}/workspace
$ pwd
/home/egor/EgorMezin/workspace
$ cd ..
$ pwd
/home/egor/EgorMezin
$ mkdir -p workspace/tasks
$ mkdir -p workspace/tasks/
$ mkdir -p workspace/projects/
$ mkdir -p workspace/reports/
$ cd workspace
$ wget https://nodejs.org/dist/v6.11.5/node-v6.11.5-linux-x64.tar.xz
--2026-05-12 09:52:44--  https://nodejs.org/dist/v6.11.5/node-v6.11.5-linux-x64.tar.xz
Resolving nodejs.org (nodejs.org)... 104.16.212.131, 104.16.213.131, 2606:4700::6810:d483, ...
Connecting to nodejs.org (nodejs.org)|104.16.212.131|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 9356460 (8.9M) [application/x-xz]
Saving to: ‘node-v6.11.5-linux-x64.tar.xz’

node-v6.11.5-linux- 100%[===================>]   8.92M  4.31MB/s    in 2.1s    

2026-05-12 09:52:47 (4.31 MB/s) - ‘node-v6.11.5-linux-x64.tar.xz’ saved [9356460/9356460]

$ tar -xf node-v6.11.5-linux-x64.tar.xz
$ rm -rf node-v6.11.5-linux-x64.tar.xz
$ mv node-v6.11.5-linux-x64 node
$ ls node/bin
node  npm
$ echo ${PATH}
/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games
$ export PATH=${PATH}:`pwd`/node/bin
$ echo ${PATH}
/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games:/home/egor/EgorMezin/workspace/node/bin
$ mkdir scripts
$ cat > scripts/activate<<EOF
> export PATH=\${PATH}:`pwd`/node/bin
> EOF
$ source scripts/activate
$ gem install gist
Fetching gist-6.0.0.gem
Defaulting to user installation because default installation directory (/var/lib/gems/3.3.0) is not writable.
WARNING:  You don't have /home/egor/.local/share/gem/ruby/3.3.0/bin in your PATH,
	  gem executables (gist) will not run.
Successfully installed gist-6.0.0
Parsing documentation for gist-6.0.0
Installing ri documentation for gist-6.0.0
Done installing documentation for gist after 0 seconds
1 gem installed
$ (umask 0077 && echo ${GIST_TOKEN} > ~/.gist)