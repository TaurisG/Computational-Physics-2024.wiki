Welcome to the Computational-Physics-2024 wiki!


We made a function

```python



def lucky7(test_num):
  if test_num > 10:
    print("Number Too Large")
    return 99
  elif test_num < 1:
    print("Number Too Small")
    return -99
  elif test_num == 7:
    print("Lucky Guess")
    return 1
  else:
    print("Better Luck Next Time")
    return 0
  
```