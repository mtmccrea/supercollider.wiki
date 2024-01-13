Table of Contents
=================

* [Scope](#scope)
    * [Special cases](#special-cases)
* [OscUGens](#oscugens)
* [LFUGens](#lfugens)
* [FilterUGens](#filterugens)
* [TriggerUGens](#triggerugens)
* [Notes on testing technique](#notes-on-testing-technique)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc.go)

# Scope

The current scope includes:

- [OscUGens](#OscUGens)
- [LFUgens](#LFUGens)
- [FilterUGens](#FilterUGens)

Out of the current scope, but some changes will be made:

- [TriggerUGens](#triggerugens)

Contributors wanting to expand the scope can update the list below. 

More about the approach and methodology can be found in these resources:
- [RFC: Fix UGen Initializations](https://github.com/supercollider/rfcs/pull/19)
- [Notes on writing UGens](https://github.com/mtmccrea/supercollider/wiki/Notes-on-writing-UGens)
- [Notes on testing technique (below)](#notes-on-testing-technique)

### Special cases

Some UGens need to be working properly in order to accurately test and correct other UGens. These might be submitted out-of-order to support work on the other UGens


UGen | Reviewed | Submitted | Reference
-- | -- | -- | --
Impulse     | ✓ | ✓ | [#4150](https://github.com/supercollider/supercollider/pull/4150)
Line, XLine | ✓ | ✓ | [#6035](https://github.com/supercollider/supercollider/pull/6035)
SinOsc      | ✓ | ✓ | [#5787](https://github.com/supercollider/supercollider/pull/5787)
LFSaw       | ✓ | ✓ | [#6035](https://github.com/supercollider/supercollider/pull/6035)

[^ back to the top](#table-of-contents)


# OscUGens

UGen | Reviewed | Submitted | Reference
-- | -- | -- | --
DegreeToKey | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
Select | ✓ | na | na 
TWindex | ✓ | na | na 
Index | ✓ | na | na 
IndexL | ✓ | na | na 
FoldIndex | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
WrapIndex | ✓ | na | na 
IndexInBetween | ✓ | na | na 
DetectIndex | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
Shaper | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
FSinOsc | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
PsinGrain | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
SinOsc | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
SinOscFB | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
Osc | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
OscN | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
COsc | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
VOsc | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
VOsc3 | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
Formant | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
Blip | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
Saw | ✓ | ✓ |  [#5787](https://github.com/supercollider/supercollider/pull/5787)
Pulse | ✓ | na | na
Klang | ✓ | ✓ | [#5817](https://github.com/supercollider/supercollider/pull/5817)
Klank | ✓ | ✓ | [#5817](https://github.com/supercollider/supercollider/pull/5817)

[^ back to the top](#table-of-contents)


# LFUGens

UGen | Reviewed | Submitted | Reference
--      | -- | -- | --
Vibrato | ✓ | ✓ | [#6035](https://github.com/supercollider/supercollider/pull/6035)
LFPulse | ✓ | ✓ | [#6035](https://github.com/supercollider/supercollider/pull/6035)
LFSaw   | ✓ | ✓ | [#6035](https://github.com/supercollider/supercollider/pull/6035)
LFCub   | ✓ | ✓ | [#6035](https://github.com/supercollider/supercollider/pull/6035)
LFTri   | ✓ | ✓ | [#6035](https://github.com/supercollider/supercollider/pull/6035)
LFGauss | ✓ | na | na
VarSaw  | ✓ | ✓ | [#6172](https://github.com/supercollider/supercollider/pull/6172)
SyncSaw | ✓ | docs | [#6172](https://github.com/supercollider/supercollider/pull/6172)
T2K     | ✓ | docs | [#6172](https://github.com/supercollider/supercollider/pull/6172)
T2A     | ✓ | ✓ | [#6172](https://github.com/supercollider/supercollider/pull/6172)
Impulse | ✓ | ✓ | [#4150](https://github.com/supercollider/supercollider/pull/4150)
Line    | ✓ | ✓ | [#6035](https://github.com/supercollider/supercollider/pull/6035)
XLine   | ✓ | ✓ | [#6035](https://github.com/supercollider/supercollider/pull/6035)
LinExp  | ✓ | cleanup | [#6172](https://github.com/supercollider/supercollider/pull/6172)
Clip    | ✓ | na | na
Wrap    | ✓ | cleanup | [#6172](https://github.com/supercollider/supercollider/pull/6172)
Fold    | ✓ | na | na
Unwrap  | ✓ | cleanup | [#6172](https://github.com/supercollider/supercollider/pull/6172)
ModDif  | ✓ | na | na
InRect  | ✓ | ✓ | [#6172](https://github.com/supercollider/supercollider/pull/6172)
InRange | ✓ | docs | [#6172](https://github.com/supercollider/supercollider/pull/6172)
Trapezoid | ✓ | cleanup | [#6172](https://github.com/supercollider/supercollider/pull/6172)
A2K     | ✓ | na | na
DC      | ✓ | na | na
EnvGen  | ✓ | ✓ | [#6175](https://github.com/supercollider/supercollider/pull/6175) 
IEnvGen | ✓ | ✓ | [#6187](https://github.com/supercollider/supercollider/pull/6187)
AmpComp | ✓ | ✓ | [#6172](https://github.com/supercollider/supercollider/pull/6172)
AmpCompA | ✓ | docs | [#6172](https://github.com/supercollider/supercollider/pull/6172)
Cutoff  | ✓ | cleanup | [#6172](https://github.com/supercollider/supercollider/pull/6172)

[^ back to the top](#table-of-contents)


# FilterUGens

UGen | Reviewed | Submitted | Reference
-- | -- | -- | --
Ramp | ✓ |   |  
Lag | ✓ |   |  
Lag2 | ✓ |   |  
Lag3 | ✓ |   |  
LagUD | ✓ |   |  
Lag2UD | ✓ |   |  
Lag3UD | ✓ |   |  
VarLag | ✓ |   |  
OnePole | ✓ |   |  
OneZero | ✓ |   |  
TwoPole | ✓ |   |  
TwoZero | ✓ |   |  
Integrator | ✓ | ✓ | [#5352](https://github.com/supercollider/supercollider/pull/5352)
Decay | ✓ | ✓ | [#6194](https://github.com/supercollider/supercollider/pull/6194)
Decay2 | ✓ | ✓ | [#6194](https://github.com/supercollider/supercollider/pull/6194)
LeakDC | ✓ |   |  
APF | ✓ |   |  
LPZ1 | ✓ |   |  
HPZ1 | ✓ |   |  
Slope | ✓ |   |  
Delay1 | ✓ | ✓ | [#6110](https://github.com/supercollider/supercollider/pull/6110)
Delay2 | ✓ | ✓ | [#6110](https://github.com/supercollider/supercollider/pull/6110)
LPZ2 | ✓ |   |  
HPZ2 |   |   |  
BPZ2 |   |   |  
BRZ2 |   |   |  
Slew | ✓ |   |  
RLPF | ✓ |   |  
RHPF | ✓ |   |  
LPF | ✓ |   |  
HPF | ✓ |   |  
BPF | ✓ |   |  
BRF |   |   |  
Median | ✓ |   |  
MidEQ | ✓ |   |  
Resonz |   |   |  
Ringz |   |   |  
Formlet |   |   |  
FOS | ✓ |   |  
SOS | ✓ |   |  
Normalizer |   |   |  
Limiter |   |   |  
Compander |   |   |  
Amplitude |   |   |  
DetectSilence |   |   |  
Hilbert |   |   |  
FreqShift |   |   |  
MoogFF |   |   |  

[^ back to the top](#table-of-contents)


# TriggerUGens
**Note** `TriggerUGens` aren't currently in the scope of work for the initialization bug fixes. 
But some may be fixed in the course of addressing the above UGens, so those will be noted here.
UGen | Reviewed | Submitted | Reference
--        | -- | -- | --
Poll      | ✓ | ✓ | [#5965](https://github.com/supercollider/supercollider/pull/5965)
FreeSelf  | ✓ | ✓ | [#5914](https://github.com/supercollider/supercollider/pull/5914)
PauseSelf | ✓ | ✓ | [#5914](https://github.com/supercollider/supercollider/pull/5914)
Trig      | ✓ | ✓ | [#6035](https://github.com/supercollider/supercollider/pull/6035)
Trig1     | ✓ | ✓ | [#6035](https://github.com/supercollider/supercollider/pull/6035)


[^ back to the top](#table-of-contents)


# Notes on testing technique

- For UGens with an input signal:
  - a. Use a signal known to be fixed already (Oscillator, DC, etc.).
    - `SinOsc`, `Impulse`, and `DC` can be sensible choices. Consider using all three.
  - b. Use a signal that is not random (needs to be repeatable).
  - c. Use a signal that can be made to start at value other than `0` (or `1`, depending on the case). For example, changing the initial phase of an oscillator. Initial values of `0` can mask init sample bugs if there is multiplication of that sample involved, in which case a "correct" init/first sample of `0` is indistinguishable from an init sample that was erroneously set manually to `0`.
  - d. Run the input signal at multiple frequencies, if applicable; very low, very high, and something more "common". Some bugs will be more obvious toward the edges of the frequency range.

- Modulate parameters at a rate fast enough to distinguish between a-rate modulation and k-rate modulation.

- Test all rate combinations of input arguments, even if the UGen doesn't accept them. You can find bugs where invalid input rates aren't caught and produce erroneous results.

- Plot the initial response of the UGen, from a few block cycles to several. 
  - "Ringing" behavior should be observed and reasoned through: is this the expected response of the UGen's algorithm, or a problem introduced by an incorrect or improperly reset init/first sample or other member vars like `y1`, `y2` (previous samples), `b1` (filter coefficients), etc.

- Strictly speaking, the goal is to fix init sample problems, but other bugs turn up along the way. If fixing them, try to commit those separately, as separate PRs, or if not fixing them, at least file an Issue.

[^ back to the top](#table-of-contents)