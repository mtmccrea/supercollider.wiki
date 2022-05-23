
_Notes on other changes or observations not directly related to init sample_

Table of Contents
=================

* [Notes on testing technique](#notes-on-testing-technique)
* [LFUGens](#lfugens)
* [OscUGens](#oscugens)
* [FilterUGens](#filterugens)

* [Misc notes along the way](#Misc-notes-along-the-way)
* [Affected Issues and PRs](#affected-issues-and-prs)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc.go)

### Notes on testing technique

- For Ugens with an input signal:
  - a. use a signal known to be fixed already (Oscillator, DC, etc.)
    - `SinOsc`, `Impulse`, and `DC` can be sensible choices. Consider using all 3...
  - b. use a signal that isn't not random (needs to be the same each time)
  - c. use a signal that can be made to start at value other than `0` (or `1`, depending on the case). For example, changing the initial phase of an oscillator. initial values of `0` can mask init sample bugs if there is multiplication of that sample involved, in which case a "correct" init/first sample of `0` is indistinguishable from an init sample that was erroneously set manually to `0`
  - d. run the input signal at multiple frequencies (if applicable), very low, very high, and something more "common". Some bugs will be more obvious toward the edges of the frequency range.

- Modulate parameters at a rate fast enough to distinguish between a-rate modulation and k-rate modulation

- test all rate combinations of input arguments, even if the UGen doesn't accept them. You can find bugs wherein invalid input rates aren't caught and produce erroneous results.

- Plot the initial response of the UGen, from a few block cycles to several. "ringing" behavior should be observed and reasoned through: is this the expected response of the UGen's algorithm, or a problem introduced by an **incorrect** or **improperly reset** init/first sample or other member vars like `y1`, `y2` (previous samples), `b1` (filter coefficients), etc.

- Strictly speaking, the goal is to fix init sample problems, but other bugs turn up along the way. If fixing them, try to commit those separately, as separate PRs, or if not fixing them, at least file an issue.


# LFUGens
[^top^](#table-of-contents)

- [x] Vibrato
- [x] LFPulse
- [x] LFSaw
- [x] LFPar
- [x] LFCub
- [x] LFTri
- [x] LFGauss 

_OK, already does the right thing_

- [x] VarSaw

_bug fixed, removed from Ctor:_
```supercoller
//	ZOUT0(0) = 0.f; // bad, ignores iphase
```

- [x] SyncSaw
- [x] T2K
- [x] T2A
- [x] Line 

_bug fixed, removed from Ctor:_
```supercoller
} else {
	unit->mLevel = start;
	unit->mSlope = (end - start) / unit->mCounter;
//	unit->mLevel += unit->mSlope; // mtm - REMOVED shouldn't advance here
```
- [ ] Impulse

_Untouched: larger fix done in pending PR_ [#4150](https://github.com/supercollider/supercollider/pull/4150)
- [x] XLine
_bug fixed:_
```supercoller
} else {
	ZOUT0(0) = start;
	unit->mCounter = counter;
	unit->mGrowth = pow(end / start, 1.0 / counter);
//	unit->mLevel = start * unit->mGrowth;
	unit->mLevel = start; // mtm
```
- [x] Cutoff _Struct is there but UGen doesn't exist - card created to potentially remove this_
- [x] LinExp 
Note: repeated code removed from setcalc
- [x] Clip _OK: uses next_ii to init_
- [x] Wrap

_OK bug filed_ [#4261](https://github.com/supercollider/supercollider/issues/4261)
- [x] Fold 
_OK bug filed_ [#4261](https://github.com/supercollider/supercollider/issues/4261)
- [x] Unwrap
- [x] ModDif _OK_
- [x] AmpComp _OK_
- [x] AmpCompA _OK_
- [x] InRect 
_OK, bug filed_ [#4228](https://github.com/supercollider/supercollider/issues/4228)
- [x] InRange 
_OK, bug filed_ [#4228](https://github.com/supercollider/supercollider/issues/4228)
- [x] Trapezoid _does't actually exist_
- [x] A2K _OK_
- [x] EnvGen _should be reviewed? see below_
- [x] IEnvGen _OK, but should be reviewed? see below_
- [x] DC _OK_

**EnvGen**

Corrected, though this is a very complex UGen, and I can't be certain all state variables should be reset - could use another pair of eyes on it. 
In particular `m_stage = ENVGEN_NOT_STARTED` and `m_shape = shape_Hold`

**NOTE** Needs to be reconciled with more recent updates: https://github.com/supercollider/supercollider/commits/develop/server/plugins/LFUGens.cpp
- to do this, DON'T commit these changes, just make all other changes, then once the commit history is
up-to-date, manually re-apply these changes, to retain the previous work done in the above link.

**IEnvGen**

Seems OK based on output. Continue testing?


**Unit Test results**

There were breakages from `TestCoreUGens: test_ugen_generator_equivalences`, but these were confirmed to be from the fact that `OscUGens` has not yet been fixed. (A quick fix of those and tests pass)


# OscUGens 
[^top^](#table-of-contents)

- [x] DegreeToKey

Also corrected back checking of input rate of wrong arg:
line 415/416:
```
//    } else if (INRATE(0) == calc_FullRate) {
    } else if (INRATE(1) == calc_FullRate) { // mtm fix: check index input, not bufnum (bufnum wouldn't be fullRate)
```

- [x] Select _OK_
- [x] TWindex

Ctor functionality rewritten (functionality changes): there was an an erroneous assumption that a trigger will 
always happen on the first sample (thereby always generating an initial random value), because `unit->m_trig = -1.f;`), which isn't the case if first trig input is `<=0`, and because `m_index` is initialized to `0`. So if first trig input is `<=0`, the first output is _always 0_. This change fixes that, achieving both a guaranteed random value on the first sample, and also that it will match the initialization sample.

Also, fix `ak` calc function:  `sum` var was not being reset in the correct scope, causing it to
continually increment and quickly growing larger than `maxSum`, causing
first index of weights to always be output (`0`).

And, both `ak` and `k` calc functions refactored to only aggregate `maxSum` if a trigger occurs—it’s not
needed otherwise.

**NOTE** will need to be reconciled with a more recent change... In particular, be sure the final changes are run with the unit test that was added here:https://github.com/supercollider/supercollider/commit/2b3e0af56f1286db7595dfc732a25a3f32af7a9e#diff-3d26df370674c5b458177347c749df05b6450ba2777ff81197f8b5ab8e40c2b1

- [x] Index _OK_ [note doesn't interp k-rate arg at a-rate](https://github.com/mtmccrea/supercollider/wiki/Notes-on-writing-UGens#k-rate-interpolation)
- [x] IndexL _OK_ note doesn't interp k-rate arg at a-rate
- [x] FoldIndex _OK_ note doesn't interp k-rate arg at a-rate
- [x] WrapIndex _OK_ note doesn't interp k-rate arg at a-rate
- [x] Shaper _FIXED:_ `next_kr` calc function and initializing `mPrevIn` (see "test shaper.scd") and [here](https://github.com/mtmccrea/supercollider/commit/2bf9862ccde8bb97cf3ec0d82c5c0da390ad13a5)
- [x] DetectIndex _FIXED:_ Fix an edge case: uninitialized member var in constructor
- [x] IndexInBetween _OK_
- [x] FSinOsc _FIXED:_ proper calc of init sample: was outputting y(-1) for init sample and setting y(-1) to y(0) and y(-2) to y(-1)
- [x] PsinGrain _FIXED:_  fix init/first sample in ctor
- [x] SinOsc _FIXED:_ call proper calc functions for init sample based on input rates. Reset state for first sample.
- [x] SinOscFB _FIXED:_ reset ctor state
- [x] Osc _FIXED:_ same as SinOsc
- [x] OscN _FIXED:_ same as SinOsc
- [x] COsc _FIXED:_ reset state, improved help examples
- [x] VOsc _FIXED:_ reset state, improved help examples
- [x] Formant _FIXED:_ reset state
- [x] Blip _FIXED:_ reset state
- [x] Saw _FIXED_: reset init state
- [X] Pulse _FIXED_: reset init state, properly set m_phaseoff and m_y1.
**NOTE** this change improves the initial behavior of Pulse, whereas before starting at phase at 0 along with y1 at 0 caused the phase to be misaligned and a nasty "warm up".
The new y1 was arrived at empirically and conforms to another similar "magic number" in Saw, which follows a similar algorithm.
This could use a deeper look to tease out exactly where behavior gets wacky in both cases (e.g. very low freqs and freqs above the duty's nyquist (fs/4)... see commented out frequecies/duty in work file.). After running a number of tests, the new version seems to behave consistently better/less bad than the original.

- [x] Klang _FIXED:_ Previously the init sample was correct, but y1 was set to the same
value as y0, and y2 was set to the value of y1. This update makes y0
independent, properly sets y1 and y2 such that the both the init sample
and the first sample will be equal and in their proper place in time.

- [x] Klank _FIXED:_ reorganize coeff calc func and ctor to get correct init sample

- [x] Run CoreUGens unit test to confirm changes are safe
**Unit Test results**
Once fixes from `LFUGens` were migrated in and quick fixes to `Trig` and `Trig1` (in `TriggerUGens`), tests pass.
There are outstanding failures in Duty, but those are unrelated to any of the UGens in this set of fixes.


# FilterUGens
[^top^](#table-of-contents)

### Ramp
- [x] _OK_

Ramp's init/first sample are OK, but [issue added](https://github.com/mtmccrea/supercollider/projects/2#card-18501426) to personal todo list

### Lag 
- [x] _FIXED_
- `y1` restored to be equal to the first input sample. This runs counter to the general rule of setting assuming silence preceding the first sample, but the `Lag` family of UGens are commonly used for control signals, which cannot be assumed to be bound between [-1,1], so fading in (lagging) from a previous value of 0 is not ideal. 
- As a consequence some a-rate inputs don't have ideal behavior, such as an impulse train being smoothed (first impulse sample is full while proceeding are attenuated/filtered). Future change could set different `y1` values for `kr` and `ar` inputs, but that needs discussion.  
### Lag2  
- [x] _FIXED_, see note in `Lag` above
### Lag3  
- [x] _FIXED_, see note in `Lag` above  
### LagUD  
- [x] _FIXED_, see note in `Lag` above
### Lag2UD  
- [x] _FIXED_, see note in `Lag` above
### Lag3UD  
- [x] _FIXED_, see note in `Lag` above

### VarLag 
- [x] _skipped_
- it's currently overridden by a pseudo ugen

### OnePole 
- [] _FIXED_ with future work

FIXED:
 - Init sample 
 - negative coeff yielded incorrect output in `next_a` calc func
 - `next_1` added
   - for kr output that doesn't test for coeff change and calc a slope, because no slope necessary.
   - There was no dedicated calc func for `kr` output with `ar` `coeff` input. This is a degenerate case, but was "allowed", `next_1` takes care of this. 
   - benchmarked, found to be faster than `next_a` (~10% self-weight in context of Graph_Calc)
     - **FUTURE** Could still do rate checking to warn user (rate mismatch needs to be caught in the lang when SynthDef is built).
 - `next_i` added for audio-rate output with scalar-rate `coeff` input
   - (`next_1` handles the case for control-rate output with scalar-rate `coeff` input

There are spurious notes in the calc funcs about other possible fixes / optimizations, but having benchmarked them, unlikely to be worthwhile—-it seems `y1 = (1.f - std::abs(b1)) * y0 + b1 * y1;` is plenty fast, i.e. factoring out `std::abs` isn't worthwhile.

Sweep response for testing: `"/Users/admin/Desktop/StupidCollider/test/UGEN FIX/OnePole/freq response/sweep_magnitude_response.scd"`

**TODO** ^^ revisit the sweep response and just confirm what the proper target response should be.

### OneZero 
- [x] _FIXED_

Init sample is fixed, but...
**FUTURE** this `OneZero` doens't implement audio-rate modulation of `coef`! Logged to [personal issue](https://github.com/mtmccrea/supercollider/projects/2#card-20373376)

Note from the test file:
```
~t1a.(OneZero, 'ar', case:1, sigin:{SinOsc.ar(11000, pi/4)}, inargs:[ -0.95 ], arcycles: 8, krcycles:8, deltafac:-1, postoutput:false)
~t1a.(OneZero, 'ar', case:2, sigin:{SinOsc.ar(11000, pi/4)}, inargs:[ -0.95 ], arcycles: 8, krcycles:8, deltafac:-1, postoutput:false)
```
This test pair should at least be _similar_ (only difference is ar vs kr modulation)--we'd expect the coefficient signal slewed over the block in the kr argument case. But turns out this UGen doens't implement ar modulation! So they're identical (both KR mod rates).


### Integrator 
- [x] _FIXED_
- init != first sample
- `y1` isn't reset so initial impulse is integrated twice

### Decay 
- [x] _FIXED_
- init != first sample
- `y1` isn't reset so initial impulse is integrated twice

### Decay2 
- [x] _FIXED_
- init != first sample
- `y1` isn't reset so initial impulse is integrated twice

### LeakDC 
- [X] _FIXED_
- x1 was initialized to x0
- x1 and y1 weren't reset

### TwoPole 
- [X] _FIXED_
##### Implementation issues
- should `b1 += b1_slope; b2 += b2_slope;` happen between each `ZOUT(out)` in `next`? Seems like slope may only be incremented once every 3 output samples. And what happens on the last `filterRemain` loop wrt the incrementing slop?
- init != first sample
- corrected the coefficient initialization and member var reset after init sample

### TwoZero 
- [X] _FIXED_
- init != first sample
- corrected the coefficient initialization and member var reset after init sample

### APF 
- [X] _FIXED_
- Fixed resetting of initial state, proper calc of coefficients
- TODO: seemingly no filter effect at `kr`. quick look at the algorithm looks like
the filter algo may simply cancel out the coefficients feeding back because prev
input gets set to prev output, then on the next cycle, these vals are subtracted
creating `b1 * 0`, etc, so no feedback happens.
- APF (audio peaking filter) needs docs.

### LPZ1
- [X] _FIXED_
- calc init sample directly, no need to call `next(1)` and reset `m_x1` if the init sample is straightforward and explicit

### HPZ1
- [X] _FIXED_
- calc init sample directly, no need to call `next(1)` and reset `m_x1` if the init sample is straightforward and explicit

### Slope 
- [x] _FIXED_ 
- calc init sample directly, no need to call `next(1)` and reset `m_x1` if the init sample is straightforward and explicit

### Delay1 
- [x] _FIXED_ 
- fixed init sample: re/set x1 to 0.0, first sample out is 0.f

### Delay2 
- [x] _FIXED_ 
- fixed init sample: re/set x1, x2 to 0.0, first sample out is 0.f

### LPZ2
- [X] _FIXED_
- calc init sample directly

### HPZ2
- [X] _FIXED_
- calc init sample directly

### BPZ2 
- [X] _FIXED_
- calc init sample directly

### BRZ2
- [X] _FIXED_
- calc init sample directly

### Slew
- [X] _FIXED_
- fixed init sample: set proper mLevel (x1)
- NOTE: could add support for ar args, and k2a interp

### RLPF
- [X] _FIXED_
- fixed init sample: reset y1, y2

### RHPF
- [X] _FIXED_
- fixed init sample: reset y1, y2

### LPF 
- [x] _FIXED_
- fixed init sample: reset y1, y2
- *NOTE:* See slope advancement of `a0`, `b1`, an `b2` - Seems like slope may only be incremented once every 3 output samples, but not on the last `filterRemain` loop, so it would never arrive at it's final value for that block period?

### HPF 
- [x] _FIXED_
- fixed init sample: reset y1, y2
- *NOTE:* See slope advancement of `a0`, `b1`, an `b2` - Seems like slope may only be incremented once every 3 output samples, but not on the last `filterRemain` loop, so it would never arrive at it's final value for that block period?

### BPF 
- [x] _FIXED_
- fixed init sample: reset y1, y2
- *NOTE:* See slope advancement of `a0`, `b1`, an `b2` - Seems like slope may only be incremented once every 3 output samples, but not on the last `filterRemain` loop, so it would never arrive at it's final value for that block period?

### BRF 
- [x] _FIXED_
- fixed init sample: reset y1, y2
- *NOTE:* See slope advancement of `a0`, `b1`, an `b2` - Seems like slope may only be incremented once every 3 output samples, but not on the last `filterRemain` loop, so it would never arrive at it's final value for that block period?

### Median   
- [x] _ FIXED_
- Fill initial history buffer with 0.f, not the first sample
  - `unit->m_medianValue[i] = 0.f; // fill with history of silence`
- clip median size to `[1, kMAXMEDIANSIZE]`, not `[0, kMAXMEDIANSIZE]`
  - `0` isn't a valid size and causes undefined behavior
- re-initialize member vars
- *TODO:* Should check the behavior of the UGen with even window sizes, in 
which case the median value should be an average of the 2 center values, which doesn't appear
to be the case right now, including the case when the windowsize=2, which which case, the init
sample will also be different than the currently assigned 0 (or = ZIN(1) when winsize = 1)
- *TODO:* if winsize = 1, should just call a bypass function and send the in to out.
- *TODO:* document Median's behavior more clearly:
Median keeps track of a history of length samples, sorts them, and
outputs the sample value at the center of that sorted history.
length is non-modulatable.
- *TODO:* consider posting a warning if length is outside of [1, 32]

### MidEQ   
- [x] _Fixed_
- restore y1,y2 for init sample.
- initialize coeffs in ctor, as opposed to triggering update in `MidEQ_next`, because the coeffs, `a0` in particular, won't be updated until the second block, but should be accurate for the current sample because: `ZXP(out) = zin + a0 * (y0 - y2);`. As it was, `a0` was initialized to 0, so the first sample out was equal to the first sample in (although it wasn't visible on account of the initialization bug, but it was passed down the initialization chain).
  - **UPDATE** refactor filter coeff calculation to inline function for accurate calculation of first block

### Resonz   
- [x] _Fixed_
- restore y1,y2 for init sample.
- initialize coeffs in ctor, as opposed to triggering update in `_next`, because the coeffs, `a0` in particular, won't be updated until the second block, but should be accurate for the first sample because: `ZXP(out) = a0 * (y0 - y2);`. As it was, `a0` was initialized to 0, so the first sample out (and passed down the initialization chain) was ZERO (although it isn't seen because it's passed over because of the initialization bug, and the second sample is output as if it were the first).

### Ringz   
- [ ] __
### Formlet   
- [ ] __
### FOS 
- [x] _Fixed_

Fixed init sample, reset y1 after init sample is calculated

### SOS 
- [x] _Fixed_

Fixed init sample, reset y1, y2 after init sample is calculated

### Normalizer   
- [ ] __
### Limiter   
- [ ] __
### Compander   
- [ ] __
### Amplitude   
- [ ] __
### DetectSilence   
- [ ] __
### Hilbert   
- [ ] __
### FreqShift   
- [ ] __
### MoogFF   
- [ ] __

# Misc notes along the way

Some UGens were apparently given more attention than others:
See Clip vs. Wrap vs. Fold, as these seemingly have similar internals.

Clip seems to suggest some generalizable approach to many rate combinations
(though not necessarily the cleanest).

Clip also suggests a useful solution to calulating the initialization sample:
for all i-rate args, no internal state vars are advanced (I assume), which
makes this a good candidate to call next_ii(unit, 1) on.
i.e. Require UGen authors to include and all i-rate calc func for this purpose.

# Affected Issues and PRs

**Outstanding issues that are related or would be fixed by this**
- [Initial state of many UGens is not sample accurate. #4127](https://github.com/supercollider/supercollider/issues/4127)
- [server plugins: Some UGens fail to calculate one sample of output at Ctor #2333](https://github.com/supercollider/supercollider/issues/2333)
- [UGens init to unexpected values #2343](https://github.com/supercollider/supercollider/issues/2343)
- [Line, XLine: Incorrect starting value, early arrival, etc. #4279](https://github.com/supercollider/supercollider/issues/4279)
- [Delay2: first output sample is garbage #4229](https://github.com/supercollider/supercollider/issues/4229)
- [Delay1's first output sample is its input, rather than 0 #1313](https://github.com/supercollider/supercollider/issues/1313)
- [Inconsistent initial state of Delay2 #2322](https://github.com/supercollider/supercollider/issues/2322)
- [Integrator init issue #4879](https://github.com/supercollider/supercollider/issues/4879)
- [plugins: Impulse Ctor initial output = 1 for iphase = 0 #2864](https://github.com/supercollider/supercollider/issues/2864)

### Related PRs
- https://github.com/supercollider/supercollider/pull/4971 (PanAz)

### Related discussions
- work is well underway, with some spotty notes and records here:
    - https://github.com/mtmccrea/supercollider/projects/1
    - https://github.com/mtmccrea/supercollider/wiki/Notes-on-Ctor-fixes
- "Decide on a policy for handling breaking changes when fixing UGen bugs" https://github.com/supercollider/supercollider/issues/4976
