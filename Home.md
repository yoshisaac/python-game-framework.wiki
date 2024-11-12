# The python-game-framework wiki

## Methods of the `game_framework` class

### Constructor
```python
game_framework()
```
<p>&emsp;&emsp;&emsp;Returns a <code>game_framework</code> object.</p>
<br>

### Create window
Creates a window.  
```python
spawn_window(width:int, height:int, resizable:bool=False, title:str="")
```
<p>&emsp;&emsp;&emsp;Returns nothing.</p>
<br>

### Kill program
About the same as calling `exit()`, but will properly clean up the window.  
```python
stop_game()
```
<p>&emsp;&emsp;&emsp;Returns nothing.</p>
<br>

### Get window resolution
```python
window_resolution()
```
<p>&emsp;&emsp;&emsp;Returns <code>(x:int,y:int)</code></p>
<br>

### Get key state
Takes a string of length one, a single character.
```python
is_key_down(key:str)
```
<p>&emsp;&emsp;&emsp;Returns <code>bool</code></p>
<br>

### Create line object
```python
create_line(x1:int, y1:int, x2:int, y2:int, color:int=[0,0,0], width:int=2, style:str="solid")
```