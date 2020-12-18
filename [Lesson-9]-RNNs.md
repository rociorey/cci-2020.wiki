## Chats and questions from class:

@Rebecca Fiebrink what's a "weight" and a "Neuron" in a NN? thanks

Rebecca Fiebrink
Rebecca Fiebrink
14:32

Hi Constance, this is covered in the Week 7 lecture - ual.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=e32388fe-a22d-4a7d-89e6-ac8600fe2f87&start=undefined

Constance Leterre
Constance Leterre
14:33

I watched them and did not understand the weight

Rebecca Fiebrink
Rebecca Fiebrink
14:33

In a nutshell, a neuron is a simple computational unit that computes a weighted average of its inputs, possibly passing this weighted average through a function called an "activation function" to compute the output. 

14:34
So for instance a very simple neuron might have 1 input (call it "i1") and 2 weights ("w0", the bias, and "w1" the weight that multiplies with i1). 

14:34
If it's got a linear activation function it will output the value w0 + w1 * i1

14:35
Please let me know if you have more questions about any of that

Constance Leterre
Constance Leterre
14:36

ok thanks

14:37
Is the bias the first number/weight in a sequence?

Rebecca Fiebrink
Rebecca Fiebrink
14:38

no, the bias is just a value that we add to the weighted sum, which doesn't multiply against any of the inputs

14:38
By convention we often write it at the beginning of the sequence (i.e., "w0 + w1*i1" rather than "w1*i1 + w0") but the order doesn't matter

14:39
You can think of the bias as "biasing" the neuron towards having higher or lower outputs. For instance, a bias of w0=1000 means that a neuron's ouptut is likely to be higher no matter what its inputs are, and a  bias of w0= -1000 means that a neuron's output is likely to be lower no matter what its inputs are

Dan Woodcock
Dan Woodcock
14:45

Do you have any experience with sampleRNN Rebecca?

Rebecca Fiebrink
Rebecca Fiebrink
14:46

I don't, Dan. My impression is that slightly newer methods (e.g., WaveNet) have superseded sampleRNN in terms of audio quality, but I also wouldn't be surprised if there are still some good use cases for audio-generating RNNs

14:47
(btw WaveNet is a convolutional neural network model)

14:48
In general, RNNs tend to continue to be used when dealing with symbolic music data (e.g., MIDI or other text-like representations saying what note gets played when) rather than generating audio. For instance, a bunch of Magenta tools for generating melodies and rhythms use RNNs.

14:48
Happy to answer any other questions if you've got them

Dan Woodcock
Dan Woodcock
14:48

Thank you! I have also heard of WaveNet, but have been looking into sampleRNN a bit more

14:49
Ah ok gotcha

Rebecca Fiebrink
Rebecca Fiebrink
14:49

Sample RNN is definitely worth playing with if you're looking to get some hands-on experience. 

14:49
If you don't already know dadabots they've done some nice creative stuff with them github.com/Cortexelus/dadabots_sampleRNN

Dan Woodcock
Dan Woodcock
14:50

yes that's where I discovered sampleRNN! 

Rebecca Fiebrink
Rebecca Fiebrink
14:50

But if you want to dig deep into the very current state of the art as of right now, transformers have possibly taken over (see my transformers lecture video next, and openAI jukebox)

14:50
awesome

Dan Woodcock
Dan Woodcock
14:51

also empty sets album 'Blossom' was written using AI techniques but was a few years ago now

14:51
ah that's very useful info, thank you

Rebecca Fiebrink
Rebecca Fiebrink
14:52

wavenet-like techniques are also still being used when faster generation is needed (e.g., Blob Opera - sciencefocus.com/future-technology/blob-opera)

Alex Goodall
Alex Goodall
14:53

is wavegan the same as wavenet?

14:53
or is wavnet a cnn and not a gan?

Rebecca Fiebrink
Rebecca Fiebrink
14:53

No, wavenet is a CNN-like architecture, whereas wavegan using a generative adversarial network (GAN) -- we'll be talking about those in January 🙂

Alex Goodall
Alex Goodall
14:53

gotcha!

Rocio Belen Rey Aloe
Rocio Belen Rey Aloe
15:01

Is there any good documentation or source where we can have a look at all the neural network types at once? just for comparison and understanding them better!

Rebecca Fiebrink
Rebecca Fiebrink
15:02

Probably... let me have  alook

15:04
This one is pretty comprehensive towardsdatascience.com/the-mostly-complete-chart-of-neural-networks-explained-3fb6f2367464 and comes with an explanation in text below

15:04
(though it's missing transformers, since this was made way back in the dark ages of 2017)

Rocio Belen Rey Aloe
Rocio Belen Rey Aloe
15:05

Amazing thank you!

Rebecca Fiebrink
Rebecca Fiebrink
15:05

You're welcome. BTW we're covering almost everything you'd ever encounter in the arts / media / modern text systems. Most of these you will never encounter.

Rocio Belen Rey Aloe
Rocio Belen Rey Aloe
15:06

Are transformers the latest explorations then?

Rebecca Fiebrink
Rebecca Fiebrink
15:06

And it's definitely the case that the most important things to know are more about what a particular type of network is typically good for rather than what its architecture looks like

15:07
Transformers are the latest thing for most text-related tasks (generation, translation, question answering) and some non-text tasks (e.g., musical audio generation)

Rocio Belen Rey Aloe
Rocio Belen Rey Aloe
15:07

ohh I see, makes sense! 🙂

15:07
what would you say is thr best resource to keep up with nn in the arts?

Rebecca Fiebrink
Rebecca Fiebrink
15:09

One other thing that is a bit obscured by this diagram is actually how much these different networks have in common. They're all using mostly the same types of computational units, with very minor variations, and they're using mostly the same types of optimisation algorithms to train them. A lot of the advances in the past decade have been because of (1) people having bigger datasets to train on (2) people having faster computers (esp. w/ GPUs) to train, and (3) not very radical tweaks to the ways the networks are connected and used

15:11
I keep up mainly through (1) twitter (finding both artists and tech people to follow) and (2) academic conferences (especially things like NeurIPS, ICCC, SIGGRAPH, and workshops at those conferences and elsewhere). You can get free access to most conference proceedings through UAL (search from google scholar, possibly needing to sign in at some point with your UAL credentials). A lot of papers in ML get posted on arxiv before peer review, and these tend to be advertised by authors on twitter.

15:13
NeurIPS is the main international ML conference and they just had their workshop on ML for creativity & design last week. LOTS of cool stuff on the website: neurips2020creativity.github.io

Gabrielle Ngoo #2
Gabrielle Ngoo #2
15:13

^very interesting cool 

Rocio Belen Rey Aloe
Rocio Belen Rey Aloe
15:13

Amazing, I'll have a look at those, thank you so much! do you reckon nn would reach a point where they are used by the general public in the everyday? like getting to a point when training is cheap enough and understanding is accessible enough (like what happened to computers themselves)

Rebecca Fiebrink
Rebecca Fiebrink
15:14

I should tell the rest of the class about this site when we're all back for discussion. Please remind me!

15:16
@Rocio Belen Rey Aloe that's an interesting question. I'm not so sure that there's a killer use case for most people to train their own neural nets from scratch, in the sense of collecting their own data, training, debugging, etc. But there are enough uses for people to essentially be training or fine-tuning neural nets that I absolutely believe we'll see many more uses of this, but most applications will probably most of the details from users

15:16
For instance, you may already be using a neural net that fine-tunes itself to you if you're using face recognition in your phone (or your photo album), voice recognition (e.g. for google or alexa or siri), predictive text for SMS, etc.


Rocio Belen Rey Aloe
Rocio Belen Rey Aloe
15:22

That's true, I guess it's already been personalised in a sense, although the everyday person might not be aware of exactly what's happening (I guess that's why documentaries like The social dilemma are appearing). I totally see the benefits for groups of people to learn how to manage these technologies themselves! Although I always wonder how we can make these new technologies reach more of the general public that's usually left behind 

Rebecca Fiebrink
Rebecca Fiebrink
15:24

Yeah I think that's a key question! And there's room for lots of further work to explore other ways that individuals might benefit from ML systems that they train/configure themselves (or for each other, or otherwise outside the remit of large corporations), as well as lots of room to explore new ways of engaging the general public in understanding these technologies and contributing to debates & decision-making about their ethical use

Dan Woodcock
Dan Woodcock
15:29

@Rocio Belen Rey Aloe  I wonder if there is a good NN subreddit..

Karl
Karl
15:30

In relation to ethical concerns - It feels like a double edged sword in some ways. It seems like the solution to concerns of representation is gathering mountains of data so that these models can understand difference and don’t become ablest, racist, sexist by omission however all of this data being in the hands of private capitalist companies feels worrying. 

Rebecca Fiebrink
Rebecca Fiebrink
15:31

Great point, Karl!

Guy Ronen
Guy Ronen
15:32

Yeah I agree @karl, Ramon Amaro has a really interesting take on it - e-flux.com/architecture/becoming-digital/248073/as-if

Rebecca Fiebrink
Rebecca Fiebrink
15:32

Ah I love Ramon's work!

15:33
We should try to get him to give a guest talk at CCI...

Guy Ronen
Guy Ronen
15:33

Oh yes that would be great!!