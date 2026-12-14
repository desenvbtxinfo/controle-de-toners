# Controle de toners

Sistema web para controlar o estoque de toners das impressoras da empresa: entrada por nota fiscal, baixa (saída) por setor e impressora, estoque com alerta de mínimo, relatórios e histórico.

## Arquivos

| Caminho | O que é |
|---|---|
| `index.html` | Sistema real (versão usada no dia a dia) |
| `demo/index.html` | Demonstração com dados fictícios e seletor "Ver como" para testar cada perfil |
| `docs/manual/Manual - Controle de toners.pdf` | Manual de uso |
| `docs/layouts/` | Opções de layout (A, B e C) |

## Versões publicadas

- Sistema real: https://claude.ai/artifact/1W9ZSLcRFCUTM2GZPLM6mT
- Demonstração: https://claude.ai/artifact/TLDeZyKJYwwxUqdwihEsQx

O sistema roda como artifact do Claude e usa o banco de dados do artifact para guardar setores, impressoras, modelos, usuários e movimentações. Abrir o `index.html` direto no navegador mostra a interface, mas sem esse banco os dados não são salvos.

## Abas

- **Dar baixa**: saída de toner por setor e impressora, com número sequencial (#00001).
- **Entrada (nota)**: entrada de toners por nota fiscal.
- **Estoque**: saldo por modelo e alerta de estoque mínimo.
- **Relatórios** e **Histórico**: consumo e movimentações.
- **Cadastros**: setores, impressoras, modelos e usuários.

## Perfis de acesso

- **Administrador**: faz tudo, inclusive apagar registros e liberar usuários.
- **Administrativo**: entrada de nota, baixa, histórico e cadastro de impressoras.
- **Técnico**: só baixa e consulta.

Quem abre o link pela primeira vez digita o nome e o administrador libera o acesso em Cadastros > Usuários.

## Temas

Seletor "Tema" no topo: Azul (padrão), App, Claro e Escuro. A escolha fica salva em cada aparelho.
