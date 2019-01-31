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

(review SC book Ch. 25)

Intuitively it seems interpolating most all k-rate inputs is desirable—that means the audio output will be more "accurate". If inputs are "stepped" every control period, that means to some degree the audio output will be stepped, introducing sidebands, noise, etc. The degree to which this is acceptable seems to be up to the author, though it would be good to keep an eye out for specs in other languages/plugins, etc...

### An example:
`Index` outputs the value of an array based on in `index` argument.
There's no interpolation of the k-rate `in` argument. Here's part of the calculation function in `Line` used for a k-rate `in` argument (`Line_next_k`):
```
        // ...
	int32 index = (int32)ZIN0(1);

	index = sc_clip(index, 0, maxindex);
	float val = table[index];            // output value calculated only once, before the sample loop
	LOOP1(inNumSamples,
		ZXP(out) = val;              // same value written out to every frame in the block
	);
```
Now an example of the output:
```supercollider
(
s.waitForBoot({ // ar out, kr arg
	{
		var vals = [ 10.0, 20.0, 30.0, 40.0 ];
		Index.ar(
			LocalBuf.newFrom(vals),
			Line.kr(
				0,            // start 
				vals.size-1,  // end
				(2  * s.options.blockSize / s.sampleRate) // to the end by block 3
			),
		)
	}.loadToFloatArray(
		(64*4 / s.sampleRate),     // store 4 blocks of output
		action: { |arr| a  = arr }
	);
})
)

a[64..68] // beginning of block 2
// -> FloatArray[ 20.0, 20.0, 20.0, 20.0, 20.0 ]

a[126..130] // end of block 2 into beginning of block 3
// -> FloatArray[ 20.0, 20.0, 40.0, 40.0, 40.0 ]
```
Because the `in` argument (the index into the array) isn't interpolated over the block, the output jumps from `20.0` on block 2, to `40.0` on block 3. The more accurate result would have been at some point midway through block two, the output would have crossed to `30.0`, then to `40.0`. 
The advantage of not interpolating is that you save operations by not incrementing the index by a slope value and looking up that value in `table` on every frame. Interpolating the index argument increases accuracy, but the cost of that accuracy gain may make the savings of k-rate input negligible compared to simply an audio-rate input. It seems the author judged that if you want this level of accuracy, you should provide an audio-rate input signal to the `in` argument.

On the other hand, one might argue that if the output is audio-rate, it's best to make the UGen as accurate as possible, even when provided k-rate inputs. I.e. always interpolate relevant k-rate inputs. (I tend toward this line of thiking.) After all, if the musician want's the savings of control rates, the UGen could simply be run at k-rate and leave it up to downstream UGens to take advantage of that efficiency gain (or not). This method serves the approach of "upsampling" control signals only at the last possible stage when actual audio output is generated. (Currently `Index.ar` run with a k-rate `in` is equivalent to `K2A.ar(Index.kr)`.)

So without guidance from a spec for UGens, it's up to the author to decide how to handle input/output rate mismatches. 