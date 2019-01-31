# General pattern
## The very basics
1. write out a current value a value out
2. increment variables based on updated state to prepare for next sample out
3. end sample loop

But there are conceptual considerations regarding when in the sample calculation loop the inputs to the UGen are used.
 
## How inputs affect the state: this output frame or the next?
A trigger input for example, should probably impact the current sample's output. For example, `Phasor`'s first argument is `trig`, which is a trigger that resets the phasor to it's start position. In other words, despite the phase increment calculated for this frame's output sample on the _previous_ frame, the trigger input overrides this state, and causes the output to be the value of `startPos` and resets the phasor. After this output is set, but still in this calculation cycle, the phase is incremented to ready the state for the next output frame.

However, when an input is something like `freq`, a new state for this input won't "take effect" until the next frame. This is because `freq` affects the _rate of change_ of the `phase` pointer value. So in this case, the current output sample will be a result of the `UGen`s state on the previous sample period (i.e. phase was advanced based on the previous frame's `freq`). In this way, the new frequency will actually impact the outcome of the _next_ sample (frequency, being a rate of change, needs time to accumulate to mean anything).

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

