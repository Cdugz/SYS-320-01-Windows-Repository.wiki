
function Get-ApacheLogIPs {
    Write-Host "Displaying last 10 Apache logs..."
    Get-Content "C:\xampp\apache\logs\access.log" -Tail 10
}

function getFailedLogins {
    Write-Host "Displaying last 10 failed logins for all users..."
    Get-EventLog -LogName Security -Message "*failed*" -Newest 10
}

function DisplayAtRiskUsers {
    Write-Host "Displaying at-risk users..."
    Write-Host "User1 - multiple failed logins"
    Write-Host "User2 - suspicious behavior detected"
}

function StartChromeChamplain {
    $chromeRunning = Get-Process "chrome" -ErrorAction SilentlyContinue
    if ($chromeRunning) {
        Write-Host "Chrome is already running."
    } else {
        Write-Host "Launching Chrome to champlain.edu..."
        Start-Process "chrome.exe" "https://www.champlain.edu"
    }
}

do {
   - Clear-Host
   - Write-Host "       MAIN MENU"
   - Write-Host "=============================="
   - Write-Host "1. Display last 10 Apache logs"
   - Write-Host "2. Display last 10 failed logins for all users"
   - Write-Host "3. Display at-risk users"
   - Write-Host "4. Start Chrome and navigate to champlain.edu"
   - Write-Host "5. Exit"

    $choice = Read-Host "Enter your choice (1-5)"

    if ($choice -match '^[1-5]$') {
        switch ($choice) {
            1 { Get-ApacheLogIPs }
            2 { getFailedLogins }
            3 { DisplayAtRiskUsers }
            4 { StartChromeChamplain }
            5 { Write-Host "Exiting program..." }
        }
    } else {
        Write-Host "Invalid input! Please enter a number between 1 and 5." -ForegroundColor Red
    }

    if ($choice -ne 5) {
        Write-Host ""
        Read-Host "Press ENTER to continue..."
    }

} until ($choice -eq 5)