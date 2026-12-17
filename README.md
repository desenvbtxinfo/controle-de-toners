# Controle de toners

Sistema web para controlar o estoque de toners das impressoras da empresa: entrada por nota fiscal, registro de troca de toners por setor, estoque com alerta de mínimo, relatórios e histórico.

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

- **Troca de Toners**: ticket (obrigatório), setor (a impressora e o toner aparecem sozinhos; se o setor tiver mais de uma impressora, escolhe-se pelo nº de série), motivo da troca (Danificado, Falha / manchado, Zerado) e data da troca. Cada registro recebe número sequencial (#00001).
- **Entrada Nota Fiscal**: entrada de toners por nota fiscal.
- **Relatórios**: visão geral (consumo por setor, toner, mês e impressora) , trocas por técnico e tickets por técnico (filtro por período, setor, técnico e ticket; mostra setor e tickets). Exporta para Excel (.xlsx) e PDF.
- **Cadastros** (organizado em abas): Técnicos (login e pedidos de acesso), Impressoras, Toners, Setores, Usuários e acessos, Estoque mínimo e Permissões (caixinhas sim/não por nível: Administrativo e Técnico). A troca fica registrada no nome de quem está logado.
- **Estoque**: saldo por modelo e alerta de estoque mínimo.
- **Relatórios** e **Histórico**: consumo e movimentações.
- **Cadastros**: setores, impressoras, modelos e usuários.

## Perfis de acesso

- **Administrador**: faz tudo, inclusive apagar registros e liberar usuários.
- **Administrativo**: entrada de nota, registro de trocas, histórico e cadastro de impressoras.
- **Técnico**: só registro de trocas e consulta.

Quem abre o link pela primeira vez digita o nome e o administrador libera o acesso em Cadastros > Usuários.

## Temas

Seletor "Tema" no topo: Azul (padrão), App, Claro e Escuro. A escolha fica salva em cada aparelho.
