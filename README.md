# Amigo Cueca 🩲

Site estático para sorteio de amigo secreto, com tema de amigo cueca. Sem dependências externas ou banco de dados.

## Publicação
1. Crie um repositório público `amigo-cueca` no GitHub.
2. Envie `index.html` e, opcionalmente, este README para a raiz do repositório.
3. Em Settings > Pages > Build and deployment, escolha Deploy from a branch, `main`, `/(root)` e Save.
4. Abra a URL que o GitHub mostrar (normalmente https://SEU-USUARIO.github.io/amigo-cueca/).
5. Cadastre os nomes, sorteie e envie cada link individualmente. Salve uma cópia privada dos links antes de fechar a página.

## Teste local
Abra index.html no navegador. Caso o navegador restrinja a criptografia em arquivos locais, execute `python -m http.server 8000` nesta pasta e acesse http://localhost:8000. Links locais não são compartilháveis pela internet.

## Funcionamento e privacidade
- O sorteio usa aleatoriedade criptográfica e rejeita permutações com autoatribuições. Cada pessoa tira exatamente uma e é tirada por exatamente uma.
- Cada link contém apenas o par do destinatário, cifrado com AES-GCM. A chave também acompanha o link: qualquer pessoa com o link pode revelar o resultado. O fragmento da URL não é enviado ao servidor na navegação normal.
- Não há autenticação, banco, ou revogação de links. O organizador pode abrir qualquer link; participantes não recebem os links dos demais. Um novo sorteio não invalida os anteriores.
- Não publique a lista de links ou nomes no repositório. Salve o TXT localmente; a tela não preserva o sorteio após recarregar.
