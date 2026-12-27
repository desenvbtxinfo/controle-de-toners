<p align="center"><img src="docs/banner.svg" width="100%" alt="Controle de toners"></p>

<p align="center"><strong>Controle de toners</strong><br>
Sistema web &nbsp; · &nbsp; Artifact do Claude &nbsp; · &nbsp; 4 temas</p>

<p align="center">
  <a href="https://github.com/desenvbtxinfo/controle-de-toners/commits/main"><img src="https://img.shields.io/github/last-commit/desenvbtxinfo/controle-de-toners?label=atualizado&labelColor=161D25&color=4C9BFF&style=flat" alt="Último commit"></a>
  <a href="https://github.com/desenvbtxinfo/controle-de-toners"><img src="https://img.shields.io/github/stars/desenvbtxinfo/controle-de-toners?label=estrelas&labelColor=161D25&color=4C9BFF&style=flat" alt="Estrelas"></a>
</p>

<p align="center"><a href="#primeiros-passos">Primeiros passos</a> &nbsp; · &nbsp; <a href="#funções">Funções</a> &nbsp; · &nbsp; <a href="#perfis-de-acesso">Perfis de acesso</a> &nbsp; · &nbsp; <a href="#arquivos">Arquivos</a></p>

<p align="center"><strong><a href="https://claude.ai/artifact/TLDeZyKJYwwxUqdwihEsQx">Abrir a demonstração</a> &nbsp; · &nbsp; <a href="docs/manual/Manual%20-%20Controle%20de%20toners.pdf">Manual (PDF)</a></strong></p>

Controla o estoque de toners das impressoras da empresa: entrada por nota fiscal, baixa por setor e impressora, alerta de estoque mínimo, relatórios e histórico.

|  | O que você precisa |
| --- | --- |
| **Acesso** | Conta no Claude, para abrir o artifact |
| **Liberação** | No primeiro acesso, digite o nome e aguarde o administrador |
| **Demonstração** | Dados fictícios, com o seletor **Ver como** para testar cada perfil |

## Primeiros passos

1. Abra o [sistema](https://claude.ai/artifact/1W9ZSLcRFCUTM2GZPLM6mT) e digite o seu nome.
2. O administrador libera o acesso em **Cadastros → Usuários**.
3. Cadastre setores, impressoras e modelos.
4. Lance as notas em **Entrada** e os usos em **Dar baixa**.

## Funções

| Aba | O que faz |
| --- | --- |
| **Dar baixa** | Saída por setor e impressora, com número sequencial (#00001) |
| **Entrada (nota)** | Entrada por nota fiscal |
| **Estoque** | Saldo por modelo e alerta de mínimo |
| **Relatórios** e **Histórico** | Consumo e movimentações |
| **Cadastros** | Setores, impressoras, modelos e usuários |

## Perfis de acesso

| Perfil | Permissões |
| --- | --- |
| **Administrador** | Tudo, inclusive apagar registros e liberar usuários |
| **Administrativo** | Entrada de nota, baixa, histórico e cadastro de impressoras |
| **Técnico** | Só baixa e consulta |

## Arquivos

| Caminho | O que é |
| --- | --- |
| [`index.html`](index.html) | Sistema real |
| [`demo/index.html`](demo/index.html) | Demonstração |
| [`docs/manual/`](docs/manual) | Manual de uso |
| [`docs/layouts/`](docs/layouts) | Opções de layout A, B e C |

Os dados ficam no banco do artifact. Abrir o `index.html` direto no navegador mostra a interface, mas não salva nada. O tema (Azul, App, Claro ou Escuro) fica salvo em cada aparelho.

## Contribuir

| O que você quer fazer? | Onde ir |
| --- | --- |
| Relatar um erro | [Abrir uma issue](https://github.com/desenvbtxinfo/controle-de-toners/issues/new) |
| Sugerir uma função | [Abrir uma issue](https://github.com/desenvbtxinfo/controle-de-toners/issues/new) |
| Ver o código | [Arquivos](https://github.com/desenvbtxinfo/controle-de-toners/tree/main) · [Histórico](https://github.com/desenvbtxinfo/controle-de-toners/commits/main) |

## Licença e avisos

Sistema de uso interno.

Este repositório ainda não tem um arquivo de licença.
