**Comandos do dia a dia**

Obs:<br>

- As palavras entre colchetes devem ser substituídas pelas informações do seu sistema.<br>
- Os colchetes não fazem parte do código.<br>
- Os -- (Os traços iniciais não fazem parte do código)<br>

**GERAL**

- Exibir a versão do PowerShell <br>
   $PSVersionTable   

**REDES**

**Informações do adaptador de redes**<br>
-- Get-NetAdpter

**Exibir o endereço IP**<br>
-- Get-NetIPAddress

**Rastrear a rota de um endereço**<br>
-- tracert [site ou ip]

**Exibir informações da interface do IP**<br>
-- netsh interface ip show config 

**Obter o DNS de um site**<br>
-- nslookup [Site]

**Limpar o IP da conexão atual e adicionar um aleatório**<br>
-- ipconfig /release <br>
-- ipconfig /renew <br>

**Exibir o DNS de um determinado endereço**<br>
-- nslookup [endereço do site]<br>

**Exibir os processos de um aplicativo** <br>
-- Get-Process

[Gerenciando Processos](https://docs.microsoft.com/pt-br/powershell/scripting/samples/managing-processes-with-process-cmdlets?view=powershell-7.1) <br>



