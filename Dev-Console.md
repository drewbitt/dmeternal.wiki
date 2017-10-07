Using [pyconsole](https://www.pygame.org/project/287/541)

If you download pyconsole you can look at its test files to see syntax

Using the console:
	Command Syntax:
		<command-name> <arg1> <arg2> <arg3> ... <argn>
		ex: "help clear" prints the help information for the function clear
		
	Variable Syntax:
		$<variable-name>
		$<variable-name> = <value>
		ex: $x 				Just print the value of x
			$x = 100		Set x equal to 100

Programming the console:
You can edit the pyconsole.cfg file for some things. You will also need to edit the pyconsole.Console command (in exploration) to add functions / key calls if you'd like. Definining functions goes something like this:

```python
 def polygon(pointlist, color=[0,0,0], width=0):
        '''\
	Call pygame.draw.polygon
	Parameters:
		pointlist - list of vertices
		color - Line color in RGB format
		width - Line thickness 
	'''
	pygame.draw.polygon(Draw_Screen, color, pointlist, width)
```
and you would add functions to the console object through `pyconsole.Console(screen, size, functions={"polygon":polygon}`

Again, look at pyconsole README, test.py, and test_functions.py under the pyconsole download files. 

