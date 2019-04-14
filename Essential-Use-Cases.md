# CipherAssist Essential Use Cases

# Table of Contents

- [Create new user account](#create-new-user-account)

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
