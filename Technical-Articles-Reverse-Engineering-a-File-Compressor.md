# Reverse Engineering a File Compressor


## Early stuff to be filled in.

Putative compressor

```C++
    void DatFile::Compress(std::vector<char> &originalBuffer) {
	uint32_t originalLength = originalBuffer.size();
	uint32_t inputLength = originalLength + 18;
	std::vector<char> inputBuffer(inputLength);
	std::vector<char> workingBuffer(originalLength);
	//char *inputArray = inputBuffer.data();
	//char *workingArray = workingBuffer.data();
	for (unsigned int i = 0; i < 18; i++) {
		inputBuffer[i] = ' ';
	}
	memcpy(inputBuffer.data() + 18, originalBuffer.data(), originalLength);
	uint8_t frame[17];
	uint8_t frameLength = 1;
	uint8_t bitCount = 0;
	uint32_t inputOffset = 18;
	uint32_t outputOffset = 0;
	while (inputOffset < inputLength) {
		// Search for matching sequence
		uint32_t searchStart = 0;
		uint32_t searchEnd = inputOffset - 1;
		uint32_t searchLength = 18;
		if (inputBuffer[inputOffset] != ' ') {
			searchStart = 18;
		}
		if ((inputOffset - searchStart) > 4096) {
			searchStart = inputOffset - 4096;
		}
		if ((searchEnd + searchLength + 1) > inputLength) {
			searchLength = inputLength - searchEnd - 1;
		}
		uint8_t foundLength = 2;
		uint32_t foundOffset = 0;
		while (searchStart < searchEnd) {
			uint8_t thisLength = 0;
			while (thisLength < searchLength) {
				if (inputBuffer[searchStart + thisLength] != inputBuffer[inputOffset + thisLength])
					break;
				thisLength++;
			}
			if (thisLength > foundLength) {
				foundLength = thisLength;
				foundOffset = searchStart;
			}
			searchStart++;
		}
		frame[0] >>= 1;
		frame[0] &= 0x7f;
		if (foundLength > 2) {
			printf("  %08x  %08x  %02d  %08x  %08x  ", outputOffset + frameLength, inputOffset - 18, foundLength, (foundOffset - 36) & 0xfff, (foundOffset - 18));
			for (unsigned int i = 0; i < foundLength; i++) {
				printf("%02x-", inputBuffer[foundOffset + i]);
			}
			printf("\n");
			inputOffset += foundLength;
			foundLength -= 3;
			foundOffset -= 36;
			foundOffset &= 0xfff;
			uint8_t byte1 = foundOffset & 0xff;
			uint8_t byte2 = ((foundOffset >> 8) << 4) + foundLength;
			frame[frameLength++] = byte1;
			frame[frameLength++] = byte2;
		}
		else {
			printf("  %08x  %08x                          %02x\n", outputOffset + frameLength, inputOffset - 18, (int)(inputBuffer[inputOffset]));
			frame[0] |= 0x80;
			frame[frameLength++] = inputBuffer[inputOffset++];
		}
		bitCount++;
		if (bitCount == 8) {
			if ((outputOffset + frameLength) > originalLength) {
				return;
			}
			printf("    ");
			for (unsigned int i = 0; i < frameLength; i++) {
				printf("%02x-", (int)(frame[i]));
			}
			printf("  ");
			for (unsigned int i = 1; i < frameLength; i++) {
				if (frame[i] < 32) {
					printf("_");
				}
				else if (frame[i] > 126) {
					printf("_");
				}
				else {
					printf("%c", (frame[i]));
				}
			}
			printf("\n");
			memcpy(workingBuffer.data() + outputOffset, frame, frameLength);
			outputOffset += frameLength;
			bitCount = 0;
			frameLength = 1;
		}
	}
	if (bitCount > 0) {
		if ((outputOffset + frameLength) > originalLength) {
			return;
		}
		while (bitCount < 8) {
			frame[0] >>= 1;
			bitCount++;
		}
		printf("    ");
		for (unsigned int i = 0; i < frameLength; i++) {
			printf("%02x-", (int)(frame[i]));
		}
		printf("  ");
		for (unsigned int i = 1; i < frameLength; i++) {
			if (frame[i] < 32) {
				printf("_");
			}
			else if (frame[i] > 126) {
				printf("_");
			}
			else {
				printf("%c", (frame[i]));
			}
		}
		printf("\n");
		memcpy(workingBuffer.data() + outputOffset, frame, frameLength);
		outputOffset += frameLength;
	}
	std::vector<char> outputBuffer(outputOffset);
	memcpy(outputBuffer.data(), workingBuffer.data(), outputOffset);
	originalBuffer.swap(outputBuffer);
	return;
}
```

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

Let's take one file as an example, and compare the output logs, to see where the differences are. Here's the top of the log for BRUSH.IMM

```
  00000001  00000000                          4c
  00000002  00000001                          49
  00000003  00000002                          42
  00000004  00000003                          4e
  00000005  00000004                          1a
  00000006  00000005                          00
  00000007  00000006                          1e
  00000008  00000007                          00
    ff-4c-49-42-4e-1a-00-1e-00-  LIBN____
  0000000a  00000008                          20
  0000000b  00000009                          00
  0000000c  0000000a  18  00000ff7  00000009  00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-
  0000000e  0000001c  09  00000001  00000013  00-00-00-00-00-00-00-00-00-
  00000010  00000025                          01
  00000011  00000026  03  00000013  00000025  01-01-01-
  00000013  00000029  18  00000001  00000013  00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-
  00000015  0000003b  04  00000010  00000022  00-00-00-01-
    13-20-00-f7-ff-01-06-01-13-00-01-0f-10-01-   ____________```

And here is the output from our putative compressor 

```
  00000001  00000000                          4c
  00000002  00000001                          49
  00000003  00000002                          42
  00000004  00000003                          4e
  00000005  00000004                          1a
  00000006  00000005                          00
  00000007  00000006                          1e
  00000008  00000007                          00
    ff-4c-49-42-4e-1a-00-1e-00-  LIBN____
  0000000a  00000008                          20
  0000000b  00000009                          00
  0000000c  0000000a                          00
  0000000d  0000000b  18  00000ff7  00000009  00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-
  0000000f  0000001d  08  00000ff7  00000009  00-00-00-00-00-00-00-00-
  00000011  00000025                          01
  00000012  00000026                          01
  00000013  00000027                          01
    e7-20-00-00-f7-ff-f7-f5-01-01-01-   _________```

The logs show individual compression frames as groups of 9 lines. The first two columns show the offset into the compressed file, and the corresponding offset into the uncompressed file. We can see that the first entry puts the first byte `00000000` of the uncompressed file into the second location `00000001` of the compressed file, because the first location is taken up by the frame's bitfields. Where a bitfield indicates that the data is compressed, further columns show the length of the compressed run, the encoded and actual offset of the compressed run, and the bytes of that run.

We can immediately see that they are different, and the first difference is that our compressor has indeed missed an opportunity to compress data. At compressed location `0000000c`; it stores a single byte `00` : whereas the original compressor found a run of length 18 that it could use at this point. 

It looks as though our compressor is stopping too soon when it searches for sequences, missing out the most recently written byte. Let's fix that and try again.

```
   FONTT.IMM    Compressed - 25%        10249   2610
  FURIES.IMM    Compressed - 31%        16649   5316
   BRUSH.IMM    Compressed - 33%        789     267
   FONTP.IMM    Compressed - 13%        6089    819
     FBI.IMM    Compressed - 19%        64009   12317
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

This yields better looking results: Only one file is showing a difference in size; `FBI.IMM` is one byte larger than the original. 

Looking again at the compressor log for `BRUSH.IMM` we can see that it is now making equivalent decisions. But they are not identical: 
```
  0000000a  00000008                          20
  0000000b  00000009                          00
  0000000c  0000000a  18  00000ff7  00000009  00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-
  0000000e  0000001c  09  00000ff7  00000009  00-00-00-00-00-00-00-00-00-
  00000010  00000025                          01
  00000011  00000026  03  00000013  00000025  01-01-01-
  00000013  00000029  18  00000ff7  00000009  00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-
  00000015  0000003b  04  00000010  00000022  00-00-00-01-
    13-20-00-f7-ff-f7-f6-01-13-00-f7-ff-10-01-   ____________
```

At location `0000000e` there is a run of length 9.  The original compressor chose to use a sequence starting at `00000013`, whilst our compressor is using a sequence at `00000009`. This suggests that the original compressor searches down the address space rather than up. So that's another change we can make.