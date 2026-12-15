---
name: analise-resultado
description: Análise do resultado de um processo administrativo do INSS (concessão, indeferimento, cessação ou cancelamento) pelo roteiro do escritório. Lê a cópia do processo administrativo mais recente, laudos e resultados de perícia, CNIS e cartas de concessão; identifica requerimento, DER, DIB, fundamento e documentos; na concessão confere tempo, carência, salários e RMI contra a projeção do escritório (diferença acima de R$ 100,00 exige investigar e indica revisão); no indeferimento ou em recurso decidido confronta perícia, fundamentação e decisão, avalia se o INSS acertou e se cabe recurso, embargos de declaração, revisão, nova petição ou ação judicial; verifica processos judiciais anteriores; conclui a estratégia e entrega a ficha de análise e um resumo pronto para a tarefa da Cris e da Larissa no Advbox.
disable-model-invocation: true
---

# Análise de resultado — processo administrativo

Terminou um processo administrativo: o INSS concedeu, indeferiu, cessou ou decidiu um
recurso. Esta skill dá o **parecer técnico do resultado** e responde, a cada
requerimento:

1. **O que foi pedido** e **o que foi decidido**, com qual fundamento?
2. **Concedido:** a concessão está correta? A **RMI** concedida difere da projetada
   pelo escritório em mais de **R$ 100,00**? De onde vem a diferença e há fundamento
   para **revisão**?
3. **Negado, cessado ou cancelado:** por que o INSS decidiu assim, **ele estava
   certo**, e existe prova para contestar?
4. **Recurso decidido:** o acórdão apreciou todos os pontos? Há omissão, contradição,
   obscuridade ou erro material que justifique **embargos de declaração**?
5. Existe **processo judicial anterior** que limite ou abra caminho?
6. **Qual a medida adequada agora** — e qual tarefa a Cris e a Larissa devem receber no
   Advbox?

O resultado fica num **arquivo vivo**, um por cliente, com uma ficha por requerimento
analisado: `<pasta do cliente>/ANÁLISE INICIAL/ANÁLISE DE RESULTADO - <NOME>.docx`. Ao
final, o **resumo para o Advbox** vai na própria conversa, pronto para colar.

**Não faz:** recálculo no Previus (exige login), petição, recurso ou embargos,
pesquisa em tribunal, análise médica documento a documento (`/analise-medica`) nem
qualquer escrita no Advbox — a consulta é **somente leitura**; a tarefa é criada pela
equipe com o resumo gerado.

**Não altera** a ficha da análise inicial nem outras análises: lê-as para contexto.

## Invocação

```
/analise-resultado <caminho da pasta do cliente>
/analise-resultado <caminho da pasta do cliente> <arquivo ou pasta do processo administrativo>
```

Sem o segundo argumento, o documento-base é o **processo administrativo mais recente**
da pasta. Se a pasta não foi informada, peça-a antes de qualquer outra coisa. Não
adivinhe o cliente pelo nome citado na conversa.

## Material compartilhado

Scripts e doutrina de leitura ficam em `../previdenciario-base/`. **Leia antes de
analisar:**

| Referência da base | Cobre |
|---|---|
| `$BASE/references/pedidos-administrativos.md` | requerimentos, concessões, indeferimentos, confronto perícia × decisão, processos judiciais |
| `$BASE/references/cnis.md` | vínculos, indicadores, salários de contribuição, divergências |
| `$BASE/references/medicos.md` | laudos e perícias, quando o benefício depende de avaliação médica ou funcional |
| `$BASE/references/advbox.md` | a API do Advbox: script, campos, etapas e fases |
| `$BASE/references/legislacao.md` | o acervo e a regra de **nunca afirmar lei de memória** |

Próprias desta skill:

| Referência desta skill | Cobre |
|---|---|
| `$SKILL/references/concessao.md` | conferência da concessão, comparação de RMI, a régua de R$ 100,00, revisão |
| `$SKILL/references/indeferimento.md` | fundamentos da negativa, confronto perícia × decisão, modalidades de avaliação, recurso decidido e embargos, estratégia pós-indeferimento, processos judiciais |
| `$SKILL/references/formato-analise.md` | estrutura da ficha, direcionamento da tarefa no Advbox e o resumo para a Cris e a Larissa |

> **Todo caminho neste arquivo é relativo à pasta desta skill**, informada como
> "Base directory for this skill" quando a skill carrega — **não** ao diretório de
> trabalho da sessão. Antes do primeiro comando:
>
> ```bash
> SKILL="<base directory desta skill>"
> BASE="$SKILL/../previdenciario-base"
> ```

## Fluxo

### 1. Varredura

```bash
bash "$BASE/scripts/varrer-pasta.sh" "<pasta do cliente>"
find "<pasta do cliente>" -type f -printf '%s\t%TY-%Tm-%Td %TH:%TM\t%P\n'
```

Localize, **pelo conteúdo e não pelo nome**:

- o **processo administrativo mais recente** (documento-base) e os anteriores;
- **comunicado de decisão**, **carta de concessão**, **memória de cálculo**, acórdão
  ou decisão de recurso;
- **laudos e resultados de perícia** (SABI, avaliação social, avaliação funcional);
- **CNIS** (e CTPS, se houver) — para conferir períodos e salários;
- **cálculos do Previus** (`Cálculo de <NOME> (...).pdf`) e a **ficha da análise
  inicial** — origem da **RMI projetada pelo escritório**;
- **processos judiciais** (`PROCESSO JUDICIAL/`) e demais análises do cliente.

Se não houver RMI projetada em lugar nenhum e o benefício foi concedido, diga isso e
pergunte na primeira parada: sem ela não há como aplicar a régua de R$ 100,00.

### 2. Primeira parada — confirmação

Apresente numa só mensagem e **pare** com `AskUserQuestion`:

- qual é o **documento-base** e se há processo mais recente que o escolhido;
- o **resultado** em uma linha (concedido, indeferido, cessado, cancelado, recurso
  provido ou negado);
- se há **RMI projetada** e de onde ela vem;
- as páginas escaneadas que a leitura custa (custo nunca justifica pular documento: é
  motivo para perguntar);
- documentos que parecem ser de terceiro ou de outro requerimento.

### 3. Leitura

```bash
bash "$BASE/scripts/ler-pdf.sh" "<arquivo.pdf>" "<pasta de trabalho>"
```

Pasta de trabalho no diretório temporário da sessão, nunca na pasta do cliente. Anote
a **página** de cada achado. Processo administrativo é longo e quase sempre
escaneado: leia inteiro.

### 4. Identificação do requerimento

Conforme o roteiro (seção 1): número do requerimento, tipo de benefício, DER, DIB
(quando concedido), situação, fundamento da decisão e documentação apresentada.

**Se for recurso administrativo**, complete (roteiro, seção 1): dados do requerimento
originário e objeto do recurso; fundamentos e pedidos do segurado; se **todos** os
pontos foram apreciados; resultado e fundamentação de **cada pedido**; omissões,
contradições, obscuridades, erros materiais ou informações equivocadas no acórdão;
se a decisão enfrentou **integralmente** os argumentos e documentos. **Não basta
registrar que o recurso foi provido ou negado**: é preciso entender o que foi
decidido e o que deixou de ser apreciado.

### 5. Concessão ou negativa

- **Concedido** → `$SKILL/references/concessao.md`. Entrega a conferência e a
  **diferença de RMI**.
- **Indeferido, cessado ou cancelado** → `$SKILL/references/indeferimento.md`
  (seções 1 a 4 e 6). Entrega fundamento, requisito controvertido, confronto e se o
  INSS estava certo.
- **Recurso decidido** → aplique também o ponto 4 acima e a seção de embargos em
  `indeferimento.md`.

Um mesmo processo pode ter **resultado parcial** (benefício concedido, mas com período
desconsiderado, ou DIB posterior à DER): aplique as duas leituras.

### 6. Processos judiciais

Sempre que o resultado for **indeferido, cessado ou cancelado**, e na concessão quando
houver dúvida sobre ação anterior: leia o que está em `PROCESSO JUDICIAL/` e consulte
o Advbox (somente leitura):

```bash
ADV="$BASE/scripts/advbox.ps1"
powershell -ExecutionPolicy Bypass -File "$ADV" -Acao cliente -Nome "<NOME DO CLIENTE>"
powershell -ExecutionPolicy Bypass -File "$ADV" -Acao processos -ClienteId <id>
```

Registre cada ação (campos em `indeferimento.md`, seção 7) e avalie litispendência,
coisa julgada e os efeitos sobre a pretensão atual. **A skill não pesquisa tribunal**:
se o histórico sugere ação que não aparece na pasta nem no Advbox, vira
**providência** — pesquisar no tribunal do Estado de residência. Se o Advbox falhar
(sem token, erro, cliente não localizado), diga isso e siga com a pasta.

### 7. Estratégia e direcionamento da tarefa

Conclua, de forma fundamentada, **uma** medida (detalhes em `formato-analise.md`,
seção 4):

| Resultado | Medidas possíveis |
|---|---|
| Concedido, diferença de RMI **> R$ 100,00** com fundamento | **pedido de revisão** (administrativa ou judicial, conforme maturidade) |
| Concedido, diferença **≤ R$ 100,00** | **sem providência**, salvo impacto relevante em outros direitos |
| Indeferido, INSS correto | **novo requerimento** (corrigir a instrução) ou **complementação documental** |
| Indeferido, erro do INSS ou controvérsia madura | **ingresso direto na via judicial** (prioritário) ou **recurso administrativo** (exceção) |
| Recurso decidido com vício | **embargos de declaração** ou seguir para a via judicial |
| Prova insuficiente para qualquer medida | **complementação documental**, vinculada a uma lacuna concreta |

**Diretriz do escritório:** a via judicial é **prioritária** quando houver elementos
para ajuizar e a controvérsia exigir perícia, avaliação social, prova oral ou
produção de prova técnica. O recurso administrativo é **exceção estratégica**. Não
recomende novo requerimento por reflexo, nem complementação documental para adiar
ação que já seja viável.

**Prazos** (recurso, embargos, revisão) **nunca de memória**: confira no acervo
(`$BASE/references/legislacao.md`) e cite o dispositivo. Se não conseguir conferir,
escreva `prazo a conferir` e leve para a segunda parada.

### 8. Segunda parada — dúvidas e decisões

Reúna **todas** as dúvidas num bloco só e pergunte de uma vez. Obrigatórias:

1. **Divergências** entre perícia, fundamentação e decisão do INSS.
2. **Diferença de RMI** acima de R$ 100,00: a origem e a hipótese de revisão.
3. **Prazo a conferir**, se houver.
4. **Processo judicial** localizado cujo alcance não está claro (litispendência,
   coisa julgada).
5. A **medida recomendada**, quando houver mais de um caminho razoável — a decisão é
   da equipe.

### 9. Gravação

Monte a ficha inteira como `.txt` UTF-8 na marcação de `gerar-docx.ps1`, conforme
`$SKILL/references/formato-analise.md`, e converta:

```bash
powershell -ExecutionPolicy Bypass -File "$BASE/scripts/gerar-docx.ps1" -Origem "<analise.txt>" -Destino "<pasta do cliente>/ANÁLISE INICIAL/ANÁLISE DE RESULTADO - <NOME>.docx"
```

Se o arquivo já existe, leia-o antes com `ler-docx.ps1`, copie a versão anterior para a
pasta de trabalho, acrescente a **nova ficha** e a linha do histórico, e confira que
**todas** as fichas anteriores estão no texto novo. `<NOME>` em maiúsculas. Se
`ANÁLISE INICIAL` não existir, crie-a com esse nome exato.

### 10. Resumo para o Advbox

Por último, **na própria conversa** — não em arquivo —, dentro de um bloco de código,
texto puro, **sem tabela, sem markdown, sem negrito**, endereçado à **Cris e à
Larissa**, com a tarefa respectiva. Modelo em `formato-analise.md`, seção 5.

## Regras que não se negociam

**A análise não é descritiva.** Ela traz raciocínio conclusivo: o que já foi
reconhecido, o que ainda pode ser discutido e quais oportunidades permanecem.

**Concessão não encerra a análise.** Confira tempo, carência, salários, regra de
cálculo, coeficiente e RMI contra a projeção do escritório.

**R$ 100,00 é régua de triagem, não critério absoluto.** Acima, investigue a origem;
abaixo, ainda pode haver revisão se o impacto em outros direitos for relevante.
Diferença superior não significa, por si só, direito à revisão.

**Perícia reconhecida não some.** Se a perícia reconheceu a incapacidade e o INSS
indeferiu por outro requisito, a investigação se concentra no requisito realmente
controvertido.

**Doença não é incapacidade, e deficiência não é incapacidade laborativa.** Cada
modalidade tem critério próprio de avaliação.

**Não recomende novo requerimento por reflexo.** Verifique antes se a documentação e
os fundamentos existentes já permitem ajuizar.

**Nunca afirme regra legal, prazo ou súmula de memória.** Confira no acervo e cite o
dispositivo.

**Nunca declare lido o que não foi lido.** `ler-pdf.sh` sai com código 4 e imprime
`!!! RENDERIZACAO INCOMPLETA` quando renderiza menos páginas do que o PDF tem.
Leitura parcial vai para o balanço de cobertura e impede conclusão firme sobre o
trecho não lido.

**Advbox é só leitura.** Nenhuma tarefa, movimentação ou anotação é criada por esta
skill. O token do Advbox nunca entra no repositório nem na pasta do cliente.

**Nunca apague o que veio antes.** Fichas e linhas de histórico permanecem.

**Toda rodada termina com o balanço de cobertura**, no próprio arquivo.

**Dados do cliente nunca entram neste repositório.** A análise vai só para a pasta do
cliente no Drive. Não transcreva CPF, NIT, RG nem valor de honorários; o número do
requerimento e o do benefício podem constar, por serem a identificação do pedido.

## Ambiente

Ferramentas, caminhos e limitações da máquina em `$BASE/references/ambiente.md`.
