# Tanya's Notes

## First-Time Setup
```
git clone https://github.com/GobySoft/lamss3
cd lamss3
./init.sh
lamss toolbox activate icex
lamss dependencies install
lamss build -D LAMSS_HYDROMAN_REPOSITORY=https://github.com/HydroMAN-MIT/HydroMAN.git
lamss mission sim icex20
```
Test if it worked:
```
lamss b --test
```
Note: Make sure you're only using Goby 3.9

## Starting the Program

```
cd lamss3
./init.sh
```

## Start and Stop a Mission

Start a mission:
```
lamss toolbox activate <required toolbox name>
lamss build (include the link the HydroMAN repo if needed for this build)
lamss mission sim <mission name>
```

Stop a mission:
```
lamss mission stop <mission name>
```

## Use the GUI

If it's the first time, install the dependencies:
```
lamss dep install
```

Activate the GUI:
```
lamss toolbox activate gui
```

Then start the mission.
