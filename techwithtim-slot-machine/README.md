# Slot Machine

## About
- Video: [Learn JavaScript With This ONE Project!](https://www.youtube.com/watch?v=E3XxeE7NF30)
- Instructor: [Tech With Tim](https://www.youtube.com/@TechWithTim)

## Setup
- `npm init`
- `npm install prompt-sync`

## Gameplay
- Create a slot machine with dynamic rows and cols (reels)
  - Each reel has a list of symbols that could go in it
  - Each symbol has a different multiplier for payout
- User deposits money.  Keep a running total:
  - Subtract bet amount (bet per line * lines)
  - Add winnings (bet per line * multiplier) for each line won
- User inputs how many lines to bet
  - Ex: If you bet 2 lines, it'll check the first 2 lines only
  - You win on a line if all symbols in the row match
- User inputs how much to bet per line

## Notes
- String/Number conversions
  - `parseFloat(strNum)` string -> float
  - `num.toString()` OR `String(num)` float -> string
- Variable declarations:
  - `const` doesn't change
    - Array is a reference data type, can manipulate what's inside, without changing reference to array
    - `const` prevents reassignment of variable, NOT mutation of array.  `const symbols = [];`, then using `symbols.push()` is ok
  - `let` allows changes
- Arrays:
  - `arr.push(val)`  Add item
  - `arr.pop()`  Remove last item
  - `const arr2 = [...arr1];`  Copy array
  - `arr.splice(startIndex, deleteCount);`  (2, 1) would remove the 3rd item
  - Iterate:
    - Array indexes (keys):
      - `for (let idx = 0; idx < arr.length; idx++) {}`
      - `for (const idx of arr.keys())`
    - Array values:
      - `for (const value of arr)`
    - Both array indexes and values:
      - `arr.forEach((value, index, arr) => {});`  index and arr are optional.  You can also change any of the `for...of` to `.forEach()`
      - `for (const [idx, value] of arr.entries())`
- Objects:
  - Iterate:
    - `for (const key of Object.keys(obj))`  Object keys
    - `for (const value of Object.values(obj))`  Object values
    - `for (const [key, value] of Object.entries(obj))`  Both object keys and values
- Generate random number:
  - `Math.floor(Math.random() * arr.length);`  Between 0 and (arr.length - 1)
  - `Math.floor(Math.random() * (max - min + 1)) + min`  Between min and max
- Looping:
  - Use  `while (true) {}` and break out with `return` or `break` to prompt until valid response received