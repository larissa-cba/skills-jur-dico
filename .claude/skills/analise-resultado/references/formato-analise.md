# Formato da análise

Documento interno da equipe, **um por cliente**, com **uma ficha por requerimento
analisado**: `<pasta do cliente>/ANÁLISE INICIAL/ANÁLISE DE RESULTADO - <NOME>.docx`

Marcação de `gerar-docx.ps1`: `# Título` em negrito, `**trecho**`, linhas `|a|b|`
viram tabela, linha vazia vira parágrafo vazio. Não use `|` dentro de célula. Na
leitura de volta com `ler-docx.ps1`, linha inteira em negrito volta como `# ` e
aparece parágrafo vazio depois de cada tabela — normalize ao remontar.

Linguagem por extenso. Siglas só as de uso corrente na equipe (CID, DII, DER, DIB,
DIP, RMI, INSS, BPC, PcD, CNIS). Não transcreva CPF, NIT, RG nem valor de honorários.
Número do requerimento e do benefício podem constar.

## 1. Estrutura do arquivo

```
NOME COMPLETO DO CLIENTE
ANÁLISE DE RESULTADO
Última atualização: DD/MM/AAAA — ficha N

# Visão consolidada
# Ficha R03 — <benefício> — <resultado> — requerimento <número>
# Ficha R02 …
# Ficha R01 …
# Histórico de atualizações
# Balanço de cobertura
```

- **Visão consolidada** vem primeiro: uma tabela com **todos** os requerimentos do
  cliente, a situação e a medida recomendada em cada um (roteiro, seção 7).
- **Fichas** do mais recente ao mais antigo, com **identificador estável** (`R01`,
  `R02`…) que **nunca se renumera**. Ficha já existente se copia sem alteração; se
  uma ficha anterior precisa mudar, acrescente `Atualização em DD/MM/AAAA:` com o
  motivo, sem apagar o texto antigo.

|Ficha|Requerimento|Benefício|DER|Resultado|Medida recomendada|Tarefa no Advbox|
|---|---|---|---|---|---|---|
|R03|123456789|Aposentadoria por tempo de contribuição|10/03/2026|concedido, diferença de RMI acima de R$ 100,00|pedido de revisão|revisão do benefício|

## 2. Ficha do requerimento

Nenhum bloco se omite. Sem conteúdo, o bloco diz por quê (`Não há.`, `Não se
aplica: benefício concedido.`).

```
# Ficha R03 — Aposentadoria por tempo de contribuição — concedido — requerimento 123456789

Documento-base: PROCESSO ADMINISTRATIVO/<arquivo>, <n> páginas, lidas <n>
Resultado em uma linha: <concedido | indeferido | cessado | cancelado | recurso provido | recurso negado | resultado parcial>

# 1. Identificação do requerimento
|Campo|Informação|Fonte (página)|
|---|---|---|
|Número do requerimento|…|…|
|Tipo de benefício|…|…|
|DER|…|…|
|DIB|… (concedido)|…|
|Situação|…|…|
|Fundamento da decisão|…|…|
|Documentação apresentada|…|…|

**Recurso administrativo** (só se aplicável): requerimento originário; objeto do
recurso; pedidos × resultado (um por linha); o que o acórdão não apreciou;
omissões, contradições, obscuridades, erros materiais.

# 2. Se concedido
(campos de concessao.md, seção 1; comparação do tempo, carência, salários, regra,
coeficiente)
|Item|Escritório (projetado)|INSS (concedido)|Fonte|Diferença|
|---|---|---|---|---|

Diferença de RMI: R$ <valor> (projetada R$ <valor> — <origem>; concedida R$ <valor> — <origem>)
Triagem: até R$ 100,00 | acima de R$ 100,00 — <origem da diferença>
Fundamento para revisão: sim — <qual> | não — <por quê> | a conferir

# 3. Se indeferido, cessado ou cancelado
(campos de indeferimento.md, seção 1; benefícios por incapacidade, seção 2)

# 4. Confronto perícia × fundamentação × decisão
Perícia administrativa: <conclusão, DII, natureza>
Decisão do INSS: <resultado e fundamento>
Divergência: <sim — qual | não>
Requisito realmente controvertido: <qual>

# 5. O INSS estava correto?
<sim | não | em parte — fundamento>

# 6. Possibilidade de contestação
Recurso administrativo: <cabe | não cabe — por quê>
Embargos de declaração: <cabem — vício, página | não cabem | n/a>
Revisão: <cabe | não cabe — por quê>
Via judicial: <cabe — elementos | não cabe — por quê>
Provas disponíveis: …
Provas a produzir: …
Prazo: <dispositivo e data final | prazo a conferir>

# 7. Processos judiciais
(campos de indeferimento.md, seção 7, ou: `Não há processo judicial localizado na pasta nem no Advbox. Pesquisar no tribunal do Estado de residência: <sim | não>`)

# 8. Conclusão
(as oito perguntas de indeferimento.md, seção 8, respondidas em frases curtas)

**Medida recomendada: <novo requerimento | recurso administrativo | embargos de declaração | revisão | ingresso direto na via judicial | complementação documental | sem providência>** — <motivo em duas ou três linhas>.
```

## 3. Histórico de atualizações

Cumulativo; nunca se apaga linha:

|Rodada|Data|Documento-base|Ficha|Resultado|Medida recomendada|
|---|---|---|---|---|---|
|1|24/11/2026|PROCESSO ADMINISTRATIVO/pa-2026.pdf|R03|concedido, diferença de RMI acima de R$ 100,00|revisão|

## 4. Direcionamento da tarefa no Advbox

Após concluir, o responsável pela análise indica a **tarefa respectiva**. Para o
resultado negativo, é a atividade de **noticiar o indeferimento e dar sequência às
providências necessárias**; para a concessão com fundamento, **revisão do benefício
concedido**.

### A. Novo requerimento administrativo

**Quando:** o resultado do INSS está correto diante da prova, ou o indeferimento veio
de procedimento equivocado do próprio escritório e é preciso corrigir a instrução.

**Procedimento:** (1) criar novo processo no Advbox; (2) encaminhar para a produção
jurídica; (3) solicitar atualização da petição e dos cálculos, quando necessário;
(4) após a revisão, providenciar o protocolo.

### B. Recurso administrativo

**Quando:** há fundamento concreto para contestar administrativamente — não
reconhecimento de atividade rural apesar de documentação robusta; atividade especial
comprovada por PPP ou enquadramento; período sujeito a indenização ou a contribuição
abaixo do mínimo que pode ser complementada; falta de perícia médica ou avaliação
social obrigatória.

**Procedimento:** (1) criar a tarefa de elaboração de recurso administrativo; (2)
encaminhar para a produção jurídica; (3) direcionar o recurso ordinário, indicando
expressamente **os pontos da decisão a contestar e as provas** que os sustentam.

**Embargos de declaração** seguem o mesmo fluxo, com tarefa própria e indicação do
vício e da página.

### C. Ingresso direto na via judicial — estratégia prioritária, quando cabível

Diretriz do escritório: priorizar a via judicial quando há elementos para ajuizar e a
controvérsia exige produção de prova ou avaliação judicial. O recurso administrativo é
**exceção estratégica**, principalmente quando se exige: perícia médica judicial;
avaliação social; perícia técnica para atividade especial; prova oral (sobretudo
rural); revisão de conclusões administrativas equivocadas já maduras para discussão
judicial.

**Procedimento:** (1) criar a tarefa de **elaboração de procuração judicial**; (2)
solicitar ao cliente **comprovante de residência atualizado**; (3) após receber a
documentação, encaminhar para a produção jurídica; (4) informar expressamente os
**fundamentos do indeferimento**, os pontos a discutir e as **provas necessárias**.

### D. Complementação documental

**Quando:** a documentação é **efetivamente insuficiente** para novo requerimento,
recurso ou ação — falta de relatórios ou exames, PPP incompleto, documentos rurais,
vínculos ou remunerações, dependência ou deficiência.

**Procedimento:** (1) identificar exatamente os documentos faltantes; (2) criar tarefa
de solicitação e acompanhamento; (3) orientar o cliente; (4) reavaliar o caso após o
recebimento.

**Atenção:** não use como etapa automática nem para adiar ajuizamento já viável. A
necessidade de provas deve estar ligada a uma **lacuna concreta** da análise.

### E. Revisão de benefício concedido

**Quando:** concessão com diferença de RMI acima de R$ 100,00 (ou impacto relevante
em outros direitos) e fundamento jurídico identificado.

**Procedimento:** (1) criar a tarefa de revisão; (2) encaminhar para a produção
jurídica com o que revisar, a prova e a diferença de RMI; (3) solicitar recálculo no
Previus se o ganho depender de refazer a conta; (4) definir se a revisão é
administrativa ou judicial.

## 5. Resumo para o Advbox

Na conversa, dentro de bloco de código, texto puro — sem tabela, markdown ou negrito
—, endereçado à Cris e à Larissa:

```
ANÁLISE DE RESULTADO — DD/MM/AAAA
Para: Cris e Larissa
Cliente: <NOME>
Requerimento: <número> — <benefício> — DER <data> — resultado: <concedido | indeferido | cessado | cancelado | recurso decidido>.

O que foi decidido e por quê:
<fundamento do INSS em duas a quatro linhas>

O INSS estava correto? <sim | não | em parte> — <motivo em uma linha>.

<Concedido:>
RMI concedida: R$ <valor>. RMI projetada: R$ <valor>. Diferença: R$ <valor> (<acima | até> R$ 100,00).
Origem da diferença: <período, salário, regra ou coeficiente>.
Há motivo para revisão? <sim — qual | não — por quê>.

<Indeferido ou recurso decidido:>
Requisito controvertido: <qual>.
Perícia: <conclusão e se bate com a decisão>.
Há motivo para recurso administrativo, embargos de declaração ou ação judicial? <qual e por quê>.
Provas que já temos: <lista curta>.
Provas que faltam: <lista curta, com quem pedir>.

Processo judicial anterior: <número, objeto, resultado, efeito | não há | pesquisar no tribunal de <Estado>>.
Prazo: <data e dispositivo | prazo a conferir>.

Medida recomendada: <novo requerimento | recurso administrativo | embargos de declaração | revisão | ingresso direto na via judicial | complementação documental | sem providência>.
Tarefa no Advbox: <nome da tarefa — ver direcionamento> — responsável: <Cris | Larissa>.
Passos: <1., 2., 3. — o procedimento da medida>.

Arquivo gravado: ANÁLISE DE RESULTADO - <NOME>.docx
```

Cada passo é ação executável por alguém da equipe, não observação. Sem prazo
conferido, escreva `prazo a conferir` — nunca estime de memória.

## 6. Balanço de cobertura

|Arquivo|Páginas|Lidas|Situação|
|---|---|---|---|
|PROCESSO ADMINISTRATIVO/pa-2026.pdf|212|212|integral|

E a linha final: `Não lido: <o que e por quê> | Tudo lido.`
