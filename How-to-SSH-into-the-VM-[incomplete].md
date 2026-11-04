### Step 1
- Confirm that the VM is active, if status dose not say "Running" then follow step 1.a

### Step 1.a
- Start the VM
<img width="1522" height="302" alt="image" src="https://github.com/user-attachments/assets/02862e7c-c940-4481-9875-9a63bb4ae786" />


### Step 2
- Once you receive the startup notification press the connect button
<img width="918" height="140" alt="image" src="https://github.com/user-attachments/assets/89f2f4cc-e5d2-4b3f-9ea5-c9e04450d04d" />
- Wait until all status checks are passed
<img width="471" height="206" alt="image" src="https://github.com/user-attachments/assets/9c6af736-35a8-4cd7-bb4b-1198b8241c73" />
- Select the "In SSH Client" option 

### Step 3
- Open GitBash
- Navigate to the location of the shared file named "game-board-keypair.pem" 
- Run the commands found under the "In SSH Client" option in order
- If prompted answer 'yes'
- When you see the following text art you have connected successfully
<img width="825" height="281" alt="image" src="https://github.com/user-attachments/assets/3e09f72c-cd67-48c1-8d5c-114b4bfb0d84" />

### Step 4
- To access the main.py file type 'cd app' then 'nano main.py'
- To exit nano press 'ctrl + x' then respond 'Y' or 'N' if you want to save your changes

### Step 5
- To logout press 'ctrl + d'