**Scripsts aleatorios para diversas situações e configurações**

[Varios scripts em PowerShell](https://techexpert.tips/pt-br/powershell-pt-br/) <br>

**Copia subpastas de uma pasta. Somente subpastas com a data de hoje**

$dataHoje = $(Get-Date).ToString("yyyy-MM-dd")<br>
foreach($folder in (Get-ChildItem "D:\DVR1")) <br>
{<br>
    if ((Get-Item $folder).Name -eq $dataHoje) {Copy-Item $folder.Fullname "D:\DVR2"}   
}<br>
