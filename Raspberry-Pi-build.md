![PyCAM rpi](https://user-images.githubusercontent.com/901376/82529777-a4dff700-9b33-11ea-9a34-a2799123e0e9.png)
## To build PyCAM ##
First build PyCAD https://github.com/danheeks/PyCAD/blob/master/README.md
### Fetch sources ###
At the same folder level as PyCAD, so that it can do sys.path.append and import all the PyCAD python files.
```
git clone https://github.com/danheeks/PyCAM.git
```

### build CAM python module ###
```
cd PyCAM/CAM
mkdir build
cd build
cmake ..
make
cd ../../
cp CAM/build/cam.so ./
```

### run it ###
```
python3 test.py
```