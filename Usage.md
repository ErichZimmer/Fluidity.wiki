### Workflow
1. Press »File« then »load images«. 
Select some image pairs (Ctrl + Shift for multiple).

2. Click on the links in the image list to view the imported 
images and press »Apply frequencing« to load the images
into the GUI.

3. Walk through the drop-down-menues in »Pre-processing«
and »Analysis« and edit the parameters.

4. Calibrate your images or results with the »Calibration« 
drop-down menu.
       
5. Press the »Analyze all frame(s)« butten to 
start the processing chain. Analyzing the current frame 
saves the correlation matix for further analysis.
    
6. Validate/modify your results with the »Post processing« 
drop-down menu.
    
7. Inspect the results by clicking on the links in the frame-list
on the right.
Use the »Data exploration« drop-down menu for changing
the plot parameters.

8. Re-evaluate images if needed (results are automatically
deleted) with new information/parameters.

9. Export results in ASCI-II

### Creating new variables
Open the script OpenPivParams.py or any file in the AddIns folder. Find the method __init__() or variables. There, you find a variable, called default of type dict. All widgets like checkboxes, text entries, and option menus are created based on the content of this dictionary.

By adding a dictionary element, you add a variable. A corresponding widget is automatically created. Example:
```python
'corr_window_x':           # key
     [3020,                # index
     'int',                # type
     32,                   # value
     (8, 16, 32, 64, 128), # hints
     'window size',        # label
     'Size in pixel.'],    # help
```
In OpenPivGui.py, you access the value of this variable via self.p['corr_window']. Here, p is the instance name of an OpenPivParams object. Typing:
```python
print(self.p['corr_window'])
```
will thus result in:
```python
32
```
The other fields are used for widget creation:

- index: An index of 3xxx will place the widget on the index (»PIV«).
- type:
   - None: Creates a new notebook rider.

   - labelframe: creates a labeled frame

   - label: creates a label

   - h-spacer: creates horizontal spacer 

   - button_static_c: creates single button 

   - button_static_c2: creates two buttons

   - bool: A checkbox will be created.

   - str[]: Creates a listbox.

   - text: Provides a text area.

   - float, int, str: An entry widget will be created.

- hints: If hints is not None, an option menu is provided with hints (tuple) as options.

- label: The label next to the manipulation widget.

- help: The content of this field will pop up as a tooltip, when the mouse is moved over the widget.