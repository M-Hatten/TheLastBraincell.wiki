By Alyssa Moore. 

Task for Sprint 1 - Create the actual board
10/23/26

My original plan was to use Tkinter in python to create the board since this is what I was the most familiar with. 
Challenges: Quick refresh on Tkinter, figuring out how to click on the pixels. 


<img width="977" height="873" alt="Screenshot 2026-10-23 133145" src="https://github.com/user-attachments/assets/d6068b27-2023-4e11-bbd2-a6bea4790125" />

However, as it got closer to the first retrospective, I have realized that this would not work with a webpage, so I had to rewrite the code in CSS and Javascript and use Flask.
Challenges: 
AI Usage: Claude 
1. Figure out what Flask and CSS is and looks like
2. How to use json with a webpage
3. How to create the clicker function in CSS

Everything inside webpage
<img width="963" height="830" alt="image" src="https://github.com/user-attachments/assets/e4bc8263-81b2-4b56-bfa3-d5927a6e6a12" />


Python functions including Flask
<img width="835" height="465" alt="image" src="https://github.com/user-attachments/assets/ca8e95bb-ab89-4f3f-9a76-1e87c227151f" />

10/25/26
Task for Sprint 2 - Clearing the board once someone wins. 
My plan is to create a button that will reset the board. This will likely change to where the board automatically resets once the last pixel is clicked. 

Update: The new plan. The board will now reset a few seconds after all the pixels in the board were clicked. Also, there is a counter that keeps tracked of how many pixels were clicked, however, this might change and possibly be removed entirely in the final retrospective. 

<img width="726" height="540" alt="image" src="https://github.com/user-attachments/assets/d98ab135-463f-422f-a8a8-d4369dfb4c29" />

Also, some things were changed to account for the clicking counter. 
<img width="771" height="345" alt="image" src="https://github.com/user-attachments/assets/ab36528e-9e23-4505-b515-16722112f926" />


11/4/26
Task for Sprint 3 - Display if you win or lose. 
The last thing needed for was to display "You win!" or "You lose!" depending on who clicks on the last pixel. For this I had to use Claude AI to figure out how to do this. What it did was completely rework the code to make it include the display.

<img width="806" height="868" alt="image" src="https://github.com/user-attachments/assets/c18eece6-80b4-4979-80f7-2505a348e0d0" />

The python functions were reworked too.
<img width="717" height="885" alt="image" src="https://github.com/user-attachments/assets/acd62cc2-2a48-4956-a163-b5b844acb99e" />


After that, I needed to get help from my groupmate, Sean, since he was understood more about fastapi. He translated some stuff over and got it to work. 