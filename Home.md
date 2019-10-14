Welcome to the charm wiki!

How to install charm.

1. Download charm
   git clone https://github.com/JHUISI/charm

2. Install dependencies:
   sudo apt install python3-dev python3-setuptools libssl-dev subversion m4 

3. Install pbc
   wget https://crypto.stanford.edu/pbc/files/pbc-0.5.14.tar.gz
   tar xzvf pbc-0.5.14.tar.gz
   sudo apt install flex bison
   ./configure LDFLAGS="lgmp"
   make
   sudo make install
   sudo ldconfig 

4. Go back to charm
   sudo make
   sudo make install
