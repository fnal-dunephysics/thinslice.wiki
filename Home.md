Welcome to the thinslice wiki!

# Installation

source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh

setup dunetpc v09_25_00 -q e20:prof

setup cmake v3_19_6

git clone https://gitlab.cern.ch/RooUnfold/RooUnfold.git

mkdir RooUnfold/build

cd RooUnfold/build

cmake ..

make -j4

cd ../..

git clone https://github.com/yangtj207/thinslice.git

cd thinslice

mkdir build

mkdir install

cd build

cmake .. -DCMAKE_INSTALL_PREFIX=../install

make install -j4


# Input files

* Data: /dune/data/users/calcuttj/pduneana_Prod4_1GeV_5387_5_12_21.root

* MC: /dune/data/users/calcuttj/pduneana_Prod4a_1GeV_5_14_21.root

# Code

* anavar: interface to input ntuple variables
* HadAna: select desired particles, apply selection
* ThinSlice: define reco and true slice ID, book and fill histograms
* RunCrossSection.cxx: main function to run program and save histograms

# How to run
* cd thinslice/install/bin
* ./RunCrossSection

# Talks

* https://indico.fnal.gov/event/47805/contributions/208428/attachments/139948/175795/thinslice.pdf First attempt to define slice ID using end wire number

* https://indico.fnal.gov/event/49086/contributions/215060/attachments/142983/180691/pioninel.pdf Second attempt to define slice ID using track end z position, unfolding

* https://indico.fnal.gov/event/49253/contributions/216082/attachments/143665/181907/pioninel.pdf Beam quality cuts

* https://indico.fnal.gov/event/49434/contributions/217088/attachments/144364/183297/backgroundstudies.pdf Background fits