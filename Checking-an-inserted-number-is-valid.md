# How the def valid method works

So we've returned the co-ordinates to an empty number which we need to try and solve. How do we check to see if the number we're inputting is valid?

#### Our valid method takes 3 arguments:
* the board we are trying to solve
* the number we are inserting into that square
* the position as a tuple of the empty square (remember this is being passed in as row, column!)

#### Checking the Row
First lets check the row that we've inputted our number into.

First thing that we need is a for loop.

```python
def valid(board, num, pos):
    # Check row
    for i in range(len(board[0])):
        if board[pos[0]][i] == num and pos[1] != i:
            return False
```
Things to remember:
pos[0] = row number
pos[1] = column number

The loop is only for the length of the first array i.e. positions 0-8

We are then checking if for that row if any other number equals the number we've inserted (we're telling the loop to ignore the number we've just inserted with ``and pos[1] !=i`` remember this is the column number we've passed in)

If any number on this row does equal the number we've inserted then we return ``False`` as the solution is not viable 

Next let's check the columns.

In the same method as above we use the same logic in another loop. 
```python
    # Check column
    for i in range(len(board)):
        if board[i][pos[1]] == num and pos[0] != i:
            return False
```

This is doing the exact same thing as the row logic, except that you'll notice the positions have been switched and we're telling the loop to go down the arrays, not along.

The more complex section of this method is checking that the number hasn't ben entered in to the square. We have to set up that logic before our final loop.

```python
    box_x = pos[1] // 3
    box_y = pos[0] // 3
```
Here we're finding out which horizontal group of 3 our blank number sits in (box_x) and which vertical group of 3 it sits in (box_y)

With these positions figured out we can now write a loop to go through and check the square that we're in.

```python
    for i in range(box_y*3, box_y*3 + 3):
        for j in range(box_x * 3, box_x*3 + 3):
            if board[i][j] == num and (i,j) != pos:
                return False
```

Here we are multiplying the box value by 3 to give us the x and y positions of the whole grid. 
i.e. square with x position = 1 and y position = 0 will be the top middle square so we have to multiply by 3 to get the correct x starting value of the top array.

To get the end of the range we need to add 3 to that position, we add one more than necessary as the for loop will stop one before the end.

Now the logic check is the same as the row and column checks happening above. If the number we have inputted exists anywhere with in the square except where we entered it, we return ``False``

#### Returning True

We need to add a last line to this method which returns ``True`` if we pass through all of these checks, which essentially says that the number we have place in that position currently gives us a solvable solution.

The full method looks like
```python
def valid(board, num, pos):
    # Check row
    for i in range(len(board[0])):
        if board[pos[0]][i] == num and pos[1] != i:
            return False

    # Check column
    for i in range(len(board)):
        if board[i][pos[1]] == num and pos[0] != i:
            return False

    # Check box
    box_x = pos[1] // 3
    box_y = pos[0] // 3

    for i in range(box_y*3, box_y*3 + 3):
        for j in range(box_x * 3, box_x*3 + 3):
            if board[i][j] == num and (i,j) != pos:
                return False

    return True
```