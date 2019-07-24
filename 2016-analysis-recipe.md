# Recipe to get a (more or less) working setup for the 2016 analysis
```
cmsrel CMSSW_8_0_25
cd CMSSW_8_0_25/src/
cmsenv
git clone https://github.com/HephyAnalysisSW/StopsDilepton.git
cd StopsDilepton/
git fetch origin
git checkout leptonSelectionUpdate_80X
cd ../
git clone https://github.com/HephyAnalysisSW/RootTools.git
scram b -j 8
cmsenv
```

Samples are e.g. loaded in the small script I wrote
```
cd StopsDilepton/plots/plotsDaniel/
python MBcheck.py
```