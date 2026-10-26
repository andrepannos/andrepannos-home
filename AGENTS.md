# Contexto do projeto

- Site pessoal de André Pannos, em português do Brasil.
- HTML/CSS estático. A página principal é `index.html`; os estilos estão em
  `styles.css`. Não há build, backend, banco de dados ou dependências npm.
- Consulte `README.md` para execução local, estrutura, hospedagem e sincronização
  entre computadores.
- Preserve o funcionamento em desktop e celular, os textos e os links existentes
  fora do escopo da mudança solicitada.
- Use caminhos relativos e respeite maiúsculas e minúsculas nos nomes dos arquivos.
- Não introduza framework ou etapa de build para alterações que HTML/CSS resolvem.
- `vercel.json` encaminha `/nix` para um projeto externo. Esse código externo não
  está disponível aqui, e um servidor HTTP estático não reproduz as regras.
- O repositório é público. Não versione credenciais, arquivos `.env` com valores,
  permissões locais, `.vercel/` ou cópias de trabalho de `.claude/`.
- Imagens sem referência no HTML podem ser fontes ou alternativas: não as exclua
  apenas por não estarem em uso.
- Para conferir a página: `python3 -m http.server 8000 --bind 127.0.0.1`.
- Não há suíte de testes ou comando de build. Valide os recursos afetados e,
  para mudanças visuais, confira o resultado em desktop e celular.
- Ao alterar metadados ou estilos, confira as referências relacionadas no HTML
  e a versão de cache do CSS.

# Comunicação

- Seja direto, objetivo e analítico. Não elogie nem concorde por conveniência.
- Explique problemas concretos e apresente alternativas mais simples quando
  existirem. Diferencie fatos verificados de hipóteses.
