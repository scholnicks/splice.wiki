<div class="row text-center">

<div class="col">The set lists are stored in a simple textual fashion. Here are a few code samples:</div>

</div>

<div class="row">

The Black Crowes - Milwaukee, WI - 5/18/91  
1 CD  
_  
Twice As Hard/ Thick 'n' Thin/ You're Wrong/ Stare It Cold/ Seeing Things/ Sister Luck/ Hard to Handle/ Thorn in My Pride/ Shake Em On Down/ Get Back-> Walk With Jesus/ She Talks to Angels/ Dreams/Boomer's Story/ Jealous Again  

#  
Bruce Hornsby - Pittsburgh, PA 5/17/96  
2 CDs  
_  
The Way It Is/Spider Fingers/Rainbow's Cadillac ->Franklin's Tower tease -> Amen/Stranded on Easy Street/China Doll/Fields of Gray/Under the Boardwalk/ Loser tease ->Scarlet Begonias/Big Rumble/Every Little Kiss/Changes/Western Skyline->That Would Be Something->When I Paint My Masterpiece/White Wheeled Limousine ->Mr. Peace/Walk in the Sun/Carry the Water  

#  
Dave Matthews Band - Pittsburgh, PA 6/15/96  
2 CDs  
Star Lake Amphitheater  
2nd Row: CSB-mics -> Sony D7  
_  
Best Of What's Around/Recently/Two Step/Crash/Tripping Billies/#41/Say Goodbye/Drive In, Drive Out/Cry Freedom/True Reflections/Jimi Thing/Too Much/ All Along the Watchtower/Satellite/Ants Marching

</div>

<section class="container">

## Tape Labels

The setlist can be just a list of songs with song separators; you do not need to specify the end of the sides. When no end of side delimiters are present splice will automatically calculate the end of sides by putting an equal number of songs on each side. Splice just needs to know the end of each side specified. It does NOT matter if it is the end of side A of the first tape or side B of the second tape. Splice figures out what the tape number is and which side on the fly.

</section>

<section class="container">

## CD Labels

CD labels are treated differently than tape labels. When the number of discs is 1, splice prints the setlist center on the back cover. When the number of CDs is greater than 1, the songs are evenly split over the left-hand and right-hand sides of the label. This allows for jewel cases that hold 3,4, or even 6 discs. **"|"** can be used to indicate a side of the page break. Only the first **"|"** is honored, the rest are ignored.

</section>

<section class="container">

## Special Characters

The continuation characters (> and /) can be embedded in a song by using their "escaped" version. **&gt;** gives a >, while **&slash;** yields a /. In both cases, the "escape" sequence can be surrounded by any amount of whitespace, which is ignored. Songs can be rendered in _italics_ by surrounding the song in brackets, {}. This is generally used for small fillers.

</section>

<section class="container">

## Options

**UseTimes**  
If the [useTimes](config.html) option is specified either on the command line or in the the [config](config.html) file, splice treats _every other_ song as the amount of time for the song. For code-sample:  

Led Zeppelin - New York City 7/21/73  
2 CDs  
_  
Rock and Roll/3:15/Celebration Day/2:30/Bring It On Home/1:10/...

The resulting label will have the song length next to each song. All "extra" whitespace will be stripped out. Extra whitespace is defined as more than one space separating any two words. Blank lines can be inserted anywhere.

</section>

<section class="container">

## Filler

Filler sets are those short sets that are used to fill-up a disc or tapes. Filler can be also used to put two artists together on one label.Filler setlist are separated by **+**.

All examples are generated with the following command line unless otherwise stated:`-d -w9999`. The `-d` creates a DAT label (they are smaller and easier to display on a web page). the `-w9999` is used to turn off the song wrap; this is done also to save space. for a full explanation of the command line options see the main [splice](commandLine.html) page.

<div class="row">

<div class="col-md-8">

### Examples (Basic)

Led Zeppelin - San Francisco 6/2/73  
2 CDs  
Kezar Stadium  
_  
rnr->Celeb/dog/hills/hop/since/nq/song->Rain/dac/sth/md/hb/wll/cb/The Ocean  
+  
Tori Amos - Live 8/92  
1 CD  
_  
Crucify/Silent All These Years/Happy Phantom/Girl/Whole Lotta Love->Thank You/Leather/Smells Like Teen Spirit/China

There is not a side break within the Zeppelin setlist, so the Amos set is displayed in a column by itself.  

Same label in jewel case form: [Jewel Case Back](images/filler1-back.jpg), [Jewel Case Front](images/filler1-front.jpg)  

</div>

<div class="col-md-4">![](images/filler1-dat.jpg)</div>

</div>

<div class="row" style="margin-top:25px">

<div class="col-md-8">

### Examples (Advanced)

Vertical Horizon - Chicago  
1 CD  
The Chicago Theatre  
_  
{Vertical Horizon}/Intro/Send it Up/You're a God/Shackled/Best I Ever Had/Everything You Want/We Are->The Spirit of Radio  
+  
Train - 12/2/2000  
1 CD  
_  
{Train}/Intro/It's About You/I Am/She's on Fire/Light My Fire/Meet Virginia/Drops of Jupiter/Eggplant/Free  

Vertical Horizon and Train both performed in Chicago on 12/2/2000\. This label is for both bands together on a single DAT tape (or disc).  
Filler title option was turned off, so splice would not print Train's information at the top of the second column. The exact command line was `splice -d -w9999 -ofillerTitle=0`.  

Same label in jewel case form: [Jewel Case Back](images/two-bands-back.jpg), [Jewel Case Front](images/two-bands-front.jpg)  

</div>

<div class="col-md-4">![](images/filler-two-bands.jpg)</div>

</div>

</section>

<section class="container">

## Aliases

Aliases allow long song titles to be shorten to simple easy to remember strings. The location of the alias file is stored in the [configuration file](config.html)

Here is an excerpt from my alias file:  

<div class="code-sample" style="margin-left:50px">mmh = Misty Mountain Hop  
wll = Whole Lotta Love  
ws = White Summer  
bms = Black Mountainside  
</div>

These shortcuts are case-sensitive. You can only specify one song for shortcut. This another one to get a slash into a song title, e.g.  

<div class="code-sample" style="margin-left:50px">acdc = AC/DC Bag  
</div>

</section>