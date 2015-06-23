# Notes

## Action Items
 - [ ]  Staging-in and -out *directories*: Map directories as Swift
variables and let Swift stage them in and out as needed a la files. stage-in works; stage-out is needed.
 - [ ] Provenance: Define exact provenance requirements. Enable Swift provenance and tune it according to the requirements.
 - [ ] Parallelism in iterate: Iterate is mainly a sequential construct.
foreach should be used to parallelize a loop in Swift. That said,
Ketan to send Max an example of a simple pipeline with parallel
stages. I see no reason why the iterate construct should add its own sequential constraints.
 - [ ] Globus Transfer data provider: Play with gridFTP to start with.
Mike has something close to Globus data provider working. Try it and
send to Max.
 - [ ] json reader and writer at Swift level
  (will address the variadic)
 - [x] local:local test on Tukey: Test over ssh-tunnel and send over.

### Source dependencies:

 - [nek](https://github.com/maxhutch/nek)
 - [nek-tools](https://github.com/maxhutch/nek-tools)
 - [nek-tests](https://github.com/maxhutch/nek-tests) (Testing only)

Clone them all into your home directory.  Adjust paths accordingly.

### Library dependencies:

 - fortran + mpi
 - lapack
 - fftw3

1) enter the RTI-LST test directory:
$ cd ~/maxhutch/nek-tests/RTI-LST

2) Preprocess and build:
$ ~/maxhutch/nek-tools/genrun/genrun.py -d LST.json -u LST_f90.tusr --makenek ~/maxhutch/nek/makenek RTI_LST

3) Run nek! (from the same dir)
$ ~/maxhutch/nek/nekmpi RTI_LST 1 #add a newline to /homes/ketan/maxhutch/nek-tests/RTI-LST/RTI_LST.map

The make script (makenek) is set up for a gfortran-based environment that I install on travis with:
 - sudo apt-get install -y gfortran
 - sudo apt-get install -y mpich2 libmpich2-dev libmpich2-3
 - sudo apt-get install -y liblapack-dev
 - wget http://www.fftw.org/fftw-3.3.4.tar.gz
 - tar xf fftw-3.3.4.tar.gz
 - cd fftw-3.3.4
 - ./configure --enable-mpi --prefix=${ROOT_DIR}/fftw3/
 - make
 - make install
If you want to run on a machine like cetus, I can send you a makenek script to build for that.  I also have a script that replaces nekmpi with a qsub, but you'll probably end up replacing that in swift anyways.

The output files are RTI_LST0.f000*  This is a simple example, so there is only one file per frame.  This outputs 10 frames.  The next part with detail post-processing.

Source dependencies:

nek-workflow (https://github.com/maxhutch/nek-workflow)
nek-analyze (https://github.com/maxhutch/nek-analyze)

Library dependencies are a bunch of python stuff
$ pip install chest slict glopen globussh mapcombine numpy scipy ipython

I recommend anaconda3, which works out of the box on Tukey. You also need a globus account.

1) Setup `~/.glopen` config file.  Replace tempdir with something you have write access to.
{
  "local_endpoint" : "alcf#dtn_mira",
  "tempdir" : "/home/maxhutch/tmp",
  "foo" : "bar"
}

4) Edit nek-workflow/analyze.py to point to your nek-analyze:
14:  cd /home/maxhutch/nek-analyze

5) Run!
$ cd nek-workflow
$ ./post_proc.py nek-tests/RTI-LST/RTI_LST -f 1 -e 10 --process --archive --upload --no-sync --nodes=1 #works on MCS 

When I use this, arch_end points to acherry#hpss and outp_end points to petrel (maxhutch#alpha-admin).

Ketan-notes:
1. make the globus endpoints same to avoid Globus transfers for now.
2. pip install chest slict glopen globussh mapcombine #don't need others with anaconda

ssh tunnel command
ssh -N -T -R *:$LOCAL_PORT:localhost:$LOCAL_PORT "$WORKER_USERNAME@$MACHINE"

ARGS value:
Namespace(arch_end='alcf#dtn_mira/home/ketan/archive/', archive=True, foo='bar', frame=1, frame_end=10, home_end='alcf#dtn_mira/home/ketan/', name='nek-tests/RTI-LST/RTI_LST', nodes=1, outp_end='alcf#dtn_mira/home/ketan/pub/', process=True, root='/home/ketan/', start=1, sync=False, upload=True)

== Swift setup for running between Cetus and Tukey ==
step1. Create an ssh tunnel between Cetus and Tukey

cetus $ ssh -L 52000:127.0.0.1:52000 tukey.alcf.anl.gov -N

step2. Start the Swift coaster service on Tukey

tukey $ /home/ketan/swift-k/dist/swift-svn/bin/coaster-service -p 52000 -nosec

step3. Run swift

cetus $ /home/ketan/swift-k/dist/swift-svn/bin/swift -config tukey.conf -reducedLogging -minimalLogging testtukey.swift


=== Swift Issues ===

-- Bugzilla access to Max
-- -- Swift features needed
- smart job submission
- 
- dir mapping for staging
- variadic arguments [low prio]

-- Way to tell Swift to use an output as an
   intermediate outputs: to see if regexp_mapper
   with transform will work? 

-- Issues with direct staging: desirable

-- Integrating Swift and Globus will help (will help Archive in HPSS)

-- For going to NERSC from CETUS, one would like to have Swift do file checks, so Globus would be useful as a provider.


-- Next steps and action items

### Mike's notes from Meeting on June 2 (w Max and Ketan)

* Directory mapper, dir inputs to apps
* Subdir; dir seperator in mapper?
* Dynamic iteration: vary iteration count to change loop-size to fit into backfill (or equivalent)
* I/O from archive on SPSS via Globus Transfer
* Provenance in general
  -- Identify specific provenance needs
  -- Would it be effective with file paths as string?

### Provenance needs

1. Publish a whole bunch of stuff: the inputs: metadata inputs, binary inputs, version of the source code, from within swift. Publish all of the binary output files some of which are also the bin input files and then publish all of the postprocess file, like the png files. There is this directory which we still do not know how to deal with, would like to publish that as well. Everything produced or consumed by this process I would like to publish. Catalog. Like a DAG, everything is a product which has a trace back in this DAG. I would like something that could be led back to its origin and reproduced.

2. Catalog and Visualize Can Swift output DAGs in graphical form: dot library. Useful for an upcoming proposal.

3. In summary, if a user points to a piece of published data and asks how was it produced then we shudbe able to point that out.

#### Outstanding issues

1. Failed to process data: Could not execute /bin/bash: Argument list too long at cscript1031115749905385664.pl line 2789.
From the coaster's output.  Then, when I rerun the script, submission stalls and the script dies on:
Caused by: org.globus.cog.abstraction.impl.common.task.TaskSubmissionException: Could not submit job
Caused by: org.globus.cog.coaster.ProtocolException: Channel error
Caused by: org.globus.cog.coaster.TimeoutException: Channel timed out. lastTime=150620-010925.143, now=150620-011126.144, channel=http://localhost:52667

This goes away when restarting coasters.