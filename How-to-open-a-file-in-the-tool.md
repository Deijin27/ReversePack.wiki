This example will use the pokemon conquest data file `data/Pokemon.dat`

If you launch the tool you will see just an interface of options:

![Initialization Info Option Panel](https://i.imgur.com/qBSFs32.png)

To figure out what to provide to these options you'll need to open the file in a hex editor (here I'm using HxD):

![Pokemon.dat in hex editor](https://i.imgur.com/TJT4Lds.png)

For `Pokemon.dat`:

| Initialization Info | Explanation |
| --- | --- |
| Start Offset | This is the start of the first item in the file. For pokemon.dat the first pokemon starts at 0x00 |
| Bits Per Row | This is the bin size of 32bits, thus 0x20 |
| Total Length | This is the length of all pokemon data. At the end of pokemon.dat is some unrelated data (evolution table), thus the length we want is 0x2580 |
| Item Length | This is the length of a single pokemon, highlighting a pokemon in the hex editor tells me this is 0x30 |
| Data Source File | This is whatever path you have pokemon.dat at on your computer |

With all of this in place, if you click "Update Display" you should see the bits visualized:

![Bit visualization](https://i.imgur.com/1F4WIFu.png)