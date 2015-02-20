# a) Vagrant approach

1. Instal vagrant (http://www.vagrantup.com/downloads.html). 
2. Read vagrant docs  if you're not familiar with it (http://docs.vagrantup.com/v2/getting-started/index.html)

3. Initialize a new vm: `vagrant init deni/haskellzg`
4. Ssh into the vm: `vagrant ssh`
5. Verify that everything works by running the Haskell REPL: `ghci`

# b) Docker approach
1. Run container (with code mounted in the vm): `docker run -i -v /path/to/mycode:/tmp/mycode -t haskell /bin/bash`
2. `cd /tmp/mycode`
3. Verify that everything works by running the Haskell REPL: `ghci`

More info can be found here: https://registry.hub.docker.com/_/haskell/

# c) Local approach: Install Cabal and GHC on your machine:
** Note: only for Debian/Ubuntu Linux distros **

1. Clone the install repo: `git clone https://github.com/denibertovic/haskell-install`
2. Install: `cd haskell-install && make install`
3. Verify that everything works by running the Haskell REPL: `ghci`
