**Serviços**

[CMDLETS: Gerenciando Serviços com PowerShell no Windows 10](https://www.profissionaisti.com.br/cmdlets-gerenciando-servicos-com-powershell-no-windows-10/) <br>
[Criando um Serviço a partir de um script Powershell](https://www.youtube.com/watch?v=UTxnQ4vhIWc) <br>

**Outros**

Exibir todos os serviços do recurso PowerShell ou de outro recurso especifico<br>

- Get-Service | Where-Object { $_.Name -like "*vm*" -or $_.DisplayName -like "*Hyper-V*" }