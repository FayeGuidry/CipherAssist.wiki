# Table of Contents

- [Create new user account](#create-new-user-account)
- [Log into account](#log-into-account)
- [Log out of account](#log-out-of-account)
- [Access Vault (Saved data)](#access-vault--saved-data-)
- [Save plaintext data in Vault](#save-plaintext-data-in-vault)
- [Edit a file in the Vault](#edit-a-file-in-the-vault)
- [Delete a Vault item](#delete-a-vault-item)
- [Delete own account](#delete-own-account)
- [Generate Key](#generate-key)
- [Encrypt plaintext](#encrypt-plaintext)
- [Decrypt plaintext](#decrypt-plaintext)
- [View item in Vault](#view-item-in-vault)

## Create new user account

**ID:** UC 1

**Preconditions:** None.

**Postconditions:** None.

| User Intention                                   | System Responsibility                                      |
|--------------------------------------------------|------------------------------------------------------------|
| User presses "Create Account" button             | Prompts with new window for username, password, and password hint |
| Option A: User inputs info and presses "Create" button | New account is created and stored from user input |
| | Account creation window is closed |
| Option B: User presses "Cancel" button | Account creation window is closed |

## Log into account

**ID:** UC 2

**Preconditions:** None.

**Postconditions:** Main screen is displayed.

| User Intention                                   | System Responsibility                                      |
|--------------------------------------------------|------------------------------------------------------------|
| User enters username and password             |  |
| Option A: User presses "Log In" button | Verifies login data is correct |
| | Outcome A: Login data incorrect, display warning |
| | Outcome B: Login data verified, main screen displayed |
| Option B: User presses "Hint" button | Retrieves hint for entered username |
| | Outcome C: No hint found for username, warning displayed |
| | Outcome D: Hint found, displayed in new window |

## Log out of account

**ID:** UC 3

**Preconditions:** Main screen is displayed.

**Postconditions:** Login screen is displayed

| User Intention                                   | System Responsibility                                      |
|--------------------------------------------------|------------------------------------------------------------|
| User presses "Log Out" button | Account is exited |
| | Returned to login screen |

## Access Vault (Saved data)

**ID:** UC 4

**Preconditions:** Main screen is displayed.

**Postconditions:** Vault is displayed.

| User Intention                                   | System Responsibility                                      |
|--------------------------------------------------|------------------------------------------------------------|
| User presses "Open Vault" button | Vault is displayed |

## Save plaintext data in Vault

**ID:** UC 5

**Preconditions:** Vault is displayed.

**Postconditions:** None.

| User Intention                                   | System Responsibility                                      |
|--------------------------------------------------|------------------------------------------------------------|
| User presses "New Entry" button | Entry creation window is displayed |
| User enters entry name, plaintext data | |
| Option A: User presses "Save Entry" button | Entry is stored with timestamp
| | Entry creation window is closed |
| Option B: User presses "Cancel" button | Entry creation window is closed without saving |

## Edit a file in the Vault

**ID:** UC 6

**Preconditions:** Vault is displayed.

**Postconditions:** None.

| User Intention                                   | System Responsibility                                      |
|--------------------------------------------------|------------------------------------------------------------|
| User highlights file they desire to edit | |
| User presses "Edit Item" button | Entry edit window is opened |
| Option A: User presses "Cancel" button | Entry edit window is closed |
| Option B: User changes data fields | |
| User presses "Save Changes" button | Changes are stored |
| | Entry edit window is closed |

## Delete a Vault item

**ID:** UC 7

**Preconditions:** Vault is displayed.

**Postconditions:** None.

| User Intention                                   | System Responsibility                                      |
|--------------------------------------------------|------------------------------------------------------------|
| User highlights item to be deleted | |
| User presses "Delete Item" button | Prompt is displayed to confirm item deletion |
| Option A: User presses "Cancel" button | Prompt is closed; no changes |
| Option B: User presses "Confirm Delete" button | Prompt is closed |
| | Item is deleted from Vault |
| | Vault list is refreshed |

## Delete own account

**ID:** UC 8

**Preconditions:** Main screen is displayed.

**Postconditions:** Login screen is displayed.

| User Intention                                   | System Responsibility                                      |
|--------------------------------------------------|------------------------------------------------------------|
| User presses "Advanced Settings" button | Advanced settings window is opened |
| Option A: User presses "Close" button | Advanced settings window is closed |
| Option B: User presses "Delete This Account" button | Confirmatory prompt is opened |
| Option B1: User presses "Cancel" button | Confirmatory prompt is closed |
| Option B2: User presses "Confirm Delete" button | Confirmatory prompt is closed |
| | User account and all Vault data associated with it are deleted |
| | Login screen is displayed |

## Generate Key

**ID:** UC 9

**Preconditions:** Main screen is displayed.

**Postconditions:** None.

| User Intention                                   | System Responsibility                                      |
|--------------------------------------------------|------------------------------------------------------------|
| User selects desired encryption standard from dropdown menu | |
| User presses "Generate Key" button | Encryption standard is read from menu |
| | Key is generated and displayed inside editable field |

## Encrypt plaintext

**ID:** UC 10

**Preconditions:** Main screen is displayed.

**Postconditions:** None.

| User Intention                                   | System Responsibility                                      |
|--------------------------------------------------|------------------------------------------------------------|
| User enters or generates key into editable "Key" field | |
| User enters text to be encrypted | | 
| User presses "Encrypt" button | Key is read |
| | Text is read | 
| | Currently selected encryption method is read |
| | Editable "Output" field is cleared of any text |
| | Text is encrypted and displayed in editable "Output" text field |


## Decrypt plaintext

**ID:** UC 11

**Preconditions:** Main screen is displayed.

**Postconditions:** None.

| User Intention                                   | System Responsibility                                      |
|--------------------------------------------------|------------------------------------------------------------|
| User enters or generates key into editable "Key" field | |
| User enters text to be decrypted | | 
| User presses "Decrypt" button | Key is read |
| | Text is read | 
| | Currently selected encryption method is read |
| | Editable "Output" field is cleared of any text |
| | Text is decrypted and displayed in editable "Output" text field |

## View item in Vault

**ID:** UC 12

**Preconditions:** Vault is displayed

**Postconditions:** None.

| User Intention                                   | System Responsibility                                      |
|--------------------------------------------------|------------------------------------------------------------|
| User highlights desired item on list | |
| User presses "View Selected" button | Displays Item View window |
| User presses "Close" button | Item View window closes|

