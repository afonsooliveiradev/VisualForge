# Primeiros passos com a VisualForge

[English README](../../README.md) | [Início em português](../../README.pt-BR.md)

Este guia é para quem está começando. **Não é necessário publicar o pacote no npm** para testar a VisualForge dentro do repositório.

## 1. Preparar as ferramentas

Instale Git, Node.js 24 e npm 11. Abra um terminal (PowerShell, bash ou terminal integrado do VS Code).

Confira as versões:

```bash
node --version
npm --version
git --version
```

## 2. Obter o código

```bash
git clone https://github.com/afonsooliveiradev/VisualForge.git
cd VisualForge
```

O comando `git clone` copia o repositório; `cd` entra na pasta.

## 3. Instalar dependências

```bash
npm ci
```

O comando instala as dependências registradas no arquivo de lock.

## 4. Compilar a biblioteca

Após instalar as dependências, compile a biblioteca React:

```bash
npm run build -w @visualforge/react
```

Esse comando gera os arquivos JavaScript e as declarações TypeScript em `packages/react/dist`.

## 5. Abrir a galeria

```bash
npm run dev
```

Abra no navegador o endereço informado pelo Vite. Para parar, pressione `Ctrl+C` no terminal.

## 6. Conferir a qualidade

```bash
npm run build -w @visualforge/react
npm run typecheck
npm test
npm run build
```

- `typecheck`: verifica os tipos TypeScript.
- `test`: executa os testes automatizados.
- `build`: compila a biblioteca React e gera a versão de produção da galeria.

## 7. Validar o consumidor externo

A VisualForge possui uma aplicação de exemplo em `examples/external-consumer`, desenvolvida com React, TypeScript e Vite.

Esse exemplo demonstra como consumir os componentes da biblioteca em uma aplicação independente.

Para verificar a integração, execute na raiz do repositório:

```bash
npm run verify:external
```

O processo automatizado:

1. Compila a biblioteca React.
2. Gera um pacote local utilizando `npm pack`.
3. Cria um ambiente temporário e isolado.
4. Instala as dependências e o pacote gerado.
5. Verifica os arquivos JavaScript e as declarações TypeScript.
6. Compila a aplicação consumidora.
7. Remove o ambiente temporário.

**Importante:** essa verificação não publica a biblioteca no npm.

Ela permite validar a integração externa antes da distribuição pública.

## 8. Conhecer os componentes

Leia a [referência técnica em português](components.md). Para contribuir, siga o [guia de contribuição](../../CONTRIBUTING.pt-BR.md).

## Problemas comuns

- `node` não reconhecido: confira a instalação e reinicie o terminal.
- Dependências com erro: confirme Node.js 24 e npm 11; rode `npm ci` na raiz.
- Porta ocupada: utilize o endereço que o Vite mostrar, que pode ser diferente de `5173`.
- Não encontrou pacote no npm: esperado nesta fase alfa; use o workspace do repositório.
