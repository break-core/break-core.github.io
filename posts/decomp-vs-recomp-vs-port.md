[*to the index...*](../index.md)

## decomp vs. recomp vs. port

for a few years now, there has been a sort of *illness* amongst the non-tech community. and that illness isn't a mental one. rather, it is the inability to tell the difference between a decomp, a recomp, and a port.

<center>
<img src="../img/decomp-vs-recomp-vs-port/the_reddit_plague.png"></img>
<br>
<i>r/decomps - claims to be a decomp subreddit but allows recomp posts</i>
</center>
<br>

to some folks, they see these terms as the same thing. but i'm actually going to explain why this is NOT the case, and how we can combat the spread of this misinformation for EVERYONE. yes, even the non technical people.

if you want to educate your friend, a person online, or someone else who mis-equates these terms, send them this and they might learn.

## what is a decomp?
a decomp, also known as a decompilation, or a decomp project, or a decompilation project, is a way of taking compiled code, and restoring it back to something *like* the original code before it was compiled.

there are 2 types of decomps currently: **non-matching** and **matching**. let's explain this distinction...

### non-matching decomp
<center>
<img src="../img/decomp-vs-recomp-vs-port/devilution.png"></img>
<br>
<i>devilution, an early non-matching decomp of diablo 1 that is equivalent-ish</i>
</center>
<br>
this means that the code is decompiled, but does not match the original compiled program intentionally. projects that do this have their own reasons, but the main reason could be simplified to:

*"we don't have the tooling to properly decompile the program and have it match the original"*

for example, someone might decompile an iOS game, but they won't be able to match it 1:1, because there's no tooling for objective-c decomp. therefore, it's a non-matching decomp, but tries to replicate the original as close as it can.

### matching decomp
<center>
<img src="../img/decomp-vs-recomp-vs-port/pikmin.png"></img>
<br>
<i>a matching decomp of pikmin 1, one of the first gamecube games to be 100% matched</i>
</center>
<br>
this means that code is decomped and is able to be checked against the original binary to ensure that it matches. this is by far one of the most common forms of decompilation, and is used in hundreds of projects.

this is common, but does not apply for every project. most projects do this because they have the tooling to do so. for example, a GameCube game could be decompiled and checked against the original source. this is because there is:
- tooling to do so (i.e. decomp-toolkit for GameCube)
- a compiler version that matches approximately or exactly what the game used

however, even though it's called a "matching decomp" does not mean that it will be 100% accurate to the original code right away.

## what is a recomp?
<center>
<img src="../img/decomp-vs-recomp-vs-port/zelda64recomp.png"></img>
<br>
<i>a recompilation of majora's mask, one of the first n64 recomps</i>
</center>
<br>
a recomp, otherwise known as a recompilation, is typically defined as a method of taking assembly code from one piece of hardware, and then translating that to another piece of hardware.

this is different from decomp, because decomp implies that you have readable source code in a language like C or C++. recomp, however, is just translating assembly to another flavor, and additionally adding some sort of "layer" to handle hardware specific features like graphics.

there are many reasons why recomps are done, rather than doing a decomp. the main reason I see is that you want a 'quick and dirty' way to play a game on other hardware. however, decomps are also quite time consuming to create. some decompilations take YEARS to complete, whereas a recomp can be achieved in... maybe a few weeks time? in this day and age, recomps are becoming the norm because of AI coding, and i find that to be a bit strange. but ehh, it's whatever.

## what is a port?
<center>
<img src="../img/decomp-vs-recomp-vs-port/dusklight.png"></img>
<br>
<i>dusklight, one of the first ports of a gamecube/wii game (twilight princess) to PC</i>
</center>
<br>
a port, in the sense of decompilation, is taking a decomp project, and porting it's code to a different platform.

now, before you go complaining, "THIS IS LITERALLY WHAT A RECOMP IS, NO?!", there is a difference.

ports imply that you have the full code for the game. recomps mean you only have the assembly and translated it to another form of assembly, which is not having the full game code because that isn't how the game devs wrote it originally (most likely)

this is an IMPORTANT distinction to make. ports are not recomps, and recomps are not ports. they are two separate things each with their own degrees of efforts.

## tl;dr?
if using thinking is outside of your comfort zone, this section is for you:
- decomp = binary machine code -> readable code
- recomp = binary machine code -> other translated machine code
- port = readable code -> code that works on other platforms 

## closing statement
i hope this will educate the older generations, as well as the future generations... or, perhaps, the non-technical generations? i hope this will impact people who are not familiar with tech, and then we can finally cease getting these terms wrong or confused or mixed up in any way.