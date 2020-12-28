## Extracts from lesson 9 chat:
***

### What's a "weight" and a "Neuron" in a NN?


**Rebecca Fiebrink:**
In a nutshell, a neuron is a simple computational unit that computes a weighted average of its inputs, possibly passing this weighted average through a function called an "activation function" to compute the output. 
So for instance a very simple neuron might have 1 input (call it "i1") and 2 weights ("w0", the bias, and "w1" the weight that multiplies with i1).
If it's got a linear activation function it will output the value w0 + w1 * i1


**Student:**
Is the bias the first number/weight in a sequence?

**Rebecca Fiebrink:**
no, the bias is just a value that we add to the weighted sum, which doesn't multiply against any of the inputs
By convention we often write it at the beginning of the sequence (i.e., "w0 + w1*i1" rather than "w1*i1 + w0") but the order doesn't matter
You can think of the bias as "biasing" the neuron towards having higher or lower outputs. For instance, a bias of w0=1000 means that a neuron's ouptut is likely to be higher no matter what its inputs are, and a  bias of w0= -1000 means that a neuron's output is likely to be lower no matter what its inputs are


***

### Sample RNN?
**Student:**
Do you have any experience with sample RNN Rebecca?

**Rebecca Fiebrink:**
I don't. My impression is that slightly newer methods (e.g., WaveNet) have superseded sampleRNN in terms of audio quality, but I also wouldn't be surprised if there are still some good use cases for audio-generating RNNs
(btw WaveNet is a convolutional neural network model)
In general, RNNs tend to continue to be used when dealing with symbolic music data (e.g., MIDI or other text-like representations saying what note gets played when) rather than generating audio. For instance, a bunch of Magenta tools for generating melodies and rhythms use RNNs.

**Student:**
Thank you! I have also heard of WaveNet, but have been looking into sampleRNN a bit more

**Rebecca Fiebrink:**
Sample RNN is definitely worth playing with if you're looking to get some hands-on experience. 
If you don't already know dadabots they've done some nice creative stuff with them github.com/Cortexelus/dadabots_sampleRNN
But if you want to dig deep into the very current state of the art as of right now, transformers have possibly taken over (see my transformers lecture video next, and openAI jukebox)
wavenet-like techniques are also still being used when faster generation is needed (e.g., Blob Opera - sciencefocus.com/future-technology/blob-opera)

***


### Wavegan & wavenet
**Student:**
is wavegan the same as wavenet? or is wavnet a cnn and not a gan?

**Rebecca Fiebrink:**
No, wavenet is a CNN-like architecture, whereas wavegan using a generative adversarial network (GAN) -- we'll be talking about those in January 🙂

***

### Neural network types

**Student:**
Is there any good documentation or source where we can have a look at all the neural network types at once? just for comparison and understanding them better!

**Rebecca Fiebrink:**
This one is pretty comprehensive towardsdatascience.com/the-mostly-complete-chart-of-neural-networks-explained-3fb6f2367464 and comes with an explanation in text below
(though it's missing transformers, since this was made way back in the dark ages of 2017)
BTW we're covering almost everything you'd ever encounter in the arts / media / modern text systems. Most of these you will never encounter.
And it's definitely the case that the most important things to know are more about what a particular type of network is typically good for rather than what its architecture looks like

***

### Transformers

**Student:**
Are transformers the latest explorations then?

Rebecca Fiebrink:
Transformers are the latest thing for most text-related tasks (generation, translation, question answering) and some non-text tasks (e.g., musical audio generation)
One other thing that is a bit obscured by this diagram is actually how much these different networks have in common. They're all using mostly the same types of computational units, with very minor variations, and they're using mostly the same types of optimisation algorithms to train them. A lot of the advances in the past decade have been because of (1) people having bigger datasets to train on (2) people having faster computers (esp. w/ GPUs) to train, and (3) not very radical tweaks to the ways the networks are connected and used


***

### AI in the arts resources

**Student:**
What would you say is the best resource to keep up with nn in the arts?

**Rebecca Fiebrink:**
I keep up mainly through (1) twitter (finding both artists and tech people to follow) and (2) academic conferences (especially things like NeurIPS, ICCC, SIGGRAPH, and workshops at those conferences and elsewhere). You can get free access to most conference proceedings through UAL (search from google scholar, possibly needing to sign in at some point with your UAL credentials). A lot of papers in ML get posted on arxiv before peer review, and these tend to be advertised by authors on twitter.

NeurIPS is the main international ML conference and they just had their workshop on ML for creativity & design last week. LOTS of cool stuff on the website: neurips2020creativity.github.io

***

### NN and general public

**Student:**
do you reckon nn would reach a point where they are used by the general public in the everyday? like getting to a point when training is cheap enough and understanding is accessible enough (like what happened to computers themselves)

**Rebecca Fiebrink:**
that's an interesting question. I'm not so sure that there's a killer use case for most people to train their own neural nets from scratch, in the sense of collecting their own data, training, debugging, etc. But there are enough uses for people to essentially be training or fine-tuning neural nets that I absolutely believe we'll see many more uses of this, but most applications will probably most of the details from users
For instance, you may already be using a neural net that fine-tunes itself to you if you're using face recognition in your phone (or your photo album), voice recognition (e.g. for google or alexa or siri), predictive text for SMS, etc.

**Student:**
That's true, I guess it's already been personalised in a sense, although the everyday person might not be aware of exactly what's happening (I guess that's why documentaries like The social dilemma are appearing). I totally see the benefits for groups of people to learn how to manage these technologies themselves! Although I always wonder how we can make these new technologies reach more of the general public that's usually left behind 

**Rebecca Fiebrink:**
Yeah I think that's a key question! And there's room for lots of further work to explore other ways that individuals might benefit from ML systems that they train/configure themselves (or for each other, or otherwise outside the remit of large corporations), as well as lots of room to explore new ways of engaging the general public in understanding these technologies and contributing to debates & decision-making about their ethical use


***

### Ethical concerns

**Student:**
In relation to ethical concerns - It feels like a double edged sword in some ways. It seems like the solution to concerns of representation is gathering mountains of data so that these models can understand difference and don’t become ablest, racist, sexist by omission however all of this data being in the hands of private capitalist companies feels worrying. 

**Student:**
Yeah I agree, Ramon Amaro has a really interesting take on it - e-flux.com/architecture/becoming-digital/248073/as-if
