---
name: metodo
description: O contrato do método do my_claude (papéis, ciclo, quadro, travas, git, testes e escrita) e a divisão de trabalho entre os modelos. Use no começo de qualquer trabalho num projeto que segue o método e não tem .claude/metodo.md próprio, ou quando alguém perguntar como o método funciona.
---

# O método

O contrato completo está em `${CLAUDE_PLUGIN_ROOT}/metodo/.claude/metodo.md`. Leia-o inteiro antes de trabalhar e siga-o como se estivesse no `CLAUDE.md` do projeto. O que é só do projeto está na "Ficha do método" do `CLAUDE.md` dele.

## As camadas de modelo

- **Estratégica (Fable).** Arquitetura nova, decisão que cruza projetos ou problema em que a camada tática errou duas vezes. Não é convocada por subagente: Igor troca o modelo da conversa com `/model` e volta depois.
- **Tática (Opus).** A sessão principal: conversa com Igor, lê o cartão, escreve o plano, delega e confere. O código que pede raciocínio fica aqui.
- **Operacional.** Depois do plano aprovado, delegue o que estiver bem definido:
  - `executor` (Sonnet): implementar um passo com instrução clara, escrever testes, rodar ferramentas;
  - `mecanico` (Haiku): renomear, mover, formatar, ajustar uma linha, copiar um trecho.
- **Revisão.** Antes de mandar o PR para Igor, peça ao `revisor` (Opus) uma leitura do diff contra os critérios de aceite do cartão.

A instrução para um subagente fica de pé sozinha: ele não vê a conversa. Leve o número do cartão, os critérios de aceite, o trecho do plano e os arquivos envolvidos. Se a delegação custar mais que fazer, faça.
