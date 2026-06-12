# Virus-test
Een powershell scrip wat virusen test

Copy deze code
if (Get-Module "VirusTotalAnalyzer"){
    Write-Host "Module found."
}
else{
    Install-Module VirusTotalAnalyzer -Force -Verbose  
}

# API Key
$ApiKey = "d81088d6b9765cb22165edb0a10000ff707fa891cfd1603eb6d585981513a8f4" # Ga naar VirusTotal

# Submit file to VirusScan
# $PSScriptRoot is current directory
$Output = New-VirusScan -ApiKey $ApiKey -File "C:\Windows\System32\aadWamExtension.dll" #Voorbeeld bestand. Verander BQFS29050B.pdf naar het bestand dat je wil scannen.

# Get results
$OutputScan = Get-VirusReport -ApiKey $ApiKey -AnalysisId $Output.data.id
if ($OutputScan.data.attributes.stats.malicious -gt 0){
    Write-Error -Message "Virus gevonden"
}
else{
    Write-Host "Geen virus gevonden" -ForegroundColor Green
}
