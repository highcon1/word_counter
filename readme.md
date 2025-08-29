1. Decalare the 3 variables to hold the count of all the characters (variable as length), words (variable as word), and vowels (variable as vowel).
2. Also create a varible to hold each character (ch) in the sentence.
3. initialize the variable length and vowels as 0 while for words we set it to 1 because of the last word which is not followed by a space.
4. Read the ch and begin a while loop with the condition that it is not a "."
4-ii. As long as the condition in 4 holds true, 1 should be added to the length
4-iii. A condition to check the character ch that is read is a space and if true, word count should increase by 1 and if false, go to the next step.
4-iv. A condition to check the if the ch read is a vowel and if true, vowel count should increase by 1. and if false, go no the next character until it the character read is "."
5. increase the length count by 1 because we also need to treat the "." as a character.
6. Print out the length count for character, word for word counts, and vowel for vowel counts.