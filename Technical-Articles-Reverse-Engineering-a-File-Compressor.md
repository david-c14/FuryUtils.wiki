# Reverse Engineering a File Compressor


## Early stuff to be filled in.

Now that we have a putative compressor, let's compare how well it does against the original. Here is the standard output from the decompressor.

```
   FONTT.IMM    Compressed - 25%        10249   2610
  FURIES.IMM    Compressed - 31%        16649   5316
   BRUSH.IMM    Compressed - 33%        789     267
   FONTP.IMM    Compressed - 13%        6089    819
     FBI.IMM    Compressed - 19%        64009   12316
 FURIESA.ANM    Compressed - 38%        399     153
  FURIES.BLK    Compressed - 89%        58      52
   BRUSH.BLK    Compressed - 90%        10      9
  FURIES.PAM    Compressed - 64%        768     493
     FBI.PAM    Compressed - 61%        768     474
   PASSW.DTA    Compressed - 85%        4504    3872
    PROT.FRA    Compressed - 93%        75      70
    PROT.ENG    Compressed - 98%        61      60
    PROT.ESP    Uncompressed    66
    PROT.ITA    Compressed - 97%        67      65
    PROT.FRE    Uncompressed    59
    PROT.DEU    Compressed - 96%        63      61
    LANG.TXT    Compressed - 66%        370     245
```

And here is the corresponding output from our putative compressor.

```
   FONTT.IMM    Compressed - 25%        10249   2610
  FURIES.IMM    Compressed - 32%        16649   5342
   BRUSH.IMM    Compressed - 34%        789     269
   FONTP.IMM    Compressed - 13%        6089    820
     FBI.IMM    Compressed - 19%        64009   12337
 FURIESA.ANM    Compressed - 38%        399     153
  FURIES.BLK    Compressed - 89%        58      52
   BRUSH.BLK    Compressed - 90%        10      9
  FURIES.PAM    Compressed - 64%        768     494
     FBI.PAM    Compressed - 61%        768     476
   PASSW.DTA    Compressed - 85%        4504    3872
    PROT.FRA    Compressed - 93%        75      70
    PROT.ENG    Compressed - 98%        61      60
    PROT.ESP    Uncompressed    66
    PROT.ITA    Compressed - 97%        67      65
    PROT.FRE    Uncompressed    59
    PROT.DEU    Compressed - 96%        63      61
    LANG.TXT    Compressed - 66%        370     245
```

As you can see, many of the files are not quite as compressed as in the original. Either there is something very wrong with our compressor, or it's just a little bit wrong, and missing some opportunities to compress. Given that files compressed with our compressor still seem to be compatible with the game engine, and given that the discrepancies are small in size, I'm inclined to believe that the problem is just the latter. We aren't quite finding all the compression opportunities we should. 

Let's take one file as an example, and compare the output logs, to see where the differences are.