# Projeto DevOps: dupla-20

Site: https://leovini5.github.io/projeto-devops-dupla-20/ (status em /status.html)
Imagem: ghcr.io/leovini5/projeto-devops-dupla-20

## O fluxo completo
A cada push na main, o GitHub Actions executa os testes com pytest e, se passarem, atualiza o site e gera a página status.html no GitHub Pages. Quando uma tag de versão (v*) é enviada, o fluxo testa o código, constrói a imagem Docker passando a versão via build-arg e publica no ghcr.io. Por fim, baixamos e rodamos a versão desejada localmente com docker pull e docker run.

## Linha do tempo
- v1: Primeira imagem versionada funcional publicada no ghcr.io escutando na porta 5020.
- v2: Alteração da porta do app.run para 5021; passou nos testes unitários, mas falhou ao acessar o contêiner na porta 5020.
- v3: Correção definitiva via git revert do commit da porta, restaurando o funcionamento na porta 5020.

## O que os testes não pegaram
Os testes usam o test_client do Flask em memória, sem abrir uma porta de rede real. Para pegar esse erro antes da publicação, seria necessário adicionar um teste de fumaça (smoke test) no pipeline subindo o contêiner e executando um curl na porta 5020.

## Quem fez o quê
Leonardo (aluno A, LeoVini5, porta 5020): atualizei o pages.yml para rodar os testes antes da publicação e gerar a página status.html no GitHub Pages. Verifiquei a visibilidade pública da imagem no ghcr.io, fiz o rollback definitivo no repositório com git revert do commit defeituoso e publiquei a tag v3. Depois testei a v3 rodando no contêiner e estruturei o README final da dupla.

A completar pelo aluno B
