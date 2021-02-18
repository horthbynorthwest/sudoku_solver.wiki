# Printing the board.

This method takes a multidimensional array and prints out an easy to read and recognisable sudoku board.

### Looping through the multidimensional array:
To do this we have to run a few for loops.
The first one is for the length of the multidimensional array (i.e. how many rows does the Sudoku board have).

We want to be printing a dashed line in between every 3 rows and we do this by :

```python  
for i in range(len(bo)):
  if i % 3 == 0 and i != 0:
    print("- - - - - - - - - - - - - ")
```

This is basically saying that if we are on either the 3rd or 6th lines (but not zero!) that we want to print out the dashed line.

To print the vertical lines after lines 3 and 6 we need to put another for loop but this time *inside* the above for loop.

```python
for i in range(len(bo)):
    if i % 3 == 0 and i != 0:
        print("- - - - - - - - - - - - - ")

    for j in range(len(bo[0])):
        if j % 3 == 0 and j != 0:
            print(" | ", end="")
```

Similarly to the first for loop, this is saying that for the range of the length of the first array (i.e. 9 numbers) that we want to print out a dashed vertical line after the 3rd and the 6th numbers. The added ```end=""``` is important as it tells the code to stay on that line and continue rather than starting onto the next line. Without this we would end up with something that looks like this:

<img width="221" alt="Screenshot 2021-02-18 at 11 08 53" src="https://user-images.githubusercontent.com/71782749/108348439-b432c480-71d9-11eb-8db6-77ffc82f03e5.png">

You'll notice that we haven't printed the numbers anywhere yet (even though the screenshot above has them in) so we need to do that next. This will also sit inside the original for loop.

The final code for this method looks like this:
```python
def print_board(bo):
    for i in range(len(bo)):
        if i % 3 == 0 and i != 0:
            print("- - - - - - - - - - - - - ")

        for j in range(len(bo[0])):
            if j % 3 == 0 and j != 0:
                print(" | ", end="")

            if j == 8:
                print(bo[i][j])
            else:
                print(str(bo[i][j]) + " ", end="")
```

What this is doing is saying that if we're on the last number (position 8) that we want to print out the last number in the current row and then move on to the next row.
The rest of the time we want to stay on our current row, which is why we have the same ``end=""`` as in the previous for loop

If we call this method we get the following:

![image](https://user-images.githubusercontent.com/71782749/108349186-987bee00-71da-11eb-91cf-aed3dd2dff64.png)
