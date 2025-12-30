## Jira 
1. Issues stuck loading → Reload IDE and re-authenticate

## Rovo Dev 
1. View Rovo Dev tool output → In the command pallete: "Rovo Dev: Show in Terminal"
2. View Rovo Dev health check → In User settings, turn on "Atlascode › Rovodev: Debug Panel Enabled" 
3. View Extension general debug output → In user settings, set "Atlascode: Output Level" to "Debug" 
2. Won't start → Reload IDE and re-authenticate

## Bitbucket 
1. PRs won't load → Confirm you're in a Bitbucket repo (`git remote -v`), then reload IDE and re-authenticate
2. If you use Cursor with git worktree you may need to enable auto repository detection: in Cursor go to VS Code settings (cmd + ,) and set git.autoRepositoryDetection as true, then restart Cursor.

## How to:
### Reload IDE 
1. Open command palette
2. Type "Reload"
3. Select "Developer: Reload Window" 

<img width="350" height="90" alt="image" src="https://github.com/user-attachments/assets/c35959e9-7c5d-42bf-aa54-797357c71acd" />

### Re-authenticate
1. Open command palette
2. Type "Settings"
3. Select "Atlassian: Open Settings"
4. Go to the product tab (Jira for both Jira & Rovo Dev)
5. Click Logout
6. Log back in (use API token for Rovo Dev) 


<img width="350" height="69" alt="image" src="https://github.com/user-attachments/assets/68518533-05ad-4b73-a1aa-5ca108d22df7" />
<br>
<img width="350" height="181" alt="image" src="https://github.com/user-attachments/assets/fab84af0-cd60-4ceb-b405-df3f4f148e30" />
<br>
<img width="350" height="165" alt="image" src="https://github.com/user-attachments/assets/82d6c63a-5dd6-4552-866e-47a6688c2acc" />

## Bug Reporting 
https://github.com/atlassian/atlascode/issues/new/choose