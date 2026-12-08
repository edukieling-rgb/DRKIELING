# Pesquisa de satisfação por WhatsApp — desenho

Data: 2026-12-08. Situação: aguardando aprovação do Dr. Kieling.

Legenda: **[Dr. Kieling]** = decidido por ele na conversa. **[proposta]** = escolha de quem escreveu este documento, ainda não confirmada.

## 1. Intenção

A clínica quer saber como os pacientes avaliam o atendimento e levar os satisfeitos a avaliar a clínica no Google. As extensões prontas de WhatsApp Web (BIRD, SENT, INKBOT, LETSBOT) não funcionaram na clínica, então o Dr. Kieling quer um programa próprio. **[Dr. Kieling]**

## 2. Objetivos, não objetivos e o que seria fracasso

Objetivos **[Dr. Kieling]**:

- Enviar a pesquisa pelo WhatsApp da clínica a pacientes que agendaram por WhatsApp.
- Conversa automática em duas etapas (nota de 1 a 5, depois comentário ou link do Google).
- Programa próprio, rodando só na máquina da secretária, sem serviço de nuvem.
- Limite de mensagens e de pacientes, para reduzir risco de bloqueio.
- Não repetir a pesquisa ao mesmo paciente antes de 1 ano; nunca mais para quem já avaliou no Google.

Não objetivos **[proposta]**:

- Não é ferramenta de marketing nem de envio em massa.
- Não agenda, não confirma exame, não responde dúvidas.
- Não lê nem responde conversas que não sejam de uma pesquisa aberta.
- Não acessa o SmartRIS diretamente (ver seção 5.1).

Seria fracasso, mesmo funcionando:

- O número da clínica ser banido.
- Dado de paciente sair da máquina da clínica ou entrar no Git.
- O robô se intrometer numa conversa de agendamento da secretária.
- Paciente receber a pesquisa repetida ou depois de pedir para sair.

## 3. Restrições

- **Regras invioláveis do repositório** (`CLAUDE.md`): nenhum dado de paciente versionado; só código e dados fictícios no Git. Telefones, banco de dados, sessão do WhatsApp e planilhas importadas ficam fora do repositório.
- **LGPD**: mínimo de dados (seção 5.6), opção de sair em toda pesquisa, relatório sem identificação. A base legal para contatar o paciente é decisão da clínica.
- **Sem disfarce** **[proposta, já dita ao Dr. Kieling]**: o programa não simula digitação, não mascara o navegador e não tenta enganar a detecção do WhatsApp. A proteção contra bloqueio vem só de volume baixo, intervalo entre envios, horário comercial e público restrito.
- **Risco aceito** **[Dr. Kieling]**: automatizar o WhatsApp Web não é permitido pelos termos do WhatsApp. O risco de banimento do número diminui com os limites, mas não acaba. O Dr. Kieling foi avisado e escolheu este caminho.
- A máquina da secretária é presumida Windows e é a mesma onde o WhatsApp da clínica é usado no dia a dia. **[proposta — confirmar]**

## 4. Caminhos considerados

| Caminho | Como funciona | Prós | Contras |
|---|---|---|---|
| A. API oficial do WhatsApp Business | Programa envia e lê respostas pela API da Meta | Sem risco de banimento por automação | Custo por mensagem, cadastro na Meta |
| B. Semiautomático | Programa monta a fila; a secretária clica em enviar; respostas por formulário | Risco baixo, custo zero | Não faz a conversa em duas etapas |
| C. Robô próprio no WhatsApp Web | Programa local controla uma sessão do WhatsApp Web e conversa sozinho | Custo zero, faz o fluxo pedido | Risco de banimento; quebra quando o WhatsApp Web muda |

Recomendado por quem escreveu: A. **Escolhido pelo Dr. Kieling: C**, "robô próprio, programa fechado, rodando na máquina da secretária", nos moldes do que outra clínica (Núcleo) usa. Não conhecemos os detalhes do programa da Núcleo; este desenho não o copia.

## 5. Como funciona

### 5.1 De onde vêm os pacientes **[proposta — confirmar]**

A secretária exporta do cadastro uma planilha (CSV ou Excel) e a importa no painel do programa. Colunas usadas:

- telefone
- data do atendimento
- canal de agendamento

O programa só aproveita linhas cujo canal seja WhatsApp **[Dr. Kieling]**. Nome e qualquer outro dado da planilha são descartados na importação e a mensagem não usa nome. A planilha importada não é guardada pelo programa.

Fica em aberto como o SmartRIS marca "agendado por WhatsApp" e em que formato exporta. Os nomes de coluna devem ser configuráveis.

### 5.2 Quem pode receber

Um telefone entra na fila se:

- o canal de agendamento é WhatsApp;
- é um celular brasileiro válido;
- não recebeu pesquisa nos últimos 365 dias **[Dr. Kieling]**;
- não está marcado como "não enviar nunca" (já avaliou no Google, ou pediu para sair);
- o atendimento foi há no mínimo 1 dia e no máximo 7 dias **[proposta]**.

### 5.3 Limites de envio **[proposta — valores iniciais, ajustáveis no painel]**

- No máximo 15 pesquisas novas por dia.
- Só de segunda a sexta, das 9h às 18h.
- Pelo menos 5 minutos entre um envio e outro.
- Botão de pausa no painel. Pausa automática se a sessão cair ou um envio falhar.
- Não envia se houve troca de mensagens naquela conversa nas últimas 24 horas, para não atropelar um atendimento em andamento. Para isso o programa olha só o horário da última mensagem, não o conteúdo.
- Antes de enviar, confere se o telefone tem WhatsApp. Se não tiver, registra "sem WhatsApp" e segue para o próximo, sem pausar.
- Se os elegíveis passarem do limite do dia, vão primeiro os atendimentos mais recentes. Quem passar de 7 dias sem ser enviado sai da fila sem receber pesquisa.

### 5.4 A conversa

Textos **[Dr. Kieling]**, com a linha de saída acrescentada **[proposta]**:

```
Clínica:  Gostaríamos de saber sua avaliação do atendimento da nossa
          clínica. De 1 a 5, qual seu grau de satisfação?
          (Se não quiser receber esta pesquisa, responda SAIR.)

  nota 1 a 4
Clínica:  O que poderíamos melhorar para chegarmos a 5 estrelas?
Paciente: (texto livre)
Clínica:  Obrigado pela sua resposta!            [proposta]

  nota 5
Clínica:  Muito obrigado! Poderia nos avaliar no Google para mais
          pessoas ficarem sabendo da nossa clínica e do nosso
          atendimento? <link do Google Meu Negócio>
```

Regras **[proposta]**:

- O robô só reage a mensagens de um telefone com pesquisa aberta. Todo o resto do WhatsApp fica intocado.
- "SAIR" (em qualquer etapa): encerra e marca "não enviar nunca".
- Resposta que não é nota (áudio, figurinha, texto sem número de 1 a 5): o robô não insiste, encerra a pesquisa como "resposta não entendida" e avisa no painel para a secretária ver.
- Sem resposta em 48 horas: encerra como "sem resposta". Conta para a regra de 1 ano.
- Depois de encerrada, o robô não responde mais nada àquele telefone.
- Se a secretária escrever à mão numa conversa com pesquisa aberta, a pesquisa é encerrada e o robô sai dessa conversa.
- Nota aceita: mensagem que seja só um número de 1 a 5 (algarismo ou por extenso, com ou sem "estrelas"). Qualquer outra coisa conta como "resposta não entendida".
- Os textos e o link do Google ficam em arquivo de configuração local.

### 5.5 "Nunca mais se já avaliou no Google" **[Dr. Kieling]**

O programa não tem como saber sozinho quem avaliou no Google: a avaliação mostra um nome de perfil, não um telefone. **[proposta — confirmar]**: a secretária marca no painel, pelo telefone, quem avaliou. Alternativa mais simples: marcar automaticamente "não enviar nunca" todo paciente que recebeu o link (nota 5).

### 5.6 Dados guardados

Banco local SQLite na máquina da secretária, fora do Git.

- **Contatos**: telefone, data do último envio, marca "não enviar nunca" e motivo. O telefone fica em claro só enquanto a pesquisa está na fila ou aberta; ao encerrar, é trocado por um código irreversível (HMAC com chave local), que ainda permite reconhecer o mesmo telefone numa importação futura. **[proposta]**
- **Respostas**: data, nota, comentário, situação final. Sem telefone e sem ligação com o contato. **[proposta — confirmar, pergunta 1 da seção 8]** Consequência: não dá para saber depois quem deu nota baixa nem retornar a ligação. O aviso de "resposta não entendida" no painel mostra só a contagem do dia; a secretária vê a mensagem no próprio WhatsApp.
- **Cópia de segurança** **[proposta]**: botão no painel que grava contatos, marcas de "não enviar nunca" e a chave num arquivo protegido por senha, em pasta local ou pendrive da clínica. Sem essa cópia, trocar ou formatar a máquina faria o programa esquecer quem pediu para sair. Nada vai para a nuvem.
- **Registros de funcionamento (logs)**: sem telefone e sem texto de mensagem.
- **Relatório**: exportação com data, nota e comentário; média e distribuição das notas no painel.

### 5.7 Painel da secretária **[proposta]**

Página local no navegador (só acessível na própria máquina):

- situação da conexão com o WhatsApp e QR code para parear;
- importar planilha, com resumo do que entrou e do que foi recusado e por quê;
- fila de hoje, enviados, pausar e retomar;
- resultados: média, distribuição, comentários;
- marcar telefone como "já avaliou no Google" ou "não enviar".

### 5.8 Link do Google só para nota 5

**[Dr. Kieling]** pediu o link só para quem dá 5. Foi avisado de que a política do Google proíbe pedir avaliação só a clientes satisfeitos e que isso pode levar à remoção de avaliações. Fica uma opção de configuração para enviar o link a todos; o padrão é o que ele pediu.

## 6. Técnica **[proposta]**

- Node.js, com uma biblioteca de automação do WhatsApp Web que se conecta como "aparelho conectado" por QR code. Sugestão: `whatsapp-web.js`. A escolha final é de quem constrói.
- A biblioteca fica atrás de uma camada própria (enviar texto, receber texto, estado da conexão), porque é a parte que quebra quando o WhatsApp Web muda e a que não pode ser testada fora da clínica.
- SQLite para o banco; servidor web local simples para o painel.
- Código numa pasta nova, `pesquisa_satisfacao/`, separada da avaliação de laudos. **[Dr. Kieling: parte nova, separada]**
- Dados de execução (banco, sessão do WhatsApp, configuração local, chave) numa pasta fora do repositório, e também cobertos pelo `.gitignore`.
- Testes com dados fictícios e um WhatsApp simulado: regras de elegibilidade, limites, a conversa, importação, anonimização do telefone.
- O envio real só pode ser testado na clínica, primeiro com os telefones da própria equipe.
- Instalação e atualização **[proposta]**: um instalador com passo a passo para a clínica rodar. Quando o WhatsApp Web mudar e o robô parar, a correção vem como nova versão do instalador; o programa não se atualiza sozinho. O painel mostra a versão e uma mensagem de erro clara, sem dados de paciente, para a clínica repassar.

## 7. Deixado para quem constrói

- Biblioteca de WhatsApp Web e forma de empacotar e instalar no Windows.
- Aparência do painel.
- Estrutura interna do código e do banco.
- Como iniciar o programa junto com o Windows.

## 8. Perguntas em aberto para o Dr. Kieling

1. Como o cadastro exporta a lista e como marca "agendado por WhatsApp"? (5.1)
2. Marcar "já avaliou no Google" à mão ou automaticamente para quem recebeu o link? (5.5)
3. A máquina da secretária é Windows, e é o mesmo WhatsApp usado no atendimento? (3)
4. A clínica quer poder retornar a quem deu nota baixa? Se sim, a resposta precisa ficar ligada ao telefone, e o item 5.6 muda. (5.6)
5. Quantos pacientes por dia agendam por WhatsApp, e com que frequência a secretária importaria a lista? Com 15 envios por dia, um volume maior deixa parte sem pesquisa. (5.3)
