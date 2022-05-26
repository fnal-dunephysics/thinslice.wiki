Welcome to the thinslice wiki!

# Installation

source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh

setup dunetpc v09_25_00 -q e20:prof

setup cmake v3_19_6

git clone -b 2.1 https://gitlab.cern.ch/RooUnfold/RooUnfold.git

mkdir RooUnfold/build

cd RooUnfold/build

cmake ..

make -j4

cd ../..

git clone git@github.com:fnal-dunephysics/thinslice.git

cd thinslice

mkdir build

mkdir install

cd build

cmake .. -DCMAKE_INSTALL_PREFIX=../install

make install -j4


# Input files

* Data: root://fndca1.fnal.gov:1094/pnfs/fnal.gov/usr/dune/archive/sam_managed_users/tjyang/data/9/f/5/1/102e32ac-8d8d-44c6-8df0-6a0eb76ba1b4-whole_data.root

* MC: root://fndca1.fnal.gov:1094/pnfs/fnal.gov/usr/dune/archive/sam_managed_users/tjyang/data/e/1/4/6/f52abbdc-f3f1-4b1e-9b05-0e25fd4bd232-whole_mc.root

# Code

* anavar: interface to input ntuple variables
* HadAna: select desired particles, apply selection
* ThinSlice: define reco and true slice ID, book and fill histograms
  * ThinSlice::Run
    * Book histograms (BookHistograms)
    * Loop over all events
    * Select beam or cosmic event
    * Process each event (ProcessEvent)
    * Save histograms after each cut
  * ThinSlice::BookHistograms: book histograms
  * ThinSlice::ProcessEvent: 
    * Call HadAna::ProcessEvent
    * Calculate true slice ID
    * Calculate reco slice ID
    * Fill pion energy in each slice
    * Fill unfolding matrix
  * ThinSlice::FillHistograms: fill histograms
  * ThinSlice::SaveHistograms: save histograms
  * ThinSlice::CalcXS: calculate cross sections
* RunCrossSection.cxx: main function to run program and save histograms

# How to run
* cd thinslice/install/bin
* ./RunCrossSection

# Talks

* https://indico.fnal.gov/event/47805/contributions/208428/attachments/139948/175795/thinslice.pdf First attempt to define slice ID using end wire number

* https://indico.fnal.gov/event/49086/contributions/215060/attachments/142983/180691/pioninel.pdf Second attempt to define slice ID using track end z position, unfolding

* https://indico.fnal.gov/event/49253/contributions/216082/attachments/143665/181907/pioninel.pdf Beam quality cuts

* https://indico.fnal.gov/event/49434/contributions/217088/attachments/144364/183297/backgroundstudies.pdf Background fits