# Notes + clarifications from Unit 3 lectures

## Lecture 1 (22.10.20)

### Introduction to JavaScript + clarification about how websites are designed/folder structure
In this lecture we were introduced to the programming language [JavaScript](https://en.wikipedia.org/wiki/JavaScript). JavaScript along with other languages ([HTML](https://en.wikipedia.org/wiki/HTML) and [CSS](https://en.wikipedia.org/wiki/CSS)), make what we see in the Web. With HTML you can get some basics, like writing a sentence. With CSS you style/give further characteristics to what you created in HTML. So, in case of text, in CSS you can select what typeface, what colour etc the text you wrote is. JavaScript is the one that allows you to make things interactive. For example, when you click on a button and something happens.

When someone designs a website, it usually starts being just a folder in their computer. [The basic folder structure](https://openlab.bmcc.cuny.edu/mmp-240-fall-19-stein/2019/09/05/basic-website-folder-file-structure/) usually contains a file for HTML, which is usually called index.html but could be called whateveryouwant.html, a CSS file which is usually called style.css and the JavaScript file which usually is script.js. The files in this folder is what you're seeing usually in the left when in Glitch, P5.js etc projects. Many times you'll see a lot more files than the ones mentioned above, this is just a way of organising more complex code in different files. In the basic folder there's often a [README.md](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/about-readmes) file which is just some text to explain what the code does and sometimes who owns the credit to it etc, it's good practice to include a README.md file but not strictly necessary. 


![](https://github.com/rociorey/cci-2020/blob/main/Screenshot%202020-10-22%20at%2018.46.00.png) ![](https://github.com/rociorey/cci-2020/blob/main/p5js_folderstructure.png)


What our tutor Indira was showing us today on the screen was the README.md pages of different projects in Glitch. These projects were meant to teach some code, hence why they took advantage of the text capability in the READ.ME file and used it to explain how to use and create the specific code they were trying to teach. 


### Glitch
[Glitch](https://glitch.com/about) is a platform that allows you to code web applications online using JavaScript. The projects we were going through today in class were in Glitch, and they were just example ones to explain bits of code.



### Node.js + clarifications on servers, clients...
The next thing we were taught was [Node.js](https://en.wikipedia.org/wiki/Node.js). It's a JavaScript library for creating web servers. To understand it better it's useful to know what a library and a server are. 
A [library](https://en.wikipedia.org/wiki/Library_(computing)) is a set of code that's been previously written so you don't have to. You can make use of it in your own code as it was written to be used by others ([+ explanation here](https://www.quora.com/What-does-library-mean-in-the-case-of-programming-languages)). A [server](https://en.wikipedia.org/wiki/Server_(computing))is a computer or system that provides resources, data, services, or programs to other computers. [This video](https://www.youtube.com/watch?v=7_LPdttKXPc) was very useful to understand what a server, client etc are. 
So when you include the Node.js library in your code, you are creating a web server. Node.js uses both codes for the front end and the backend. To understand those concepts better, [this video](https://www.youtube.com/watch?v=n_gODKYn9dM) is pretty useful! So basically you have different parts of code that interact with each other. [In the example Indira showed us](https://glitch.com/edit/#!/start-nodeapp?path=README.md%3A1%3A0) there are some front end code (files in the public category like script.js) and backend ones (like server.js and package.json). What we learnt today in class is what bits of code we need to make these different files communicate between themselves and the server.

### Websocket + clarifications on protocols
The last thing we learnt in class was an introduction to [Websocket](https://en.wikipedia.org/wiki/WebSocket). It's a [protocol](https://www.youtube.com/watch?v=0U31-O4oEPc) that allows you to create a two way interactive communication between the server and a client, but all the other clients connected to that URL can also receive information without having to do anything else. [This video](https://www.youtube.com/watch?v=vQjiN8Qgs3c) was quite handy to understand it properly. 



### Homework for next week
> * Go through the projects in Glitch that explained to use the code for JavaScript, Node.js and Websocket and remix (change, tweak) some of the code to get how it works
> * [Download](https://www.arduino.cc/en/Main/Software) the Arduino software that we'll be using to create projects in physical computing. Arduino is a platform that allows you to create electronics projects. 
> * Install the library Node.js in your computer in order to use it in your own projects
> * Download [visual studio code](https://visualstudio.microsoft.com/free-developer-offers/) to start coding in a development environment




