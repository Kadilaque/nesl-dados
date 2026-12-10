# Segurança

## O que este repositório guarda

Somente contagens agregadas de partidas (quantas vezes cada runa, item, feitiço e ordem de
habilidades foi usado, e quantas vezes venceu). **Nenhum dado pessoal**: sem nomes de invocador,
sem identificadores de conta, sem históricos, sem e-mails.

## O que nunca vai estar aqui

- A chave da API da Riot: ela fica só no computador de quem coleta.
- O token do GitHub usado para publicar: também fica só no computador de quem coleta.
- Qualquer arquivo executável ou código.

## Como o Nesl se protege ao baixar estes dados

- Cada arquivo é lido como números e listas de números. Qualquer entrada fora do formato
  esperado é descartada antes de chegar à tela.
- O nome do patch precisa ser do tipo `16.24`; nada com barras ou `..`.
- A janela do Nesl tem uma política de segurança (CSP) que só roda o código do próprio app.
- O Nesl não usa a internet durante a partida.

## Se o token de publicação vazar

1. Entre em **GitHub → Settings → Developer settings → Personal access tokens → Fine-grained
   tokens** e clique em **Revoke** no token do Nesl.
2. Crie um token novo, com as mesmas permissões, e cole no Nesl (Ajustes → Dados do meta).
3. Confira o histórico de commits deste repositório e desfaça o que não foi o Nesl.

Mesmo vazado, o token só consegue mexer nos arquivos deste repositório: não acessa outros
repositórios, a conta, nem as configurações.

## Avisar sobre um problema

Abra um aviso privado em **Security → Report a vulnerability** neste repositório.
Por favor, não publique o problema antes de ele ser corrigido.
