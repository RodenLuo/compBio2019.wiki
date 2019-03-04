This wiki page is intended to give an auxiliary guide to the compBio2019 course work. One will need to roughly scan the course work PDFs given by instructors at least once and then read this guide. After reading this guide, one may need to read again the course work PDFs several times while doing the homework. Good luck.


## Work on IBEX

First, one needs to know what is IBEX. This is given in the lecture before the hands-on session. I am not going to go too much deep. But the basic idea is that often times the local computer (your laptop) is not powerful enough to perform the scientific computation. One need to use much more powerful machine(s) to do that. In this case, we use ibex. 

Access to ibex, if you are on Mac, open an APP called `terminal`; if you are one Windows, download "[babun](http://babun.github.io/)" and install it and then open it (you can install any other shell application on Windows but I suggest `babun`). Then type the following on the newly opened window. I will use my user name `luod` to demonstrate, you will need to change it accordingly. Check the screenshot below. You will need to type your password (unless you did some magic work called ssh key authentication).

[![Image from Gyazo](https://i.gyazo.com/0697e7f7f1c323ff33e484b337fcd789.png)](https://gyazo.com/0697e7f7f1c323ff33e484b337fcd789)


Once you see the welcome message like me, you are on ibex. Once you are on ibex, you no longer have the mouse or the nice looking graphics like your laptop. Then you need to know how to navigate yourself on ibex (find folders, files, use applications). This has been covered in the lecture before. But here is the [tutorial](http://www.ee.surrey.ac.uk/Teaching/Unix/) I used when I first learned unix/linux. At least you need to go through "Tutorial One" and "Tutorial Two". You at least need to master the following commands (if not covered in the tutorial, you want to google it, when you google a command in linux, follow the word by linux, e.g. Google "pwd linux"):

```
ls
cd
pwd
cp
mv
vi # talk about this in a sec
```

That gives you how to enter into a certain folder. 
Then you need to know how to edit a file on linux. 
That where `vi` comes in handy. You can google "vi tutorial ". 
I found this [one](https://www.openvim.com/) very interesting.  
You can also use `nano` instead of `vi`.

