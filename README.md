<p align="center">
  <img src="assets/icon.png" alt="Logo C and C++ Snippets" width="128">
</p>

<h1 align="center">C and C++ Snippets</h1>

<p align="center">Atalhos de C para estudar e programar no VS Code.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.csnippetsforvscode"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-1.0.7-0078D4"></a>
  <a href="https://github.com/estevam5s/csnippetsforvscode/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/csnippetsforvscode/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.45.0%2B-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.csnippetsforvscode">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.csnippetsforvscode">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/csnippetsforvscode/issues">Problemas</a>
</p>

Atalhos de C para o dia a dia de estudo: comandos básicos, cabeçalhos da biblioteca padrão, comentários de ajuda e programas completos para começar a partir de algo que já compila.

## Índice

- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Atalhos](#atalhos)
- [Extensão irmã](#extensão-irmã)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **C and C++ Snippets for VSCode** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.csnippetsforvscode
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/csnippetsforvscode/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.csnippetsforvscode) e usar **Instalar do VSIX** no menu do painel de extensões.

## Como usar

1. Abra um arquivo em C.
2. Digite um prefixo da lista, por exemplo `print`.
3. Aperte `Tab` ou `Enter` para inserir e `Tab` de novo para pular entre os campos.

## Atalhos

São **40 atalhos**.

### Clang

21 atalhos em C.

| Prefixo | O que insere |
|---|---|
| `print` | Snippet for a for Printf |
| `scan` | scanf |
| `for` | Snippet for a for loop |
| `do` | Snippet for a do..while loop |
| `while` | while loop |
| `if` | if Statement |
| `else` | snippet for else |
| `else if` | Snippet for else-if |
| `if else2` | Syntax of if...else Ladder |
| `enum` | Snippet for an enum declaration |
| `array` | Declare an array |
| `#ifndef` | Snippet for #ifndef |
| `#ifdef` | Snippet for #if |
| `struct` | Snippet for a struct declaration |
| `switch` | Snippet for a switch statement |
| `case` | Snippet for case (...) |
| `cont` | Continue statement |
| `union` | Snippet for a union declaration |
| `#def` | Snippet for #define |
| `main` | Snippet for a main function |
| `?header` | Standard header files in C |

### Cprog

7 atalhos em C.

| Prefixo | O que insere |
|---|---|
| `!h` | C Hello World Program |
| `!ascii` | ASCII Value |
| `!oe` | Check Even or Odd Program |
| `!ln` | Check Largest Number Program |
| `!fact` | Find Factorial of a Number |
| `!cal` | Simple Calculation Program |
| `!palin` | Palindrome Program |

### Chelp

4 atalhos em C.

| Prefixo | O que insere |
|---|---|
| `?comment` | C Comments |
| `?fopen` | Opening a file - for creation and edit |
| `?header` | Standard header files in C |
| `?keywords` | C Keywords |

### Cheader

8 atalhos em C.

| Prefixo | O que insere |
|---|---|
| `#include<stdio.h>` | Input/Output functions |
| `#include<stdlib.h>` | General utility functions |
| `#include<math.h>` | Mathematics functions |
| `#include<ctype.h>` | Character handling functions |
| `#include<time.h>` | Date and time functions |
| `#include<float.h>` | Limits of float types |
| `#include<limits.h>` | Size of basic types |
| `#include<wctype.h>` | Functions to determine the type contained in wide character data. |

### Exemplo

`switch` vira:

```c
switch (expression)
{
  case constant1:
// statements
	
	break;
case constant2:
// statements
	
	break;




  default:
// default statements
}
```

## Extensão irmã

[CodeCraft C/C++ Snippets](https://github.com/estevam5s/codecraftcplusplussnippets): Atalhos de C para escrever programas, cabeçalhos e estruturas mais rápido.

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/csnippetsforvscode.git
cd csnippetsforvscode
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension csnippetsforvscode-1.0.7.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v1.0.7 && git push origin v1.0.7`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/csnippetsforvscode/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

Ainda sem licença definida. Enquanto isso, valem os direitos autorais padrão.
