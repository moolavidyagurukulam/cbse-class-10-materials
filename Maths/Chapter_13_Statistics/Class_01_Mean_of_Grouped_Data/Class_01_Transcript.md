# YouTube Transcript, Class 10 Maths, Chapter 13, Class 1: Mean of Grouped Data
**Type:** YouTube Transcript / Subtitles (Proper Maths Spellings)
**Synced With:** `Class_01_Mean_of_Grouped_Data.html` (12 Slides)

### Slide 1: Welcome! Why Do We Need Grouped Data?
Hello everyone, and welcome to Real Knowledge! Today we are starting Class 10 Maths, Chapter 13, Statistics, and this is Class 1, Mean of Grouped Data. Note that for the 2025 to 2027 rationalized CBSE syllabus, Ogive graphs are completely deleted, so we can focus 100 percent of our energy on Mean, Mode, Median, Missing Frequencies, and the Empirical Formula!

Let us start with a simple question. Suppose only 5 students take a test and score 10, 20, 30, 40, and 50. How do you find the Mean? Easy! Add them up: 10 plus 20 plus 30 plus 40 plus 50 equals 150, divided by 5 equals 30!

Now imagine 500 students take the board exam! Nobody wants to add 500 separate numbers! So we group the marks into class intervals like 0 to 20, 20 to 40, and 40 to 60. Wait a second: if 80 students scored somewhere between 0 and 20, we do not know their exact individual marks! So we make one smart golden assumption: every observation in a class interval is centred at its midpoint, which we call the **Class Mark**, written as x sub i! For 0 to 20, the midpoint is 10. For 20 to 40, it is 30. For 40 to 60, it is 50!

### Slide 2: Class Mark, Class Size, and Continuous vs Discontinuous
Before we touch any textbook question, let us master two definitions and one famous banana peel!

First, **Class Mark**, x sub i, equals Lower Limit plus Upper Limit, whole divided by 2. For the class 20 to 40, add 20 plus 40 to get 60, divide by 2, and you get **30**! Second, **Class Size**, h, equals Upper Limit minus Lower Limit, so 40 minus 20 equals **20**.

Now watch out for the **Discontinuous or Inclusive Class Trap**! Look at the table on the right: 1 to 10, and then 11 to 20! Notice there is a gap between 10 and 11! Students blindly subtract 20 minus 11 and write h equals 9, and lose full marks! Here is how to fix any inclusive table: find the gap, 11 minus 10 equals 1. Take half of the gap, which is **0.5**. Now subtract 0.5 from every lower limit and add 0.5 to every upper limit! So 1 to 10 becomes **0.5 to 10.5**, and 11 to 20 becomes **10.5 to 20.5**! Now subtract: 20.5 minus 10.5 equals **10**, NOT 9! And here is a cool bonus: the Class Mark x sub i stays the exact same, because 1 plus 10 divided by 2 is 5.5, and 0.5 plus 10.5 divided by 2 is also 5.5!

### Slide 3: The 3 Methods to Find Mean and When to Use Which
In Class 10 Statistics, you have three superpowers to find the Mean of grouped data, and all three ALWAYS give the exact same answer!

Method 1 is the **Direct Method**: Mean equals summation of f sub i times x sub i, divided by summation of f sub i. Use this when x sub i and f sub i are small, friendly numbers!

Method 2 is the **Assumed Mean Method**: Mean equals a plus summation of f sub i times d sub i, divided by summation of f sub i, where d sub i equals x sub i minus a. Use this when x sub i values are large, like 510 and 530. Pick a middle x sub i as your assumed mean **a**, and watch the numbers shrink!

Method 3 is the **Step-Deviation Method**: Mean equals a plus summation of f sub i times u sub i, divided by summation of f sub i, whole multiplied by h, where u sub i equals x sub i minus a, whole divided by h. This is the ultimate shortcut whenever all class intervals have equal width h! It shrinks giant numbers down to minus 2, minus 1, 0, 1, and 2!

### Slide 4: Easy Level, Exercise 13.1 Q1, Direct Method
Let us solve Exercise 13.1 Question 1 step by step! A survey of 20 houses records the number of plants per house from 0 to 2 up to 12 to 14. Since the numbers are small, let us use the **Direct Method**!

First, find the Class Mark x sub i for each row: 0 to 2 gives 1, 2 to 4 gives 3, 4 to 6 gives 5, 6 to 8 gives 7, 8 to 10 gives 9, 10 to 12 gives 11, and 12 to 14 gives 13.

Next, multiply f sub i times x sub i row by row: 1 times 1 is 1. 2 times 3 is 6. 1 times 5 is 5. 5 times 7 is 35. 6 times 9 is 54. 2 times 11 is 22. And 3 times 13 is 39.

Now add the frequencies: 1 plus 2 plus 1 plus 5 plus 6 plus 2 plus 3 equals **20**. Add the f sub i x sub i column: 1 plus 6 plus 5 plus 35 plus 54 plus 22 plus 39 equals **162**. Apply the formula: Mean equals 162 divided by 20, which simplifies to 81 divided by 10, giving **8.1 plants per house**!

### Slide 5: Medium Level, Exercise 13.1 Q2, Assumed Mean Method
Now look at Exercise 13.1 Question 2: find the mean daily wages of 50 workers! Look at the wages: 500 to 520, 520 to 540, all the way to 580 to 600. Multiplying 510 by 12 and 590 by 10 in the Direct Method is messy, so let us bring in the **Assumed Mean Method**!

First, write the Class Marks x sub i: 510, 530, 550, 570, and 590. Pick the middle value **a equals 550**!

Now compute d sub i equals x sub i minus 550 for each row: 510 minus 550 is minus 40. 530 minus 550 is minus 20. 550 minus 550 is 0. 570 minus 550 is plus 20. And 590 minus 550 is plus 40.

Multiply f sub i times d sub i: 12 times minus 40 is minus 480. 14 times minus 20 is minus 280. 8 times 0 is 0. 6 times 20 is plus 120. And 10 times 40 is plus 400. Add the negative numbers first: minus 480 minus 280 equals minus 760. Add the positive numbers: 120 plus 400 equals 520. Combine them: minus 760 plus 520 equals **minus 240**!

Substitute into the formula: Mean equals 550 plus minus 240 divided by 50. Cancel a zero: 24 divided by 5 is 4.8. So 550 minus 4.8 equals **545.20 rupees**!

### Slide 6: Medium Level, Exercise 13.1 Q6, Step-Deviation Method
Now let us unlock the fastest weapon in Statistics: the **Step-Deviation Method** on Exercise 13.1 Question 6! We need the mean daily expenditure on food of 25 households.

Write the Class Marks x sub i: 125, 175, 225, 275, and 325. Pick the middle value **a equals 225**, and notice the class size is **h equals 50**!

Compute u sub i equals x sub i minus 225, whole divided by 50: we get minus 2, minus 1, 0, plus 1, and plus 2! Look how tiny those numbers are!

Multiply f sub i times u sub i: 4 times minus 2 is minus 8. 5 times minus 1 is minus 5. 12 times 0 is 0. 2 times 1 is plus 2. And 2 times 2 is plus 4. Sum them up: minus 8 minus 5 is minus 13, plus 2 plus 4 is plus 6, so minus 13 plus 6 equals **minus 7**!

Plug into the Step-Deviation formula: Mean equals 225 plus minus 7 divided by 25, whole times 50. Cancel 50 divided by 25 to get 2! So minus 7 times 2 is minus 14, and 225 minus 14 equals **211 rupees**! Zero heavy multiplication!

### Slide 7: Hard 5-Mark HOTS, Exercise 13.1 Q3, Missing Frequency
Here comes a classic 5-mark board exam favorite: Exercise 13.1 Question 3! The mean pocket allowance is given as **18 rupees**, and we must find the missing frequency **f** in the 19 to 21 class!

First, compute all Class Marks x sub i: 12, 14, 16, 18, 20, 22, and 24.

Now multiply f sub i times x sub i carefully, and keep the term with **f** separate! 7 times 12 is 84. 6 times 14 is 84. 9 times 16 is 144. 13 times 18 is 234. f times 20 is **20f**. 5 times 22 is 110. And 4 times 24 is 96.

Add the known frequencies: 7 plus 6 plus 9 plus 13 plus 5 plus 4 equals 44, so total frequency is **44 plus f**. Add the known f sub i x sub i numbers: 84 plus 84 plus 144 plus 234 plus 110 plus 96 equals 752, so total is **752 plus 20f**!

Set up the Mean equation: 18 equals 752 plus 20f, whole divided by 44 plus f. Cross-multiply: 18 times 44 plus f equals 752 plus 20f. Expand the left side: 18 times 44 is **792**, so 792 plus 18f equals 752 plus 20f. Subtract 752 from 792 to get 40, and subtract 18f from 20f to get 2f. So 40 equals 2f, which gives **f equals 20**!

### Slide 8: Very Hard Trap, Mean of Discontinuous Classes
Let us test our discontinuous class rule in a full Mean problem! Suppose the classes are 1 to 10, 11 to 20, 21 to 30, and 31 to 40, with frequencies 3, 7, 6, and 4.

Step 1: convert to continuous classes by subtracting 0.5 from lower limits and adding 0.5 to upper limits: 0.5 to 10.5, 10.5 to 20.5, 20.5 to 30.5, and 30.5 to 40.5. Look at the true class size **h**: 10.5 minus 0.5 equals **10**, NOT 9!

Step 2: find the Class Marks x sub i: 5.5, 15.5, 25.5, and 35.5. Pick **a equals 15.5**! Since h equals 10, u sub i values are minus 1, 0, plus 1, and plus 2!

Multiply f sub i times u sub i: 3 times minus 1 is minus 3. 7 times 0 is 0. 6 times 1 is 6. 4 times 2 is 8. Sum them up: minus 3 plus 6 plus 8 equals **11**. Total frequency is 3 plus 7 plus 6 plus 4 equals **20**. Now apply Step-Deviation: Mean equals 15.5 plus 11 divided by 20, times 10. 10 divided by 20 is one-half, so 11 divided by 2 is 5.5! Finally, 15.5 plus 5.5 equals **21**!

### Slide 9: 1-Mark MCQ and Assertion-Reason Banana Peels
Before your practice round, let us disarm three famous 1-mark traps and one Assertion-Reason question!

Trap 1: for the class 15 to 25, what is the Class Mark? It is 15 plus 25 divided by 2, which is **20**, NOT 25 minus 15 equals 10! Always add and divide by 2 for Class Mark!

Trap 2: in the Assumed Mean formula, d sub i equals x sub i minus a, where **a** is the assumed mean chosen from x sub i.

Trap 3: what is the sum of deviations of all observations from their actual mean? That is always **zero**! Positive deviations and negative deviations cancel out completely!

Now look at the Assertion-Reason question: Assertion A says, for classes 1 to 5 and 6 to 10, the class size h is 5. Is that true? Yes! Reason R says, continuous boundaries are 0.5 to 5.5 and 5.5 to 10.5, so h equals 5.5 minus 0.5 equals 5. Is R true, and does it explain A? Yes! So Option A wins!

### Slide 10: Your Turn! Pause and Solve All 4 Questions
Alright, champion, pause the video right here and solve all four questions honestly in your notebook!

Question 1, Easy: for inclusive classes 21 to 30 and 31 to 40, find the Class Mark of 21 to 30 and the true class size h.

Question 2, Medium: find the Mean by Direct Method for 0 to 10 with frequency 3, 10 to 20 with frequency 5, and 20 to 30 with frequency 2.

Question 3, Hard: using Step-Deviation with a equals 25 and h equals 10, find the Mean for 10 to 20 with frequency 4, 20 to 30 with frequency 10, and 30 to 40 with frequency 6.

Question 4, HOTS: if Mean equals 17 for 0 to 10 with frequency 2, 10 to 20 with frequency p, and 20 to 30 with frequency 4, find the missing frequency p! Hit pause now!

### Slide 11: Your Turn Solutions, Q1 and Q2, Full Step-by-Step
Welcome back! Let us check Questions 1 and 2 step by step!

For Question 1: the Class Mark of 21 to 30 is 21 plus 30, which is 51, divided by 2 equals **25.5**. To find the true class size h, adjust by 0.5 to get 20.5 to 30.5 and 30.5 to 40.5. Subtract 30.5 minus 20.5 to get **h equals 10**!

For Question 2: the Class Marks are 5, 15, and 25. Multiply f sub i times x sub i: 3 times 5 is 15, 5 times 15 is 75, and 2 times 25 is 50. Total frequency is 3 plus 5 plus 2 equals **10**. Total f sub i x sub i is 15 plus 75 plus 50 equals **140**. Divide 140 by 10 to get **Mean equals 14**!

### Slide 12: Your Turn Solutions, Q3 and Q4, plus Class 1 Wrap-Up!
Now let us check Questions 3 and 4!

For Question 3: Class Marks are 15, 25, and 35. With a equals 25 and h equals 10, u sub i values are minus 1, 0, and plus 1. Multiply by frequencies: 4 times minus 1 is minus 4, 10 times 0 is 0, and 6 times 1 is 6. Sum equals minus 4 plus 6 equals **2**. Total frequency is 4 plus 10 plus 6 equals **20**. Plug into the formula: 25 plus 2 divided by 20 times 10 equals 25 plus 1 equals **26**!

For Question 4: Class Marks are 5, 15, and 25. Total frequency is 2 plus p plus 4 equals **6 plus p**. Total f sub i x sub i is 2 times 5 which is 10, plus 15p, plus 4 times 25 which is 100, giving **110 plus 15p**. Set Mean equal to 17: 17 times 6 plus p equals 110 plus 15p. Expand: 102 plus 17p equals 110 plus 15p. Subtract 15p from 17p to get 2p, and 110 minus 102 to get 8. So 2p equals 8, giving **p equals 4**!

Awesome job finishing Class 1! In Class 2, we will master the Mode of grouped data and the 0-1-2 ladder trick! See you there!
