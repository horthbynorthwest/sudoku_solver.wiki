# The Solve Method

This method is broken into two sections:
* The have we solved it logic
* The for loop with backtracking alogrithm

### Have we solved it?

To begin with we need to know whether the board we've passed into our solve method is, well, solved or not. 
```python
def solve(board):
    find = find_empty(board)
    if not find:
        return True
    else:
        row, col = find
```
This simple if statement simply checks to see if we have any empty spaces on board by calling the ``find_empty`` method.

If there are no empty spaces then we can return ``True`` as the board is complete and therefore solved! If not, we're setting row and col to the value of what our ``find_empty`` method has given us.

### Backtracking Algorithm

For this section we need our old friend, for loop.

```python
    for i in range(1,10):
        if valid(board, i, (row, col)):
            board[row][col] = i

            if solve(board):
                return True

            board[row][col] = 0

    return False
```

Here we are saying we want to loop through all the values between 1 and 9 (remember this isn't inclusive of 10!). For each of these numbers we're calling the ``valid`` method to see if that number works and presents us with a possible solution. 

Next, if the number is valid, we then call the ``solve`` method inside itself to see if the next number works and so on and so on. Once we hit the last number that's valid and has been inputted the last call of ``solve`` will return ``True`` and break us out of the loop.

However, what happens if we can't continue to solve this solution? Well, we reset the number to 0 and within the for loop try again with a different number until we get a solution that works! 

I added ``print(board)`` just before the for loop to help visualise each step the algorithm is taking.


![image](https://user-images.githubusercontent.com/71782749/108374202-9d4f9a80-71f8-11eb-944f-45ea3b029cb9.png)



We can see that the first 0 is first attempted with the value of 3. This stays, our next 0 is assigned the value of 9 but then disaster strikes, no valid value can be assigned to the next 0.

Because 9 is the highest and last value of the loop we also have to assign that value to zero and start again. This time it assigns it 5, the next 0 is assigned 3, the next 9 and the last value of the first array is assigned 6.

This logic continues until every single 0 is replaced with a proper value!

