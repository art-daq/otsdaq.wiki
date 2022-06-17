# Otsdaq xdaq

## XDAQ repo

https://gitlab.cern.ch/cmsos/core

git checkout v14_12_0:

    git clone https://gitlab.cern.ch/cmsos/core.git xdaq-14.12.0

Then, create a tarball from the checkout and upload to the SciSoft
reference_tarballs area:

    tar -jcf $release.tar.bz $release
    scp $release.tar.bz scisoftportal:/nasroot/SciSoft/reference_tarballs

## Building xdaq

### Using build-framework

Clone the build-framework-xdaq-ssi-build repository:

    git clone ssh://p-build-framework@cdcvs.fnal.gov/cvs/projects/build-framework-xdaq-ssi-build || git clone http://cdcvs.fnal.gov/projects/build-framework-xdaq-ssi-build

Edit build-framework-xdaq-ssi-build/bootstrap.sh and build_xdaq.sh’s
version numbers to match release and patch versions downloaded. This
will become the declared UPS product version, and must match in both
scripts.

Boostrap XDAQ

    export PRODUCTS_DIR=$PWD/products # MUST have UPS installed!
    ./build-framework-xdaq-ssi-build/bootstrap.sh $PRODUCTS_DIR

Build XDAQ

    cd $PRODUCTS_DIR
    ./xdaq/<UPS release version>/build_xdaq.sh $PWD e15 prof tar

### What to build — we don’t have to build all of xdaq

We need just what otsdaq needs (which
xdaq/v14_12_0/Modules/FindUpsXdaq.cmake helps with):

    # define some useful library lists
    set(XDAQ_BASIC_LIB_LIST ${XDAQ_XDAQ}
                            ${XDAQ_XDATA} 
                            ${XDAQ_XCEPT}
                            ${XDAQ_EXECUTIVE}
                            ${XDAQ_CONFIG}
                            ${XDAQ_CGICC}
                            ${XDAQ_XALAN-C}
                            ${XDAQ_XOAP}
                            ${XDAQ_HYPERDAQ}
                            ${XDAQ_TOOLBOX}
                            dl
                            pthread
    )

# Otsdaq xdaq OLD INSTRUCTIONS

## XDAQ repo

https://svnweb.cern.ch/trac/cmsos/browser#trunk/daq

tags for version 14  
https://svnweb.cern.ch/trac/cmsos/browser/releases/baseline14/tags

svn checkout v14_3\_0:

    USER=ron
    svn co svn+ssh://ron@svn.cern.ch/reps/cmsos/releases/baseline14/tags/update_3_0/trunk xdaq-14.3.0

Enter password until the checkout starts.

svn checkout in-development v14_5\_0:

    release=xdaq-14.4.1
     svn co svn+ssh://eflumerf@svn.cern.ch/reps/cmsos/releases/baseline14/trunk $release

Then, create a tarball from the checkout and upload to the SciSoft
reference_tarballs area:

    tar -jcf $release.tar.bz $release
    scp $release.tar.bz scisoftportal:/nasroot/SciSoft/reference_tarballs

## Building xdaq

### Using build-framework

Clone the build-framework-xdaq-ssi-build repository:

    git clone ssh://p-build-framework@cdcvs.fnal.gov/cvs/projects/build-framework-xdaq-ssi-build || git clone http://cdcvs.fnal.gov/projects/build-framework-xdaq-ssi-build

Edit build-framework-xdaq-ssi-build/bootstrap.sh and build_xdaq.sh’s
version numbers to match release and patch versions downloaded. This
will become the declared UPS product version, and must match in both
scripts.

Boostrap XDAQ

    export PRODUCTS_DIR=$PWD/products # MUST have UPS installed!
    ./build-framework-xdaq-ssi-build/bootstrap.sh $PRODUCTS_DIR

Build XDAQ

    cd $PRODUCTS_DIR
    ./xdaq/<UPS release version>/build_xdaq.sh $PWD e15 prof tar

### What to build — we don’t have to build all of xdaq

We need just what otsdaq needs (which
xdaq/v14_0\_0b/Modules/FindUpsXdaq.cmake helps with):

    # define some useful library lists
    set(XDAQ_BASIC_LIB_LIST ${XDAQ_XDAQ}
                            ${XDAQ_XDATA} 
                            ${XDAQ_XCEPT}
                            ${XDAQ_EXECUTIVE}
                            ${XDAQ_CONFIG}
                            ${XDAQ_CGICC}
                            ${XDAQ_XALAN-C}
                            ${XDAQ_XOAP}
                            ${XDAQ_HYPERDAQ}
                            ${XDAQ_TOOLBOX}
                            dl
                            pthread
    )

### How CERN build xdaq

Document that <sub>hints</sub> at how to build xdaq:  
https://edms.cern.ch/ui/file/998714/2.3/CMSOSCMPROC_D\_V2.3_docx_cpdf.pdf

Ref:

    From: "cmsos" <donotreply@cern.ch>
    Date: Jun 28, 2016 3:04 AM
    Subject: Re: [cmsos] #4054: Branch create for FNAL developers
    To:
    Cc: "Luciano.Orsini@cern.ch" <Luciano.Orsini@cern.ch>, "Dainius.Simelevicius@cern.ch" <Dainius.Simelevicius@cern.ch>

    #4054: Branch create for FNAL developers
    ----------------------------+----------------------------------------------
      Reporter:  rrivera        |      Owner:  dsimelev
          Type:  task           |     Status:  closed
      Priority:  minor          |  Milestone:  release V13.2.2: service upgrade
     Component:  not            |    Version:
      applicable                |
    Resolution:  fixed          |   Keywords:  branch
    ----------------------------+----------------------------------------------

    Comment (by dsimelev):

     Hi Ryan,

     For documentation on full build of all XDAQ packages I suggest you to take
     a look at section 6.3 "Full re-build of an existing baseline release" of
     "CMS Online Software Configuration Management Procedures":
     https://edms.cern.ch/ui/file/998714/2.3/CMSOSCMPROC_D_V2.3_docx_cpdf.pdf

     Cheers,
     Dainius

    --
    Ticket URL: <https://svnweb.cern.ch/trac/cmsos/ticket/4054#comment:7>
    cmsos <http://xdaq.web.cern.ch/>
    XDAQ - CMS Online Software
