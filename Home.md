# Welcome to the email_actions wiki!

## This code interacts with Outlook using the win32com library via MAPI.

In order to work the different parameters must be sent in command line when executing the script.
I am using pyinstaller to create an executable file to be called from a cmd prompt. The instruction to pack this file is as follows:

_pyinstaller --onedir --windowed --noconsole --hidden-import win32com --hidden-import win32api --hidden-import os --hidden-import sys --hidden-import pandas --hiddenimport win32timezone --add-data "{SCRIPT_PATH};." "{SCRIPT_PATH}"_

And the instruction to run this and retrieve emails from a specific date is:

__"{EXECUTABLE_PATH}" "{MAILBOX}" "{MAILBOX_FOLDER}" "[SentOn] > '2-19-2023 12:00 AM' And [SentOn] < '2-20-2023 11:59 PM' And [Unread] = True" "False" "{FOLDER_PATH}" "get_items" " "

## Actions:
* ### get_emails()
* ### get_attachments()
* ### send_email()
* ### reply_to_email()
* ### save_email()
* ### clean_folder()
* ### move_email()



