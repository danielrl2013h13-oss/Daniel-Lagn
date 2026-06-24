# Daniel-Lang
=======================================================
WELCOME TO THE ULTIMATE DANIEL-LANG GAME V2.0
=======================================================
say("==========================================", "yellow")
say("   Welcome to the Daniel Language Quiz!   ", "yellow")
say("==========================================", "yellow")
say("")
שלב 1: הרשמת השחקן
ask(player_name, "Enter your username to begin:")
say("Good luck,", "white")
say(player_name, "blue")
say("")
הגדרת משתנה ראשוני לניקוד של השחקן
var score = 0
say("----------------------------------------", "yellow")
say("QUESTION 1: Math Challenge!", "yellow")
say("----------------------------------------", "yellow")
say("What is 5 * 5 + 15?", "white")
ask(answer1, "Your answer:")
בדיקת התשובה (התשובה היא 40)
if answer1 == 40 {
say("Correct! You earned 10 points.", "green")
score = score + 10
}
else {
say("Wrong answer! The correct answer was 40.", "red")
}
say("Your current score is:", "white")
say(score, "blue")
say("")
say("----------------------------------------", "yellow")
say("QUESTION 2: Gaming Trivia!", "yellow")
say("----------------------------------------", "yellow")
say("In which year was the game Fortnite released?", "white")
ask(answer2, "Your answer (Enter the year):")
בדיקת התשובה (התשובה היא 2017)
if answer2 == 2017 {
say("Awesome! You know your games. +10 points.", "green")
score = score + 10
}
else {
say("Incorrect! Fortnite was released in 2017.", "red")
}
say("Your current score is:", "white")
say(score, "blue")
say("")
say("----------------------------------------", "yellow")
say("QUESTION 3: Formula 1 Special!", "yellow")
say("----------------------------------------", "yellow")
say("Which racing team does Charles Leclerc drive for?", "white")
say("1) Red Bull  |  2) Mercedes  |  3) Ferrari", "white")
ask(answer3, "Enter the number of your choice:")
בדיקת התשובה (התשובה היא 3 - פרארי)
if answer3 == 3 {
say("Brilliant! Forza Ferrari! +10 points.", "green")
score = score + 10
}
else {
say("Nope! Charles Leclerc drives for Ferrari (Option 3).", "red")
}
say("")
=======================================================
שלב הבונוס: הכל או כלום!
=======================================================
if score == 30 {
say("----------------------------------------", "yellow")
say(" 🔥 BONUS ROUND: DOUBLE OR NOTHING! 🔥 ", "yellow")
say("----------------------------------------", "yellow")
say("You have a perfect score! Do you want to risk it all for a super bonus?", "white")
say("1) Yes, let's do it!  |  2) No, let me keep my 30 points.", "white")
ask(bonus_choice, "Enter your choice (1 or 2):")
if bonus_choice == 1 {
say("Bold move! Here is your ultimate question:", "white")
say("Which country won the first ever football World Cup in 1930?", "white")
say("1) Brazil  |  2) Argentina  |  3) Uruguay", "white")
ask(bonus_answer, "Your answer:")
if bonus_answer == 3 {
say(" 🔥 INCREDIBLE! Uruguay is correct! You win the super bonus!", "green")
score = 50
}
else {
say("Oh no! The correct answer was Uruguay. You lost it all!", "red")
score = 0
}
}
else {
say("Smart choice, keeping it safe!", "white")
}
}
say("")
say("----------------------------------------", "yellow")
say("             GAME OVER!                 ", "yellow")
say("----------------------------------------", "yellow")
say("Final Results for player:", "white")
say(player_name, "blue")
say("Your final score is:", "white")
say(score, "blue")
סיכום המשחק לפי הניקוד שהצטבר
if score == 50 {
say("LEGENDARY SCORE! You are a Daniel-Lang Grandmaster! 👑🏆", "green")
}
else {
if score == 30 {
say("PERFECT SCORE! You are a Daniel-Lang Master! 🏆", "green")
}
else {
if score >= 10 {
say("Good job! You passed the quiz! 👍", "green")
}
else {
say("Better luck next time! 🦊", "red")
}
}
}
say("Thank you for playing in Daniel Language!", "yellow")
