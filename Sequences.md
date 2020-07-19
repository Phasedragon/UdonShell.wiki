Sequences can be constructed by separating multiple functions with a semicolon (;)


Example: launch everyone into the air and apply low gravity:

`velocity @a 0,5,0; gravity @a 0.1`


To add a delay between a function and a sequence, you can use the wait function.

Example: launch yourself into the air and half a second later, launch yourself forward

`velocity 0,10,0; wait 0.5; velocity #0,0,20`