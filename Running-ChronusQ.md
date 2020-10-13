## Compiled from source

### Basic Invocation
Once ChronusQ has been compile and installed, running a job is very simple. Just run the following on your command line where `molecule.inp` is your input file:
```
chronusq molecule.inp
```

If you have built but have not installed ChronusQ, there is a symlink created to the executable in the root of your build directory. To use this, replace `chronusq` with `./chronusq`.

### Reading in from previous job
Let's say we want to run ChronusQ using an SCF result from a previous calculation, with the old density matrix. In the  new input file `molecule_new.inp` we can add the following keyword to the `[SCF]` section:
```
[SCF]
guess = readden
```
Now all we have to do is specify the old `.bin` file upon invocation of ChronusQ like so:
```
chronusq -i molecule_new.inp -z molecule_old.bin
```

### Command line flags

Each of these flags should be followed with a space, then the name of the file expected.

| Flag | Description |
| ---- | ----------- |
| `-i` | Input file |
| `-o` | Output file |
| `-b` | Binary file |
| `-z` | Old binary file to copy |
| `-s` | Formatted checkpoint file |

Using a combination of these flags, you can customize where you want any of your output to go. This can be particularly helpful if you want to redirect the binary file or output file to local scratch space on a cluster. For example:
```
chronusq -i molecule.inp -b /tmp/molecule.bin -o /tmp/molecule.out
```

<br></br>
## Using Docker


_Coming Soon!_