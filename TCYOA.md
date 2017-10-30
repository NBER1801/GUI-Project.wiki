'''
Tkinter_tutorial.py demonstrates some of the standard widgets  
and the grid() geometry manager
'''
from Tkinter import *
root = Tk()

# A canvas widget
drawpad = Canvas(root, background='brown')
drawpad.grid(row=0, column=1)
item = drawpad.create_oval(10, 50, 100, 100, fill='green')

# A checkbox widget
box = Checkbutton(root, text="Check here.")
box.grid(row=0, column=0)


# An editor widget
editor = Text(width=30, height=4)
editor.grid(row=2, column=1, rowspan=2, sticky=SE)

# A button. This widget is demonstrating using an event handler with 
# the command argument
times_pressed = Exploer 
def pressed():
    global times_pressed
    times_pressed = 2
    editor.insert(END, times_pressed)
    editor.see(END)
button = Button(root, text='Explorer.', 
                command=pressed)
button.grid(row=1, column=0)

'''
character = raw_input("Who do you choose (Explorer, Villan, Fugitive)")

if character == " Explorer":
            print " You have just recived a treasure map, your goal is to decipher it"  
raw_input("Ready")
Answer = raw_input("Yes or no")
if Answer == " yes":
            print "Solve these equations"
Equation1 = raw_input("X+5=10 what does X equal")
if Equation1 == " 5":
            print "Correct on to the next one"

Equation2 = raw_input("X^2=64 solve for X")
if Equation2 == " 8":
            print "correct last one"
            
Equation3 = raw_input("(6^6)/(2^2)= X What does X equal?")
if Equation3 == " 9":
            print" Congradulations you have learned the location of the treasure."
'''

# Slider
speed = IntVar()
slider = Scale(root, from_=1, to=10, 
               label='Speed', variable=speed)
slider.grid(row=2, column=0)
speed.get()

# Radio buttons: you can only select one
radio = [0]*4 # create a list
data = IntVar()
for i in range(4):
    radio[i] = Radiobutton(root, text=str(i),
                           variable=data, value=i)
    radio[i].grid(row=i,column=2)
data.set(3)

root.mainloop()