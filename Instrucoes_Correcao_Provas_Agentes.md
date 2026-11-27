# Protocolo Reutilizável de Correção Automatizada de Provas com Agentes

Este documento formaliza o fluxo completo de correção de avaliações práticas/teóricas usando agentes especializados, geração de fichas individuais em `.docx` com **comentários nativos do Word** e auditoria independente aluno por aluno. Ele pode ser reutilizado diretamente em qualquer outra unidade curricular (Lógica de Programação, Banco de Dados, Desenvolvimento Web, POO, Mobile, etc.).

---

## 1. Estrutura Esperada da Pasta de Trabalho

Antes de iniciar a correção, organize a pasta raiz da avaliação com a seguinte estrutura:

```text
<pasta_da_prova>/
├── <Modelo_da_Prova>.docx        # Modelo oficial da avaliação com a tabela de critérios
├── <Modelo_da_Prova>.pdf         # (Opcional) Versão PDF para leitura visual
├── respostas/                    # Pasta contendo uma subpasta por aluno
│   ├── Nome Completo Aluno 1/
│   ├── Nome Completo Aluno 2/
│   └── ...
└── Correção/                     # Criada automaticamente pelo agente com os .docx corrigidos
    ├── Nome Completo Aluno 1 - <Modelo_da_Prova>.docx
    └── ...
```

---

## 2. Etapas Obrigatórias do Fluxo de Correção

### Etapa 1 — Leitura da Avaliação, Gabarito e Régua de Pontuação
1. Ler integralmente o enunciado da avaliação e a tabela de critérios de avaliação (indicadores, descrições e coluna **Valor**).
2. Criar um arquivo de gabarito (`Gabarito_<Avaliacao>.md`) contendo:
   - A solução de referência compatível com o **nível da turma** (ex.: *Técnico em Desenvolvimento de Sistemas* — evitar exigir sofisticação ou recursos além do nível da disciplina).
   - Os resultados esperados para validação (ex.: saídas esperadas, cálculos, queries, fluxos).
   - A **régua de descontos** por critério/indicador, garantindo critérios uniformes e justos entre todos os alunos.

### Etapa 2 — Inventário e Preparação Isolada por Aluno
1. Listar todas as subpastas dentro de `respostas/`, registrando o **nome completo da pasta** como identificador único do aluno (evitando confusão entre homônimos ou primeiros nomes repetidos).
2. Coletar todos os arquivos entregues por cada aluno, independentemente de subpastas internas ou nomes de arquivos alternativos (ex.: `questao01.py`, `Exercicio_1.py`, arquivos sem extensão `.py`, ou arquivos com número trocado — classificar sempre pelo **conteúdo real**).
3. Quando a prova envolver código:
   - Verificar sintaxe de cada arquivo.
   - Executar os scripts em ambiente temporário isolado (com os arquivos de entrada de teste necessários, como `.csv`/`.json`/`.sql`, e timeout curto de segurança) para coletar saídas reais e eventuais erros de execução.

### Etapa 3 — Arquitetura Multiagente (Separação de Papéis)

O processo deve obrigatoriamente utilizar **dois agentes distintos** além do orquestrador:

#### A. Agente Corretor Técnico / de Código (`corretor_codigo`)
- **Entrada:** Gabarito oficial + régua de pontuação + entrega completa de **um único aluno por vez** (código-fonte integral e resultados de execução).
- **Responsabilidade:** Avaliar exclusivamente o mérito técnico da entrega daquele aluno, critério por critério, respeitando rigorosamente o nível da disciplina e as regras de pontuação.
- **Saída estruturada:** Para cada critério da tabela:
  - `fez`: `true` (marcar `X` em **Sim**) ou `false` (marcar `X` em **Não**);
  - `nota`: número inteiro;
  - `comentario`: justificativa pedagógica clara quando houver desconto.

#### B. Gerador Determinístico de `.docx`
- Copia o arquivo-modelo `.docx` da pasta raiz para `Correção/` renomeando-o no padrão:
  `<Nome do Aluno> - <nome atual do arquivo modelo>.docx`
- Preenche no documento preservando toda a formatação original (cabeçalho, rodapé, bordas, fontes):
  1. Campo **Aluno** no cabeçalho (e **Matrícula**, se identificada).
  2. Coluna **Sim** (`X` se fez) ou **Não** (`X` se não fez) para cada critério.
  3. Coluna **Total de pontos** de cada critério com a pontuação obtida.
  4. **Comentários nativos do Word** (`word/comments.xml`, com marcadores `commentRangeStart` / `commentRangeEnd` / `commentReference`) anexados a toda linha em que houve desconto (`nota < Valor`), explicando claramente o motivo da perda de pontos.
  5. Soma total escrita na linha **Total de pontos** (última coluna da tabela) **e** no cabeçalho à direita do campo **Pontos obtidos**.

#### C. Agente Verificador (`verificador_correcao`)
- **Quando atua:** **Antes de fechar cada aluno**, logo após o `.docx` ser gerado.
- **Entrada:** Entrega original do aluno + gabarito + conteúdo efetivamente gravado e relido do arquivo `.docx` (cabeçalho, tabela, soma e textos reais de `word/comments.xml`).
- **Checklist de Auditoria:**
  1. **Identidade:** Nome do arquivo, campo `Aluno` e código avaliado pertencem exatamente ao mesmo aluno (zero troca/mistura).
  2. **Matemática:** `Soma dos itens == linha Total de pontos == campo Pontos obtidos` no cabeçalho.
  3. **Regras de Sim/Não e Faixa:**
     - Exatamente um `X` entre **Sim** e **Não** por critério;
     - Se **Sim**, nota obrigatoriamente entre `1` e `Valor`;
     - Se **Não**, nota obrigatoriamente `0`.
  4. **Comentários Obrigatórios:** Todo critério com `nota < Valor` (inclusive `0`) possui comentário nativo no `.docx` explicando o motivo do desconto; critérios com nota máxima não têm comentário de desconto indevido.
  5. **Consistência Técnica:** Nenhum arquivo entregue foi ignorado por causa do nome; os descontos batem com o código real do aluno e estão calibrados ao nível da disciplina.
- **Ação em caso de reprovação:** Devolver os apontamentos ao Agente Corretor, regenerar o `.docx` e submeter novamente ao Agente Verificador até aprovação.

---

## 3. Regras Invioláveis de Correção

- **Sem mistura de alunos:** Processar cada aluno com contexto isolado e usar sempre o nome completo da pasta do aluno no arquivo final.
- **Regra do Sim/Não:**
  - Fez (total ou parcialmente) → `X` em **Sim** e nota entre **`1` e `Valor`**.
  - Não fez → `X` em **Não** e nota **`0`**.
- **Regra do Comentário:** Sempre que descontar qualquer ponto (`nota < Valor`), inserir um **comentário real do Word no `.docx`** explicando o motivo do desconto.
- **Dupla exibição do Total:** A soma final deve constar tanto na última coluna da linha **Total de pontos** quanto à direita de **Pontos obtidos** no cabeçalho.
- **Nível Pedagógico:** Calibrar o rigor ao nível do curso (ex.: Técnico em Desenvolvimento de Sistemas), evitando penalizar detalhes puramente cosméticos quando a lógica e os requisitos funcionais foram atendidos.

---

## 4. Template de Prompt para Reutilizar em Outra Matéria

Copie e adapte o bloco abaixo ao iniciar uma nova correção em outra disciplina:

```markdown
Nesta pasta está a avaliação **[NOME DA AVALIAÇÃO, ex.: AV1 de Banco de Dados]** da turma **[NÍVEL/CURSO, ex.: Técnico em Desenvolvimento de Sistemas]**.

Siga integralmente o protocolo definido em `Instrucoes_Correcao_Provas_Agentes.md`:
1. Leia o modelo da prova na pasta raiz e crie o gabarito + régua de pontuação calibrada ao nível da turma (não suba demais o nível).
2. Leia as entregas dos alunos na pasta `respostas/` (temos **[N]** alunos — cuidado redobrado para não misturar alunos nem ignorar arquivos com nomes fora do padrão).
3. Crie um agente dedicado exclusivamente para a correção técnica/código (`corretor_codigo`) passando o gabarito para ele.
4. Crie a pasta `Correção/` na raiz, copie o modelo `.docx` para cada aluno renomeando para `<Nome do Aluno> - <nome atual do modelo>.docx`, preencha `Sim`/`Não` com `X`, nota entre `1` e `Valor` quando `Sim` (e `0` quando `Não`), insira comentário nativo do Word sempre que descontar ponto, e preencha o somatório na última coluna de `Total de pontos` e no cabeçalho à direita de `Pontos obtidos`.
5. Antes de fechar cada aluno, acione um agente verificador independente (`verificador_correcao`) para auditar identidade, somas, regras de Sim/Não, comentários no `.docx` e justiça técnica da correção; se encontrar qualquer erro, corrija e revalide.
6. Ao final, apresente uma tabela-resumo com todos os alunos, notas obtidas e status da verificação.
```
