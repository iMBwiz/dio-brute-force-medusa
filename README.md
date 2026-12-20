# Desafio DIO – Estudando força bruta com o Medusa



Para acompanhar as aulas, montei duas máquinas virtuais no VirtualBox. Usei o Kali Linux para fazer os testes e o Metasploitable 2 como servidor do laboratório.



## Testando a conexão

Primeiro, peguei o IP do Metasploitable 2 e abri o terminal do Kali. Queria saber se uma máquina conseguia se comunicar com a outra.



Comando utilizado:
**ping -c 3 192.168.56.101**


Como o Metasploitable respondeu, passei para o Nmap.



## Verificando as portas e o FTP



Usei o Nmap para ver quais portas estavam abertas. Uma dúvida que tive na aula foi por que a professora escolheu cinco portas se o foco naquele momento era o FTP.

As cinco apareceram abertas. Foi aí que entendi que o mesmo servidor podia oferecer vários serviços. Anotei os mais comuns em cada porta.

* **21** — FTP, para transferir arquivos.
* **22** — SSH, para acessar outra máquina pelo terminal de forma segura.
* **80** — HTTP, para acessar páginas pelo navegador.
* **139 e 445** — Compartilhamento de arquivos via SMB. A porta 139 usa o NetBIOS.



Depois, tentei abrir uma conexão com o servidor FTP pelo terminal.


**ftp 192.168.56.101**


Esse comando inicia uma conexão com o serviço de transferência de arquivos. Até aqui, eu tinha confirmado que a porta estava aberta. Para dizer que consegui entrar no FTP, eu precisaria confirmar o login também.



## Testando o login do DVWA



No navegador do Kali, abri a página de login do DVWA, um site feito para praticar segurança em um ambiente de testes.



'**http://192.168.56.101/dvwa/login.php**'



Voltei ao terminal e criei duas listas, uma com quatro usuários (users.txt) e outra com quatro senhas (pass.txt). Na aula, aprendi que essas listas são chamadas de *wordlists*.



Usei 'echo -e' para escrever os nomes e as senhas que escolhi. O '\\n' serviu para colocar cada item em uma linha e o '>' para salvar o conteúdo no arquivo.



Depois, usei o Medusa para testar as combinações no formulário de login. Foi nessa parte que fiquei com uma dúvida. **Se o Medusa mostrou sucesso em todas as combinações, por que eu não conseguia entrar com várias delas?**



Fui conferir no navegador. Quando o login dava errado, aparecia a mensagem "Login failed". Olhei o código da página, na aba de RETORNO e encontrei a mesma mensagem lá.



```html
<div class="message">Login failed</div>
```

Das combinações que testei manualmente, só consegui entrar com a conta padrão do DVWA, 'admin'.



Foi assim que entendi o que é um **falso positivo**. O Medusa indicou que o login tinha dado certo, mas o próprio site recusou a tentativa. Ainda não descobri por que isso aconteceu. Se eu tivesse olhado só o resultado do terminal, teria achado que todas as senhas funcionavam.



## Testando o SMB



Na última parte da aula, voltei às portas 139 e 445, que tinham aparecido abertas lá no começo. Dessa vez, o foco era o SMB, usado para compartilhar arquivos e impressoras na rede.



Usei o 'enum4linux' para consultar informações que o servidor disponibilizava, como nomes de usuários e compartilhamentos. Aprendi que essa coleta de informações se chama **enumeração**, como ensinado em aulas anteriores.



Com o '**tee**', consegui ver o resultado no terminal e salvar uma cópia em '**num4\_output.txt**' ao mesmo tempo. Depois, abri o arquivo para ler.


**less enum4\_output.txt**


Nessa hora, achei que o '**echo**' já puxava todos os usuários do arquivo. Depois entendi que eu mesmo escolhia os nomes que iam entrar na lista. Criei dois arquivos de texto de novo, um para os usuários e outro para as senhas.



A ideia da aula era entender o ***password spraying***, que é quando se testam poucas senhas em várias contas. Dessa vez, o Medusa indicou várias falhas e um único sucesso, com o usuário '**msfadmin**'.

Depois do que aconteceu no DVWA, quis conferir o resultado. Usei o '**smbclient**' com a opção '**-L**' para listar os compartilhamentos. Quando apareceu o pedido de senha, digitei a senha da conta e recebi esta lista.



|Nome|Tipo|
|-|-|
|print$|Disk|
|tmp|Disk|
|opt|Disk|
|IPC$|IPC|
|ADMIN$|IPC|
|msfadmin|Disk|



A princípio, eu diria que consegui acessar as pastas. Mas o que fiz foi **listar os compartilhamentos**. Parei nessa etapa, então não sei em quais pastas eu conseguiria abrir ou salvar arquivos.



## Como evitar esse tipo de problema

Depois dos testes, pensei em alguns cuidados que fazem sentido para cada caso.

* **FTP** — Desativar o serviço se ninguém precisar dele e trocar as senhas padrão das contas em uso.
* **Login na web** — Limitar tentativas seguidas de login e usar uma segunda etapa de verificação quando disponível.
* **SMB** — Revisar quem pode ler ou alterar os arquivos de cada pasta e investigar falhas de login em várias contas num intervalo curto.



## O que aprendi

O que mais me chamou a atenção foi a diferença entre os dois testes. No DVWA, eu vi várias mensagens de sucesso e só consegui entrar com uma das combinações que conferi. No SMB, depois de digitar a senha, consegui ver a lista de compartilhamentos.

Agora, quando vejo um 'SUCCESS' no terminal, a primeira coisa que me pergunto é até onde eu realmente consegui chegar.

