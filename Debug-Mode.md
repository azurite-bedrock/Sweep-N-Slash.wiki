Players with operator permission and `sweepnslash.config` tag will get an access to 'Advanced Operator Toggles,' which allows you to enable Debug mode.
Host can access to various information from the add-on, such as file import status, attack results from Debug mode.

> _Note_: This article assumes that you have Content Logs enabled, with GUI Log Level set to `Info`.

## General
The add-on does not show ignorable errors to avoid cluttering content logs by default. With Debug mode enabled, host can see possible error logs from the add-on for debugging.
Host can also see the result of attacks by hitting a mob.

## File Imports
When you edit stats internally or use IPC to import item stats, content logs will print out the status of imports. For IPC, it will print out the status of each items. This is useful for checking if import/export is functioning correctly.

## DPS Tester
The add-on has DPS tester integrated. Sending `sns:testdamage` script event will test the DPS of the item the sender is holding.
> _Note_: DPS tester does not make 'live' tests. It is purely based on damage and attack speed, without critical hits. While it does take sharpness and strength effect in calculation, it will ignore script factors.
