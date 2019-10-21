```
Test-SPContentDatabase -name sharepoint_content_5600 -webapplication http://sp2013:2019/  
Get-SPContentDatabase -webapplication   http://sp2013:2025
Get-SPContentDatabase    5a0b958b-81e5-4ea8-b9b8-47826a95e518| Remove-SPContentDatabase 
Mount-SPContentDatabase "Sharepoint_Content_6100" -DatabaseServer "cnqamossdb01" -WebApplication http://sp2013/ 
Convert-SPWebApplication -Identity http://sp2013/    -From Legacy  -To Claims -RetainPermissions -Force 
Upgrade-SPSite http://sp2013-VersionUpgrade

1)Set-SPLogLevel –TraceSeverity VerboseEx

2)New-SPLogFile

3)New-SPLogFile

4)Get-SPDiagnosticConfig | select LogLocation

5)Clear-SPLogLevel



Add-SPSolution  -LiteralPath  D:\Jack\RebatePayment.wsp

Update-SPSolution -Identity MMAWebPart.wsp -LiteralPath "D:\Jack\MMAWebPart.wsp" -GACDeployment -Force -Local
Remove-SPSolution -Identity  rebatepayment.wsp    -Force


Install-SPSolution -identity rebatepayment.wsp -webapplication http://sp2013:3333 -GACDeployment -Force

Install-SPSolution -identity RebatePayment.wsp -webapplication http://sp2013:3333 -gacdeployment -CompatibilityLevel 15 -force -local


upgrade-spcontentdatabase -Id  c5c99ff8-7d86-40a2-a94b-0e805e93977b


Restore-SPSite  -Identity http://sp2013:5000/PosSellin/ -Path "D:\Simon\PosSellin.bak" -Force 
New-SPWeb http://sp2013:2021/sites/IT/ITGCAP -Template "STS#1"
Get-SPSite http://sp2013 | Get-SPWeb -Limit ALL |%{ Get-SPFeature -Web $_ } | Select DisplayName,ID -Unique


Export-SPWeb http://sp2013/ESPE  -Path "C:\cmp\ESPE.cmp"  -IncludeUserSecurity   -Verbose
Import-SPWeb http://sp2013:2021/sites/ESPE/Poa -Path  "C:\cmp\POA.cmp" -IncludeUserSecurity  -Force -Verbose

Export-SPWeb -Identity  http://sp2013:2020   -Path "C:\cmp\web2020List.cmp" -ItemUrl /TeamSite/Shared%20Documents  -IncludeUserSecurity  -Verbose

Export-SPWeb -Identity <SiteURL> -Path <Path and File Name> [-ItemUrl <URL of Site, List, or Library>] [-IncludeUserSecurity] [-IncludeVersions] [-NoFileCompression] [-GradualDelete] [-Verbose]

Export-SPWeb -Identity http://sp2013:2022 -ItemUrl  /OGC/Lists/Orders -Path "C:\cmp\Orders.cmp"    -IncludeUserSecurity  -Verbose

Export-SPWeb -Identity http://sp2013:7777/sites/ITAM/ -ItemUrl /sites/ITAM/Lists/ScanAsset -Path "D:\Jack\ScanAsset.cmp" -IncludeVersions All 

```