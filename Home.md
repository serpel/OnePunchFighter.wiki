
## Dev environment

### Linux 

**Step 1:**  Install devepencies
```sh
sudo apt-get install build-essential 
```

**Step 2:**  Clone the repository
```sh
git clone https://github.com/serpel/OnePunchFighter
cd OnePunchFighter
```

**Step 3:**  Create the rosalila engine dir
```sh
mkdir rosalila
cd rosalila
git clone https://github.com/Rosalila/RosalilaEngine
```

**Step 4:**  Build rosalila engine
```sh
cd rosalila
make
```

**Step 5:**  Build OnePunchFighter
```sh
cd ..
make
```

**Step 6:**  Run 
```sh
./Footsies
```

## Contributing

```sh
Fork it

Create your feature branch (git checkout -b my-new-feature)

Commit your changes (git commit -am 'Add some feature')

Push to the branch (git push origin my-new-feature)

Create a new Pull Request
```