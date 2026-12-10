[ Relatório de Análise de Incidente ]  Blue Team Lab - Cyber Defender

De : Fellipe Marques Sales 

Descricao : 
Esse relatório forense apresenta a investigação técnica detalhada do comprometimento da rede corporativa pelo malware DanaBot
a partir de um alerta emitido pelo ( SOC ), iniciou-se o exame aprofudando dos artefatos contidos no arquivo de captura de pacotes (PCAP)
o objetivo principal dessa analise é mapear as comunicações  maliciosas e os artefatos de rede para estancar a exfiltração de dados confidenciais.

# P1.  Qual endereço IP foi usado pelo invasor durante o acesso inicial?

Para que possamos identificar o IP do atacante, precisamos realizar uma inspeção minuciosa das requisições do sistema de nomes de domínio DNS, ao realizar essa consulta podemos identificar uma requisição DNS direcionada ao domínio portfolio.serveirc.com
<img width="1845" height="861" alt="image" src="https://github.com/user-attachments/assets/1affb3f3-0446-4cec-93b6-88c9878ac2d4" />
A resposta fornecida pelo servidor DNS aponta a resolucao desse domínio para o endereço IP externo 62.173.142.148

Resposta : "IP atacante 62.173.142.148" 

# P2. Qual é o nome do arquivo malicioso usado para acesso inicial?

Para confirmar o artefato utilizado na vetorização inicial. vamos utilizar o recurso do wireshark de exportação de objetos HTTP
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/11992cd2-3dee-4c2b-b5ed-adc35a9960fb" />
<img width="1638" height="764" alt="image" src="https://github.com/user-attachments/assets/e4fe26e7-ed76-4c50-946a-ce78490ce33f" />
Podemos notar que o arquivo nomeado Login.PHP possui o arquivo do MIME, application/octet-stream que é um arquivo do tipo binário que pode conter dados codificados ou ofuscados. 
<img width="1846" height="829" alt="image" src="https://github.com/user-attachments/assets/bf7869e2-93b5-4031-83aa-fcd1cafb1764" />
Ao baixar o arquivo fluxo HTTP e analisar em ambiente forense no Virus Total, podemos notar que se trata de um arquivo Javascript, além de diversas outras informações podemos especificar o nome do arquivo depositado allegato_708.js

# P3.  Qual é o hash SHA-256 do arquivo malicioso usado para acesso inicial?
Ao analisar o arquivo no vírus total podemos identificar o SHA-1 do arquivo malicioso
<img width="1845" height="877" alt="image" src="https://github.com/user-attachments/assets/f5198661-d5ab-4174-971b-59ef5ef6b682" />

Resposta : "847b4ad90b1daba2d9117a8e05776f3f902dda593fb1252289538acf476c4268"

# P4. Qual processo foi usado para executar o arquivo malicioso?
Para isso precisamos abrir o arquivo Login.php e analisar o conteúdo javascript ofuscado
<img width="1920" height="879" alt="image" src="https://github.com/user-attachments/assets/1669fc49-f820-491e-a1dc-f42b213f1aa0" />
Para isso utilizaremos uma ferramenta online para desofuscar o código para realizar a análise 
<img width="1843" height="974" alt="image" src="https://github.com/user-attachments/assets/db2870f9-6cbb-45e7-a218-925366da9208" />
Podemos notar que o script foi programado para executar o Windows Script Host(WSH) especificamente pelo meio do WScript.exe 

Resposta : "wscript.exe" 

# P5. Qual é a extensão do segundo arquivo malicioso utilizado pelo invasor?
O segundo arquivo que foi baixado pelo script ofuscado resources.dll
<img width="1336" height="187" alt="image" src="https://github.com/user-attachments/assets/3e6fc611-d3b8-4ba8-b397-025692715c4c" />
resposta: "resources.dll" 

# P6.
Analisando novamente o arquivo resources.dll no Virus total podemos identificar o HASH calculado MD5 da DLL
<img width="1835" height="867" alt="image" src="https://github.com/user-attachments/assets/3dfa8945-d079-43c6-8a5d-bd8eaf0fb8dd" />

Resposta : "e758e07113016aca55d9eda2b0ffeebe"


# Recomendações e Ações de Remediação 
1 - Bloqueio imediato de infraestrutura externa
Configurar firewalls e gatewats de seguranca para bloquear todo tráfego de saida e entrada destinado ao IP atacante

2 - Isolamento ativo comprometido 
realizar isolamento lógico e físico imediato da maquina atingida 

3 - Erradicação de Artefatos e Persistência
Inspecionar o host isolado para remover todos os arquivos extraídos via HTTP

4- Fortalecimento e monitoramento contínuo 
Implementar assinaturas de detecção no Wireshark e nos sistema de detecção de intrusão (IDS/IPS) 

ASS: Fellipe Marques Sales 






 

 

