###  Requisitos Funcionais
* RF01	Assim que os critérios forem validados pela Secretaria Executiva, o sistema deve enviar as propostas para liberação para a CT-PG.
* RF02	O sistema deve conter uma função de finalizar o processo.
* RF03	A Secretaria Executiva deve emitir todos os relatórios das propostas classificadas.
* RF04	A CT-PG deverá receber um comunicado que há propostas pendentes a serem avaliadas.
* RF05	A CT-PG deve emitir os relatórios que analisou *.
* RF06	A Secretaria Executiva deverá receber um comunicado informando o fim da análise de todos os avaliadores.
* RF07	Implementar um algoritmo para tomada de decisão em caso de empate de acordo com os critérios da deliberação.

###  Requisitos Não Funcionais
* RNF01	O sistema deve rodar nos navegadores Google Chrome e Internet Explorer
* RNF02	O sistema deve ser desenvolvido em plataforma Java.
* RFN03	O sistema deve usar protocolos de criptografia projetados para internet.
* RFN04	O sistema deve obedecer os critérios de usabilidade.

### Regras de Negócio
* RN01	O sistema deverá enviar o processo para a CT-PG, apenas se estiver finalizado pela Secretaria Executiva.
* RN02	O sistema deverá retornar para a Secretaria Executiva, somente no caso de todos os avaliadores terem finalizado as pontuações.

