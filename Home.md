Welcome to the cpalice wiki!

Our first goal is to modify the AliAnalysisTaskPt.cxx to look at tracks matched to EMCAL and/or TOF in the B-field on data.

Loop over tracks and get the EMCALId and TOFId.  If they are all -1, we have to do the matching ourselves.  If they are not -1, we can loop over the EMCAL and TOF cluster containers to look for the ones with the Id and use those to look at the characteristics of matched clusters and tracks. Try to correlate EMcal energy to TOF Charge(ADC or TOT). Also check the relation between TOT and ADC.


2-6-15 
P&J plan: Look where in the ALICE code base where the track matching is done. [Planning on looking in STEER and PWJE first]-Jake

2-8-15
I have yet to find the track matching but I am looking into the AliExternalParams to find out if PropogateTo moves the track position and updates the data. I have a huge hunch that that is what it is. I will look into finding the b-field value for the track. More updates to come soon.

2-13-15
AliEMCALTracker: Look through and understand what it does, Follow the trail to AliEMCALRecoUtils. Try to adapt to TOF Cluster. Google GREP and learn how to search through the entire $ALICE_ROOT$ for things referencing AliEMCALTracker.

2-20-15
Use AliEMCALTracker PropagateBack to connect EMCAL clusters to the track through their cluster ID. Make sure that we get meaningful values and then see if we can get rid of matched track points. Then we can look at unmatched points and do real stuff.

2-23-15
Check out the directory $ALICE_ROOT/EMCAL/macros/trackMatching
-Pat

2-23-15
In above directory, I am confused about the macro, FindMatches.C Take a look and help explain to me how this damn thing works.

3-6-15
I figured out what needed to be changed to get the code to work on dirac.  YAY!  Basically, the AliAnalysisTaskPt.cxx wasn't being compiled properly in the run1.C macro.  I fixed that by changing AliAnalysisTaskPt.cxx+g to AliAnalysisTaskPt.cxx++g.  I also made sure that we initialized all the new histograms in the constructors and played with the includes a little bit to match the new split aliroot and aliphysics.  Try checking it out and running it now.  You will also need to add a softlink to the location of the CreateESDChain.C.  In the directory where I run run1.C from, I did:
ln -s $HOME/alice/aliphysics/master/src/PWGUD/macros macros
You might need to alter yours slightly to get the right path...
-Jennifer

3-20-15
From here on out we will be running through the EMCAL tutorial that Dr. Klay sent us and matching all the tracks to the TOF and EMCAL. We then throw out all of the matched tracks and look at the remaining unmatched TOF and EMCAl clusters and try to match those two clusters.

3-23-15
It would seem that we have hit another snag, in using the tutorial for the EMCAL-Jets, it requires that we run some data massaging stuff, remove known bad data and align misaligned geometries etc. But to do this requires that we have an OCDB which, to my knowledge is something of a record of things like bad cells or a global misalignment for our run. When I run these new macros, I don't think that the OCDBs are in the local folders in my directory for the run that we are testing. Also, I am not sure if you put those folders there, Dr. Klay, or if they magically appeared. At any rate, I am going to pick a dataset that does have an OCDB from nuclear and plop it over to dirac1. Then I will test it and see where we are.

3-24-15
OKAY! So here is where we are, I think I have figured out 80% of how to do the trackmatching without applying any cuts but still maintaining the ability to do cuts if we so choose. I only need to look into something called AliEmcalParticleMaker that might help make our data more typical so that when we look for help, we aren't doing things completely backwards. I will try to figure it out so that we can discuss it the first meeting.
-Patrick Steffanic