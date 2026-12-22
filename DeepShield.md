[← Back to Samarth’s profile](https://github.com/Samarth1542005)

# DeepShield · What gave the fake away?

![DeepShield poster with a split face and audio waveform](./assets/deepshield.svg)

Our team placed **6th among 400+ teams at IgnitionVerse**. The question we wanted to answer was simple. If a detector flags a clip, where should you look first?

### Freeze the frame

Look at the edge of the face, especially where it meets the background. We checked facial landmarks, skin texture and blend boundaries, plus clues in frequency patterns and compression. We paired those checks with two fine-tuned vision models, ViT and SigLIP.

### Close your eyes

A real video can carry a synthetic voice. We used a separate wav2vec 2.0 model to check the audio track, so a convincing face couldn’t settle the whole question.

### Ask for the evidence

We used Llama to put the findings into plain language. One thing I’d test next is how often an ordinary clip gets flagged after a few rounds of compression. That would help separate the effects of sharing a file from the signs of manipulation.

[Explore the other projects ↗](https://samarthraut.netlify.app/#work)
