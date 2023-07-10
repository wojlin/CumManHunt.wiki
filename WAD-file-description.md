> text is copied from [doom wiki][https://doomwiki.org/wiki/WAD]

<p><b>WAD</b> (which, according to the <a href="https://doomwiki.org/wiki/Doom_Bible" title="Doom Bible">Doom Bible</a>, is an acronym for "Where's All the Data?"<sup id="cite_ref-1" class="reference"><a href="https://doomwiki.org/wiki/WAD#cite_note-1">[1]</a></sup>) is the file format used by <a href="https://doomwiki.org/wiki/Doom" title="Doom">Doom</a> and all <a href="https://doomwiki.org/wiki/Doom_engine" title="Doom engine">Doom-engine-based</a> games for storing data. A WAD file consists of a header, a directory, and the data <a href="https://doomwiki.org/wiki/Lump" title="Lump">lumps</a> that make up the resources stored within the file. A WAD file can be of two types:
</p>
<ul><li> <b><a href="https://doomwiki.org/wiki/IWAD" title="IWAD">IWAD</a></b>: An "Internal WAD" (or "Initial WAD"), or a core WAD that is loaded automatically (or from a game select menu on <a href="https://doomwiki.org/wiki/Source_port" title="Source port">source ports</a>) by the engine and generally provides all the data required to run the game.</li></ul>
<ul><li> <b><a href="https://doomwiki.org/wiki/PWAD" title="PWAD">PWAD</a></b>: A "Patch WAD", or an optional file that replaces data from the IWAD loaded or provides additional data to the engine.</li></ul>
<p>A WAD file can be read and/or edited by many tools, such as <a href="https://doomwiki.org/wiki/Editing_utility#WAD_editors" title="Editing utility">WAD editors</a>.
</p>
<div id="toc" class="toc"><div id="toctitle"><h2>Contents</h2></div></div><div id="toc" class="toc"><ul>
<li class="toclevel-1 tocsection-1"><a href="https://doomwiki.org/wiki/WAD#Historical_background"><span class="tocnumber">1</span> <span class="toctext">Historical background</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="https://doomwiki.org/wiki/WAD#Header"><span class="tocnumber">2</span> <span class="toctext">Header</span></a></li>
<li class="toclevel-1 tocsection-3"><a href="https://doomwiki.org/wiki/WAD#Directory"><span class="tocnumber">3</span> <span class="toctext">Directory</span></a></li>
<li class="toclevel-1 tocsection-4"><a href="https://doomwiki.org/wiki/WAD#Compression"><span class="tocnumber">4</span> <span class="toctext">Compression</span></a></li>
<li class="toclevel-1 tocsection-5"><a href="https://doomwiki.org/wiki/WAD#Lump_order"><span class="tocnumber">5</span> <span class="toctext">Lump order</span></a>
<ul>
<li class="toclevel-2 tocsection-6"><a href="https://doomwiki.org/wiki/WAD#Map_data_lumps"><span class="tocnumber">5.1</span> <span class="toctext">Map data lumps</span></a>
<ul>
<li class="toclevel-3 tocsection-7"><a href="https://doomwiki.org/wiki/WAD#Console_port_level_lumps"><span class="tocnumber">5.1.1</span> <span class="toctext">Console port level lumps</span></a></li>
<li class="toclevel-3 tocsection-8"><a href="https://doomwiki.org/wiki/WAD#Notes"><span class="tocnumber">5.1.2</span> <span class="toctext">Notes</span></a></li>
</ul>
</li>
<li class="toclevel-2 tocsection-9"><a href="https://doomwiki.org/wiki/WAD#Flats.2C_Sprites.2C_and_Patches"><span class="tocnumber">5.2</span> <span class="toctext">Flats, Sprites, and Patches</span></a></li>
<li class="toclevel-2 tocsection-10"><a href="https://doomwiki.org/wiki/WAD#Console_versions"><span class="tocnumber">5.3</span> <span class="toctext">Console versions</span></a></li>
<li class="toclevel-2 tocsection-11"><a href="https://doomwiki.org/wiki/WAD#Miscellaneous"><span class="tocnumber">5.4</span> <span class="toctext">Miscellaneous</span></a></li>
</ul>
</li>
<li class="toclevel-1 tocsection-12"><a href="https://doomwiki.org/wiki/WAD#Uses_outside_the_Doom_engine"><span class="tocnumber">6</span> <span class="toctext">Uses outside the Doom engine</span></a></li>
<li class="toclevel-1 tocsection-13"><a href="https://doomwiki.org/wiki/WAD#See_also"><span class="tocnumber">7</span> <span class="toctext">See also</span></a></li>
<li class="toclevel-1 tocsection-14"><a href="https://doomwiki.org/wiki/WAD#References"><span class="tocnumber">8</span> <span class="toctext">References</span></a></li>
</ul>
</div>

<h2><span class="mw-headline" id="Historical_background">Historical background</span></h2><p>After the release of <i><a href="https://doomwiki.org/wiki/Wolfenstein_3D" title="Wolfenstein 3D">Wolfenstein 3D</a></i> in <a href="https://doomwiki.org/wiki/Timeline#1992" title="Timeline">1992</a>,
 fans developed unauthorized mods of the game that changed elements such
 as levels and monster graphics. Rather than causing id Software to seek
 to suppress such mods, they encouraged the developers to make Doom more
 easily moddable.<sup id="cite_ref-2" class="reference"><a href="https://doomwiki.org/wiki/WAD#cite_note-2">[2]</a></sup><sup id="cite_ref-masters_3-0" class="reference"><a href="https://doomwiki.org/wiki/WAD#cite_note-masters-3">[3]</a></sup><sup class="reference" style="white-space:nowrap;">:134</sup>
</p><p>The WAD file system is the primary mechanism that allows easy 
modding by fans. Mods containing new levels, graphics, sound effects and
 music are natively supported by <a href="https://doomwiki.org/wiki/Vanilla_Doom" title="Vanilla Doom" class="mw-redirect">vanilla Doom</a> without needing any special third party tooling; they can simply be loaded using the <a href="https://doomwiki.org/wiki/Parameter#-file" title="Parameter">-file</a>
 command line argument. This is in comparison to Wolfenstein mods, where
 the main game resource files had to be modified in order to make any 
change.
</p><p>WAD files contain certain limitations: for example, much of the game behavior cannot be changed without patching <a href="https://doomwiki.org/wiki/DOOM.EXE" title="DOOM.EXE">DOOM.EXE</a> using a tool such as <a href="https://doomwiki.org/wiki/DeHackEd" title="DeHackEd">DeHackEd</a>
 (modern source ports allow DeHackEd patch files to be included in WAD 
files). Vanilla Doom does not support replacing sprites from inside PWAD
 files; older graphical mods would commonly be distributed with a small 
tool named <a href="https://doomwiki.org/wiki/DeuSF" title="DeuSF" class="mw-redirect">DeuSF</a> that would work around this limitation (modern source ports have entirely removed the restriction).
</p>
<h2><span class="mw-headline" id="Header">Header</span></h2><p>A WAD file always starts with a 12-byte header. It contains three values:
</p>


wadinfo_t
--

0x00 | 4 | identification | The ASCII characters "IWAD" or "PWAD".
0x04 | 4 | numlumps | An integer specifying the number of lumps in the WAD.
0x08 | 4 | infotableofs | An integer holding a pointer to the location of the directory.


<p>Each texture in these versions of Doom consists of a single patch 
between these markers (in differing formats per platform), and the 
TEXTUREx lumps used by the PC version do not exist.
</p>
<h3><span class="mw-headline" id="Miscellaneous">Miscellaneous</span></h3><p>Some lumps are known by their names and apply to the game as a whole. Some of these are:
</p>
<ul><li> Sound effects.</li>
<li> Music.</li>
<li> <a href="https://doomwiki.org/wiki/PLAYPAL" title="PLAYPAL">PLAYPAL</a>: Color palettes for various situations.</li>
<li> <a href="https://doomwiki.org/wiki/COLORMAP" title="COLORMAP">COLORMAP</a>: Map to adjust pixel values for reduced brightness.</li>
<li> <a href="https://doomwiki.org/wiki/ENDOOM" title="ENDOOM">ENDOOM</a>: Text displayed when <a href="https://doomwiki.org/wiki/Vanilla_Doom" title="Vanilla Doom" class="mw-redirect">vanilla Doom</a> exits.</li>
<li> <a href="https://doomwiki.org/wiki/TEXTURE1" title="TEXTURE1" class="mw-redirect">TEXTURE1</a>, <a href="https://doomwiki.org/wiki/TEXTURE2" title="TEXTURE2" class="mw-redirect">TEXTURE2</a>, <a href="https://doomwiki.org/wiki/PNAMES" title="PNAMES">PNAMES</a>: Data defining the <a href="https://doomwiki.org/wiki/Wall_texture" title="Wall texture" class="mw-redirect">wall textures</a>.</li>
<li> <a href="https://doomwiki.org/wiki/Demo" title="Demo">DEMOs</a>: Recorded games, auto-played before any level is started.</li></ul>
<h2><span class="mw-headline" id="Uses_outside_the_Doom_engine">Uses outside the Doom engine</span></h2><p>Due
 to Doom's popularity and the simplicity of the format, many third party
 tools were written to manipulate WAD files very early on. This 
encouraged other game developers to adopt it even for unrelated games. 
Some even made use of the map format, though the values associated to 
thing, line, and sector types are usually completely different.
</p>
<ul><li> <i>A.D. Cop</i> and <i>A.D. Cop: Overseas Missions</i> (IWAD/PWAD signature replaced with PACK, additional lumps added to map format)</li>
<li> <i><a href="https://en.wikipedia.org/wiki/Betrayal_in_Antara" class="extiw" title="wikipedia:Betrayal in Antara">Betrayal in Antara</a></i> some of the ETC resource files are actually PWADs</li>
<li> <i><a href="https://doomwiki.org/wiki/Amulets_%26_Armor" title="Amulets &amp; Armor">Amulets &amp; Armor</a></i> (only stores maps in WAD files, resources are in other containers)</li>
<li> <i><a href="https://en.wikipedia.org/wiki/Birthright:_The_Gorgon%27s_Alliance" class="extiw" title="wikipedia:Birthright: The Gorgon's Alliance">Birthright: The Gorgon's Alliance</a></i> (only stores maps in WAD files, resources are in other containers)</li>
<li> <i><a href="https://doomwiki.org/wiki/Doom_2D" title="Doom 2D">Doom 2D</a></i> (stores resources in WAD, but with different image and sound formats. It also supports <a href="https://doomwiki.org/wiki/LMP" title="LMP">LMP</a> and <a href="https://doomwiki.org/wiki/PLAYPAL" title="PLAYPAL">PLAYPAL</a> lumps)</li>
<li> <i>Mars 3D</i></li>
<li> <i><a href="https://doomwiki.org/wiki/Rise_of_the_Triad" title="Rise of the Triad">Rise of the Triad</a></i> (stores resources in WAD, but with different image and sound formats)</li></ul>
<p>The .wad extension has also been used for different formats. <i><a href="https://doomwiki.org/wiki/Quake" title="Quake">Quake</a></i>
 uses the "wad2" format to store various graphic resources, this is an 
evolution of the Doom wad format with a modified directory entry 
structure. <i>Half-Life'</i>s GoldSrc engine uses the "wad3" format, 
derived from and compatible with Quake's wad2 format, to store textures.
 Also of note is that the Nintendo Wii uses a format also called <a rel="nofollow" class="external text" href="https://wiibrew.org/wiki/WAD_files">WAD</a> for many files such as WiiWare games and system files, but this is coincidental; it is an entirely unrelated file format.
</p>WAD (which, according to the [Doom Bible](https://doomwiki.org/wiki/Doom_Bible), is an acronym for "Where's All the Data?"[[1]](https://doomwiki.org/wiki/WAD#cite_note-1)) is the file format used by [Doom](https://doomwiki.org/wiki/Doom) and all [Doom-engine-based](https://doomwiki.org/wiki/Doom_engine) games for storing data. A WAD file consists of a header, a directory, and the data [lumps](https://doomwiki.org/wiki/Lump) that make up the resources stored within the file. A WAD file can be of two types:

    [IWAD](https://doomwiki.org/wiki/IWAD): An "Internal WAD" (or "Initial WAD"), or a core WAD that is loaded automatically (or from a game select menu on [source ports](https://doomwiki.org/wiki/Source_port)) by the engine and generally provides all the data required to run the game.

    [PWAD](https://doomwiki.org/wiki/PWAD): A "Patch WAD", or an optional file that replaces data from the IWAD loaded or provides additional data to the engine.

A WAD file can be read and/or edited by many tools, such as [WAD editors](https://doomwiki.org/wiki/Editing_utility#WAD_editors).
Contents

    [1 Historical background](https://doomwiki.org/wiki/WAD#Historical_background)
    [2 Header](https://doomwiki.org/wiki/WAD#Header)
    [3 Directory](https://doomwiki.org/wiki/WAD#Directory)
    [4 Compression](https://doomwiki.org/wiki/WAD#Compression)
    [5 Lump order](https://doomwiki.org/wiki/WAD#Lump_order)
        [5.1 Map data lumps](https://doomwiki.org/wiki/WAD#Map_data_lumps)
            [5.1.1 Console port level lumps](https://doomwiki.org/wiki/WAD#Console_port_level_lumps)
            [5.1.2 Notes](https://doomwiki.org/wiki/WAD#Notes)
        [5.2 Flats, Sprites, and Patches](https://doomwiki.org/wiki/WAD#Flats.2C_Sprites.2C_and_Patches)
        [5.3 Console versions](https://doomwiki.org/wiki/WAD#Console_versions)
        [5.4 Miscellaneous](https://doomwiki.org/wiki/WAD#Miscellaneous)
    [6 Uses outside the Doom engine](https://doomwiki.org/wiki/WAD#Uses_outside_the_Doom_engine)
    [7 See also](https://doomwiki.org/wiki/WAD#See_also)
    [8 References](https://doomwiki.org/wiki/WAD#References)

Historical background

After the release of [Wolfenstein 3D](https://doomwiki.org/wiki/Wolfenstein_3D) in [1992](https://doomwiki.org/wiki/Timeline#1992), fans developed unauthorized mods of the game that changed elements such as levels and monster graphics. Rather than causing id Software to seek to suppress such mods, they encouraged the developers to make Doom more easily moddable.[[2]](https://doomwiki.org/wiki/WAD#cite_note-2)[[3]](https://doomwiki.org/wiki/WAD#cite_note-masters-3):134

The WAD file system is the primary mechanism that allows easy modding by fans. Mods containing new levels, graphics, sound effects and music are natively supported by [vanilla Doom](https://doomwiki.org/wiki/Vanilla_Doom) without needing any special third party tooling; they can simply be loaded using the [-file](https://doomwiki.org/wiki/Parameter#-file) command line argument. This is in comparison to Wolfenstein mods, where the main game resource files had to be modified in order to make any change.

WAD files contain certain limitations: for example, much of the game behavior cannot be changed without patching [DOOM.EXE](https://doomwiki.org/wiki/DOOM.EXE) using a tool such as [DeHackEd](https://doomwiki.org/wiki/DeHackEd) (modern source ports allow DeHackEd patch files to be included in WAD files). Vanilla Doom does not support replacing sprites from inside PWAD files; older graphical mods would commonly be distributed with a small tool named [DeuSF](https://doomwiki.org/wiki/DeuSF) that would work around this limitation (modern source ports have entirely removed the restriction).
Header

A WAD file always starts with a 12-byte header. It contains three values:
wadinfo_t
Position 	Length 	Name 	Description
0x00 	4 	identification 	The ASCII characters "IWAD" or "PWAD".
0x04 	4 	numlumps 	An integer specifying the number of lumps in the WAD.
0x08 	4 	infotableofs 	An integer holding a pointer to the location of the directory.

All integers are 4 bytes long in x86-style little-endian order. Their values can never exceed 231-1, since Doom reads them as signed ints. For some ports based on the Atari Jaguar code (Playstation derived ports being the notable exception), big-endian order is used instead.

The IWAD or PWAD signature is meant to define whether the file is an IWAD or a PWAD; however, this is not actually checked by the engine. Loading an IWAD as a PWAD is possible, and inversely, loading a PWAD as an IWAD is also possible. For example, CHEX.WAD and TNT.WAD have a PWAD signature despite serving as IWADs.
Directory

The directory associates names of lumps with the data that belong to them. It consists of a number of entries, each with a length of 16 bytes. The length of the directory is determined by the number given in the WAD header. The structure of each entry is as follows:
filelump_t
Offset 	Length 	Name 	Content
0x00 	4 	filepos 	An integer holding a pointer to the start of the lump's data in the file.
0x04 	4 	size 	An integer representing the size of the lump in bytes.
0x08 	8 	name 	An ASCII string defining the lump's name. The name has a limit of 8 characters, the same as the main portion of an MS-DOS filename. The name must be nul-terminated if less than 8 characters; for maximum tool compatibility, it is best to pad any remainder with nul characters as well.

Tools should not assume the lump-order in the WAD to be sorted by their byte offset into the WAD.

"Virtual" lumps (such as F_START) only exist in the directory, having a size of 0. Their offset value therefore is nonsensical (often 0).

It is possible for more than one lump to have the same offset value, as well as having offsets that overlap other lump data.

When a modder imports lumps into a WAD from other files, file extensions are not included. Doom's executable examines only the name field to determine whether all required entries are present at launch. This means, for example, that the encoding of a music track may not be immediately obvious if the WAD's intended port supports multiple formats.

Certain characters (such as '\') can cause issues for import and export of lumps from the file system. Tools usually work around these issues by translating to and from different file-system-safe characters.

Typical wad file:
wadfile_t
Header
Lump Data
Names and pointers of Lumps
Compression

The Atari Jaguar port introduced a form of LZSS compression for lumps. If the first character of the name has the 0x80 flag set then it is considered to be compressed. The compressed size of the lump is not stored as the compressed stream has a terminating sequence. It should not be assumed that the compressed data is smaller than the uncompressed size since compression is required for some lumps in the console ports. (Likewise some lumps are required to be uncompressed in order to be read directly from cartridge ROM.)

The stream has a 12-bit sliding window. The format of the compressed stream is a flag byte followed by 8 chunks. The size of a chunk is determined by the flag byte in least significant bit first order. If the bit is not set then it is a uncompressed byte, otherwise it is a 16-bit offset length pair. The first byte of the pair is the upper 8-bits of the offset. The upper 4-bits of the second byte is the lower 4-bits of the offset. The remaining 4 bits are the length to copy. The offset is from the current output position (or from the end of the sliding window) and may overlap. Length is incremented by 1 so it becomes some value 1-16. If length is 1 then it is the end of the stream.

In order to know in advance how much information to read from the compressed lump, console versions of Doom which utilize this compression algorithm take the difference between the offset of the target lump and the next lump in the WAD directory. As a result, all such WAD files are terminated with an empty ENDOFWAD lump which marks the end of the directory, and has an offset equal to the end of the previous lump. This avoids undefined behavior if the last lump in the directory happens to be compressed.
Lump order

The majority of lumps have no restrictions on where they must be located in WAD files, although there are typically some guidelines to make the file easily readable by other people. For certain lumps, however, the location is crucial.
Map data lumps

A map in Doom is made up of several lumps, each containing specific data required to construct and execute the map. The first lump gives the internal name of the map. In Doom, this had to be in the form ExMy or MAPxx, where x and y could not exceed 4 and 9 respectively (Ultimate Doom), and xx could not exceed 32 (Doom 2/Final Doom). Other than defining the name of the map, the lump is usually empty but can contain data. The DOOM64.WAD file for Doom 64 EX, converted out of the Nintendo 64 ROM content, contains embedded IWADs in MAPxx lumps. In Hexen, they contain version control information; which is not used by the game but was presumably used by Raven Software's editing tools. SMMU introduced using it to store map information and FraggleScript. The level name marks the start of this map. In order to work properly, the following lumps must follow immediately, in that order, after the level name:

    THINGS: A lump listing all the Things present in this map: their X and Y coordinates, starting angles, type and flags. In the Hexen map format, this lump also contains information on Z-height and a thing's TID, special, and arguments. As with all of these lumps, this list will be generated by your level editor and should generally be left alone.

    LINEDEFS: A list of linedefs, defined by their starting and ending vertices, flags, type, tag, args, and front and back sidedefs (if any). Note: The standard Doom format does not contain args.

    SIDEDEFS: A list of the sidedefs that are linked to the linedefs. These contain the data for what textures appear where on the side of each line, their X and Y offsets, and what sector this side of the linedef belongs to.

    VERTEXES: A list of each vertex in the map, using X and Y coordinates.

    SEGS: A list of line segments called "segs" that connect to form subsectors. Created by a node builder.

    SSECTORS: A list of subsectors, created by a node builder.

    NODES: The node tree which Doom uses to speed up the rendering process. Similar to a vismap in modern 3D games (such as Quake 3). Created by a node builder.

    SECTORS: Defines the floor and ceiling heights and textures, as well as light value, tag, and type of each sector in your map.

    REJECT: Optionally compiled by the node builder, this lump contains data about which sectors are visible from which other sectors. Originally, Doom used this to optimize the game speed by skipping AI routines for enemies whose target was in a rejected sector. Some modern source ports do not require this lump any more; ZDoom for example has been de[signed](https://en.wikipedia.org/wiki/Signedness) to work even without this lump present. For compatibility purposes, an empty (0-filled) REJECT lump should be included if nothing else. The REJECT lump can also be used to create certain special effects (sectors into which enemies cannot see, for example) if modified carefully.

    BLOCKMAP: Collision-detection information which determines whether objects in a map are touching.

    BEHAVIOR: Not originally a part of Doom, the BEHAVIOR lump was first used in Hexen and contains the compiled scripts that this map will use. Vanilla Doom and other ports designed for Doom only will crash when this lump is present because Hexen format levels are not compatible with Doom format levels. In Crispy Doom 2.3+ it is possible to load and explore maps in Hexen format, but all interactions with the environment are most probably broken. This lump must be present for Hexen format levels since it is the only way to tell if a map is in Hexen or Doom format.

Console port level lumps

Some of the console ports of Doom add additional lumps to levels in order to facilitate their extensions to the game engine:

    LEAFS: Present in PlayStation versions of Doom as well as in Doom 64. Indexes non-rendered extra segs added to subsectors by the node builder to track edges of subsectors which do not correspond to linedefs. Enables rendering floors and ceilings as polygons.
    MACROS: Present only in Doom 64. Stores compiled script bytecode for each map. Scripts may run at map start or be referenced individually by linedefs with a macro action flag.

Notes

The Doom alphas had noticeably different map formats.

    In alpha 0.2, there is only one map, which is defined by a series of lumps named M_AREAS, M_FNAMES, M_LINES, M_PLANES, M_PNAMES, M_POINTS, M_TEXTUR and M_THINGS.
    From alpha 0.4 to the beta, maps had to be within M_START and M_END markers.
    In alpha 0.4 and 0.5, a map's lumps are as such: map header, FLATNAME, POINTS, LINES, SECTORS, THINGS.
    With the press-release beta, the map lumps had nearly acquired their definitive names and formats, but the REJECT lump was not introduced yet.

Flats, Sprites, and Patches

These three resources must be located between special marker lumps so that Doom knows what it is looking at. Other than defining the beginning and end of a graphics section, these lumps contain no data and are 0 bytes long.

The markers consist of names X_START and X_END, where X is the first 1 or 2 letters of the appropriate resource. For example, sprites should be located between S_START and S_END markers. SS_START and SS_END are usually used for user WAD files.

These markers are required by DOOM:
Start marker 	End marker 	What 	Used by
F_START 	F_END 	Flat delimiters 	All versions
S_START 	S_END 	Sprite delimiters 	All versions

These markers are found in the official WAD files, but are unused by known DOOM engines:
Start marker 	End marker 	Found in 	What 	Used by
P_START 	P_END 		Patch delimiters 	All versions
P1_START 	P1_END 	inside P_ range 	Shareware, Heretic or Hexen patches 	Doom Shareware and up (but not Final Doom), Heretic, Hexen
P2_START 	P2_END 	inside P_ range 	Registered, Heretic or Hexen patches 	Doom Registered and up (but not Final Doom), Heretic, Hexen
P3_START 	P3_END 	inside P_ range 	Doom2 patches 	Doom2, but not Final Doom
F1_START 	F1_END 	inside F_ range 	Shareware, Heretic or Hexen flats 	Doom Shareware and up (but not Final Doom), Heretic, Hexen
F2_START 	F2_END 	inside F_ range 	Registered, Heretic or Hexen flats 	Doom Registered and up (but not Final Doom), Heretic, Hexen

Patches are not required to have any markers. Some lump management utilities require P_START and P_END.
Console versions

Console versions based on the [Atari Jaguar](https://doomwiki.org/wiki/Atari_Jaguar) code base use an additional marker-defined namespace for storing textures:
Start marker 	End marker 	What 	Used by
T_START 	T_END 	Textures 	Jaguar, 32X, 3DO, GBA, PSX, Doom 64

Each texture in these versions of Doom consists of a single patch between these markers (in differing formats per platform), and the TEXTUREx lumps used by the PC version do not exist.
Miscellaneous

Some lumps are known by their names and apply to the game as a whole. Some of these are:

    Sound effects.
    Music.
    PLAYPAL: Color palettes for various situations.
    COLORMAP: Map to adjust pixel values for reduced brightness.
    ENDOOM: Text displayed when vanilla Doom exits.
    TEXTURE1, TEXTURE2, PNAMES: Data defining the wall textures.
    DEMOs: Recorded games, auto-played before any level is started.

Uses outside the Doom engine

Due to Doom's popularity and the simplicity of the format, many third party tools were written to manipulate WAD files very early on. This encouraged other game developers to adopt it even for unrelated games. Some even made use of the map format, though the values associated to thing, line, and sector types are usually completely different.

    A.D. Cop and A.D. Cop: Overseas Missions ([IWAD](https://doomwiki.org/wiki/IWAD)/[PWAD](https://doomwiki.org/wiki/PWAD) signature replaced with PACK, additional [lump](https://doomwiki.org/wiki/Lump)s added to map format)
    Betrayal in Antara some of the ETC resource files are actually PWADs
    Amulets & Armor (only stores maps in WAD files, resources are in other containers)
    Birthright: The Gorgon's Alliance (only stores maps in WAD files, resources are in other containers)
    Doom 2D (stores resources in WAD, but with different image and sound formats. It also supports LMP and [PLAYPAL](https://doomwiki.org/wiki/PLAYPAL) lumps)
    Mars 3D
    [Rise of the Triad](https://doomwiki.org/wiki/Rise_of_the_Triad) (stores resources in WAD, but with different image and sound formats)

The .wad extension has also been used for different formats. [Quake](https://doomwiki.org/wiki/Quake) uses the "wad2" format to store various graphic resources, this is an evolution of the Doom wad format with a modified directory entry structure. Half-Life's GoldSrc engine uses the "wad3" format, derived from and compatible with Quake's wad2 format, to store textures. Also of note is that the Nintendo Wii uses a format also called [WAD](https://wiibrew.org/wiki/WAD_files) for many files such as WiiWare games and system files, but this is coincidental; it is an entirely unrelated file format.