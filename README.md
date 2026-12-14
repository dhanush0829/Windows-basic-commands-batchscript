# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT

Remove the directory "my-folder"
<img width="411" height="39" alt="732446683-f257f26b-2f11-4ba4-96d4-fe101f2098a2" src="https://github.com/user-attachments/assets/79f3b1dd-b958-406a-b748-6d45331093fd" />


## COMMAND AND OUTPUT
Create the file Rose.txt
<img width="490" height="104" alt="732446916-a6457ee0-03d0-4292-914d-5091c62a7a2f" src="https://github.com/user-attachments/assets/3746c445-fd56-4fbe-b260-1abdca5cb348" />


## COMMAND AND OUTPUT
Create the file hello.txt using echo and redirection
<img width="815" height="497" alt="732447148-a511bac9-b185-4dfe-b003-0a79d768950e" src="https://github.com/user-attachments/assets/cf7b4c74-1362-41d9-bfca-3a5c4fe602a1" />


## COMMAND AND OUTPUT
Copy the file hello.txt into the file hello1.txt
<img width="498" height="158" alt="732447707-72e1cc34-068e-4dc2-a1b7-e7c7d8219039" src="https://github.com/user-attachments/assets/8d63f023-97bb-45fe-9bb0-10c64325b4dd" />


## COMMAND AND OUTPUT
Remove the file hello1.txt
<img width="528" height="136" alt="732447956-a114b3f7-efed-4538-bce9-aa3fcefebe5b" src="https://github.com/user-attachments/assets/eb3a752a-e58b-4972-8173-c7bdb3ad3fe0" />


## COMMAND AND OUTPUT
List out the file hello1.txt in the current directory
<img width="461" height="238" alt="732448262-ebeb4c47-f602-4ce7-90a5-74b3219f23b4" src="https://github.com/user-attachments/assets/ec4c2288-28db-4c8c-b88f-edd3333af75b" />


## COMMAND AND OUTPUT
List out all the associated file extensions 
<img width="551" height="839" alt="732448524-35deb6e7-0381-4001-892a-1bb44a493716" src="https://github.com/user-attachments/assets/c216f0bd-5382-484c-b5c2-83a9decea5c6" />


## COMMAND AND OUTPUT
Compare the file hello.txt and rose.txt
<img width="557" height="246" alt="732448672-47c0086d-fba5-43b6-b64c-b428f9c059e6" src="https://github.com/user-attachments/assets/cb9b27a4-9cb3-4427-9ac7-5c0f82216a3c" />



## COMMAND AND OUTPUT

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".

## OUTPUT
<img width="601" height="246" alt="732448875-1bc9bdbb-07db-43ca-a7d3-48c73cfca1f2" src="https://github.com/user-attachments/assets/11fd0436-cd10-4aa2-ab64-6d5544b8352f" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.

## OUTPUT
<img width="409" height="168" alt="732449116-523107b7-70ac-4600-9cec-c7b0aa918258" src="https://github.com/user-attachments/assets/0de559d9-fa68-4cd7-9b7d-cd2661a524fd" />




Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.
## OUTPUT
<img width="631" height="241" alt="732449324-b83134d9-028c-4690-9a8d-40f9b24d5f46" src="https://github.com/user-attachments/assets/093934e7-3352-4dd2-bdcc-1ae6cd631853" />


Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT
<img width="496" height="415" alt="732449702-68b52f1e-62c9-4581-8c77-a337cc59269b" src="https://github.com/user-attachments/assets/3ed75de4-c8ec-48f0-9644-8f4aa61572e3" />



Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT



# RESULT:
The commands/batch files are executed successfully.

