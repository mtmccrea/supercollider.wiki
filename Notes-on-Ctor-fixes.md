
_Notes on other changes or observations not directly related to init sample_

## LFUGens

**LinExp**

repeated code removed from setcalc

**VarSaw**
```supercoller
(bug fix) removed from Ctor:
//	ZOUT0(0) = 0.f; // bad, ignores iphase
```

**Line**

removed from Ctor:
```supercoller
} else {
	unit->mLevel = start;
	unit->mSlope = (end - start) / unit->mCounter;
//	unit->mLevel += unit->mSlope; // mtm - REMOVED shouldn't advance here
```

**XLine**
```supercoller
} else {
	ZOUT0(0) = start;
	unit->mCounter = counter;
	unit->mGrowth = pow(end / start, 1.0 / counter);
//	unit->mLevel = start * unit->mGrowth;
	unit->mLevel = start; // mtm
```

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

- [ ] Select
- [ ] TWindex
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