### [ [Home](https://github.com/cwgphillips/snippets/wiki/Home) ]

# gpiozero button press duration

```
from gpiozero import Button
import signal
import time

global button_start_time
global button_end_time
button_start_time: float
button_end_time: float
button_press_duration: float

def pressed(btn):
    global button_start_time
    print(f"button {btn.pin} was pressed")
    button_start_time = time.time()
    
def released(btn):
    global button_end_time, button_press_duration
    button_end_time = time.time()
    duration = button_end_time - button_start_time
    button_press_duration = duration
    print(f"button {btn.pin} was released and press for {duration}")

b5 = Button(5)
b5.when_pressed = pressed
b5.when_released = released

try:
    signal.pause()   
except KeyboardInterrupt:
    print("\nKeyboardInterrupt -- quitting")
    pass

```