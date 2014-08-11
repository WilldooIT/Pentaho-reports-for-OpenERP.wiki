In version 5 of the Java report server, there is an issue with using fixed position in order to have a footer remain at the bottom of the screen when using groups. There is a method of achieving the same affect via a different technique.


The way to do it is to wrap your content in a band that is also within another bad. See the following diagram:


![diagram](http://i.imgur.com/Ymca65w.png)


In the group footer, add a band (the outer band) and set the following proberties as follows:
* Height: 500px+
* Invisible-consumes-space: False
* Dynamic Height: False
* Layout: Row

Inside of the outer band, add another band (the inner band), and set the following properties:
* Dynamic-height: False
* v-align-in-band: Bottom

On the page itself, set the following properties:
* pagebreak-after: true
* avoid-pagebreak: True


You should now find that when you render your report, it will have the desired effect.

