[back to home](../index.html)

# PSYCHORAPTURE, pt. 3 Crack the \*\*\*\*\*\*

This challenge can be found on the inside of the cover of issue 15.

We are given fourteen lines of hexadecimal:

```
00000000: 504b 0304 1400 0000 0800 201a 6967 cad1  PK........ .ig..
00000010: b580 5e00 0000 1c01 0000 0900 0000 7265  ..^...........re
00000020: 616c 6d2e 7478 7465 8fd1 0d00 2108 43ff  alm.txte....!.C.
...
000000c0: 0000 0000 0100 0100 3700 0000 8500 0000  ........7.......
000000d0: 0000                                     ..
```

This is the output format of `xxd`, a tool that prints the bytes of a file in hexadecimal: the offset on the left, the bytes in the middle, and the same bytes as text on the right.

The right column gives us two hints. The file starts with `PK`, which is the [magic number](https://en.wikipedia.org/wiki/List_of_file_signatures) of a ZIP archive, and we can read a file name, `realm.txt`.

Handily, `xxd` can also go the other way around with the `-r` flag, turning a hex dump back into the original file.
Copy the dump into a file called `crack.txt` and run:

```
$ xxd -r crack.txt > crack.zip
$ unzip crack.zip
  inflating: realm.txt
$ cat realm.txt
```

The archive is not password protected, and `realm.txt` contains our six-letter word in big ASCII art letters.
