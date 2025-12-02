# Python Utility 

## Description
A lightweight Python module implementing a collection of foundational utility functions, including custom versions of `map`, `filter`, `zip`, and `enumerate`, along with numerical helpers such as Euclidean distance and arithmetic mean.  
These functions were written from scratch to deepen understanding of Python’s iteration model, functional programming patterns, and list comprehensions.

This project demonstrates how common Python behaviors can be reconstructed manually, providing insight into how higher-order utilities operate behind the scenes.


**Maps:** 

<img src="https://github.com/YennyYing/datac882_maps/blob/main/maps.png">

## Author
Yuan Ying  

## Date
05/01/2025  

---

## How It's Made:

**Tech used:** Python, list comprehensions, lambda functions, dictionary operations, functional programming concepts

This module reimplements several core Python utilities to illustrate their internal logic:

- `map_and_filter` replicates the combined behavior of mapping and filtering using a single list comprehension.
- `key_of_min_value` identifies the dictionary key associated with the minimum value by using a custom `key` function in `min()`.
- A custom version of `zip` aligns multiple sequences based on their shortest shared length.
- A simplified `enumerate` returns index–value pairs starting from an adjustable offset.
- `distance` computes Euclidean distance between two 2D points.
- `mean` returns the arithmetic mean with built-in input validation.

The project emphasizes algorithmic clarity and manually reconstructing features usually hidden inside Python built-ins.

## Features
- Custom map + filter operation  
- Dictionary minimum-value key selection  
- Manual implementation of Python’s `zip`  
- Manual implementation of Python’s `enumerate`  
- Euclidean distance calculation for coordinate pairs  
- Arithmetic mean of numeric sequences  
- Clean, readable implementations for teaching Python fundamentals  

---

## Lessons Learned:
Throughout the development of this project, I gained valuable experience in reconstructing common Python utilities and understanding how built-in iteration tools work under the hood. One key lesson was recognizing how list comprehensions and higher-order functions can be combined to write concise yet expressive code. I also learned the importance of handling edge cases carefully—such as validating input lengths and designing functions that behave consistently across different types of sequences.

This project strengthened my skills in functional programming, dictionary operations, and writing clear algorithmic logic in Python. Most importantly, it taught me how to decompose common language features into simple, reusable components that improve both readability and understanding of Python’s internal behaviors.
