Run `ldmx-sim` and `ldmx-app` locally to determine the sim `.mac` and recon `.py`. Below are mine. The mac, `production.mac`, is an Ecal-PN biased simulator with 2 x 4 cm beamspot. The py runs most recon jobs.  

```
# Parse the detector description using the GDML reader.  This assumes that
# there is a local soft link that points to the detector of interest.
/persistency/gdml/read detector.gdml

/ldmx/pw/enable
/ldmx/pw/read spdetector.gdml

/random/setSeeds 1 2

# Enable biasing and set parameters.  This configuration specifies that 
# the biasing operator is applied to gammas with energy above 2500 MeV 
# that enter the Ecal.  Also, the photonuclear xsec is increased by a factor
# of 1000 within the Ecal only.
/ldmx/biasing/enable
/ldmx/biasing/particle gamma
/ldmx/biasing/process photonNuclear
/ldmx/biasing/volume ecal
/ldmx/biasing/threshold 2500

# Initialize the run
/run/initialize

/ldmx/biasing/xsec/particle gamma
/ldmx/biasing/xsec/process photonNuclear
/ldmx/biasing/xsec/threshold 2500
/ldmx/biasing/xsec/factor 1000

# Position the electron gun upstream of the target.  The initial energy
# of the electron will be 4 GeV.
#/gun/particle e-
#/gun/energy 4.0 GeV
#/gun/position 0 0 -.55 mm
#/gun/direction 0 0 4 GeV

/ldmx/generators/mpgun/enable
/ldmx/generators/mpgun/nInteractions 2
/ldmx/generators/mpgun/pdgID 11
/ldmx/generators/mpgun/vertex 0 0 -10 mm
/ldmx/generators/mpgun/momentum 0 0 4 GeV

/ldmx/generators/beamspot/enable
/ldmx/generators/beamspot/sizeX 20.0 #total extent 2 x 4 cm
/ldmx/generators/beamspot/sizeY 40.0

# Plugin used to print an event status.
/ldmx/plugins/load EventPrintPlugin

# Plugin used to filter events with a hard brem.  In this case, the filter
# is being applied to the target.  Only events where the recoil electron
# has an energy below 1500 MeV are considered.  Also, only events that
# contain at least a single brem gamma above 2500 MeV are considered.
/ldmx/plugins/load TargetBremFilter libBiasing.so
/ldmx/plugins/TargetBremFilter/volume target_PV
/ldmx/plugins/TargetBremFilter/recoil_threshold 1500
/ldmx/plugins/TargetBremFilter/brem_threshold 2500

# Plugin used to filter events where a gamma undergoes a photo-nuclear 
# reaction in the target.  In this case, the filter is being applied
# to the Ecal.
/ldmx/plugins/load EcalProcessFilter libBiasing.so
/ldmx/plugins/EcalProcessFilter/volume ecal

# Print a status every 1000 events.
/ldmx/plugins/EventPrintPlugin/modulus 1000

/ldmx/plugins/load TrackFilterPlugin
/ldmx/plugins/TrackFilterPlugin/verbose 2

/ldmx/plugins/TrackFilterPlugin/process photonNuclear true
/ldmx/plugins/TrackFilterPlugin/region CalorimeterRegion true
/ldmx/plugins/TrackFilterPlugin/create pnFilter

# Write the events that pass the filter
/ldmx/persistency/root/verbose 2
/ldmx/persistency/root/file ldmx_sim_events.root

/run/beamOn 1000
```
and production py,
```
import sys

from LDMX.Framework import ldmxcfg

p=ldmxcfg.Process("recon")

p.libraries.append("libEventProc.so")

ecalDigis = ldmxcfg.Producer("ecalDigis","ldmx::EcalDigiProducer")
ecalDigis.parameters["meanNoise"] = 0.015
ecalDigis.parameters["readoutThreshold"] = ecalDigis.parameters["meanNoise"]*3

hcalDigis = ldmxcfg.Producer("hcalDigis", "ldmx::HcalDigiProducer")
hcalDigis.parameters["meanNoise"] = 1.5

ecalVeto = ldmxcfg.Producer("ecalVeto", "ldmx::EcalVetoProcessor")
ecalVeto.parameters["num_ecal_layers"] = 50
ecalVeto.parameters["back_ecal_starting_layer"] = 22
ecalVeto.parameters["do_bdt"] = 1
ecalVeto.parameters["bdt_file"] = "bdt_data_train_FALSE.pkl"
ecalVeto.parameters["disc_cut"] = 0.995

hcalVeto = ldmxcfg.Producer("hcalVeto", "ldmx::HcalVetoProcessor")
hcalVeto.parameters["pe_threshold"] = 8.0

trigger = ldmxcfg.Producer("trigger", "ldmx::TriggerProcessor")
trigger.parameters["threshold"] = 12.0
trigger.parameters["mode"] = 0
trigger.parameters["start_layer"] = 1
trigger.parameters["end_layer"] = 16

findable_track = ldmxcfg.Producer("findable", "ldmx::FindableTrackProcessor")

p.histogramFile = "histo.root"

p.sequence=[ecalDigis, hcalDigis, ecalVeto, hcalVeto, trigger, findable_track]

p.inputFiles=["ldmx_sim_events.root"]
p.outputFiles=["ldmx_recon_events.root"]

p.printMe()
```
One then needs to submit sim jobs to the batch system. Here's the script which I use, `bsub_sim.py`:  
```
#!/usr/bin/env python
import os,sys
import optparse
import commands
import math
import random
from optparse import OptionParser

def main(options,args): 
	outdir = options.outdir
        mymac  = options.mac
	njobs = options.njobs
	eventsPerJob = options.eventsPerJob

	### determine if sig or bkg based on lhe option
	isSignal = False
        lhelist = options.lhelist
	if os.path.isfile(lhelist):
		with open(lhelist) as f:
			lhe = f.readlines()
		lhe = [x.strip('\n') for x in lhe]
		#for x in lhe:
		#	print x
		#return
		isSignal = True

	nsubmissions = len(lhe) if isSignal else njobs
	if isSignal:
		print "is signal"
	else:
		print "is background"
	print "n jobs ", nsubmissions

	### destroy and remake outdir
	if not os.path.exists(outdir):
		os.makedirs(outdir)
	else:  
		os.system('rm -r %s' % outdir)
		os.makedirs(outdir)

	### copy job files to outdir
        os.system('cp %s %s/.' % (mymac,outdir))
	if isSignal:
		for x in lhe: os.system('cp %s %s/.' % (x,outdir))
	os.system('tar -cvzf inputs.tar.gz *.gdml *.dat');
        os.system('mv inputs.tar.gz %s/.' % (outdir))
        mycwd = os.getcwd()
        print mycwd

	### go to outdir and submit jobs
	os.chdir(outdir)
	for i in range(nsubmissions):
		### submission tag
		tag = "_%s_job%s" % (options.suffix,str(i) )
		if isSignal:
			currentlhe = lhe[i]
			print "submitting lhe: ", currentlhe
		else:
			print "submitting job ", i

		### submission sh and mac names
		subsh = "tmp%s.sh" % (tag)
                submac = "tmp_%s_%s" % (str(i),mymac)

		### make submission sh
		fsubsh=open(subsh, 'w');
		fsubsh.write('#!/bin/bash \n');
		fsubsh.write('source %s/setup.sh \n' % (mycwd));
		fsubsh.write('cp inputs.tar.gz %s %s ${__LSF_JOB_TMPDIR__}/. \n' % (subsh,submac));
		if isSignal:
			fsubsh.write('cp %s ${__LSF_JOB_TMPDIR__}/thisLHE.lhe \n' % (currentlhe));
		fsubsh.write('cd ${__LSF_JOB_TMPDIR__} \n');
		fsubsh.write('pwd \n');
                fsubsh.write('tar -xvzf inputs.tar.gz \n');
		fsubsh.write('ls -l \n');
		fsubsh.write("ldmx-sim %s \n" % (submac));
		#fsubsh.write("ldmx-app tmpRecoConfig.py \n");
		fsubsh.write("mv ldmx_sim_events.root ${LSB_OUTDIR}/ldmx_sim_events_%s.root \n" % (tag));
		fsubsh.close();

		### make submission mac
		seed1 = 1;
		seed2 = 2;
                sedmac = 'cat %s | sed \'s|^/random/setSeeds.*|/random/setSeeds %i %i|\' | sed \'s|^/run/beamOn.*|/run/beamOn %i|\' > %s' % (mymac,seed1+i,seed2+i,eventsPerJob,submac);
                os.system(sedmac);

		### submit job
		command = 'bsub -W 2800 -q long -o olog_%s.log < %s' % (tag,subsh);
		if not options.nosubmit: os.system(command);

	### return to original directory
        os.chdir(mycwd)
        
#----------------------------------------------------------------------------------------------------------------
if __name__ == '__main__':
	
	parser = OptionParser()
	parser.add_option('--outdir'             ,    dest='outdir'             , help='output directory' , default='tmp_condor')
	parser.add_option('--lhelist'            ,    dest='lhelist'            , help='file with list of lhe to use', default='')
	parser.add_option('--mac'                ,    dest='mac'                , help='mac to use -- must have randomSeed and beamOn lines' , default='runPN_bsub.mac')
	parser.add_option('--suffix'             ,    dest='suffix'             , help='suffix for files' , default='ecal_pn')
	parser.add_option('-N', '--njobs'        ,    dest='njobs'              , help='number of jobs'           , default=1, type=int)
	parser.add_option('-E', '--eventsPerJob' ,    dest='eventsPerJob'              , help='number of events per job'           , default=100, type=int)
	parser.add_option('-S', '--no-submit'    ,    action="store_true"       ,  dest='nosubmit'           , help='Do not submit batch job.')

	(options, args) = parser.parse_args()

	main(options,args);
#----------------------------------------------------------------------------------------------------------------
```
Run it differently for signal and for background. `lhelist.txt` is a full-path listing of the LHE files for signal samples. `sigproduction.mac` is different from `production.mac` and follows.  
```
bkg
python bsub_sim.py -E 1000000 -N 100 --mac=production.mac --outdir=/nfs/slac/g/ldmx/data/mc/4pt0_gev< blah >/bkg-sim --suffix=ecal_pn
sig
python bsub_sim.py -E 1000000000 -N 1 --mac=sigproduction.mac --outdir=/nfs/slac/g/ldmx/data/mc/4pt0_gev_e_ecal_pn_v3_allPNtracks/< blah >/signal-sim/ --suffix=ecal_pn --lhelist=lhelist.txt
```
```
# Parse the detector description using the GDML reader.  This assumes that
# there is a local soft link that points to the detector of interest.
/persistency/gdml/read detector.gdml

/ldmx/pw/enable
/ldmx/pw/read spdetector.gdml

/random/setSeeds 1 2

# Initialize the run
/run/initialize

/ldmx/generators/lhe/open thisLHE.lhe

/ldmx/generators/mpgun/enable
/ldmx/generators/mpgun/nInteractions 2
/ldmx/generators/mpgun/pdgID 11
/ldmx/generators/mpgun/vertex 0 0 -10 mm
/ldmx/generators/mpgun/momentum 0 0 4 GeV

/ldmx/generators/beamspot/enable
/ldmx/generators/beamspot/sizeX 20.0 #total extent 2 x 4 cm
/ldmx/generators/beamspot/sizeY 40.0

# Plugin used to print an event status.
/ldmx/plugins/load EventPrintPlugin
/ldmx/plugins/EventPrintPlugin/modulus 1000

/ldmx/persistency/root/verbose 2
/ldmx/persistency/root/file ldmx_sim_events.root

/run/beamOn 1000000000
```
Now run the recon jobs
```
python bsub_SimToRecon.py -i /nfs/slac/g/ldmx/data/mc/4pt0_gev_e_ecal_pn_v3_allPNtracks/3mmgap/sim --subdir /nfs/slac/g/ldmx/data/mc/4pt0_gev_e_ecal_pn_v3_allPNtracks/3mmgap/recon
```
where `bsub_SimToRecon.py` is  
```
#!/usr/bin/env python
import os,sys
import optparse
import commands
import math
import random
from optparse import OptionParser

### options are at the bottom! 

def main(options,args): 

	idir = options.idir;
	listOfFiles = os.listdir(idir);
	listOfRootFiles = [];
	for f in listOfFiles: 
		if ".root" in f: listOfRootFiles.append( f );
	print len(listOfRootFiles)

	# # make a submission directory, copy over necessary input files
	subdir = options.subdir; # subdir is where the output comes too

	# njobs = options.njobs; 
	# eventsPerJob = options.eventsPerJob;
	# parEnergy = float(options.parEnergy);
	# parAngle  = float(options.parAngle);
	# parAngleConverted = math.tan(parAngle*math.pi/180);

	if not os.path.exists(subdir): os.makedirs(subdir)
	else:  
		os.system('rm -r %s' % subdir)
		os.makedirs(subdir)
	
	os.system('tar -cvzf inputs.tar.gz sim_recon_prod.py');	
	os.system('mv inputs.tar.gz %s/.' % (subdir))
	os.chdir(subdir);

	for i,fnf in enumerate(listOfRootFiles):

		fn = os.path.splitext(fnf)[0] 
		print i,fn

		f1n = "tmp_%i_%s.sh" % (i,fn);
		f1=open(f1n, 'w')
		f1.write('#!/bin/bash \n');
		f1.write('source /u/hp/apatters/ldmx-apatters/setup.sh \n');
                f1.write('pwd \n');
		f1.write('cp inputs.tar.gz ${__LSF_JOB_TMPDIR__}/. \n');
		f1.write('cp %s/%s.root ${__LSF_JOB_TMPDIR__}/current_ldmx_sim_events.root \n' % (options.idir,fn));
		f1.write('cd ${__LSF_JOB_TMPDIR__} \n');
		f1.write('pwd \n');
		f1.write('tar -xvzf inputs.tar.gz \n');
		f1.write('ls -l \n');
		f1.write("ldmx-app sim_recon_prod.py \n");
		f1.write("mv ldmx_recon_events.root ${LSB_OUTDIR}/recon_%s.root \n" % (fn));
		f1.close();

		command = 'bsub -q short -o olog_%s.log < tmp_%i_%s.sh' % (fn,i,fn);
		if not options.nosubmit: os.system(command);

	# os.chdir("../.");

#----------------------------------------------------------------------------------------------------------------
if __name__ == '__main__':
	
	parser = OptionParser()
	parser.add_option('-i','--idir', dest='idir', default = 'data/',help='input dir', metavar='idir')
	parser.add_option('--subdir'            ,    dest='subdir'             , help='output dir' , default='tmp_condor')
	parser.add_option('-S', '--no-submit'    ,    action="store_true"       ,  dest='nosubmit'           , help='Do not submit batch job.')

	(options, args) = parser.parse_args()

	main(options,args);
#----------------------------------------------------------------------------------------------------------------
```