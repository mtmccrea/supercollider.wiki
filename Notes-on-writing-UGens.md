# General pattern
## The basics
The most basic pattern for the sample-generating loop looks like:

~ begin the sample loop iteration
1. read in the state of the UGen
2. calculate and write out the current output value
3. advance the UGen state based on the new inputs to prepare for next sample iteration

~ end sample loop iteration

But there are conceptual considerations regarding when in the sample calculation loop the inputs to the UGen are used.
 
## How inputs affect the state: this output frame or the next?
The most obvious input to a UGen which would affect the current frame's output is audio signal input. The audio signal sample is read in, the state of the UGen is imparted on this input, and it is written out in the current frame.
A trigger is another example: A trigger input likely impacts the current frame's output. For example, `Phasor`'s first argument is `trig`, which is a trigger that resets the phasor to it's start position. So despite the phase increment calculated for this frame's output sample on the _previous_ frame, the trigger input overrides this state, resets the phasor and causes the output sample to be the value of the `startPos` input. After this output is determined, but still in this sample iteration, the phase is incremented to ready the state of the UGen for the next output frame.

However, when an input is something like `freq`, a new state for this input won't "take effect" until the next frame. This is because `freq` affects the _rate of change_ of the `phase` pointer value. So the current output sample will be a result of the `UGen`s state on the previous sample period (i.e. phase was advanced based on the previous frame's `freq`). The new frequency input will now be used to calculate how much the phase advances to determine the _next_ sample. (Frequency, being a rate of change, needs time to accumulate to mean anything.)

## In-place operation
Based on the description above, it might seem like there are many cases where the order of operations in a `UGen` would be:
1. Read the state of the UGen, as set on the previous frame, storing the state in local variables.
2. Write the sample output based on the current state.
2. Read the inputs.
3. Use the inputs to calculate the new state.
4. Save the state for the next frame.

But the input buffer and output buffer actually share space in memory. So in fact if you write the outputs first, you would be overwriting the inputs, and when you then read the input, you'd be reading in the value you just wrote to the output. This allows for efficient _in-place operation_ in the UGen graph inside SynthDef as each UGen passes its output on the input of the next, and so on. For this reason, you need read the inputs before writing the outputs. This likely requires storing inputs into variables local to the sample loop. So the order actually looks something like this:

1. Read the "current" state of the UGen, as calculated in the previous frame, storing the state in local variables.
2. Read the inputs, storing the state in local variables.
3. Process any inputs that impact the output of the current frame (e.g. did a trigger occur on input 3? yes? set the output to the reset position and reset the phase pointer).

(after this point the order is less important)
4. Write out the output sample(s) of the current frame based on the state that was read in and any inputs that affect the current output.
5. Advance the UGen's state for the next frame, based on new inputs (e.g. phase pointer advances based on the frequency).

**4.** and **5.** above could be safely swapped, it just depends on what makes most intuitive sense for your UGen. 
The thing to understand about this is that the current output sample is a combination of the state of the previous frame, and some (but maybe not all or any) of the inputs.

# k-rate interpolation
SC doesn't seem to have a spec on when to interpolate k-rate inputs if the output is audio-rate. 

Intuitively it seems interpolating most all k-rate inputs is desirable—that means the audio output will be more "accurate". If inputs are "stepped" every control period, that means to some degree the audio output will be stepped, introducing sidebands, noise, etc. The degree to which this is acceptable seems to be up to the author, though it would be good to keep an eye out for specs in other languages/plugins, etc...

### An example:
`Index` outputs the value of an array based on in `index` argument:
```supercollider

(
s.waitForBoot({ // ar out, kr arg
	{
		var vals = [ 10.0, 20.0, 30.0, 40.0 ];
		Index.ar(
			LocalBuf.newFrom(vals),
			Line.kr(0, vals.size-1, (1  * s.options.blockSize / s.sampleRate)), // to the end on block 2
		)
	}.loadToFloatArray((64*6 / s.sampleRate), action: {|arr| a  = arr});
})
)

a[64..68] // beginning of block 2
// -> FloatArray[ 20.0, 20.0, 20.0, 20.0, 20.0 ]

a[126..130] // end of block 2 into beginning of block 3
// -> FloatArray[ 20.0, 20.0, 40.0, 40.0, 40.0 ]
```
There's no interpolation of the k-rate `in` argument:
(from `Line_next_k`)
```
	int32 index = (int32)ZIN0(1);

	index = sc_clip(index, 0, maxindex);
	float val = table[index];
	printf("[Index_next_k] \t%f\n", val); //mtm
	LOOP1(inNumSamples,
		ZXP(out) = val;
	);
```
The `in` argument (the index into the array), so the output for the entire first block of 64 samples is `10.0`, the first value in the array, despite the fact that over
