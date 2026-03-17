$inputFile = "C:\users\ALF\031726price.csv"
$outputFile = "C:\users\ALF\output031726.csv"

$data = Import-Csv $inputFile
$today = (Get-Date).Date

if (-not $data) {
    throw "Input CSV is empty."
}

# Preserve original column order
$columns = $data[0].PSObject.Properties.Name

# CSV escape helper
function Escape-CsvValue {
    param([string]$Value)

    if ($null -eq $Value) { return "" }

    if ($Value.Contains('"') -or $Value.Contains(',') -or $Value.Contains("`n") -or $Value.Contains("`r")) {
        return '"' + ($Value -replace '"', '""') + '"'
    }

    return $Value
}

# Write header
$columns -join "," | Set-Content -Path $outputFile

foreach ($row in $data) {
    $startDate = [datetime]$row.PriceDate

    for ($date = $startDate.Date; $date -le $today; $date = $date.AddDays(1)) {
        $values = foreach ($col in $columns) {
            if ($col -eq "PriceDate") {
                Escape-CsvValue ($date.ToString("yyyy-MM-dd"))
            }
            else {
                Escape-CsvValue ([string]$row.$col)
            }
        }

        ($values -join ",") | Add-Content -Path $outputFile
    }
}

Write-Host "Done. Output saved to $outputFile"# Powershell-Price-2
