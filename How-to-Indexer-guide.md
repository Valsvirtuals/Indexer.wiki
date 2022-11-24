# Itroduction & Disclaimer  
/!\ THIS IS STILL A PROTOTYPE /!\  
and thus some things are subject to change.  
it's far from perfect. it is not easy to make,  
and will takes some time to get it working! you've been warned.  
**i don't take any responsibility in your disapointment.**  

# want to build your own Indexer?

## Step 1) build ProtoGlove  
indexer is only a module that goes onto the ProtoGlove modular Prototyping platform  
This aproach allow for high modularity while being compatible with a very wide range of hand sizes.  
So you will need to make a [ProtoGlove](https://github.com/Valsvirtuals/ProtoGlove) first

here's a [Google spreadsheet](https://docs.google.com/spreadsheets/d/1oWjx9U01U8e45vOYeP7d888cRRkzjNNSkjrAy8YsBNY/edit?usp=sharing) to help you select only the parts needed for Indexer *(big thanks to Benevision for making this!)*

---

## Step 2) chose an Indexer configuration
every Indexer configuration names follow the [ProtoGlove module feature set naming convetion](https://github.com/Valsvirtuals/ProtoGlove/wiki/Protoglove-Module-feature-set-naming-convention)

- [C](https://github.com/Valsvirtuals/Indexer/wiki/Indexer-C)  
mono-curl only _(for knuckle elulation, Lucid glove prototype 3 equivalent)_  

- [CS](https://github.com/Valsvirtuals/Indexer/wiki/Indexer-CS)  
mono-curl + splay _(relatively low effort)_  

- [CF](https://github.com/Valsvirtuals/Indexer/wiki/Indexer-CF)  
mono-curl + force feedback _(Lucid glove prototype 4 equivalent)_  

- [CSF](https://github.com/Valsvirtuals/Indexer/wiki/Indexer-CSF)  
mono-curl + splay + force feedback _(current Flagship Indexer)_  

- [CC](https://github.com/Valsvirtuals/Indexer/wiki/Indexer-CC)  
**/!\ UNTESTED, EXPERIMENTAL**  
multi-curl only  

- [CCS](https://github.com/Valsvirtuals/Indexer/wiki/Indexer-CCS)  
**/!\ UNTESTED, EXPERIMENTAL**  
multi-curl + splay _(require analog multiplexers to make a fully founctional glove)_  

- [CCF](https://github.com/Valsvirtuals/Indexer/wiki/Indexer-CCF)  
**/!\ UNTESTED, EXPERIMENTAL**  
multi-curl + force feedback  

- [CCSF](https://github.com/Valsvirtuals/Indexer/wiki/Indexer-CCSF)  
**/!\ UNTESTED, EXPERIMENTAL**  
multi-curl + splay + force feedback _(top of the line Indexer, require analog multiplexers to make a fully founctional glove)_  

---

## Step 3) Source the materials  

[check the sourcing matrials wiki page](https://github.com/Valsvirtuals/Indexer/wiki/Sourcing-materials)  

---

## Step 4) build the modules  

link to the [video tutorial](https://www.youtube.com/watch?v=R4z_pNbKnNo)  

---

## Step 5) wiring  

[ESP32 wiring diagram](https://github.com/Valsvirtuals/Indexer/wiki/wiring-and-pinout)

---

## Step 6) Firmware  

[Installing Firmware](https://github.com/Valsvirtuals/Indexer/wiki/Instailng-firmware)

---

## Step 7) Enjoy your gloves! 😄

[here's a list of games known to be compatible with OpenGlove](https://github.com/LucidVR/opengloves-driver/wiki/Game-Compatibility-List)