 [ Relatório de Análise de Incidente ] PsExec Blue Team Lab - Cyber Defender

De: Fellipe Marques Sales

Descrição : 
Análise tecnica realizada apartir da captura de tráfego de rede, que foi iniciada após o disparo de um alerta
do sistema de deteccao de intrusao (IDS) que alertou sobre uma atividade de movimentacao lateral suspeita via 
utilitário do sistema administrativo PsExec.

# Como resolver ? 

Para resolvermos esse laborátorio precisamos utilizar a ferramenta Wireshark para realizar a análise detalhada dos pacotes apartir da disponibilizacao 
do arquivo pcapng: 
<img width="1920" height="1039" alt="image" src="https://github.com/user-attachments/assets/211d939b-9142-4843-b212-f075b4b46897" />


# P1. 
Para que possamos identificar o IP da máquina atacante, precisamos analisar a hierarquia de protocolos primeiramente. 
<img width="1915" height="976" alt="image" src="https://github.com/user-attachments/assets/9dac071d-c95b-4a38-b108-55b18ded4769" />
Podemos notar a presença clara do protocolo SMB operando sobre a camada TCP, o protocolo SMB é empregado em ambientes corporativos para o compartilhamento de arquivos e acesso a recursos de rede. Filtrando os pacotes SMB podemos identificar o IP do atacante. 
<img width="1917" height="409" alt="image" src="https://github.com/user-attachments/assets/84cb9e9c-5eae-4800-a1e0-7ad387f41e41" />
Podemos notar que é o cliente originado no IP 10.0.0.130, enviou uma solicitação de protocolo de negociação para 10.0.0.133. O atacante iniciou o ataque por meio do procedimento formal de negociação de sessões SMB com a máquina alvo, esse foi o ponto de entrada no ambiente, no qual um canal de comunicação bidirecional sobre o Protocolo TCP foi consolidado, permitindo a transição do acesso inicial para etapas subsequentes. 

Reposta para P1: IP do atacante > 10.0.0.130

# P2.
Para que possamos identificar qual máquina o atacante pivotou primeiro, temos de seguir o fluxo TCP, examinando o tráfego SMB em detalhes, podemos rastrear os movimentos do atacante.
<img width="1898" height="857" alt="image" src="https://github.com/user-attachments/assets/185ab19f-b1b2-4e7c-bd0a-ae7e13df6b24" />
<img width="1915" height="910" alt="image" src="https://github.com/user-attachments/assets/aa8161e0-35ec-4ad2-99bd-a61f5d695ddc" />
A inspeção detalhada dos dados de sessão SMB e das trocas do protocolo de autenticação NTLM permitiu identificar a identidade comprometida. Os registros confirmam que o atacante utilizou credenciais válidas para se autenticar com sucesso no host de destino, foi assim que ele contornou os controles de acesso.

Resposta para P2 : Nome do host da máquina 
que o atacante pivotou primeiro : SALES-PC

# P3. 
Como vimos a partir do cruzamento de dados dos pacotes SMB e da análise das sessões NTML, podemos identificar com precisão o nome do hostname da máquina comprometida afetada pela execução remota  
<img width="1896" height="144" alt="image" src="https://github.com/user-attachments/assets/fbb77e26-88a3-45a6-bf87-42ce779776bb" />

Resposta para P3 :
nome de usuário da conta usada pelo atacante 
para autenticação : ssales

# P4
Ao analisar todas as solicitações SMB, podemos notar que o atacante fez uma solicitação por meio do SMB para configurar o executável PSEXESVC.exe sendo esse um componente de serviço do PsExec que é frequentemente utilizado por atacantes para realizar movimentos laterais. Executando o PSEXESVC.exe na máquina alvo, o atacante ganha a capacidade de executar comandos remotamente, a partir desse artefato o atacante consolida o controle sobre a máquina afetada.
<img width="1893" height="953" alt="image" src="https://github.com/user-attachments/assets/ba99a2cc-d951-4956-926e-e288b990ca27" />

Resposta para p4 : Nome do executável configurado pelo atacante: PSEXESVC.exe

# P5. 
Para identificamos o compartilhamento de rede usado pelo PsExec para instalar o serviço na máquina de destino, precisamos analisar o compartilhamento de rede utilizado durante a operação do PsExec, que utiliza compartilhamentos administrativos em sistemas alvo para copiar seu executável e executar operações. Quando analisamos o fluxo TCP podemos ver claramente o modo de compartilhamento utilizado e o próprio executável.
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/393d12a8-b534-4d5e-93c8-24ffd4e74084" />
O avanço da movimentação lateral está diretamente atrelada ao abuso de credenciais comprometidas previamente obtidas pelo atacante. A partir do compartilhamento de rede ADMIN$ utilizado especificamente pelo atacante para a implantação de artefatos maliciosos na máquina destino, servindo como meio de transferência de arquivos com privilégios administrativos.

Resposta para P5 : 
compartilhamento de redeusado pelo PsExec para instalar o serviço na máquina de destino  >  ADMIN$

# P6.
Analisando as comunicações entre as duas máquinas, IP do atacante 10.0.0.130 e da maquina alvo IP 10.0.0.133 se analisamos as solicitações SMB tree feitas, podemos identificar qual tipo de compartilhamento o atacante utilizou para comunicação.
<img width="1892" height="239" alt="image" src="https://github.com/user-attachments/assets/1ac3f6e5-a446-4bd1-bc78-3313f9f5f1bb" />
O IPC$ ( Inter-process Communication ) viabiliza a comunicação interprocessos e a execução de chamadas entre a máquina de origem do ataque e o host comprometido. 

Resposta para P6 : compartilhamento  de rede usado pelo Psexec usado para comunicação >  IPC$

# P7.
Para identificar a tentativa da segunda tentativa de pivotar dentro do sistema, precisamos examinar o tráfego de rede SMB para localizar qual foi o outro alvo que o atacante tentou se comunicar dentro da rede. 
<img width="1825" height="750" alt="image" src="https://github.com/user-attachments/assets/c4131324-f014-4b95-8e71-044effc82620" />
O processo de configuração  SMB possui os detalhes da negociação pelo mecanismo NTLM (NT LAN Manager).
<img width="1920" height="1038" alt="image" src="https://github.com/user-attachments/assets/33178284-638a-4a99-b7ae-6517931e2fb6" />
Como podemos ver o nome do host alvo é identificado como MARKETING-PC, porém essa tentativa adicional não obteve êxito. A falha na execução do pivotamento conteve a progressão do ataque. 

# Considerações finais 
Possíveis procedimentos para endurecimento da infraestrutura: 
- Monitoramento de compartilhamento administrativos
  implementar regras de auditoria e alertas contínuos no SIEM/SOC
  - Gestão de proteção de credenciais NTLM
    reforçar as políticas de seguranças de senhas e restringir a reutilização de     credenciais em múltiplos sistemas
    - Detecção precoce de movimentação lateral
      aprimorar a capacidade de detecção da rede.


ass : Fellipe Marques Sales 
















