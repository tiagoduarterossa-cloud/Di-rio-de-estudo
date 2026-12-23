# Diário de Estudo — notas para o Claude Code

- Responde sempre em português de Portugal.
- O dono do projeto está a aprender a programar: explica o que mudas e porquê, em poucas linhas, antes de mexer em muitos ficheiros.
- App estática: `index.html` + `db.js`, sem build nem frameworks. Mantém assim, a não ser que te peçam o contrário.
- Todo o acesso a dados passa pelo objeto que `abrirBD()` devolve em `db.js` (`LocalDB` no browser ou a versão Supabase, conforme o `config.js`), com a API `collection(nome).add/onSnapshot` e `doc("col/id").update/delete`. Não chames `localStorage` diretamente no `index.html`.
- Coleções: `manuais`, `sessoes` (com `revisoes: {"1","7","30"}` e, depois de "Não me lembrei", `base` = dia a partir do qual contam as revisões e `falhas`), `testes` (com `estudo: {"7","3","1"}` = dias de "Estudar para" já feitos), `horario` (`dia` 1–5 = segunda a sexta), `faltas` (`temMateria`, `compensada`), `resumos` (`titulo`, `disciplina`, `tema`, `materia` em markdown com tabelas, `perguntas` com `tipo` escolha/vf/ligar/escrita, `nivel` 1–3 e `final`, `resultados`, `completo` {ordem, i, erradas} = progresso do quiz completo; o formato está no `PEDIDO` do index.html e os prontos em `resumos-prontos.json`). Os testes têm `nota`: menção ("Fraco" … "Excelente"), número 0–100 ou null. Fotos: ids em `sessoes.fotos`, ficheiros via `db.fotos` (IndexedDB no browser, Storage no Supabase).
- As cores estão em variáveis CSS no `:root`. O tema é sempre preto (escolha do Tiago, a combinar com o logo). Usa sempre as variáveis.
- Depois de mudar o código, abre a página e confirma que adicionar, recarregar e apagar continuam a funcionar.
- Pesquisa (`procurar()` no index.html): o índice faz-se à primeira pesquisa e apaga-se no `render()`. Cada título (`##`, `###`) da `materia` é um resultado; se tiver "(p. 241-245)" no fim, também se encontra pela página. Mantém esse formato nos resumos novos.
- O repositório é público: nos resumos não copies textos, exercícios nem soluções dos manuais. Escreve por palavras próprias e indica a página.
- A versão que o Tiago usa é a página privada no Claude (artefacto "Diário de Estudo"), publicada a partir destes ficheiros. `criarClaudeDB()` no db.js só corre lá. Nunca a tornes pública.
