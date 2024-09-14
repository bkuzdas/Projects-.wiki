# Define the duration for capturing network traffic (in seconds)
$duration = 180

# Define the output file
$outputFile = "C:\path\to\report.txt"

# Start capturing network traffic
$startTime = Get-Date
$endTime = $startTime.AddSeconds($duration)

# Initialize an array to store network traffic data
$networkData = @()

# Capture network traffic for the specified duration
while ((Get-Date) -lt $endTime) {
    $netStats = Get-NetTCPConnection | Select-Object -Property LocalAddress, LocalPort, RemoteAddress, RemotePort, State
    $networkData += $netStats
    Start-Sleep -Seconds 1
}

# Write the captured data to the output file
$networkData | Out-File -FilePath $outputFile

# Notify the user
Write-Output "Network traffic captured and saved to $outputFile"
