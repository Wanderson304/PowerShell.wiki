**Scripsts aleatorios para diversas situações e configurações**

[Varios scripts em PowerShell](https://techexpert.tips/pt-br/powershell-pt-br/) <br>
[Assinatura de e-mail via powershell](https://www.linkedin.com/posts/pavithra-pavee-2409s2001_microsoft365-emailbranding-powershellscript-activity-7316811079878168576-MMyj?utm_source=share&utm_medium=member_desktop&rcm=ACoAABqKUYEBO8NPZt0ea8wSQhKXlrVQhQ5Qf-o) <br>

**Copia subpastas de uma pasta. Somente subpastas com a data de hoje**

$dataHoje = $(Get-Date).ToString("yyyy-MM-dd")<br>
foreach($folder in (Get-ChildItem "D:\DVR1")) <br>
{<br>
    if ((Get-Item $folder).Name -eq $dataHoje) {Copy-Item $folder.Fullname "D:\DVR2"}   
}<br>
