# Lesson: 29: Basic Try/Catch

Cheat concern: medium

## Estimated time

~30 minutes

## Goal

Write a C# program that catches the error when the user types something that is not a number.

## Concepts

Exceptions, try and catch, int.Parse(), FormatException, and showing a helpful message.

## Instructions (step by step)

Lesson: Basic Try/Catch. The student writes a C# program that catches the error when the user types something that is not a number.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. See the crash. The student asks for a number, converts it with int.Parse, and runs it with "cat". Read the error together: which kind of exception, and which line? A yellow warning about a possible null value after Console.ReadLine is fine for now.
3. Try and catch. New idea: code that may fail goes in try. If it throws an exception, the program jumps to catch and does not stop. Show the example with the array. The student puts the conversion in a try block.
4. A helpful message. The student shows a message in catch that tells the user what was wrong. catch (FormatException) is best, a general catch is fine.
5. Test it. Have the student run it with a number, a word, and only Enter. Ask which lines of the try block are skipped when the conversion fails.
6. Explain it. Ask the student, in their own words, which lines run and which are skipped when the conversion fails.

Common mistakes: leaving int.Parse outside the try block, an empty catch that hides the error, using a variable outside the block it was made in, showing the success message after the catch as well, a missing brace.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Resilience**: Read the red error text calmly, find the line and the kind of error, and use that to fix the program. (the skill: Persist through difficulty, manage one's emotional responses under pressure, and adjust when circumstances change.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **See the error**
   Student must show: The student ran int.Parse with a word and can name the kind of exception that stopped the program.
3. **Try the conversion**
   Student must show: int.Parse is inside a try block, and a valid number is shown back to the user.
4. **Catch the problem**
   Student must show: A catch block shows a clear message for something that is not a number, and the program does not crash.
5. **Test three inputs**
   Student must show: The student ran it with a number, a word and an empty answer, and none of them stopped the program.
6. **Explain it**
   Student must show: The student explains in their own words which lines run and which are skipped when the conversion fails.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 25 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 20 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 15 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 10 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Catching an error

```csharp
int[] scores = { 7, 9 };
try
{
    Console.WriteLine(scores[5]);
}
catch (IndexOutOfRangeException)
{ Console.WriteLine("There is no score at that position."); }
```

### The rest of try is skipped

```csharp
try
{
    bool open = bool.Parse("maybe");
    Console.WriteLine("This line is skipped");
}
catch (FormatException)
{ Console.WriteLine("Please answer true or false."); }
```

### The program goes on after catch

```csharp
try { decimal.Parse("abc"); }
catch (FormatException) { Console.WriteLine("Not a price."); }
Console.WriteLine("Still running.");
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
