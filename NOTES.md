# Notes

## Reflection (five sentences)

TODO: what was easier or harder with the table than with the original `match`, and what a bug in the
table would look like in play. Add one sentence on how the recursive `contains` differs from
a loop that does the same job.
Using the table was easier because going from the 8 rooms that we originally had to 20 only meant that I had to add more rows of numbers, the old one needed a new line of code for every room that was done. It was harder to remember room numbers start at 1 but the table started counting at 0, so I had to subtract 1 or room 1 would show the wrong exits which would cause room 20 to crash. If I were to make a typo on the table, I would notice that a tunnel would only go one way (I couldn't go back) or an exit wouldn't take me to the right room, the symmetry test that I was given would detect when I was in the wrong room. The recursive 'contains' checks the first item in the list, then checks each other item in it individually until the list has been fully check, the loop would go through the entire list in one go.
