# Correção Automatizada de Provas com Agentes de IA

Protocolo multiagente reutilizável para **correção assistida e auditada de avaliações práticas e teóricas**, desenvolvido para uso em disciplinas técnicas e de graduação (como Lógica de Programação, Banco de Dados, POO, Desenvolvimento Web e Mobile).

O fluxo orienta um agente de IA a gerar o gabarito calibrado ao nível da turma, corrigir entregas individuais por meio de um **Agente Corretor dedicado**, preencher automaticamente a ficha de avaliação original em **`.docx` com comentários nativos do Microsoft Word** em cada desconto aplicado e submeter cada correção a um **Agente Verificador independente** antes do fechamento da nota.

---

## Principais Recursos

- **Calibração por nível de ensino:** cria gabarito e régua de pontuação proporcionais ao curso (ex.: *Técnico em Desenvolvimento de Sistemas*), evitando cobrança excessiva em detalhes puramente cosméticos.
- **Arquitetura multiagente com separação de papéis:**
  - **Agente Corretor (`corretor_codigo`):** avalia um aluno por vez, isoladamente, com base no gabarito oficial, no código-fonte completo e nos resultados de execução em sandbox.
  - **Agente Verificador (`verificador_correcao`):** audita identidade do aluno, soma matemática, marcações `Sim`/`Não`, presença de comentários e coerência técnica antes de aprovar a ficha.
- **Geração fiel em `.docx`:** copia o modelo oficial da prova preservando cabeçalho, rodapé, bordas e estilos, preenchendo automaticamente:
  - Nome do aluno e pontuação obtida no cabeçalho;
  - Marcação `X` em **Sim** (nota de `1` ao valor máximo) ou **Não** (nota `0`);
  - Somatório final na linha **Total de pontos** e em **Pontos obtidos**;
  - **Comentários reais do Word (`word/comments.xml`)** vinculados a cada item onde houve desconto.
- **Segurança contra mistura de alunos:** cada entrega é processada em contexto isolado, identificando os arquivos pelo conteúdo real (mesmo quando entregues em subpastas ou com nomes fora do padrão).

---

## Fluxo de Funcionamento

```mermaid
flowchart LR
    A["Enunciado + Modelo .docx"] --> B["Gabarito e Régua de Pontuação"]
    B --> C["Preparação Isolada por Aluno (respostas/)"]
    C --> D["Agente Corretor (corretor_codigo)"]
    D --> E["Geração do .docx com Comentários Nativos (Correção/)"]
    E --> F["Agente Verificador (verificador_correcao)"]
    F -- "Reprovado (ajusta e revalida)" --> D
    F -- "Aprovado" --> G["Ficha Finalizada e Relatório Consolidado"]
```

---

## Estrutura do Repositório

```text
.
├── README.md                                # Documentação do projeto
└── Instrucoes_Correcao_Provas_Agentes.md    # Protocolo completo e prompt pronto para o agente
```

### Estrutura esperada na pasta da sua avaliação

Ao aplicar o protocolo em uma nova disciplina, organize a pasta local da prova assim:

```text
minha_avaliacao/
├── Instrucoes_Correcao_Provas_Agentes.md    # Arquivo deste repositório
├── Modelo_Avaliacao.docx                    # Ficha/enunciado oficial da prova
├── Modelo_Avaliacao.pdf                     # (Opcional) Versão em PDF
├── respostas/                               # Uma subpasta com o nome completo de cada aluno
│   ├── Ana Clara Souza/
│   ├── Bruno Henrique Lima/
│   └── ...
└── Correção/                                # Gerada automaticamente pelo fluxo
    ├── Ana Clara Souza - Modelo_Avaliacao.docx
    ├── Bruno Henrique Lima - Modelo_Avaliacao.docx
    └── ...
```

---

## Como Usar em Outra Matéria (3 Passos)

1. **Copie** o arquivo [`Instrucoes_Correcao_Provas_Agentes.md`](./Instrucoes_Correcao_Provas_Agentes.md) para a pasta da sua avaliação (junto do modelo `.docx` e da pasta `respostas/`).
2. **Abra seu agente de IA** (Antigravity, Claude Code, Cursor, etc.) apontando para essa pasta.
3. **Envie o prompt base** abaixo ajustando apenas os trechos entre colchetes:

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

---

## Regras de Pontuação e Boas Práticas

- **Exclusividade `Sim` / `Não`:** cada critério recebe `X` em apenas uma coluna (`Sim` → nota inteira entre `1` e `Valor`; `Não` → nota `0`).
- **Transparência pedagógica:** todo desconto (`nota < Valor`) gera automaticamente um comentário nativo do Word explicando objetivamente o motivo da perda de pontos.
- **Regras extras por disciplina:** você pode incluir restrições específicas no prompt inicial antes de iniciar a correção — por exemplo, proibir o uso de classes em questões procedurais, descontar por nomes de arquivos fora do padrão ou exigir consultas SQL sem subqueries.
- **Revisão humana final:** o agente acelera drasticamente a correção e a padronização dos feedbacks, mantendo a decisão final e eventuais recalibrações sempre sob controle do instrutor.

---

## Adaptação para Outras Disciplinas

O protocolo funciona sem alterações estruturais para diferentes áreas:
- **Lógica de Programação / Python / Java / C#:** execução em sandbox com arquivos de teste e validação de saídas.
- **Banco de Dados (SQL):** verificação de scripts DDL/DML/DQL contra um esquema de teste (SQLite/PostgreSQL).
- **Desenvolvimento Web (HTML/CSS/JS):** análise estática de estrutura, semântica, responsividade e scripts.
- **Avaliações Discursivas ou Projetos:** substituição do `corretor_codigo` por um corretor técnico focado nos critérios da rubrica.

---

## Licença

Uso livre para fins educacionais e acadêmicos. Sinta-se à vontade para fazer fork e adaptar o protocolo às rubricas da sua instituição.
