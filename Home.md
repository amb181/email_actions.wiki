# Welcome to the email_actions wiki!

## This code interacts with Outlook using the win32com library via MAPI.

In order to work the different parameters must be sent in command line when executing the script.
I am using pyinstaller to create an executable file to be called from a cmd prompt. The instruction to pack this file is as follows:

_pyinstaller --onedir --windowed --noconsole --hidden-import win32com --hidden-import win32api --hidden-import os --hidden-import sys --hidden-import pandas --hiddenimport win32timezone --add-data "{SCRIPT_PATH};." "{SCRIPT_PATH}"_

And the instruction to run this and retrieve emails from a specific date is:

_"{EXECUTABLE_PATH}" --mailbox="{MAILBOX}" "--mailbox_folder="{MAILBOX_FOLDER}" --email_filter="[SentOn] > '2-19-2023 12:00 AM' And [SentOn] < '2-20-2023 11:59 PM' And [Unread] = True" --folder_path="{FOLDER_PATH}" --email_action="get_emails" _

## Actions:
* ### get_emails()
* ### get_attachments()
* ### send_email()
* ### reply_to_email()
* ### save_email()
* ### mark_email()
* ### move_email()

## Arguments:
* ### -h, --help            show this help message and exit
* ### --mailbox MAILBOX
* ### --mailbox_folder MAILBOX_FOLDER
* ### --mailbox_new_folder MAILBOX_NEW_FOLDER
* ### --mail_filter MAIL_FILTER
* ### --folder_path FOLDER_PATH
* ### --email_action EMAIL_ACTION
* ### --email_id EMAIL_ID
* ### --email_store_id EMAIL_STORE_ID
* ### --att_pattern ATT_PATTERN
* ### --from_address FROM_ADDRESS
* ### --to_address TO_ADDRESS
* ### --cc_address CC_ADDRESS
* ### --email_subject EMAIL_SUBJECT
* ### --email_body EMAIL_BODY
* ### --email_html_body EMAIL_HTML_BODY
* ### --att_path ATT_PATH



