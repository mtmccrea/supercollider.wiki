
_Notes on other changes or observations not directly related to init sample_

## LFUGens

- [x] Vibrato
- [x] LFPulse
- [x] LFSaw
- [x] LFPar
- [x] LFCub
- [x] LFTri
- [x] LFGauss 

_OK, already does the right thing :)_
- [x] VarSaw

_bug fix, removed from Ctor:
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

_OK but filed_ [#4261](https://github.com/supercollider/supercollider/issues/4261)
- [x] Fold 
_OK but filed_ [#4261](https://github.com/supercollider/supercollider/issues/4261)
- [x] Unwrap
- [x] ModDif _OK_
- [x] AmpComp _OK_
- [x] AmpCompA _OK_
- [x] InRect 
_OK, but filed_ [#4228](https://github.com/supercollider/supercollider/issues/4228)
- [x] InRange 
_OK, but filed_ [#4228](https://github.com/supercollider/supercollider/issues/4228)
- [x] Trapezoid _does't actually exist_
- [x] A2K _OK_
- [x] EnvGen _should be reviewed? see below_
- [x] IEnvGen _OK, but should be reviewed? see below_
- [x] DC _OK_

**Unit Test results**

There were breakages from `TestCoreUGens: test_ugen_generator_equivalences`, but these were confirmed to be from the fact that `OscUGens` has not yet been fixed. (A quick fix of those shows the breakage is remedied)

**EnvGen**

Corrected, though this is a very complex UGen, and I can't be certain all state variables should be reset - could use another pair of eyes on it. 
In particular `m_stage = ENVGEN_NOT_STARTED` and `m_shape = shape_Hold`

**IEnvGen**

Seems OK based on output. Continue testing?


## OscUGens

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
```supercollider
void TWindex_Ctor(TWindex *unit)
{
	if (INRATE(0) == calc_FullRate) {
		SETCALC(TWindex_next_ak); // todo : ar
	} else {
		SETCALC(TWindex_next_k);
	}
	
	// Generate a random value here for the initialization sample
	// and to manage the trigger state of the first output frame
	int maxindex = unit->mNumInputs;
	int32 index = maxindex;
	float sum = 0.f;
	float maxSum = 0.f;
	float normalize = ZIN0(1);
	
	if(normalize == 1) {
		for (int32 k=2; k<maxindex; ++k) { maxSum += ZIN0(k); }
	} else {
		maxSum = 1.f;
	}
	RGen& rgen = *unit->mParent->mRGen;
	float max = maxSum * rgen.frand();
	
	for (int32 k=2; k<maxindex; ++k) {
		sum += ZIN0(k);
		if(sum >= max) {
			index = k - 2;
			break;
		}
	}
	
	printf("[TWindex] init sample %d:\n", index);
	OUT0(0) = index;
	
	// ensure a first-sample trigger doesn't cause another rand val,
	// so initialization sample will equal first output sample
	// (from user's perspective, the first sample is random either way)
	unit->m_trig = 1.f;
	unit->m_prevIndex = index;

//	unit->m_prevIndex = 0; // mtm
//	unit->m_trig = -1.f;   // mtm: make it trigger the first time << mtm: this won't ensure it triggers the first time, if input <= 0
//	TWindex_next_k(unit, 1); // don't call this
	printf("[TWindex] first sample:\n\t");
}

```
- [ ] Index
- [ ] IndexL
- [ ] FoldIndex
- [ ] WrapIndex
- [ ] Shaper
- [ ] DetectIndex
- [ ] IndexInBetween
- [ ] FSinOsc
- [ ] PsinGrain
- [ ] SinOsc
- [ ] Osc
- [ ] OscN
- [ ] COsc
- [ ] VOsc
- [ ] Formant
- [ ] Blip
- [ ] Saw
- [ ] Pulse
- [ ] Klang
- [ ] Klank

- [ ] Run CoreUGens unit test to confirm changes are safe