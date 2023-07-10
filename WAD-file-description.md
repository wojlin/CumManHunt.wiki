> text is copied from [doom wiki](https://doomwiki.org/wiki/WAD)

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
