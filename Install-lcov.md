
## Download lcov

    git clone https://github.com/linux-test-project/lcov.git
    cd lcov

## Install lcov in your local directory

Edit Makefile

    set PREFIX  :=

Install

    setenv DESTDIR ~
    make install

Add lcov install directory to your path in your login script (something like .cshrc)

    setenv PATH ${PATH}:~/bin

## Install PerlIO-gzip

    cd ~
    mkdir perlio-gzip
    wget --no-check-certificate https://cpan.metacpan.org/authors/id/N/NW/NWCLARK/PerlIO-gzip-0.20.tar.gz
    gunzip PerlIO-gzip-0.20.tar.gz
    tar -xvf PerlIO-gzip-0.20.tar
    cd PerlIO-gzip-0.20

    
