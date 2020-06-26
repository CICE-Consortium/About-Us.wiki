
## Download lcov

    git clone https://github.com/linux-test-project/lcov.git
    cd lcov

## Install lcov in your local directory

Install in your `$HOME`

    make install PREFIX= DESTDIR=~

lcov and supporting scripts has been added to your ~/bin directory.  Add lcov install directory to your `PATH` in your shell startup script (ex. `~|.cshrc` for Csh/Tcsh, `~/.bashrc` for Bash, etc.) if it doesn't already exist.

    setenv PATH ${PATH}:~/bin

## Install PerlIO-gzip

Check whether PerlIO-gzip is already installed

    perl -e 'use PerlIO::gzip;'

If this returns nothing, you're OK.  If it returns "Can't Locate PerlIO/gzip.pm in @INC ..." then you'll have to install that Perl module yourself.  If you can install it as root or if you can get your sys admins to install it, that's the best long term solution.  But if that's not an option, you'll have to install PerlIO-gzip locally.

Setup compilation environment for the gnu compiler (this is machine specific)

    module unload PrgEnv-cray
    module unload PrgEnv-gnu
    module unload PrgEnv-intel
    module unload PrgEnv-pgi
    module load PrgEnv-gnu/5.2.82
    module unload gcc
    module load gcc/6.3.0

Download and build PerlIO-gzip in your local directory

    cd ~
    mkdir perlio-gzip
    cd perlio-gzip
    wget --no-check-certificate https://cpan.metacpan.org/authors/id/N/NW/NWCLARK/PerlIO-gzip-0.20.tar.gz
    gunzip PerlIO-gzip-0.20.tar.gz
    tar -xvf PerlIO-gzip-0.20.tar
    cd PerlIO-gzip-0.20
    perl Makefile.PL DESTDIR=~
       # NOTE: if you are installing as root, you just want to do "perl Makefile.pl" above.
    make
    make test
    make install

If you installed locally, this will be installed in something like ~/user/lib/perl5/site_perl/5.x.y/x86_64-linux-thread-multi/.  You will need to add this to an env variable called PERL5LIB.  If you grep for PERL5LIB in icepack.setup or cice.setup, you'll see where that variable is defined and you can modify that definition.  If you are going to modify icepack.setup or cice.setup, the best approach seems to be to add the new definition on a separate line like

    setenv PERL5LIB ~/usr/lib/perl5/site_perl/5.x.y/x86_64-linux-thread-multi/:${PERL5LIB}

You can also add the PERL5LIB variable in your shell startup script (something like `~/.cshrc`)

    setenv PERL5LIB ~/usr/lib/perl5/site_perl/5.x.y/x86_64-linux-thread-multi/

You should now be able to run report_lcov.csh as part of testing coverage.
