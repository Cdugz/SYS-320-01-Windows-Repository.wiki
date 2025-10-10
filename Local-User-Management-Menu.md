- Write-Host "USER MANAGEMENT MENU"
- Write-Host "1. option 1"
- Write-Host "2. option 2"
- Write-Host "3. option 3"
- Write-Host "4. option 4"
- Write-Host "5. option 5"
- Write-Host "6. View Logins"
- Write-Host "7. View Failed Logins"
- Write-Host "8. List at Risk Users"
$choice = Read-Host "Enter your choice (1-8)"

    if ($choice -eq 6) {
    Disable-ADAccount -Identity $name
    Write-Host "User: $name Disabled." | Out-String
}
    elseif ($choice -eq 7) {
        $name = Read-Host -Prompt "Please enter the username for the user logs"

        # Check the given username with the checkUser function.
        if (-not (checkUser $name)) {
            Write-Host "User '$name' not found. Please try again." -ForegroundColor Red
            return
        }

        $days = Read-Host -Prompt "Enter number of days (only 90 allowed)"
        if ($days -ne "90") {
            Write-Host "Only 90 days allowed." -ForegroundColor Yellow
            return
        }

        # Get login and logout logs for the given user and number of days.
        $userLogins = getLogInAndOffs $days

        Write-Host ($userLogins | Where-Object { $_.User -ilike "*$name*" } | Format-Table | Out-String)
    }

    elseif ($choice -eq 8) {
        $name = Read-Host -Prompt "Please enter the username for the user's failed login logs"

        # Check the given username with the checkUser function.
        if (-not (checkUser $name)) {
            Write-Host "User '$name' not found. Please try again." -ForegroundColor Red
            return
        }

        $days = Read-Host -Prompt "Enter number of days (only 90 allowed)"
        if ($days -ne "90") {
            Write-Host "Only 90 days allowed." -ForegroundColor Yellow
            return
        }

        # Get failed logins for the given user and number of days.
        $userLogins = getFailedLogins $days

        Write-Host ($userLogins | Where-Object { $_.User -ilike "*$name*" } | Format-Table | Out-String)
    }