# Day 1: 20 ways the saucedemo login could go wrong

Site: https://www.saucedemo.com

## Inputs
1. Correct username, wrong password
2. Wrong username, correct password
3. Both fields empty
4. Username empty, password filled
5. Password empty, username filled
6. Space before the username (" standard_user")
7. Username in capitals ("STANDARD_USER")
8. Very long username (300+ characters)
9. Special characters and emoji in the username
10. Password pasted from somewhere else

## Users and states
11. Locked out user (locked_out_user)
12. User that sees broken pages (problem_user)
13. Slow user (performance_glitch_user)
14. Already logged in, open the login page again
15. Log out, press the browser Back button

## Behaviour
16. Press Enter instead of clicking Login
17. Double-click Login quickly
18. Is the password hidden while typing?
19. Does the error message go away after fixing the input?
20. Does the page work on a phone-sized screen?
