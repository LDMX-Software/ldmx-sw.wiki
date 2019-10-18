## Pre-Requisites

This page assumes you (the reader) already has experience with `git` and `C++` in order to focus on the specifics of `ldmx-sw`. If you are not as experienced with either of these, then you may need to use more resources than this guide to gain an understanding of `ldmx-sw`.

## 0. Installation and Test Run

Follow the instructions on the [main README](https://github.com/LDMX-Software/ldmx-sw/blob/master/README.md) to build an installation on your local computer. If you are using group resources, your group may already have an installation that you can use (for example, SLAC has a group installation at `/nfs/slac/g/ldmx/software`) and you can skip this step.

Make sure the installation was built and linked correctly by running `ldmx-app` without any arguments. This should return a help message describing how to use it.

## 1. Generate Events with `ldmx-sim`

This is another test on your installation, but it gives you more freedom to explore `ldmx-sw`.

`ldmx-sim` is run by using a "steering macro." There are several examples of macro files in the `SimApplication/macros` directory of `ldmx-sw`. Try a few out! Some samples you could try to generate are:
 - 4GeV electrons starting far upstream of target (still hitting the target after being curved by the magnet)
 - 8GeV electrons hitting the center of the ECal (skipping the target)
 - 2GeV muons hitting the ECal or HCal (mimicking muon production)

For the purposes of the rest of these exercises, you should have a single file of ~100 events so that it can be analyzed fairly quickly.

## 2. Analyze a sample using `ldmx-app`

Write your own `Analyzer` that makes some sort of histogram. The default example is the `DummyAnalyzer` in the `Framework` module. You can also generate an analyzer template using the `NewProcessor.py` script in the `utils` directory of the `ldmx-sw-scripts` [repository](https://github.com/LDMX-Software/ldmx-sw-scripts). A more specific exercise is given below.

### Goal: Fill a Histogram with the Transverse Momenta of All Particles

1. Use the `NewProcessory.py` script to generate a new analyzer in your version of `ldmx-sw`.
2. Make sure your new processor can be added to the processing sequence by having it print "Hello World" to the screen for each event. We tell `ldmx-app` what to do by using a python configuration file. There are some examples in `Configuration/python` to help you figure it out.
3. Look at `DummyAnalyzer` to see how to list all of the products in each of your events. Get your analyzer to print out the PDG IDs of all of the simulated particles for each of the events in your sample.
4. Now that you have the collection of simulated particles, have your analyzer fill a histogram of the transverse momentum of each of the simulated particles. The `DummyAnalyzer` also fills a simple histogram, but it does not use the collection of simulated particles.

## 3. Construct a Producer using a pre-defined event object

All of the event objects that can be added to the event bus are in the `Event` module. You've probably already used a few of them while practicing making an analyzer in the previous exercise. Now, you will add your own version of one of these classes to the event bus. Most of the event objects are highly specialized, but a simpler one to use to practice is `HcalVetoResult`.

### Goal: Write your own HCal Veto

0. There is already an implementation of an HCal Veto: `EventProc::HcalVetoProcessor`. Look at it to gain some inspiration.
1. Look through the header and source files for `HcalVetoResult` to make sure you understand the aspects of this class.
2. Generate a new producer template using `NewProcessor.py` and make sure that it can be added to the processing sequence by having it print the number of `HcalHits` in each event.
3. Design your veto. Look at the `DummyProducer` and `HcalVetoProcessor` to find out different ways to add your object to the event bus.
4. Make sure your new object is being stored in the output file by opening it in `root`.
#### Bonus:
5. There is a way to tell `ldmx-app` to skip an event (i.e. not save it in the output file) from within a processor. Can you make your veto actually skip events that would have failed to pass it? Hint: You have to put new code in both your producer's source file *and* your python configuration file.

## 4. Construct a Producer and your own event object

## 5. Draw your new event object in `ldmx-eve`