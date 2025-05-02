
**Redes**

[Doc comandos de rede em PowerShell](https://docs.microsoft.com/en-us/powershell/module/nettcpip/?view=windowsserver2022-ps) <br>

[14 exemplos de Comandos de Rede no PowerShell](http://www.bosontreinamentos.com.br/windows-powershell/14-exemplos-de-comandos-de-rede-no-windows-powershell/) <br>
[CMDLET: Como gerenciar interface de rede via PowerShell no Windows](https://www.profissionaisti.com.br/cmdlet-como-gerenciar-interface-de-rede-via-powershell-no-windows/) <br>
[Executando tarefas de redes com PowerShell](https://docs.microsoft.com/pt-br/powershell/scripting/samples/performing-networking-tasks?view=powershell-7) <br>
[Powershell - Testar conectividade de porta TCP](https://techexpert.tips/pt-br/powershell-pt-br/powershell-testar-conectividade-de-porta-tcp/) <br>
[Abrir uma porta no Firewall usando a linha de comando](https://techexpert.tips/pt-br/windows-pt-br/windows-abrir-uma-porta-no-firewall-usando-a-linha-de-comando/) <br>
[Gerenciar configurações de serviço de rede para dispositivos Windows usando cmdlets do PowerShell](https://learn.microsoft.com/pt-br/training/modules/manage-network-service-settings-for-windows-devices-use-powershell-cmdlets/) <br>

**1. Visualizar as configurações de rede atuais dos adaptadores <br>**
Get-NetIPConfiguration

**2. Listar os adaptadores e seus respectivos endereços IP: <br>**
Get-NetIPAddress | Sort InterfaceIndex | FT InterfaceIndex, InterfaceAlias, IPAddress -Autosize 

**3. Obter informações apenas de interfaces configuradas com IPv4: <br>**
Get-NetIPAddress | ? AddressFamily -eq IPv4 | FT –AutoSize 

**4. Listar os adaptadores de rede presentes no computador, com seus nomes, descrição, status, endereços MAC e taxa de transmissão:** <br>
Get-NetAdapter

**5. Obter informações sobre um adaptador em particular (por exemplo, Ethernet):** <br>
Get-NetAdapter Ethernet

**6. Testar conexão a um host (ping):** <br>
Test-NetConnection www.bosontreinamentos.com.br

**7. Testar conexão a um host com informações mais detalhadas:** <br>
Test-NetConnection www.bosontreinamentos.com.br -InformationLevel Detailed

**8. Testar conexão a um host e mostrar somente o IP do host, resultado do teste e RTT da conexão:** <br>
Test-NetConnection www.bosontreinamentos.com.br | Select -ExpandProperty PingReplyDetails | FT Address, Status, RoundTripTime

**9. Descobrir informações sobre os servidores DNS associados a um host (similar a NSLOOKUP):** <br>
Resolve-DNSName www.planetaunix.com.br

**10. Traçar a rota até um determinado host remoto (tracert):** <br>
Test-NetConnection www.planetaunix.com.br -TraceRoute

**11. Visualizar as conexões de rede TCP/IP atuais da máquina (similar ao netstat):** <br>
Get-NetTCPConnection

**12. Visualizar somente as conexões de rede TCP/IP estabelecidas (status ESTABLISHED):** <br>
Get-NetTCPConnection | ? State -eq Established | FT –Autosize

**13. Visualizar somente as conexões de rede TCP/IP cuja porta remota é a de número 80:**
Get-NetTCPConnection | ? RemotePort -eq 80 | FT –Autosize

**14. Visualizar somente as conexões de rede cujo endereço IP remoto seja diferente de 0.0.0.0:** <br>
Get-NetTCPConnection | ? RemoteAddress -notlike 0.0.0.0 | FT –Autosize

**Outros comandos**

Get-NetAdapter <br>
Restart-NetAdapter <br>
Get-NetIPInterface <br>
Get-NetIPAddress <br>
Get-NetRoute <br>
Get-NetConnectionProfile <br>
Get-DNSClientCache <br>
Get-DNSClientServerAddress <br>

